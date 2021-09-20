# 🇫🇷 

Sanctuaire sert d'ordonnanceur des différents plugins du projet.

Il y a pour rôle de router les connexions entre les plugins. Par exemple, pour générer une journalisation chaque plugin fera appel à Sanctuaire qui dirigera les requêtes vers Shion.

Il sera également implémenté de toutes les API des plugins. 

# 🇬🇧 

Sanctuary serves as a scheduler for the different plugins of the project.

Its role is to route the connections between the plugins. For example, to generate a log each plugin will call Sanctuary which will direct the requests to Shion.

It will also implement all the APIs of the plugins. 

## UseCase: 

![UC-Sanctuary](https://i.ibb.co/sCvfjBv/UC-Sanctuary.png)

## Operation

Sanctuary has an interface that can be accessed by all other plugins. The goal is to be able to schedule each request.
So we need to have a way to list all the actions and to be able to access them. We also need a way to serialize the request so that each plugin can understand.