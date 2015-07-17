#Génèse du projet
Le projet a été lancé par Erwan Mahé, appuyé par le [LabFab de Rennes](http://www.labfab.fr/). Après avoir vu les vidéos promotionnelles de [Air 2015](http://air2015.nl/), l'idée a été de mettre en place un système permettant de réaliser un spectacle aérien utilisant des drônes comme principal support.

Après quelques recherches, nous avons trouvé le projet [*spaxels*](http://www.aec.at/futurelab/en/referenzen/kategorie/kunst-am-bau/spaxels-klangwolken-quadrocopter/) par Ars Electronica, qui correspondait à l'idée du spectacle de drônes que nous avions en tête.

L'idée a ainsi été de créer un logiciel permettant les mêmes fonctionnalités que le logiciel utilisé par le projet _spaxels_, mais d'en faire une alternative libre, utilisant des technologies compatibles avec les drônes à notre disposition (notamment les autopilotes _APM_ et _PX4_).

Le projet a ainsi été confié à Amaury Louarn, dans le cadre d'un stage sous l'encadrement d'Erwan Mahé, afin de poser les premières briques du projet, et sera repris par le Labfab à partir de Août 2015.

#Recherches
Les recherches se sont portées sur les moyens de communication drône - station de contrôle au sol et les différentes fonctionnalités à prévoir pour l'application.

Tout d'abord, nous avons pris en compte le matériel à notre disposition. Nous avons 3 drônes de différentes tailles et de différentes formes (deux quadcopters et un hexacopter). Ces drônes ont aussi 2 cartes autopilote différentes : l'ardupilot 2.5 et la PX4 pixhawk.

Ainsi, pour coordonner tout cela, notre choix s'est porté sur le protocole MAVLink, car il est implanté de base sur ces deux cartes, qu'il est extensible (c'est à dire que l'on peut rajouter des nouveaux messages pour ajouter des fonctionnalités), et que c'est un protocole ouvert dont les spécifications sont disponibles sur internet (http://www.qgroundcontrol.org/mavlink/start). De plus, le protocole MAVlink se base sur un système d'identifiant de système, permettant de faire fonctionner plusieurs systèmes sur le même réseau (et ainsi il est posible de mettre jusqu'à 254 drônes et une station de contrôle au sol sur le même réseau).

Pour communiquer avec les différents drônes, nous utilisons la télémétrie intégrée aux cartes (avec des transmetteurs 443MHz).

Enfin, nous avons créé une liste des fonctionnalités à donner à l'application.