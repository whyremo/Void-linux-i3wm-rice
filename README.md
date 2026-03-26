# 🖥️ My Awesome i3 Config for Void Linux

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Void Linux](https://img.shields.io/badge/Void-Linux-4c566a?logo=voidlinux)](https://voidlinux.org/)
[![i3](https://img.shields.io/badge/i3-wm-52ad70?logo=i3)](https://i3wm.org/)

Моя конфигурация i3wm для Void Linux с красивым оформлением, удобными клавишами и полезными скриптами.

![Screenshot](screenshots/desktop.png)
*Скриншот рабочего стола*

## 📋 Содержание

- [Особенности](#особенности)
- [Требования](#требования)
- [Быстрая установка](#быстрая-установка)
- [Ручная установка](#ручная-установка)
- [Клавиатурные сокращения](#клавиатурные-сокращения)
- [Кастомизация](#кастомизация)
- [Устранение проблем](#устранение-проблем)
- [Лицензия](#лицензия)

## ✨ Особенности

- 🎨 **Современный дизайн** — прозрачность, тени, плавные анимации
- 🚀 **Быстрые клавиши** — интуитивные сочетания для всего
- 🖼️ **Динамические обои** — смена обоев каждый час
- 🔊 **Управление звуком** — клавиши медиаплеера
- 💡 **Управление яркостью** — поддержка ноутбуков
- 🔧 **Полезные скрипты** — автоматизация повседневных задач
- 📦 **Минимальные зависимости** — только необходимое

## 📦 Требования

### Базовые
- Void Linux (glibc или musl)
- i3-wm >= 4.20
- Python 3.8+ (для скриптов)

### Рекомендуемые
```bash
xbps-install -S picom feh rofi dunst polybar \
    xrandr xset acpi alsa-utils brightnessctl


🚀 Быстрая установка

# Клонируем репозиторий
git clone https://github.com/whyremo/Void-linux-i3wm-rice.git
cd Void-linux-i3wm-rice

# Запускаем установщик
chmod +x install.sh
./install.sh

# Или с опциями:
./install.sh --help          # Показать справку
./install.sh --minimal       # Только i3 без доп. пакетов
./install.sh --no-backup     # Не создавать бэкап


⌨️ Клавиатурные сокращения

--Основные

Комбинация	Действие
$mod + Enter	Открыть терминал
$mod + d	Запустить dmenu/rofi
$mod + q	Закрыть окно
$mod + Shift + q	Закрыть окно (принудительно)
$mod + Space	Сменить раскладку клавиатуры

--Навигация

Комбинация	Действие
$mod + h/j/k/l	Перемещение между окнами
$mod + Shift + h/j/k/l	Перемещение окон
$mod + e	Разметка окон (сплит)
$mod + f	Полноэкранный режим
$mod + w	Режим вкладок
$mod + s	Стековый режим

--Рабочие столы

Комбинация	Действие
$mod + 1-9	Переключиться на рабочий стол
$mod + Shift + 1-9	Переместить окно на рабочий стол

--Система

Комбинация	Действие
$mod + Shift + e	Выход из i3
$mod + Shift + r	Перезапустить i3
$mod + Shift + c	Перезагрузить конфиг
XF86AudioLowerVolume	Уменьшить громкость
XF86AudioRaiseVolume	Увеличить громкость
XF86AudioMute	Выключить звук
XF86MonBrightnessDown	Уменьшить яркость
XF86MonBrightnessUp	Увеличить яркость
