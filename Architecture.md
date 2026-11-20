# Архитектура

## Слои приложения

1. **UI-слой**
   - React-компоненты
   - Клавиатура, ручки управления
2. **Audio-слой**
   - `OscillatorNode`
   - `GainNode` (ADSR)
   - `AudioContext`
3. **Слой состояния**
   - Zustand-стор
   - Сериализация пресетов

## Компоненты

| Компонент | Ответственность | Технология |
|-----------|-----------------|------------|
| `Keyboard` | Ввод нот | React + Pointer Events |
| `Oscillator` | Генерация волны | Web Audio API |
| `Envelope` | ADSR-огибающая | GainNode + планировщик |
| `Synth` | Оркестрация | TypeScript |

## Диаграмма потока данных

```mermaid
graph TD
    A[User Input] --> B[Keyboard]
    B --> C[Synth Engine]
    C --> D[Oscillator]
    C --> E[Envelope ADSR]
    D --> F[GainNode]
    E --> F
    F --> G[AudioDestination]
```

## Формула огибающей ADSR

Амплитуда на этапе decay:

$$
A(t) = A_0 \cdot e^{-\frac{t}{\tau}}, \quad \tau = \frac{\text{decay}}{\ln(10)}
$$

Частота ноты из MIDI-номера:

$$
f = 440 \cdot 2^{\frac{n - 69}{12}}
$$

## Чек-лист готовности модуля

- [x] Осциллятор с выбором формы волны
- [x] ADSR-огибающая
- [ ] Полифония (8 голосов)
- [ ] Фильтр (low-pass)
- [ ] LFO-модуляция

## Пример кода

```typescript
export function midiToFreq(note: number): number {
  return 440 * Math.pow(2, (note - 69) / 12);
}
```