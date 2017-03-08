### How to Record an HTTP Transaction
Recording an HTTP transaction for later playback, using Flashback, is a relatively straightforward process.  Before we dive into the procedure. In order to record a scene, you must make a real, external request to the destination, and the HTTPS request and response will then be stored in the scene with the match rule that you have specified. When recording, Flashback behaves exactly like a typical “Man In the Middle” (MITM) proxy—it is only in playback mode that the connection flow and data flow are restricted to just between the client and the proxy. 

```java
// Specify scene file path
String filePath = "/hello/world/flashback";
String sceneName = "recordMe";
SceneMode sceneMode = SceneMode.RECORD;
//Optional
String proxyHost = "localhost";
int port = 1234;

// Create scene config which contains most of scene properties
SceneConfiguration sceneConfiguration = new SceneConfiguration(filePath, sceneMode, sceneName);

// Initialize FlashbackRunner with Scene, MatchRule etc
try (FlashbackRunner flashbackRunner = new FlashbackRunner.Builder().host(proxyHost).port(port).mode(sceneMode).sceneAccessLayer(
    new SceneAccessLayer(SceneFactory.create(sceneConfiguration), MatchRuleUtils.matchEntireRequest())).build()) {
  flashbackRunner.start();

  //Write client code below 
  //It can be any standard Http call. I use Apache HttpClient as an example.
  //Just make sure your request go through proxy that we specified above(host, port)
  HttpHost host = new HttpHost(proxyHost, port);
  String url = "http://www.example.org/";
  HttpClient client = HttpClientBuilder.create().setProxy(host).build();
  HttpGet request = new HttpGet(url);
  HttpResponse httpResponse = client.execute(request);
  //End of client code
}
```

### How to Replay an HTTP Transaction
To replay a previously stored scene, use the same basic setup as is used when recording; the only difference is that you set the “Scene Mode” to “playback”
One way to verify that the response is from the scene, not the external source, is to disable your internet connectivity temporarily. Another way is to modify your scene file and see if the response is the same as what you have in the file.

Here is an example in Java:
```java
// Specify scene file path
String filePath = "/hello/world/flashback";
String sceneName = "playbackMe";
SceneMode sceneMode = SceneMode.PLAYBACK;
//Optional
String proxyHost = "localhost";
int port = 1234;

// Create scene config which contains most of scene properties
SceneConfiguration sceneConfiguration = new SceneConfiguration(filePath, sceneMode, sceneName);

// Initialize FlashbackRunner with Scene, MatchRule etc
try (FlashbackRunner flashbackRunner = new FlashbackRunner.Builder().host(proxyHost).port(port).mode(sceneMode).sceneAccessLayer(
    new SceneAccessLayer(SceneFactory.create(sceneConfiguration), MatchRuleUtils.matchEntireRequest())).build()) {
  flashbackRunner.start();

  //Write client code below 
  //It can be any standard Http call. I use Apache HttpClient as an example.
  //Just make sure your request go through proxy that we specified above(host, port)
  HttpHost host = new HttpHost(proxyHost, port);
  String url = "http://www.example.org/";
  HttpClient client = HttpClientBuilder.create().setProxy(host).build();
  HttpGet request = new HttpGet(url);
  HttpResponse httpResponse = client.execute(request);
  //End of client code
}
```