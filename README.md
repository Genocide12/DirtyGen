<!-- GEN-REPO-SHOWCASE -->
<p align="center"><img src=".github/gen-cover.svg" alt="DIRTYGEN — project cover" width="100%"></p>

# DIRTYGEN

[Русский](#русский) · [English](#english) · [Website](https://genocide12.github.io/DirtyGen/) · [Releases](https://github.com/Genocide12/DirtyGen/releases) · [Issues](https://github.com/Genocide12/DirtyGen/issues) · [GEN Projects](https://genocide12.github.io/)

## Русский

Интерактивная страница артиста и музыкальных клипов, включая три версии трека «Смени канал».

[Инструкции и запуск](.github/GEN-GUIDE.md)

## English

Interactive artist and music-video page featuring three versions of the track “Change the Channel”.

[Setup and release notes](.github/GEN-GUIDE.md)

<!-- /GEN-REPO-SHOWCASE -->

<!-- GEN-CATALOG-OVERVIEW -->
## О проекте / About

**RU.** Интерактивная страница артиста и музыкальных клипов, включая три версии трека «Смени канал».

**EN.** Interactive artist and music-video page featuring three versions of the track “Change the Channel”.

[Каталог / Portfolio](https://genocide12.github.io/) · [GitHub](https://github.com/Genocide12/DirtyGen) · [Открыть / Open](https://genocide12.github.io/DirtyGen/)

<!-- /GEN-CATALOG-OVERVIEW -->

# DIRTYGEN — «Смени канал»

> Смени канал — смени взгляд.

**Смотреть:** https://genocide12.github.io/DirtyGen/

Клип на трек **«Смени канал»** — три канала, три версии звука, одна история.
Артист — **Грязный Гена** (Dirty G, DIRTYGEN).

| Канал | Версия | Длина |
|---|---|---|
| CH 01 | «Смени канал» — основная | 3:06 |
| CH 02 | «Смени канал» · NIGHT — ночная | 3:34 |
| CH 03 | «Смени канал» · DAWN — с рассветом | 4:19 |

Плюс страница артиста: имя, девиз проекта и ссылки на соцсети.
Переключение каналов — через вспышку помех: колесо мыши, свайп или стрелки.

## Как смотреть

- **колесо / свайп / ← →** — переключение каналов;
- **клик по DIRTYGEN** в шапке — сразу страница артиста;
- **клик по номеру канала** (CH 01 / 03) — выпадающий список всех страниц;
- **цифры 1–3** — прямой выбор канала, **0** — страница артиста;
- звук включается автоматически при старте.

## Ссылки

- YouTube: https://www.youtube.com/@igra_knyazey
- Telegram: https://t.me/graygendalf
- GitHub: https://github.com/Genocide12/DirtyGen

## Структура

```
├── index.html              # страница клипа
├── assets/
│   ├── css/app.css         # стили: помехи, глитч, CRT
│   ├── js/app.js           # логика каналов, меню, автозвук
│   └── img/                # обложка и постеры
├── video/
│   ├── ch1_main.mp4        # CH 01 — основная версия (3:06)
│   ├── ch2_night.mp4       # CH 02 — ночная версия (3:34)
│   └── ch3_dawn.mp4        # CH 03 — версия с рассветом (4:19)
├── frames_4k/              # исходные AI-кадры
└── aivideo/                # исходные AI-видео-сегменты
```

© Грязный Гена · трек «Смени канал»
