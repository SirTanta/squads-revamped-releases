# Squads Revamped 0.1.4 (alpha)

Squads puts your whole squad on one page of the TantaSuite window: call, dismiss, recall, saved squads, and who walks whom.

For XI Forever Offline v0.5.0, in TantaSuite 0.1.7. File, date and SHA-256: TO CONFIRM.

> I have used an earlier test build in my own game. Version 0.1.4 passed 159 checks on a v0.5.0 test server that ran without a game window, and more than 500 offline tests. I have not played with 0.1.4 in the game yet. It is an alpha, so please expect rough edges.

## What is new

Since 0.1.3:

- While Squads is loaded, XI Forever's chat lines about recruits read as Squads. "[Recruit] Bob is on the way." becomes "[Squads] Bob is on the way." Nothing is hidden, and when you unload Squads the old words are back.
- While Squads is loaded, XI Forever's own Call and Dismiss answer that Squads does this now. They stay open for Classic mates and Trusts, and all of it is back when you unload Squads.
- **Attack my target** and **Stop**. Your own character is not moved and does not draw its weapon.
- **Order of "Call all"**: who comes first.
- **Change job**: a mate's main and support job, only those you have unlocked.
- **Add a bot player**: a bot player of your party becomes your squad mate. It asks before it does anything.

## Known limits

- Only New mates can be called, sent home and moved. A Classic mate is shown and left alone.
- Changing all five mates of a full party with a saved squad takes five clicks.
- Alliances: an attack order with XI Forever's alliances switched on was tried offline only.
- **Change job:** if you have not unlocked a mate's present job yourself, the mate cannot go back to it until you have. That is XI Forever's rule. The job keeps its level and gear.
- XI Forever's own menu windows keep their words. Only chat lines change.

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
