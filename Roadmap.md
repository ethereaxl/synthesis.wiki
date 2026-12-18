## Диаграмма Ганта (Q1, Sprint 1–3)

```mermaid
gantt
    title Synthesis — Q1 (PI-1)
    dateFormat  YYYY-MM-DD
    axisFormat  %d.%m

    section Audio
    #2 Осциллятор + ADSR            :a1, 2026-11-23, 2026-12-06
    #5 Полифония 8 голосов          :a2, 2026-12-07, 2026-12-20
    #6 Фильтр low-pass               :a3, 2026-12-21, 2027-01-10
    #7 LFO-модуляция                 :a4, 2026-12-21, 2027-01-10

    section UI
    #4 Виртуальная клавиатура        :u1, 2026-11-23, 2026-12-06
    #8 Пресеты в localStorage        :u2, 2026-12-21, 2027-01-10

    section Infra
    #11 CI на self-hosted runner     :i1, 2026-11-23, 2026-12-06
    #10 E2E Playwright               :i2, 2026-12-07, 2026-12-20
    #9 Unit-тесты midiToFreq         :i3, 2026-11-23, 2026-12-06
```

## Зависимости между командами

| Задача | Команда | Зависит от | Срок |
|--------|---------|------------|------|
| #5 Полифония | Audio | #4 Клавиатура (UI) — нужна для e2e | Sprint 2 |
| #10 E2E | Infra | #4 Клавиатура (UI), #5 Полифония (Audio) | Sprint 2 |
| #11 CI | Infra | - | Sprint 1 |

## Как контролируем зависимости

- Scrum of Scrums раз в неделю, блокеры и зависимости между `Audio`, `UI`, `Infra`.
- Зависимости фиксируются в issues (`blocked by #N`).
- Program Board - доска `SynthesisKanban` с группировкой по полю `Team`.