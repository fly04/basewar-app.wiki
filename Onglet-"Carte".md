# Fonctionnalités
La carte permet de :
- visualiser sa position en temps réel
- visualiser ses bases ainsi que celles des autres joueurs
- créer une base
- créer un investissement

## Visualisation de sa position
La position du joueur est indiquée en temps réelle à travers une icone de personnage sur la carte.
À l'aide du bouton dans l'angle inférieur droit, le joueur peut recentrer facilement la carte sur sa position.

<img src="https://i.imgur.com/5xxZJjl.png" width="25%">


## Visualisation des bases
Sur la carte, les bases apparaissent sous la forme d'épingle. Le rayon dans lequel le joueur est considéré comme étant dans la base est représenté par un cercle autour de celles-ci. Cliquer sur une base permet d'accéder à la page dédiée à celle-ci.
Les bases dans lesquelles ne se trouvent aucun joueur à un instant t sont de couleur bleue.
Les bases dans lesquelles se trouvent au moins un joueur à un instant t sont de couleur rouge. En survolant une base rouge, il est possible de savoir combien de joueurs se trouvent dans celle-ci.

<img src="https://i.imgur.com/KzfITMM.png" width="25%">

<img src="https://i.imgur.com/lekGfEG.png" width="25%">


## Création de base
Le bouton positionné dans le coin inférieur gauche est contextuel. Si le joueur ne se trouve pas dans une base, celui-ci a pour fonction de permettre d'en créer de nouvelles, sinon il permet de créer des investissements (voir ci-dessous). Ainsi, à l'aide du bouton "+", le joueur peut créer une base.
Plusieurs contraintes doivent être respectées :
- Le joueur doit posséder suffisamment de diamants. Le prix est calculé ainsi: [nombre de base possédées par le joueur] * 200 = [prix de la base].
- Aucune autre base ne doit se trouver dans un rayon de 400m.
- La base ne doit pas avoir le même nom qu'une base déjà existante.
Si toutes les conditions sont remplies, le joueur se voit demander de nommer sa base et celle-ci est ensuite crée.

<img src="https://i.imgur.com/50t7xMs.png" width="25%">


## Création d'investissement
À l'aide du bouton contextuel dans le coin inférieur gauche, le joueur peut créer un investissement s'il se trouve dans une base.
Plusieurs contraintes doivent être respectées : 
- Le joueur doit posséder au moins 500 diamants.
- Le joueur ne doit pas être le propriétaire de la base.
- Le joueur doit ne pas déjà avoir investi dans la base en question.
Si toutes les conditions sont remplies, le joueur peut ainsi créer un investissement.

<img src="https://i.imgur.com/CTuDEZK.png" width="25%">



