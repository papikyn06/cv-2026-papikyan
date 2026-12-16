# Компьютерное зрение — 2026

- **Студент:** Папикян Сергей Сережевич
- **Вариант данных:** 13

Репозиторий с решениями лабораторных работ курса [«Компьютерное зрение»](https://github.com/ykvnkm/computer-vision-course).

## Работы

| № | Тема | Папка | Статус |
| --: | --- | --- | --- |
| 1 | Среда, репозиторий и первый взгляд на данные | [lab01](lab01/) | сдана |
| 2 | Классическая обработка: фильтры, пороги, контуры | [lab02](lab02/) | сдана |
| 3 | Данные: разметка, дубликаты, разбиение, аугментации | [lab03](lab03/) | сдана |
| 4 | Классификация и перенос обучения | [lab04](lab04/) | сдана |
| 5 | Детекция объектов | [lab05](lab05/) | сдана |

## Как запустить

В каждой папке есть отчёт, выполненный блокнот и результаты. Для запуска в Google Colab откройте нужную ссылку и выберите «Выполнить все». Вариант 13 задан заранее. Для работ 4 и 5 включите GPU.

[Работа 1](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab01/solution.ipynb) · [Работа 2](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab02/solution.ipynb) · [Работа 3](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab03/solution.ipynb) · [Работа 4](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab04/solution.ipynb) · [Работа 5](https://colab.research.google.com/github/papikyn06/cv-2026-papikyan/blob/main/lab05/solution.ipynb)

Для локального запуска установите зависимости в отдельном окружении Python 3.11 из корня репозитория.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

Первая ячейка подготовки данных скачивает вариант курса. При первом запуске нужен интернет. Работы 4 и 5 используют [групповое разбиение](lab03/results/split.csv) из работы 3.
