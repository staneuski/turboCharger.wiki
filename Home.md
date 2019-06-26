# Порядок работы с программой

**Если что-то не работает – смотрим вкладку [*DEBUGGING*](https://github.com/StasF1/turboCharger#debugging)**

## [Pillow](https://files.pythonhosted.org/packages/d0/3e/4cc798796d4c3cdb9bf8a000cd6a3f4073879696b514038e5bff78a86300/Pillow-2.5.3.win-amd64-py2.7.exe#md5=33c3a581ff1538b4f79b4651084090c8)
Так как программа редактирует изображения, с использованием Python-модуля _Pillow_, то его нужно [скачать](https://files.pythonhosted.org/packages/d0/3e/4cc798796d4c3cdb9bf8a000cd6a3f4073879696b514038e5bff78a86300/Pillow-2.5.3.win-amd64-py2.7.exe#md5=33c3a581ff1538b4f79b4651084090c8) и установить (как это [сделать](https://github.com/StasF1/turboCharger/issues/2) для macOS или Linux), если же он уже установлен – переходим к следующему шагу.

## Выбор типа проекта

В файле _commonDict.py_:

-  Для расчёта по показателям двигателя выставляем параметр  `projectType = "TYPE1"` и выставляем данные своего двигателя.

-  Для расчёта по расходу и степени повышения давления выставляем параметр `projectType = "TYPE2"` и задаём степень повышения давления и расход.

## Компрессор
[Расчёт компрессора](https://github.com/StasF1/turboCharger/wiki/Расчёт-компрессора)

## Турбина
### [Расчёт радиально осевой турбины](https://github.com/StasF1/turboCharger/wiki/Расчёт-радиально-осевой-турбины)

### [Расчёт осевой турбины](https://github.com/StasF1/turboCharger/wiki/Расчёт-осевой-турбины)

---
[**Проект программы**](https://github.com/StasF1/turboCharger/releases/download/v4.1/turboCharger-v4.1_6DNK70-280.zip) с выставлеными настройками для расчёта крупного турбокомпрессора с осевой турбиной (для МОД 6ДНК70/280 или MAN 6S70ME-C8.2-GI-TII)

Ne = 19620 кВт - номинальная мощность

ne = 91 об/мин - номинальная частота вращения

G_K = 44.205/2 кг/с - расход воздуха через компрессор (два агрегата на двигатель)

Pi_K = 3.85 - степень повышения давления