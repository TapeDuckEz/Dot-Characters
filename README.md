# Dot Characters

[English](#installation) · [Русский](#установка)

Custom animated characters for ChatGPT Pets and Dot. The artwork and animation were generated with AI and assembled into sprite sheets. Each character has nine animation states and sixteen look directions.

| Kuro (Chisa) | Femme Soule |
| --- | --- |
| ![Kuro](Kuro/animations/idle.gif) | ![Femme Soule](FemmeSoule/animations/idle.gif) |
| [Add to ChatGPT](https://chatgpt.com/s/sharepet_6b2c131bf2d48191b04ab1df8dee5e98) | [Add to ChatGPT](https://chatgpt.com/s/sharepet_6b2c131e54188191bcb7bd5fba70d2c2) |
| [Animations and files](Kuro/) | [Animations and files](FemmeSoule/) |

## Installation

### ChatGPT

Open **Add to ChatGPT** for the character you want and follow the prompts. Select your new character in the Pets or Dot appearance settings. In the desktop app, `/pet` shows or hides the floating companion.

### Manual installation

For a compatible desktop client:

1. Download the character's PNG sprite sheet and `pet.json` from its folder.
2. Place both files in `~/.codex/pets/<id>/` (Windows: `%USERPROFILE%\.codex\pets\<id>\`). Use the ID from `pet.json`: `kuro` or `femme-soule`. If you use a custom `CODEX_HOME`, use its `pets` directory instead.
3. Refresh the list in Settings → Pets and select the character.

Both sprite sheets use the v2 format (1536 × 2288 px). If your client does not support v2, use the sharing link instead. See the [official Pets documentation](https://learn.chatgpt.com/docs/pets).

### Install with an AI agent

Give ChatGPT Work or Codex this prompt:

> Install Kuro (or Femme Soule) from https://github.com/TapeDuckEz/Dot-Characters. Use the existing sprite sheet and pet.json or the ChatGPT sharing link. Check compatibility, keep my other pets unchanged, and show me how to select the installed character.

## Files

Each character folder contains the sprite sheet, manifest, portrait, animated GIF previews, individual frames and source artwork. No Blender installation is required. Kuro’s idle blink has been shortened in the sprite and GIF previews; actual desktop playback timing is controlled by ChatGPT. The transparency edges of Kuro’s exported frames and GIF previews have been cleaned.

## Credits and usage

- Kuro is fan art inspired by Kuchiba Chisa from *Wuthering Waves*. Character rights belong to KURO GAMES. [Fan-work guidelines](https://wutheringwaves.kurogames.com/p/en/produce.html).
- Femme Soule is an unofficial fan creation based on *PUKEY GODDESS SHOT TRICK* (*Drunken Goddess Reflux*). Character rights belong to Alliance Arts and the respective rights holders. [Fan-work guidelines](https://alliance-arts.co.jp/news-detail/2793/).

Project and artwork direction by TapeDuckEz; images generated with AI. These are unofficial, non-commercial fan assets for personal use. No original game files are included, and no affiliation with the publishers or OpenAI is implied. Respect the publishers' guidelines; do not use the assets for commercial distribution, AI training or NFTs.

---

## Установка

Dot Characters — коллекция анимированных аватаров для ChatGPT Pets и Dot, созданных с помощью ИИ.

1. Нажмите **Add to ChatGPT** под выбранным персонажем и добавьте его в свой аккаунт.
2. Выберите персонажа в настройках Pets или внешности Dot. В настольном приложении команда `/pet` показывает или скрывает питомца.

**Вручную:** скачайте PNG и `pet.json` из папки персонажа, поместите их в `~/.codex/pets/kuro/` или `~/.codex/pets/femme-soule/` (на Windows папка `%USERPROFILE%\.codex\pets\`). Обновите список Pets. Нужна поддержка атласа v2.

**Через ИИ:** 

> Установи Kuro (или Femme Soule) из https://github.com/TapeDuckEz/Dot-Characters. Используй готовые файлы или ссылку ChatGPT, не генерируй персонажа заново и не заменяй мои другие аватары.

Kuro — фан-образ Кучибы Чисы из Wuthering Waves, Femme Soule — неофициальная фан-работа по PUKEY GODDESS SHOT TRICK. Права на персонажей принадлежат правообладателям. Материалы предназначены для личного некоммерческого использования. Моргание Kuro ускорено в кадрах и GIF-предпросмотре; скорость плавающего питомца в Windows определяет приложение ChatGPT. Контуры кадров и GIF очищены от фоновых пикселей.
