# Detecção de Objetos — 20 classes

Detecte e localize objetos de 20 classes em fotos do dia a dia (pessoas, animais, veículos e objetos domésticos).

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `train/` | 9.232 imagens de treino (`.jpg`) |
| `train.csv` | anotações do treino: uma linha por objeto (24.138 caixas) |
| `test/` | 2.308 imagens de teste, sem anotação |
| `test.csv` | lista das imagens de teste com largura e altura |
| `sample_submission.csv` | exemplo do formato de submissão |
| `classes.txt` | as 20 classes |

## `train.csv`

```
image_id,width,height,label,xmin,ymin,xmax,ymax
img_00001,436,500,bird,80,342,336,400
img_00002,500,500,dog,41,15,500,500
```

- `image_id`: nome do arquivo em `train/`, sem a extensão `.jpg`
- `width`, `height`: tamanho da imagem em pixels
- `label`: classe do objeto
- `xmin, ymin, xmax, ymax`: cantos da caixa em pixels absolutos (o canto superior esquerdo da imagem é `(1, 1)`)

Uma imagem pode ter vários objetos, inclusive da mesma classe.

> **Atenção: as anotações de treino não são perfeitas.** Como em muitos datasets reais, o `train.csv` contém erros: objetos com a classe errada e objetos sem caixa. As anotações do teste, usadas para dar a nota, estão corretas. Lidar bem com esse ruído faz parte do desafio.

## Classes

aeroplane, bicycle, bird, boat, bottle, bus, car, cat, chair, cow, diningtable, dog, horse, motorbike, person, pottedplant, sheep, sofa, train, tvmonitor

## Submissão

Uma linha por imagem de teste. Em `PredictionString` vão todas as caixas preditas, separadas por espaço, cada uma no formato `label confiança xmin ymin xmax ymax`:

```
image_id,PredictionString
img_00006,cat 0.92 101 50 446 280 dog 0.31 20 40 180 300
img_00012,sheep 0.88 191 145 229 179
```

Se não houver nenhuma predição para uma imagem, deixe `PredictionString` vazio.

## Avaliação

mAP@0.5 (IoU ≥ 0,5), calculado por classe e depois tirada a média das 20 classes.
