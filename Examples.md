The examples use the DnD5e system but it should work in any system.

The values used in the examples:

![image](https://github.com/muhahahahe/foundry-sheexcel-module/assets/3751847/7c66ce4d-2672-4389-988c-31fa3696c0cd)
![image](https://github.com/muhahahahe/foundry-sheexcel-module/assets/3751847/03d94bf8-d337-4359-9bb6-3afae5e1dfb2)

### on the Actor
![image](https://github.com/muhahahahe/foundry-sheexcel-module/assets/3751847/ef78a71e-01e4-43e7-8602-eb8c528d8bfb)
![image](https://github.com/muhahahahe/foundry-sheexcel-module/assets/3751847/94c63708-381b-439d-b3e1-994905bffb9e)

values are being applied to the rolles

![image](https://github.com/muhahahahe/foundry-sheexcel-module/assets/3751847/63adb508-dcd3-47ed-93fc-2ba5702bf458)


### for Macros
```JavaScript
// Get the "DamageFormula" value from Sheexcel with the actor id
let refFormula = game.sheexcel.getSheexcelValue("0vGDwnZ67AklqbM1", "DamageFormula");
if (!refFormula.value) {
  ui.notifications.warn("No 'DamageFormula' value found in the Sheexcel sheet. Make sure you have a cell reference with the keyword 'DamageFormula'.");
  return;
}

// Get more values from the actor if needed
let refMod = refFormula.actor.sheet.getSheexcelValue("DamageMod");

let totalRoll = refFormula.value.toString() + " + " + refMod;
console.log(totalRoll);


// Parse the roll value and create a Roll object
let roll = new Roll(totalRoll);

// Execute the roll
roll.evaluate().then(() => {
  // Create the chat message content with detailed roll information
  let messageContent = `<h2>${refFormula.actor.name} makes an attack roll!</h2>`;
  
  // Add roll formula
  messageContent += `<p><strong>Roll Formula:</strong> ${roll.formula}</p>`;
  
  // Add individual term results
  messageContent += `<p><strong>Term Results:</strong></p><ul>`;
  roll.terms.forEach(term => {
    if (term instanceof Die) {
      messageContent += `<li>Dice (${term.number}d${term.faces}): ${term.total}</li>`;
    } else if (term instanceof NumericTerm) {
      messageContent += `<li>Modifier: ${term.number}</li>`;
    }
  });
  messageContent += `</ul>`;
  
  // Add total
  messageContent += `<p><strong>Total:</strong> ${roll.total}</p>`;

  // Create a chat message
  ChatMessage.create({
    user: game.user.id,
    speaker: ChatMessage.getSpeaker({actor: refFormula.actor}),
    content: messageContent,
    rolls: roll
  });
});
```
![image](https://github.com/muhahahahe/foundry-sheexcel-module/assets/3751847/3c00ee4c-e9d0-42e1-ae61-a64ecd0a170a)

or use a selected token:
```JavaScript
// Get the selected token
let selectedToken = canvas.tokens.controlled[0];

if (!selectedToken) {
  ui.notifications.warn("Please select a token first.");
  return;
}

let actor = selectedToken.actor;

if (!actor) {
  ui.notifications.error("The selected token has no associated actor.");
  return;
}
// Get the desired reference
let value = actor.sheet.getSheexcelValue("Description")

// Create a new chat message
ChatMessage.create({
  user: game.user.id,
  speaker: ChatMessage.getSpeaker({actor: actor}),
  content: value
});
```
