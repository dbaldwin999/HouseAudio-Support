# House Audio

House Audio controls an installed eight-room Triad audio system from an iPhone or iPad. Room controls appear on a fixed floor plan. The Sonos panel shows the current track and the playback controls available for that source.

## Requirements

- An iPhone or iPad running iOS or iPadOS 17 or later.
- A Triad AMS8 audio matrix connected to the home network, with its amplifier and speakers already installed. The tested installation uses a Triad PAMP8-100 amplifier.
- A Sonos Connect on the same network, with its analogue audio output connected to **Audio Input 3** on the AMS8.
- Local Network permission for House Audio.

This version uses a fixed floor plan and eight room positions for the intended household installation. It does not create a new floor plan or set up the audio equipment.

## Connect

1. Connect the iPhone or iPad to the same home network as the audio equipment.
2. Open House Audio and allow Local Network access.
3. If needed, open **Settings** using the gear button and enter the local addresses of the Triad matrix and Sonos Connect. Save the settings.
4. Tap **Refresh** to read the equipment's current state.

The app connects directly to the equipment. A Windows computer or web server is not required.

## Use

- Use a room's power button to turn its audio on or off and its slider to adjust volume.
- **All rooms** sets all eight room volumes to the selected level. Rooms that are off stay off, and mute settings stay unchanged.
- Select music and its Sonos destination in the music service's app or the Sonos app. House Audio then controls the current Sonos playback.
- Play, pause, stop, previous and next are available when the current Sonos source supports them. Some sources do not allow skipping; some live sources offer stop instead of pause.
- If the selected Connect is in a Sonos group, playback commands apply to that group's coordinator. House Audio does not change the group membership.
- Closing House Audio does not stop music. Reopening it reads the current equipment state.

## Troubleshooting

**Offline or unavailable:** Check that the equipment is powered on, the device is on the home network, and Local Network permission is enabled for House Audio in iOS Settings. Check the equipment addresses in the app, then refresh.

**A playback button is unavailable:** Confirm that Sonos is reachable and a source is selected. House Audio enables only the actions Sonos reports as available for that source.

**A volume change is not confirmed:** Refresh before trying again. If an All rooms change was interrupted, some room volumes may already have changed.

## Support

[Open a support issue](https://github.com/dbaldwin999/HouseAudio-Support/issues) with your iPhone or iPad model, iOS or iPadOS version, app version, the control you used, and the message shown. Please do not post account credentials, private addresses, device serial numbers, or photographs of your home.

[Privacy policy](PRIVACY.md)

House Audio is an independent app. Sonos, Spotify, Deezer and Triad are names of their respective products and services.
