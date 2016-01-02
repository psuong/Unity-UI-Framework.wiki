# Components of this Framework

## Singleton
A singleton is design pattern that essentially _**restricts**_ an instantiated class to only _**one**_ object. Simply put, this means you can only have one instance of a said object!

### Why use a singleton?
A singleton is a great way to control what the user can instantiate. As such these are mainly used for managers, as one manager should handle a specific group of tasks (of course you can have different components in that manager also), instead of having multiple separate managers handle the same thing.

## UIManager
The UIManager class derives from a Singleton class, meaning you can only have one instance of the UIManager. The UIManager is tasked with opening and closing screens (gameObjects).

## UIScreen
The UIScreen is a regular Monobehavior class that handles majority of the functionalities involving Unity's Text, Image, and Slider components.

Many of the functionalities include:
* Setting Text instantaneously 
* Having the Text appear progressively
* Setting Image Color
* Setting Image Fill
* Setting Slider Value

As such, you can derive from this class to provide more custom functionalities, while still keeping all of the core functionalities of UISCreen.