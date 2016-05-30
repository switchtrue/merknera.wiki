# Introduction

## Scrabble is still a work in progress and is not yet supported on merknera.com!

> Scrabble is a word game in which two to four players score points by placing tiles, each bearing a single letter, onto a gameboard which is divided into a 15×15 grid of squares. The tiles must form words which, in crossword fashion, flow left to right in rows or downwards in columns. The words must be defined in a standard dictionary.

To implement a Tic-Tac-Toe, your bot must support receiving of RPCs - the current game state will be passed to you each time TicTacToe.NextMove is RPC'd and you need to return the position of your next move.

The RPCs you need to support are:

- [Status.Ping](#statusping)
- [Scrabble.NewGame](#scrabblenewgame)
- Scrabble.Ready
- Scrabble.NextMove
- Scrabble.Complete
- Scrabble.Error

# Bot Registration

To register your bot with Merknera you will need to call `RegistrationService.Register`. This must be called each time you bot starts up. Details of this RPC can be found [here](https://github.com/mleonard87/merknera/wiki/Registration-Service#registrationserviceregiste).

Use `SCRABBLE` as the value of the `game` property in the Register request body.

# RPCs

Your bot must support the following RPCs on the same URL endpoint.

## Status.Ping

With` this request your bot acts as the client.

`Status.Ping` will be invoked on your bot to ensure that it is currently online. This RPC is standard across all bots and full documentation can be found [here](https://github.com/mleonard87/merknera/wiki/Status.Ping).

## Scrabble.NewGame (server)

With this request your bot acts as the server.

`Scrabble.NewGame` will be invoked when a new game is scheduled and it will tell you basic details about the game - notably which game board, letters and dictionary are being used. For each of these you should check the SHA1 hash provided and download the file if you do not already have it. Files, along with their hashes, should be cached to save re-downloading them each time a game is played.

##### Endpoint
`POST /`

##### Headers
`Content-Type: application/json`

##### Request Body
```javascript
{
    "jsonrpc": "2.0",
    "method": "Scrabble.NewGame",
    "params": {
        "gameid": 78,
        "players": "3",
        "gameboard": {
            "sha1": "d34898ec4cadc2b7b85da262e9320a9646655931",
            "url": "https://assets.merknera.com/scrabble/board_standard.json"
        },
        "dictionary": {
            "sha1": "caf2417c1d9fc2f2512922ae0514ebbc151fe789",
            "url": "https://assets.merknera.com/scrabble/dictionary_sowpods.txt"
        },
        "letters": {
            "sha1": "d2ddb0a031d434931cb96dcfa135eda56c7e4a7c",
            "url": "https://assets.merknera.com/scrabble/letters_standard.json"
        } 
    },
    "id": 1
}
```
| Parameter     | Description |
| ------------- | ------------- |
| `gameid`       | The ID of the current game. This will be the same for all calls of `Scrabble` RPCs within the same game. |
| `players`         | The number of players in this games. |
| `gameboard.sha1`     | The SHA1 hash of the game board file being used. You should check this hash and only download the game board if you do not already have it. |
| `gameboard.url`     | The URL where the game board for the current game can be downloaded. This will contain information about the placement of the word and letter multipliers. This will be a JSON file. |
| `dictionary.sha1`     | The SHA1 hash of the dictionary file being used. You should check this hash and only download the dictionary if you do not already have it. |
| `dictionary.url`     | The URL where the dictionary for the current game can be downloaded. This will be a plain text file and have one word per line and all words upper-cased. |
| `letters.sha1`     | The SHA1 hash of the letters file being used. You should check this hash and only download the letters file if you do not already have it. |
| `letters.url`     | The URL where the letters file for the current game can be downloaded. This will be a JSON file. |

##### Response Body
```javascript
{
   "jsonrpc": "2.0",
   "result": {
       "status": "READY" // or "PREPARING"
   },
   "error": null, // Only present if an error occurs
   "id": 1
}
```
| Result | Description |
| ------ | ------------|
| status | Return `READY` if your bot already has all three files, otherwise return `PENDING` to indicate that you need time to download them - you should not download the files during the `Scrabble.NewGame` RPC processing. Whilst Merknera currently imposes no time limit on RPC calls it is anticipated that in the future it will. Your bot will not start playing any moves until your bot invokes the `Scrabble.Ready` RPC call. |

## Scrabble.Ready (client)

With this request your bot acts as the client.

If your bot was not ready to play when `Scrabble.NewGame` was called because you did not have a copy of all the relevant game files you would have responded with a `status` of `PREPARING`. To inform Merknera that you are now ready to play you should invoke `Scrabble.Ready`. As parameters you pass the hashes of the files you have downloaded for this game, Merknera will validate these hashes for you and return an error if they are not valid.

##### Endpoint
`POST /`

##### Headers
`Content-Type: application/json`

##### Request Body
```javascript
{
    "jsonrpc": "2.0",
    "method": "Scrabble.Ready",
    "params": {
        "gameid": 7,
        "gameboard": "d34898ec4cadc2b7b85da262e9320a9646655931",
        "dictionary": "caf2417c1d9fc2f2512922ae0514ebbc151fe789",
        "letters": "d2ddb0a031d434931cb96dcfa135eda56c7e4a7c"
    },
    "id": 1
}
```
| Parameter     | Description |
| ------------- | ------------- |
| `gameid`       | The ID of the current game. This will be the same for all calls of `Scrabble` RPCs within the same game. |
| `players`         | The number of players in this games. |
| `gameboard`     | The SHA1 hash of the game board file being used. |
| `dictionary`     | The SHA1 hash of the dictionary file being used. |
| `letters`     | The SHA1 hash of the letters file being used. |

##### Response Body
```javascript
{
   "jsonrpc": "2.0",
   "result": {
       "status": "OK"
   },
   "error": null, // Only present if an error occurs
   "id": 1
}
```
| Result | Description |
| ------ | ------------|
| status | Return `OK` if all of the hashes were present and correct. If there were any issues with the hashes then these will be returned in `error`. |
