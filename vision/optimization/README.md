# Quantização do NanoDet para NCNN int8

O script `quantize_ncnn.py` converte o checkpoint da trena em um par NCNN int8. A calibração roda no PC, onde estão o PyTorch e o `model_best.ckpt`. O arquivo gerado é o mesmo em x86 e em aarch64. A Raspberry só entra na inferência, com a libncnn compilada para ela.

A versão das tools que geram o `.param` e o `.bin` tem que ser a mesma libncnn da placa. O clone usado nesta máquina é o commit `24ea07e87f544a3fbc59980b57885a92c75f2d24` (`20261020-61-g24ea07e8`).

## O que o script faz

1. Carrega `run/model_best.ckpt` com a arquitetura de `run/trena.yml` (NanoDet-Plus, ShuffleNetV2 1.0x, entrada 320×320).
2. Exporta a rede com o PNNX, direto do módulo PyTorch, em fp32. O `channel_shuffle` do ShuffleNet vira `ShuffleChannel`.
3. Roda `ncnnoptimize` e grava a rede fp32 otimizada.
4. Calibra as ativações com até 200 fotos da trena (`ncnn2table`, método KL).
5. Gera o modelo int8 com `ncnn2int8`.

O caminho pelo ONNX e pelo `onnx2ncnn` não serve para este modelo. O export em opset 11 quebra o simplificador, e o `onnx2ncnn` transforma o shuffle de canais em camadas `Shape`. O NCNN não executa esse grafo: o `ncnnoptimize` avisa `network graph not ready` e o `ncnn2table` recusa o arquivo.

## Arquivos em `optimization/out`

| Arquivo | Papel |
| --- | --- |
| `trena.pt` | TorchScript intermediário do PNNX |
| `trena.param` e `trena.bin` | Rede fp32, antes do optimize |
| `trena-opt.param` e `trena-opt.bin` | Rede fp32 otimizada, entrada da calibração |
| `trena.table` | Estatística da calibração |
| `trena-int8.param` e `trena-int8.bin` | Modelo quantizado. Os dois vão juntos para a placa |

A entrada do modelo int8 se chama `in0` e a saída `out0`. O pré-processamento é BGR 320×320, com `mean=[103.53,116.28,123.675]` e `norm=[0.017429,0.017507,0.017125]`, lidos de `trena.yml`.

## Executar no PC

A venv do projeto fica em `vision/.venv`. Se o `activate` ainda apontar para um caminho antigo, `python` cai no pyenv e o `torch` some. Recarregue a venv depois de qualquer mudança de pasta:

```bash
cd vision
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install pnnx
```

O PyTorch não está no `requirements.txt`. Nesta máquina a venv já tem o `torch` 2.4.1 com CUDA. O clone do NanoDet precisa existir em `third_party/nanodet`.

O NCNN é compilado no PC. Neste i5-8300H o `-j` sem número mata o `cc1plus` por falta de RAM (`Killed signal terminated program cc1plus`): a CPU não tem AVX-512, FMA4 nem XOP, e cada variante dessas ocupa muita memória. O build que funcionou desliga essas variantes e usa dois processos:

```bash
git clone --recursive https://github.com/Tencent/ncnn.git
cd ncnn
git checkout 24ea07e87f544a3fbc59980b57885a92c75f2d24
cd ..
cmake -S ncnn -B ncnn/build -DCMAKE_BUILD_TYPE=Release -DNCNN_VULKAN=OFF \
    -DNCNN_AVX512=OFF -DNCNN_AVX512VNNI=OFF -DNCNN_AVX512BF16=OFF \
    -DNCNN_AVX512FP16=OFF -DNCNN_AVXVNNI=OFF -DNCNN_AVXVNNIINT8=OFF \
    -DNCNN_AVXNECONVERT=OFF -DNCNN_FMA4=OFF -DNCNN_XOP=OFF \
    -DNCNN_BUILD_TESTS=OFF -DNCNN_BUILD_EXAMPLES=OFF \
    -DNCNN_BUILD_BENCHMARK=OFF
cmake --build ncnn/build -j2
```

As fotos de calibração são frames da trena, de preferência da mesma câmera. O padrão é `get_data/dataset/images`.

```bash
source .venv/bin/activate
python optimization/quantize_ncnn.py --ncnn-dir ncnn --images get_data/dataset/images
```

`--ncnn-dir` aponta para o clone quando `onnx2ncnn` não está no `PATH`. O script procura `ncnnoptimize`, `ncnn2table` e `ncnn2int8` em `ncnn/build/tools`.

## O que vai para a placa

No PC, o fp32 reproduz o score do PyTorch. O int8, nas mesmas fotos, ficou com score médio 0,20 e não passou do corte `SCORE_MIN` 0,5, então não é o modelo do robô.

Copiar `trena-opt.param` e `trena-opt.bin` e rodar na Raspberry está em [run/README.md](../run/README.md).
