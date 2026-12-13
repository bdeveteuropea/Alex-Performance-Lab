# Alex Performance Lab

Application web de suivi running et trail, pensée pour un usage individuel et local.

## Ouvrir

Ouvre \`index.html\` dans un navigateur moderne, ou active GitHub Pages dans les paramètres du dépôt pour publier l’interface.

## Fonctionnalités

- Tableau de bord hebdomadaire et volume sur huit semaines.
- Calendrier mensuel, séances planifiées, marqueur réalisé et débrief (RPE, fatigue, douleur, réserve).
- Import Garmin \`.FIT\` et archives \`.ZIP\` contenant un ou plusieurs FIT.
- Synthèse des champs FIT courants : distance, durée, allure, fréquence cardiaque, dénivelé et nombre de points d’enregistrement.
- Objectifs de course, repères personnels, check-ins de récupération et export JSON.
- Stockage des FIT d’origine et des résumés dans le navigateur avec IndexedDB.

## Confidentialité et limites

L’application analyse les fichiers dans le navigateur. Les fichiers d’origine, les résumés et les réglages sont conservés localement sur l’appareil utilisé. Ils ne sont jamais téléversés dans GitHub par l’application. Les données ne sont pas synchronisées entre appareils et peuvent être effacées par le navigateur. Il n’y a pas de connexion à Garmin Connect ou Strava.

Les champs cardiaques présents dans un fichier sont affichés, mais seules les données cardiaques jugées fiables doivent servir aux zones ou aux modèles. L’import interprète les champs FIT standards les plus courants ; certains champs propres à un fabricant peuvent ne pas être reconnus.

