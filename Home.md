Welcome to the CDS-BOT wiki !

TODO différentes page

***

# Diagramme de classe
![diagramme classe](https://cdn.discordapp.com/attachments/879355153151590422/880841673683394571/unknown.png)

| User           |                                                   | Group       |                                                                        |
|----------------|---------------------------------------------------|-------------|------------------------------------------------------------------------|
| **_id**        | *Identifiant généré*                              | **_id**     | *Identifiant généré*                                                   |
| **userId**     | *Identifiant utilisateur Discord*                 | **name**    | *Nom du groupe, unique, entre 3 et 15 caractères*                      |
| **username**   | *Pseudo de l'utilisateur Discord* **A enlever ?** | **nbMax**   | *Nombre maximum de joueurs dans le groupe, entre 2 et 15*              |
| **experience** | *Expérience de l'utilisateur*                     | **captain** | *Identifiant de l'User capitaine du groupe*                            |
| **level**      | *Niveau de l'utilisateur*                         | **members** | *Tableau d'User contenant les membres du groupe, excepté le capitaine* |
| **money**      | *Montant du porte-monnaie de l'utilisateur*       |             |                                                                        |
| **banned**     | *Témoin si l'utilisateur est banni ou non*        |             |                                                                        |