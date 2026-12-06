# 📷 Pipeline de Visão Computacional em Tempo Real (`vision/run`)

## 📑 Sumário

- [Visão Geral](#-visão-geral)
- [1. Preparação e Execução do Pipeline (`main.py`)](#1-preparação-e-execução-do-pipeline-mainpy)
  - [Comparação entre `int8` e `fp32` no Raspberry Pi 3 e Decisão Final](#comparação-entre-int8-e-fp32-no-raspberry-pi-3-e-decisão-final)
  - [Modo `fp32` (Utilizado na Prática)](#modo-fp32-utilizado-na-prática)
  - [Modo NCNN `int8` (Alternativa Testada — Não Funcionou)](#modo-ncnn-int8-alternativa-testada--não-funcionou)
- [2. Estados de Rastreamento e Validação com o Alvo (Trena)](#2-estados-de-rastreamento-e-validação-com-o-alvo-trena)
- [3. Mapeamento de Comandos Seriais no `commander.py`](#3-mapeamento-de-comandos-seriais-no-commanderpy)

---

## 👁️ Visão Geral

Após validar a comunicação serial entre o Raspberry Pi 3 e a placa AntMiner, o pipeline de visão computacional (`vision/run/main.py`) utiliza uma webcam USB conectada ao Raspberry Pi 3 para detectar e rastrear o objeto-alvo (**trena**) em tempo real, convertendo a posição e a proximidade do alvo em comandos seriais (`'r'`, `'e'`, `'d'`, `'p'`) enviados automaticamente via `/dev/serial0` para o controle dos motores.

> [!NOTE]
> Para detalhes de instalação das dependências Python (`.venv`), coleta de dados, treinamento do modelo NanoDet e obtenção dos pesos (`model_best.ckpt`), consulte [vision/README.md](../../vision/README.md) e [vision/run/README.md](../../vision/run/README.md).

---

## 1. Preparação e Execução do Pipeline (`main.py`)

Conecte a webcam USB ao Raspberry Pi 3, acesse o diretório `vision/run` (onde o ambiente virtual `.venv` está localizado) e execute o `main.py` utilizando o interpretador Python da `.venv`:

```bash
cd vision/run
source .venv/bin/activate
```

### Comparação entre `int8` e `fp32` no Raspberry Pi 3 e Decisão Final

> [!IMPORTANT]
> Como o **Raspberry Pi 3** possui um hardware limitado (CPU Cortex-A53), na prática a diferença de desempenho entre os modos `int8` e `fp32` é pequena. Além disso, durante os testes práticos utilizando o modo quantizado **`int8`, o modelo não funcionou**. Por esse motivo, a **decisão final do projeto foi utilizar o modo `fp32`**.

### Modo `fp32` (Utilizado na Prática)

Executa a inferência em ponto flutuante de 32 bits (`fp32`), que foi o modo validado e adotado na implementação final:

```bash
.venv/bin/python main.py --mode fp32 --no-display
```

### Modo NCNN `int8` (Alternativa Testada — Não Funcionou)

Comando testado inicialmente para execução quantizada em 8 bits (descartado após o modelo não funcionar nos testes em bancada):

```bash
.venv/bin/python main.py --mode int8 --no-display
```

> [!TIP]
> A flag `--no-display` desativa a janela gráfica do OpenCV para execução via SSH/headless e maior desempenho. Caso tenha um monitor conectado ao Raspberry Pi ou esteja em uma sessão VNC e deseje visualizar a janela com as *bounding boxes* em tempo real, basta remover `--no-display` do comando.

---

## 2. Estados de Rastreamento e Validação com o Alvo (Trena)

Ao iniciar com sucesso, o script abre o fluxo da câmera e passa a exibir no terminal `fila da câmera:` seguido pelos rótulos de estado do rastreamento.

Para validar o comportamento em bancada:
1. Segure a **trena** em frente à webcam e mova-a horizontalmente pelo quadro.
2. Aproxime a trena da lente até que a largura relativa da caixa delimitadora atinja o limiar de parada (`width_ratio >= 0.35`).
3. Mova a trena para fora do quadro pelas bordas esquerda e direita.

A cada transição de estado impressa no terminal do Raspberry Pi, as saídas dos conectores **J7** e **J8** da AntMiner devem comutar imediatamente:

| Rótulo Impresso no Terminal | Condição Visual do Alvo (Trena) | Ação Esperada nos Motores |
| :-------------------------: | :------------------------------ | :------------------------ |
| `reto`                      | Alvo visível à frente (`width_ratio < 0.35`) | Avança em linha reta (`'r'`) |
| `parado`                    | Alvo próximo à câmera (`width_ratio >= 0.35`) | Para os motores (`'p'`) |
| `buscando-esquerda`         | Alvo saiu pela borda esquerda do quadro | Gira para a esquerda (`'e'`) em busca do alvo |
| `buscando-direita`          | Alvo saiu pela borda direita do quadro | Gira para a direita (`'d'`) em busca do alvo |
| `perdido`                   | Alvo ausente após o tempo limite de busca | Para os motores (`'p'`) |

---

## 3. Mapeamento de Comandos Seriais no `commander.py`

No arquivo `vision/run/commander.py`, o dicionário `SERIAL_CHAR` define qual caractere ASCII é enviado pela UART para cada estado lógico do rastreador:

> [!NOTE]
> Por padrão, os estados intermediários `"reto-direita"` e `"reto-esquerda"` estão mapeados para `'r'`. Isso significa que o robô continuará avançando em linha reta enquanto a trena estiver visível (mesmo que deslocada do centro) e só fará o giro de pivô (`'e'` ou `'d'`) após o alvo sair completamente por uma das bordas da imagem.
>
> **Para habilitar centralização ativa enquanto o alvo ainda está visível:** Altere as entradas `"reto-direita"` e `"reto-esquerda"` dentro de `SERIAL_CHAR` no arquivo `commander.py` para `'d'` e `'e'`, respectivamente.

---

[⬅️ Anterior: Controle de Motores e Testes de Comunicação UART](../controle-de-motores-e-teste-uart/README.md) | [🏠 Índice da Documentação](../README.md) | [Próximo: Erros e Soluções (Troubleshooting) ➡️](../erros-e-solucoes/README.md)

