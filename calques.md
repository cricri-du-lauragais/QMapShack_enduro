**les couches telles que je les utilises**

ma vue principale

<img width="1037" height="808" alt="image" src="https://github.com/user-attachments/assets/e680cd05-72bd-428e-96e0-4bb6e0bf1ef1" />

composée des couches suivantes

<img width="267" height="537" alt="image" src="https://github.com/user-attachments/assets/2f679bdb-bceb-43f3-961f-9088e129df6c" />

j'active les couches strava à la demande pour ne pas surcharger le serveur et une meilleure lisibilité
l'ordre est important et ici j'utilise le typ "transparent" sur les couches "qmapshack_pays" pour pouvoir intercaler toutes les couches avant celles du haut "fond_pays" (qui sont donc derrière le reste)

en résumé j'utilise du plus loin vers le plus proche
- les fonds format garmin avec leur typ "fond.typ"
- les courbes de niveau sur l’Espagne (pour la France c'est le serveur wmts de l'IGN)
- forets au format garmin, vous n'êtes pas obligé de l'utiliser, ça ne couvre que l'occitanie
- ONF au format garmin qui est la couche des forets gérées par l'ONF
- courbes IGN qui sont lues depuis le serveur de cartes.gouv
- IGN LIDAR lues depuis le serveur cartes.gouv (ombrage relief à 1m très détaillé)
- les couches strava depuis un serveur proxy
- les couches openstreetmap par pays les plus complètes sans la couverture au sol avec le typ "transparent"

la transparence et le zoom d'apparition / disparition sont propre à chaque couches, ici

<img width="276" height="157" alt="image" src="https://github.com/user-attachments/assets/6873f685-5378-48d3-b16e-4a8ef060d692" />

visible j'usqu'au zoom 1km

<img width="270" height="313" alt="image" src="https://github.com/user-attachments/assets/3979e08d-ed86-42d4-bb64-8ecb722f890f" />

le LIDAR avec 2 instances qui s'enchainent

etc , vous le gérez à votre convenance. sauvegardez votre vue pour la recharger si besoin ;)

dans mon exemple de vue j'ai essayé d'optimiser la lisibilité aux différents zoom, la rapidité d'affichage et de téléchargement depuis les serveurs online.

ici une vue de plus loin

<img width="907" height="641" alt="image" src="https://github.com/user-attachments/assets/d382e1d3-fea1-4224-a092-0d7f4bd0716c" />

et de plus proche

<img width="1028" height="909" alt="image" src="https://github.com/user-attachments/assets/719780a2-11c5-4d36-9359-10b6b6ca4c18" />

avec les pentes (rouge au delà de 25°) si vous avez des DEM précis (ici 5m téléchargés sur le site de cartes.gouv, attention les fichiers sont très gros)

<img width="1012" height="1008" alt="image" src="https://github.com/user-attachments/assets/2c0c2435-ae43-492e-9b8b-2adbab340f0c" />

j'utilise aussi si besoin une vue avec les cartes IGN en arrière plan en provenance de cartes.gouv

une autre avec le cadastre toujours depuis cartes.gouv pour la France

même chose avec les photos satellite de l'IGN

et enfin une vue pour l'Espagne avec la topo en provenance des serveurs Espagnols.



