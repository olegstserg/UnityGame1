In this project I learned how to make changes to objects, organize folders, and work with code.

Work stages:
1. Creating basic surface and player primitives
2. Creating a script to allow the player to move
3. Creating a script to allow the camera to track the player from the desired angle
4. Setting the boundaries of the game area
5. Creating collectibles
6. Setting up code to allow the player to interact with collectibles
7. Creating a user interface displaying the score and victory and defeat messages
8. Adding an AI enemy that needs to catch the player
9. Final changes for a more engaging gameplay experience


Problems and solutions:

  When I decided to change the player's appearance and downloaded a ready-made 3D model of Pac-Man from the internet, it was only available in
  fbx format, and because of this, the model's texture wasn't displayed. So, I decided to transfer this model to Blender and save it in obj format.
  I succeeded, and the 3D model began to display in Unity with all the textures.
  However, when I transferred all the components from a regular sphere to the new model and linked the camera to it, I discovered that in
  gameplay, the camera followed the player but rotated slightly, which made it difficult to see.
  After some investigation, I discovered that the 3D model was offset from its anchor point. 
  So, I went back to Blender, moved my model to the zero coordinate, and linked this anchor point to the origin. 
  After that, when linking the camera to the player, it behaved normally, without any rotation.


  When I decided to add more than one enemy, everything worked, but when collecting all the collectibles, only one enemy disappeared 
  from the game board, while the others continued to run after the player. After digging into the code, I realized it only removed one 
  object with the "Enemy" tag, so I asked the GPT Chat to write me a code that would remove the required number of enemies from the game. 
  He wrote me a loop and clarified that this code was needed if I was using multiple different enemies.
  
