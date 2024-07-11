# Reference Usage
### On the Actor
All references for the Actor are stored in its main resources and can be used within other actor sheets or carried items with the reference:
`@sheexcel.ReferenceKeyword`
### For Macros
There are two options you already have the actor object or you want to get the actor with its id.

Option 1:
on the actors sheet class is a method to get a reference
```JavaScript
let value = actor.sheet.getSheexcelValue('ReferenceKeyword');
```

Option 2:
On the game object is a method to get the value with the id of the actor and also returns the actor object itself
```JavaScript
let sheexcel = game.sheexcel.getSheexcelValue('ActorID', 'ReferenceKeyword');

//sheexcel.actor <-- your actor object
//sheexcel.value <-- your cell value
```