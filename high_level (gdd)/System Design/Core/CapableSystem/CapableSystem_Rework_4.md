#rework #todo

-  version de création : **1.5.2f**
-  version de résolution : 

---
- ## **objectifs**

	- réécrire une pipeline de load de capable par **Task** sur le modèle déjà existant cf [[ChunkLoader]].
	- permettre de savoir quand un [[Chunk]] est finalement complètement loadé. Permettrait aussi de savoir dcp quand le [[World]] est loadé.
	- Résoudre les problèmes edge cases de timing lors de la fin du loading de capables en boucle.



---
- ## **TODO**


	- [x] comment on gère les task ?
		- [x] les tasks ont besoin d'être imbriquées non ? en mode [ChunkLoadTask] a besoin de connaitre ses [CapableLoadTask] et doit attendre qu'elles soient finies pour être réellement finie ?
			- [x] ça signifie que, si on load plusieurs chunks task par task et qu'on attend **task.IsDone** pour passer à la prochaine task bah on perd tout l'interet d'avoir un loader de capable en pile
			- [x] plusieurs états ? (+1)
				- [x] waiting
				- [x] running
				- [x] waiting sub tasks -> si on est dans cet état, le chunk est déjà loadé mais les capables sont en train d'être loadés, on peut passer à la task suivantes
				- [x] done -> ici on est sur que le chunk est loadé et tous ses capables aussi
				- [x] canceled -> se propage aux tasks enfants. si on est ici ça signifie qu'on a pas fait la tache / la tache a été annulée pour diverses raisons, mais pas besoin d'annuler la tache d'au dessus ! *ex: on load un chunk, sauf qu'un de ces capables qu'on doit loader quitte le chunk au même moment. alors on doit annuler la task de chargement de cette entité, et donc annuler le chargement de ses capacités, mais on ne doit pas annuler le chargement du chunk pour autant*
				- [obsolete] [NOPE] canceling ???? -> nécessaire si canceler une task doit appeler la tache inverse. 
					- [-2] ne pas faire ça ça fait de la récursion. on va entrer dans des loop infinies. il vaut mieux qu'une tache soit annulée LORSQUE la tache inverse est créée. ex : **CapableLoader** recoit un chargement d'une entité qui va/est en train d'être déchargée. on cancel() la tache de déchargement (ce qui annule le déchargement des capacités) et on ajoute la tache de chargement à la suite. ce qui va appeler **CapacityLoader** pour charger les capacités, et va annuler les taches de chargement des capacités
				- [ ] failed ???? -> échouée. on rééssaie, et se propage au dessus si refailed après x essais ?

		- [x] pareil imbrication de [CapableLoadTask] avec d'autres [CapableLoadTask] ??
			- [x] en mode on doit loader 3 chests. sauf que en fait on doit loader 7 apples et 1 laptop dans ces chests. sauf que en fait on doit loader 3 modules et 4 files dans ce laptop.

		- [x] une [CapableLoadTask] peut possèder plusieurs [SubTask] ?
		- [x] on réunit tous les types de tasks sous une seule classe mère [[LoadTask]] 
			- [x] ChunkLoadTask : LoadTask --> et pareil unload
			- [x] CapableLoadTask : LoadTask --> et pareil unload
			- [x] CapacityLoadTask : LoadTask --> et pareil unload

			- [x] chaque load task possède :
				- [x] un **state** & **IsDone** & **OnDone**
				- [x] une liste de string **ids** à charger
				- [x] une list **sub_tasks** de load tasks.
				- [x] des methodes Constructor, Done & Clear virtual déjà implémentées
				- [x] une méthode Run(ChunkLoader loader) abstract

				- [x] a t on besoin d'une methode/event **Cancel()** / **OnCancel** ???

	- [ ] étudier comment les capables sont chargés actuellement
		- [x] écrire un premier jet CapableLoadTask avec un [CapableLoader]
		- [x] comment on gère les templates ?
			- [x] idéalement faut que ça soit géré en dehors du Loader, cad dans CapableEngine ? [+1]
				- ~~sinon on peut mettre un flag dans **CapableLoadTask** eskeonveudutemplate??~~ [-18]

		- [x] comment on gère la synchronicité de **LoadCapablesInstantly** ??
			- [x] dans un 1er temps on peut avoir une method instantanée dans le Loader ? [+1]
			- [ ] sinon on fait que les methodes doivent attendre la fin des task pour le récup
				- [ ] notamment dans ChunkEngine.LoadChunks() qui devrait plutôt passer une List<**ChunkLoadTask**> !!!
				- [x] wait for task.Done, puis vérifie que c'est successful !task.Canceled
				- [ ] **faire que le plus de methodes possible passent par la pipeline async** !!! les seuls restants doivent être
					- [ ] controller
					- [ ] aio loader

		- [x] wire toutes les demandes de capables afin de récupérer les sub tasks du **ChunkLoadTask**
		- [x] wire les subtasks **ChunkUnloadTask** as well

	- [x] faire des tests :
		- [x] tester qu'un load de chunk envoient bien les bonnes ids au CapableLoader
		- [x] tester que MovableEngine unregister bien les movables
			- [x] notamment gérer les immediate unload par rapport à MovableEngine, pour le moment ils sont dégommés

		- [x] bug potentiel : quand on décharge beaucoup d'entités, puis qu'on entre dans un chunk qui nous fait recharger des entités, ça pause pendant quelques secondes le déchargement des entités, puis après ça reprend au bout d'un moment. c'est comme si les nouvelles tasks étaient faites en 1er ou alors y'a un bug qq part qui fait fail une task ou plusieurs ce qui bloque la boucle ?
			- [x] ça venait de la non-propagation du cancel chunk unload to capable unloads, maintenant que les subtasks sont wired ca a l'air okay

		- [x] bugs : distributer & printer not spawning items
		- [x] bugs : level translator creation de doors aussi a l'air de planter

	- [ ] appliquer le déchargement async des capacities as well ?

	- [ ] migrer le chargement des **Container** vers un chargement async

	- [ ] migrer le chargement des items vers un chargement asynchrone
		- [ ] on demande **LoadCapableAsync** et on AddRange() les tasks aux sub tasks
		- [ ] ensuite dans CapableLoader.load_immediately() on cancel ces sub tasks et on call CapableLoader.load_immediately(item) en récupérant les id des tasks
		- [ ] 

	- [ ] debug & fix l'erreur chiante de MotorCapacity & Goap
		- [ ] on dirait que quand on a un Sensor qui se lance alors qu'on est pas ready ça cherche le IA dans le parent du Provider sauf qu'on est pas ready donc on a pas de parent mdr.
		- [ ] ptet faudrait que le provider soit désactivé et qu'on l'enabled seulement dans MotorCapacity.FinalizeLoad() ??
		- [ ] aussi vérifier qu'on a bien qu'un seul callback quand on le supprime dans MotorCapacity


	- [ ] faire que les items sont spawnés avec leur feet activé comme le reste
		  > résout les problèmes d'items stackés invisibles les uns sur les autres