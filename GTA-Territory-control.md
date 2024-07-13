`Territory control` est un ensemble de scripts (`lua`) permettant de gérer un système de guerre de territoire sur GTA 5. L'objectif de ce projet n'est pas de vous fournir une solution clés en main à intégrer sur vos serveurs, mais plutôt une conception. Vous devrez ainsi reprendre certains bouts de script, et les réadapter.

## Les territoires

L'une des premières étapes est de définir des territoires sur votre carte, pour mon cas, j'ai utilisé la librairie [PolyZone](https://github.com/mkafrin/PolyZone) pour le faire.

Sur chaque territoire, on associe une variable `owner` si `null` alors le territoire est considéré comme "non revendiqué".

Dans chaque territoire, on retrouve un PNJ qui propose une "quête" pour le revendiquer

## Revendiquer un territoire 

Vous pouvez revendiquer un territoire "libre" (dont le `owner` est `null`).
Vous pouvez revendiquer un territoire contrôlé par un autre `owner` que vous uniquement si vous possédez plus de la moitié des territoires autour.

Dans chaque zone se trouve un PNJ :
 - soit sans marque particulière si son territoire n'est pas revendiqué
 - soit avec les vêtements du `owner` qui a revendiqué la zone

Ce PNJ propose une interaction pour "Revendiquer le quartier", il demandera alors d'effectuer une ou plusieurs tâches pour que vous récupériez la zone. 

Si le territoire est déjà revendiqué par un autre `owner` vous devrez effectue sur 72h trois quêtes à effectuer.

Vous ne pouvez pas tenter de prendre le contrôle de plusieurs territoires simultanément. Un timer de 72h se lance dès que vous acceptez la première quête d'un PNJ. Vous ne pourrez plus qu'interagir avec ce dernier pour les prochaines 72h.

Il faudrait, après la première attaque d'une zone déjà revendiquée, prévenir le propriétaire qu'une personne tente de récupérer sa zone.

## Les avantage à contrôler un territoire revendiqué

1. [How to claim territory](https://github.com/JustinMartinDev/gta-territory-control/wiki/How-to-claim-contest-a-territory)
2. How to contest already controlled territory
3. Advantage of controlling territory
4. Keep territory controlled
5. [Protected territory](https://github.com/JustinMartinDev/gta-territory-control/wiki/Protected-territory)

This repository provides scripts to create a territory control system in GTA.



In GTA map, the scripts will generate some hexagon zones like the game Foxhole :

<img width="694" alt="Capture d’écran 2024-07-09 à 08 25 18" src="https://github.com/JustinMartinDev/gta-territory-control/assets/36707217/d2177546-0bcc-411d-96ba-5a206bc36579">

Each territory can have 2 states :
- controlled (I use the colors green, yellow and blue to display them)
- uncontrolled (I use the color gray to display it)

You will be able to configure the hexagon size, and after, please don't hesitate to remove some territory (hexagon) you don't want. Because it makes no sense to put territory near companies, police offices, ...


