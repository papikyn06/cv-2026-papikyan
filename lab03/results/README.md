# Лабораторная 3. Выводы ячеек

[Открыть в Google Colab](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab03/solution.ipynb) · [Ноутбук на GitHub](../solution.ipynb) · [Отчёт](../README.md)

Номера соответствуют порядку ячеек в ноутбуке, включая текстовые. Показаны ячейки с сохранёнными результатами.

[Разметка YOLO](yolo/) · [Вердикты по 30 парам](dup_pairs.csv) · [Разбиение](split.csv)

## 0. Установка и загрузка данных

**Ячейка 4**

```text
Вариант 13 ..\dataset\variant_13
```

**Ячейка 5**

```text
806 фото | классы: {0: 'Maine_Coon', 1: 'Persian', 2: 'chihuahua', 3: 'miniature_pinscher'}
OpenCV 4.9.0 | albumentations 2.0.8 | imagehash 4.3.2
```

## Общие функции

**Ячейка 7**

```text
chihuahua_1.jpg (500, 333, 3) None
```

## 1.1 Проверка разметки

**Ячейка 11**

```text
806 фото, 2 с замечаниями
                      filename format mode  n_boxes  trimap_empty  box_on_animal
413  miniature_pinscher_14.jpg   jpeg  RGB        1          True            0.0
789            Persian_259.jpg   jpeg  RGB        0          True            NaN
```

**Ячейка 12**

![1.1 Проверка разметки, ячейка 12](audit_examples.png)

## 1.2 COCO и YOLO

**Ячейка 15**

```text
COCO: 806 фото, 804 объектов | YOLO: 404 файлов
```

## 1.3 Проверка перевода

**Ячейка 17**

[![1.3 Проверка перевода, ячейка 17](preview/format_check.jpg)](format_check.png)

```text
рамки VOC → YOLO → VOC: максимальное расхождение 0.000 px
маска → полигон → маска: IoU медиана 0.9959, минимум 0.7758
```

## 1.4. Проверка 30 ближайших пар

**Ячейка 20**

```text
806 фото, 324415 пар | побайтовых копий: 1
                           a                           b  dist  mirror  exact
0            Persian_134.jpg             Persian_321.jpg     0   False   True
1             Persian_18.jpg              Persian_24.jpg     0    True  False
2            Persian_189.jpg             Persian_304.jpg     0   False  False
3             Persian_49.jpg             Persian_226.jpg     0   False  False
4            Persian_185.jpg             Persian_205.jpg     1   False  False
5  miniature_pinscher_70.jpg  miniature_pinscher_202.jpg    13   False  False
6              Persian_7.jpg             Persian_184.jpg    26   False  False
7           chihuahua_64.jpg            chihuahua_65.jpg    27   False  False
8           chihuahua_44.jpg           Maine_Coon_21.jpg    28    True  False
9          Maine_Coon_42.jpg             Persian_176.jpg    29   False  False
```

**Ячейка 21**

[![1.4. Проверка 30 ближайших пар, ячейка 21](preview/dup_candidates.jpg)](dup_candidates.png)

```text
 rank                          a                          b  dist  mirror  exact
    0            Persian_134.jpg            Persian_321.jpg     0   False   True
    1             Persian_18.jpg             Persian_24.jpg     0    True  False
    2            Persian_189.jpg            Persian_304.jpg     0   False  False
    3             Persian_49.jpg            Persian_226.jpg     0   False  False
    4            Persian_185.jpg            Persian_205.jpg     1   False  False
    5  miniature_pinscher_70.jpg miniature_pinscher_202.jpg    13   False  False
    6              Persian_7.jpg            Persian_184.jpg    26   False  False
    7           chihuahua_64.jpg           chihuahua_65.jpg    27   False  False
    8           chihuahua_44.jpg          Maine_Coon_21.jpg    28    True  False
    9          Maine_Coon_42.jpg            Persian_176.jpg    29   False  False
   10           chihuahua_22.jpg         Maine_Coon_147.jpg    29   False  False
   11         Maine_Coon_101.jpg             Persian_74.jpg    30    True  False
   12         Maine_Coon_154.jpg miniature_pinscher_128.jpg    30   False  False
   13           chihuahua_54.jpg          Maine_Coon_44.jpg    30   False  False
   14         Maine_Coon_169.jpg            Persian_258.jpg    31   False  False
   15         Maine_Coon_238.jpg            Persian_268.jpg    31    True  False
   16          chihuahua_145.jpg             Persian_99.jpg    31   False  False
   17           chihuahua_85.jpg miniature_pinscher_186.jpg    31    True  False
   18 miniature_pinscher_193.jpg            Persian_120.jpg    31   False  False
   19  miniature_pinscher_43.jpg            Persian_131.jpg    31   False  False
   20         Maine_Coon_197.jpg  miniature_pinscher_65.jpg    32    True  False
   21          Maine_Coon_30.jpg            Persian_183.jpg    32   False  False
   22          Maine_Coon_79.jpg  miniature_pinscher_93.jpg    32    True  False
   23             Persian_99.jpg            Persian_197.jpg    32    True  False
   24          chihuahua_123.jpg  miniature_pinscher_93.jpg    32    True  False
   25 miniature_pinscher_125.jpg            Persian_144.jpg    32    True  False
   26 miniature_pinscher_140.jpg             Persian_88.jpg    32    True  False
   27           Maine_Coon_1.jpg         Maine_Coon_131.jpg    33   False  False
   28          Maine_Coon_28.jpg         Maine_Coon_206.jpg    33    True  False
   29          Maine_Coon_55.jpg            Persian_123.jpg    33   False  False
```

**Ячейка 23**

```text
verdict
different    23
same          5
series        2
```

## 1.5 Распределения

**Ячейка 25**

![1.5 Распределения, ячейка 25](distribution.png)

```text
0.17712647181494434 0.06930693069306931 42
```

## 2.1 Группы

**Ячейка 29**

```text
7 пар → 7 групп из 2+ фото, в них 14 фото
```

## 2.2 Случайное разбиение

**Ячейка 31**

```text
случайное разбиение: разорвано групп в среднем 3.4 из 7, одновременно в train и test 1.5
```

## 2.3. Групповое разбиение

**Ячейка 33**

```text
Разрывы до коррекции (всего, train/test): (1, 1)
Объединяем ['Persian_7.jpg', 'Persian_184.jpg'] в test
```

**Ячейка 34**

```text
разорванных групп: 0 | групп в train и test: 0
       photos  with_box  with_mask
split                             
train     574       291        574
val       116        60        115
test      116        53        115
split               train    val   test
breed                                  
Maine_Coon          0.249  0.250  0.241
Persian             0.253  0.259  0.259
chihuahua           0.246  0.250  0.259
miniature_pinscher  0.253  0.241  0.241
variant                     13.000
seed                      2026.000
groups_multi                 7.000
photos_in_groups            14.000
random_torn_mean             3.350
random_train_test_mean       1.480
group_split_torn             0.000
train_photos               574.000
train_with_box             291.000
train_with_mask            574.000
val_photos                 116.000
val_with_box                60.000
val_with_mask              115.000
test_photos                116.000
test_with_box               53.000
test_with_mask             115.000
breed_share_min              0.241
breed_share_max              0.259
dtype: float64
```

## 2.4 Аугментации

**Ячейка 37**

[![2.4 Аугментации, ячейка 37](preview/aug_audit.jpg)](aug_audit.png)

## 2.5 Аугментация, которая ломает

**Ячейка 40**

[![2.5 Аугментация, которая ломает, ячейка 40](preview/aug_bad.jpg)](aug_bad.png)

```text
Вне кадра: 0.07623762376237624 Сохранилось меньше половины: 0.36064356435643563
```

## Сводка

**Ячейка 42**

```text
вариант 13 | BORDER_AS = animal | отмечено пар: 30 | групп из 2+ фото: 7 | split: {'train': 574, 'test': 116, 'val': 116}
```
