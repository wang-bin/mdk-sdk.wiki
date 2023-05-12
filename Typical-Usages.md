# Live Recording Ts
`setProperty("continue_at_end", "1")` +  `setActiveTracks(MediaType::Audio, {})`

# Timeline Preview
```
    player.setActiveTracks(MediaType::Audio, {});
    player.setActiveTracks(MediaType::Subtitle, {});
    player.setProperty("continue_at_end", "1"); // TODO: remove
    player.setBufferRange(0);
```