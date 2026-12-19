# Feature Compatibility Complete List
### Current version: v0.2.3

> [!NOTE]
> Starting from v0.2.3, XMPlayer equips [CHAI Retrofit](https://github.com/Songo-Player/chai_retrofit), a unified system interface across multiple handheld CFWs. Please refer to CHAI's own repository for more information.

| Feature | muOS App (.muxapp) | muOS PortMaster | Knulli PortMaster | Rocknix PortMaster | EmuELEC PortMaster | dArkOS PortMaster |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Background Play on Clamshell Lid-Close | ✅ | ✅ | ✅ | ✅ | ❎ | ❎ |
| Volume & Brightness Tracking | ✅ | ✅ | ✅ | ✅ | ❎ | ❓ |
| Battery Level Display | ✅ | ✅ | ✅ | ✅ | ❎ | ❓ |
| Power-Saving Display Sleep | ✅ | ✅ | ✅ | ✅ | ❎ | ❓ |
| Video Playback | ✅ | ✅ | ✅ | ✅ | ✅ | ⚠️ ffplay only |
| Music Playback | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Photo Viewing | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

✅: Implemented, ⚠️: Partially implemented with issues ❎: Not necessary to implement, ❌: Not implemented yet,❓: Should work, but untested

### About dArkOS Compatibility

- **FFplay Video Playback**: XMPlayer's own `ffplay` core is known to have audio issues on dArkOS. Some users have reported no audio playing in video. This issue is being investigated.

### What about other CFWs? (NextUI, SpruceOS, BananaOS, ...)

- Core media functionality (video + music + photo) should work.
- Currently, other CFWs remain untested. Support is limited to what PortMaster and CHAI offer for them. Please refer to their documentations for more information.

### Something not working?

- Feel free to open an issue [here](https://github.com/atalaygrgn/XMPlayer/issues). Please include the problem, but also which CFW and XMPlayer build you're using.