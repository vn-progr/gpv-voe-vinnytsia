# Увага! Проєкт переїхав. Актуальні дані можна отримати на https://github.com/oldevnet/eos_ua

# GPV VOE Vinnytsia - Графіки відключень світла Вінницька область

> **Автоматична система парсингу та візуалізації графіків планових відключень електроенергії для Вінницької області**

## 📋 Опис

Цей репозиторій містить:

- **Парсер даних** - автоматично отримує дані про планові відключення з системи e-svitlo.com.ua
- **Генератор таблиць** - створює PNG-таблиці з графіками відключень по чергам
- **GitHub Actions** - автоматичне оновлення даних та графіків кожні 10-30 хвилин

### Структура даних

Дані охоплюють **12 черг** (6 груп по 2):
- **Черга 1.1, 1.2** - Перша група
- **Черга 2.1, 2.2** - Друга група
- **Черга 3.1, 3.2** - Третя група
- **Черга 4.1, 4.2** - Четверта група
- **Черга 5.1, 5.2** - П'ята група
- **Черга 6.1, 6.2** - Шоста група

Дані відображаються у вигляді **24 часових слотів** (00-01, 01-02, ..., 23-24).

## 📊 Структура проекту

```
gpv-voe-vinnytsia/
├── .github/workflows/
│   ├── parser.yml                      # Парсинг даних з e-svitlo
│   └── render-png-all-type.yml         # Генерація PNG-графіків
├── scripts/
│   ├── parser.py                       # Парсер e-svitlo
│   ├── render_png.py                   # Генератор окремих таблиць (2 дні)
│   ├── render_png_all_today.py         # Таблиця всіх черг на сьогодні
│   └── render_png_all_tomorrow.py      # Таблиця всіх черг на завтра
├── data/
│   └── Vinnytsiaoblenerho.json         # JSON дані з графіками
├── images/Vinnytsiaoblenerho/
│   ├── gpv-1-1-emergency.png           # Таблиця для чергу 1.1 (2 дні)
│   ├── gpv-2-1-emergency.png           # Таблиця для чергу 2.1 (2 дні)
│   └── ...
│   ├── gpv-all-today.png               # Усі черги на сьогодні
│   └── gpv-all-tomorrow.png            # Усі черги на завтра
└── README.md                           # Цей файл
```

## 🔄 Рабочий процес

### 1. Парсинг даних (`parser.yml`)

**Частота:** Кожні 10 хвилин (01, 11, 21, 31, 41, 51 хвилина кожної години)

```bash
python scripts/parser.py
```

**Що робить:**
- Авторизується на e-svitlo.com.ua
- Отримує дані для 12 черг
- Трансформує у JSON формат (тільки сьогодні + завтра)
- Зберігає у `data/Vinnytsiaoblenerho.json`
- Комітує зміни у Git

**Вхідні дані:**
- 12 EIC (код абонента) - зберігаються в GitHub Secrets
- Логін/пароль - зберігаються в GitHub Secrets

### 2. Генерація PNG-графіків (`render-png-all-type.yml`)

**Частота:** Кожні 10 хвилин (06, 16, 26, 36, 46, 56 хвилина кожної години)

Генерує 3 типи таблиць:

#### A. Окремі таблиці на 2 дні (`render_png.py`)

```bash
python scripts/render_png.py --json data/Vinnytsiaoblenerho.json --out ./images/Vinnytsiaoblenerho
```

**Створює:** 12 PNG-файлів (по одному для кожної черги)
- `gpv-1-1-emergency.png` - черга 1.1 (сьогодні та завтра)
- `gpv-1-2-emergency.png` - черга 1.2 (сьогодні та завтра)
- і т.д.

**Таблиця містить:**
- Заголовок: "Графік відключень для Вінницька область"
- Назва черги (в жовтому прямокутнику)
- 24 часових слоти
- 2 рядки: сьогодні + завтра
- Легенда з 4 станами

#### B. Таблиця усіх черг на сьогодні (`render_png_all_today.py`)

```bash
python scripts/render_png_all_today.py --json data/Vinnytsiaoblenerho.json --out ./images/Vinnytsiaoblenerho
```

**Створює:** `gpv-all-today.png`
- Усі 12 черг на одній таблиці
- Тільки сьогоднішня дата
- 12 рядків (по одному для кожної черги)

#### C. Таблиця усіх черг на завтра (`render_png_all_tomorrow.py`)

```bash
python scripts/render_png_all_tomorrow.py --json data/Vinnytsiaoblenerho.json
```

**Створює:** `gpv-all-tomorrow.png`
- Усі 12 черг на одній таблиці
- Тільки завтрашня дата
- 12 рядків (по одному для кожної черги)
- Якщо даних немає - порожні білі клітинки

## 📊 Формат JSON даних

Структура `data/Vinnytsiaoblenerho.json`:

```json
{
  "regionId": "vinnytsia",
  "lastUpdated": "2025-12-07T10:56:27.561+02:00Z",
  "fact": {
    "data": {
      "1765058400": {
        "GPV1.1": {
          "1": "yes",
          "2": "yes",
          ...
          "6": "no",
          "7": "no",
          "8": "no",
          "9": "first",
          "10": "yes",
          ...
          "24": "yes"
        },
        "GPV1.2": { ... },
        ...
      },
      "1765144800": { ... }
    },
    "update": "07.12.2025 10:56",
    "today": 1765058400
  },
  "preset": {
    "sch_names": {
      "GPV1.1": "Черга 1.1",
      "GPV1.2": "Черга 1.2",
      ...
    }
  }
}
```

### Стани клітинок:

- **`"yes"`** - 🟩 Світло є (біла клітинка)
- **`"no"`** - 🟧 Світла нема весь час (повністю оранжева)
- **`"first"`** - 🟨 Світла нема другу половину часу (ліва половина біла, права - оранжева)
- **`"second"`** - 🟨 Світла нема першу половину часу (ліва половина оранжева, права - біла)

## 🔐 GitHub Secrets

Для роботи скриптів потрібні наступні Secrets:

```
ESVITLO_LOGIN           # Логін на e-svitlo.com.ua
ESVITLO_PASSWORD        # Пароль на e-svitlo.com.ua
ESVITLO_EIC_1_1         # EIC код для черги 1.1
ESVITLO_EIC_1_2         # EIC код для черги 1.2
ESVITLO_EIC_2_1         # EIC код для черги 2.1
ESVITLO_EIC_2_2         # EIC код для черги 2.2
ESVITLO_EIC_3_1         # EIC код для черги 3.1
ESVITLO_EIC_3_2         # EIC код для черги 3.2
ESVITLO_EIC_4_1         # EIC код для черги 4.1
ESVITLO_EIC_4_2         # EIC код для черги 4.2
ESVITLO_EIC_5_1         # EIC код для черги 5.1
ESVITLO_EIC_5_2         # EIC код для черги 5.2
ESVITLO_EIC_6_1         # EIC код для черги 6.1
ESVITLO_EIC_6_2         # EIC код для черги 6.2
```

## 🚀 Встановлення локально

### Вимоги:
- Python 3.9+
- pip

### Кроки:

```bash
# 1. Клонувати репозиторій
git clone https://github.com/olnet93/gpv-voe-vinnytsia.git
cd gpv-voe-vinnytsia

# 2. Встановити залежності
pip install cloudscraper matplotlib numpy

# 3. Отримати EIC коди та логін/пароль на e-svitlo.com.ua

# 4. Запустити парсер (потрібні環境 змінні)
export ESVITLO_LOGIN="your_login"
export ESVITLO_PASSWORD="your_password"
export ESVITLO_EIC_1_1="your_eic"
# ... інші EIC ...

python scripts/parser.py

# 5. Генерувати таблиці
python scripts/render_png_all_today.py --json data/Vinnytsiaoblenerho.json --out ./images/Vinnytsiaoblenerho
python scripts/render_png_all_tomorrow.py --json data/Vinnytsiaoblenerho.json
```

## 📈 Розписання GitHub Actions

| Workflow | Час | Частота | Дія |
|----------|------|---------|-----|
| **Parser** | :01, :11, :21, :31, :41, :51 | Кожні ~10 хв | Парсить дані |
| **Render PNG** | :06, :16, :26, :36, :46, :56 | Кожні ~10 хв | Генерує таблиці |

## 📝 Файли скриптів

### `parser.py`
- Авторизація на e-svitlo.com.ua
- Отримання даних для 12 черг
- Трансформація у GPV формат
- Збереження тільки сьогодні + завтра
- SHA256 хеш контенту

### `render_png.py`
- Генерує 12 окремих PNG-таблиць
- По одній таблиці на чергу
- 2 рядки: сьогодні + завтра
- Мультирядкові номери часів (00\n-\n01)
- Жовтий лейбл із назвою черги

### `render_png_all_today.py`
- Одна PNG-таблиця для всіх черг
- Тільки сьогоднішня дата
- 12 рядків (по одному на чергу)
- Висота клітинок: 0.5
- Висота фігури: `1.5 + (num_schedules * 0.5)`

### `render_png_all_tomorrow.py`
- Одна PNG-таблиця для всіх черг
- Тільки завтрашня дата
- 12 рядків (по одному на чергу)
- Порожні білі клітинки, якщо даних немає
- Шлях збереження: `images/Vinnytsiaoblenerho/gpv-all-tomorrow.png`

## 🎨 Кольорова схема

| Елемент | RGB Колір |
|---------|-----------|
| Оранжева (відключення) | `#FF8C00` |
| Біла (світло є) | `#FFFFFF` |
| Сірий заголовок | `#E7E6E6` |
| Сірий лейбл | `#D9D9D9` |
| Чорний бордюр | `#808080` |
| Жовтий фон (назва) | `#FFD700` |

## 📌 Примітки

- Таймзона: **UTC+2** (Київ)
- Дата оновлення формату: **DD.MM.YYYY HH:MM**
- Дані оновлюються в режимі реального часу
- Тільки сьогоднішня та завтрашня дати зберігаються
- Історичні дані не зберігаються

## 🔄 Комміти

Автоматичні комміти здійснюються:
- **parser.yml**: `"Update e-svitlo data: $(date)"`
- **render-png-all-type.yml**: `"Update schedules $(date)"`

## 📞 Контакти

- GitHub: [@olnet93](https://github.com/olnet93)
- Репозиторій: [gpv-voe-vinnytsia](https://github.com/olnet93/gpv-voe-vinnytsia)

## 📄 Ліцензія

MIT License

---

**Останнє оновлення:** 07.12.2025
