#system #designing

- [ ] [prototype]


---
# description

Le **BrainSystem** a pour but de predire les actions que doit réaliser une entité afin d'assurer ses besoins, cad rester en vie le plus longtemps possible.

On peut faire cela en associant une **Tolman-Eichenbaum machine transformer** (TEM-t) avec les bonnes données d'input et une continue update qui nous donnerait en sortie quelles actions/goals poursuivre afin de rester en vie.

---
# fonctionnement du système

> C'est pour le moment très très early donc pas fonctionnel, on est encore en plein design de ce système

On pourrait utiliser le **TEM-t** afin de prédire si on doit changer de goal ou non. Cela prendrait en entrée :
- la vie de l'entité
- la current douleur de l'entité (received x degat this frame)
- les entités présentes autour de l'entité
	- leurs distances par rapport à l'entité
	- leurs orientations par rapport à l'entité
	- leurs current goals ou actions

Et cela nous donnerait en sortie :
- si on doit changer de goal
- quel goal serait le plus adapté à la situation

Comme ça on aurait un système très immersif et intégré à notre **GOAP system** qui permettrait par exemple à un chat de détecter si il y a trop de zombies qui s'approchent et veulent attaquer, alors on est en danger de mort, alors on fuit. Ou alors le chat est en train de manger, mais 14 zombies s'approchent, alors il faut arreter de manger et partir.
Ou encore, le chat est en train d'observer ce qu'il se passe, et les zombies s'éloignent, donc le chat peut revenir sur ses pas et manger les pommes en toute sécurité.

Le **TEM-t** apprendrait donc continuellement quel degré de danger il y a aux alentours du chat. Ensuite en fonction de ce degré de danger on peut prédire si il faudrait mieux changer de goal tout de suite et quel goal il devrait appliquer.


---
# problèmes actuels

- problème de 




---
# todo
- [ ] 