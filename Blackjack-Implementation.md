## Implementation limitations
### Number of Players
Our initial aim with the program was to build a multiplayer Blackjack game, allowing for up to 4 players competing against the dealer at the same time. The players would connect to the server on different threads and compete against each other and the dealer. The implementation of this would have been done using a vector of players and an array to keep track of the player hands.

However, due to programming difficulties, we were only able to create a game that lets a single player connect to the server and play against the house. The implementation largely focuses on the same ideas, with remnants of the multiplayer intentions being visible in the `GameLogic` class.

### Implemented Rules

The game is a simplified form of blackjack, played with a single deck of 52 cards with aces only counting for ones. 

The game is also further simplified by removing aspects of the game such as gambling i.e. taking out points and betting, as well as also taking out the plays that can be made that are related to betting, such as doubling down and insurance. This leaves the player with only the ability to hit and stand.

The rules:
The goal of the game of the game is to have the value of ones cards added together be as close to 21 (blackjack) as possible. This is done by "hitting", which deals a card to the player and adds to the total value of the players hand. The "blackjack feature" is also not implemented, and the game is more similar to a game of 21 than actual gambling blackjack. 
The player's hand must however not go any higher than 21 otherwise they "bust" and lose the game, in order to prevent this they can choose to stand on a value if they believe the next card will bust them.

The player plays against the computer, that acts as the dealer in the game. Meaning that the player has to not bust and have a higher value than the dealer. The dealer makes it's plays once the player has finished, either by busting or standing and keeps drawing cards, until it has either reached a value over 17 at which point it will stand or has if it has busted.

The processes of the game are as follows:
The game starts with the initial deal. This attempts to emulate the how it would happen in a casino with the player being dealt 2 cards, the dealer is only dealt one card, which is done to emulate the face down card that they would have in a traditional blackjack game. The game then displays the value the players hand and the dealers hand. After this the player can make the choice between hitting or standing, the choice is her input by entering an "h" or an "s" into the terminal prompt. This continues until the player busts or stands. After this the game draws for the dealer and then compares the value of the players hand and the dealers hand and decides if the player or dealer has won, or if it is a tie between the two.


