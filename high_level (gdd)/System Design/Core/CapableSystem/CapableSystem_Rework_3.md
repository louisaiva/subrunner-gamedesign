#rework #done 

-  version de création : **1.5.2f**
-  version de résolution : **1.5.4a**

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
				- [x] failed ???? -> échouée. on rééssaie, et se propage au dessus si refailed après x essais ?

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

	- [x] étudier comment les capables sont chargés actuellement
		- [x] écrire un premier jet CapableLoadTask avec un [CapableLoader]
		- [x] comment on gère les templates ?
			- [x] idéalement faut que ça soit géré en dehors du Loader, cad dans CapableEngine ? [+1]
				- ~~sinon on peut mettre un flag dans **CapableLoadTask** eskeonveudutemplate??~~ [-18]

		- [x] comment on gère la synchronicité de **LoadCapablesInstantly** ??
			- [x] dans un 1er temps on peut avoir une method instantanée dans le Loader ? [+1]
			- [x] sinon on fait que les methodes doivent attendre la fin des task pour le récup
				- [x] notamment dans ChunkEngine.LoadChunks() qui devrait plutôt passer une List<**ChunkLoadTask**> !!!
				- [x] wait for task.Done, puis vérifie que c'est successful !task.Canceled
				- [x] **faire que le plus de methodes possible passent par la pipeline async** !!! les seuls restants doivent être
					- [x] controller
					- [x] aio loader
						- mdr c l'un des seuls que j'ai fait donc asy arrete de dire dla demer
					- gg il reste que le controller ça y est !!
					- edit 7/12 : mdrr ggggg meme le controller est async maintenant !!!!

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

	- [x] appliquer le déchargement async des capacities as well ?

	- [x] faire await le **AIO_Loader** pour le **LevelNavBaker**

	- [x] bug majeur de leaking de duplication dans capacity loaded_ids ,???
	
	- [x] faire que les items sont spawnés avec leur feet activé comme le reste
		- résout les problèmes d'items stackés invisibles les uns sur les autres
		- [x] peutetre ça a à voir avec Item.OnItemDropped() ???? et le weird "item_was_just_dropped" in Item.GetRealRoom()
		- [x] ptet faut simplement décaler l'event firing in FinalizeLoad() ça peut régler des issues

	- [x] migrer le chargement des items vers un chargement asynchrone
		- [x] on demande **LoadCapableAsync** et on AddRange() les tasks aux sub tasks
		- [x] ensuite dans CapableLoader.load_immediately() on cancel ces sub tasks et on call CapableLoader.load_immediately(item) en récupérant les id des tasks
	- [x] migrer objectplacer to async
		- [x] en fait c'était la duplication de templates dans l'inventaire de box, désormais CapableEngine.DuplicateTemplate() duplicate aussi les item templates qu'il trouve dans data.inventory du template principal

	- [x] remettre des logs extended qui disent quelle data est loadée
		- [x] dans capableloader
			- [x] d'ailleurs virer les logs extended de visualization, c du visu mdr
		- [x] dans capacityloader

	- [x] faire un debug pooler qui indique le nombre de capacités sleeping dans leur pool, le nombre de capacités loadées, et pareil pour chunks & capables

	- [x] debug la suppression de capacités dynamiques des items parfois wtf

	- [x] fixer le bug des itempool mal connectés quand on ouvre un coffre typiquement, on dirait on arrive pas à se connecter à aucune pool jamais
		- [x] quand on spawn une box de lentilles et qu'on part SANS l'avoir ouverte, puis qu'on revient (unload/load) et qu'on ouvre la box bah ça spawn pas les lentilles ? on dirait elles ont disparue ://
		- [x] on dirait quand on load/unload ça perd toute notion de pool dans l'inventaire mdr, ptet la saveinstancedata ou une connerie comme ça dans l'inventaire

	- [x] migrer le chargement des **Container** vers un chargement async


	- [x] faire que level translator soit async aussi
		- [x] + relier boutons à des animations

	- [x] container bug quand on save ça sauvegarde pas l'item correctement
		- [x] quand on load un sofa, des fois ça nous tp direct dessus, comme si ça passait dans le FinalizeLoad() alors qu'on est plus dessus ? faudrait recheck la save ouai

	- [x] controller quand on respawn on a plus d'items :///



	- [ ] debug & fix l'erreur chiante de MotorCapacity & Goap
		- [x] on dirait que quand on a un Sensor qui se lance alors qu'on est pas ready ça cherche le IA dans le parent du Provider sauf qu'on est pas ready donc on a pas de parent mdr.
		- [x] ptet faudrait que le provider soit désactivé et qu'on l'enabled seulement dans MotorCapacity.FinalizeLoad() ??
		- [ ] aussi vérifier qu'on a bien qu'un seul callback quand on le supprime dans MotorCapacity

		- [ ] autre bug chiant de OnActionEnd() qui n'a plus d'ia bouhh loser va


	- [x] quand on fait des allers retours à côté de beaucoup d'items de sorte à les charger/décharger très rapidement ça fait drop des erreurs, comme si ça desync rapidement Loader.loaded_ids & la loaded ids de la bank
		- [x] tester avec pas bcp d'items
		- [x] peut etre c'est une histoire de rollback ? en meme temps pas sur
		- [x] et aussi (peut etre c lié) on a des erreurs de unload finalizing de capables quand on fait ça

		- [x] ok j'ai une explication au moins pour l'erreur de unload finalizing :
			- rien n'est chargé
			- on charge bcp d'apples -> 200 LT (load tasks) créées
			- on les décharge direct -> 200 LT canceled, 200 UT créées
			- on attend ici (donc ça continue de décharger)
			- les 200 UT mettent succès pcq les apples étaient déjà déchargées, donc on suppose qu'on a réussi à les décharger.
			- on arrive dans OnTaskSuccess : le capable est null pcq en fait c'était déjà déchargé donc on a pas de capable mdr

		- [x] pour l'autre pb il suffit de faire l'opération inverse :
			- 200 apples sont chargée
			- on unload tout -> 200 UT créées
			- on les recharge direct -> 200 UT canceled, 200 LT créées
			- on attend ici
			- pendant 1 run, ça fait des trucs zarb et ça marque autant d'erreurs que de load tasks handled durant cette frame ?

	- [x] trouver un fix temporaire qui réduit les integrity difference between loader & bank, et fait en sorte qu'aucun capable reste en loaded not ready
		- [x] revoir la method LoadTask.Cancel()
			- [x] d'abord on vérifie si on est done, si oui y'a rien a faire de plus
			- [x] ensuite on appelle cancel sur tous les children
			- [x] ensuite on peut vérifier si on peut finalize directement
				- c presque un equivalent de UpdateState() sauf qu'on supprime pas les subtasks ?
			- [x] si on est maintenant done, on return aussi (on a été finalized prematurely)
			- [x] sinon, on cancel
			- > oblige le canceling d'une task d'avoir toutes les tasks done avant de se canceler soit meme je crois ?



- ## **LONG TERM**



	- [ ] [long-term] faire qu'un cancel/fail de task load fasse entrer dans un state Clean() ou Rollback() qui appelle l'opération inverse des subtasks qui jusqu'ici étaient successful

	- [long-term] : ok here we can list the ways to fix leaking issues in the loaders :
		
		- opt 1 : have a single task per loadable thing. this loadable has some states and methods to go through the states, and the loadtask only handles these states jumping.
			- ex : capacity states are :
				- Loaded
				- BeforeLoad
				- BeforeUnload
				- Unloaded
			- to jump from a state to another we have some methods as well :
				- Unloaded -[LoadData]-> BeforeLoad -[FInalizeLoad]-> Loaded
				- Loaded -[Save]-> BeforeUnload -[UnloadData]-> Unloaded

			- the load task only have 3 states :
				- waiting
				- running
				- done
			- and it has a **start** and **end** targets states
			- then when our loader is asked to load a capacity, we check if we have some for the id :
				- if we have a waiting one, we just change its start & end
				- if we have a running one, we wait for it to finish it sub state, and relaunch it with different start & end
				- if we have none, we create a new one
			- and the done loadtasks are destroyed automatically