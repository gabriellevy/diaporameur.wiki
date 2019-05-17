Logiciel générant un diaporama paramétrable.

Le diaporama peut contenir n'importe quel image y compris des gifs animés. Peut-être qu'y ajouter des vidéos serait une bonne idée.

Chaque image du dossier visé est référencée dans un fichier (un par image (->plus imple) ou un général ?). Ce fichier contient les données suivantes : 
 - catégorie de 'phase' de l'image parmi intro, courant, final

Au lancement du programme l'utilisateur peut paramétrer le diaporama de manière générale ainsi : 
 - choisir la durée entre chaque image (défaut 2000ms)
 - afficher image statique ou gif ou les deux (défaut)
 - activer/désactiver le système de phase de diporama (si il y a une phase intro et final ou rien du tout) et si il est activé on peut ajouter la durée de ces phases (temps en mn où se déclenche la phase courante, temps ou se déclenche le final)
 - bouton lancer le diaporama

En cours de diaporama l'utilisateur a les commandes suivantes : 
 - mode pause (le changement d'image automatique est désactivé mais tout le reste fonctionne)
 - passer à l'image suivante
 - catégoriser l'image (intro, courant, final)
 - supprimer l'image ?
 - passer à la phase suivante (intro vers courante, courante vers final...)