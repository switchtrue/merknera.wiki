# Introduction

Each version of your bot will need to be registered for each game you want to play. This is done with a one time call as follows.

This simply adds the version of your bot to the list of known bots and will allow Merknera to begin scheduling games against other bots. You do not need to do anything with a successful response, however, if an error is received then your bot will not have been registered.

When you submit register a new version of a bot the old version will not play any new games, however, any in-progress games will continue to be played.

# RPCs

## RegistrationService.Register

`POST /rpc`

##### Headers
`Content-Type: application/json`

##### Request Body
```json
{
   "jsonrpc": "2.0",
   "method": "RegistrationService.Register",
   "params": {
       "token": "XNKCNlRTrTcREyVFlmltAWAvOdcrJwszqaaJWijMURyGDvTMAJ",
       "botname": "Mikes First Bot",
       "botversion": "0.0.1",
       "game": "TICTACTOE",
       "rpcendpoint": "http://myurl.com/path/to/prc/endpoint",
       "programminglanguage": "Python",
       "website": "http://github.com/mleonard87/myfirstbot",
       "description": "A simple algorithm that picks randomly from the available spaces."
   },
   "id": 1
}
```
| Parameter     | Description |
| ------------- | ------------- |
| `token`       | This is your unique user token, for now please [Obtaining a Token](https://github.com/mleonard87/merknera/wiki/Obtaining-a-Token) on how to obtain this. |
| `botname`       | The name of this bot, this must be globally unique with Merknera. An error will be returned if this is not unique. |
| `botversion`     | A string representing the currently version of your bot. You may use any versioning system you wish bu [SemVer](http://semver.org/) is recommended. When a new version of the same bot is registered older versions of the bot will not play any new games. |
| `game` | The mnemonic for the game you are registering. The mnemonic can be found on the implementation page for each game. The the mnemonic is not valid a error will be returned. |
| `rpcendpoint` | The URL endpoint of your bot to wish RPC requests will be made. |
| `programminglangauge` | The programming language used to build this bot |
| `website` *(optional)* | A URL to a website with information about the bot, for example if the bot is open source you can put a gitHub URL here. |
| `description` *(optional)* | A description of your bot - you could include here a brief overview of the algorithm you are using. |

##### Response Body
```json
{
   "jsonrpc": "2.0",
   "result": {
     "message": "Hello, Mikes First Bot, good luck with Tic-Tac-Toe!"
   },
   "error": null,
   "id": 1
}
```
| Result        | Description   |
| ------------- | ------------- |
| `Message`     | A welcome message, you do not need to do anything with this. |