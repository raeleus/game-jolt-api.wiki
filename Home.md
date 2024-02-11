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

One easy way to display your high scores is to instruct your users to click the link on the score page of your game on Game Jolt like [this example](https://gamejolt.com/games/libgdx-gj-api-test/869827/scores/883883/best). This really breaks immersion though, so it's best to integrate your scores directly in the game. You can download the high scores by using the downloadScores() method.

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
        .sort(2000L)
        .guest("Some Player's Name")
        .build();
```

Every request requires a gameID. This is a unique identifier for your specific game. Score and sort can be a little confusing. Score is a String that represents the public facing score that other players will see. So feel free to jazz it up with commas, dollar signs, phrases, or whatever is relevant to your game. Sort is a number that represents your score numerically and will be used for sorting. This is provided as a long because int has a very limited range and you cannot supply a floating point value. Guest is the player's username or whatever they want to associate with their score.

### Applying a listener

When you add a score, you should not expect any meaningful data to be returned from the server. You are just submitting a score. Nevertheless, you should still check for failures and ensure that the submission was successful. You can do this by creating a listener.

```java
var listener = new GameJoltScores.ScoresAddListener() {
    @Override
    public void scoresAdd(ScoresAddValue value) {
        if (!value.success) System.out.println("success == false means that there was an issue adding the score");
    }
    
    @Override
    public void failed(Throwable t) {
        System.out.println("The HTTP request may fail if there was a timeout or some other related issue.");
    }
    
    @Override
    public void cancelled() {
        System.out.println("The connection was cancelled or the response has an unexpected number of results.");
    }
};
```

Notice that the listener matches the request. ScoresAddListener for ScoresAddRequest. The data value returned by the listener is important for requests that you expect to get data for. For example, a UsersFetchValue will contain all the info about a provided user:

```java
var listener = new GameJoltUsers.UsersFetchListener() {
    @Override
    public void usersFetch(UsersFetchValue value) {
        var user = value.users.first();
        System.out.println("Username: " + user.getUsername());
        System.out.println("Avatar URL: " + user.getAvatarURL());
    }
};
```

### Sending the request

The request and listener won't do anything on its own, however. You need to send the request:

```
var gj = new GameJoltApi();
...
gj.sendRequest(request, key, listener);
```

This will send an HTTP Get Request asynchronously so your game will still be running while you wait for a response. It's a good practice to show a loading graphic while this occurs so the user won't prematurely exit the game before it's finished. When it's complete, the listener methods will be called.

### Sending a batch request

Sending a single request is perfectly fine for most use of the API. If you get into more advanced use, such as creating an [asynchronous multiplayer game](https://raeleus.itch.io/justice-buddies-the-dangerous-room), you'll need to send your requests in a batch for maximum efficiency. This allows you to send multiple requests (up to 50 at a time) which eliminates the overhead of waiting for a response between each call.

```java
gj.sendBatchRequest(requests, gameID, key, true, false, listener1, listener2, etc);
```

`requests` is an Array of separate requests. You can add multiple listeners, but you should really only have one listener for each type of request that you have added. There are parameters for `parallel` and `breakOnError`. `parallel` instructs the server to process your requests simultaneously. This is great if you want a fast response, but it doesn't work well if each request you're making is expecting the last one to have been completed. `breakOnError` stops all subsequent requests if any single one fails. These two options cannot be used in tandem. Learn more about batch requests [here](https://gamejolt.com/game-api/doc/batch).

## User Accounts

To take advantage of user specific data stores, sessions, trophies, and friends, you need to have the user's username and token. The user's token is not their password. Never ask your players to provide their password. The token is a special phrase used solely for the Game Jolt API.

![image](https://github.com/raeleus/game-jolt-api/assets/12948924/6f277e59-6c37-454b-abfe-8848f45e8ea7)

![image](https://github.com/raeleus/game-jolt-api/assets/12948924/93631290-974e-4d5b-abe4-5694e330e8da)

A token is preferred because the player can easily change it if it gets leaked. It also won't allow a hacker to access their account or do anything nefarious. Prompting the user to login is rather clumsy though. You can provide it as an option, but don't expect anyone to know where to find their token or what it even means. Instead, you should take advantage of automatic login.

### Automatic Login on Desktop

If the user is accessing your game through the official Game Jolt desktop app, a text file called `.gj-credentials` is added to the root of your executable or JAR file. You can access those values using the provided utility method and then submit those through a request. This example will award an achievement to the user without any prompts.

```java
String gameID = "869827";
String key = "78ac632c55945de5cb5f30b735246a8c";

var pair = gj.autoRetrieveUsernameAndToken();

var request = GameJoltTrophies.TrophiesAddAchievedRequest.builder()
        .gameID(gameID)
        .trophyID(222003)
        .username(pair.username)
        .userToken(pair.token)
        .build();

gj.sendRequest(request, key, new GameJoltTrophies.TrophiesAddAchievedListener() {
    @Override
    public void trophiesAddAchieved(TrophiesAddAchievedValue value) {
        if (value.success == true) System.out.println("The user achieved a trophy!");
    }
});
```

### Automatic Login on HTML5

Similarly, HTML5 games are passed through the URL parameters. You may only access the Window object through the HTML backend, so make sure to read the article on [interfacing with platform specific code](https://libgdx.com/wiki/app/interfacing-with-platform-specific-code). You can also just pass these values through the constructor of your ApplicationListener class. This will work from the Game Jolt app as well as the website.

```java
public ApplicationListener createApplicationListener() {
    String user = Window.Location.getParameter("gjapi_username");
    String token = Window.Location.getParameter("gjapi_token");		
    return new Core(user, token);
}
```

### Getting the user's avatar image

Each logged in user in Game Jolt can upload an avatar image. You can actually use this image in your game. This is great for showing who your top scorers are.

```java
var request = UsersFetchRequest.builder()
    .gameID(gameID)
    .username("Raeleus")
    .build();

gj.sendRequest(request, key, new UsersFetchListener() {
    @Override
    public void usersFetch(UsersFetchValue value) {
        gj.downloadImageUrlAsTextureRegion(value.users.get(0).avatarURL, texture -> {
            //Use texture in your Scene2D stage
            //or incorporate it in your game in some way.
        });
    }
});
```

## Important Notes

These are some important notes about how the Game Jolt API works and how it deviates slightly from the official spec:

* When you use `GameJoltUsers.UsersFetchRequest` you will be returned an Array of users, even if you submitted only one username. This is normal. The returned array should contain only one value in that case.
* Although the spec indicates "integer" for scores and similar values, this library uses Long to ensure that large score numbers do not overflow. Integer is rather limited when your game is scored by something like currency. Jeff Bezos would not be able to enjoy your game otherwise at a net worth of 178.2 billion.
* There are no primitive values in requests, often substituted for their object wrapper counterparts like Long instead of long. This is because a great deal of these values are optional and the lib needs to distinguish if it's null before adding the parameter to the HTTP Request.

## Full Example

A full example of an [HTML 5 game](https://gamejolt.com/games/libgdx-gj-api-test/869827) made with libGDX is available to demonstrate every feature of the API. Its source code can be found in the [test folder](https://github.com/raeleus/game-jolt-api/blob/main/src/test/java/com/github/raeleus/gamejoltapi/Core.java) of this project.

