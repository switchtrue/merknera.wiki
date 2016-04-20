Welcome to the Merknera wiki!

# Introduction

Merknera is a platform for playing bots against each other on various games. Bots should be in the form of a web service that accept JSON-RPC calls. The general principle is that Merknera will maintain game state and call your RPC endpoint to get the next move. Each game will have slightly different RPC method calls which are details in each of the game pages.

# Available Games

- [Snap](https://github.com/mleonard87/merknera/wiki/Snap)
- [Tic-Tac-Toe](https://github.com/mleonard87/merknera/wiki/TicTacToe)

# JSON-RPC

JSON Remote Procedure Call is the communication method between bots and Merknera. More information on this can be found on this [wikipedia article](https://en.wikipedia.org/wiki/JSON-RPC).

# Bot Registration

Bots need to register for each game they play, this is done by making an RPC to Merknera using the [`RegistrationService.Register`](https://github.com/mleonard87/merknera/wiki/RegistrationService#registrationserviceregister) method. This should be called every time your bot starts up - not only does this register your bot for play but also informs Merknera that your bot is online. This enables your bot to be taken offline and have Merknera resume any in-progress or awaiting games with it.

You can implement new versions of a bot by passing a new version string in the `RegistrationService.Register`. When you do this, older versions of your bot will cease to play any future games (but it will finish any that it is currently playing).

# Getting Started

TODO
