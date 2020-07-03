# MonLocal, c'est quoi ?

Notre application web "MonLocal" a pour but de proposer aux personnes âgées un système simple et intuitif pour faire ses courses en ligne, parmis des produits locaux.
Au-delà de l'application web en elle-même, le concept embarque une vision visant à répondre au mieux aux besoins et attentes du public visé.

En plus d'assurer une livraison, le livreur constitue l'ambassadeur l'humain du système, et sera chargé de "faire la conversation" la personne âgée. 
Au-delà d'une banale discussion sur le beau temps, le livreur est également chargé de poser une série de question à la personne âgée afin d'en apprendre plus sur d'éventuelles carences.

L'issue de ce questionnaire permettra d'adapater le contenu du site avec des produits et des recettes qui sont en accords en accords avec le régime alimentaire de la personne âgée.

Le fait de proposer des recettes en plus d'une interface pour faire les courses peut sembler un peu "too much", mais elle s'inscrit dans une vraie démarche d'accompagnement, dans le cas où une personne âgée se voit forcée de revoir complètement son alimentation pour des soucis de santé (cholestérol, etc).
En effet, avec de tout nouveaux produits, il peut parfois être difficile de trouver des idées de recettes.

**MonLocal** prévoit ce cas de figure, qui se trouve être un scénario réel dans la vie des personnes âgées.
La conception de cette application s'appuie sur des recherches que nous avons effectué au préalable, les voici : 
- [Planche de présentaion de la cible](https://docs.google.com/presentation/d/13RwtNnVRF52afb9lwqFqAODVtm_nuRmUZrAqsmTRGL8/edit?usp=sharing)
- [Planche de présentation des applications existantes](https://docs.google.com/presentation/d/1oD_Ikb3xgElzp3eAkNCSdJXz2AetMgaOIJFBAX9X2Xo/edit?usp=sharing)
- [Parcours UX](https://docs.google.com/presentation/d/1o1Wy0upsbkvHkcGQMqqI29vCXQJiMdd6ZPNibMfLnS0/edit?usp=sharing)
- [Maquette de l'interface](https://xd.adobe.com/view/b7600a44-68e6-4556-965f-1f0ae13946b3-e233/?fullscreen&hints=off)
- [Scénario d'utilisation](https://docs.google.com/presentation/d/1CgyKnyVV1WR-48dyssACOnFQIJbnddu8TGleKe8hw9Q/edit?usp=sharing)
- [Notre POC technique déployé ici](https://monlocal.netlify.app)

# Préambule

Afin de proposer une solution accessible par le plus grand nombre de personnes âgées tout en tenant compte du matériel informatique qu'ils disposent, nous nous sommes orientés vers la conception d'une application web, hautement responsive, proposant des interfaces adaptées en vue mobile et desktop.

Le Proof Of Concept (POC) technique qui nous avons réalisé porte sur la partie “Faire ses courses” de l’application. Toute la gestion des recettes est restée au stade de maquettes


# Implémentation technique

<div style="padding: 40px;" align=center><img src="./react.png"></div>


Par mesure de simplicité quant aux développements, nous avons décidé de nous tourner vers **ReactJS**, un framework web qui a fait ses preuves pour beaucoup d'applications web en production, et au sujet duquel il existe énormément de ressources. 

À travers son approche "web components", **ReactJS** nous a permis de lancer une application rudimentaire en s'appuyant sur les visuels que nous avions conçu dans notre maquette, nous permettant ainsi d'associer (par la pensée) chaque élément de notre maquette à un web component.

À **ReactJS**, nous avons également fait le choix de coupler un paquet complémentaire nommé **Redux**.

**Redux** nous permet, entre autres, d'intéragir avec des données à travers tous les écrans de l'application web. Ainsi, nous avons pu, en complément de nos travaux sur l'UI, développer des fonctionnalités d'ajout au panier, suppression du panier, calcul de prix etc.
Ce travail supplémentaire était nécessaire pour mettre en lumière les différents parcours utilisateurs que propose le projet, et aussi optimiser l'UI par endroits.

**ReactJS** nous a également permis de transformer notre application web en PWA (Progressive Web App) : une version installable de MonLocal sur n'importe quel appareil (PC, Mac, Mobile, Tablette) comme une vraie application native, facilitant ainsi l'accès aux services.

Plus en détail, nous avons choisi d'utiliser du TSX plutôt que du JSX pour l'écriture de l'app. Le TSX est simplement du TypeScript couplé à la librairie React, permettant d'obtenir une application robuste et de profiter d'une codeBase que l'on peut statiquement ou dynamiquement typer (là où le JS est uniquement dynamiquement typé).
Dans nos développements, nous avons largement utilisé une approche statiquement typé, ce qui permet à l'application d'éviter de tomber dans des cas où la donnée à traiter n'est pas du type attendu.

# Implémentation fonctionnelle

Notre application s’adressant à des personnes âgées, nous avons fait le choix d’abandonner les codes UX et UI que les 10-30 ans connaissent. 

En effet, des composants visuels comme des barre de navigations ou bien encore des menu déroulant qui nous paraissent simple d'utilisation peuvent être source de stress et d'incompréhension pour une personne qui n'est pas familière avec ces codes.

L’idée principale de notre implémentation a donc été de rendre la navigation comparable à ce que l’on retrouve lorsque l’on se promène dans un marché. Au lieu d’avoir à faire à des rayons d’un grand supermarché, les clients peuvent échanger avec une personne physique.

C’est ce que nous avons voulu retransmettre ici à l’aide d’une barre de navigation présente en haute de l’écran. Cette dernière a plusieurs vocation :
- Savoir où est-ce que l’on se trouve dans le marché.
- Revenir à l’échoppe précédente.
- Aller à la prochaine echoppe.

<img src="./menu.png" align="center" style="box-shadow: 2px 2px 8px;">


De plus nous avons voulu faciliter la compréhension de l’interface en employant des termes engageant pour l’utilisateur. “Boucher” est remplacé par “Aller chez votre Boucher” qui donne un sens plus "humain" à l’action que l’on s'apprête à exécuter. L’utilisateur ne navigue plus entre des pages mais se promène dans le marché qu’il a l’habitude de fréquenter tous les mercredis matin.


Par ailleurs, toujours dans une optique faciliter la compréhension de l’interface, un petit tutoriel est disponible avant de débuter la navigation entre les différentes échoppes. Il permet d’expliquer les interactions possibles avec les principaux composants graphiques. 

<img style="box-shadow: 2px 2px 8px;" src="./aide.png" align="center">

Cette page est indispensable pour que la personne âgée comprenne comment interagir avec une interface qu’elle n’a pas ou peu l’habitude l’habitude d’utiliser. Si jamais l’utilisateur ne comprends pas les informations affichées, il pourra cliquer sur “Non” pour être mis directement en relation avec un conseiller qui pourra l'aiguiller à travers cette interface.

Enfin un soin particulier a été apporté à la lisibilité des différents champs et textes du fait que les personnes âgées soient très souvent sujettes à une diminution de leur acuité visuelle. Les textes sont donc écrits avec une taille de police plus grande à ce que l’on peut trouver sur les sites de courses en ligne conventionnels. Les boutons arborent aussi la même couleur sur l’ensemble de l’application pour que l’utilisateur puisse s’y retrouver avec des codes visuels qui ne changent pas d’une fenêtre à l’autre.

Plus récemment, nous avons rajouté cette petite explication pour que la personne âgée comprenne comment parcourir la liste des articles.

<img style="box-shadow: 2px 2px 8px;" src="https://media.discordapp.net/attachments/727061189401772054/728258760727855134/unknown.png" align="center">



# Utilisation

Lors de son arrivé sur l’application, l’utilisateur a deux choix qui s’offrent à lui : 

- Il peut aller faire ses courses en naviguant entre les différentes échoppes
- ou bien consulter ses recettes. (non développé pour l'instant)

<img style="box-shadow: 2px 2px 8px;" src="./menu_principal.png" align="center">

## Faire ses courses

Comme dit précédemment, nous avons opté pour une navigation d'échoppe en échoppe, sur fonds de photos poissoniers et bouchers, dans un but de rendre l'interface un peu plus humaine.

Sur chaque écran, les produits sont divisés en catégories afin d'optimiser la charge visuelle : ainsi la sélection d'une catégorie masque les produits n'appartenant pas à cette catégorie.



### Ajout au panier

<div align="center"><img style="box-shadow: 2px 2px 8px;" src="./poissonier.png" /></div>

En cliquant sur un produit, l'utilisateur a la possiblité de choisir la quantité qu'il voudrait ajouter à son panier :

<div align="center"><img style="box-shadow: 2px 2px 8px;" src="./balance.png" /></div>

Nous avons également prévu le cas où l'utilisateur oublierait de renseigner la quantité. Nous l'alertons alors de son erreur : 

<div align="center"><img style="box-shadow: 2px 2px 8px;" src="https://cdn.discordapp.com/attachments/512281879827972116/725358867084607529/unknown.png" /></div>

Une fois ajouté à son panier, une petite notification reste à l'écran le temps de 2 secondes pour lui signaler que le produit a bien été ajouté au panier. Ce petit détail permet de renforcer le feedback utilisateur.



<div align="center"><img style="box-shadow: 2px 2px 8px;" src="./ok.png" /></div>



### Visualisation du panier

L'utilisateur peut également accèder à son panier, avant de voir la quantité d'articles sélectionnés ainsi que le prix total.

<div align="center"><img style="box-shadow: 2px 2px 8px;" src="./panier.png" /></div>

D'ici, un clic sur le bouton "Suppimer" permet de faire apparaître un champ destiné à renseigner la quantité à supprimer :

<div align="center"><img height=300 style="box-shadow: 2px 2px 8px;" src="https://cdn.discordapp.com/attachments/512281879827972116/725358504965308486/unknown.png" /></div>



Cette approche plutôt qu'un bouton "-" supprimant à chaque fois une fois l'article permet d'apporter un plus grand contrôle à l'utilisateur.

Là encore, s'il oublie de renseigner la quantité à supprimer il est alerté de son oubli, et une fois la suppression effectuée, une petite notification lui signale son action :

<div align="center"><img style="box-shadow: 2px 2px 8px;" src="./nok.png" /></div>

### Validation de commande / Paiement

Après avoir être passé par toutes les échoppes, l'utilisateur a accès à un bouton "Payer".

<div align="center"><img style="box-shadow: 2px 2px 8px;" src="https://media.discordapp.net/attachments/727061189401772054/728255869518872677/unknown.png?width=2160&height=139" /></div>


Il accède alors à une première interface qui lui permet de valider son panier.

<div align="center"><img style="box-shadow: 2px 2px 8px;" src="https://media.discordapp.net/attachments/727061189401772054/728256501894086797/unknown.png?width=2132&height=1048" /></div>

Une fois validé, l'utilisateur termine son parcours en renseignant son adresse pour la livraison. Étant donné que les utilisateurs visés sont des personnes âgées, nous avons voulu privilégier un paiement à la réception.

<div align="center"><img style="box-shadow: 2px 2px 8px;" src="https://media.discordapp.net/attachments/727061189401772054/728258015647760514/unknown.png?width=1982&height=1048" /></div>


En effet, il peut être compliqué pour une personne âgée de devoir rentrer toutes ses informations bancaires sur une interface pour deux raisons :
- Il ya énormément d'informations, souvent des chiffres écrits en petits.
- Peu de personnes âgées accordent assez de confiance pour rentrer leurs coordonnées bancaires.

En proposant un paiement à la livraison, nous réduisons donc la densité informationnelle de l'interface puisque nous nous affranchissons d'un formulaire pour carte bancaire.

Sur l'ensemble de ce processus de validation de commande, nous avons prêté une attention particulière à la densité informationnelle. En effet, nous aurions pu représenter le récapitulatif du panier et le formulaire d'adresse sur la même page, mais nous avons justement voulu diluer ces deux modules pour optimiser la densité informationnelle de notre interface.

# La vue mobile

L'un des gros avantages de l'application web MonLocal, est sa haute reponsivité.
En effet, en plus de tendre vers une application qui s'adapte à la taille de l'écran, nous avons également fait en sorte de faire apparaître des éléments qui faciliterait encore plus une navigation sur mobile/tablette.

Ainsi, lorsque l'écran se rétrécit en dessous de ce que nous considérons comme un ordinateur (la largeur devient inférieur à 768), la barre de navigation du haut disparaît pour laisser place à une barre de navigation ancrée au bas de l'écran, favorisant la proximité avec le pouce.

<div align="center"><img style="box-shadow: 2px 2px 8px;" height=520 src="https://cdn.discordapp.com/attachments/512281879827972116/725355843612180600/unknown.png" /></div>

## Faire ses courses

<div align="center"><img style="box-shadow: 2px 2px 8px;" height=520 src="https://cdn.discordapp.com/attachments/512281879827972116/725356427782258799/unknown.png" /></div>

Sur l'écran des échoppes, nous avons volontairement placé la liste des produits ancrée à droite. En effet, la proximité avec le pouce (pour un droitier) est là aussi optimale.

# Problèmes rencontrés
Cette section vise à lister toutes les choses que nous aurions aimé faire, mais que nous n'avons pas réussi à accomplir (sur le plan technique), ainsi que certains résultats dont nous ne sommes pas satisfaits :

- Les cartes des produits ne sont pas toutes de la même taille et l'organisation du contenu à l'intérieur d'une carte n'est pas tout le temps la même.
- La responsivité en vue mobile pourrait encore être améliorée/revue, toutefois nous avons fait de notre mieux pour avoir une interface intuitive et navigable quelque soit l'appareil utilisé.
- Certains textes sont encore trop gros, trop petits, mais comme dit précédement nous avons du faire des choix pour que ce soit agréable à lire à la fois en vue desktop et mobile.
- Déployée sur Netlify (https://monlocal.netlify.app/) les performances de rendu des images sont un peu décevantes