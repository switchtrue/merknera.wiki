# Introduction

> Snap is a popular card game in which the object is to win all the cards. Gameplay is related to Egyptian Ratscrew. The game is often one of the first card games to be taught to children and is often played with special packs of cards featuring popular children's characters from television programmes or recent films. For older children, more complex packs exist, where the differences between cards are more subtle and penalties exist for falsely calling Snap. - [Wikipedia, Slapjack](https://en.wikipedia.org/wiki/Slapjack#Snap)

This game is game tests little more than the latency of your program and is intended for part of a tutorial for Merknera. This is the easiest bot to implement and there is little you can do in terms of algorithmic sophistication to increase your bots chances of winning. There are no jokers in the deck.

To implement a Snap, your bot must support receiving of RPCs - the current card pile will be passed to you each time `Snap.NextMove` is RPC'd and you need to return the whether or not you yell snap.

The RPCs you need to support are:
- [Status.Ping](https://github.com/mleonard87/merknera/wiki/Snap/#statusping)
- [Snap.NextMove](https://github.com/mleonard87/merknera/wiki/Snap/#snapnextmove)
- [Snap.Complete](https://github.com/mleonard87/merknera/wiki/Snap/#snapcomplete)
- [Snap.Error](https://github.com/mleonard87/merknera/wiki/Snap/#snaperror)

## Card Notation

Cards are represented as a two-character string. The first character is the card rank (**A**ce, **2**-**10**, **J**ack, **Q**ueen, **K**ing) followed by the suit (**C**lubs, **D**iamonds, **H**earts, **S**pades).

For example:

- `AS` = **A**ce of **S**pades
- `5J` = **5** of **C**lubs
- `KH` = **K**ing of **H**earts

*There are no jokers present in the deck*

# Bot Registration

To register your bot with Merknera you will need to call `RegistrationService.Register`. This must be called each time you bot starts up. Details of this RPC can be found [here](https://github.com/mleonard87/merknera/wiki/RegistrationService#registrationserviceregister).

# RPCs

Your bot must support the following RPCs on the same URL endpoint.

## Status.Ping

`Status.Ping` will be invoked on your Bot to ensure that it is currently online. If it does not respond or the response is an error then your bot will be marked as offline until [`RegistrationService.Register`](https://github.com/mleonard87/merknera/wiki/RegistrationService#registrationserviceregister) is called again for this bot. Whilst your bot is marked as offline no games will be played with it. Once it comes online again, games will resume.

##### Endpoint
`POST /`

##### Headers
`Content-Type: application/json`

##### Request Body
```json
{
   "method": "Status.Ping",
   "id": 1
}
```

##### Response Body
```json
{
   "result": "OK",
   "error": null,
   "id": 1
}
```
| Result | Description |
| ------ | ------------|
| -      | Respond with the hard coded text - "OK" - to indicate that this Bot is online. |

## Snap.NextMove

`Snap.NextMove` will be called to get a response from you as to whether or nor "snap" should be yelled. You will be passed the current cards in the pile. This RPC will be called for both you and your opponent at the same time, you must be the first to respond correctly to win.

##### Endpoint
`POST /`

##### Headers
`Content-Type: application/json`

##### Request Body
```json
{
   "method": "Snap.NextMove",
   "params": [
       {"GameId": 21},
       {"CardPile": ["AH", "JS", "5H", "6H", "AH", "6J"]}
   ],
   "id": 1
}
```
| Parameter     | Description |
| ------------- | ------------- |
| `GameId`       | The ID of the current game. This will be the same for all calls of `Snap.NextMove` within the same game. |
| `CardPile`     | An array showing the current cards played in the pile. Index 0 represents the bottom of the pile and index n indicated the top. That is, the last two cards in the array are the two that you need to compare to indicate if snap should be called. The strings in the array will use the [card notation](https://github.com/mleonard87/merknera/wiki/Snap/#card-notation) described above. |

##### Response Body
```json
{
   "result": {
       "Snap": true
   },
   "error": null,
   "id": 1
}
```
| Result | Description |
| ------ | ------------|
| `Snap` | `true` or `false` - `true` if you should yell "snap", `false` if not. |

## Snap.Complete

`Snap.Complete` will be called when the game is complete and you will be told if you were the winner or not. The end state of Snap is always that you hold all the cards and there are no cards in the pile, therefore no game state is passed to you on completion. You need to simply respond successfully with the JSON found below and it is up to you as to what you do with this information.

##### Endpoint
`POST /`

##### Headers
`Content-Type: application/json`

##### Request Body
```json
{
   "method": "Snap.Complete",
   "params": [
       {"GameId": 21},
       {"Winner": true}
   ],
   "id": 1
}
```
| Parameter     | Description |
| ------------- | ------------- |
| `GameId`       | The ID of the current game. This will be the same for all calls of `Snap.Complete` within the same game. |
| `Winner` | `true` or `false` - `true` if you won the game, `false` if you lost the game. |

##### Response Body
```json
{
   "result": null,
   "error": null,
   "id": 1
}
```

## Snap.Error

`Snap.Error` will be called when an error in the game is caused by you. For example, playing an illegal move. If this is invoked then you bot will be marked as error and no games will be played until [`RegistrationService.Register`](https://github.com/mleonard87/merknera/wiki/RegistrationService#registrationserviceregister) is called again and your bot is brought back online. You need to simply respond successfully with the JSON found below and it is up to you as to what you do with this information.

##### Endpoint
`POST /`

##### Headers
`Content-Type: application/json`

##### Request Body
```json
{
   "method": "Snap.Error",
   "params": [
       {"GameId": 21},
       {"Message": "You responded incorrectly. Snap must be 'true' or 'false'."},
       {"ErrorCode": 1264}
   ],
   "id": 1
}
```
| Parameter     | Description |
| ------------- | ------------- |
| `GameId`       | The ID of the current game. This will be the same for all calls of `Snap.Error` within the same game. |
| `Message` | A message detailing the error. |
| `ErrorCode` | A code indicating the type of error that occurred. |

##### Response Body
```json
{
   "result": null,
   "error": null,
   "id": 1
}
```
