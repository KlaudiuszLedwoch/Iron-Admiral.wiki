# Shared designs exchange

Since 1.2.77-beta.109. Players' ship designs and their battle records travel between all Iron Admiral players. Good designs spread, weak ones drop out, and every design carries the name of the player who made it.

## How it works

1. **You design and fight.** The mod keeps a battle record for every design: battles, wins, draws, losses, ships lost (`UserData\IronAdmiral\design_stats.csv`).
2. **You share.** With *Share logs* and *Share designs* on (F10 158 and 637, or the question in the main menu), the mod sends to the author your new shared designs when you save them in the designer (not generated `[gen]` ones, not those shipped with the mod; at most 30 at a time, each only once), and the battle record of your designs after each battle. *F10 > Ministry of Spanners > Share screenshots and designs* puts a zip of your 30 newest designs on your desktop and, with both switches on, also sends it at once. Up to 1.2.78.1 *Share logs* alone was enough; since 1.2.78.2 designs have their own switch, off until you say yes.
3. **The author's intake checks every file.** Each shipment carries a signature; files without it are rejected. A design must be a valid `.bindesign` (size, design id, not a duplicate of a design already in the pack) and is built in the game - a design the game cannot build is moved aside. Battle records must have the known columns and plausible numbers (wins + draws + losses not above battles, at most 200 battles per design per shipment).
4. **Accepted designs and records are published** in the [designs folder of the repository](https://github.com/KlaudiuszLedwoch/Iron-Admiral/tree/beta/designs), with a checksum for every file.
5. **Every player receives them.** At game start the mod downloads the designs and the record pool it does not have yet, checks each file against its checksum and adds new designs to the game's shared designs (it never overwrites a design you already have). No new beta is needed. Switch: F10 #319 *DesignExchange* (Ship design).

## What it changes in the game

**Design quality.** The AI and the designer rank shared designs by their battle record. A design that keeps winning is chosen more often, one that keeps losing less often. The more players share, the more battles stand behind each record and the faster the weak designs drop out. A record is never summed across shipments: the record with more battles is kept, so sending the same file twice changes nothing.

**Turn speed.** When a shared design fits the type, year and technology, the AI takes it instead of generating a new one. Generating designs is one of the slowest parts of the end of turn: in a 1934 test campaign the random ship generator alone took 5.0 s of one turn. Every good shared design for a type and period is a design the AI does not have to generate in that period.

**A challenge with your name on it.** An accepted design keeps its name and is listed with your name in `Mods\IronAdmiralDesigns\Community\CREDITS.txt` - the name you set in F10 (*ShareCreditName*), otherwise your random tester number. Its battle record shows how it does against everyone else's designs, in every campaign that uses it.

## Privacy

- **Logs** (F10 158): the log of each battle, an error found in the log (of the mod, the game or another mod) with the lines around it and the last lines of the log, and the session log when the game is closed. In the stable version 1.2.78.2 an error report holds only the last lines after an error of the mod.
- **Designs** (F10 637, only together with 158): each design you save in the designer and the battle record of your designs. Accepted designs and records are published on GitHub, go to every player and stay there.
- **Replays** (F10 488, also without 158): battles in which a ship was sunk. They may be shown publicly on Discord (#replays) and on the [replay page](https://klaudiuszledwoch.github.io/Iron-Admiral/replays/).
- **Only when you click:** your newest save with the current log, and the places of your aircraft on a carrier.

All four are off until you say yes or click. The files go to a private Discord channel of mine, each with a random tester number and the name you typed (F10 158), if any. The names of your Windows user and your PC, folder paths, web addresses and access keys are taken out of the logs first (1.2.78.2: only the Windows user name). An error report or session log that could not be sent waits on your PC (the newest 6 at most) and goes after a later start of the game; after 14 days, or if 158 is off by then, it is deleted unsent (since 1.2.79-beta.3). Received files are kept for 90 days.

 Downloading the shared designs needs no consent; it reads the public repository, like the update check.

## Order of designs

Historical classes come first; the players' designs follow them.

See also the [Design ranking](Design-ranking) - the best designs by battle record, with their designers.
