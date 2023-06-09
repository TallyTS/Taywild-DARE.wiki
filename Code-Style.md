# **Overview**
It's important that all the code within the project encompasses a singular style so that each programmer can interpret and interact with scripts they haven't authored.
## **Singleton**

Most systems within the game have a _single_ managing class, such as a `PlayerController` or a `DialogueController`. In these situations the name of the script should be the name of the object or system that is being managed followed by the word `Controller`. As most of these Controller classes need to be accessed from many places within the project each one will have a public static Instance of itself that can be accessed. 
`public static DialogueController Instance { get; private set; }` 
Unity's Awake is only used for setting singleton instances. any other initialisation should be either in an `Initialise` function that is called by a Controller, or in Unity's Start function.

## **Regions**
Use `#region` & `#endregion` to split the code within a script, these regions should be:

Events

Variables

* Public Variables

* Protected Variables

* Private Variables

Functions
 
* Initialisation

## **Variable Names**

Avoid short / abbreviated variable names, the length of the name has no computational cost so the more descriptive the name the better.

## **Scope**

_Private_ only edited in the current script

_Protected_ can also be edited by derived classes

_public_ can be accessed anywhere, must be accompanied by a getter and setter

## **Getters & Setters**

Any variable than needs to be read from another script will have a public get, but a private set, this allows other systems to access values of variables without accidently altering them. there should be no need to directly set a variable of another system. If this is desired then the use of a public function is where that logic would reside. A public variable with a getter and setter should be capitalised as it is a function that is getting and setting a hidden backing field.


## **Inspector**

Use the `[SerializeField]` & `[HideInInspector]` attributes to make sure only variables required to be edited by a designer show in the inspector. In the case of making a public variable with a getter and setter show in the inspector use [field: SerializeField] this accessed the hidden backing field.

## **Events**

To ensure the Managing classes are not intertwined too much most systems will use `Events`. Functions can be subscribed to an event and when the 'Controller' Invokes the Event each function subscribed to that event is called. The naming scheme of these events should be `OnConversationStart` or `OnSceneChanged`. Events are especially useful for a quest system as they can subscribe to many different events and check those actions against current objectives, as opposed to a lot of spaghetti code in-between each system.