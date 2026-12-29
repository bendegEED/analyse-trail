<p align="center">
  <img src="captures/icone.png" width="112" alt="">
</p>

<h1 align="center">Analyse Trail</h1>

<p align="center">
  Une application Mac qui analyse tes sorties de trail et de course à pied,<br>
  puis construit un programme vers ton prochain objectif.
</p>

<p align="center">
  <a href="https://github.com/bendegEED/analyse-trail/releases/latest"><strong>Télécharger la dernière version</strong></a>
</p>

![Écran d'accueil : prochaine séance, totaux de la semaine et dernière sortie](captures/accueil.png)

*Toutes les captures montrent des sorties inventées.*

## Ce que fait l'application

- **Analyser une sortie** : distance, D+ et D-, allure réelle et ajustée à la pente, profil d'altitude, tableau par kilomètre. Les fractionnés sont détectés, répétition par répétition.
- **Construire un programme** vers une date, une distance et un dénivelé, avec un avis franc : réaliste, tendu ou non réaliste.
- **Adapter ce programme** à ce que tu as vraiment couru et ressenti. Chaque modification cite sa règle, et rien ne change sans ton accord.
- **Préparer une course** : temps de passage d'après le GPX, ravitaillements, barrières horaires, matériel.
- **Suivre ta progression** : volumes, records, bilans, fractionnés, charge, douleurs.
- **Regarder ta posture** sur une vidéo de profil, en course ou en renforcement.

| Une séance | Le programme |
| --- | --- |
| ![Détail d'un fractionné](captures/seances.png) | ![Calendrier du programme](captures/programme.png) |

## Installer sur Mac

Il faut macOS 13 ou une version plus récente, sur Mac Intel ou Apple Silicon.

1. Télécharge `Analyse-Trail-1.5.zip` depuis la [dernière version](https://github.com/bendegEED/analyse-trail/releases/latest), puis ouvre-le.
2. Glisse « Analyse Trail » dans le dossier Applications.
3. Au premier lancement, macOS bloque l'ouverture, car l'application n'est pas certifiée par Apple. Ouvre Réglages Système, puis Confidentialité et sécurité, et clique sur « Ouvrir quand même ».
4. Dépose tes fichiers FIT, GPX ou TCX dans la fenêtre, ou l'archive complète exportée depuis Strava.

L'aide intégrée (menu Aide) explique chaque écran et chaque mesure.

## Essayer sur Windows

La version Windows est un premier essai : elle analyse une sortie et affiche le résultat en texte. Elle n'a ni les écrans, ni le programme d'entraînement, ni la posture. Ses calculs sont comparés à ceux du Mac par des tests automatiques, sur une sortie inventée.

1. Télécharge `Analyse-Trail-Windows-1.5.zip` depuis la [dernière version](https://github.com/bendegEED/analyse-trail/releases/latest) et extrais tout son contenu dans un dossier.
2. Fais glisser un fichier FIT, GPX ou TCX sur « Analyser une sortie.bat ».

Windows peut afficher un avertissement, car le programme n'est pas signé. Il faut un Windows 64 bits, sur processeur Intel ou AMD.

## Tes données restent chez toi

Il n'y a ni compte, ni mesure d'audience. Tes sorties restent sur ton ordinateur et ne sont envoyées nulle part.

L'application se connecte pour une seule raison : au lancement, elle demande à GitHub le numéro de la dernière version. GitHub voit alors ton adresse internet, comme pour une page web. Sur Mac, cette recherche se désactive dans Réglages, volet Données.

Pense à faire une sauvegarde de temps en temps : tes données n'existent que sur ton Mac.

## Limites à connaître

- **Ce n'est pas un avis médical.** Les seuils de douleur, les exercices de renforcement et les repères de posture n'ont pas encore été validés par un professionnel de santé. En cas de douleur, consulte.
- Le projet est jeune et encore en période d'essai. Le D+ et la reconnaissance du type de séance restent à confirmer sur davantage de sorties réelles.
- L'analyse de posture n'a pas encore été essayée sur la vidéo d'une vraie personne.
- La version Apple Silicon est compilée, mais n'a pas encore été essayée sur un Mac de ce type.

Un résultat te paraît faux ? Ouvre une [issue](https://github.com/bendegEED/analyse-trail/issues) en décrivant l'écart. Elle est publique : n'y joins pas ta trace, elle contient tes positions GPS.

## Droits

Tous droits réservés. L'application est gratuite pour un usage personnel. Elle ne peut être ni modifiée, ni redistribuée sans accord écrit. Son code n'est pas public : ce dépôt sert seulement au téléchargement et aux signalements.

La lecture des fichiers FIT repose sur le [SDK FIT de Garmin](https://github.com/garmin/fit-swift-sdk), soumis à sa propre licence. Ce projet n'est lié ni à Garmin, ni à Strava.
