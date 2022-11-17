# Ajout un Jeu au wario-ware-like

## Obtenir les droits d'écriture
- envoyé un message sur le discord avec votre pseudo github pour obtenir les droits d'écriture

## Créer une branche
- clone le projet
- checkout sur la branche dev
- créer une branche qui à pour nom le nom de votre jeu à partir de la branche dev

## Initialisation du projet
- ouvre le projet avec Unity
- créer un dossier dans Assets/Jeu avec le nom de votre jeu
- utilisé l'utilitaire de création de scene (File/New scene) pour créer une nouvelle scene avec le template "SceneJeuTemplate"
- <img width="230" alt="image" src="https://user-images.githubusercontent.com/62939298/202463100-17e5738d-c9f1-4648-a393-aba8d6963258.png">
- <img width="617" alt="image" src="https://user-images.githubusercontent.com/62939298/202463145-6574aadb-0605-4710-a338-19336434f428.png">
- sauvegarder la scene dans le dossier créé

## Création du jeu
- Mettre **tout** les assets/sprite/script/sprite/prefab/son/etc... dans votre dossier 
- Tout les script créer doivent être sous votre namespace qui à le nom de votre jeu
- vous n'utilisez pas de script d'autres jeux/namespace et ne créer pas de dépendances 

## Merge request
- une fois votre jeu terminez assuré vous que :
  - les fichiers inutile sont supprimé
  - votre code est propre
  - vous ne modifiez pas les build settings ou tout variable, gameobject global(GameManager, package)
  - vous êtes à jour avec la branch dev
- créer une merge request avec:
  - un titre 
  - une description 
  - le nombre de joueur possible


