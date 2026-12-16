# Лабораторная 2. Выводы ячеек

[Открыть в Google Colab](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab02/solution.ipynb) · [Ноутбук на GitHub](../solution.ipynb) · [Отчёт](../README.md)

Номера соответствуют порядку ячеек в ноутбуке, включая текстовые. Показаны ячейки с сохранёнными результатами.

## 0. Установка и загрузка данных

**Ячейка 3**

```text
Вариант 13 ..\dataset\variant_13
```

**Ячейка 4**

```text
806 фото, 4 породы: chihuahua, Maine_Coon, miniature_pinscher, Persian
OpenCV 4.9.0 | numpy 1.26.4 | pandas 2.2.2
```

## Общие функции

**Ячейка 6**

```text
chihuahua_1.jpg (512, 341, 3) uint8
```

## 1.1 Четыре числа по каждому фото

**Ячейка 10**

```text
         width   height  mean_L   std_L  noise_sigma  sharpness
count   806.00   806.00  806.00  806.00       806.00     806.00
mean    398.28   372.87  121.45   57.66         1.14     446.75
std     111.92   109.99   31.77   14.36         1.15     698.29
min     117.00   149.00   33.49   21.84         0.00       5.85
25%     300.00   300.00  101.76   48.25         0.43      81.12
50%     375.00   357.00  122.84   57.01         0.84     209.77
75%     500.00   500.00  142.24   67.80         1.40     527.19
max    1280.00  1024.00  221.11  103.77        11.45    6895.27
```

**Ячейка 11**

```text
                    mean_L  std_L  noise_sigma  sharpness
breed                                                    
Maine_Coon          112.66  57.56         1.23     539.08
Persian             126.46  55.20         1.18     367.92
chihuahua           121.19  58.10         0.90     331.38
miniature_pinscher  125.35  59.83         1.27     550.09
```

## 1.2 Гистограммы

**Ячейка 13**

![1.2 Гистограммы, ячейка 13](histograms.png)

## 1.3 Освещённость

**Ячейка 17**

[![1.3 Освещённость, ячейка 17](preview/illumination.jpg)](illumination.png)

```text
              mean_L      std_L  color_shift
method                                      
clahe_L    51.745767  64.573195     0.435987
eq_L      124.505299  67.028072     0.355273
eq_rgb    127.163400  69.568042    10.962122
gamma      76.723022  64.275220     3.182208
original   37.665431  54.259654     0.000000
```

## 1.4 Свёртка руками

**Ячейка 19**

```text
0
```

## 1.5 Шум и фильтры

**Ячейка 22**

[![1.5 Шум и фильтры, ячейка 22](preview/noise.jpg)](noise.png)

```text
шум варианта: kind=sp amount=0.04
```

**Ячейка 25**

```text
                         noise       ms     psnr    ssim
filter                                                  
bilateral  kind=sp amount=0.04  13.5917  18.8320  0.3914
gaussian3  kind=sp amount=0.04   2.4283  26.2334  0.6384
gaussian5  kind=sp amount=0.04   0.2444  27.5164  0.6972
gaussian7  kind=sp amount=0.04   0.6713  27.9212  0.7331
mean3      kind=sp amount=0.04   0.5191  26.5960  0.6458
mean5      kind=sp amount=0.04   0.4788  27.4043  0.7007
mean7      kind=sp amount=0.04   0.3083  26.7486  0.6951
median3    kind=sp amount=0.04   0.4495  35.5648  0.9346
median5    kind=sp amount=0.04   1.7257  31.7202  0.8571
median7    kind=sp amount=0.04  17.2431  29.5846  0.7967
none       kind=sp amount=0.04   0.0013  18.8433  0.4323
```

**Ячейка 26**

[![1.5 Шум и фильтры, ячейка 26](preview/filters.jpg)](filters.png)

**Ячейка 27**

```text
                         noise       ms     psnr    ssim
filter                                                  
median3    kind=sp amount=0.04   0.4495  35.5648  0.9346
median5    kind=sp amount=0.04   1.7257  31.7202  0.8571
median7    kind=sp amount=0.04  17.2431  29.5846  0.7967
gaussian7  kind=sp amount=0.04   0.6713  27.9212  0.7331
mean5      kind=sp amount=0.04   0.4788  27.4043  0.7007
gaussian5  kind=sp amount=0.04   0.2444  27.5164  0.6972
mean7      kind=sp amount=0.04   0.3083  26.7486  0.6951
mean3      kind=sp amount=0.04   0.5191  26.5960  0.6458
gaussian3  kind=sp amount=0.04   2.4283  26.2334  0.6384
none       kind=sp amount=0.04   0.0013  18.8433  0.4323
bilateral  kind=sp amount=0.04  13.5917  18.8320  0.3914 median3
```

## 2.1 Один кадр по шагам

**Ячейка 32**

```text
Maine_Coon_168.jpg (384, 512, 3) значения trimap: [1 2 3]
```

**Ячейка 33**

[![2.1 Один кадр по шагам, ячейка 33](preview/pipeline.jpg)](pipeline.png)

## 2.2 Функция `segment` и выбор канала

**Ячейка 37**

```text
      mean_iou  median_iou
gray     0.469       0.450
S        0.397       0.352
```

## 2.3 Что даёт каждый шаг

**Ячейка 39**

```text
канал: gray | фильтр: median3
                          mean_iou  median_iou
1 только Оцу                 0.300       0.234
2 + фильтр из части 1        0.300       0.232
3 + полярность               0.416       0.399
4 + морфология               0.450       0.431
5 + заливка и компонента     0.469       0.450
```

## 2.4 Признаки формы

**Ячейка 42**

```text
          filename      breed species       iou  area_frac    perimeter   x  \
0  chihuahua_1.jpg  chihuahua     dog  0.171775   0.600852  2005.449915   0   
1  chihuahua_2.jpg  chihuahua     dog  0.262913   0.364653  2527.103805  35   
2  chihuahua_3.jpg  chihuahua     dog  0.178124   0.445479  2361.228695   0   
3  chihuahua_4.jpg  chihuahua     dog  0.291742   0.685984  4106.012528   0   
4  chihuahua_5.jpg  chihuahua     dog  0.327360   0.689924  3583.946512   0   

    y    w    h  elongation  circularity  solidity  
0   0  341  425    1.247059     0.327777  0.821182  
1   0  477  341    1.400000     0.125276  0.532579  
2  38  341  442    1.295070     0.175301  0.664426  
3   0  512  384    1.334204     0.100527  0.689678  
4   0  512  384    1.334204     0.132706  0.699016
```

**Ячейка 43**

```text
                         iou  area_frac  elongation  circularity  solidity
breed                                                                     
Maine_Coon          0.509941   0.441577    1.483101     0.306341  0.722261
Persian             0.535662   0.457611    1.432385     0.349285  0.753671
chihuahua           0.404809   0.417004    1.452899     0.291830  0.697899
miniature_pinscher  0.425570   0.421843    1.572782     0.279074  0.697363
```

## 2.5 Лучшие и худшие маски

**Ячейка 45**

[![2.5 Лучшие и худшие маски, ячейка 45](preview/best_worst.jpg)](best_worst.png)

## Выгрузка

**Ячейка 47**

```text
вариант 13 | шум kind=sp amount=0.04 | BEST_FILTER = median3 | CHANNEL = gray
не хватает: ничего, все 9 файлов на месте
```
