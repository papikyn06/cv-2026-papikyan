# Лабораторная 4. Выводы ячеек

[Открыть в Google Colab](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab04/solution.ipynb) · [Ноутбук на GitHub](../solution.ipynb) · [Отчёт](../README.md)

Номера соответствуют порядку ячеек в ноутбуке, включая текстовые. Показаны ячейки с сохранёнными результатами.

## 0. Установка и загрузка данных

**Ячейка 4**

```text
Вариант 13 ..\..\dataset\variant_13
```

**Ячейка 5**

```text
806 фото | классы: {0: 'Maine_Coon', 1: 'Persian', 2: 'chihuahua', 3: 'miniature_pinscher'}
устройство: cuda | torch 2.5.1+cu121 | timm 1.0.22 | albumentations 2.0.8
NVIDIA GeForce RTX 3050 Ti Laptop GPU
```

## 1.1 Разбиение из лабы 3

**Ячейка 11**

```text
split               train  val  test
breed                               
Maine_Coon            143   29    28
Persian               145   30    30
chihuahua             141   29    30
miniature_pinscher    145   28    28
```

## 1.2 Фото в память и преобразования

**Ячейка 13**

[![1.2 Фото в память и преобразования, ячейка 13](preview/train_samples.jpg)](train_samples.png)

```text
{'train': 574, 'val': 116, 'test': 116} | прочитано за 3 с
```

## 1.3 Модель

**Ячейка 16**

```text
последний слой: Linear(in_features=512, out_features=4, bias=True)
параметров всего 11 178 564  учится 2 052 (0.02%)
нормировка: [[0.48500001430511475, 0.4560000002384186, 0.4059999883174896], [0.2290000021457672, 0.2240000069141388, 0.22499999403953552]]
```

## 1.5 Baseline

**Ячейка 21**

![1.5 Baseline, ячейка 21](curves_baseline.png)

```text
эпоха  1 | train loss 0.946 acc 0.559 | val loss 0.518 acc 0.914 | 2 с
эпоха  2 | train loss 0.399 acc 0.911 | val loss 0.314 acc 0.940 | 2 с
эпоха  3 | train loss 0.264 acc 0.946 | val loss 0.231 acc 0.957 | 2 с
эпоха  4 | train loss 0.204 acc 0.956 | val loss 0.203 acc 0.966 | 2 с
эпоха  5 | train loss 0.172 acc 0.962 | val loss 0.180 acc 0.966 | 2 с
эпоха  6 | train loss 0.150 acc 0.969 | val loss 0.166 acc 0.966 | 2 с
эпоха  7 | train loss 0.135 acc 0.974 | val loss 0.162 acc 0.966 | 2 с
эпоха  8 | train loss 0.124 acc 0.962 | val loss 0.145 acc 0.966 | 2 с
эпоха  9 | train loss 0.116 acc 0.974 | val loss 0.131 acc 0.966 | 2 с
эпоха 10 | train loss 0.104 acc 0.969 | val loss 0.149 acc 0.957 | 2 с
variant                           13
arch                resnet18.tv_in1k
mode                            head
lr                             0.001
epochs                            10
aug                            False
device                          cuda
best_epoch                         9
val_loss                      0.1309
val_acc                       0.9655
train_acc_last                0.9686
train_sec                       18.5
sec_per_epoch                    1.8
params_total                11178564
params_trainable                2052
dtype: object
```

## 2.1 Аугментации

**Ячейка 25**

[![2.1 Аугментации, ячейка 25](preview/augmentation.jpg)](augmentation.png)

## 2.2 Эксперименты

**Ячейка 28**

```text

=== head_aug: {'mode': 'head', 'lr': 0.001, 'epochs': 25, 'aug': True, 'patience': 4}
эпоха  1 | train loss 0.955 acc 0.568 | val loss 0.515 acc 0.914 | 2 с
эпоха  2 | train loss 0.410 acc 0.908 | val loss 0.311 acc 0.940 | 2 с
эпоха  3 | train loss 0.279 acc 0.927 | val loss 0.234 acc 0.966 | 2 с
эпоха  4 | train loss 0.211 acc 0.948 | val loss 0.201 acc 0.966 | 2 с
эпоха  5 | train loss 0.177 acc 0.970 | val loss 0.180 acc 0.966 | 3 с
эпоха  6 | train loss 0.162 acc 0.969 | val loss 0.168 acc 0.966 | 5 с
эпоха  7 | train loss 0.143 acc 0.974 | val loss 0.164 acc 0.957 | 5 с
эпоха  8 | train loss 0.137 acc 0.965 | val loss 0.147 acc 0.966 | 5 с
эпоха  9 | train loss 0.127 acc 0.974 | val loss 0.129 acc 0.966 | 5 с
эпоха 10 | train loss 0.114 acc 0.972 | val loss 0.145 acc 0.966 | 5 с
эпоха 11 | train loss 0.106 acc 0.979 | val loss 0.132 acc 0.966 | 3 с
эпоха 12 | train loss 0.103 acc 0.974 | val loss 0.122 acc 0.966 | 2 с
эпоха 13 | train loss 0.095 acc 0.981 | val loss 0.175 acc 0.931 | 4 с
эпоха 14 | train loss 0.092 acc 0.979 | val loss 0.114 acc 0.957 | 5 с
эпоха 15 | train loss 0.084 acc 0.976 | val loss 0.118 acc 0.966 | 5 с
эпоха 16 | train loss 0.081 acc 0.986 | val loss 0.121 acc 0.966 | 5 с
эпоха 17 | train loss 0.075 acc 0.979 | val loss 0.119 acc 0.966 | 5 с
эпоха 18 | train loss 0.076 acc 0.983 | val loss 0.110 acc 0.966 | 5 с
эпоха 19 | train loss 0.072 acc 0.986 | val loss 0.129 acc 0.957 | 5 с
эпоха 20 | train loss 0.073 acc 0.979 | val loss 0.112 acc 0.966 | 5 с
эпоха 21 | train loss 0.068 acc 0.984 | val loss 0.107 acc 0.957 | 5 с
эпоха 22 | train loss 0.063 acc 0.986 | val loss 0.124 acc 0.966 | 6 с
эпоха 23 | train loss 0.061 acc 0.984 | val loss 0.117 acc 0.966 | 6 с
эпоха 24 | train loss 0.063 acc 0.983 | val loss 0.105 acc 0.957 | 6 с
эпоха 25 | train loss 0.054 acc 0.991 | val loss 0.115 acc 0.966 | 6 с

=== all_aug: {'mode': 'all', 'lr': 0.0001, 'epochs': 25, 'aug': True, 'patience': 4}
эпоха  1 | train loss 0.585 acc 0.779 | val loss 0.182 acc 0.931 | 48 с
эпоха  2 | train loss 0.120 acc 0.969 | val loss 0.111 acc 0.974 | 18 с
эпоха  3 | train loss 0.055 acc 0.991 | val loss 0.123 acc 0.966 | 46 с
эпоха  4 | train loss 0.029 acc 0.998 | val loss 0.155 acc 0.940 | 48 с
эпоха  5 | train loss 0.024 acc 0.997 | val loss 0.157 acc 0.940 | 49 с
эпоха  6 | train loss 0.020 acc 0.998 | val loss 0.269 acc 0.914 | 49 с
ранняя остановка: val loss не улучшалась 4 эпохи подряд

=== gradual_aug: {'mode': 'gradual', 'lr': 0.001, 'unfreeze_at': 4, 'epochs': 25, 'aug': True, 'patience': 4}
эпоха  1 | train loss 0.955 acc 0.568 | val loss 0.515 acc 0.914 | 5 с
эпоха  2 | train loss 0.410 acc 0.908 | val loss 0.311 acc 0.940 | 5 с
эпоха  3 | train loss 0.279 acc 0.927 | val loss 0.234 acc 0.966 | 5 с
эпоха 4: размораживаем всю сеть, lr = 0.0001
эпоха  4 | train loss 0.232 acc 0.927 | val loss 0.104 acc 0.966 | 65 с
эпоха  5 | train loss 0.071 acc 0.976 | val loss 0.138 acc 0.940 | 66 с
эпоха  6 | train loss 0.030 acc 0.997 | val loss 0.284 acc 0.914 | 66 с
эпоха  7 | train loss 0.029 acc 0.995 | val loss 0.080 acc 0.974 | 67 с
эпоха  8 | train loss 0.021 acc 0.998 | val loss 0.170 acc 0.931 | 85 с
эпоха  9 | train loss 0.018 acc 0.997 | val loss 0.132 acc 0.948 | 12 с
эпоха 10 | train loss 0.010 acc 1.000 | val loss 0.167 acc 0.931 | 9 с
эпоха 11 | train loss 0.004 acc 1.000 | val loss 0.124 acc 0.931 | 15 с
ранняя остановка: val loss не улучшалась 4 эпохи подряд
          name              arch     mode      lr  epochs    aug  unfreeze_at  \
0     baseline  resnet18.tv_in1k     head  0.0010      10  False          NaN   
1     head_aug  resnet18.tv_in1k     head  0.0010      25   True          NaN   
2      all_aug  resnet18.tv_in1k      all  0.0001      25   True          NaN   
3  gradual_aug  resnet18.tv_in1k  gradual  0.0010      25   True          4.0   

   patience  epochs_run  best_epoch  val_loss  val_acc  val_macro_f1  \
0       NaN          10           9    0.1309   0.9655        0.9652   
1       4.0          25          24    0.1048   0.9569        0.9567   
2       4.0           6           2    0.1106   0.9741        0.9737   
3       4.0          11           7    0.0797   0.9741        0.9740   

   train_sec  
0       18.5  
1      113.3  
2      257.4  
3      400.2
```

**Ячейка 30**

![2.2 Эксперименты, ячейка 30](curves_best.png)

```text
             val_loss  val_acc  val_macro_f1  train_sec
name                                                   
baseline       0.1309   0.9655        0.9652       18.5
gradual_aug    0.0797   0.9741        0.9740      400.2
```

## 2.3 Тест

**Ячейка 33**

```text

baseline: test accuracy 0.966, test loss 0.145
                    precision  recall      f1  support
Maine_Coon             0.9643  0.9643  0.9643     28.0
Persian                0.9667  0.9667  0.9667     30.0
chihuahua              0.9667  0.9667  0.9667     30.0
miniature_pinscher     0.9643  0.9643  0.9643     28.0
macro                  0.9655  0.9655  0.9655    116.0
accuracy               0.9655  0.9655  0.9655    116.0

gradual_aug: test accuracy 0.957, test loss 0.176
                    precision  recall      f1  support
Maine_Coon             0.9310  0.9643  0.9474     28.0
Persian                0.9655  0.9333  0.9492     30.0
chihuahua              0.9667  0.9667  0.9667     30.0
miniature_pinscher     0.9643  0.9643  0.9643     28.0
macro                  0.9569  0.9571  0.9569    116.0
accuracy               0.9569  0.9569  0.9569    116.0
```

## 2.4 Матрица ошибок

**Ячейка 36**

![2.4 Матрица ошибок, ячейка 36](confusion.png)

```text
чаще всего: Persian → Maine_Coon, 2 из 30 фото; ошибок всего 5 из 116
```

## 2.5 Десять худших примеров

**Ячейка 39**

[![2.5 Десять худших примеров, ячейка 39](preview/worst10.jpg)](worst10.png)

```text
['chihuahua_146.jpg', 'miniature_pinscher_192.jpg', 'Maine_Coon_268.jpg', 'Persian_126.jpg', 'Persian_144.jpg', 'Persian_25.jpg', 'Persian_267.jpg', 'miniature_pinscher_168.jpg', 'miniature_pinscher_198.jpg', 'Persian_111.jpg']
```

## Визуальный разбор

**Ячейка 42**

```text
без объяснения: 0 из 10
   rank                    filename                true                pred  \
0     1           chihuahua_146.jpg           chihuahua  miniature_pinscher   
1     2  miniature_pinscher_192.jpg  miniature_pinscher           chihuahua   
2     3          Maine_Coon_268.jpg          Maine_Coon             Persian   
3     4             Persian_126.jpg             Persian          Maine_Coon   
4     5             Persian_144.jpg             Persian          Maine_Coon   
5     6              Persian_25.jpg             Persian             Persian   
6     7             Persian_267.jpg             Persian             Persian   
7     8  miniature_pinscher_168.jpg  miniature_pinscher  miniature_pinscher   
8     9  miniature_pinscher_198.jpg  miniature_pinscher  miniature_pinscher   
9    10             Persian_111.jpg             Persian             Persian   

   p_true  p_pred  correct                                                why  
0  0.0017  0.9978    False  Сходство пород. Стоячие уши и тёмная короткая ...  
1  0.0045  0.9948    False  Ракурс и перекрытие. Мяч закрывает нижнюю част...  
2  0.1369  0.8449    False  Ракурс и перекрытие. Уши обрезаны, пушистые щё...  
3  0.3054  0.6870    False  Сходство пород. Длинная рыжая шерсть и крупные...  
4  0.4525  0.5456    False  Масштаб и качество. На общем плане кухни голов...  
5  0.5992  0.5992     True  Ракурс и перекрытие. Кошка лежит на боку, голо...  
6  0.6207  0.6207     True  Сходство пород. Рыжая длинная шерсть образует ...  
7  0.6922  0.6922     True  Сходство пород. На крупном плане выделяются бо...  
8  0.7119  0.7119     True  Масштаб и качество. Тёмная морда на слабо осве...  
9  0.7238  0.7238     True  Ракурс и перекрытие. Голова поднята, нижняя то...
```

## Проверка результатов

**Ячейка 44**

```text
вариант 13 | устройство cuda | baseline: val acc 0.966, 18 с | лучший: gradual_aug
test accuracy: {'baseline': 0.966, 'gradual_aug': 0.957} | test macro-F1: {'baseline': 0.966, 'gradual_aug': 0.957}
не хватает: ничего, все 9 результатов на месте
```

**Ячейка 45**

```text
Результаты сохранены в results
```
