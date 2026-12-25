# Squads Revamped 0.1.4 (alpha)

Squads puts your whole squad on one page of the TantaSuite window: call, dismiss, recall, saved squads, and who walks whom.

For XI Forever Offline v0.5.0, in TantaSuite 0.1.7. File, date and SHA-256: TO CONFIRM.

> I have used an earlier test build in my own game. Version 0.1.4 passed 159 checks on a v0.5.0 test server that ran without a game window, and 513 offline tests of the add-on. I have not played with 0.1.4 in the game yet. It is an alpha, so please expect rough edges.

## What is new

This is the first public release, so here is first everything Squads does, and then what changed since 0.1.3, my last test build.

How each part was tried:

- **Server**: passed with this version on a v0.5.0 test server that ran without a game window. What the window looks like was not part of it.
- **Offline**: tried with this version on a stand-in for the game only, never on a server or in the game.

I have not tried any of it in the game with 0.1.4 yet.

### Everything Squads does

| Part | What it does | Tried |
|---|---|---|
| Your squad | One row for each mate: jobs with levels, who does the walking, what the mate is doing, and how long until the next call | Offline |
| HP and MP | In the row of a mate who is out, every two seconds | Offline |
| The portraits | A bar of the mates who are out. A click selects one | Offline |
| Call, Dismiss, Call all | One mate or as many as your party has room for, with the reason when somebody stays home | Server |
| Dismiss all | Sends your New mates home | Offline |
| Recall all | Home and straight back, with a record of the last ten recalls | Server, the record offline |
| Recall one mate | The same for one | Offline |
| Move | You pick for each mate whether Squads does the walking. Nobody is picked at the start | Server |
| Stay and Follow | For one mate, or all who have Move on | Server: Stay for one, Follow for all. The other two offline |
| Stay over a log out | A mate you told to stay stands there again after you log out and in | Offline |
| Distance | Close, normal or far | Server: normal. Close and far offline |
| Join fights | In a fight XI Forever takes the mates over. They follow you again after three quiet seconds | Server. Switched off: offline |
| Rest and help | The same while a mate rests or walks to help somebody | Offline |
| Saved squads | Up to 5. One mate for each click in a full party, and nobody goes home in a fight | Server. Editing them offline |
| Copy my presets from XI Forever | Who comes is copied. Yours over there stay as they are | Server |
| Limits | Switch XI Forever's call timer and its wait after a fall off for the calls you make in this tab. Both are off until you use them | Server: the call timer. The wait after a fall offline |
| When they fight and rest | Shows what you have set in XI Forever's own menu | Offline |
| Profile | The sixteen pieces of gear, numbers, skills with their caps, minutes of food | Server: gear, numbers and skills. Food offline |
| Merits | Shows a mate's merits and raises one after **Sure?** | Server |
| Attack my target, Stop | Sends your squad at your target and calls it back | Server |
| Order of "Call all" | Who comes first | Server |
| Change job | A mate's main and support job | Server |
| Add a bot player | A bot player of your party becomes your squad mate | Server |
| Together with GambitsRevamped | A mate GambitsRevamped runs is left alone, and the row says so. In this version the window calls it "Gambits" for short | Offline |
| Chat lines | XI Forever's lines about recruits read as Squads | Offline |
| Unload | Every mate goes back to XI Forever | Server |

Each part is explained in the [wiki](https://github.com/SirTanta/squads-revamped-releases/wiki).

### New since 0.1.3

- **Attack my target** and **Stop**, on the first page while somebody is out. Your own character is not moved and does not draw its weapon. A mate you told to stay keeps out of it, and so do the mates Squads walks while **Join fights** is off. The answer names them.
- **Order of "Call all"**, behind the three dots. It is the same order XI Forever's own menu uses.
- **Change job**, in the **Actions** of a mate at home or out. Only jobs you have unlocked are offered. A mate you told to stay still stays after it.
- **Add a bot player**, behind the three dots. It asks **Sure?** first. A real person is never on the list.
- XI Forever's chat lines about recruits read as Squads while it is loaded. "[Recruit] Bob is on the way." becomes "[Squads] Bob is on the way." A hint that names a closed command names the Squads tab instead. What a player types is never changed, and a line Squads does not know keeps all its words.

### Changed since 0.1.3

- While Squads is loaded, XI Forever's own **Call** and **Dismiss** answer that Squads does this now. They stay open for Classic mates and Trusts, and all of it is back when you unload Squads. This part belongs to TantaSuite itself.
- **Actions** is now there for a mate at home who still has to wait for the next call, because the job can be changed meanwhile.

### Fixed since 0.1.3

- Nothing that was wrong in 0.1.3 itself. What a review found in the new parts was fixed before this release.

### Removed since 0.1.3

- The hint "Attack and Stop: use XI Forever's own buttons." Squads has its own two now. XI Forever's still work.
- No feature was removed.

## Known limits

- Only New mates can be called, sent home and moved. A Classic mate is shown and left alone.
- Changing all five mates of a full party with a saved squad takes five clicks.
- A mate who follows can stop more than 10 yalms behind you, and comes along when you walk on.
- In somebody else's world your choices under **Limits** do not count, a merit cannot be raised and a bot player cannot be taken in. Tried offline only.
- Iron, Steel and Silver characters always keep their waits.
- Alliances: an attack order with XI Forever's alliances switched on was tried offline only.
- **Change job:** if you have not unlocked a mate's present job yourself, the mate cannot go back to it until you have. That is XI Forever's rule. The job keeps its level and gear. The window does not warn you yet.
- **Change job** does nothing while the mate fights or has a pet out, and it says so. In some worlds a mate who is out changes only in a town. Dancer, Scholar, Geomancer and Rune Fencer cannot be chosen.
- A bot friend who is not in your party is taken in with XI Forever's own menu, and so is letting a mate go.
- XI Forever's own menu windows, the launcher and the server log keep their words. Only chat lines change, and only those that come while Squads is loaded.
- The tab speaks of every mate as if they were a woman. That is only the wording of this version.

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/squads-revamped-releases/issues

Say which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How this release was checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page Verification of the [TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet), and for Squads alone on [What was tested](https://github.com/SirTanta/squads-revamped-releases/wiki/What-was-tested).

## Install and the way back

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP and start **TantaSuite Setup.bat**. Switch **SquadsRevamped** to **ON** and press **Install selected**.
3. Start the game and type `/suite`.

The way back: `/suite safe` in the game (`/suite safe off` ends it), or **More actions**, **Rollback** in the setup, or **Back to how it was before TantaSuite**. Keep the unpacked folder.

## Part of TantaSuite

Squads is one add-on of TantaSuite, a small box of optional add-ons.

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet)
- [The TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet)

## Source code

The source code of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download in the [releases of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases) (not public yet). It is under the GPL-3.0, like the release itself.

## Credit and licence

Squads begins from the squad code of XI Forever Offline v0.5.0. I would not have a squad to manage without that work, and I am grateful for it. Everything that was taken is listed in [LICENSE-AND-CREDITS](https://github.com/SirTanta/squads-revamped-releases/blob/main/LICENSE-AND-CREDITS.md).

It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
