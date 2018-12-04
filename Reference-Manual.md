# PuppetScript Reference Manual
Welcome to the PuppetScript Reference Manual! As its name suggests, here you will find references to the terms and functions that are used in PuppetScript. Aside from that, it also contains valid grammar rules used in this programming language.

## Terms and Functions

### Controller Scripts:
* SIMPLE: A simple controller script (just character movement)

* RIGIDBODY: In this controller, the character’s motion is put under the control of Unity's physics engine. A rigidbody * object will be pulled downward by gravity and will react to collisions with incoming objects if the right Collider component is also present. More information on rigidbody [here](https://docs.unity3d.com/ScriptReference/Rigidbody.html).

* CHARACTERCONTROLLER: This controller allows to easily do movement constrained by collisions (without having to deal with a rigidbody).

The RIGIDBODY and CHARACTERCONTROLLER are both able to Jump, Dash, and Jetpack.

### Terms contained in the Scripts
* Speed: float variable. The movement speed of the player in the game.

* Gravity: float variable. The gravity applied to the player’s body in the game.

* Movement terms:
	* movex: Horizontal movement in the three-dimensional space
	* movey: Upward (skyward) or downward movement in the three-dimensional space
	* movez: Vertical movement in the three-dimensional space
* Supported Actions:
	* Jump
	* Sprint
	* Walk
	* Jetpack

The values for speed and gravity as well as the keys used to trigger supported actions are set within the scripts. This can be seen in the example code that follows. <br/>
### Example code

`CHARACTERCONTROLLER` <br/>
`Speed = 10.0` <br/>
`Gravity = 0.1` <br/>
`movex = Horizontal` <br/>
`movey = NONE` <br/>
`movez = Vertical` <br/>
`JUMP = Key_Space` <br/>
`DASH = Key_Q` <br/>
`JETPACK = Key_E` <br/>
`WALK = Key_LeftShift`


## Grammar Rules
Please note the order in which the terms are declared in the example code above. Note that this order must always be followed.

Here is a list of the keys that can be assigned to the actions: <br/> 
* 'Backspace'
* 'Tab' 
* 'SysReq'
* 'Break'
* 'CapsLock'
* 'ScrollLock'
* 'RightShift'
* 'LeftShift'
* 'RightControl'
* 'LeftControl'
* 'RightAlt'
* 'LeftAlt'
* 'RightCommand'
* 'RightApple'
* 'LeftCommand'
* 'LeftWindows' 
* 'RightWindows'
* 'AltGr'
* 'Help'
* 'Print'
* 'Clear'
* 'Return'
* 'Pause'
* 'Escape'
* 'Space'
* 'Exclaim'
* 'DoubleQuote'
* 'Hash'
* 'Dollar'
* 'Ampersand'
* 'Quote' 
* 'LeftParen'
* 'RightParen'
* 'Asterisk'
* 'Plus' 
* 'Comma' 
* 'Minus'
* 'Period' 
* 'Slash' 
* 'Colon' 
* 'Semicolon'
* 'Less'
* 'Equals'
* 'Greater'
* 'Question'
* 'At'
* 'LeftBracket'
* 'Backslash'
* 'RightBracket'
* 'Caret'
* 'Underscore'
* 'BackQuote'
* Letters
    * 'A', 'B', 'C', 'D', 'E', 'F', 'G', 'H', 'I', 'J', 'K', 'L', 'M', 'N', 'O', 'P', 'Q', 'R', 'S', 'T', 'U', 'V', 'W', 'X', 'Y', 'Z'
