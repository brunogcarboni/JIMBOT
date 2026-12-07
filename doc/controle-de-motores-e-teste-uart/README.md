# ⚙️ Controle de Motores e Testes de Comunicação UART (AntMiner & TB6560)

## 📑 Sumário

- [Visão Geral da Cadeia de Controle](#-visão-geral-da-cadeia-de-controle)
- [1. Carregando o Firmware na Placa AntMiner via XSCT](#1-carregando-o-firmware-na-placa-antminer-via-xsct)
- [2. Mapeamento Físico dos Conectores J7/J8 (Drivers TB6560)](#2-mapeamento-físico-dos-conectores-j7j8-drivers-tb6560)
- [3. Protocolo Serial UART e Estados dos Motores](#3-protocolo-serial-uart-e-estados-dos-motores)
- [4. Teste Isolado de Comandos UART (`r`, `e`, `d`, `p`)](#4-teste-isolado-de-comandos-uart-r-e-d-p)
- [5. Verificação Elétrica nos Conectores J7/J8 e Registrador AXI](#5-verificação-elétrica-nos-conectores-j7j8-e-registrador-axi)

---

## 🔄 Visão Geral da Cadeia de Controle

A arquitetura de acionamento dos motores de passo (controlados por drivers **TB6560**) utiliza a comunicação serial entre o Raspberry Pi 3 e o SoC Zynq-7000 da placa AntMiner seguindo o fluxo:

`Raspberry Pi 3 (/dev/serial0 @ 115200 baud)` ➜ `UART 1 (Zynq PS - ARM)` ➜ `Barramento AXI GPIO (0x41200000)` ➜ `Lógica Programável (FPGA PL - 4 estados)` ➜ `Conectores J7 e J8 (Drivers TB6560)`

> [!NOTE]
> Para detalhes completos da configuração do Vivado (`project_1.xpr`), código Verilog (`motor.v`), projeto Vitis (`jimbot_motor_test`) e código-fonte em C (`main.c`), consulte [Hardware FPGA (Vivado) e Firmware Bare-Metal ARM (Vitis)](../fpga-e-firmware/README.md).

---

## 1. Carregando o Firmware na Placa AntMiner via XSCT

1. Ligue a alimentação da placa AntMiner (**12V**) e do Raspberry Pi 3 (**5V**).

   ![Fonte de 12 V ligada à AntMiner pelo breakout, com Platform Cable USB e pontas de prova](../../images/font-miner-connect.jpeg)

   *Fonte de 12 V ligada à AntMiner (cabos amarelo/preto no breakout), Xilinx Platform Cable USB no JTAG e pontas de prova para conferir **J7**/**J8**.*

2. No terminal do PC Ubuntu conectado via JTAG à AntMiner, execute o script XSCT para carregar o bitstream de 4 estados na FPGA e o executável `jimbot_motor_test.elf` (que escuta os comandos na UART) no processador ARM:

```bash
xsct run_jimbot.tcl
```

O script `/home/user/jimbot_script/run_jimbot.tcl` automatiza o reset do APU, a inicialização dos clocks e periféricos (`ps7_init`), a gravação do bitstream `design_1_wrapper.bit`, a liberação do clock `FCLK_CLK0` (`ps7_post_config`) e a execução do executável `jimbot_motor_test.elf` no núcleo ARM #0 (veja o código completo em [Hardware FPGA e Firmware](../fpga-e-firmware/README.md#4-script-de-carregamento-e-execução-via-jtagxsct-run_jimbottcl)).

> [!TIP]
> **Verificação inicial:** O XSCT deve concluir o download do bitstream e do arquivo `.elf` sem erros. Com o osciloscópio ou multímetro nos conectores **J7** e **J8**, confirme que a placa inicia no estado seguro de parada (**Stop**), com ambos os sinais de clock (`w1_clk_0` no pino `T20` e `w2_clk_0` no pino `Y19`) em **`0 V`**.

---

## 2. Mapeamento Físico dos Conectores J7/J8 (Drivers TB6560)

Todos os sinais de saída são configurados em **`LVCMOS33` (3.3 V)** no arquivo `pins.xdc`:

| Porta Lógica (FPGA) | Conector AntMiner | Pino FPGA | Sinal no Driver TB6560 | Observação |
| :--- | :---: | :---: | :--- | :--- |
| `w1_en_0` | **J7** (`plMiner6`) | `V20` | `EN+` (Roda 1) | Fixo em `0 V` (ativo em nível baixo) |
| `w1_cw_0` | **J7** (`plMiner6`) | `W20` | `CW+` (Roda 1) | Direção (`0 V` = CW, `3.3 V` = CCW) |
| `w1_clk_0` | **J7** (`plMiner6`) | `T20` | `CLK+` (Roda 1) | Trem de pulsos `2 kHz` ou `0 V` (Stop) |
| `w2_en_0` | **J8** (`plMiner7`) | `V16` | `EN+` (Roda 2) | Fixo em `0 V` (ativo em nível baixo) |
| `w2_cw_0` | **J8** (`plMiner7`) | `W16` | `CW+` (Roda 2) | Direção (`0 V` = CW, `3.3 V` = CCW) |
| `w2_clk_0` | **J8** (`plMiner7`) | `Y19` | `CLK+` (Roda 2) | Trem de pulsos `2 kHz` ou `0 V` (Stop) |

> [!NOTE]
> Todos os pinos negativos dos drivers TB6560 (`EN-`, `CW-`, `CLK-`) devem ser conectados ao **GND** dos conectores J7 e J8 (pinos 10, 13 e 14).

---

## 3. Protocolo Serial UART e Estados dos Motores

O firmware executado no ARM (`main.c`) aguarda bytes ASCII individuais a **`115200` baud** pela interface serial e aciona os sinais de clock (`CLK`) e sentido de rotação (`CW`) das duas rodas nos conectores **J7** e **J8**:

| Caractere ASCII | Comando / Estado | `w1_cw` (Pino `W20`) | `w2_cw` (Pino `W16`) | `w1_clk_0` (`T20`) e `w2_clk_0` (`Y19`) |
| :-------------: | :--------------: | :------------------: | :------------------: | :-------------------------------------: |
| `'r'`           | **Frente** (Reto)| `0 V`                | `3.3 V`              | Pulsando a **`2 kHz`**                  |
| `'e'`           | **Esquerda**     | `3.3 V`              | `3.3 V`              | Pulsando a **`2 kHz`**                  |
| `'d'`           | **Direita**      | `0 V`                | `0 V`                | Pulsando a **`2 kHz`**                  |
| `'p'`           | **Parado** (Stop)| —                    | —                    | Caem imediatamente para **`0 V`**       |

---

## 4. Teste Isolado de Comandos UART (`r`, `e`, `d`, `p`)

Antes de iniciar o modelo de câmera e visão computacional, execute o script abaixo diretamente no terminal do Raspberry Pi 3 para testar e isolar toda a cadeia de hardware (`Pi → UART → ARM → AXI → FPGA`):

> [!NOTE]
> Caso a biblioteca `pyserial` esteja instalada dentro do ambiente virtual Python (`.venv` em `vision/run`), ative-o primeiro executando `source .venv/bin/activate` (a partir de `vision/run`).

```bash
python3 -c '
import serial, time
s = serial.Serial("/dev/serial0", 115200, timeout=0)
for cmd, name in [("r", "Forward"), ("e", "Left"), ("d", "Right"), ("p", "Stop")]:
    print(f"Sending {cmd} ({name})", flush=True)
    s.write(cmd.encode("ascii"))
    s.flush()
    time.sleep(2)
s.close()
'
```

Durante a execução, cada estado será mantido por 2 segundos antes de avançar para o próximo e finalizar no estado de parada (`'p'`).

---

## 5. Verificação Elétrica nos Conectores J7/J8 e Registrador AXI

- **Com osciloscópio ou motores TB6560 conectados:** Observe a transição imediata dos níveis de tensão em `W20` e `W16` (`0 V` ou `3.3 V`) e o trem de pulsos de `2 kHz` em `T20` e `Y19` a cada comando impresso no terminal do Raspberry Pi.
- **Inspeção via barra AXI no XSCT (caso necessário depurar):**
  Enviando apenas o comando `'r'` (sem enviar `'p'` em seguida), é possível consultar o valor escrito pelo ARM no periférico AXI GPIO executando no terminal XSCT:
  ```tcl
  mrd -force 0x41200000
  ```
  O retorno `00000003` confirma que o byte foi recebido via UART 1 pelo ARM e repassado ao hardware da FPGA.

---

[⬅️ Anterior: Hardware FPGA (Vivado) e Firmware Bare-Metal ARM (Vitis)](../fpga-e-firmware/README.md) | [🏠 Índice da Documentação](../README.md) | [Próximo: Pipeline de Visão Computacional em Tempo Real ➡️](../pipeline-de-visao-computacional/README.md)

