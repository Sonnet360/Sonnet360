<p align="center">
  <img src="assets/banner-claude.svg" alt="Sonnet360 — AI-инструменты по-русски" width="100%">
</p>

<h3 align="center">Привет, я Sonnet360</h3>

<p align="center"><a href="https://github.com/Sonnet360/dsh-market-ru/releases/latest"><img alt="dsh-market-ru" src="https://img.shields.io/badge/dsh--market--ru-v4.0.0-D97757?style=flat-square&labelColor=3D3929"></a> <a href="https://sonnet360.github.io/market-ru/"><img alt="сайт" src="https://img.shields.io/badge/сайт-плагина-6A9B7B?style=flat-square&labelColor=3D3929"></a></p>

<p align="center">
  Собираю AI-инструменты, которые говорят по-русски: плагины для <a href="https://github.com/deepseek-ai/deepseek-harness">DeepSeek Harness</a>,<br>
  русификаторы редакторов и мелочи, которых не хватало в ежедневной работе.
  Открытый код, MIT, без ключей и телеметрии.
</p>

<br>

## Что делаю сейчас

- **Русский Plugin Market для DSH** — 15 400 описаний плагинов, категории, установленные плагины и русская локаль интерфейса. Словарь работает офлайн, новые карточки переводятся на ходу.
- **Инструменты русского текста** — исправление раскладки `en↔ru`, проверка орфографии и транслит прямо в композере.
- **Провайдеры моделей** — GigaChat и другие локальные шлюзы с автоматическим обновлением токенов.

<br>

## Проекты

<table>
<tr>
<td width="50%" valign="top">

### [dsh-market-ru](https://github.com/Sonnet360/dsh-market-ru)

Русская локализация Plugin Market: перевод карточек, поиск по-русски с синонимами, словарь, избранное, история версий и статический анализ безопасности.

<sub>`github:Sonnet360/dsh-market-ru`</sub> · [сайт плагина](https://sonnet360.github.io/market-ru/)

</td>
<td width="50%" valign="top">

### [dsh-ru-tools](https://github.com/Sonnet360/dsh-ru-tools)

Русские инструменты в композере DSH: раскладка, орфография, транслит — один клик, без внешних API.

<sub>`github:Sonnet360/dsh-ru-tools`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [dsh-gigachat-provider](https://github.com/Sonnet360/dsh-gigachat-provider)

GigaChat от Сбера как модель DSH: локальный OpenAI-совместимый шлюз с автоматическим OAuth.

<sub>`github:Sonnet360/dsh-gigachat-provider`</sub>

</td>
<td width="50%" valign="top">

### [dsh-chat-cleanup](https://github.com/Sonnet360/dsh-chat-cleanup)

Архивирует простаивающие чаты по сроку, с исключениями для отдельных диалогов.

<sub>`github:Sonnet360/dsh-chat-cleanup`</sub>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [gitposter](https://github.com/Sonnet360/gitposter)

Любой git-репозиторий → печатный постер A2: коммиты, heatmap, серии, языки. Один файл, без зависимостей.

<sub>`python gitposter.py`</sub>

</td>
<td width="50%" valign="top">

### [grok-build-russifier](https://github.com/Sonnet360/grok-build-russifier)

Русификатор Grok Build: словари NLS + DOM, безопасное восстановление оригинала.

<sub>`python russify.py`</sub>

</td>
</tr>
</table>

<br>

## Быстрый старт

```js
// DeepSeek Harness: Plugin Market → «Установить из…»
plugin_manager({ action: "install_bundle", target: "github:Sonnet360/dsh-market-ru" })
```

<br>

## Принципы

- **Русский — первый класс.** Не перевод ради галочки, а понятный интерфейс и поиск на родном языке.
- **Локально и предсказуемо.** Словари и кэш лежат в профиле, ключи — только ваши.
- **Маленькие инструменты, которые не мешают.** Один плагин — одна задача.

<br>

<p align="center">
  <a href="https://t.me/txbap"><img alt="Telegram" src="https://img.shields.io/badge/Telegram-txbap-D97757?style=flat-square&labelColor=3D3929"></a>
  <a href="https://www.tiktok.com/@txbap1"><img alt="TikTok" src="https://img.shields.io/badge/TikTok-txbap1-EAE4D7?style=flat-square&labelColor=3D3929&color=EAE4D7"></a>
  <a href="https://github.com/Sonnet360?tab=repositories&sort=stargazers"><img alt="Проекты" src="https://img.shields.io/badge/проекты-открытый%20код-6A9B7B?style=flat-square&labelColor=3D3929"></a>
  <img alt="Лицензия" src="https://img.shields.io/badge/лицензия-MIT-C9A227?style=flat-square&labelColor=3D3929">
</p>

<p align="center">
  <sub>Если что-то из этого сэкономило вам время — звезда на репозитории лучший способ сказать спасибо.</sub>
</p>
