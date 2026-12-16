# Лабораторная 5. Выводы ячеек

[Открыть в Google Colab](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab05/solution.ipynb) · [Ноутбук на GitHub](../solution.ipynb) · [Отчёт](../README.md)

Номера соответствуют порядку ячеек в ноутбуке, включая текстовые. Показаны ячейки с сохранёнными результатами.

## 0. Установка и загрузка данных

**Ячейка 4**

```text
среда: colab | папка данных: /content/data
Вариант 13: Maine_Coon, Persian, chihuahua, miniature_pinscher
  Скачиваю https://github.com/ykvnkm/computer-vision-course/releases/download/data-v1/variant_13.zip
  variant_13.zip: 68.5 МБ, готово.                              
  Распаковываю в /content/data/variant_13 ...
Готово: /content/data/variant_13 (806 изображений)
данные варианта: /content/data/variant_13
['.get_data.json', 'README.md', 'annotations', 'images', 'labels.csv', 'variant.json']
```

**Ячейка 5**

```text
Creating new Ultralytics Settings v0.0.8 file ✅ 
View Ultralytics Settings with 'yolo settings' or at '/root/.config/Ultralytics/settings.json'
Update Settings with 'yolo settings key=value', i.e. 'yolo settings runs_dir=path/to/dir'. For help see https://docs.ultralytics.com/usage/settings
806 фото | классы: {0: 'Maine_Coon', 1: 'Persian', 2: 'chihuahua', 3: 'miniature_pinscher'}
устройство: 0 | ultralytics 8.4.231 | torch 2.14.1+cu130
```

## 1.1 Разбиение из лабы 3

**Ячейка 11**

```text
has_box  без рамки  с рамкой
split                       
train          283       291
val             56        60
test            63        53
```

## 1.2 Датасет в формате YOLO

**Ячейка 13**

```text
{'train': 291, 'val': 60, 'test': 53} фото с рамкой | 404 рамок
```

## 1.3 Обучение

**Ячейка 15**

Конец журнала обучения. Полный журнал сохранён в ноутбуке.

```text
       [          1,           1,           1, ...,           0,           0,           0],
       [    0.93333,     0.93333,     0.93333, ...,           0,           0,           0]], shape=(4, 1000)), 'Confidence', 'Recall']]
fitness: 0.7959101931014386
keys: ['metrics/precision(B)', 'metrics/recall(B)', 'metrics/mAP50(B)', 'metrics/mAP50-95(B)']
maps: array([    0.87396,     0.89479,      0.7315,     0.68339])
names: {0: 'Maine_Coon', 1: 'Persian', 2: 'chihuahua', 3: 'miniature_pinscher'}
nt_per_class: array([14, 15, 16, 15])
nt_per_image: array([14, 15, 16, 15])
results_dict: {'metrics/precision(B)': 0.8737075435411523, 'metrics/recall(B)': 0.8682180792749218, 'metrics/mAP50(B)': 0.9506883402336763, 'metrics/mAP50-95(B)': 0.7959101931014386, 'fitness': 0.7959101931014386}
save_dir: PosixPath('/content/runs/train')
speed: {'preprocess': 0.16243143333269927, 'inference': 25.742553000000612, 'loss': 0.0003029166672755915, 'postprocess': 0.4843703833339911}
stats: {'conf': [], 'pred_cls': [], 'target_cls': [], 'target_img': [], 'tp': []}
```

**Ячейка 16**

```text
лучшие веса: /content/runs/train/weights/best.pt | эпох: 40
```

## 1.4 Кривые обучения и mAP на val

**Ячейка 18**

![1.4 Кривые обучения и mAP на val, ячейка 18](curves.png)

```text
Ultralytics 8.4.231 🚀 Python-3.13.18 torch-2.14.1+cu130 CUDA:0 (Tesla T4, 14913MiB)
YOLO11n summary (fused): 101 layers, 2,597,780 parameters, 0 gradients, 6.4 GFLOPs
val: Fast image access ✅ (ping: 0.0±0.0 ms, read: 1141.4±1057.7 MB/s, size: 26.4 KB)
val: Scanning /content/yolo_data/labels/val.cache... 60 images, 0 backgrounds, 0 corrupt: 100% ━━━━━━━━━━━━ 60/60 16.8Mit/s 0.0s
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100% ━━━━━━━━━━━━ 4/4 5.9it/s 0.7s
                   all         60         60      0.874      0.869      0.951      0.795
Speed: 0.8ms preprocess, 3.9ms inference, 0.0ms loss, 0.8ms postprocess per image
variant                                                             13
model                                                       yolo11n.pt
epochs                                                              40
imgsz                                                              640
mAP50                                                           0.9507
mAP50_95                                                        0.7947
precision                                                       0.8736
recall                                                           0.869
AP50_95_per_class    {'Maine_Coon': 0.8681, 'Persian': 0.8953, 'chi...
dtype: object
```

## 1.5 Примеры предсказаний

**Ячейка 20**

[![1.5 Примеры предсказаний, ячейка 20](preview/predictions.jpg)](predictions.png)

## 2.1 Все предсказания

**Ячейка 23**

```text
предсказаний: {'test': 131, 'val': 159} | правильных рамок: {'test': 53, 'val': 60}
```

## 2.2 Категории ошибок

**Ячейка 26**

```text
categorize: 6 из 6 проверок прошли
category         верно  класс  локализация  дубль  фон  пропуск
val, порог 0,25     55     12            0      0    2        5
```

## 2.3 Ошибки глазами

**Ячейка 28**

[![2.3 Ошибки глазами, ячейка 28](preview/errors.jpg)](errors.png)

## 2.4 Выбор порога

**Ячейка 30**

![2.4 Выбор порога, ячейка 30](threshold.png)

```text
    conf  tp  predicted  precision  recall      f1
0   0.05  56         71     0.7887  0.9333  0.8550
1   0.10  55         70     0.7857  0.9167  0.8462
2   0.15  55         70     0.7857  0.9167  0.8462
3   0.20  55         70     0.7857  0.9167  0.8462
4   0.25  55         69     0.7971  0.9167  0.8527
5   0.30  55         69     0.7971  0.9167  0.8527
6   0.35  54         67     0.8060  0.9000  0.8504
7   0.40  52         63     0.8254  0.8667  0.8455
8   0.45  51         62     0.8226  0.8500  0.8361
9   0.50  51         62     0.8226  0.8500  0.8361
10  0.55  51         61     0.8361  0.8500  0.8430
11  0.60  51         59     0.8644  0.8500  0.8571
12  0.65  50         57     0.8772  0.8333  0.8547
13  0.70  50         57     0.8772  0.8333  0.8547
14  0.75  48         55     0.8727  0.8000  0.8348
15  0.80  48         51     0.9412  0.8000  0.8649
16  0.85  42         44     0.9545  0.7000  0.8077
17  0.90  32         33     0.9697  0.5333  0.6882
18  0.95   4          4     1.0000  0.0667  0.1250
```

**Ячейка 31**

```text
Для предварительной разметки предпочитаем recall ≥ 0.80, затем максимальную precision. Если цель недостижима, выбираем максимальный recall. 0.8
```

## 2.5 Тест

**Ячейка 33**

```text
Ultralytics 8.4.231 🚀 Python-3.13.18 torch-2.14.1+cu130 CUDA:0 (Tesla T4, 14913MiB)
YOLO11n summary (fused): 101 layers, 2,597,780 parameters, 0 gradients, 6.4 GFLOPs
val: Fast image access ✅ (ping: 0.0±0.0 ms, read: 923.8±830.7 MB/s, size: 24.7 KB)
val: Scanning /content/yolo_data/labels/test... 53 images, 0 backgrounds, 0 corrupt: 100% ━━━━━━━━━━━━ 53/53 2.1Kit/s 0.0s
val: New cache created: /content/yolo_data/labels/test.cache
                 Class     Images  Instances      Box(P          R      mAP50  mAP50-95): 100% ━━━━━━━━━━━━ 4/4 5.8it/s 0.7s
                   all         53         53      0.907      0.926      0.964      0.838
Speed: 1.3ms preprocess, 4.8ms inference, 0.0ms loss, 0.6ms postprocess per image
  split   mAP50  mAP50_95  conf  tp  predicted  precision  recall      f1  \
0   val  0.9507    0.7947   0.8  48         51     0.9412  0.8000  0.8649   
1  test  0.9639    0.8385   0.8  45         47     0.9574  0.8491  0.9000   

   n_верно  n_класс  n_локализация  n_дубль  n_фон  n_пропуск  
0      NaN      NaN            NaN      NaN    NaN        NaN  
1     45.0      2.0            0.0      0.0    0.0        8.0
```

## Выгрузка

**Ячейка 35**

```text
вариант 13 | yolo11n.pt, 40 эпох, imgsz 640 | val mAP@50 0.951, mAP@50–95 0.795 | порог 0.8
test: {'mAP50': 0.9639, 'mAP50_95': 0.8385, 'precision': 0.9574, 'recall': 0.8491}
не хватает: ничего, все 9 результатов на месте
```
