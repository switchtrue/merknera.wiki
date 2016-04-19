# RegistrationService.Register

Each version of your bot will need to be registered for each game you want to play. This is done with a one time call as follows.

This simply adds the version of your bot to the list of known bots and will allow Merknera to begin scheduling games against other bots. You do not need to do anything with a successful response, however, if an error is received then your bot will not have been registered.

## Request

`POST /rpc`
```json
{
   "method": "RegistrationService.Register",
   "params": [{
       "BotName": "Mikes First Bot",
       "BotVersion": "0.0.1",
       "Game": "TicTacToe",
       "RpcUrl": "http://myurl.com/path/to/prc/endpoint"
   }],
   "id": 1
}
```

## Response
```json
{
  "result": {
    "Message": "Hello, Mikes First Bot, enjoy TicTacToe!"
  },
  "error": null,
  "id": 1
}
```
