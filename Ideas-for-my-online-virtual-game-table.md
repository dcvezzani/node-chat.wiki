background manager
* CRUD
* rename background

game board manager
* CRUD
* background
* snap points

game table manager
* game board
* storage bins (for cards, figures, etc.)

A game table makes space for a game board.  Storage bins are included to provide places to put figures removed from the board, card draw piles, discard piles, etc.  I guess in some games, cards can be treated as figures (Dominion, Carcasonne, etc.).

game manager
* CRUD
* game board
* figures (including player tokens)
* dice bag
* deck of cards
* instruction book
* timer
* spinner

The whole ball of wax, minus the gametable which, once configured, should largely be left the same.  Game tables can be configured, but those configurations are separate from the game itself.  That being said, some table configurations will likely be better than others depending on the game.

figure manager
* CRUD
* upload sprite map

![](https://cl.ly/3H3x2A3M2J08/Image%202017-09-09%20at%206.59.50%20PM.png)

#### Private hands

Basically, this is a game table with hidden cards, etc. visible to the owner only.  There can be a share control where a player can allow others in the game to see their hand.  Perhaps there should be a private table and a shared table?  Or should each table container on the table be granular in access control?

#### Keep it simple

The goal is to make the interface as simple as possible.  That's why game business rules won't be included, just as with playing a physical game at home on the kitchen table.  You can do anything you want with the game.  It might be nice to provide something to indicate whose turn it is for turn-based games, but I'm not sure if it's necessary to disable access to the game board to all other players.  Perhaps provide a panel to indicate whose turn it is?

#### Snap Points

Game boards may be associated with snap points, but is that a complexity that should be avoided?  In any case, the game table should be a fixed size so that where ever a component is placed, it will be placed in the exact location on the game table on all client browsers.

