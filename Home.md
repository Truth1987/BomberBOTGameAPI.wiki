# Welcome to the BomberBOTGameAPI wiki!

## API:


### 0. new BomberGameBOTAPI(ID, Password)

This API will return the message you input.

* Input
      
   String ID: **Id**

   String Password: **Password**

### 1. String echo(String Message);

This API will return the message you input.

* Input
      
      String Message: **the echo message you want**

* Output

      Return value: **the return message**

### 2. int match();
This API will login or register, then into pair pool match your new opponent.

This API return at pair success! your can use getMap() to get the game map

* Output

      Return value: **Error code**

Note: If your id doesn't exist in server, server will register id and password

### 3. int move(int inputMove, int putBombFlag)
This API will return the game map, if match() success.

* Input
      
   String ID: **Id**

   String Password: **Password**

   int inputMove: **Direction**

        int Move_Wait =   0x0000;
        int Move_Up = 	0x0001;
        int Move_Down =	0x0002;
        int Move_Left =	0x0004;
        int Move_Right =	0x0008;

   int putBombFlag: **put bomb before or after move, even not put bomb**

        int NotPutBomb = 	  		        0x0000;
        int putBombBeforeMove = 	  		0x0010;
        int putBombAfterMove =  	  		0x0020;

* Output

      Return value: **Map**, **Message**, **Errorcode**, **GameEnd** and **PlayerMark**

      Note: If GameEnd is true, this api will return one more value **GameResult**


### 4. int[][] getMap()
This API will return the game map, if match() success.
* Output

      Return value: **Game map**

### 5. int getErrorCode()
This API will return error code. You can check anytime.
* Output

      Return value: **Error code**

### 6. int getErrorMessage()
This API will return error message. If some error occur, you can check for the reason.
* Output

      Return value: **Error message**

### 7. int getPlayerMark()
This API will return your player mark in game map.
* Output

      Return value: **player mark**

### 8. boolean isGameEnd()
This API will return the boolean value that game is finish or not.
* Output

      Return value: **the boolean value that game is finish or not**

### 9. String getGameResult()
This API will return the game result message when game is finish.
* Output

      Return value: **the game result message**