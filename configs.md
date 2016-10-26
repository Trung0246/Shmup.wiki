# Configs

Example:

    mainGun.configs({}); // Must be defined before "actions" commands

Keys:

    {
      position: function() { //Set gun position
        //Return xy position
        return [x, y];
      },
      target: function() { //Aim target (Example: player's location)
        return [x, y];
      },
      angleType: "degree", //define angle type use for direction, default degree {degree, radian}
      //Projectile group
      shot: {
        //Define new projectile
        orb: {
         //Projectile type, can be expanded, go to plugins page for details, {string}
          type: "bullet",
          //Function to draw each bullet, only one parameter return bullet data, go to tempBullet page for details
          draw: function(tempBullet) {
            //Draw code here
          },
          //Callback data here, with 6 parameters of each bullet, go to parameters page for details
          callback: function(actionLabel, mainActionLabel, actionData, tempCommands, actionCommands, tempBullet) {
            //Call back code here
            /*
            Return string:
            _"vanish": vanish(kill) current bullet, can be used to check out of bound
            _ more will come...
            */
            return "string here";
          },
          vanish: function(actionLabel, mainActionLabel, actionData, tempCommands, tempActionCommands, tempBullet) {
            //How to kill bullet, use tempBullet to get bullet data
          },
          count: function(bulletCount) {
            //Get total bullet of this type on screen
          },
        },
      },
    }