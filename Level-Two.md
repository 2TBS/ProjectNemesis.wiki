### Who is this level for?
If you are:
 - a beginning Unity developer who is interested in coding, AND
 - experienced in non game development-related coding tasks in Java and C#, 
then Level One tasks are perfect for YOU! Get ready to feel competent 😄 👍 💯 

### Prerequisites
 - All of the [Level One Prerequisites](https://github.com/2TBS/ProjectNemesis/wiki/Level-One#prerequisites).
 - Be proficient in Git management (know these commands: push, pull, fetch, merge, status, add, commit). 
 - Have a good working knowledge of Object-Oriented Programming and Java/C# syntax. (This level will already be harder than the intro Java class at school, and possibly even harder than APCS. Be prepared!)
 - Have Unity installed and updated to version 5.5 or above. (Excluding beta releases)

### Outline of Responsibilities
**1. Implement towers, minions, and other "Tile Objects".** Tile Objects are any assets that are directly visible on the Grid. Some of these objects may already have base code that you simply need to build off of, but many times you will need to code your own features and mechanics, especially for more specialized Tile Objects such as paths and spawners. 

**2. Get to know the Level One Developers.** These are the people who can help you with the design aspect of Tile Objects, and will supply you with the necessary constants and ideas to get you started. 

### Sample Task

**TASK:** Implement the FireTower that was defined in the [Level One Example](https://github.com/2TBS/ProjectNemesis/wiki/Level-One#sample-task).

**STEP BY STEP INSTRUCTIONS:**
1. ALWAYS ALWAYS PULL FIRST! This is great practice for any collaborative coding project you may work on.
2. Locate the directory that Nemesis is cloned into. Go to Assets/Stats.
3. Read the file named FireTower.stats. (Created in Level One.) This file is also copied below for reference:
```
# Created by Ben C.
Name: Fire Tower
Description: Shoots fireballs and cool stuff.
Health: 200
Cost: 100
Speed: 10
Ability: 1 : Fireball : Shoots a fireball. : 50 : 100 : 2000
# Fireball just shoots a fireball. Deals 50 health per level increase, fires every 5 seconds
Ability : 2 : Explosion : Creates a damaging explosion around the tower. : 200 : 500 : 1250
# Explosion recharges every 10 - # of levels seconds. Deals 200 damage to all minions affected
```
4. Open Project Nemesis using Unity. Click on the Scripts/ folder, and create a new C# Script using the right-click menu. This script should look something like this:
```csharp
using System.Collections; //using is equivalent to import in Java
using System.Collections.Generic;
using UnityEngine;

public class FireTower : MonoBehaviour { //Colon reads as "of type". It is equivalent to "extends" in Java.

	// Use this for initialization (DO NOT USE CONSTRUCTORS! They will NOT be called. Also NEVER use "new" to instantiate GameObjects. Unity handles this using the method GameObject.Instantiate(). Read up on this and more using the Unity Scripting Reference.

        public int num;
        public float num2 = 4f; //need to add 'f' at the end of a number
	void Start () {  //called once at the beginning
		
	}
	
	// Update is called once per frame
	void Update () {
		
	}
}
```
If this syntax is not at least somewhat familiar, we recommend you get more experience with plain C# first. If you have taken a Java class before, you should at least understand what is going on here. (Not your fault if you don't. Our Java class curriculum kind of sucks.)

Next, you want to define a Grid in order to take advantage of the scripts we have made for you. You can do this with the following code snippet (don't copy paste, it won't work. Seriously. You'll understand why if you dig a little deeper.)
```csharp
private Grid gridObj; //Never name your variables after its type directly.
gridObj = GameObject.Find("The Map").GetComponent<Grid> (); //You'll need to figure out where to put this. Also remember what GetComponent does, and how to use it; it's INCREDIBLY important and useful.
```
**BEGINNER UNITY TIP:** Public variables will show up automatically in the Inspector. Private, protected, and const variables will NOT unless you do a bit of magic.

```csharp
Destroy(gameObject, int afterSomeSeconds); // this function is used to get rid of an object

Vector3 move = new Vector3(x, y, z);
Vector2 move = new Vector2(x, y);

transform.Translate(Vector3); // or Vector2 can be passed or Translate(x, y, z);
transform.Rotate(Vector3);
transform.position.x; // can get x, y, or z

//when using position, you need to set it to a Vector object before you can change it:

Vector3 movement = transform.position;
movement.x += 3; // increments the x-value

void OnCollisionEnter2D(Collision2D col){    // the col object refers to the object that someone is going to collide into
   Destroy(col.gameObject, time); // time refers to how long someone should wait until after
}

void OnTriggerEnter2D(Collision2D){
   Destroy(col.gameObject, time);
}
```

// difference between OnTriggerEnter2D and OnCollisionEnter2D is that the trigger allows for the object that script is //attached to travel through object, while OnCollideEnter2D bumps into an object and is blocked until the object is gone, or //this can be used as a barrier prompting the object to do something else
// THIS IS FOR THE GAMEOBJECT THAT IT IS ATTACHED TO, NOT THE OBJECT COLLIDED INTO, FOR THAT USE col