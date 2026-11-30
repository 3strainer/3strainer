# 3S Trainer 1.0

A training mode for **Street Fighter III: 3rd Strike** (990512) on **MiSTer FPGA**, running on Jotego's **JTCPS3**
core. Boxes, frame data and a frame meter, a parry display, a charge display, a practice dummy, replays and a
frame-by-frame viewer, on the hardware the game is played on in competition.

It comes in two editions, made from one program:

- **3S Trainer** (Stock + Training): the normal game, untouched until you choose **TRAINING** on the character select
  screen.
- **3S Trainer Training Only**: training alone, from power-on.

No game data is included. Each file patches your own copy of the game as it loads. 3S Trainer is free: get it only
from this repository's Releases page or from https://www.patreon.com/c/alianzlab.

## What you need

- A MiSTer with the **128 MB SDRAM module**.
- Jotego's **JTCPS3 core** and the current `jtbeta.zip`. On MiSTer, 3rd Strike can be played today only as a
  subscriber to Jotego's Patreon: https://patreon.com/jotego. 3S Trainer includes neither the core nor `jtbeta.zip`,
  and nothing in it gets around that.
- Your own **sfiii3nr1** set (`sfiii3nr1.zip`).

Tested with Jotego's JTCPS3 core, the latest beta as of 30 November 2026.

## How to install

1. Check that the normal game runs first, from Jotego's own file with your set. If it does, everything the trainer
   needs is in place.
2. Copy `3S Trainer.mra` (and `3S Trainer Training Only.mra`, if you want it) into `_Arcade` on the MiSTer's SD card.
   `sfiii3nr1.zip` and `jtbeta.zip` stay in `games/mame`.
3. Start **3S Trainer** from the Arcade menu. Loading takes about 15 seconds.
4. In the MiSTer menu, leave **BIOS region** (on the Switches page) at **Original**. The trainer is tested there only.

Each file keeps its own settings file, apart from the normal game's. MiSTer also keeps button maps per game, so if you
remapped the normal game, map 3S Trainer once too.

If MiSTer shows `md5 mismatch for rom 0`, your set is not the one the trainer expects. A wrong set can also load with no
message and misbehave: if the trainer does not start, or acts strangely from the first screen, check your set first.

## Check your download

Each file's SHA-256 is in [SHA256SUMS.txt](SHA256SUMS.txt) and here:

| File | SHA-256 |
| --- | --- |
| `3S Trainer.mra` | `1c99a25490be0f9fb91b9374b5bc6d7cc721e74701fe0e610ac4e5546d9d23a2` |
| `3S Trainer Training Only.mra` | `ccfdf09ce7cdfc600c1b830b460eeb1a982c601470556c22fd1add940478edc0` |

To check a file: on Windows, in PowerShell, `(Get-FileHash ".\3S Trainer.mra").Hash`; on macOS,
`shasum -a 256 "3S Trainer.mra"`; on Linux, `sha256sum "3S Trainer.mra"`. The result must match the table letter for
letter (PowerShell writes the letters as capitals; that still matches). If it does not, do not use the file.

## Your first training match

In **3S Trainer**, insert a coin and press Start as usual. On the character select screen, move the cursor down from
Yang (or up from Yun) to the **TRAINING** cell (it shows only while the cursor is on it) and press any punch or
kick. Pick the dummy's character first (**CHOOSE THE DUMMY**), then your own (**CHOOSE YOUR FIGHTER**). The match is
on Ken's stage. Gill is not offered.

As the stage appears, a short card shows the main controls. When the fight begins, the menu opens by itself, so you can
set things up before you play. Your opponent starts as the CPU: for a practice dummy, set **P2** to **Dummy** on the
Dummy tab with LP. HK closes the menu.

Out of the box, life refills after a combo and nobody is KO'd, the super meters stay full and the timer stays at 99.
Each has a switch on the Rules tab. Training is one round: it ends with a KO (with Health Refill off), the timer (with
Lock Timer off), a double KO or **Exit Training** on the Options tab, and the character select screen opens again.

If you do not choose TRAINING, you play the normal game, as the original.

**3S Trainer Training Only** starts with the region and warning screens, then goes straight to **CHOOSE THE DUMMY**: no
title screen, no coins and no credits. When training ends, you are back at CHOOSE THE DUMMY. Inside training everything
works as in 3S Trainer. Its menu's footer reads **3S TRAINER - Training Only 1.0**.

## The controls at a glance

Two buttons do almost everything: **Coin** and **Start**. On a pad the defaults are Coin = Select and Start = Start.
Hold a button for something big (the menu, record, delete); tap it for something quick (reset, play). Outside training,
both work as in the original game.

**In a training match**

| Press | What happens |
| --- | --- |
| **Coin**, hold 1 second | Opens or closes the menu. The game pauses while it is open. |
| **Coin**, tap | Puts both players back at their starting positions, and the camera back to the centre. |
| **Coin**, tap with the lever left or right | Puts the dummy in that corner, with you next to it. |
| Hold **Start**, press LP MP HP LK MK HK | Picks replay slot 1 to 6, in that order. |
| **Start**, tap | Plays the picked slot. |
| **Start**, hold half a second | Starts a recording into the picked slot. |
| **Start**, tap while recording | Stops and saves the recording. |
| Hold **Start + LP + MP**, half a second | Deletes the picked slot. |
| **P2 Start**, hold 2 seconds | P2 Human: the P2 controller plays P2. Hold again to go back. |
| **P2 Start**, tap | With a credit, a challenger joins and training ends. Without one, P2 goes back to the CPU. |

To record the dummy, set P2 to Dummy first: while you record, your controller moves the dummy. With P2 as the CPU, the
recording is what the CPU does.

**In the menu**

| Press | What happens |
| --- | --- |
| Up / Down | Picks a row. On the Credits tab: turns the page. |
| Left / Right | Changes the tab. |
| **LP** | Changes P1's column, or the row's one setting. On a row of choices: the next choice. |
| **LK** | Changes P2's column, or the row's one setting. On a row of choices: the choice before. |
| **HP** | Saves your settings and closes the menu. |
| **HK** | Closes the menu. |

**In Frame Step**

Record a replay first, then open it from the menu: Frame Step on the Record tab, LP.

| Press | What happens |
| --- | --- |
| Hold **Start**, press a slot's button | Loads that replay, frozen on its first frame. |
| **LP** | One frame forward. |
| **MK** | Back to the replay's first frame. |
| **Start**, tap | Hides or shows the hint. |
| **Coin**, hold 1 second | Asks Exit Frame Step? LP is yes, LK is no. |

## Saving your settings

It takes two steps: in the trainer's menu press **HP** (Settings Saved shows and the menu closes), then open the MiSTer
menu and choose **Save settings** on its System page. The core writes the save to the card only there.

P2 always starts as the CPU, the Frame Meter starts On, Stance's jumps are not saved (a jump is saved as Stand), and the
replays in the slots are not saved. After 8 saves in one power-on the banner reads Save Limit; it clears at the next
power-on. Training never changes the normal game's own settings, and Training Only keeps its settings apart from
3S Trainer's.

## Known limits

- Replays are lost at power-off.
- Frame Step goes forward and back to the start only. There is no single step back.
- With Guard All, the dummy blocks standing against a move that has a low among several hits.
- With P2 Human, replays and CPU Recording are off.
- Counter has no early start: a move with a motion comes out late by its motion, and after a block the take is one
  frame late. It does not answer a parry.
- The Frame Meter draws the game's own frames. For a few moves, among them those that throw a projectile, its blocks
  and its numbers can differ from Frame Data's figures. Where the two rows end, who acts first, is right.
- Rarely, on a frame where the game runs slow, a combo's DMG and STUN line reads 0 or does not show.
- In the dummy's pick, Q's plate box and name sit a little left of the white frame's line.
- With the JTCPS3 core's CRT scale on at factor +3 (in the core's own menu), MiSTer leaves out a few of the screen's
  columns: the 1 of the 1P tag on the TRAINING cell can lose its edge and read as IP. With CRT scale off it reads 1P.
- The trainer is tested with BIOS region at Original only.
- With every display on, heavy scenes can run slow on MiSTer. Switching some displays off helps.

## What's next

- **Coming next:** a web patcher for CPS-3 board owners using Darksoft's UniCD (standard and custom SH-2), for either
  edition. It also patches MAME's `sfiii3nr1` set.

## Credits

Directed by **ALIANZ**. Coded by **Claude Opus 5, Claude Fable 5.1 and Claude Opus 5.5** (Anthropic).

Special thanks to: grego2d, JOTEGO, SonSegaJP, effie3rd, Andrea Bogazzi, MiSTer FPGA Community, MAMEdev, Apstygo,
Giblet, PS2 3S Decomp Team, Gotta Be Legend, SuperCombo Wiki, SRK, The Jazzy Circuit, Fightcade. And to all 3rd Strike
players, worldwide: we made this with you in mind. Keep playing 3S!

The MRA files are built from Jotego's MRA for the JTCPS3 core, with his permission, and keep his notice and its licence
line.

## Terms

See [TERMS.md](TERMS.md). Street Fighter III: 3rd Strike is Capcom's. 3S Trainer is an unofficial fan project, not
affiliated with or endorsed by Capcom or Jotego.
