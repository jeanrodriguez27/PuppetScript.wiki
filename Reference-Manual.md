# PuppetScript Reference Manual
Welcome to the PuppetScript Reference Manual! As its name suggests, here you will find references to the terms and functions that are used in PuppetScript. Aside from that, it also contains valid grammar rules used in this programming language.

## Terms and Functions

### Controller Scripts:
* SIMPLE: A simple controller script (just character movement)

* RIGIDBODY: In this controller, the character’s motion is put under the control of Unity's physics engine. A rigidbody * object will be pulled downward by gravity and will react to collisions with incoming objects if the right Collider component is also present. More information on rigidbody [here](https://docs.unity3d.com/ScriptReference/Rigidbody.html).

* CHARACTERCONTROLLER: This controller allows to easily do movement constrained by collisions (without having to deal with a rigidbody).

The RIGIDBODY and CHARACTERCONTROLLER are both able to Jump, Dash, and Jetpack.

 
Speed: float variable
Movements:
	Horizontal
	Vertical
	None
Actions:
	Jump
	Sprint
	Walk
	Jetpack


## Grammar Rules



