This for statement cycles through each potential win condition. If the conditions are met, assign values to each space # based on priority (see below)

* Each if statement checks: 
* If two of three spots needed to win are owned by the same team. 
   * If they are of the same owner, someone will win next move. 
   * If the other person will win, stop them. 
   * If you will win, forget them! Win already! 
   * If the remaining spot is empty. This prevents attempting to stop an already blocked move. 
   * If one of the two taken spots needed to win is unowned. 
         * If one is unowned, both of them are unowned since both spots are already equal. This prevents false positives.
* If all of the above conditions are met, set the score at the corresponding index to the place to 10, if it will stop them, or 100 if you will win.


_This text is based on text contained inside the AI.java class file (reformatted)_