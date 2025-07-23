## Automatic Media Detection

Share Media automatically detects shareable content in specific locations:

### Supported Applications

- **Journal Entries**: Images and videos in journal pages
- **Character Sheets**: Media in text editor content (ProseMirror editors) - supports both Application V1 and V2 sheets
- **Item Sheets**: Media in text editor content (ProseMirror editors) - supports both Application V1 and V2 sheets
- **Actors Directory**: Right-click on an Actor in the left sidebar to display a context menu with a Share Media option.
- **Tokens on the scene**: Right-click on a Token then click the Share Media icon to share the token media — right-click to share the actor media
- **Items Directory**: Right-click on an Item in the left sidebar to display a context menu with a Share Media option.


### Detection Behavior

- **Hover Activation**: Simply hover over any image or video
- **Ready State Check**: Only fully loaded media can be shared
- **Text Editor Focus**: Works specifically in ProseMirror text editors (rich text content areas)
- **Context Awareness**: Detection works within content areas, not headers, tabs, or control elements

## Sharing Overlay Interface

The overlay provides instant access to all sharing options:

### Action Buttons

- **Popout**: Opens media in a popout window
- **Popout → Specific users**: Choose recipients for popout sharing
- **Fullscreen**: Displays media in fullscreen mode
- **Fullscreen → Specific users**: Choose recipients for fullscreen sharing
- **Scene**: Embeds media directly on the current scene (fit mode)
- **Scene → Fill**: Embeds media filling the entire region

<img width="155" height="174" alt="overlay2" src="https://github.com/user-attachments/assets/c7e59d3d-cd09-4ba2-9e9f-3d4752174cc6" />

### Settings Menu

Configure media behavior before sharing:

- **Darkness**: Apply darkness based on scene lighting (popout and fullscreen only).
> [!IMPORTANT]
> The shared media is tied to the scene’s darkness at the time of sharing and will update with darkness changes — but only as long as it's the same scene.
- **Immersive**: Hide UI controls (fullscreen only)
- **Loop**: Repeat video playback
- **Mute**: Disable audio

> [!TIP]
> **Note**: Share Media stores media configuration. Once you've changed the settings for a media, it stays that way until you change them.

<img width="220" height="149" alt="settings" src="https://github.com/user-attachments/assets/12830791-d0a3-4570-a384-21371858d70c" />

## Three Sharing Modes

### Popout Mode

Creates popout windows for players:

- **Non-blocking**: Players can move/resize windows
- **Darkness Support**: Applies darkness based on the scene lighting if enabled
- **Flexible Viewing**: Players control their experience

### Fullscreen Mode

Displays media covering the entire screen:

- **Cinematic Experience**: Full immersion for dramatic moments
- **Immersive Option**: Hides all UI elements if enabled
- **Player Controls**: Players can minimize/maximize, GM can dismiss
- **Darkness Support**: Applies darkness based on the scene lighting if enabled

### Scene Mode

Embeds media directly on the scene canvas:

- **Region-Based**: Uses scene regions to define display areas
- **Display Options**:
  - **Fit**: Maintain aspect ratio within the region
  - **Fill**: Stretch to fill the entire region
- **Canvas Integration**: Media becomes part of the scene
- **Persistent**: Remains visible until manually cleared

> [!NOTE]
> Scene sharing requires regions with "Share Media Region" behavior. See [Setting Up Regions](03‐Sharing-Modes#setting-up-regions) for configuration instructions.
