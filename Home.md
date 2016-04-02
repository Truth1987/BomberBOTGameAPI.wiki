# Welcome to the BomberBOTGameAPI wiki!

## API:


### 0. new BomberGameBOTAPI(inputID, inputPW)

This API will return the message you input.

* Input
      
   String ID: **Id**

   String ID: **Password**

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

### 3. int[][] getMap()
This API will return the game map, if match() success.
* Output

      Return value: **Game map**

### 4. int getErrorCode()
This API will return error code. You can check anytime.
* Output

      Return value: **Error code**

### 5. int getErrorMessage()
This API will return error message. If some error occur, you can check for the reason.
* Output

      Return value: **Error message**

### 6. int getPlayerMark()
This API will return your player mark in game map.
* Output

      Return value: **player mark**

### 7. boolean isGameEnd()
This API will return the boolean value that game is finish or not.
* Output

      Return value: **the boolean value that game is finish or not**

### 8. String getGameResult()
This API will return the game result message when game is finish.
* Output

      Return value: **the game result message**