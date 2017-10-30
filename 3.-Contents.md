# Contents in detail

***

 * **When game is started, Server randomly select a KING and CITIZEN from clients**

 * **All clients select their own position (both KING and CITIZEN)**

 * **The KING can see CITIZEN's position but CITIZEN cannot**

 * **Each turn, KING and CITIZEN can move 1 block (↑, ↓, ←, →)**

 * **The KING cannot pass the way that CITIZEN passed**

 * **When CITIZEN encounter each other, they are all died**

 * **The game is over when CITIZEN catch the KING or all CITIZEN died**

 * **When the game ends, the server shows the result and replay**


***
## Modification from first meeting

  * **One of the CITIZENS becomes a spy, so spy takes charge of helping the KING.**
  * **SPY wins if KING wins, spy loses if CITIZENS win.**
  * **Every client can know who is spy at the end of the game.**
