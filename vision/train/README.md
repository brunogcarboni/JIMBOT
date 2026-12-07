# Treino

O detector é o NanoDet-Plus-m 320, com backbone ShuffleNetV2 1.0x. É um modelo leve, feito para celular e placa, e cabe no Raspberry Pi, o hardware escolhido para o processamento do robô.

Abra `train_nanodet.ipynb` no PC. No Colab, use um runtime com GPU. O notebook lê o COCO em `../get_data/dataset` quando roda de dentro de `train`.

Ele separa 70% treino, 15% validação e 15% teste. O aumento de escala, posição, espelho, inclinação e luz entra só no treino. Validação e teste só normalizam a imagem. O treino parte dos pesos do COCO, descarta a cabeça de 80 classes e treina uma classe, a trena, por 100 épocas.

O melhor arquivo, escolhido pelo AP50 na validação, fica em `workspace/trena_nanodet/model_best/model_best.ckpt`. Esse peso é o `run/model_best.ckpt` que a quantização lê.
