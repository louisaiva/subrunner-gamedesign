#rework #todo

-  version de création : **1.5.2f**
-  version de résolution : 

---
- ## **objectifs**

	- permettre de changer des paramètres de template d'une instance déjà spawnée. ce qui résout un énorme problème de [design/workflow] :
	
		- Actuellement, une fois qwin spawnée, toutes ses variables et les variables de ses capacités sont stockées et sauvegardées. si après son spawn on change des variables sur le template "qwin" ou sur les templates de ses capacités, cela n'aura **AUCUN** impact sur les CapableData & CapacityData déjà spawnées, ce qui veut dire que la qwin déjà spawnée ne changera pas d'un poil sa data.
		- C'est super problématique parce que c'est chiant pour prototyper, tester des trucs. on doit soit respawn toutes les entités pour être surs qu'elles soient à jour, soit travailler en sachant que pas mal de paramètres sont deprecated. c horrible


	- solution : séparer template/instance data avec 2 pipelines json et des attributs type [RuntimeOnly] / [InstanceData] / [KindData]

		- améliore les perfs, réduit la taille de la sauvegarde

		- Comment ça marche ? Bonne question jamy
		- les variables sealed (ne possédant pas de sous variables) possédant l'attribut [KindData] dans [[CapableData]] & [[CapacityData]] sont désignés comme étant des attributs communs à tous les templates. **ILS NE DOIVENT PAS ETRE INSTANCE BASED**. Ils sont constants après l'initialisation.

	- Voici un aperçu des différences avec le LOAD/SAVE flow d'avant !![[JSON LOAD & SAVE FLOW CHARTS.excalidraw]]
	- voir [[2026_11_26]] : la pipeline LOAD JSON feed les données des fields [InstanceData] plutôt que [KindData] pcq en fait y'a plus de fields [KindData]
---
- ## **TODO**


	- [x] vérifier que les fichiers du terrain ([ChunkData], [RoomData], [LevelData], [ControllerData] aussi tant qu'à f, [WorldData]) ne soient pas sur la pipeline json d'instance ????
		- [x] avantages/inconvénients de les garder dans la même pipeline ?
			- [++] on peut faire des Kind de RoomData typiquement pour appliquer des skins ?
			- [--] signifie qu'on doit aussi passer par la pipeline de load pour fusionner les kind data dans les bonnes room
			- [+ ] permet plus généralement d'avoir une meilleure maitrise sur les world save vu qu'on peut modifier les valeurs des templates de kind sans devoir faire tout respawn
		- [x] ok ça semble une bonne idée de garder ça, mais dans un premier temps rester avec le pipeline de base
			- [x] on peut pas vraiment vu que la save est en un seul fichier on peut utiliser un seul resolver pour load
				- [x] ptet on peut utiliser le old resolver quand on load ???
				- [x] pas besoin en fait InstanceContractResolver laisse passer toutes les variables des classes qui ne sont pas **DataHolder**
		- [ ] [mid-term] intégrer les autres fichiers de data à la pipeline json instance/kind

	- [x] écrire un [AttributesAnalyzer] qui, à l'aide de réflection, récupère tous les types de holder data, et montre quelles variables sont [Runtime], [Instance] et [Kind]. et affiche le nombre de variables qui manquent encore un attribut

	- [x] marquer tous les fields de soit [KindData] soit [InstanceData], notamment :
		- [x] dans CapableData
			- [x] dans tous les descendants de CapableData
		- [x] dans CapacityData
			- [x] dans tous les descendants de CapacityData
		- [x] dans AnimPlayerData ?
			- [x] dans AnimLayerData ?
		- [x] dans FeetData ?
		- [x] dans InventoryData ?


	- [ ] écrire [KindData] resolver
		- [ ] écrire une load pipeline dans template json converter pour tester instance, kind & old pipeline
		- [ ] faire un test avec le [TemplateJsonConverter] data script
			- [ ] check que ça récupère bien son bon type sans rien faire avec **TypeNameHandling = TypeNameHandling.Auto**
				- [ ] faire le test simplement dans [TemplateJsonConverter] en mimiquant un premier load depuis un instance/kind json
			- [ ] clean l'ancien moyen de récupérer la classe précise via le field **data.kind**

	- [ ] gérer les classes qui peuvent contenir à la fois des fields [KindData] & [InstanceData]
		- [x] les marquer avec les deux attributs comme ça les 2 contracts resolver les prennent en compte
		- [x] faire une interface [[DataHolder]] qui sert de vérité pour les contracts.isDataClassRelative()
		- [ ] comment on fait pour les listes ? List<**AnimLayerData**> ????

	
	- [ ] écrire une première load pipeline qui :

		- [ ] deserialize les templates :
			- [ ] load les templates dans **Engine.loadTemplatesData()**
				- [ ] construit un [TC] **Template Capable** pour chaque **Kind**

		- [ ] deserialize les instances :	
			- [ ] load les instances dans **Engine.LoadWorldData()**
			- [ ] cache les [InstanceData] fields Infos dans un dict par précise class comme on l'a déjà fait autrepart (cached_data_by_kind) pour accélerer le feedage des values de fields kind-based.
				- [ ] attention ici c'est bien un Dict<**Type**, List<**FieldInfo**>> qu'on veut et pas basé par kind-id pcq tous les kind de memes type share les même kindspecific fieldinfo.
				- [ ] uniquement nécessaire pour le premier template de type Type qu'on croise evidemment.

			- [ ] récupère le template correspondant du Kind (pas avec le field .kind mais en récupérant la racine de l'id) et le duplique en un nouveau [WC]
				- [ ] réflechir comment doit fonctionner **Duplicate()**
					- [ ]      **deep-copy** les instances based ?
					- [ ] **reference-copy**       les kind based ?
	
			- [ ] feed les values des fields [InstanceData] cachés précedemment
				- [ ] on vérifie le type du field.
					- [ ] si c un field tout simple, on **SetValue()** direct
					- [ ] si c un **DataHolder**, alors on le parcourt pour feed ses fields justement, on veut pas l'overwrite
				- [ ] doit aussi feed les values des classes mères evidemment (fields de CapableData même quand on travaille sur ItemData)


	- [ ] faire des tests dans le [TemplateJsonConverter.cs] :
		- [ ] faire un simple test avec une entité dummy qu'on sauvegarde puis charge avec deux json pipelines :
			- [ ] Old (just OldContract)
			- [ ] Instance + Kind
		- [ ] faire un test ou on charge carrément un monde complet pareil avec les deux pipelines
			- [ ] peut nous aider à définir si on veut du [DataHolder] sur les chunks, level etc
	
	