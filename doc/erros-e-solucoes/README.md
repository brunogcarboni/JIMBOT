# 🛠️ Erros e Soluções (Troubleshooting)

## 📑 Sumário

- [1. Acessando a FPGA e usando o ARM como fonte de clock](#1-acessando-a-fpga-e-usando-o-arm-como-fonte-de-clock)
- [2. Erro: `/dev/serial0: No such file or directory`](#2-erro-devserial0-no-such-file-or-directory)
- [3. Erro: Imagem de vídeo corrompida (padrão colorido / glitch na UI) após editar `config.txt`](#3-erro-imagem-de-vídeo-corrompida-padrão-colorido--glitch-na-ui-após-editar-configtxt)
- [4. Erro: `/dev/serial0` aponta para `ttyS0` em vez de `ttyAMA0` (Erro de sintaxe `[pi5}` no `config.txt`)](#4-erro-devserial0-aponta-para-ttys0-em-vez-de-ttyama0-erro-de-sintaxe-pi5-no-configtxt)
- [5. Aviso: `Unit hciuart.service does not exist`](#5-aviso-unit-hciuartservice-does-not-exist)
- [6. Erro: `ModuleNotFoundError: No module named 'cv2'` ao executar `main.py`](#6-erro-modulenotfounderror-no-module-named-cv2-ao-executar-mainpy)
- [7. Pinos da AntMiner (J7/J8) não respondem aos comandos UART](#7-pinos-da-antminer-j7j8-não-respondem-aos-comandos-uart)

---

## 1. Acessando a FPGA e usando o ARM como fonte de clock

1. Dentro do diretório do Vivado, abra um terminal, digite `xsct` e pressione `Enter`.

2. Em seguida:
    ```shell
    connect
    targets -set -filter {name =~ "ARM*#0"}
    rst -processor
    ```
    
3. Por fim, **ainda dentro do prompt `xsct%`** (não em um terminal bash comum), navegue até a pasta gerada do IP `processing_system7` (ex.: `cd /home/user/vivado_projects/{vivados_prj_name}.gen/sources_1/bd/{bd_name}/ip/{bd_name}_processing_system7_0_0/`) e execute:

    ```tcl
    source ps7_init.tcl
    ps7_init
    ps7_post_config
    ```
Esses comandos reiniciam o núcleo ARM dentro do SoC Zynq (evitando o *kernel panic* do sistema Bitmain de fábrica que interrompe o `FCLK_CLK0`) e habilitam o clock de `50 MHz` para a FPGA.

> [!TIP]
> No projeto final de controle dos motores, toda essa sequência (incluindo reset do APU, gravação do bitstream `.bit` e download do `.elf`) foi automatizada no script [`run_jimbot.tcl`](../fpga-e-firmware/README.md#4-script-de-carregamento-e-execução-via-jtagxsct-run_jimbottcl).

---

## 2. Erro: `/dev/serial0: No such file or directory`

### Causa
A porta serial de hardware vem desabilitada por padrão no Raspberry Pi OS (especialmente após instalar imagens recentes de 64 bits como Bookworm ou Trixie).

### Solução
1. Execute `sudo raspi-config` e navegue até **Interface Options → Serial Port**:
   - *Would you like a login shell to be accessible over serial?* → **No**
   - *Would you like the serial port hardware to be enabled?* → **Yes**
2. Abra `/boot/firmware/config.txt` (ou `/boot/config.txt` em imagens mais antigas):
   ```bash
   sudo nano /boot/firmware/config.txt
   ```
3. Certifique-se de que as diretivas abaixo estejam no final do arquivo sob a seção `[all]`:
   ```ini
   [all]
   enable_uart=1
   dtoverlay=disable-bt
   ```
4. Adicione o usuário ao grupo `dialout` e reinicie:
   ```bash
   sudo usermod -aG dialout $USER
   sudo reboot
   ```
5. Verifique novamente com `ls -l /dev/serial0`.

---

## 3. Erro: Imagem de vídeo corrompida (padrão colorido / glitch na UI) após editar `config.txt`

### Causa
Um padrão colorido ou interface gráfica distorcida logo após editar `/boot/firmware/config.txt` no Raspberry Pi 3 geralmente ocorre por:
- Erro de formatação ou linha mal posicionada dentro do `config.txt` (por exemplo, alterar acidentalmente a linha do driver de vídeo `dtoverlay=vc4-kms-v3d`);
- `enable_uart=1` reduzindo o clock da GPU do Pi 3 caso `dtoverlay=disable-bt` tenha sido colocado sob um cabeçalho de seção incorreto;
- Cabo HDMI mal encaixado ou subtensão na fonte de alimentação de 5V.

### Soluções (Mesmo sem acesso visual à interface gráfica ou sem `jimbot.local`)

1. **Reconectar o cabo HDMI:** Desconecte e conecte firmemente ambas as pontas do cabo HDMI.
2. **Alternativa 1 — Editar o `config.txt` diretamente no PC Ubuntu (via cartão MicroSD):**
   - Desligue a alimentação de 5V do Raspberry Pi, remova o cartão MicroSD e insira-o no leitor do PC Ubuntu.
   - Abra a partição `bootfs` montada em `/media/$USER/bootfs/config.txt`:
     ```bash
     nano /media/$USER/bootfs/config.txt
     ```
   - Verifique se `dtoverlay=vc4-kms-v3d` está intacto e corrija eventuais erros de sintaxe (ou comente temporariamente `#enable_uart=1` e `#dtoverlay=disable-bt` para isolar a causa). Desmonte com `sudo umount /media/$USER/bootfs`.
3. **Alternativa 2 — Mudar para um Console de Texto (TTY) diretamente no Pi:**
   - Caso haja um teclado USB conectado ao Pi e o problema seja apenas no ambiente gráfico, pressione **`Ctrl + Alt + F2`** (ou `Ctrl + Alt + F3`) para abrir um terminal em modo texto puro, faça login e edite `/boot/firmware/config.txt`.
4. **Alternativa 3 — Acessar via SSH descobrindo o IP diretamente:**
   - Via Wi-Fi: `sudo nmap -sn 192.168.4.0/24` (ajustando para a sua sub-rede).
   - Via Cabo Ethernet direto no Ubuntu (modo compartilhado): `ip neigh | grep 10.42.0` e conecte via `ssh jimbot@10.42.0.<X>`.
5. **Verificar subtensão (Undervoltage) ou driver KMS:**
   - Execute `vcgencmd get_throttled`. Se retornar algo diferente de `throttled=0x0`, utilize uma fonte de 5V / 2.5A+ mais forte.
   - Se retornar `throttled=0x0` e o problema persistir, altere `dtoverlay=vc4-kms-v3d` para `dtoverlay=vc4-fkms-v3d` no `config.txt` e reinicie.

---

## 4. Erro: `/dev/serial0` aponta para `ttyS0` em vez de `ttyAMA0` (Erro de sintaxe `[pi5}` no `config.txt`)

### Sintoma
Ao executar `ls -l /dev/serial0`, o terminal retorna `/dev/serial0 -> ttyS0` (a mini-UART dependente de clock de software) em vez de `/dev/serial0 -> ttyAMA0` (a UART de hardware dedicada).

Ao inspecionar as seções do arquivo com:
```bash
grep -nE "^\[|uart|disable-bt|miniuart-bt" /boot/firmware/config.txt
```
A saída revelou:
```text
42:[cm4]
48:[cm5]
51:[pi5}
54:[all]
55:enable_uart=1
```

### Causa
Duas falhas simultâneas no `/boot/firmware/config.txt`:
1. A linha `dtoverlay=disable-bt` estava ausente.
2. Havia um erro de digitação na linha 51 (`[pi5}` fechado com chave `}` em vez de colchete `]`), fazendo com que o bootloader do Raspberry Pi interpretasse incorretamente as seções abaixo dele.

### Solução
1. Abra `/boot/firmware/config.txt`:
   ```bash
   sudo nano /boot/firmware/config.txt
   ```
2. Corrija `[pi5}` para **`[pi5]`** e adicione `dtoverlay=disable-bt` logo abaixo de `enable_uart=1` dentro da seção `[all]`:
   ```ini
   [pi5]
   [all]
   enable_uart=1
   dtoverlay=disable-bt
   ```
3. Confirme também em `/boot/firmware/cmdline.txt` que não há `console=serial0,115200` ou `console=ttyAMA0,115200`.
4. Salve, execute `sudo reboot` e confirme com `ls -l /dev/serial0` que agora retorna `/dev/serial0 -> ttyAMA0`.

---

## 5. Aviso: `Unit hciuart.service does not exist`

### Sintoma
Ao executar `sudo systemctl disable hciuart`, o terminal retorna:
```console
Unit hciuart.service does not exist
```

### Causa e Solução
Esse comportamento é completamente normal nas versões mais recentes do Raspberry Pi OS (**Bookworm** e **Trixie**). O serviço `hciuart.service` não existe mais nessas versões, e a diretiva `dtoverlay=disable-bt` no `/boot/firmware/config.txt` já desativa o hardware Bluetooth antes mesmo do kernel Linux inicializar. Basta ignorar a mensagem e prosseguir com o `sudo reboot`.

---

## 6. Erro: `ModuleNotFoundError: No module named 'cv2'` ao executar `main.py`

### Causa
Ocorre quando o OpenCV não está instalado ou quando o `main.py` é executado por um **interpretador Python diferente** daquele onde o pacote `cv2` está visível — muito comum ao utilizar `sudo python main.py` (o `sudo` redefine o `PATH` e ignora a `.venv` ativa) ou quando a `.venv` foi criada sem acesso aos pacotes do sistema (`--system-site-packages`).

> [!IMPORTANT]
> No Raspberry Pi 3 (CPU Cortex-A53), instale o OpenCV preferencialmente via `apt` (`sudo apt install -y python3-opencv`) em vez de `pip install opencv-python`, pois pacotes wheel recentes do pip frequentemente falham com erro de `Illegal instruction`.

### Solução

1. **Caso o OpenCV já esteja instalado na `.venv` (ex.: `python -c "import cv2; print(cv2.__version__)"` imprime a versão normalmente), chame o binário Python da `.venv` (localizada dentro de `vision/run/.venv`) de forma explícita:**
   - **Modo `fp32` (utilizado na prática):**
     ```bash
     .venv/bin/python main.py --mode fp32 --no-display
     ```
   - **Modo NCNN `int8`:**
     ```bash
     .venv/bin/python main.py --mode int8 --no-display
     ```
   *(Se precisar usar `sudo` temporariamente para acessar `/dev/serial0`, mantenha o caminho explícito: `sudo .venv/bin/python main.py --mode fp32 --no-display`).*

2. **Caso o OpenCV esteja instalado no Python do sistema (`apt`), mas invisível dentro da `.venv`:**
   - Instale o pacote do sistema (se ainda não estiver instalado):
     ```bash
     sudo apt update
     sudo apt install -y python3-opencv
     ```
   - Habilite o acesso aos pacotes do sistema diretamente no arquivo `pyvenv.cfg` da `.venv`:
     ```bash
     sed -i 's/include-system-site-packages = false/include-system-site-packages = true/' .venv/pyvenv.cfg
     ```
   - Verifique com `python -c "import cv2, serial; print('OK')"`.

3. **Para inspecionar qual binário Python possui o `cv2` instalado:**
   ```bash
   which python
   which python3
   python -c "import sys, cv2; print(sys.executable); print(cv2.__file__)"
   ```

---

## 7. Pinos da AntMiner (J7/J8) não respondem aos comandos UART

### Sintoma
O script Python envia os caracteres pela serial sem exibir erros, mas os pinos de saída de clock e direção nos conectores J7 e J8 da AntMiner permanecem em `0 V`.

### Diagnóstico e Solução
1. **Erro de `Permission denied` em `/dev/serial0`:** Verifique se o seu usuário pertence ao grupo `dialout` executando `groups` (caso contrário, rode `sudo usermod -aG dialout $USER` e reinicie).
2. **Fios TX e RX invertidos:** Desligue ambas as placas, inverta os jumpers `TX` e `RX` em uma das extremidades, ligue as placas novamente, recarregue o firmware com `xsct run_jimbot.tcl` e repita o teste serial.
3. **Verificar via XSCT se o processador ARM da AntMiner recebeu o byte via UART 1:**
   - Envie apenas o caractere `'r'` (Frente) a partir do Raspberry Pi (sem enviar `'p'` depois).
   - No terminal XSCT no PC Ubuntu, leia o registrador AXI GPIO diretamente:
     ```tcl
     mrd -force 0x41200000
     ```
   - **Leitura `00000003`:** Confirma que a UART 1 e o código em C no ARM receberam e processaram o comando com sucesso.
   - **Leitura `00000000`:** Indica que o byte nunca chegou à UART 1 da AntMiner (verifique a fiação física nos pinos 8, 10 e 6 do Pi e o mapeamento `/dev/serial0 -> ttyAMA0`).

---

[⬅️ Anterior: Pipeline de Visão Computacional em Tempo Real](../pipeline-de-visao-computacional/README.md) | [🏠 Índice da Documentação](../README.md)