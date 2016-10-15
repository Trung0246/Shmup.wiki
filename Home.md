# Welcome to the Shmup wiki!


## Main root:
* Shmup
 * Type: _Constructor_
 * Parameter: _name_ --- \[string\] --- (Set new constructor _name_)

Example:

`var mainGun = Shmup("demo");`

## Commands:
* [configs](configs)
 * Set new configs for constructor
 * Parameter: _configs_ --- \[object\] --- (Set new configs)

Example:

`mainGun.configs({}); //Empty object for example, please go to configs page for more detail`

===

* [actions](actions)
    * Set new action or new actionRef
    * Parameter:
         1. _actionLabel_ --- \[string\] --- (Set name of current action)
         2. _isFire_ --- \[boolean\] --- (**true** if action is main fire, **false** actionRef)
         3. _actionData_ --- \[object\] --- (Set action object)

Example:

`mainGun.actions("main", true, {}); //Empty object for example, please go to actions page for more detail`

===

* [fire](fire)
    * Fire !!!
    * Parameter: _actionLabel_ --- \[String\] --- (Determite action label)

Example:

`mainGun.fire("main");`

===

* [update](update)
    * Update all main action, put this command in main game loop

Example:

    function gameLoop() {
        mainGun.update();
        requestAnimationFrame(gameLoop);
    }
    requestAnimationFrame(gameLoop);

## Methods