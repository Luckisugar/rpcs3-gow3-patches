# God of War III — RPCS3 patches

[![Stars](https://img.shields.io/github/stars/Luckisugar/rpcs3-gow3-patches?style=for-the-badge)](https://github.com/Luckisugar/rpcs3-gow3-patches/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)

Gameplay patches for the **God of War III** 01.00 executable on RPCS3. Author: **Luckysugar**.

These are optional cheats. They are not in RPCS3's downloaded patch list. RPCS3 loads them from your own `imported_patch.yml`.

## Contents

- [Game version](#game-version)
- [Patches](#patches)
- [Install](#install)
- [Português](#português)
- [Star history](#star-history)

## Game version

| | |
| --- | --- |
| Executable | `PPU-4d5c51503a81a327c2a99427390a395b8dcb3767` |
| App version | `01.00` |
| Serials | `BCUS98111`, `BCES00510`, `BCES00799`, `BCJS37001` |

The retail disc labeled v02.00 still ships this 01.00 executable. App version **01.03** is a different hash. These patches do not apply to it, and RPCS3 will not show them for that update.

## Patches

| Patch | What it does |
| --- | --- |
| Infinite Health | Fills Kratos's health only. |
| Infinite Magic | Skips Kratos's magic spend, including the God of War II magic in the Poseidon opening. Orb refills still apply. |
| Lifesteal | Kratos gains the health an enemy just lost, capped at his own maximum. |
| Unlimited Rage of Sparta | Skips both rage writes for Kratos only. |
| Infinite Item Meter | Kratos's orange item meter does not drop. Bow of Apollo, Head of Helios, Boots of Hermes. |
| Infinite Double Jump | The used-double-jump flag is never stored, so he can keep jumping in the air. |
| 2x Damage | Doubles health lost from a hit. Healing is unchanged. |
| 5x Damage | Multiplies health lost from a hit by 5. Healing is unchanged. |

2x Damage and 5x Damage share the group **Damage multiplier**. The patch manager lets you enable one of them.

Kratos takes that multiplier too. Leave Infinite Health on when either damage patch is on.

Lifesteal still runs with Infinite Health on, but the bar is already full, so you will not see it move.

Restart the game after you enable or update a patch. A session that is already running keeps the old code.

## Install

1. In RPCS3, open **Manage → Game Patches → Download latest patches** once, so the `patches` folder exists.
2. If `patches\imported_patch.yml` is not there yet, save [`imported_patch.yml`](imported_patch.yml) from this repo into that folder. The first line must stay `Version: 1.2`.
3. If that file already exists, paste this repo's `PPU-4d5c51503a81a327c2a99427390a395b8dcb3767` block into it. Leave your other games' blocks where they are.
4. Right-click **God of War III → Manage Game Patches**, tick what you want, and save.
5. Boot the game again.

Windows folder: `<RPCS3 folder>\patches\`

Linux: `~/.config/rpcs3/patches/`

macOS: `~/Library/Application Support/rpcs3/patches/`

## Português

Patches de gameplay para o executável **01.00** de God of War III no RPCS3. O disco marcado como v02.00 usa esse mesmo executável. A atualização **01.03** é outro hash e estes patches não entram nela.

Eles não fazem parte da lista que o RPCS3 baixa sozinho. O emulador lê o arquivo `imported_patch.yml` na pasta `patches`. Se o arquivo ainda não existe, copie o deste repositório. Se já existe, cole só o bloco `PPU-4d5c51503a81a327c2a99427390a395b8dcb3767` e mantenha o resto. A primeira linha do arquivo tem que ser `Version: 1.2`.

Depois: clique direito no jogo, **Manage Game Patches**, marque os patches e salve. Abra o jogo de novo. Um jogo já aberto continua com o código antigo.

2x Damage e 5x Damage ficam no mesmo grupo, então só um dos dois fica ligado. Kratos também recebe esse dano. Com Infinite Health ligado, a barra do Lifesteal não sobe porque ela já está cheia.

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=Luckisugar/rpcs3-gow3-patches&type=Date)](https://star-history.com/#Luckisugar/rpcs3-gow3-patches&Date)
