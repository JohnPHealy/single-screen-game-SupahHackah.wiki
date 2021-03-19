Welcome to the single-screen-game-SupahHackah wiki!
When starting my project I first committed myself into making a simple level. I began prototyping for a few level ideas until I found out what I was happy with. Then began the prototyping. 

I did 3 prototype levels and in the end I merged them together.

I got into making the character controller script in order to make the character work and I was a bit glad with it until disaster happened.
In order to implement the double jump the script had to be scraped and made anew. After 2-3 different videos and time spent I was able to manage to make something that is acceptable for the level.

Then making the level look better was my new priority.


I downloaded and used the assets from Pixel Adventure 1 and Pixel Adventure 2 for my project. Since I could not manage to make my own ones and didn’t have any to use.


https://assetstore.unity.com/packages/2d/characters/pixel-adventure-1-155360

https://assetstore.unity.com/packages/2d/characters/pixel-adventure-2-155418



I’ve also installed Cinemachine on the project in order to use it for the game. A little bit of tweaking came into play to make the camera follow the player and an issue occurred that it would flip itself with the character and go behind the Z axis meaning that I could not see the level due to the background. With a few searches, once again I had to scrap the character controller script and make a new one. 

Then after fixing this issue, I decided to make use of the character animations that the downloaded asset had. This was a huge pain and a huge investment of time resulting in some of the animations being able to work and the rest just not being used.

Once again the character controls had to be remade in order to implement the character animations, their parameters in order to make the animations work and then to implement  the double jump , wall jump and their animations.  Most of the time was used to make the animations work in their order and to change the variables in order to fix the animations.
Such as the frog was stuck in jump animation when idle, running and so. It would double jump but would not idle or run due to the variables being put wrong in the animator and in the character controlled script.

A Main menu was made. It is simple and barebones but when the play button is clicked, it starts the game.

Tried to implement a camera to show the whole level but could not find appropriate method to implement a way to make it work independently of the player camera, so it was scraped.


Playtesting:
I was told that the frog was moving too quick and jumping infinitely. That was fixed.
The frog upon falling down the level does not respawn. Unfortunately I didnt not make a fix for this yet.
Camera would not follow the player fully. That was fixed.
The frog would get stuck in the walls due to its speed and gravity. that was fixed.



Pictures:-------- https://ibb.co/5GvfjwW -------------- https://ibb.co/ncNp6R5 ------------- https://ibb.co/HPfZ135 -------------- https://ibb.co/9ynvB4V