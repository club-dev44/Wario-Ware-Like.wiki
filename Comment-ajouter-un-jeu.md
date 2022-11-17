# Ajout d'un Jeu au wario-ware-like

## Obtenir les droits d'écriture
- Envoyez un message sur le discord avec votre pseudo github pour obtenir les droits d'écriture

## Créer une branche
- Clonez le projet
- Checkout sur la branche dev
- Créez une branche qui a pour nom le même nom que votre jeu à partir de la branche dev

## Initialisation du projet
- Ouvrez le projet avec Unity
- Créez un dossier dans Assets/Jeu avec le nom de votre jeu
- Utilisz l'utilitaire de création de scene (File/New scene) pour créer une nouvelle scene avec le template "SceneJeuTemplate"
- <img width="230" alt="image" src="https://user-images.githubusercontent.com/62939298/202463100-17e5738d-c9f1-4648-a393-aba8d6963258.png">
- <img width="617" alt="image" src="https://user-images.githubusercontent.com/62939298/202463145-6574aadb-0605-4710-a338-19336434f428.png">
- Sauvegardez la scene dans le dossier créé

## Création du jeu
- Mettez **tous** les assets/sprites/scripts/prefabs/sons/etc... dans votre dossier 
- Tous les scripts créés doivent être sous votre namespace du même nom que votre jeu
- N'utilisez pas de script d'autres jeux/namespace et ne créez pas de dépendances 

## Merge request
- Une fois votre jeu terminé assurer vous que :
  - les fichiers inutile sont supprimés
  - votre code est propre
  - vous ne modifiez pas les build settings ou toute variable/gameobject global (GameManager, package)
  - vous êtes à jour avec la branch dev
- Créez une merge request avec:
  - un titre 
  - une description 
  - le nombre de joueur possible


