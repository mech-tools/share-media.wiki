## Popout Mode

Perfect for supplementary visuals that don't need full attention.

<img width="300" height="256" alt="popout" src="https://github.com/user-attachments/assets/d67aaf31-4f52-48a1-81f8-70db16c00035" />

### Features

- **Resizable Windows**: Players can adjust size and position
- **Multiple Windows**: Can have several open simultaneously
- **Non-Intrusive**: Doesn't block game interface
- **Quick Access**: Easy to minimize or close

### Best Use Cases

- Character portraits during conversations
- Item images for reference
- Background visuals
- Quick visual aids

## Fullscreen Mode

Designed for cinematic moments and dramatic reveals.

<img width="300" height="241" alt="fullscreen" src="https://github.com/user-attachments/assets/8311db0a-0a7d-49d5-8aba-0061cc3dbc15" />

### Features

- **Full Screen Coverage**: Takes over entire player screen
- **Immersive Experience**: Optional UI hiding
- **Player Controls**: Built-in minimize/maximize for players, dismiss for GM
- **Dramatic Impact**: Perfect for important story moments

### Player Controls

- **Dismiss**: Close the fullscreen display (GM only)
- **Minimize**: Hide the fullscreen mode (available to players)
- **Maximize**: Return to fullscreen from minimized state (available to players)

### Best Use Cases

- Dramatic story reveals
- Cinematic cutscenes
- Important artwork showcase
- Atmosphere-building moments

## Chat Mode

A lightweight way to share media directly in the chat.

<img width="341" height="272" alt="chat" src="https://github.com/user-attachments/assets/4af77337-a925-41a6-a761-0208c57a9f4c" />

### Features

- **Seamless Integration**: Appears as a standard Foundry chat message  
- **Inline Media Display**: Media is directly visible inside the chat card
- **Persistent History**: Media remains accessible in chat log
- **Non-Intrusive**: Doesn't interrupt gameplay flow

### Best Use Cases

- Sharing quick visual references  
- Sending clues or small media during play  
- Posting images without breaking immersion

## Scene Mode

Integrates media directly into the game scene.

<img width="300" height="253" alt="scene" src="https://github.com/user-attachments/assets/f3957367-2eb0-4eb6-972b-76511d5a07cf" />

### Features

- **Area-Based**: Uses scene regions/tiles to define display areas
- **Canvas Integration**: Media becomes part of the scene
- **Persistent Display**: Remains until manually cleared
- **Interactive**: Can be controlled via scene layer

> [!CAUTION]
> A scene media is just like any other visual on the scene, if a token doesn't have vision on it, the player won't be able to see it.

### Best Use Cases

- Dynamic backgrounds
- Map overlays
- Location-specific media

> [!TIP]
> You can use this feature by having one Share Media region/tile covering the entire scene to swap the entire scene background on demand.

### Display Options

#### Fit Mode

- Maintains original aspect ratio
- Centers media within area bounds
- May leave empty space if aspect ratios don't match

#### Fill Mode

- Stretches media to fill entire area
- May crop content if aspect ratios differ
- Ensures complete area coverage

### Setting Up Areas

1. **Enable Drawing Tools**: Select the region or tile tool from the toolbar
2. **Draw Area**: Create shapes defining the media area

#### Region specific

1. **Add Behavior**: Right-click the region → Behaviors
2. **Select Type**: Add a "Share Media Region" behavior
3. **Enable Region**: Ensure the behavior is enabled

<img width="479" height="259" alt="image" src="https://github.com/user-attachments/assets/c4086c6a-0cd7-42e8-a7a5-5b0117ab1db4" />

#### Tile specific
1. **Configure tile**: Open Tile configuration window
2. **Enable Share Media**: check the field "Share Media Tile"

<img width="520" height="149" alt="tiles" src="https://github.com/user-attachments/assets/b19ee65f-98e8-4010-b273-dbd0e14d12bc" />

### Scene Layer Controls

- **Toggle Layer**: Enable/disable media controls
- **Media Controls**: Right-click media for options
- **Clear all media**: quick way to clear all media on the current scene
- **HUD Interface**: Access controls only when layer is active

<img width="96" height="418" alt="tools" src="https://github.com/user-attachments/assets/3973ceac-c4fc-4072-8623-7cdece3c4f15" />
