# Game Jolt API

## How to add to your project

Please see the [README](https://github.com/raeleus/game-jolt-api#how-to-include-game-jolt-api-in-your-project) on how to add the API to your project. It should work on all backends, but it makes the most sense to use it on Desktop and HTML5 games. These are the kinds of games you can easily host on Game Jolt.

## Simple use

For those who do not want to deal with the minutia of the API, there are a couple utility methods that make dealing with Game Jolt trivial. If you want the full power of the API, however, skip to the Full API section below.

### Submitting a score

Most people just want to use Game Jolt to record high scores. This is a lot easier than hosting a server and having to come up with your own mechanism to prevent hacking. You must first create a game in Game Jolt and get some values from the settings

* From your game's page, click the three dot menu and select Manage game.  
![image](https://github.com/raeleus/game-jolt-api/assets/12948924/85bdaab0-c5e3-4371-aa07-08cd9e7a5a90)

* Click Game API and go to API Settings.  
![image](https://github.com/raeleus/game-jolt-api/assets/12948924/43967674-2826-418a-bed6-e573376ab2e9)

* Record the Game ID and the Private Key.  
![image](https://github.com/raeleus/game-jolt-api/assets/12948924/85187be6-eee7-4ae7-8b0a-256785d1c9c8)

Note that the key should be kept private and never be posted publicly. This includes typing the key in plain text and uplo

### Downloading scores

## Full API

### Available namespaces

### Constructing a request

### Applying a listener

### Sending the request

### Sending a batch request

## Utility methods
