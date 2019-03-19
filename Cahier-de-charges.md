### Introduction
Le système Pamparios a été développé dans le cadre d'un projet tutoré de recherche en extraction d'information à partir du reconnaissance optique de caractères (ROC) ou en anglais Optical Character recognition (OCR). Le système est destiné à  récupérer l'information de la langue Maya yucatèque et la traduire a l'espagnol aussi comme d'espagnol à [Maya yucatèque](https://fr.wikipedia.org/wiki/Maya_yucat%C3%A8que). Ce système génère des réponses à partir d'une liste de mots. Il est capable d'analyser sémantiquement les résultats de ces réponses pour donner une traduction claire de l'information.

Le présent projet consiste à étendre la lague Maya Yucatèque.

### Analyse de besoins

Besoins relatifs à l'interface utilisateur (I)

* I1. Créer l'interface Utilisateur

* I2. Créer l'interface "administration"

* I3. Interface multi-langue (français, anglais, espagnol), mais les traductions seront en MAYA - ESPAGNOL - MAYA

* I4. Securiser le site qu'ajoutera l'informacion avec le OCR

* I5. Rajouter une page d'aide

### Besoins relatifs au serveur des recherche pour le site Pamparios (G)

* G1. Stocker l'informacion recolecte pour l'OCR dans la base de données su site Pamparios 

* G2. Stocker le résultat des requêtes sur la base des données MySQL de Pamparios

Besoins en fouille des données (F)

* F1. Identifier la langue du résultat de la requête et clasifier le resultat.


Restrictions (R)

* R1. La nouvelle interface web doit préserver les interactions présentes avec la base MySQL.


Priorité des besoins
tous
    
### Références

* site de [Wilaryka](https://tal.lipn.univ-paris13.fr/).

### Recherche

    J. J. Garcia Flores, OKOTAN Asis , ABDOULVAHIDE Bavasahib, MANTILLA Fernando. site de [Wilaryka](https://tal.lipn.univ-paris13.fr/).

Gestion de projets

    Une présentation sur la méthode Agile
    Quelques outils et un glossaire pour gérer un projet avec la méthode Agile

### Code

    * Ubuntu Server
    * Flask
    * SQL-lite
    * Python