Welcome to the CDS-BOT wiki !

TODO différentes page

***

# Diagramme de classe (v4)
![diagramme classe](https://cdn.discordapp.com/attachments/880140369197694986/895065501938630687/unknown.png)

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
| **desc**        | *Description du groupe*                                                                      |
| **name**        | *Nom du Groupe*                                                                              |
| **idMsg**       | *Id du msg Discord, permet de maj le msg + facilement*                                       |
| **nbMax**       | *Nombre maximum de joueurs dans le groupe*                                                   |
| **captain**     | *Id de l'User capitaine du groupe*                                                           |
| **members**     | *Tableau d'User contenant les membres du groupe, excepté le Capitaine*                       |
| **size**        | *Taille courante du tableau members (pour récupérer + facilement avec Mangoose, a revoir ?)* |
| **game**        | *Jeu prévu à chasser*                                                                        |
| **dateEvent**   | *Date prévue de l'event par le capitaine*                                                    |
| **dateCreated** | *Date de création du Groupe*                                                                 |
| **dateUpdated** | *Dernière date de maj du Groupe*                                                             |

| Game                |                                      |
|---------------------|--------------------------------------|
| **_id**             | *Identifiant généré*                 |
| **appid**           | *ID Steam du jeu*                    |
| **name**            | *Nom du jeu*                         |
| **isMulti**         | *true si multijoueurs en ligne*      |
| **isCoop**          | *true si coopération local/en ligne* |
| **hasAchievements** | *true si présence de succès*         |

| Job         |                                                     |
|-------------|-----------------------------------------------------|
| **_id**     | *Id du job*                                         |
| **when**    | *Date où le job va s'exécuter*                      |
| **what**    | *Nom de la fonction que le job va appeler*          |
| **args**    | *Arguments de la fonction a appeler*                |
| **pending** | *Status du job, true = en attente, false = terminé* |

| ConfigServer         |                                                 |
|----------------------|-------------------------------------------------|
| **_id**              | *Id du job*                                     |
| **serverId**         | *Id du serveur Discord*                         |
| **whitelistChannel** | *Tableau d'id des channels où le bot regardera* |