# Ajouter un plugin

Pyramid permet de rajouter facilement des plugins. Un plugin est un module qui permet de rajouter de nouvelles fonctionnalités à l'éditeur. Il va pouvoir accéder à différentes informations et systèmes liés à l'éditeur comme par exemple la liste des éléments racines, la liste des éléments sélectionnés, le système d'exécution des commandes avec l'historique intégré, le panneau de présentation des propriétés, la vue de l'éditeur, etc.

Pour ajouter un plugin, il suffit de créer une nouvelle classe et de l'enregistrer auprès du singleton de `PyramidPluginManager`. La nouvelle classe créer doit implémenter obligatoirement 3 méthodes :
+ `#addPanelsOn:`, a pour argument un objet `PyramidWindow`. Permet de modifier la vue de l'éditeur.
+ `#configureBuilder:`, a pour argument un objet `PyramidEditorBuilder`. Permet de configurer le constructeur de l'éditeur.
+ `#connectOn:`, a pour argument un objet `PyramidEditor`. Permet de récupérer les informations de l'éditeur.

### Exemple

Ajout d'un plugin qui affiche dans le `Transcript` les commandes exécutées par Pyramid.

Création d'une classe: `PyramidLogPlugin` qui utilise le trait TPyramidPlugin (qui contient les 3 méthodes obligatoires).

```st
Object << #PyramidLogPlugin
	traits: {TPyramidPlugin};
	slots: {};
	tag: 'plugin-log';
	package: 'Pyramid'

```

Ajout de la méthode de **classe** `initialize` pour enregistrer le plugin dans le singleton de `PyramidPluginManager`.

```st
initialize
	"Add this method on class side to install the plugin when the class is loaded."

	PyramidPluginManager uniqueInstance addPlugin: self
```

Création d'une classe pour réaliser l'affichage dans le `Transcript`. Cette classe doit implémenter la commande `#useCommand:on:` pour s'interfacer avec la pipeline.
```st
Object << #PyramidTranscriptLogger
	slots: {};
	tag: 'plugin-log';
	package: 'Pyramid'

```
Ajout de la méthode d'affichage.

```st
useCommand: aPyramidCommand on: aPyramidPipelineTarget

	Transcript crShow: '[' , aPyramidCommand name , '] with: '
		, aPyramidCommand state arguments printString , ' on: '
		, aPyramidPipelineTarget collection printString
```

Enfin il ne reste plus qu'a connecter une instance de `PyramidTranscriptLogger` a l'éditeur Pyramid. Pour ce faire il suffit de modifier la méthode  `#connectOn:` de `PyramidLogPlugin`.

```st
connectOn: aPyramidEditor

	aPyramidEditor commandPipeline workersBeforeExecute add: PyramidTranscriptLogger new
```

![image](https://github.com/OpenSmock/Pyramid/assets/34318678/58ffb930-fa9d-4789-be23-5fff9e52bb35)


# Ajouter un panneau

Nous allons maintenant voir pour ajouter différents panneaux à l'éditeur. Les panneaux sont gérés par un objet `PyramidWindow` qui fournit une API pour ajouter simplement de nouveaux panneaux.

Il est possible de rajouter des panneaux dans 6 endroits avec le `PyramidWindow` par défaut. En fonction de l'endroit où l'on rajoute un panneau sa nature change, il peut être un bouton, un présenteur SPEC2 ou une entrée dans le menu de sélection.

![image](https://github.com/OpenSmock/Pyramid/assets/34318678/9bd567b6-bcd1-4c16-9a22-cb47de9622c5)

Pour ajouter un nouveau panneau il suffit de modifier la méthode `#addPanelsOn:` d'un plugin Pyramid. 

## Ajouter un bouton

```st
addPanelsOn: aPyramidSimpleWindow

	| button |
	button := SpButtonPresenter new
		          icon: (self iconNamed: #smallDebug);
		          action: [ Transcript crShow: 'click' ];
		          yourself.
	aPyramidSimpleWindow
		at: #topLeft
		addItem: [ :builder | builder makeButtonWithIcon: button order: 200 ]
```

![image](https://github.com/OpenSmock/Pyramid/assets/34318678/bec685cb-9968-4517-ab0a-6c5ab3c64fdc)


Le `builder` des zones `#topLeft`, `#topCenter` et `#topRight` est un objet `PyramidToolbarPanelBuilder`. Il faut utiliser la méthode `makeButtonWithIcon: aSpButtonPresenter order: aNumber` pour ajouter un nouveau bouton, avec `aSpButtonPresenter`, un bouton SPEC qui possède une icone mais pas de label, et `aNumber`, un nombre compris entre `-10000` et `10000`. Les boutons seront placés selon la valeur de `aNumber` croissant Attention certaines valeurs sont réservées.

| Plugin                     | #topLeft                             | #topCenter   | #topRight                           |
|----------------------------|--------------------------------------|--------------|-------------------------------------|
| PyramidPluginDynamicLayout | **-9999** : Changer le layout gauche |              | **9999** : Changer le layout gauche |
| PyramidSavePlugin          | **1** : Sauvegarder                  |              |                                     |
| PyramidSavePlugin          | **2** : Sauvegarder (menu)           |              |                                     |
| PyramidSpacePlugin         | **5** : rafraichir le BlSpace        |              |                                     |
| PyramidHistoryPlugin       |                                      | **1** : undo |                                     |
| PyramidHistoryPlugin       |                                      | **2** : redo |                                     |

## Ajouter un onglet
## Ajouter un menu contextuel

# Ajouter une commande / propriété

## Commande
## Propriété avec un présenteur simple
## Propriété avec un présenteur custom