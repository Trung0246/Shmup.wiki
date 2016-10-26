# Methods

Define method command in actionData of [actions](actions) commands

You can replace all key below with function to return value EXCEPT "func" and "label"

Example:

    mainGun.actions("main", true, [
      {
        func: "define methods type here",
      }, {
        func: "another methods, methods above will call first, then this one"
      }, {
        func: "this one is the last one, then stop"
      },
    ]);

===

## repeat

Repeat commands in actions key with repeat times

Example:

    var test = 0;

    {
      func: "repeat", //Define repeat methods
      times: 3, //Repeat three times
      actions: [ //Array of commands, much like actionData
        {
          func: "func" //Function methods
          callback: function() {
            console.log(test);
            test ++;
          },
        },
      ],
    }

    /*
    Console:

    >0
    >1
    >2

    */

===

## wait

Wait for amount of frames

Example:

    {
      func: "wait",
      times: 125, //Total frame need to wait before next methods will call
    }
    //The amount of frame equal to amount of "update" command is called

===

## func

Call function

Example:

    {
      func: "func",
      callback: function() { //Callback function
        alert("Hello world !!");
      },
    }

===

## fire

Fire bullet

Example: 

    {
      func: "fire",
      type: "orb", //Define projectile type defined in configs
      label: "labelMain", //Define fire label, optional, but needed for vanish methods
      movement: function() {  //define movement function, once this one is defined, other MUST NOT DEFINE !!!
        //Graph function ?
        var location = {
          x: Math.sin(),
          y: Math.cos(),
        };
        //return xy location
        return [location.x, location.y];
      },
      position: { //position group
        now: [x, y], //define start location, if not defined, this will use gun position defined in configs
        end: [x, y], //defined target location to shoot, once defined, direction group MUST NOT DEFINE !!!
      },
      direction: { //direction group, once defined, end position MUST NOT DEFINE !!
        value: 90, //define angle, maybe radian or degree based on angleType in configs
        type: "absolute", //define direction type, go to goo.gl/1NQnyP for details, and "relative" type can only be defined in action reference
        base: 180, //Use only with "sequence", angle start from this base value
      },
      speed: { //speed group
        horizontal: { //horizontal speed
          value: 1, //define horizontal speed
          type: "absolute", //define horizontal speed type, same as direction type, except "aim"
        },
        vertical: { //vertical speed
          value: 1, //define vertical speed
          type: "absolute", //define vertical speed type
        },
      },
      actionRef: "", //Define actionRef of this bullet, go to goo.gl/1NQnyP for details
    }

===

## vanish

Vanish (Kill) bullet

Example:

    {
      func: "vanish", //Define vanish
      type: "first", //Define vanish type {first|last|all|random|current}, except current only on actionRef
      times: 3, //Amount of bullet kill based on type
    }

===

## change

Change bullet behavior (Only on actionRef)

Example:

    {
      func: "change", //Define change
      position: {
        now: [x, y],
        end: [x, y],
        times: 0, //Amount of times need to change to end position
      },
      movement: function() { //Replace old movement with new one
        
      },
      direction: {
        value: 0,
        times: 0,
        type: "plus", //Define math type
      },
      speed: {
        horizontal: {
          value: 0,
          times: 0,
          type: "plus",
        },
        vertical: {
          value: 0,
          times: 0,
          type: "multiply",
        },
      },
    }