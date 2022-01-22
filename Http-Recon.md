## Tests

If something of what was said below was 
not clear to you, then you can refer to the tests, 
which were the source of information and code: [Click to redirect](https://github.com/ItzStonlex/Recon/tree/main/http-recon/src/test/java/org/itzstonlex/recon/http/)

---

## How to create http client?

First, let's create a client that will already process all client requests.

```java
import org.itzstonlex.recon.http.client.HttpClient;
...

public static final HttpClient HTTP_CLIENT = new HttpClient();
```
---

## How to execute http request?

After that, all kinds of request options open before us:

```java
[GET]:      HttpResponse httpResponse = HTTP_CLIENT.executeGet("SOME-URL");
[HEAD]:     HttpResponse httpResponse = HTTP_CLIENT.executeHead("SOME-URL");
[POST]:     HttpResponse httpResponse = HTTP_CLIENT.executePost("SOME-URL");
[PUT]:      HttpResponse httpResponse = HTTP_CLIENT.executePut("SOME-URL");
[DELETE]:   HttpResponse httpResponse = HTTP_CLIENT.executeDelete("SOME-URL");
[CONNECT]:  HttpResponse httpResponse = HTTP_CLIENT.executeConnect("SOME-URL");
[OPTIONS]:  HttpResponse httpResponse = HTTP_CLIENT.executeOptions("SOME-URL");
[TRACE]:    HttpResponse httpResponse = HTTP_CLIENT.executeTrace("SOME-URL");
[PATCH]:    HttpResponse httpResponse = HTTP_CLIENT.executePatch("SOME-URL");
```

And you can also execute a custom request with your own parameters:

```java
HttpRequestConfig requestConfig = new HttpRequestConfig(HttpUtils.REQUEST_POST);

requestConfig.setConnectTimeout(3000);
requestConfig.setReadTimeout(500);
requestConfig.setRequestProperty("request-key", "request-value");

// Request result
HttpResponse httpResponse = HTTP_CLIENT.execute("SOME-URL", requestConfig);
```

This module allows you to change the request parameters in 
the original URL. For this, the `HttpParameters` utility is used:

```java
String someURL = HttpParameters.create("http://SOME-URL/")
    .addParameter("access_token", "jf4$hdsr83f74fhdj29jcmfsdl!9ehl")
    .addParameter("author", "ItzStonlex")
        
    .appendParameters();
```

---

## Download files from Http Server

For some launchers and applications to work 
correctly, developers download the necessary 
configurations and data files from the web.

The `HttpDownloadService` utility was created for this 
in the `HttpRecon` module.

For example, let's download `BungeeCord.jar` from the official repository:

```java
import org.itzstonlex.recon.http.download.HttpDownloadService;

public class HttpDownloadTest {

    // Http download service.
    public static final HttpDownloadService HTTP_DOWNLOAD_SERVICE = HttpDownloadService.create();

    // BungeeCord file download-data.
    public static final String BUNGEECORD_REPOSITORY    = "https://ci.md-5.net/job/BungeeCord/lastSuccessfulBuild/artifact/bootstrap/target/BungeeCord.jar";
    public static final String COMPILED_TARGET_NAME     = "compiled-bungeecord.jar";

    // Download progress text to print.
    public static final String DOWNLOAD_PROCESS_FORMAT  = "Download: [%s/%s KB] (%s KB/sec)\n";


    // Start the application.
    public static void main(String[] args) throws IOException {

        // Getting download target.
        Path target = createTargetPath();

        // Start sync download.
        startDownload(target);
    }

    // Create a target file path.
    private static Path createTargetPath() throws IOException {
        Path target = new File("").toPath();

        if (!Files.exists(target)) {
            Files.createDirectories(target);
        }

        target = target.resolve(COMPILED_TARGET_NAME);
        Files.deleteIfExists(target);

        return target;
    }

    // Start the file sync downloading.
    private static void startDownload(Path target) {

        boolean isSuccess = HTTP_DOWNLOAD_SERVICE.downloadSync(BUNGEECORD_REPOSITORY, target,
                context -> System.out.printf(DOWNLOAD_PROCESS_FORMAT, context.getCurrentKilobytes(), context.getMaxKilobytes(), context.getSpeed()));

        System.out.println("Download Complete Status: " + (isSuccess ? "[Success]" : "[Error]"));
        System.out.println(target.toAbsolutePath().toString());
    }

}
```

---

## SSH / FTP Client Management

File management on a remote server must be able to 
_receive_, _download_, _upload_, and _check_ 
for the presence and status of files for exclusive purposes.

The `HttpRecon` module also supports this functionality and 
gives you full control.

For example:
```java
import org.itzstonlex.recon.http.ftp.HttpFTPClient;

public class HttpFTPTest {

    // FTP Client.
    public static final HttpFTPClient FTP_CLIENT = new HttpFTPClient();

    // FTP Based directory.
    public static final String FTP_FILEPATH = ("/home/user/app");
    
    // FTP Connection Fields.
    public static final String FTP_HOST = System.getProperty("$_FTP_HOST");
    public static final String FTP_PORT = System.getProperty("$_FTP_PORT");
    public static final String FTP_USER = System.getProperty("$_FTP_USERNAME");
    public static final String FTP_PASS = System.getProperty("$_FTP_PASSWORD");
    
    
    // Start the FTP connection app.
    public static void main(String[] args) {
        boolean isConnected = FTP_CLIENT.connect(FTP_HOST, Integer.parseInt(FTP_PORT), FTP_USER, FTP_PASS);

        if (isConnected) {
            System.out.println("Success connected to " + FTP_CLIENT.getInetSocketAddress());

            // Run tests
            testDownload();
            testUpload();

        } else {

            System.out.println("Could not connect to " + FTP_CLIENT.getInetSocketAddress(false));
        }
    }

    // Tests of download files from FTP-Server.
    public static void testDownload() {
        boolean downloadStatus = FTP_CLIENT.downloadFile(FTP_FILEPATH + "/launcher.jar", "/target-compiled");

        System.out.println("Download status: " + (downloadStatus ? "[Success]" : "[Error]"));
    }

    // Tests of upload files to FTP-Server.
    public static void testUpload() {
        boolean uploadStatus = FTP_CLIENT.uploadFile("/target-compiled", FTP_FILEPATH);

        System.out.println("Upload status: " + (uploadStatus ? "[Success]" : "[Error]"));
    }

}
```