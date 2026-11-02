# ChaosEdge
Projet FabLab


### requête frontend -> backend
#### format Attaque
{
nom: attaque_1,
ip_cible: 12345678
}

#### Scan de tous les objets à porté
Backend :
Quand le front le demande, crée une liste qui s'actualise tous les X secondes, quand un nouvel appareil est trouvé il est envoyé au frontend

Front : 
Peut ajouter chacun des appareils à son tableau en donnant le choix de le renommer.
+ logs


### Créer ses propres scénarios

### Stockage SQLite

### recrée une map en live du réseau zigbee


# Architecture idéale (selon moi)
On clique sur scan, on récupère tout le réseau avec chaque routeur, appareil.
On peut cliquer sur un objet pour effectuer des actions / attaques.
