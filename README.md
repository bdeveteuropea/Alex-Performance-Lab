# Alex Performance Lab

Dashboard personnel de suivi de course sur route et de trail.

## Données publiées

À la demande explicite d'Alex, ce dépôt public contient les 24 archives ZIP Garmin actuellement fournies dans `data/raw/`, les fichiers FIT qu'elles contiennent et leur index dérivé dans `data/athlete.json`. La période couverte par ces archives est du 26 avril au 12 décembre 2026 : 80 936 points FIT et 224,088 km enregistrés. Les courses, objectifs, séances commentées, repères sportifs et informations de profil utiles au projet sont aussi décrits dans les fichiers de données.

Le fichier `data/project-blueprint.json` rassemble le périmètre présenté dans la conversation « Préparation Carlit 5h » : profil et contraintes de planification connues, inventaire et limites des données, cycle de coaching proposé, indicateurs, architecture souhaitée, feuille de route et exemples de maquette. La semaine du 14 au 20 décembre et les chiffres d'exemple du 4 × 9 minutes y sont explicitement marqués comme fictifs, et ne sont pas présentés comme un entraînement réel.

Les fréquences cardiaques du semi de Madrid 2026, du Trail de la Calme 2026 et du semi de Porto 2026 sont exclues des résumés et modèles dérivés car elles ont été enregistrées sans ceinture et déclarées non fiables. Les ZIP originaux restent inchangés et contiennent les mesures brutes enregistrées.

## Application

Le site publie un tableau de bord, un calendrier de séances manuel, l'historique, des analyses simples, les objectifs, des check-ins de récupération, le profil athlète et un centre de données avec les 24 liens vers les archives FIT originales. Le dossier de projet expose les fonctions prévues, les détails de la maquette, les options comparées et leur état réel. Les exemples sont clairement signalés comme fictifs.

Les imports FIT/ZIP ajoutés ensuite sont traités dans le navigateur et stockés dans IndexedDB sur cet appareil. Ils ne sont pas envoyés au dépôt ni synchronisés entre appareils. Il n'y a pas de connexion Garmin Connect ou Strava, de base distante, d'authentification applicative, de modèles physiologiques calibrés, ni de prédiction de performance validée. Les valeurs d'exemple affichées comme maquette ne sont pas des prescriptions.

## Publication et accès aux données

Le site est servi par GitHub Pages depuis `main` avec GitHub Actions. Le dépôt et les archives historiques sont publics. Les fichiers FIT originaux contiennent les traces GPS et les séries temporelles disponibles : toute personne peut les consulter et les télécharger.

Le site n'inclut que les données sportives et de planification connues et transmises pour ce projet. Les activités, séances ou horaires qui n'ont pas été fournis ne peuvent pas être ajoutés automatiquement.