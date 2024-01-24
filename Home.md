# Game Jolt API

## How to add to your project

Please see the [README](https://github.com/raeleus/game-jolt-api#how-to-include-game-jolt-api-in-your-project) on how to add the API to your project. It should work on all backends, but it makes the most sense to use it on Desktop and HTML5 games. These are the kinds of games you can easily host on Game Jolt.

## Simple use

For those who do not want to deal with the minutia of the API, there are a couple utility methods that make dealing with Game Jolt trivial. If you want the full power of the API, however, skip to the [Full API](https://github.com/raeleus/game-jolt-api/wiki#full-api) section below.

### Submitting a score

Most people just want to use Game Jolt to record high scores. This is a lot easier than hosting a server and having to come up with your own mechanism to prevent hacking. You must first create a game in Game Jolt and get some values from the settings

* From your game's page, click the three dot menu and select Manage game.  
![image](https://github.com/raeleus/game-jolt-api/assets/12948924/85bdaab0-c5e3-4371-aa07-08cd9e7a5a90)

* Click Game API and go to API Settings.  
![image](https://github.com/raeleus/game-jolt-api/assets/12948924/43967674-2826-418a-bed6-e573376ab2e9)

* Record the Game ID and the Private Key.  
![image](https://github.com/raeleus/game-jolt-api/assets/12948924/85187be6-eee7-4ae7-8b0a-256785d1c9c8)

Note that the key should be kept private and never be posted publicly. This includes typing the key in plain text and uploading it to an open source repo. Consider [GitHub secrets](https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions) as a solution for this.

In your project, you should create an instance of the GameJoltAPI class. This will be used whenever your game is ready to submit a score (ie. the game over screen).

```java
public void create() {
    public static gj = new GameJoltApi();
    ...
```

The player has played through the game. They did really well, but they caught some shrapnel after the second boss. It's time to submit the score:

```java
String gameID = "869827";
String key = "78ac632c55945de5cb5f30b735246a8c";
String guest = "Some Player's Name";
long score = 2000L;

gj.addGuestScore(gameID, key, guest, score);
```

### Downloading scores

One easy way to display your high scores is to link the score page of your game on Game Jolt like [this example](https://gamejolt.com/games/libgdx-gj-api-test/869827/scores/880834/best). This breaks immersion, so it's best to integrate your scores directly in the game. You can download the high scores by using the downloadScores() method.

```java
gj.downloadScores(gameID, key, new ScoreListener() {
    @Override
    public void downloaded(Array<GameJoltScore> scores) {
        for (GameJoltScore gameJoltScore : scores) {
            //do something with gameJoltScore.score
            //like display it in a Table or with a BitmapFont
        }
    }
});
```

## Full API

If you only use the above methods, you are missing out on the powerful features of the Game Jolt API.

### Available namespaces

Each namespace in the Game Jolt API gives you access to different categories of features. These are explained in more detail in the API documentation:

* [Data-store](https://gamejolt.com/game-api/doc/data-store) - Manipulate items in a cloud-based data storage.
* [Time](https://gamejolt.com/game-api/doc/time) - Get the server's time.
* [Scores](https://gamejolt.com/game-api/doc/scores) - Manipulate scores on score tables.
* [Sessions](https://gamejolt.com/game-api/doc/sessions) - Set up sessions for your game.
* [Trophies](https://gamejolt.com/game-api/doc/trophies) - Manage trophies for your game.
* [Users](https://gamejolt.com/game-api/doc/users) - Access user-based features.
* [Friends](https://gamejolt.com/game-api/doc/friends) - List a user's friends.
* [Batch](https://gamejolt.com/game-api/doc/batch) - Merge multiple API calls into one request.

The documentation is also available in the Javadoc of the corresponding Java class. For example, the trophies feature is explained in `GameJoltTrophies`. To access "Add Achieved" you would create a `GameJoltTrophies.TrophiesAddAchievedRequest` instance.

### Constructing a request

Requests are created using a builder pattern. This is a lot better than having super long constructors with parameters that you may never even use. It's important to provide the required parameters though. These are denoted in the Javadocs as well as the official documentation. For example, submitting a high-score:

```java
var request = GameJoltScores.ScoresAddRequest.builder()
        .gameID(gameID)
        .score("2,000 points")
        .sort(2000L);
```

Every game requires a gameID. This is a unique identifier for your specific game. Score and sort can be a little confusing. Score is a String that represents the public facing score that other players will see. So feel free to jazz it up with commas, dollar signs, phrases, or whatever is relevant to your game. Sort is a number that represents your score and will be used for sorting. This is provided as a long because int has a very limited range and you cannot supply a floating point value.

### Applying a listener

When you add a score, you should not expect any meaningful data to be returned from the server. You are just submitting a score. Nevertheless, you should still check for failures and ensure that the submission was successful. You can do this by creating a listener.

```java
//success == false means there was some issue with adding the score
// failures
//disconnects
```



### Sending the request

### Sending a batch request

## Utility methods
