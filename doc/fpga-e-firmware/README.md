# 🧩 Hardware FPGA (Vivado) e Firmware Bare-Metal ARM (Vitis) — AntMiner Zynq-7010

## 📑 Sumário

- [Visão Geral da Arquitetura PS + PL](#-visão-geral-da-arquitetura-ps--pl)
- [0. Pré-requisitos do Ambiente (Ubuntu 24.04 + Vivado/Vitis 2023.2)](#0-pré-requisitos-do-ambiente-ubuntu-2404--vivadovitis-20232)
- [1. Inventário de Projetos no Workspace](#1-inventário-de-projetos-no-workspace)
- [2. Projeto Final de Controle de Motores no Vivado (`project_1.xpr`)](#2-projeto-final-de-controle-de-motores-no-vivado-project_1xpr)
  - [2.1. Configuração do Projeto e do Block Design (`design_1.bd`)](#21-configuração-do-projeto-e-do-block-design-design_1bd)
  - [2.2. Código Verilog — `motor_sequencer` (`motor.v`)](#22-código-verilog--motor_sequencer-motorv)
  - [2.3. Arquivo de Constraints (`pins.xdc`) e Mapeamento Físico (J7/J8)](#23-arquivo-de-constraints-pinsxdc-e-mapeamento-físico-j7j8)
  - [2.4. Exportação da Plataforma de Hardware (`.xsa` e `.bit`)](#24-exportação-da-plataforma-de-hardware-xsa-e-bit)
- [3. Firmware Bare-Metal no Vitis Unified IDE 2023.2 (`vitis_workspace`)](#3-firmware-bare-metal-no-vitis-unified-ide-20232-vitis_workspace)
  - [3.1. Configuração da Plataforma (`jimbot_platform`)](#31-configuração-da-plataforma-jimbot_platform)
  - [3.2. Configuração da Aplicação (`jimbot_motor_test`)](#32-configuração-da-aplicação-jimbot_motor_test)
  - [3.3. Código C do Firmware (`main.c`)](#33-código-c-do-firmware-mainc)
- [4. Script de Carregamento e Execução via JTAG/XSCT (`run_jimbot.tcl`)](#4-script-de-carregamento-e-execução-via-jtagxsct-run_jimbottcl)
- [5. Projetos Intermediários e Protótipos de Validação](#5-projetos-intermediários-e-protótipos-de-validação)
  - [5.1. Teste de LED e Validação de Pinos do J8 (`antminer_blink-led_prj.xpr`)](#51-teste-de-led-e-validação-de-pinos-do-j8-antminer_blink-led_prjxpr)
  - [5.2. Protótipo Inicial de IP AXI4-Lite Customizado (`ip_repo/stepper_controller_1_0`)](#52-protótipo-inicial-de-ip-axi4-lite-customizado-ip_repostepper_controller_1_0)

---

## 🏗️ Visão Geral da Arquitetura PS + PL

O sistema embarcado da placa **AntMiner ControlBoard (`XC7Z010_V1.0` — Xilinx Zynq-7010)** divide as responsabilidades entre o **Processing System (PS — ARM Cortex-A9)** e a **Programmable Logic (PL — FPGA Artix-7)**:

```mermaid
flowchart LR
    RPi["Raspberry Pi 3 (/dev/serial0 @ 115200 baud)"] -->|"UART 1 (J12: MIO 48/49)"| ARM["Zynq PS: ARM Cortex-A9 (main.c)"]
    ARM -->|"M_AXI_GP0 -> AXI Interconnect"| GPIO["AXI GPIO (0x41200000, 2-bit out)"]
    GPIO -->|"cmd[1:0]"| FPGA["Zynq PL: motor_sequencer (motor.v, 50 MHz -> 2 kHz)"]
    FPGA -->|"w1_en, w1_cw, w1_clk (J7)"| TB1["Driver TB6560 — Roda 1"]
    FPGA -->|"w2_en, w2_cw, w2_clk (J8)"| TB2["Driver TB6560 — Roda 2"]
```

- **ARM Cortex-A9 (PS — Bare-Metal via Vitis):** Executa `jimbot_motor_test.elf`, lê caracteres ASCII enviados pelo Raspberry Pi 3 via **UART 1** (`0xE0001000`, `115200` baud) e escreve um código de comando de 2 bits no periférico **AXI GPIO** (`0x41200000`).
- **FPGA (PL — Vivado):** Executa o módulo Verilog `motor_sequencer`, alimentado pelo clock `FCLK_CLK0` de `50 MHz` vindo do PS. Ele gera em hardware puro uma onda quadrada contínua de **`2 kHz`** para os pulsos de passo (`CLK`), habilita os drivers (`EN` ativo em nível baixo) e controla os sinais de sentido (`CW`) e o *gating* do clock nos conectores **J7** e **J8**.

> [!TIP]
> Para testar a comunicação UART em bancada e validar os sinais elétricos nos conectores J7/J8 após gravar o hardware e o firmware, consulte [Controle de Motores e Testes de Comunicação UART](../controle-de-motores-e-teste-uart/README.md).

---

## 0. Pré-requisitos do Ambiente (Ubuntu 24.04 + Vivado/Vitis 2023.2)

- **Bibliotecas legadas no Ubuntu 24.04 (`noble`):** Os pacotes `libncurses5` e `libtinfo5` exigidos pelo instalador da Xilinx foram removidos do Ubuntu 24.04. Instale as versões 6 e crie os links simbólicos antes de executar o instalador:
  ```bash
  sudo apt update
  sudo apt install libncurses6 libncurses-dev libncursesw6 libtinfo6
  sudo ln -s /usr/lib/x86_64-linux-gnu/libtinfo.so.6 /usr/lib/x86_64-linux-gnu/libtinfo.so.5
  sudo ln -s /usr/lib/x86_64-linux-gnu/libncurses.so.6 /usr/lib/x86_64-linux-gnu/libncurses.so.5
  ```
- **Instalação enxuta:** No instalador unificado da Xilinx (**Vitis + Vivado 2023.2**), desmarque todas as famílias de dispositivos **exceto `Zynq-7000`** para reduzir o espaço em disco. Caso a partição `/` não tenha espaço suficiente, instale em uma partição maior (ex.: `/home/user/Applications/Xilinx`).
- **Drivers do cabo JTAG (Xilinx Platform Cable USB):** Após instalar, registre os drivers no Ubuntu:
  ```bash
  cd <DIRETORIO_XILINX>/Vivado/2023.2/data/xicom/cable_drivers/lin64/install_script/install_drivers/
  sudo ./install_drivers
  ```
- **Inicialização no terminal:** Antes de abrir o Vivado, o Vitis ou rodar `xsct`, carregue as variáveis de ambiente:
  ```bash
  source <DIRETORIO_XILINX>/Vivado/2023.2/settings64.sh
  ```

---

## 1. Inventário de Projetos no Workspace

Os diretórios de desenvolvimento de hardware e firmware utilizados no projeto são:

| Diretório / Projeto | Ferramenta | Finalidade | Status |
| :--- | :--- | :--- | :--- |
| `/home/user/vivado_projects/project_1.xpr` | Vivado 2023.2 | **Projeto final** de controle dos motores de passo (Zynq PS + AXI GPIO + `motor_sequencer` em J7/J8) | **Em produção** |
| `/home/user/vitis_workspace` (`jimbot_platform` + `jimbot_motor_test`) | Vitis Unified IDE 2023.2 | **Firmware bare-metal em C** para o ARM Cortex-A9 (leitura UART 1 → escrita AXI GPIO) | **Em produção** |
| `/home/user/jimbot_script/run_jimbot.tcl` | XSCT (Xilinx 2023.2) | Script automatizado para inicializar o Zynq, gravar o bitstream `.bit` e executar o `.elf` via JTAG | **Em produção** |
| `/home/user/vivado_projects/antminer_blink-led_prj.xpr` | Vivado 2023.2 | Projeto de *bring-up* inicial: piscar o LED D6 (`M17`) e validar tensões nos pinos do conector J8 com multímetro | Protótipo concluído |
| `/home/user/vivado_projects/ip_repo/stepper_controller_1_0` | Vivado 2023.2 | Protótipo inicial de IP AXI4-Lite customizado com 4 registradores (`slv_reg0`–`slv_reg3`) e 3 estados | Substituído por `axi_gpio_0` + `motor.v` |
| `/home/user/vivado_projects/project1/project_1.xpr` | Vivado 2023.2 | Projeto inicial vazio (`main.v` sem conteúdo) | Não utilizado |

---

## 2. Projeto Final de Controle de Motores no Vivado (`project_1.xpr`)

### 2.1. Configuração do Projeto e do Block Design (`design_1.bd`)

- **Ferramenta:** Xilinx Vivado `2023.2`
- **Dispositivo alvo (Part):** `xc7z010clg400-1` (Zynq-7010 da controladora AntMiner S9)
- **Top-level:** `design_1_wrapper` (gerado via *Create HDL Wrapper* sobre o Block Design `design_1.bd`)

O Block Design `design_1.bd` é composto por **5 blocos principais**:

1. **`processing_system7_0` (`xilinx.com:ip:processing_system7:5.5`) — ZYNQ7 Processing System**
   - **APU (ARM Cortex-A9):** `666.67 MHz`
   - **DDR3:** `533.33 MHz`, faixa de endereçamento `0x00000000`–`0x1FFFFFFF` (512 MB), interface externa `DDR` e `FIXED_IO` criadas via *Run Block Automation*.
   - **Clock para a PL:** `FCLK_CLK0` habilitado em **`50 MHz`** (`PCW_CLK0_FREQ = 50000000`).
   - **Interface AXI:** `M_AXI_GP0` habilitada (endereçamento `0x40000000`–`0x7FFFFFFF`), com `M_AXI_GP0_ACLK` ligado ao `FCLK_CLK0`.
   - **UART 1 habilitada:** `PCW_EN_UART1 = 1`, roteada em **MIO 48 (TX) e MIO 49 (RX)** (`PCW_UART1_UART1_IO = "MIO 48 .. 49"`), clock periférico de `100 MHz`, endereço base `0xE0001000` (conectada fisicamente ao header **J12** de 3 pinos da AntMiner). `UART 0` permanece desabilitada.
   - **GPIO MIO habilitado:** `PCW_EN_GPIO = 1` / `PCW_GPIO_MIO_GPIO_ENABLE = 1`, padrão `LVCMOS 3.3V` nos pinos MIO.

2. **`axi_gpio_0` (`xilinx.com:ip:axi_gpio:2.0`) — Ponte ARM → FPGA**
   - **Configuração:** Canal único, **somente saída** (`C_ALL_OUTPUTS = 1`, `C_ALL_INPUTS = 0`), largura de **2 bits** (`C_GPIO_WIDTH = 2`).
   - **Mapa de memória (Address Editor):** Endereço base **`0x41200000`**, faixa de `64K` (`SEG_axi_gpio_0_Reg`).
   - **Conexão:** Saída `gpio_io_o[1:0]` ligada diretamente à entrada `cmd[1:0]` do bloco `motor_sequencer_0`.

3. **`ps7_0_axi_periph` (`xilinx.com:ip:axi_interconnect:2.1`)**
   - Gerado automaticamente pelo *Run Connection Automation* (com conversor interno `auto_pc` de `AXI3` para `AXI4LITE`), ligando `processing_system7_0/M_AXI_GP0` ao `axi_gpio_0/S_AXI`.

4. **`rst_ps7_0_50M` (`xilinx.com:ip:proc_sys_reset:5.0`)**
   - Sincroniza o reset `FCLK_RESET0_N` do Zynq no domínio de `50 MHz` (`FCLK_CLK0`) e distribui `peripheral_aresetn` para o `ps7_0_axi_periph` e o `axi_gpio_0`.

5. **`motor_sequencer_0` (`xilinx.com:module_ref:motor_sequencer:1.0`) — Módulo Verilog Customizado**
   - Adicionado ao Block Design via *Add Module* a partir de `project_1.srcs/sources_1/new/motor.v`.
   - **Entradas:** `clk_50mhz` (conectado a `FCLK_CLK0`) e `cmd[1:0]` (conectado a `axi_gpio_0/gpio_io_o`).
   - **Saídas externas (*Make External*):** `w1_en_0`, `w1_cw_0`, `w1_clk_0`, `w2_en_0`, `w2_cw_0`, `w2_clk_0`.

---

### 2.2. Código Verilog — `motor_sequencer` (`motor.v`)

Localização: `/home/user/vivado_projects/project_1.srcs/sources_1/new/motor.v`

O módulo divide o clock de `50 MHz` por `25.000` (alternando `step_pulse` a cada `12.500` ciclos, contador `0..12499`) para gerar uma onda quadrada de **`2 kHz`** com *duty cycle* de 50%. Em seguida, decodifica o barramento `cmd[1:0]` vindo do `axi_gpio_0`:

- `2'd0` (`'p'` — Parado): bloqueia os pulsos de clock (`w1_clk = 0`, `w2_clk = 0`), mantendo os motores energizados (`w1_en = 0`, `w2_en = 0`) para segurar posição.
- `2'd1` (`'e'` — Esquerda): `w1_cw = 1`, `w2_cw = 1`, ambos os clocks pulsando a `2 kHz`.
- `2'd2` (`'d'` — Direita): `w1_cw = 0`, `w2_cw = 0`, ambos os clocks pulsando a `2 kHz`.
- `2'd3` (`'r'` — Frente): `w1_cw = 0`, `w2_cw = 1` (rodas espelhadas girando em sentidos opostos nos eixos para avançar em linha reta), ambos os clocks pulsando a `2 kHz`.

```verilog
`timescale 1ns / 1ps

module motor_sequencer(
    input wire clk_50mhz,
    input wire [1:0] cmd,   // 0 = Stop ('p'), 1 = Left ('e'), 2 = Right ('d'), 3 = Forward ('r')
    // Wheel 1 (J7)
    output wire w1_en,
    output wire w1_cw,
    output wire w1_clk,
    // Wheel 2 (J8)
    output wire w2_en,
    output wire w2_cw,
    output wire w2_clk
);

    // 2 kHz Step Generator (50 MHz / 25,000 = 2 kHz)
    reg [15:0] pulse_timer = 0;
    reg step_pulse = 0;

    always @(posedge clk_50mhz) begin
        if (pulse_timer >= 12499) begin
            pulse_timer <= 0;
            step_pulse  <= ~step_pulse;
        end else begin
            pulse_timer <= pulse_timer + 1;
        end
    end

    // Decode 2-bit command from AXI GPIO
    wire cmd_stop  = (cmd == 2'd0);
    wire cmd_left  = (cmd == 2'd1);
    wire cmd_right = (cmd == 2'd2);
    wire cmd_fwd   = (cmd == 2'd3);

    // TB6560 Enable (Active-LOW: 0 keeps motors energized and holding position)
    assign w1_en = 1'b0;
    assign w2_en = 1'b0;

    // Differential steering (assumes mirrored outward-facing wheels):
    // Forward ('r'): opposite shaft rotations (w1_cw = 0, w2_cw = 1)
    // Left    ('e'): both shafts rotate same way (w1_cw = 1, w2_cw = 1)
    // Right   ('d'): both shafts rotate opposite way (w1_cw = 0, w2_cw = 0)
    // Stop    ('p'): default idle levels, clocks gated OFF
    assign w1_cw = cmd_left ? 1'b1 : 1'b0;
    assign w2_cw = (cmd_fwd || cmd_left) ? 1'b1 : 1'b0;

    // Gate the 2 kHz pulse train OFF only when stopped (cmd == 0)
    assign w1_clk = cmd_stop ? 1'b0 : step_pulse;
    assign w2_clk = cmd_stop ? 1'b0 : step_pulse;

endmodule
```

---

### 2.3. Arquivo de Constraints (`pins.xdc`) e Mapeamento Físico (J7/J8)

Localização: `/home/user/vivado_projects/project_1.srcs/constrs_1/new/pins.xdc`

```tcl
# Wheel 1 mapped to J7 (plMiner6)
# Pin 11, 12, 15
set_property PACKAGE_PIN V20 [get_ports w1_en_0] 
set_property PACKAGE_PIN W20 [get_ports w1_cw_0] 
set_property PACKAGE_PIN T20 [get_ports w1_clk_0] 

# Wheel 2 mapped to J8 (plMiner7)
# Pin 11, 12, 15
set_property PACKAGE_PIN V16 [get_ports w2_en_0] 
set_property PACKAGE_PIN W16 [get_ports w2_cw_0] 
set_property PACKAGE_PIN Y19 [get_ports w2_clk_0] 

# Set Voltage Levels
set_property IOSTANDARD LVCMOS33 [get_ports w1_*]
set_property IOSTANDARD LVCMOS33 [get_ports w2_*]
```

| Porta Lógica (Wrapper) | Conector AntMiner | Pino FPGA (Package Pin) | Sinal no Driver TB6560 | Padrão Elétrico |
| :--- | :---: | :---: | :--- | :---: |
| `w1_en_0` | **J7** (`plMiner6`) | `V20` | `EN+` (Roda 1, ativo em nível baixo) | `LVCMOS33` (3.3 V) |
| `w1_cw_0` | **J7** (`plMiner6`) | `W20` | `CW+` (Roda 1, direção) | `LVCMOS33` (3.3 V) |
| `w1_clk_0` | **J7** (`plMiner6`) | `T20` | `CLK+` (Roda 1, pulsos `2 kHz`) | `LVCMOS33` (3.3 V) |
| `w2_en_0` | **J8** (`plMiner7`) | `V16` | `EN+` (Roda 2, ativo em nível baixo) | `LVCMOS33` (3.3 V) |
| `w2_cw_0` | **J8** (`plMiner7`) | `W16` | `CW+` (Roda 2, direção) | `LVCMOS33` (3.3 V) |
| `w2_clk_0` | **J8** (`plMiner7`) | `Y19` | `CLK+` (Roda 2, pulsos `2 kHz`) | `LVCMOS33` (3.3 V) |

> [!NOTE]
> Todos os terminais negativos dos optoacopladores dos drivers TB6560 (`EN-`, `CW-`, `CLK-`) são ligados ao **GND** dos conectores J7 e J8 (pinos 10, 13 e 14). O pino `w1_clk_0` foi movido do pino `U20` (pino 15 do J7) para `T20` (pino 5 / GPIO0 do J7) durante a depuração de bancada.

---

### 2.4. Exportação da Plataforma de Hardware (`.xsa` e `.bit`)

Após concluir *Synthesis*, *Implementation* e *Generate Bitstream*:
- **Bitstream gerado:** `/home/user/vivado_projects/project_1.runs/impl_1/design_1_wrapper.bit`
- **Hardware Specification exportado (*File → Export → Export Hardware*, incluindo bitstream):** `/home/user/vivado_projects/design_1_wrapper.xsa`

---

## 3. Firmware Bare-Metal no Vitis Unified IDE 2023.2 (`vitis_workspace`)

O firmware do processador ARM foi desenvolvido em **bare-metal (`standalone`)** utilizando o **Vitis Unified IDE 2023.2** (fluxo baseado em *System Device Tree* — flag `-DSDT` — e build via CMake), com workspace em `/home/user/vitis_workspace`.

### 3.1. Configuração da Plataforma (`jimbot_platform`)

- **Tipo:** Platform Component (`EMBEDDED`, família `zynq`)
- **Arquivo XSA de entrada:** `/home/user/vivado_projects/design_1_wrapper.xsa`
- **Processadores detectados:** `ps7_cortexa9_0` e `ps7_cortexa9_1`
- **Domínios configurados:**
  - `zynq_fsbl`: domínio de boot (*First Stage Boot Loader*) em `ps7_cortexa9_0` (`standalone`).
  - `standalone_ps7_cortexa9_0`: domínio principal bare-metal (`standalone`) em `ps7_cortexa9_0`, contendo o BSP da Xilinx (`xilstandalone`, `xil`, `xiltimer`, driver `xuartps`).
- **Artefato exportado:** `/home/user/vitis_workspace/jimbot_platform/export/jimbot_platform/jimbot_platform.xpfm`

### 3.2. Configuração da Aplicação (`jimbot_motor_test`)

- **Template:** `empty_application`
- **Plataforma:** `jimbot_platform.xpfm`
- **Domínio / CPU:** `standalone_ps7_cortexa9_0` (`ps7_cortexa9_0`, ARM Cortex-A9)
- **Compilador / Flags:** `arm-none-eabi-gcc` (GCC 12.2.0 do Vitis 2023.2) com `-DSDT -mcpu=cortex-a9 -mfpu=vfpv3 -mfloat-abi=hard`
- **Bibliotecas linkadas (`CMakeLists.txt`):** `xilstandalone`, `xil`, `xiltimer`, `gcc`, `c`
- **Executável gerado:** `/home/user/vitis_workspace/jimbot_motor_test/build/jimbot_motor_test.elf`

### 3.3. Código C do Firmware (`main.c`)

Localização: `/home/user/vitis_workspace/jimbot_motor_test/src/main.c`

O firmware realiza a seguinte sequência:
1. Configura o registrador de direção (*tri-state*) do Canal 1 do AXI GPIO (`0x41200004`) como `0x0` (todos os pinos como saída) e escreve `0` em `0x41200000`, garantindo inicialização no estado seguro **Parado (`'p'`)**.
2. Inicializa o periférico **UART 1** (`0xE0001000`) usando a API `XUartPs` (com suporte condicional `#ifdef SDT` para lookup por endereço base no Vitis 2023.2), configurando **`115200` baud** e modo normal (`XUARTPS_OPER_MODE_NORMAL`). Se a inicialização falhar, permanece em loop infinito no estado seguro de parada.
3. Em loop infinito, faz *polling* no FIFO de recepção da UART 1 (`XUartPs_IsReceiveData(UART1_BASEADDR)`), lê o byte recebido (`XUartPs_ReadReg(UART1_BASEADDR, XUARTPS_FIFO_OFFSET)`) e atualiza os 2 bits inferiores do AXI GPIO (`cmd & 0x3U`) conforme o caractere ASCII (`'p'`, `'e'`, `'d'`, `'r'`), ignorando `\r`, `\n` ou ruído.

```c
#include <stdint.h>
#include "xil_io.h"
#include "xuartps.h"

#define AXI_GPIO_BASEADDR  0x41200000U
#define UART1_BASEADDR     0xE0001000U
#define UART_BAUDRATE      115200U

static XUartPs uart1;

static int init_uart1(void) {
#ifdef SDT
    XUartPs_Config *cfg = XUartPs_LookupConfig(UART1_BASEADDR);
#else
    XUartPs_Config *cfg = XUartPs_LookupConfig(XPAR_PS7_UART_1_DEVICE_ID);
#endif
    if (cfg == NULL) {
        return XST_FAILURE;
    }

    int status = XUartPs_CfgInitialize(&uart1, cfg, cfg->BaseAddress);
    if (status != XST_SUCCESS) {
        return status;
    }

    XUartPs_SetBaudRate(&uart1, UART_BAUDRATE);
    XUartPs_SetOperMode(&uart1, XUARTPS_OPER_MODE_NORMAL);
    return XST_SUCCESS;
}

static inline void set_wheel_cmd(uint32_t cmd) {
    // 0 = Stop ('p'), 1 = Left ('e'), 2 = Right ('d'), 3 = Forward ('r')
    Xil_Out32(AXI_GPIO_BASEADDR, cmd & 0x3U);
}

int main(void) {
    // Configure AXI GPIO Channel 1 as outputs and start safely Stopped
    Xil_Out32(AXI_GPIO_BASEADDR + 0x04U, 0x0U);
    set_wheel_cmd(0);

    if (init_uart1() != XST_SUCCESS) {
        while (1) {
            // Stay safely stopped if UART1 fails to initialize
        }
    }

    while (1) {
        if (XUartPs_IsReceiveData(UART1_BASEADDR)) {
            uint8_t c = XUartPs_ReadReg(UART1_BASEADDR, XUARTPS_FIFO_OFFSET);

            switch (c) {
                case 'p': set_wheel_cmd(0); break; // Stop
                case 'e': set_wheel_cmd(1); break; // Turn Left
                case 'd': set_wheel_cmd(2); break; // Turn Right
                case 'r': set_wheel_cmd(3); break; // Forward
                default:  break;                   // Ignore \r, \n, or noise
            }
        }
    }

    return 0;
}
```

---

## 4. Script de Carregamento e Execução via JTAG/XSCT (`run_jimbot.tcl`)

Localização: `/home/user/jimbot_script/run_jimbot.tcl`

Para evitar o *kernel panic* do sistema Bitmain de fábrica (que parava o clock `FCLK_CLK0` ao carregar bitstreams manualmente — veja também [Erros e Soluções](../erros-e-solucoes/README.md#1-acessando-a-fpga-e-usando-o-arm-como-fonte-de-clock)) e automatizar todo o processo de *bring-up* via JTAG (**Xilinx Platform Cable USB**), foi criado o script abaixo, executado com `xsct run_jimbot.tcl`:

```tcl
connect
targets -set -nocase -filter {name =~ "APU*"}
rst -system
targets 2
stop
targets 3
stop
source /home/user/vivado_projects/project_1.gen/sources_1/bd/design_1/ip/design_1_processing_system7_0_0/ps7_init.tcl
ps7_init
fpga -file /home/user/vivado_projects/project_1.runs/impl_1/design_1_wrapper.bit
ps7_post_config
targets 2
rst -processor
dow /home/user/vitis_workspace/jimbot_motor_test/build/jimbot_motor_test.elf
con
```

**Sequência executada pelo script:**
1. Conecta ao cabo JTAG (`connect`) e aplica um reset completo no sistema APU (`rst -system`), interrompendo os dois núcleos ARM (`targets 2` e `targets 3`, `stop`).
2. Carrega e executa `ps7_init.tcl` (`ps7_init`) para configurar PLLs, memória DDR3, MIO (incluindo UART 1) e clocks do Zynq.
3. Programa a FPGA com o bitstream `design_1_wrapper.bit` (`fpga -file ...`).
4. Executa `ps7_post_config` para remover o isolamento PS–PL e ativar o clock `FCLK_CLK0` de `50 MHz` na FPGA.
5. Reseta o núcleo ARM #0 (`targets 2`, `rst -processor`), baixa o binário `jimbot_motor_test.elf` para a RAM (`dow ...`) e inicia a execução (`con`).

---

## 5. Projetos Intermediários e Protótipos de Validação

Antes da consolidação em `project_1.xpr` + `vitis_workspace`, dois projetos intermediários foram desenvolvidos em `/home/user/vivado_projects` para validar a cadeia de ferramentas e o hardware físico da AntMiner.

### 5.1. Teste de LED e Validação de Pinos do J8 (`antminer_blink-led_prj.xpr`)

- **Block Design (`zynq.bd`):** `processing_system7_0` (`FCLK_CLK0` = `50 MHz` ligado a `M_AXI_GP0_ACLK` e `blinker_0/clk_50mhz`) + módulo `blinker_0` (`blinker.v`).
- **Objetivo:** Validar a geração de bitstream, a gravação via JTAG, a inicialização do clock via XSCT (`ps7_init` / `ps7_post_config`), o controle do LED onboard **D6** (`M17`) e a medição de níveis lógicos (`3.3 V`, `0 V` e sinais alternados) nos pinos do conector **J8 (`plMiner7`)** com multímetro/osciloscópio.

**Código Verilog (`/home/user/vivado_projects/antminer_blink-led_prj.srcs/sources_1/new/blinker.v`):**

```verilog
`timescale 1ns / 1ps

module blinker(
    input wire clk_50mhz,
    output wire led_out,
    output wire [3:0] test_pins
);
    reg [25:0] counter = 0;
    reg led_state = 0;

    always @(posedge clk_50mhz) begin
        if (counter >= 50) begin
            counter <= 0;
            led_state <= ~led_state;
        end else begin
            counter <= counter + 1;
        end
    end

    assign led_out = led_state;
    
    // Output for Multimeter testing
    assign test_pins[0] = led_state;  // Blinking (Voltage will jump)
    assign test_pins[1] = ~led_state; // Blinking inverted
    assign test_pins[2] = 1'b1;       // Always HIGH (Constant 3.3V)
    assign test_pins[3] = 1'b0;       // Always LOW (Constant 0V)
endmodule
```

**Constraints (`/home/user/vivado_projects/antminer_blink-led_prj.srcs/constrs_1/new/pins.xdc`):**

```tcl
# Existing LED
set_property PACKAGE_PIN M17 [get_ports led_out_0]
set_property IOSTANDARD LVCMOS33 [get_ports led_out_0]

# J8 plMiner7 Header Pins
set_property PACKAGE_PIN Y18 [get_ports {test_pins_0[0]}] 
set_property PACKAGE_PIN V16 [get_ports {test_pins_0[1]}] 
set_property PACKAGE_PIN W16 [get_ports {test_pins_0[2]}] 
set_property PACKAGE_PIN Y19 [get_ports {test_pins_0[3]}] 
set_property IOSTANDARD LVCMOS33 [get_ports {test_pins_0[*]}]
```

---

### 5.2. Protótipo Inicial de IP AXI4-Lite Customizado (`ip_repo/stepper_controller_1_0`)

- **Projeto:** `/home/user/vivado_projects/ip_repo/edit_stepper_controller_v1_0.xpr`
- **Objetivo:** Primeira tentativa de integração PS–PL utilizando o assistente *Create and Package New IP* do Vivado (periférico AXI4-Lite Slave de 32 bits com 4 registradores `slv_reg0`–`slv_reg3`).
- **Lógica implementada:** Em `stepper_controller_v1_0.v` foram expostas as saídas `left_step`, `left_dir`, `right_step`, `right_dir`, conectadas ao submódulo `stepper_controller_v1_0_S00_AXI.v`. Na seção de lógica do usuário (`// Add user logic here`), foi implementado um gerador de passos de `2 kHz` (`step_counter >= 12499`) e um decodificador de 3 estados lendo `slv_reg0` (`0 = Stop`, `1 = Turn Left`, `2 = Turn Right`):

```verilog
    // 1. THE STEP ENGINE (Hardware Pulse Generator — 50 MHz -> 2 kHz)
    reg [15:0] step_counter = 0;
    reg step_pulse = 0;

    always @(posedge S_AXI_ACLK) begin
        if (S_AXI_ARESETN == 1'b0) begin
            step_counter <= 0;
            step_pulse <= 0;
        end else begin
            if (step_counter >= 12499) begin
                step_counter <= 0;
                step_pulse <= ~step_pulse;
            end else begin
                step_counter <= step_counter + 1;
            end
        end
    end

    // 2. THE COMMAND DECODER (Reading from slv_reg0: 0 = Stop, 1 = Left, 2 = Right)
    wire command_stop  = (slv_reg0 == 32'd0);
    wire command_left  = (slv_reg0 == 32'd1);
    wire command_right = (slv_reg0 == 32'd2);

    // 3. PHYSICAL OUTPUT ROUTING
    assign left_dir  = command_left ? 1'b0 : 1'b1;
    assign right_dir = command_left ? 1'b1 : 1'b0;
    assign left_step  = ~command_stop ? step_pulse : 1'b0;
    assign right_step = ~command_stop ? step_pulse : 1'b0;
```

Posteriormente, esse IP customizado foi substituído pela arquitetura mais simples e direta de `project_1.xpr` (bloco padrão `axi_gpio_0` de 2 bits + módulo Verilog `motor_sequencer` com suporte aos 4 estados: Parado, Esquerda, Direita e Frente).

---

[⬅️ Anterior: Conectando a Placa AntMiner e o Raspberry Pi 3](../conectando-placa-e-raspberry/README.md) | [🏠 Índice da Documentação](../README.md) | [Próximo: Controle de Motores e Testes de Comunicação UART ➡️](../controle-de-motores-e-teste-uart/README.md)

