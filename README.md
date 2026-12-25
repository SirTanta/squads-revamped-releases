# Squads Revamped

**Who is in your squad: call, dismiss, recall, and saved squads.**

A free, unofficial add-on of TantaSuite for XI Forever Offline v0.5.0. Version 0.1.4, an alpha.

> I have used an earlier test build in my own game. Version 0.1.4 passed 159 checks on a v0.5.0 test server that ran without a game window, and more than 500 offline tests. I have not played with 0.1.4 in the game yet. It is an alpha, so please expect rough edges.

![Calling the whole squad](https://github.com/SirTanta/squads-revamped-releases/raw/main/docs/media/squads-call-all.gif)

*A drawing with made-up mates, not a picture from the game.*

## What it is

Squads puts your whole squad on one page of the TantaSuite window. You call everybody or one mate, send them home, keep saved squads, and decide for each mate who does the walking: Squads or XI Forever.

## Why

I play XI Forever Offline myself and just wanted to do my own thing and have the freedom and flexibility to do it: my whole squad on one page, and a say in who walks where.

## What it does

- Your whole squad on one page, with job, level, HP, MP and what each mate is doing.
- Call, dismiss or recall everybody or one mate.
- Up to 5 saved squads. A saved squad is who comes, nothing else.
- Follow or stay for the mates you pick. Nobody is picked at the start.
- A profile with gear, numbers and skills, and merits from level 75 on.
- **Attack my target** and **Stop**, without drawing your own weapon.
- The order of **Call all**, a change of a mate's main and support job, and a bot player of your party as a new squad mate.
- XI Forever's chat lines about recruits read as Squads while it is loaded.

Every window and every button is explained in the [wiki](https://github.com/SirTanta/squads-revamped-releases/wiki).

## What you need

- XI Forever Offline v0.5.0, the game and the server, on Windows. The setup does not install on another version.
- TantaSuite 0.1.7. Squads is a tab in its window and does not run without it.
- New squad mates. Classic mates are shown and left alone.

## Install

1. Close the game. Press **STOP** in the launcher and close the launcher.
2. Unpack the whole ZIP. Inside your XI Forever Offline folder is easiest.
3. Start **TantaSuite Setup.bat**. Switch **SquadsRevamped** to **ON** and press **Install selected**.
4. In the launcher open **OPTIONS**, **Addons** and check that **TantaSuite_Core** and **TantaSuite_SquadsRevamped** are ticked.
5. Start the game. Press the small **TantaSuite** button, or type `/suite`.

Keep the unpacked folder: the way back is in its setup. More in the wiki: [Install](https://github.com/SirTanta/squads-revamped-releases/wiki/Install).

## Take it back

- **In the game:** type `/suite safe`. Every add-on is unloaded and your mates go back to XI Forever. `/suite safe off` loads them again.
- **The last change:** start the setup again, open **More actions** and choose **Rollback**.
- **Everything:** press **Back to how it was before TantaSuite** in the setup.

## Known limits

- Only New mates can be called, sent home and moved.
- Changing all five mates of a full party with a saved squad takes five clicks. I did that on purpose, so you never stand there alone.
- A mate who follows can stop more than 10 yalms behind you, and comes along when you walk on. That is how XI Forever's line works.
- In somebody else's world some of it is refused, such as raising a merit. I have not tried Squads there.

More: [Known issues](https://github.com/SirTanta/squads-revamped-releases/wiki/Known-issues).

## Report a problem

Found a problem? Open an issue: https://github.com/SirTanta/squads-revamped-releases/issues

Say which version you have, what you did and what happened. If there is one, add the file `Ashita\config\addons\TantaSuite\errors.log`. Look through it first: it can have names of characters in it. Never post a key or a password.

## How each release is checked

1. Offline tests.
2. Planted faults that the tests must catch.
3. Install, update and rollback rehearsals.
4. A full server test on a test world.
5. Side-by-side tests with all add-ons together.
6. An independent review.
7. Then play testing in the game.

What this version has really passed is on the page Verification of the [TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet), and for Squads alone on [What was tested](https://github.com/SirTanta/squads-revamped-releases/wiki/What-was-tested).

## Part of TantaSuite

Squads is one add-on of TantaSuite, a small box of optional add-ons.

- [TantaSuite, all in one](https://github.com/SirTanta/tantasuite-releases) (not public yet)
- [The TantaSuite wiki](https://github.com/SirTanta/tantasuite-releases/wiki) (not public yet)

## One person

My goal is fewer, more careful updates that don't break your game, so you rarely need Rollback. It's there if you do.

TantaSuite is a one-person project. That's why updates come only on the 1st and 15th of each month. A fix for a crash may come in between.

## Source code

The source code of this release is in the file `TantaSuite-0.1.7-source.zip`, beside the download in the [releases of TantaSuite](https://github.com/SirTanta/tantasuite-releases/releases) (not public yet). It is under the GPL-3.0, like the release itself.

## Credit and licence

Squads begins from the squad code of XI Forever Offline v0.5.0. I would not have a squad to manage without that work, and I am grateful for it. Everything that was taken is listed in [LICENSE-AND-CREDITS](https://github.com/SirTanta/squads-revamped-releases/blob/main/LICENSE-AND-CREDITS.md).

It is not made or supported by the XI Forever team or by Square Enix. Please do not send problems with it to them.

Free software under the GPL-3.0. Final Fantasy XI belongs to Square Enix. This is an unofficial fan project.
