<img width="1152" height="648" alt="PVEF_Drone-Strikes_Workshop_1152x648" src="https://github.com/user-attachments/assets/d379912b-24c9-46cc-a988-a2fea457a38e" />


PVEF - DRONE STRIKES [ALPHA]

An add-on for PVE Framework (PVEF).

Nowhere is safe. Every so often an enemy FPV drone picks out one of your players, wherever they are on the map, and comes for them. It isn't tied to bases or captures.

HOW IT WORKS

1. The first drone comes about 15 minutes into the round. After that, the next one launches a while after the last one finished. The more players are online, the shorter the wait: about 30 minutes for up to 8 players, down to about 10 minutes for 36 or more.
2. It picks a random player on the US side and flies in from 700 m away.
3. It circles about 30 m above that player for 2 to 3 minutes. This is your chance to find it and shoot it down.
4. If nobody stops it, it dives and its OG-7V warhead goes off.

Strikes are not pinpoint. Most dives are aimed 4 to 14 m off the player, and the aim point is locked when the dive starts, so keep moving. About 1 in 10 is aimed straight at you. The drone also goes off on anything it hits on the way down, so a roof or a tree can save you.

Shoot it down and the warhead goes off in the air where the drone was hit.

All settings and timings are adjustable through the JSON once loaded on the server.

GOOD TO KNOW

- Only one drone is in the air at a time. More players means they come more often, not that several come at once.
- Dead players and players more than 25 m above the ground, such as in helicopters, are not picked.
- Players in ground vehicles can be picked. You can turn this off.
- If the target dies or can no longer be hunted, the drone switches to the nearest player it can hunt within 400 m. If there is nobody, it flies away.
- Your MOB is a safe zone. The mod finds it on every map, and nobody within 300 m of it is picked.
- Server owners can add more safe zones, or turn off the MOB one.

SETUP

Add the mod to your PVEF server along with Realistic Combat Drones, then start a round. There is nothing to place in the world.

The first run creates a config file in your server profile:
PVEF_DroneStrikes/config.json

Edit it and restart the server. You can change the timing and how it scales with player count, the hunted faction, safe zones, flight height and speed, how long the drone circles, how accurate it is, and optional on-screen warnings. Your file is never overwritten.

To try it quickly, set testMode to true. The first drone then launches after about a minute, circles for 30 seconds, and a new one follows every 5 minutes. Turn it off before you go live.

Suggestions and bug reports welcome via https://discord.gg/SsM7r8b7ae or through the Github page https://github.com/Michael4170/PVEF_Drone_Strikes

REQUIRES

Realistic Combat Drones by SalamiBoiDev, which provides the drone model, rotors, sound and warhead.
