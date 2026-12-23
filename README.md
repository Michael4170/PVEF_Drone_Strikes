<img width="1152" height="648" alt="PVEF_Drone-Strikes_Workshop_1152x648" src="https://github.com/user-attachments/assets/d379912b-24c9-46cc-a988-a2fea457a38e" />


An add-on for PVE Framework (PVEF). Enemy FPV drones hunt your players anywhere on the map. A drone picks a random player, circles overhead for 2 to 3 minutes, then dives. Hear the buzz, find it and shoot it down before it strikes. Requires Realistic Combat Drones.

PVEF - DRONE STRIKES
An add-on for PVE Framework (PVEF).
Nowhere is safe. Every so often an enemy FPV drone picks out one of your players, wherever they are on the map, and comes for them. It isn't tied to bases or captures.
There is no message on screen. The buzz of the rotors is your warning.

HOW IT WORKS
1. 
The first drone comes about 15 minutes into the round. After that, the next one launches 25 to 35 minutes after the last one finished.
2. 
It picks a random player on the US side and flies in from 700 m away.
3. 
It circles about 30 m above that player for 2 to 3 minutes. This is your chance to find it and shoot it down.
4. 
If nobody stops it, it dives and its OG-7V warhead goes off.
Strikes are not pinpoint. Most dives are aimed 4 to 14 m off the player, and the aim point is locked when the dive starts, so keep moving. About 1 in 10 is aimed straight at you. The drone also goes off on anything it hits on the way down, so a roof or a tree can save you.
Shoot it down and the warhead goes off in the air where the drone was hit.

GOOD TO KNOW
- 
Only one drone is in the air at a time, however many players are online.
- 
Dead players and players more than 25 m above the ground, such as in helicopters, are not picked.
- 
Players in ground vehicles can be picked. You can turn this off.
- 
If the target dies or can no longer be hunted, the drone switches to the nearest player it can hunt within 400 m. If there is nobody, it flies away.
- 
Server owners can set safe zones where players are not picked.

SETUP
Add the mod to your PVEF server along with Realistic Combat Drones, then start a round. There is nothing to place in the world.
The first run creates a config file in your server profile:
PVEF_DroneStrikes/config.json
Edit it and restart the server. You can change the timing, the hunted faction, safe zones, flight height and speed, how long the drone circles, how accurate it is, and optional on-screen warnings. Your file is never overwritten.
To try it quickly, set testMode to true. The first drone then launches after about a minute, circles for 30 seconds, and a new one follows every 5 minutes. Turn it off before you go live.

REQUIRES
Realistic Combat Drones by SalamiBoiDev, which provides the drone model, rotors, sound and warhead.
This is an add-on for PVE Framework (PVEF), so run it alongside PVEF Core.

Suggestions and bug reports welcome via https://discord.gg/SsM7r8b7ae or through the Github page https://github.com/Michael4170/Laptop-Arsenal
