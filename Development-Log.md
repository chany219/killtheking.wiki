# This page is for development log of our Project.

## Oct.1 ~ Oct.10

<img src="https://github.com/chany219/killtheking/blob/master/paper.jpeg?raw=true" height=300></img>

We decided our project, Kill the king.
Basic concept of this game are completed before proposal.
It was really rough idea but it contains our core game algorithm well.
This idea was useful to implement our project.

## Oct.11

<img src="https://user-images.githubusercontent.com/26893019/33796160-6b0112c4-dd32-11e7-88b8-65794188b40e.png" height=300></img>

<img src="https://user-images.githubusercontent.com/26893019/33796161-6b2fd064-dd32-11e7-955e-028832bc60c6.png" height=300></img>

To improve Our project has a fun, We test our game with paper and pen.
By test, We really enjoyed this. It was fun enough. And we could modified our game's rule easily.

## Oct.25
<img src="https://user-images.githubusercontent.com/26893019/33730257-bcba665e-dbc2-11e7-8e57-9dc73735d455.png" height=300></img> 

We modified Our chatting program assignment.


## Nov 11
By referencing those blog. We accept how to draw a picture or figure in Java GUI

http://blog.naver.com/1stwook/220138459087

http://alecture.blogspot.kr/2012/06/jinternalframe.html

http://aiden1004.tistory.com/entry/자바-그래픽-네모상자사각형-그리기-drawRect-fillRect-clearRect

<img src="https://user-images.githubusercontent.com/26893019/34205916-a946ce32-e5c7-11e7-83ea-09e8d5fbe9ae.png" height=300></img> 

<img src="https://user-images.githubusercontent.com/26893019/34205915-a90bce7c-e5c7-11e7-9370-19bf25350717.png" height=300></img> 

Now We can draw our character image in there.


## Nov 13

<img src="https://user-images.githubusercontent.com/26893019/33730258-bd22b484-dbc2-11e7-82f3-436ad07dd675.png" height=300></img> 

With several trial and error. We finally drew a chess map in our GUI screen.

**Assign random roles that do not overlap with incoming clients.**
### **4 clients are entered, game start.**



## Nov. 16
<img src="https://user-images.githubusercontent.com/26893019/33730259-bd578d80-dbc2-11e7-8dfe-4a4eeb97d519.png" height=300></img>

We finally combine chatting screen, direction buttons and game map in one screen
And we also changed map icon image to indivisual buttons


## Nov. 17
<img src="https://github.com/chany219/killtheking/blob/master/king.png?raw=true" height=200></img> <img src="https://user-images.githubusercontent.com/26893019/33796216-995ba336-dd33-11e7-9ea4-1302862b4bb8.png" height=200></img>

<img src="https://github.com/chany219/killtheking/blob/master/citizen.png?raw=true" height=200></img> <img src="https://user-images.githubusercontent.com/26893019/33796217-9984de9a-dd33-11e7-8f22-d2d9de4234ff.png" height=200></img>

<img src="https://user-images.githubusercontent.com/26893019/33796226-a9b7c796-dd33-11e7-8baf-ec87a8432859.png" height=170></img>
<img src="https://user-images.githubusercontent.com/26893019/33796219-99adf5f0-dd33-11e7-965c-2a64bc6607c5.png" height=200></img>

Now We modified King, Citizen, Spy images for update with Victory/Lose condition


## Nov. 18
<img src="https://user-images.githubusercontent.com/26893019/34204483-1ad8957c-e5c2-11e7-8752-e40d650959ee.png" height=200></img> <img src="https://user-images.githubusercontent.com/26893019/34204492-2357535a-e5c2-11e7-91b8-71ff5a1b0e78.png" height=200></img>

<img src="https://user-images.githubusercontent.com/26893019/34204502-2cdaa602-e5c2-11e7-926c-a2b253563cfd.png" height=200></img> <img src="https://user-images.githubusercontent.com/26893019/34204510-35285502-e5c2-11e7-805c-aa3fbcc731e1.png" height=200></img>


Now We modified Tree, Ash images for game concept

## Nov. 19

**After the client picks up the first place chosen, it instructs the client to select again when the overlap occurs. Otherwise, start the first turn.**


## Nov. 20
<img src="https://user-images.githubusercontent.com/26893019/34205605-60e8982e-e5c6-11e7-87fc-9721fea6020f.png" height=300></img>

<img src="https://user-images.githubusercontent.com/26893019/34205606-61128c2e-e5c6-11e7-9fb7-3992d8c9a145.png" height=300></img>


We can select button in game map to select first positions of characters.



## Nov. 22

<img src="https://user-images.githubusercontent.com/26893019/34205715-d5522b80-e5c6-11e7-9251-f71d11cb751c.png" height=300></img>

By Clicking buttons, We can move player's character's position.
We have to send this data to server, And server will process those data to check it is ok or not.

**Combine the position of each player's movements to deliver the game's win / loss and the progress of the next turn to the server.**


## Nov. 23
Some of game algorithms are modified.
Now Server can handle Client's position and send back to all Clients.

## Nov. 27
<img src="https://user-images.githubusercontent.com/26893019/33730415-3ff2f45a-dbc3-11e7-9fb9-ab0206a644b7.jpeg" height=350></img>

We made a rough sketch of our project's main screen which is used for Log-in screen

**We added method to clients who is dead can observe king's screen. (observer mode)**

## Nov. 30
Now Citizen can burn trees when they move their position.
And King can not move to ashes.

All of the clients can not move their position from the edge of the map to the outside of the map
Client can handle those invalid movement and send a message that is an invalid movement.

## Dec. 1
<img src="https://user-images.githubusercontent.com/26893019/33730416-4025a062-dbc3-11e7-903a-2adececec9b0.png" height=350></img>

We made Log-in Screen for our game to type IP address and Player's name.
It will clearly shows our game's Story and Concept well.
We combined two windows for information in one screen.

And there are several modifying in Game Algorithm.

**We added method to show replay to all clients individually after game ends.**


## Dec. 8

<img src="https://user-images.githubusercontent.com/26893019/34204408-dc4197b4-e5c1-11e7-8a6f-ebf4b91a17f0.png" height=350></img>

Citizen's View

<img src="https://user-images.githubusercontent.com/26893019/34204409-dc6cf9b8-e5c1-11e7-944a-27621d9605f8.png" height=350></img>

King's View


We finally finished our project. This is a actual game screen that we made



<img src="https://user-images.githubusercontent.com/26893019/34205920-a9becbda-e5c7-11e7-8b05-672796c7c7a4.png" height=350></img>

Citizen Victory screen

<img src="https://user-images.githubusercontent.com/26893019/34206373-a3e37d58-e5c9-11e7-9a96-ddbaf83ee960.png" height=350></img>

We can move forward & back each turn by BACK/GO Button which show up after end of game

<img src="https://user-images.githubusercontent.com/26893019/34205918-a9972652-e5c7-11e7-8b5c-d4366140028c.png" height=350></img>

MOVE FOWARD RESULT