# Inferência e rumo

`main.py` abre a câmera, passa cada frame no NanoDet em NCNN fp32 e imprime a direção que o robô deve seguir baseado na detecção da trena. A janela exibe a bbox e os últimos 50 centros. O rótulo no terminal só aparece quando muda. Com `--no-display`, o fps sai uma vez por segundo, junto com o modo. `q` na janela encerra. Sem janela, `Ctrl+C` encerra.

A caixa grande, a partir de `NEAR_ENTER` da largura do quadro, deixa o comando em `parado`, mesmo com a trena fora do centro. Abaixo de `NEAR_EXIT` a navegação volta: centro `reto`, direita `reto-direita`, esquerda `reto-esquerda`. Se a trena sai do quadro, o giro continua para o lado da saída (`buscando-esquerda` ou `buscando-direita`) até uma detecção nova. Sem histórico, o rótulo é `perdido`. Alguns frames vazios não disparam a busca.

Cada rótulo vira um caractere na UART `/dev/serial0`, a 115200 baud: `reto`, `reto-direita` e `reto-esquerda` mandam `'r'`; `buscando-esquerda` manda `'e'`; `buscando-direita` manda `'d'`; `parado` e `perdido` mandam `'p'`. O caractere só é escrito quando muda. `--no-serial` deixa o rumo só no terminal.

Os limiares, o índice da câmera e o score mínimo (`SCORE_MIN`) estão em `config.py`. A arquitetura e o pré-processamento estão em `trena.yml`.

![Terminal do run no Raspberry Pi 3, com fps em fp32 e os rótulos de rumo](../../images/result-vision.jpeg)

*Execução em `--mode fp32`: o fps sai uma vez por segundo e o rótulo só quando muda.*

## Setup no Raspberry Pi 3

O caminho do robô é `--mode fp32`. Ele não usa PyTorch. A placa é o Raspberry Pi 3, com Raspberry Pi OS de 64 bits. `uname -m` tem que imprimir `aarch64`.

O Pi 3 tem 1 GB de RAM. Compilar o NCNN nessa memória precisa de swap:

```bash
sudo dphys-swapfile swapoff
sudo sed -i 's/^CONF_SWAPSIZE=.*/CONF_SWAPSIZE=2048/' /etc/dphys-swapfile
sudo dphys-swapfile setup
sudo dphys-swapfile swapon
```

O OpenCV do pip nessa placa pode morrer com `Illegal instruction`. Use o OpenCV do sistema e uma venv que o enxerga. A partir da pasta `vision` do repositório, já copiada para a placa, a venv fica em `run/`, de onde o `main.py` roda. O `pyserial` abre `/dev/serial0`.

```bash
sudo apt update
sudo apt install -y python3-venv python3-dev python3-opencv git cmake g++ libgl1 libglib2.0-0
python3 -m venv --system-site-packages run/.venv
source run/.venv/bin/activate
python -m pip install --upgrade pip
pip install numpy pyyaml pyserial
```

Confira o OpenCV antes de seguir:

```bash
python -c "import cv2; print(cv2.__version__)"
```

### NCNN na mesma versão do PC

O módulo Python tem que nascer do mesmo commit que quantizou o modelo (`24ea07e87f544a3fbc59980b57885a92c75f2d24`). O submódulo do pybind11 entra no clone recursivo.

```bash
git clone --recursive https://github.com/Tencent/ncnn.git
cd ncnn
git checkout 24ea07e87f544a3fbc59980b57885a92c75f2d24
cd ..
```

No Pi não existem as flags AVX do PC. As tools também ficam de fora: o conversor de Caffe pede o `protoc`, e a inferência não usa essas ferramentas. O CMake não executa o symlink `run/.venv/bin/python`; `readlink -f` entrega o interpretador do sistema em que essa venv se apoia (`/usr/bin/python3.13`). Um processo só evita o compilador morrer por falta de RAM. Rode a partir de `vision`:

```bash
cmake -S ncnn -B ncnn/build -DCMAKE_BUILD_TYPE=Release -DNCNN_VULKAN=OFF \
    -DNCNN_BUILD_TOOLS=OFF -DNCNN_PYTHON=ON \
    -DPython_EXECUTABLE="$(readlink -f run/.venv/bin/python)" \
    -DNCNN_BUILD_TESTS=OFF -DNCNN_BUILD_EXAMPLES=OFF \
    -DNCNN_BUILD_BENCHMARK=OFF
cmake --build ncnn/build --target pyncnn -j1
```

O alvo `pyncnn` gera `ncnn/python/ncnn/ncnn.cpython-*.so`. Copie esse arquivo para o `site-packages` da venv, para o `import ncnn` achar `Net` quando o `main.py` roda de dentro de `run/`:

```bash
SITE=$(python -c "import site; print(site.getsitepackages()[0])")
cp ncnn/python/ncnn/ncnn.cpython-*.so "$SITE/"
python -c "import ncnn; print(ncnn.Net)"
```

### Modelo e câmera

Copie do PC o par fp32 otimizado, gerado em `optimization/out`. Os dois arquivos podem ficar em `run/` ou em `optimization/out/`. O `main.py` procura primeiro em `run/`.

```bash
scp trena-opt.param trena-opt.bin PI:vision/run/
```

`trena.yml` já vai com o repositório. Sem ele o detector não lê a média, o desvio e o tamanho de entrada. A câmera USB costuma ser o índice 0 (`CAMERA_INDEX` em `config.py`).

```bash
cd run
python main.py --mode fp32 --no-display
```

Sem `--no-display`, a janela abre na sessão gráfica do Pi e a legenda mostra `fp32` ao lado do fps.

## Modo float (PyTorch)

`--mode float` é o padrão do argumento e não é o caminho do robô. Ele lê `model_best.ckpt` ao lado do `main.py`. O arquivo não entra no Git. O link para baixar está em `model_weight.txt`.

Não instale o wheel do PyTorch pelo pip nesta placa. A partir da 2.4 ele inclui `ldaddal`, instrução que o Cortex-A53 não tem, e `import torch` morre com `Illegal instruction`. Use o pacote do apt (`python3-torch` e `python3-torchvision`). A venv precisa de `--system-site-packages` para enxergar esse torch. A swap da seção anterior também serve para a instalação, que não cabe em 1 GB.

No torch 2.6 do Trixie, `torch.load` recusa o checkpoint da trena. Suba com `TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1`. No 1.13 do Bookworm a variável não faz diferença.

O clone do NanoDet fica em `third_party/nanodet` e não entra no Git. A instalação é sem as dependências do projeto, porque o `requirements.txt` de lá prende `torch<2` e substituiria o torch do apt.

```bash
git clone --depth 1 https://github.com/RangiLyu/nanodet.git third_party/nanodet
pip install -e third_party/nanodet --no-deps
sed -i 's/from torch._six import string_classes/string_classes = (str, bytes)/' third_party/nanodet/nanodet/data/collate.py
```

O `torch._six` saiu no PyTorch 2. O `collate.py` do NanoDet ainda importa esse módulo, e a inferência quebra sem essa troca.

```bash
cd run
TORCH_FORCE_NO_WEIGHTS_ONLY_LOAD=1 python main.py --mode float
```

`--mode int8` abre `trena-int8.param` e `trena-int8.bin`. O par existe e não é usado no robô.
