Node.js Example
---------------

Here's an example of a sample tournament using the Node.js API.
Note that most of the API methods are asynchronous, so running them in an async function is recommended.

Import the API:
```javascript
const shen = require("shen");
```

Create some users:
```javascript
var userA = await shen.createUser(); // create a user with a randomly generated name
var userB = await shen.createUser();
var userC = await shen.createUser();
```

Create a tournament:
```javascript
var tournament = await shen.createTournament("My sample Tournament", [userA, userB, userC]); 
```
By default, `shen.createTournament` creates a ladder tournament using Elo with an initial rating of 1000 as the primary method of ranking users.

Adding a single match:
```javascript
// creates an empty single match between two users
var match = await tournament.createMatch([userA, userB]); 

console.log(match.id) // ==> 0

await match.setScore(userA, 1); // manually set scores after creation
await match.setScore(userB, 0);

// after using any setter methods, you should save the match in order to update the database

await match.save();
```

Adding a set of matches:
```javascript

// creates an empty tournament set (a best-of-3 matches by default)
var set = await tournament.createSet([userB, userC]); 

console.log(set.id) // ==> 1

await set.createMatch([[userB, 1], [userC, 0]]); // adds a match with predetermined scores
await set.createMatch([[userB, 0], [userC, 1]]);
await set.createMatch([[userB, 1], [userC, 0]]);
```