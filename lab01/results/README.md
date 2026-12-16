# Лабораторная 1. Выводы ячеек

[Открыть в Google Colab](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab01/solution.ipynb) · [Ноутбук на GitHub](../solution.ipynb) · [Отчёт](../README.md)

Номера соответствуют порядку ячеек в ноутбуке, включая текстовые. Показаны ячейки с сохранёнными результатами.

## 0. Установка и загрузка данных

**Ячейка 3**

```text
Вариант 13 ..\dataset\variant_13
```

**Ячейка 4**

```text
OpenCV 4.9.0 | numpy 1.26.4 | pandas 2.2.2
```

## 1. Что лежит в папке варианта

**Ячейка 6**

```text
{'variant': 13, 'dataset_version': 'v1', 'source': 'release', 'breeds': ['Maine_Coon', 'Persian', 'chihuahua', 'miniature_pinscher'], 'species': {'Maine_Coon': 'cat', 'Persian': 'cat', 'chihuahua': 'dog', 'miniature_pinscher': 'dog'}, 'class_ids': {'Maine_Coon': 0, 'Persian': 1, 'chihuahua': 2, 'miniature_pinscher': 3}, 'names_ru': {'Maine_Coon': 'мейн-кун', 'Persian': 'персидская кошка', 'chihuahua': 'чихуахуа', 'miniature_pinscher': 'цвергпинчер'}, 'n_images': 806, 'n_boxes': 404, 'n_trimaps': 806, 'per_breed': {'Maine_Coon': {'images': 200, 'boxes': 100, 'trimaps': 200}, 'Persian': {'images': 205, 'boxes': 104, 'trimaps': 205}, 'chihuahua': {'images': 200, 'boxes': 100, 'trimaps': 200}, 'miniature_pinscher': {'images': 201, 'boxes': 100, 'trimaps': 201}}, 'dataset': 'Oxford-IIIT Pet', 'dataset_url': 'https://www.robots.ox.ac.uk/~vgg/data/pets/', 'license': 'CC BY-SA 4.0', 'citation': 'O. M. Parkhi, A. Vedaldi, A. Zisserman, C. V. Jawahar. Cats and Dogs. IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 2012.'}
species  breed             
cat      Maine_Coon            200
         Persian               205
dog      chihuahua             200
         miniature_pinscher    201
dtype: int64
```

## 2. Изображение как массив

**Ячейка 8**

```text
Persian_105.jpg
<class 'numpy.ndarray'> (500, 500, 3) uint8 0 255 [ 49  89 147]
```

**Ячейка 9**

```text
RGB: [147  89  49]
```

**Ячейка 11**

```text
(500, 500) (224, 224, 3) (500, 500, 3)
```

**Ячейка 12**

```text
numpy a + 100: [[150  44  94]]
cv2.add:       [[150 255 255]]
```

**Ячейка 13**

[![2. Изображение как массив, ячейка 13](preview/transforms.jpg)](transforms.png)

## 3. Сводка по датасету

**Ячейка 15**

```text
          filename   ext  width  height pil_format mode      breed species  \
0  chihuahua_1.jpg  .jpg    333     500       JPEG  RGB  chihuahua     dog   
1  chihuahua_2.jpg  .jpg    500     333       JPEG  RGB  chihuahua     dog   
2  chihuahua_3.jpg  .jpg    333     500       JPEG  RGB  chihuahua     dog   
3  chihuahua_4.jpg  .jpg    500     375       JPEG  RGB  chihuahua     dog   
4  chihuahua_5.jpg  .jpg    500     375       JPEG  RGB  chihuahua     dog   

   has_xml  
0    False  
1    False  
2    False  
3    False  
4    False
```

**Ячейка 16**

```text
           metric   value
0         variant    13.0
1         n_files   806.0
2          breeds     4.0
3            cats   405.0
4            dogs   401.0
5         non_rgb     0.0
6       false_jpg     0.0
7        with_box   404.0
8       width_min   117.0
9    width_median   375.0
10      width_max  1280.0
11     height_min   149.0
12  height_median   357.0
13     height_max  1024.0
```

## Проблемные файлы

**Ячейка 18**

```text
Empty DataFrame
Columns: [filename, mode, pil_format]
Index: []
```

**Ячейка 19**

```text
Все файлы — RGB JPEG.
```

## 4. Разметка и сетка примеров

**Ячейка 21**

```text
chihuahua_10 [(95, 1, 404, 297)]
[1 2 3]
```

**Ячейка 23**

[![4. Разметка и сетка примеров, ячейка 23](preview/samples_grid.jpg)](samples_grid.png)

## 5. Числа для отчёта и выгрузка

**Ячейка 25**

```text
       metric  value
      variant   13.0
      n_files  806.0
       breeds    4.0
         cats  405.0
         dogs  401.0
      non_rgb    0.0
    false_jpg    0.0
     with_box  404.0
    width_min  117.0
 width_median  375.0
    width_max 1280.0
   height_min  149.0
height_median  357.0
   height_max 1024.0
не хватает: ничего, все 3 файла на месте
```
