This page will detail the protocol used to facilitate communcication between the client- and server implementations.

## Technical run-down
1. IP address: _`127.0.0.1`, aka "localhost"_
2. Port: _`80`_
3. Transport Layer: _TCP_

### Choice of IP address
For testing purposes, the current IP address used in the program is just `127.0.0.1`, corresponding to _localhost_ or, in other words, the same machine. That means there is currently no setup for switching the remote server IP address, as this can only be done by changing the source code itself. This also means that you must, in order to test communications between codebases, run at least on client and a server from the same machine or same local network. Needless to say, in a production environment, one would chose the IP address of an actual operation remote server, e.g. "blackjack.com" (not affiliated).

### Choice of port
We have attempted to make network communications more effortless by targeting socket port `80`, the standard for the HTTP protocol, built atop TCP, in order to hopefully bypass most nasty firewalls. This does however mean that we, strictly speaking, do not control the point of entry and risk being shut out by another application or due to crowding.

### Choice of transport layer
TCP is out choice for transport layer, which is a given, since it is "mission critical" that we can insure the client receives all game data, since it is difficult to make a decission on whether or not to hit or stand, if you do not know what cards you've been dealt, because a packet was lost during delivery. View the [Blackjack Implementation](https://github.com/med331/pcss-mini-project/wiki/Blackjack-Implementation) page for more blackjack specifics.

## An Example of a Client-Server Interaction
It all starts when a Client attempts to establish a connection to the Server. In our case, we assume the Server will always be listening and waiting eagerly to answer the Client's call. When a connection is established, the Server will send all future game events to that Client (things like `Player X chose to hit` or `House busts, Player Y wins`). Then it's the Client's turn to listen, because as soon as the Server sends "Your turn" to the Client, it must prompt the player and ask them whether to _hit_ or _stand_ on a given hand. After the player has made their decision, the Client sends that data to the Server, which the responds with the results of that move. In this way, the network protocol insures that the player is only asked to make a move when it's appropriate.

Additionally, if a Client was to disconnect, either on purpose or due to the immidiate loss of internet connectivity, the Server will handle this and clean up after itself.