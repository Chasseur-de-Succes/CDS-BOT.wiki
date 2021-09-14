Welcome to the CDS-BOT wiki !

TODO différentes page

***

# Diagramme de classe
![diagramme classe](https://cdn.discordapp.com/attachments/880140369197694986/887388742061543454/unknown.png)

| User           |                                                   |
|----------------|---------------------------------------------------|
| **_id**        | *Identifiant généré*                              |
| **userId**     | *Identifiant utilisateur Discord*                 |
| **username**   | *Pseudo de l'utilisateur Discord* **A enlever ?** |
| **experience** | *Expérience de l'utilisateur*                     |
| **level**      | *Niveau de l'utilisateur*                         |
| **money**      | *Montant du porte-monnaie de l'utilisateur*       |
| **banned**     | *Témoin si l'utilisateur est banni ou non*        |
| **blacklisted**     | *Témoin si l'utilisateur est blacklisté ou non*        |
| **steamId**     | *Identifiant utilisateur Steam*        |

|      Group      |                                                                                              |
|:---------------:|----------------------------------------------------------------------------------------------|
| **_id**         | *Identifiant généré*                                                                         |
| **name**        | *Nom du groupe, unique, entre 3 et 15 char*                                                  |
| **nbMax**       | *Nombre maximum de joueurs dans le groupe [2-15]*                                            |
| **captain**     | *Id de l'User capitaine du groupe*                                                           |
| **members**     | *Tableau d'User contenant les membres du groupe, excepté le Capitaine*                       |
| **size**        | *Taille courante du tableau members (pour récupérer + facilement avec Mangoose, a revoir ?)* |
| **dateCreated** | *Date de création du Groupe*                                                                 |
| **dateUpdated** | *Dernière date de maj du Groupe*                                                             |
| **idMsg**       | *Identifiant du message Discord, permet de mettre à jour le message facilement*              |

| Game                |                                      |
|---------------------|--------------------------------------|
| **_id**             | *Identifiant généré*                 |
| **appid**           | *ID Steam du jeu*                    |
| **name**            | *Nom du jeu*                         |
| **isMulti**         | *true si multijoueurs en ligne*      |
| **isCoop**          | *true si coopération local/en ligne* |
| **hasAchievements** | *true si présence de succès*         |

|   Event   |                                        |
|:---------:|----------------------------------------|
| **_id**   | *Identifiant généré*                   |
| **group** | *Id du Groupe lié à l'Event*           |
| **titre** | *Titre de l'Event*                     |
| **desc**  | *Description de l'Event*               |
| **date**  | *Date où l'évènement doit se produire* |