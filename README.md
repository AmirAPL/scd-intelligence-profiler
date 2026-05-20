# SCD Intelligence Profiler - Mobile App

A full-stack Expo React Native mobile app for personal cognitive assessment with backend sync, analytics, and gamification.

## Features

- **Authentication**: Google OAuth login
- **12-Axis Assessment**: Interactive radar chart with score sliders
- **Habit & Task Tracking**: Monthly habits and one-day tasks with XP rewards
- **Progress Analytics**: Charts for score progression and insights
- **Gamification**: XP, levels, streaks, and achievements

## Tech Stack

- **Frontend**: Expo Router, React Native, gifted-charts, SVG radar chart
- **Backend**: FastAPI, MongoDB
- **Auth**: Google OAuth

## Setup

1. Install dependencies: `npm install`
2. Start the app: `npm start`

## Backend

Set up FastAPI backend with MongoDB for data sync.

## Next Steps

- Implement radar chart component
- Add authentication flow
- Connect to backend API
- Add analytics screens
- Implement gamification features

---

## Как пользоваться

### Оценить себя
1. Открой вкладку **Assessment**
2. Для каждой категории честно выстави балл:
   - `0–20` — почти нет этого навыка
   - `20–40` — ниже среднего
   - `40–60` — средний уровень
   - `60–80` — выше среднего
   - `80–100` — исключительный уровень
3. Смотри как меняется многоугольник — он показывает твой уникальный профиль
4. Нажми **Save snapshot** чтобы сохранить

### Отслеживать прогресс
- Раз в неделю / месяц открывай приложение и заново выставляй баллы
- Сохраняй каждый раз — в History накопится история
- Сравнивай визуально как изменился твой профиль

### Оценивать других (персонажей, людей)
- Выстави баллы по твоей оценке человека
- Сохрани с именем (можно написать заметку в дате — она хранится как есть)

---

## Уровни

| Балл | Уровень |
|------|---------|
| 90–100 | **Exceptional** — исключительный |
| 75–89 | **Advanced** — продвинутый |
| 55–74 | **Proficient** — уверенный |
| 35–54 | **Developing** — развивающийся |
| 0–34 | **Emerging** — начальный |

---

## Категории

| Код | Полное название | Что измеряет |
|-----|----------------|--------------|
| FSIQ | Cognitive Intelligence | VCI, VSI, PSI, WMI, FRI и другие когнитивные индексы |
| FSEQ | Emotional Intelligence | Управление, понимание, восприятие эмоций |
| FSSQ | Social Intelligence | Навыки общения, лидерство, влияние, эмпатия |
| FSAQ | Mental Fortitude | Стрессоустойчивость, самоконтроль, выдержка |
| Strategy | Strategy & Planning | Построение, исполнение и адаптация стратегии |
| Psychology | Psychological Acuity | Профилирование, анализ поведения, горячее/холодное чтение |
| Deception | Deception & Persuasion | Обман, переговоры, сокрытие, убеждение |
| Manipulation | Influence & Control | Прямая, логическая, эмоциональная манипуляция |
| Thinking | Thinking Styles | Абстрактное, критическое, дивергентное мышление |
| Reasoning | Reasoning Ability | Дедуктивное, индуктивное, абдуктивное рассуждение |
| Misc | Knowledge & Perception | Паттерны, адаптивность, память, креативность |
| Foresight | Prediction & Traps | Предсказание, предвидение, ловушки |

---

## Где хранятся данные

Все данные сохраняются в **localStorage** твоего браузера — это хранилище прямо на твоём компьютере, в браузере. Никуда в интернет они не уходят.

> ⚠️ Если ты очистишь кэш браузера — данные удалятся.
> Чтобы не потерять историю, не используй режим инкогнито.

---

## Структура файлов

```
scd-profiler/
├── index.html   ← всё приложение (один файл)
└── README.md    ← эта инструкция
```

Ничего больше не нужно.

---

## Если хочешь добавить новые категории

Открой `index.html` в Блокноте (или любом текстовом редакторе).
Найди раздел `const CATEGORIES = [` — там список всех групп.
Каждая категория выглядит так:

```js
{ key:'fsiq', label:'FSIQ', desc:'Cognitive Intelligence', color:'var(--fsiq)',
  about:'Описание категории.' },
```

Скопируй строку, измени `key`, `label`, `desc` и `about` — и она появится в приложении.

---

*Created for personal use. Based on SCD Scaling Categories doc by Lawlietfym.*
