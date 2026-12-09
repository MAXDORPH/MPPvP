# MPPvP — PvP for Mewgenics

**MPPvP** is an unofficial PvP mod for Mewgenics, a fork of the **Mewtiplayer** multiplayer mod.
Instead of fighting bosses alone, players meet each other in duels: your team of cats against your friend's team.

> **Playtest build.** The current version (1.2) is a build for playtesting: things may break, and feedback is very welcome.
> **Версия для плейтеста.** Текущая версия (1.2) — сборка для плейтеста: что-то может работать нестабильно, отзывы очень приветствуются.

[English](#english) · [Русский](#русский)

---

## English

### Versions

| Build | Players | File |
|---|---|---|
| **MPPvP** | 2 | `MPPvP_2players_1.2.zip` |
| **MPPvP4** | 2–4 | `MPPvP4_4players_1.2.zip` |

Download them from the [Releases](../../releases) page ([latest release: 1.2 playtest](../../releases/tag/v1.2)).
This is a **playtest** version: expect bugs and please report them.
Both builds are for **Mewgenics 1.2** (hotfix of December 4). They will not work on 1.1.

### How it works

**MPPvP (2 players)**

- `F1` opens and closes the mod menu. The host creates a lobby on the **Network** tab, the second player joins.
- The mode is chosen on the **PvP** tab:
  - **Separate runs** — each player has their own run on a shared seed; bosses are replaced with duels. You can choose: every mini-boss and boss / bosses only / only the final boss of the act.
  - **Shared run** — one run for two; the chosen fight types (normal, hard, mini-bosses, bosses) become duels.
- Blue (host) spawns in one corner of the arena, red in the opposite one. While your opponent is taking their turn, your controls are locked.
- A duel ends when one side has no cats left. Losing a duel does not end the run.

**MPPvP4 (up to 4 players)**

- Up to 4 players in a lobby (also works with 2 or 3). The host starts one run for everyone: same cats, same map and levels.
- Everyone plays their own run. Whoever reaches a mini-boss or boss first waits there; the next player to reach the **same** boss becomes their opponent. The other two players form their own pair the same way, so pairs depend on who gets there first.
- If the only available opponent is the same as last time and someone else can still arrive, the game waits up to 1 minute for a fresh opponent.
- If nobody else can reach that boss, the waiting player fights the boss alone.
- The scoreboard shows wins and losses for every player (menu → Duel settings and the Room tab).

### Installation

Every player installs the same version.

1. Close the game.
2. Open the game folder: `...\Steam\steamapps\common\Mewgenics\`.
3. Copy the contents of the downloaded zip there: `version.dll`, `chainloader.ini` and the `mods_mppvp` folder.
   If you already have a `chainloader.ini` with other mods, keep yours and only set:
   ```ini
   [Chainloader]
   ScanPath=mods_mppvp

   [LoadOrder]
   Mod10=ParaboxAPI.dll
   Mod11=MPPvP.dll      ; or MPPvP4.dll for the 4-player build
   ```
4. Don't install MPPvP and MPPvP4 at the same time, and turn off the regular Mewtiplayer.
5. To uninstall, delete `version.dll`, `chainloader.ini` and `mods_mppvp` from the game folder.

MPPvP and MPPvP4 lobbies can't see each other. All players must have the same build.

### Known limitations

- If the opponent disconnects, the run ends.
- Storage and inventory are fragile in multiplayer; avoid touching them during someone else's turn.
- Saves with cats from mods the other player doesn't have may cause errors.

### Credits

- **Megax** ([TheMegax](https://github.com/TheMegax)) — original Mewtiplayer mod. MPPvP is a fork of Mewtiplayer, made with Megax's permission.
- **MAXDOR** — MPPvP: PvP mode, 4-player mode, port to Mewgenics 1.2; ParaboxAPI.
- The mod is loaded by [Mewjector](https://github.com/TheMegax/Mewjector) (`version.dll`).
- Also by MAXDOR: [NEW GAME PLUS](https://www.nexusmods.com/mewgenics/mods/354) on Nexus Mods.

This is a fan-made mod, not affiliated with the developers of Mewgenics.

---

## Русский

### Версии

| Сборка | Игроков | Файл |
|---|---|---|
| **MPPvP** | 2 | `MPPvP_2players_1.2.zip` |
| **MPPvP4** | 2–4 | `MPPvP4_4players_1.2.zip` |

Скачать можно на странице [Releases](../../releases) ([последний релиз: 1.2 playtest](../../releases/tag/v1.2)).
Это версия для **плейтеста**: возможны баги, пожалуйста, сообщайте о них.
Обе сборки для **Mewgenics 1.2** (хотфикс от 4 декабря). На версии 1.1 не работают.

### Как это работает

**MPPvP (2 игрока)**

- `F1` открывает и закрывает меню мода. Хост создаёт лобби на вкладке **Network**, второй игрок заходит.
- Режим выбирается на вкладке **PvP**:
  - **Separate runs** — у каждого свой забег на общем сиде, вместо босса — дуэль. Можно выбрать: каждый мини-босс и босс / только боссы / только финальный босс акта.
  - **Shared run** — один забег на двоих, выбранные типы боёв (обычные, сложные, мини-боссы, боссы) становятся дуэлями.
- Синие (хост) появляются в одном углу арены, красные — в противоположном. Пока ходит соперник, ваше управление заблокировано.
- Дуэль заканчивается, когда у одной стороны не осталось котов. Проигрыш в дуэли не заканчивает забег.

**MPPvP4 (до 4 игроков)**

- В комнате до 4 игроков (работает и с 2, и с 3). Хост запускает один забег для всех: одинаковые коты, карта и уровни.
- У каждого свой забег. Кто первым дошёл до мини-босса или босса, ждёт; следующий, кто дошёл до **того же** босса, становится его соперником. Двое других так же образуют свою пару, поэтому пары зависят от того, кто дошёл быстрее.
- Если единственный соперник — тот же, что в прошлый раз, а кто-то ещё может подойти, игра ждёт другого соперника до 1 минуты.
- Если до этого босса больше никто дойти не может, ожидающий дерётся с боссом один.
- Таблица побед и поражений каждого игрока — в меню → Duel settings и на вкладке Room.

### Установка

У всех игроков ставится одна и та же версия.

1. Закройте игру.
2. Откройте папку игры: `...\Steam\steamapps\common\Mewgenics\`.
3. Скопируйте туда содержимое скачанного архива: `version.dll`, `chainloader.ini` и папку `mods_mppvp`.
   Если у вас уже есть `chainloader.ini` с другими модами, оставьте свой и укажите в нём:
   ```ini
   [Chainloader]
   ScanPath=mods_mppvp

   [LoadOrder]
   Mod10=ParaboxAPI.dll
   Mod11=MPPvP.dll      ; или MPPvP4.dll для версии на 4 игроков
   ```
4. Не ставьте MPPvP и MPPvP4 одновременно и отключите обычный Mewtiplayer.
5. Чтобы удалить мод, удалите из папки игры `version.dll`, `chainloader.ini` и `mods_mppvp`.

Комнаты MPPvP и MPPvP4 друг друга не видят. Версия у всех игроков должна совпадать.

### Известные ограничения

- Если соперник отключился, забег заканчивается.
- Хранилище и инвентарь в мультиплеере хрупкие — лучше не трогать их во время чужого хода.
- Сохранения с котами из модов, которых нет у другого игрока, могут вызвать ошибки.

### Авторы

- **Megax** ([TheMegax](https://github.com/TheMegax)) — оригинальный мод Mewtiplayer. MPPvP — форк Mewtiplayer, сделанный с разрешения Megax.
- **MAXDOR** — MPPvP: PvP-режим, режим на 4 игроков, порт на Mewgenics 1.2; ParaboxAPI.
- Мод загружается через [Mewjector](https://github.com/TheMegax/Mewjector) (`version.dll`).
- Также от MAXDOR: [NEW GAME PLUS](https://www.nexusmods.com/mewgenics/mods/354) на Nexus Mods.

Это фанатский мод, он не связан с разработчиками Mewgenics.
