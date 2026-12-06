# Diário de experimentos de detecção

O primeiro ciclo do desafio usou pesos oficiais pré-treinados em COCO do YOLO26 Nano e do YOLO26 Small. As rodadas foram de inferência, sem ajuste de pesos nos dados do desafio. A pontuação a registrar é o **mAP@0.5** do Kaggle, expresso em porcentagem. A métrica calcula a precisão média de cada uma das 20 classes com IoU mínimo de 0,5 e tira a média entre as classes. [Descrição do desafio](README.md)

## 1. Diagnóstico dos dados

- O [notebook](notebook.ipynb) leu o [CSV de treino](train.csv) e gerou um gráfico com duas medidas por classe: o número de caixas anotadas e o número de imagens únicas que contêm aquela classe.
- Foram contadas 24.138 caixas em 9.232 imagens, distribuídas em 20 classes. `person` tinha 7.345 caixas e `bus` tinha 537, uma diferença de aproximadamente 13,7 vezes. O gráfico serviu para medir o desbalanceamento antes dos experimentos de inferência.
- O gráfico foi executado no Colab pelo VS Code. A célula passou a ler `train.csv` diretamente da sessão após o seletor de arquivos ficar desabilitado.
- O README avisa que algumas anotações de treino têm classe incorreta ou caixas ausentes. As primeiras rodadas usaram diretamente os pesos pré-treinados.

## 2. Configuração comum

- A terceira célula do [notebook](notebook.ipynb) processa as 2.308 imagens listadas em [test.csv](test.csv), em lotes de 16. As rodadas de referência usaram `imgsz=640` e `conf=0.001`.
- A inferência filtra as classes de [classes.txt](classes.txt) e adapta os nomes do COCO à nomenclatura do desafio. Por exemplo, `airplane` vira `aeroplane` e `couch` vira `sofa`.
- O CSV segue a ordem de [sample_submission.csv](sample_submission.csv), com as colunas `image_id` e `PredictionString`. Cada detecção é registrada no formato `classe confiança xmin ymin xmax ymax`, com caixas em pixels na convenção do desafio.
- Para execução local, a pasta do notebook deve conter os CSVs de entrada, `classes.txt` e a pasta `test/` ou o arquivo `test.zip` para extração automática. A execução local foi usada após o limite do Colab.

## 3. YOLO26 Nano

**Pontuação no Kaggle (mAP@0.5)** 82,224%

- Pesos usados: `yolo26n.pt`. Esta foi a primeira referência para comparar as variantes pré-treinadas.
- O primeiro CSV tinha cinco imagens sem detecções. Os campos vazios em `PredictionString` foram interpretados como nulos pelo Kaggle e provocaram a rejeição da submissão.
- A versão corrigida gravou um espaço entre aspas nesses cinco campos e preservou as detecções originais. A cópia arquivada tem 2.308 linhas na ordem esperada e 78.528 detecções.

## 4. YOLO26 Small com entrada de 640 px

**Pontuação no Kaggle (mAP@0.5)** 87,481%

- Pesos usados: `yolo26s.pt`. Para comparar a troca de modelo com a rodada Nano, foram mantidos `imgsz=640`, `conf=0.001` e o mesmo mapeamento de classes. A célula grava um arquivo próprio, `submission_yolo26s_640.csv`.
- A exportação passou a usar `csv.QUOTE_ALL` e a preencher com um espaço o campo de imagens sem detecções. O cabeçalho foi conferido com o exemplo do Kaggle.
- A execução ficou registrada na saída do notebook. O CSV arquivado foi conferido com o exemplo de submissão: 2.308 linhas na ordem esperada, 62.882 detecções e um campo só com espaço.

## 5. YOLO26 Small com entrada de 800 px

**Pontuação no Kaggle (mAP@0.5)** 86,965%

- O teste usou os pesos `yolo26s.pt` com `imgsz=800`. O CSV arquivado contém as 2.308 imagens de teste, incluindo três sem detecções.
- A pontuação ficou **0,516 ponto percentual abaixo** dos 87,481% da rodada a 640 px sem TTA.

## 6. YOLO26 Small com entrada de 640 px e TTA

- **Pontuação no Kaggle (mAP@0.5)** 88,360%
- **Tempo de execução** 39 min e 36,3 s

- A entrada voltou para `imgsz=640` e a chamada de inferência usou `augment=True` para habilitar *test-time augmentation* (TTA). Foram mantidos os pesos `yolo26s.pt` e o limiar `conf=0.001`.
- A saída do notebook registra a geração de `submission_yolo26s_TTA.csv`. O CSV arquivado tem as 2.308 imagens na ordem esperada, 90.312 detecções e nenhum campo de previsão vazio.
- A rodada ficou **0,879 ponto percentual acima** dos 87,481% do Small a 640 px sem TTA.

## 7. YOLO26 Small com entrada de 960 px e TTA

**Pontuação no Kaggle (mAP@0.5)** 88,420%

- A resolução de entrada subiu para `imgsz=960`, com `yolo26s.pt`, `augment=True` e `conf=0.001`.
- O resultado ficou **0,060 ponto percentual acima** dos 88,360% a 640 px com TTA. É a maior pontuação registrada no diário.

## Próximos registros

Para cada novo experimento, anote os pesos usados, o que mudou em relação à rodada anterior, o nome do CSV e o mAP@0.5 exibido no Kaggle. Registre falhas de execução ou de submissão junto com a correção aplicada.
