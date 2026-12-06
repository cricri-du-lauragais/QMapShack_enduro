# QMapShack_enduro
utiliser **QMapShack** et **BRouter** pour préparer des itinéraires en moto tout terrain
![](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/screenshots/legende/logo.png)
- documentation de **QMapShack** [ici](https://github.com/Maproom/qmapshack/wiki/DocQuickStartFrench)

**QMapShack** permet d'afficher plusieurs couches cartographiques et de calculer des itinéraires de diverses manières.

La première "couche" de carte est la couche vectorielle qui va être créée à partir des données **OpenStreetMap**, elle n'est pas indispensable mais permet de traduire à l'affichage les informations existantes dans **OpenStreetMap** comme par exemple la largeur d'un chemin, sa texture, son niveau de difficulté etc qui sont utilisées pour le calcul d'itinéraire.

Cette carte vectorielle est au format **GARMIN** et est compilée par l'utilitaire **mkgmap** qui permet via un style de formater les informations de façon pertinente (comme afficher des symboles rouge pour une difficulté par exemple)
- le style **mkgmap** pour faire n'importe quelle région du monde est [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/tree/main/mkgmap/style/qmapshack)
- mes cartes vectorielles (France / Espagne / Portugal) sont [ici](https://drive.google.com/drive/folders/1u9BwlJgjlj6ju5V3EXWNfKZ7py4GAkeK?usp=drive_link)
>  - **qmapshack_pays.img** inclus TYP qmapshack.typ => carte complète avec fond openstreetmap
    - végétation transparente avec "transparent.typ" pour superposition avec par exemple la couche strava heatmap et l'utilisation des fonds.
>  - **fond_pays.img** => couverture du sol avec typ "fond.typ"
>  - **courbes_pays.img** => courbes de niveaux 10m avec typ "courbe.typ"
>  - **ONF.img** => forêts domaniales et communales gérées par l'ONF en France
>  - **forets.img** => uniquement région occitanie, couverture sol depuis data IGN avec "forets.typ"
    
- les **TYP** qui vont avec les cartes vectorielles [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/tree/main/vector_maps/TYP)
>  - "scan25.typ" pour utilisation au dessus de l'IGN scan25
>  - "spain.typ" pour utilisation par dessus ortho ou lidar Espagnol
>  - "ONF.typ" pour couche forêts ONF.img
>  - "forets.typ" pour végétation IGN occitanie
>  - "fond.typ" pour sous-couche couverture sol
    
- légende de la carte [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/Legend.md)
- les tags utilisés pour trier les chemins[ ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/choix_chemins.md)
- les tags utilisés pour définir la difficulté [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/difficult%C3%A9_chemins.md)

la couche suivante peut être n'importe quelle carte en ligne comme les cartes **IGN** 1/25000 Française (ou le cadastre, les forêts ONF), ou la carte de chaleur **Strava**, ou encore **Google** ou **Via michelin** parmi la multitude existante.
- mes cartes online FR sont [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/tree/main/online%20maps)

ensuite pour profiter des altitudes / pentes il faut en suivant la documentation **QMapShack** configurer les **DEM**
- que vous pouvez télécharger [ici](https://www.viewfinderpanoramas.org/Coverage%20map%20viewfinderpanoramas_org3.htm)
- pour la France il est possible d'avoir une précision bien supérieure, [**voir le wiki**](https://github.com/cricri-du-lauragais/QMapShack_enduro/wiki/Elevation-de-l'IGN-avec-une-r%C3%A9solution-de-5m)

la dernière étape pour profiter de calculs d'itinéraires spécifiques moto tout terrain est toujours en suivant la documentation **QMapShack** de configurer **BRouter** (hors ligne) en lui ajoutant des profiles spécifiques
- mes profiles **BRouter** sont [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/tree/main/BRouter/profiles2)
- une explication plus détaillée sur les différents profils [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/BRouter_profiles.md)

les diverses couches avec copies d'écran [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/calques.md)

le calcul d'itinéraire selon les profiles copies d'écran [ici](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/BRouter_screenshots.md)

les questions les plus courantes [**FAQ**](https://github.com/cricri-du-lauragais/QMapShack_enduro/blob/main/FAQ.md)
