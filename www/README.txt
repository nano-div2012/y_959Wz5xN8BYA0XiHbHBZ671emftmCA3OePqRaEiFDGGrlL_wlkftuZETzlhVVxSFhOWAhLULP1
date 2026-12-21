NEXORA MUSIC — WEB2APK PACKAGE

Main entry point: index.html (located at ZIP root).

Import this ZIP into Web2APK and select index.html if prompted.
Enable Internet, JavaScript, and DOM storage/local storage in the generated WebView app.

IMPORTANT:
- This is a static WebView package. The Python ytmusicapi backend is NOT included because Web2APK does not run a Python server inside the generated Android app.
- Audius catalog/streaming features use the online Audius API.
- YouTube Music search requires a separately hosted HTTPS backend implementing the ytmusicapi endpoints; set its URL in the app Settings.
- This ZIP cannot control or repair failures in Web2APK's own GitHub Actions workflow (for example, its ImageMagick installation step).
