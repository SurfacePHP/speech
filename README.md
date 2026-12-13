# SurfacePHP Speech

Native speech recognition sessions. Install `surfacephp/speech` from a private Composer repository
and rebuild your native app. The package selects the NSH `speech`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\Speech\Speech;

Speech::recognize($then, language: 'en-US');
```

The callback receives a session ID. Read events with next until end. stop requests a final result; abort discards the session. Requires microphone access.

Asynchronous calls return a request ID. `$then` receives the result and a nullable error string.
