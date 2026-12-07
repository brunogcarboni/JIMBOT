# Vision

O robô acha a trena (objeto de referência que escolhemos, no entanto, pode ser qualquer um) na webcam e manda a direção pela serial. O caminho que roda no Raspberry Pi 3 é o NCNN em fp32. O par int8 sai da quantização e não entra na execução (apresentou pouca melhora de perfomance e degradou levemente o modelo, por fim, o trade-off não valia a pena).

## Aquisição

[get_data](get_data/README.md) filma a trena com a webcam. A cor propõe a região. A forma e a textura confirmam. Esta etapa não usa o NanoDet. Cada detecção grava o frame e a caixa, até 250 imagens, em `get_data/dataset/images` e `get_data/dataset/annotations/instances.json`.

## Modelo

[train](train/README.md) treina o NanoDet-Plus-m 320 (ShuffleNetV2 1.0x) com uma classe, `trena`, a partir do dataset COCO. O notebook `train_nanodet.ipynb` grava o melhor peso em `workspace/trena_nanodet/model_best/model_best.ckpt`. O mesmo arquivo publicado está no link de [run/model_weight.txt](run/model_weight.txt).

## Otimização

[optimization](optimization/README.md) roda no PC. O PNNX exporta o checkpoint e o `ncnnoptimize` gera `trena-opt.param` e `trena-opt.bin`. O script também produz o par int8. Esse par não é o que roda no robô: o score médio ficou em 0,20, abaixo de `SCORE_MIN` 0,5.

## Execução

[run](run/README.md) roda no Raspberry Pi 3. `python main.py --mode fp32` lê `trena-opt`, desenha a caixa e converte o rótulo em `'r'`, `'e'`, `'d'` ou `'p'` na porta `/dev/serial0`.

## Pipeline

![Pipeline da visão, da webcam até o comando na UART](../images/vision-pipeline.png)
