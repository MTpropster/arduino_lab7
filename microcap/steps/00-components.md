# Шаг 0. Подготовка исходных данных и компонентов

## Цель

До построения схемы определить, какие компоненты выбрать в Micro-Cap, где они находятся в палитре и какие параметры задать. Модель охватывает аналоговый канал: выход датчика → делитель → вход Arduino.

## Компоненты и расположение в палитре Micro-Cap 12

| Путь в палитре | Точное название компонента | Обозначение и параметр | Назначение |
|---|---|---|---|
| `Analog Primitives → Waveform Sources` | `Voltage Source` | V1, `DC 22.5`; в DC-анализе развёртка 0-30 V | Имитирует выход датчика |
| `Analog Primitives → Passive Components` | `Resistor` | R1 = 10 kOhm | Верхнее плечо делителя |
| `Analog Primitives → Passive Components` | `Resistor` | R2 = 2.2 kOhm | Нижнее плечо делителя |
| `Analog Primitives → Passive Components` | `Capacitor` | C1 = 100 nF | Фильтр параллельно R2 |
| `Analog Primitives → Passive Components` | `Diode` | D1, модель `DZ5V1` | В текущей схеме имитирует стабилитрон 5.1 V |
| `Analog Primitives → Connectors` | `Ground` | узел 0 | Общий нулевой потенциал |

В `Passive Components` также есть отдельный компонент `Zener`. Текущий исходник использует `Diode` с моделью `DZ5V1`, поэтому для повторения именно этой схемы выбирай `Diode` и задавай модель, а не заменяй его на `Zener` без изменения netlist.

## Скриншоты выбора компонентов

**Источник напряжения:** `Analog Primitives → Waveform Sources → Voltage Source`.

![Voltage Source в Waveform Sources](../images/step-00-components/voltage-source-palette.png)

**Пассивные компоненты:** `Resistor`, `Capacitor` и используемый здесь `Diode`. Компонент `Zener` не выделен: текущий netlist задаёт обратный пробой для `Diode` моделью `DZ5V1`.

![Resistor, Capacitor и Diode в Passive Components](../images/step-00-components/passive-components-palette.png)

**Общий узел:** `Analog Primitives → Connectors → Ground`.

![Ground в Connectors](../images/step-00-components/ground-palette.png)

## Размещение и параметры компонентов

Эти снимки подтверждают выбор компонентов и введённые номиналы до соединения схемы. Micro-Cap присвоил имена автоматически: V2, R3, R4, C2 и D2. Это допустимо на этапе расстановки; перед анализом переименуй их в V1, R1, R2, C1 и D1, как описано в [шаге 1](01-schematic.md).

| Компонент | Снимок | Что проверить |
|---|---|---|
| Источник напряжения | ![V2, DC 22.5 V](../images/step-00-components/voltage-source-settings.png) | Значение DC 22.5 V |
| Верхний резистор | ![R3, 10 кОм](../images/step-00-components/resistor-10k-settings.png) | 10 kΩ |
| Нижний резистор | ![R4, 2.2 кОм](../images/step-00-components/resistor-2k2-settings.png) | 2.2 kΩ |
| Конденсатор | ![C2, 100 нФ](../images/step-00-components/capacitor-100n-settings.png) | 100 nF |
| Диод | ![D2, модель DZ5V1](../images/step-00-components/diode-dz5v1-settings.png) | MODEL=DZ5V1; катод при соединении направить к выходу |
| Земля | ![Выбранный компонент Ground](../images/step-00-components/ground-placement.png) | Компонент Ground из Connectors |
## Подготовка

1. В панели Components раскрой `Analog Primitives`.
2. В `Waveform Sources` выбери `Voltage Source`.
3. В `Passive Components` выбери два `Resistor`, `Capacitor` и `Diode`.
4. В `Connectors` выбери `Ground`.
5. Задай указанные номиналы и модель D1 `DZ5V1` с параметрами `BV=5.1`, `IBV=1E-3`.
6. Рассчитай ожидаемый выход при V1 = 22,5 В: `U2 = 22.5 * 2.2 / (10 + 2.2) = 4.06 V`.

Далее перейти к [созданию схемы](01-schematic.md).

> Текущий график показывает около 5,41 В при V1 = 30 В, поэтому ограничение до 5,1 В ещё не подтверждено. Подробности приведены в [шаге 3](03-dc-analysis.md).


