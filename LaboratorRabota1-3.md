# Отчет о лабораторных работах
# студент группы ИДБ-17-06 Медведев И.Ф.

## Лабораторная 1

Изначальное предложение: Швея шьёт рубашку

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_1/IDEF0.png)
Швея должна, в соответствии с заказом, с помощью машинки сшить рубашку из ткани

Диаграмма классов:

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_1/uml1.png)

Диаграмма прецедентов:

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_1/uml2.png)

## Лабораторная 2

На диаграмме изображён процесс пошивки рубашки.

Контекстная IDF0 диаграмма:

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_2/IDEF0_A0.png)

Подуровень IDF0 диаграммы:

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_2/IDEF0_A1-A3.png)

A1 Технолог получает на вход заказ и ткань. И в соответствии с заказом возвращает необходимую ткань.

A2 Технолог получив на вход ткань, согласовывает заказ с требованиями. На выходе получается дата, срок и схема пошива.

A3 Определившись с датой, сроком и схемы пошива швея шьет рубашку. На выходе получается рубашка.


DFD диаграмма:

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_2/DFD.png)

Технолог получает заказ, выбирает тип ткани указанный в нем. И формируют соответствующую запись в базе данных.

Диаграмма прецедентов:

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_2/UML.png)

## Лабораторная 3

Диаграмма последовательности

[Текст](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_3/diagram1) и [рисунок](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_3/diagramm1.png) диаграммы последовательности.

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_3/diagramm1.png)

Технолог создает запрос с описанием ткани, требуемой в заказе через веб-приложение, а швея на своей стороне веб-приложения получает тип ткани.

ER-диаграмма

[Текст](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_3/diagram2) и [рисунок](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_3/diagram2.png) диаграммы классов.

![none](https://github.com/IlyaMedvedew/Medvedew.github.io/blob/main/Lab_3/diagram2.png)

Ткань - запись в базе данных, которая относится к информационным потокам, и состоит из: типа ткани и ее описания

