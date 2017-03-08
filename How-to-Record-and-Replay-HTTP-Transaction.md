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
Then, you will find http transaction is stored in the scene
```json
{
  "NAME" : "playbackMe",
  "HTTPEXCHANGELIST" : {
    "HTTPEXCHANGE1" : {
      "UPDATETIME" : "28 Jul 2016 19:22:16 GMT",
      "HTTPREQUEST" : {
        "HTTPMETHOD" : "GET",
        "HTTPURI" : "http://www.example.org/",
        "HTTPHEADERS" : {
          "Host" : "www.example.org",
          "Proxy-Connection" : "Keep-Alive",
          "User-Agent" : "Apache-HttpClient/4.3.1 (java 1.5)",
          "Accept-Encoding" : "gzip,deflate"
        },
        "BINARYHTTPBODY" : ""
      },
      "HTTPRESPONSE" : {
        "HTTPSTATUSCODE" : 200,
        "HTTPHEADERS" : {
          "X-Cache" : "HIT",
          "Server" : "ECS (ewr/15BD)",
          "Last-Modified" : "Fri, 09 Aug 2013 23:54:35 GMT",
          "Date" : "Thu, 28 Jul 2016 19:22:16 GMT",
          "Accept-Ranges" : "bytes",
          "Cache-Control" : "max-age=604800",
          "Etag" : "\"359670651\"",
          "x-ec-custom-error" : "1",
          "Content-Encoding" : "gzip",
          "Vary" : "Accept-Encoding",
          "Expires" : "Thu, 04 Aug 2016 19:22:16 GMT",
          "Content-Length" : "606",
          "Content-Type" : "text/html"
        },
        "ENCODEDHTTPBODY" : {
          "HTTPBODYENCODING" : "gzip",
          "STRINGHTTPBODY" : "<!doctype html>\n<html>\n<head>\n    <title>Example Domain</title>\n\n    <meta charset=\"utf-8\" />\n    <meta http-equiv=\"Content-type\" content=\"text/html; charset=utf-8\" />\n    <meta name=\"viewport\" content=\"width=device-width, initial-scale=1\" />\n    <style type=\"text/css\">\n    body {\n        background-color: #f0f0f2;\n        margin: 0;\n        padding: 0;\n        font-family: \"Open Sans\", \"Helvetica Neue\", Helvetica, Arial, sans-serif;\n        \n    }\n    div {\n        width: 600px;\n        margin: 5em auto;\n        padding: 50px;\n        background-color: #fff;\n        border-radius: 1em;\n    }\n    a:link, a:visited {\n        color: #38488f;\n        text-decoration: none;\n    }\n    @media (max-width: 700px) {\n        body {\n            background-color: #fff;\n        }\n        div {\n            width: auto;\n            margin: 0 auto;\n            border-radius: 0;\n            padding: 1em;\n        }\n    }\n    </style>    \n</head>\n\n<body>\n<div>\n    <h1>Example Domain</h1>\n    <p>This domain is established to be used for illustrative examples in documents. You may use this\n    domain in examples without prior coordination or asking for permission.</p>\n    <p><a href=\"http://www.iana.org/domains/example\">More information...</a></p>\n</div>\n</body>\n</html>\n"
        }
      }
    }
  }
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