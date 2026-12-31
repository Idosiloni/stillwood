# Stillwood

**One forest. Two hunters. One shot.**

A 1v1 sniper duel about camouflage and patience. Two people hide on the two sides of a wooded valley, and each of them looks for the other. Nothing on the screen tells you where they are. The forest does: a bush that shakes without wind, a twig that breaks, grass that lies flat.

![The gear screen](pictures/gear.jpg)

## Download

### [Download for Windows](../../releases/latest/download/Stillwood.zip)

About 460 MB, free, nothing to install.

1. Unzip the whole folder. Do not run the game from inside the zip.
2. Run `Stillwood.exe`.
3. Put on headphones. Half of this game is listening.

New here? Start with **Practice alone**, then **A quiet walk**: the target keeps still and you have all the time you want.

![Building a hiding place](pictures/place.jpg)

## How a round goes

1. **Look.** You see the valley from above and choose your suit, rifle, lens, one extra and one trick.
2. **Build.** You walk to your side and make a hiding place out of branches, a net and whatever grows there. Neither side can see the other yet.
3. **Duel.** One hit ends the round. A miss tells them where you are.
4. **Look back.** You see the shot again, and then both paths through the forest from above, with everything you did not notice.

Three rounds win the match. Every round has its own light: a cold morning, noon, evening, rain.

## What makes it different

- **Every mistake leaves a sign.** Bushes shake, grass stays flat, wet clothes leave marks, birds fly up, breath shows in the cold.
- **Your hiding place is yours.** Everything you put down shows first where it will stand. Tuck plants from the place itself into your suit, but remember that they wilt.
- **Lie to them.** A dummy on a string, a head that pops up, a banger, a cord that shakes an empty bush, a mirror that flashes like a lens.
- **Lying still is no way to win.** Look somewhere else with your trail camera, throw a stone to make them turn, and do not stay too long: a jay finds whoever does not move, and tells the whole forest.
- **A body, not a camera.** Lying down takes time, arms get tired, and a rested rifle is a steady one.

![Somebody stands right behind the crosshair](pictures/scope.jpg)

*Somebody is standing in this picture, right behind the crosshair.*

## Playing with a friend

One of you chooses **Duel a friend** and **Host a duel**. The other one types the address the game shows and presses **Join**.

- **In the same house or on the same network** this works straight away. If Windows asks about the firewall, both of you need to allow the game on private networks.
- **Over the internet** the address on the screen is not enough by itself. The host has to forward UDP port **7777** in the router and give the friend their public address. A simple invite button is planned.

## Controls

| Key | What it does |
| --- | --- |
| W A S D | Walk or crawl |
| Mouse wheel | Slower or faster. Slow is quiet |
| Shift | Run. While aiming: hold your breath |
| C, Z, Space | Crouch, lie down, stand up |
| Q, E | Hold to lean out to the left or right |
| Right mouse button | Raise the rifle |
| Left mouse button | Shoot |
| B | Binoculars or periscope |
| Middle mouse button | A pencil mark where something looks wrong |
| 1 to 5 | Take something out of your pack. Left button puts it down, the wheel turns it, right button puts it back |
| E | Tap to take back what already stands. At a bullet hole: a twig that points back to the shooter |
| F | Tuck plants into your suit |
| G | Pull the string of your trick |
| T | Hold to look through your trail camera |
| R | Hold and let go to throw a stone |
| Esc | Menu and settings |

## What you need

- Windows 10 or 11, 64-bit. There is no Mac version.
- A DirectX 12 graphics card, roughly a GTX 1660 Super or better (tested on one). If it does not run smoothly, choose **Faster** under Settings, Picture. Both players always see the same leaves and shadows.
- Headphones

## If something does not work

- **The first start takes a minute or two:** your graphics card prepares the forest once, and a bar shows how far it is. After that the game starts in a few seconds.
- **Unknown publisher:** Windows may warn you, because the game is home made and not signed. Choose **More info**, then **Run anyway**.
- **It does not start:** run `Engine\Extras\Redist\en-us\vc_redist.x64.exe` once.
- **Your friend cannot join:** check that both of you have the same version of the game and that the firewall allows it.

## Credits

- Made with Unreal Engine 5.9.
- The game was built with the help of Claude, an AI by Anthropic, including the code, the models and the texts.
- Recordings of the forest, steps, birds and more: [BigSoundBank](https://bigsoundbank.com) by Joseph Sardin (CC0)
- Recordings of the rifle: [Red Library: Guns Misc](https://archive.org/details/Red_Library_Guns_Misc), USC sound effect archive, on the Internet Archive (CC0)
- Font: Roboto (Apache 2.0). Sound in space: Resonance Audio (Apache 2.0). Both come with Unreal Engine.

The sources of every sound are in the `LICENSES` folder.

Stillwood uses Unreal® Engine. Unreal® is a trademark or registered trademark of Epic Games, Inc. in the United States of America and elsewhere. Unreal® Engine, Copyright 1998 - 2026, Epic Games, Inc. All rights reserved.
