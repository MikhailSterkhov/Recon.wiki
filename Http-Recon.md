## Tests

If something of what was said below was 
not clear to you, then you can refer to the tests, 
which were the source of information and code: [Click to redirect](https://github.com/ItzStonlex/Recon/tree/main/http-recon/src/test/)

---

## How to create http server?


This module allows you to create websites in 
just a few lines, using `Java 8` as a complete 
backend.

Sure, there is also the ability to link 
scripts such as **JS**, **PHP**, _etc._, but the main process 
for all this is imprisoned in `HttpApplication`

For example:
```java
package org.itzstonlex.recon.http;

import org.itzstonlex.recon.http.app.HttpApplication;
import org.itzstonlex.recon.http.app.HttpContextHandler;
import org.itzstonlex.recon.http.app.HttpContextPath;
import org.itzstonlex.recon.http.app.handler.HttpErrorHandler;
import org.itzstonlex.recon.http.app.handler.HttpRequestHandler;
import org.itzstonlex.recon.http.app.handler.HttpResponseHandler;
import org.itzstonlex.recon.http.app.util.PathLevel;

import java.net.HttpURLConnection;

public class AuthenticationWebsite {

    public static void main(String[] args) {
        HttpApplication http = new HttpApplication();
        http.setDebugging(true);

        // Add errors handler.
        http.setErrorHandler(new ErrorHandler());

        // Add main context.
        http.addContext(new MainContext());

        // Add attachments from <link>`s
        http.addAttachmentLink("/login.css", PathLevel.CLASSPATH, "/authentication/login.css");
        http.addAttachmentLink("/img/attachment.png", PathLevel.CLASSPATH, "/authentication/img/attachment.png");

        // Bind a http application.
        http.bindLocal(8080);
    }

    // HTTP Errors handler.
    public static class ErrorHandler implements HttpErrorHandler {

        @Override
        public void handle(int errorCode, HttpResponseHandler response, HttpRequestHandler request) {
            if (errorCode == HttpURLConnection.HTTP_NOT_FOUND) {

                response.write(AuthenticationWebsite.class, PathLevel.CLASSPATH, "/authentication/404.html");
                response.sendResponse(HttpURLConnection.HTTP_OK);
            }
        }
    }

    /**
     * HTTP Context /auth path handler.
     *
     * @context     - HTTP main content of current context.
     *
     * @baseDir     - Base and main content directory.
     * @contentPath - Path to main content without base directory.
     */
    @HttpContextPath(context = "/auth", baseDir = "/authentication", contentPath = "/login.html")
    public static class MainContext extends HttpContextHandler {

        @Override
        public void handleExchange(String context, HttpRequestHandler request, HttpResponseHandler response) {
            response.sendResponse(HttpURLConnection.HTTP_OK);
        }
    }

}
```

Done, your own website is built and ready to use!

To visit it, launch the application, open a browser 
and go to `http://localhost:8080/auth` (This is the address you specified in 
the **HttpApplication** bind)

![Auth Screenshot](images/httprecon.app.screenshot.jpg)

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
[GET]:      HttpResponse httpResponse = HTTP_CLIENT.newRequest("SOME-URL"); // no requirement use HttpRequest.Type
[HEAD]:     HttpResponse httpResponse = HTTP_CLIENT.newRequest(HttpRequest.Type.HEAD, "SOME-URL");
[POST]:     HttpResponse httpResponse = HTTP_CLIENT.newRequest(HttpRequest.Type.POST, "SOME-URL");
[PUT]:      HttpResponse httpResponse = HTTP_CLIENT.newRequest(HttpRequest.Type.PUT, "SOME-URL");
[DELETE]:   HttpResponse httpResponse = HTTP_CLIENT.newRequest(HttpRequest.Type.DELETE, "SOME-URL");
[CONNECT]:  HttpResponse httpResponse = HTTP_CLIENT.newRequest(HttpRequest.Type.CONNECT, "SOME-URL");
[OPTIONS]:  HttpResponse httpResponse = HTTP_CLIENT.newRequest(HttpRequest.Type.OPTIONS, "SOME-URL");
[TRACE]:    HttpResponse httpResponse = HTTP_CLIENT.newRequest(HttpRequest.Type.TRACE, "SOME-URL");
[PATCH]:    HttpResponse httpResponse = HTTP_CLIENT.newRequest(HttpRequest.Type.PATCH, "SOME-URL");
```

And you can also execute a custom request with your own parameters:

```java
HTTP_CLIENT.config().setConnectTimeout(3000);
HTTP_CLIENT.config().setReadTimeout(500);

HTTP_CLIENT.config().setHeader("key", "value");

// Request result
HttpRequest request = HTTP_CLIENT.newRequest(...);
```

```java
request.appendProtocolToUrl();
// Method appendProtocolToUrl() is changing url as String
// He`s check ssl certificate, append required protocol-prefix & add url-suffix
```

```java
request.setContent(byte[]);

request.setContent(String);

request.setContent(String, Charset);

request.setContentByFile(File);

request.setContentJson(Object);
```

This module allows you to change the request parameters in 
the original URL. For this, the `HttpParameters` utility is used:

```java
request.modifyUrlParameters(params -> params
            .addParameter("access_token", "jf4$hdsr83f74fhdj29jcmfsdl!9ehl")
            .addParameter("author", "ItzStonlex"));
```

and for end:

```java
CompletableFuture<HttpResponse> responseFuture = request.executeSync();

CompletableFuture<HttpResponse> responseFuture = request.executeAsync();
```

### Example result code:
```java
HttpClient httpClient = new HttpClient();
httpClient.config().setHeader("User-Agent", "HttpRecon");

httpClient.newRequest(HttpRequest.Type.GET, "google.com")
        .appendProtocolToUrl()

        .executeAsync()
        .whenComplete((response, error) -> {

            Throwable inprocessError = response.getInprocessThrowable();

            System.out.println("content-length: " + response.getContentLength());
            System.out.println("status-code: " + response.getStatusCode());

            if (inprocessError != null) {
                inprocessError.printStackTrace();
                return;
            }

            if (error != null) {
                error.printStackTrace();
                return;
            }

            // OK Response handle.
            System.out.println("callback: " + response.getBodyAsString());
        })
        .join();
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