## CallbackToken
  A callback can be registered by (member)function onXXX(callback, CallbackToken* token = nullptr). With the returned token we can remove the callback by onXXX(nullptr, token).

- Non-null callback: register a callback and return a token(if not null).
- Null callback + non-null token: can remove the callback of given token.
- Null callback + null token: clear all callbacks.

## enum MediaStatus
Defines the io status of a media stream, Use `flags_added/removed()` to check the change, for example buffering after seek is `Loaded|Prepared|Buffering`, and changes to `Loaded|Prepared|Buffered` when seek completed.

- NoMedia = 0: initial status, not invalid. // what if set an empty url and closed?
- Unloaded = 1: not loaded
- Loading: opening and parsing the media
- Loaded: media is loaded and parsed. player is stopped state. `mediaInfo()` is available now.
- Prepared: all tracks are buffered and ready to decode frames. tracks failed to open decoder are ignored
- Stalled: insufficient buffering or other interruptions (timeout, user interrupt)
- Buffering: when buffering starts
- Buffered: when buffering ends
- End: reached the end of the current media, no more data to read
- Seeking:
- Invalid: failed to load media because of unsupport format or invalid media source
