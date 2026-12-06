# 🤖 Project JimBot

Robô móvel autônomo de rastreamento visual de alvo baseado em **Raspberry Pi 3** (visão computacional em tempo real) e **Bitmain AntMiner S9 ControlBoard (`XC7Z010_V1.0` — Xilinx Zynq-7010)** para controle em hardware (FPGA + ARM bare-metal) de motores de passo via drivers **TB6560**.

## 📂 Estrutura do Repositório

- [**`doc/`**](doc/README.md) — Documentação completa do projeto (comece pelo [índice da documentação](doc/README.md)):
  1. [Conectando a Placa AntMiner e o Raspberry Pi 3](doc/conectando-placa-e-raspberry/README.md)
  2. [Hardware FPGA (Vivado) e Firmware Bare-Metal ARM (Vitis)](doc/fpga-e-firmware/README.md)
  3. [Controle de Motores e Testes de Comunicação UART](doc/controle-de-motores-e-teste-uart/README.md)
  4. [Pipeline de Visão Computacional em Tempo Real](doc/pipeline-de-visao-computacional/README.md)
  5. [Erros e Soluções (Troubleshooting)](doc/erros-e-solucoes/README.md)
- [**`vision/`**](vision/README.md) — Coleta de dados, treinamento do modelo NanoDet, otimização NCNN e pipeline de execução em tempo real (`vision/run/`).
- **`gemini_chats/`** — Histórico bruto das sessões de desenvolvimento e depuração.

