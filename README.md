<div align="center">

# 🐉 Pokémon Battle Bot 🎮

### Твой личный покемон прямо в Telegram!

[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![pyTelegramBotAPI](https://img.shields.io/badge/Telegram-Bot-2CA5E0?style=for-the-badge&logo=telegram&logoColor=white)](https://github.com/eternnoir/pyTelegramBotAPI)
[![PokeAPI](https://img.shields.io/badge/PokeAPI-v2-EF5350?style=for-the-badge&logo=pokemon&logoColor=white)](https://pokeapi.co/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

*Создавай, сражайся, корми и прокачивай своего покемона!*

</div>

---

## 📖 О проекте

**Pokémon Battle Bot** — это весёлый и обучающий Telegram-бот на Python, в котором каждый пользователь может:

- 🥚 «вылупить» себе уникального покемона — обычного, **волшебника** или **бойца**;
- ⚔️ сражаться с покемонами других пользователей;
- 🍎 кормить своего любимца, чтобы он не терял силы;
- 📊 отслеживать здоровье, сытость и мощь питомца в реальном времени.

Имена и картинки покемонов берутся из открытого API **[PokeAPI](https://pokeapi.co/)** — так что каждый питомец по-настоящему уникален!

---

## ✨ Возможности

| Команда | Описание |
|--------|----------|
| 🎲 `/go` | Создать своего покемона (выпадает случайный класс) |
| ⚔️ `/attack` | Атаковать покемона собеседника *(в ответ на его сообщение)* |
| 🍖 `/feed_food` | Покормить покемона (сытость +20, максимум 100) |
| ⏱️ `/feed` | Лечебное кормление по таймеру (повышает HP) |
| 📊 `/info` | Показать полную информацию о покемоне |

### 🎯 Классы покемонов

- 🟡 **Pokemon** — обычный боец со сбалансированными характеристиками.
- 🔮 **Wizard** — волшебник. Имеет шанс **применить щит** и отразить атаку. Кормление раз в 30 секунд, +20 HP.
- 🥊 **Fighter** — боец. Каждая атака — **супер-атака** с бонусной мощью. Кормление раз в 10 секунд, +10 HP.

---

## 🛠️ Установка и запуск

### 1️⃣ Клонируй репозиторий

```bash
git clone https://github.com/твой_ник/имя_репозитория.git
cd имя_репозитория
