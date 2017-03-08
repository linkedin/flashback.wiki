### How to Record and Replay an HTTPS Transaction
The process for recording and replaying an HTTPS transaction with Flashback is very similar to that used for HTTP transactions. However, special care needs to be given to the security certificates used for the SSL component of HTTPS. In order for Flashback to act as a man-in-the-middle proxy, it is necessary to create a Certificate Authority (CA) certificate.  This certificate will be used during the creation of the secure channel between client and Flashback, and will allow Flashback to inspect the data in HTTPS requests it proxies.   This certificate should then be stored as a trusted source so that the client will be able to authenticate Flashback when making calls to it. 

For instruction on how to create a certificate, wed found the following resource to be quite helpful: https://jamielinux.com/docs/openssl-certificate-authority/introduction.html.

Once the security certificate is accounted for, the only difference between HTTP and HTTPS in terms of setup for recording is the addition of a few additional parameters.
rootCertificateInputStream: this can be either a stream or file path that indicates the CA certificate’s filename
rootCertificatePassphrase: this is the passphrase created for the CA certificate.
certificateAuthority: these are the CA certificate’s properties

The code used to record an HTTPS transaction with Flashback, including the above terms, is below.
```java
// Specify scene file path
String filePath = "/hello/world/flashback";
String sceneName = "playbackMe";
SceneMode sceneMode = SceneMode.RECORD;
//Optional
String proxyHost = "localhost";
int port = 1234;
//This three fields are required to record/playback Https traffic
InputStream rootCertificateInputStream = ...;
String rootCertificatePassphrase = "";
CertificateAuthority certificateAuthority = ...;

// Create scene config which contains most of scene properties
SceneConfiguration sceneConfiguration = new SceneConfiguration(filePath, sceneMode, sceneName);

// Initialize FlashbackRunner with Scene, MatchRule etc
try (FlashbackRunner flashbackRunner = new FlashbackRunner.Builder()
     .host(proxyHost)
     .port(port)
     .rootCertificateInputStream(rootCertificateInputStream)
     .rootCertificatePassphrase(rootCertificatePassphrase)
     .certificateAuthority(certificateAuthority)
     .mode(sceneMode)
     .sceneAccessLayer(
    new SceneAccessLayer(SceneFactory.create(sceneConfiguration), MatchRuleUtils.matchEntireRequest()))
     .build()) {
  flashbackRunner.start();

  //Write client code below 
  //Before you start, make sure client code is running in the process that 
  //point to trust store which can trust certificate that signd by CA certificate
  //you created.
  System.setProperty("javax.net.ssl.trustStore", "dummy cert store");
  System.setProperty("javax.net.ssl.trustStorePassword", "dummy password");
  //Client code can be as simple as any standard Http call. I use Apache HttpClient as an example.
  //Just make sure your request go through proxy that we specified above(host, port)
  HttpHost host = new HttpHost(proxyHost, port);
  String url = "https://www.google.com/";
  HttpClient client = HttpClientBuilder.create().setProxy(host).build();
  HttpGet request = new HttpGet(url);
  HttpResponse httpResponse = client.execute(request);
  //End of client code
}
```
Replaying an HTTPS transaction with Flashback uses the same process as recording.  The only difference being that the scene mode is set to “playback”. This is demonstrated by the code below.

```java
// Specify scene file path
String filePath = "/hello/world/flashback";
String sceneName = "playbackMe";
SceneMode sceneMode = SceneMode.PLAYBACK;
//Optional
String proxyHost = "localhost";
int port = 1234;
//This three fields are required to record/playback Https traffic
InputStream rootCertificateInputStream = ...;
String rootCertificatePassphrase = "";
CertificateAuthority certificateAuthority = ...;

// Create scene config which contains most of scene properties
SceneConfiguration sceneConfiguration = new SceneConfiguration(filePath, sceneMode, sceneName);

// Initialize FlashbackRunner with Scene, MatchRule etc
try (FlashbackRunner flashbackRunner = new FlashbackRunner.Builder()
     .host(proxyHost)
     .port(port)
     .rootCertificateInputStream(rootCertificateInputStream)
     .rootCertificatePassphrase(rootCertificatePassphrase)
     .certificateAuthority(certificateAuthority)
     .mode(sceneMode)
     .sceneAccessLayer(
    new SceneAccessLayer(SceneFactory.create(sceneConfiguration), MatchRuleUtils.matchEntireRequest()))
     .build()) {
  flashbackRunner.start();

  //Write client code below 
  //Before you start, make sure client code is running in the process that 
  //point to trust store which can trust certificate that signd by CA certificate
  //you created.
  System.setProperty("javax.net.ssl.trustStore", "dummy cert store");
  System.setProperty("javax.net.ssl.trustStorePassword", "dummy password");
  //Client code can be as simple as any standard Http call. I use Apache HttpClient as an example.
  //Just make sure your request go through proxy that we specified above(host, port)
  HttpHost host = new HttpHost(proxyHost, port);
  String url = "https://www.google.com/";
  HttpClient client = HttpClientBuilder.create().setProxy(host).build();
  HttpGet request = new HttpGet(url);
  HttpResponse httpResponse = client.execute(request);
  //End of client code
}
```