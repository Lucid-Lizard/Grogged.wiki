# How to use the ECS system provided in the Grogged codebase
## Creating Components
Components are what store entity data which is modified by systems and used elsewhere for say rendering. To create a component is very simple:
`public class TestComponent {
     int myValue
}`
This is an example for a very simple component. you can add what ever you'd like to your components.

## Adding Components
Lets say you have a dummy entity with the Id of 0. If you would like to add a component to this entity post configuration or if you are making a brand new entity from the ground up, here is how:

first of all, you will need a reference to the Game1._ecsCoordinator. Im going to assume you already have the reference. You will have a reference provided in most circumstances.

`_ecsCoordinator.AddComponent<TestComponent>(0, new() { myValue = 10 });`

You have to pass the component type in between the <> of the method. This lets the method know what type of component you are adding. Next, you pass the entity's Id. this lets the system know which entity you are adding the component to. lastly, you use the notation `new() {}` to actually create a new instance of that component. in between the the {} you set the values of the component. if there are multiple variables, they are seperated by commas. no semicolon necessary. this whole new() notation is short hand for (in this case) new TestComponent().