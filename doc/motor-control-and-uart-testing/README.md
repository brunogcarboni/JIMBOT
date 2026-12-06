# ⚙️ Controle de Motores e Testes de Comunicação UART (AntMiner & TB6560)

## 📑 Sumário

- [Visão Geral da Cadeia de Controle](#-visão-geral-da-cadeia-de-controle)
- [1. Carregando o Firmware na Placa AntMiner via XSCT](#1-carregando-o-firmware-na-placa-antminer-via-xsct)
- [2. Protocolo Serial UART e Estados dos Motores](#2-protocolo-serial-uart-e-estados-dos-motores)
- [3. Teste Isolado de Comandos UART (`r`, `e`, `d`, `p`)](#3-teste-isolado-de-comandos-uart-r-e-d-p)
- [4. Verificação Elétrica nos Conectores J7/J8 e Registrador AXI](#4-verificação-elétrica-nos-conectores-j7j8-e-registrador-axi)

---

## 🔄 Visão Geral da Cadeia de Controle

A arquitetura de acionamento dos motores de passo (controlados por drivers **TB6560**) utiliza a comunicação serial entre o Raspberry Pi 3 e o SoC Zynq-7000 da placa AntMiner seguindo o fluxo:

`Raspberry Pi 3 (/dev/serial0 @ 115200 baud)` ➜ `UART 1 (Zynq PS - ARM)` ➜ `Barramento AXI GPIO (0x41200000)` ➜ `Lógica Programável (FPGA PL - 4 estados)` ➜ `Conectores J7 e J8 (Drivers TB6560)`

---

## 1. Carregando o Firmware na Placa AntMiner via XSCT

1. Ligue a alimentação da placa AntMiner (**12V**) e do Raspberry Pi 3 (**5V**).
2. No terminal do PC Ubuntu conectado via JTAG à AntMiner, execute o script XSCT para carregar o bitstream de 4 estados na FPGA e o executável `jimbot_motor_test.elf` (que escuta os comandos na UART) no processador ARM:

```bash
xsct run_jimbot.tcl
```

> [!TIP]
> **Verificação inicial:** O XSCT deve concluir o download do bitstream e do arquivo `.elf` sem erros. Com o osciloscópio ou multímetro nos conectores **J7** e **J8**, confirme que a placa inicia no estado seguro de parada (**Stop**), com ambos os sinais de clock (`w1_clk_0` no pino `T20` e `w2_clk_0` no pino `Y19`) em **`0 V`**.

---

## 2. Protocolo Serial UART e Estados dos Motores

O firmware executado no ARM (`main.c`) aguarda bytes ASCII individuais a **`115200` baud** pela interface serial e aciona os sinais de clock (`CLK`) e sentido de rotação (`CW`) das duas rodas nos conectores **J7** e **J8**:

| Caractere ASCII | Comando / Estado | `w1_cw` (Pino `W20`) | `w2_cw` (Pino `W16`) | `w1_clk_0` (`T20`) e `w2_clk_0` (`Y19`) |
| :-------------: | :--------------: | :------------------: | :------------------: | :-------------------------------------: |
| `'r'`           | **Frente** (Reto)| `0 V`                | `3.3 V`              | Pulsando a **`2 kHz`**                  |
| `'e'`           | **Esquerda**     | `3.3 V`              | `3.3 V`              | Pulsando a **`2 kHz`**                  |
| `'d'`           | **Direita**      | `0 V`                | `0 V`                | Pulsando a **`2 kHz`**                  |
| `'p'`           | **Parado** (Stop)| —                    | —                    | Caem imediatamente para **`0 V`**       |

---

## 3. Teste Isolado de Comandos UART (`r`, `e`, `d`, `p`)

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

## 4. Verificação Elétrica nos Conectores J7/J8 e Registrador AXI

- **Com osciloscópio ou motores TB6560 conectados:** Observe a transição imediata dos níveis de tensão em `W20` e `W16` (`0 V` ou `3.3 V`) e o trem de pulsos de `2 kHz` em `T20` e `Y19` a cada comando impresso no terminal do Raspberry Pi.
- **Inspeção via barra AXI no XSCT (caso necessário depurar):**
  Enviando apenas o comando `'r'` (sem enviar `'p'` em seguida), é possível consultar o valor escrito pelo ARM no periférico AXI GPIO executando no terminal XSCT:
  ```tcl
  mrd -force 0x41200000
  ```
  O retorno `00000003` confirma que o byte foi recebido via UART 1 pelo ARM e repassado ao hardware da FPGA.

