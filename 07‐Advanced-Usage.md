## Developer API

### share(src, settings = {})

```javascript
/**
 * Spawn a media sharing window allowing the user to share a media with the selected configuration.
 * @param {string}  src                     Source URL of the media to share.
 * @param {Object}  [settings]              Default settings to apply to the application form.
 * @param {string}  [settings.mode]         Default sharing mode (options are: "popout", "fullscreen", "chat", "scene").
 * @param {string}  [settings.optionName]   Default option name associated to the default mode.
 * @param {string}  [settings.optionValue]  Default option value associated to the default mode.
 * @param {string}  [settings.targetArea]   Default region or tile uuid to display to ("scene" mode only).
 * @param {boolean} [settings.caption]      Default caption option ("popout" and "fullscreen" modes only).
 * @param {boolean} [settings.darkness]     Default darkness option ("popout" and "fullscreen" modes only).
 * @param {boolean} [settings.immersive]    Default immersive option ("fullscreen" mode only).
 * @param {boolean} [settings.controls]     Default controls option ("fullscreen" mode only).
 * @param {boolean} [settings.loop]         Default video loop option (video only).
 * @param {boolean} [settings.mute]         Default video mute option (video only).
 * @returns {Promise<ShareSelector> | void}
 */
await game.modules.shareMedia.api.share(src, (settings = {}));
```

```javascript
// Share a simple image
await game.modules.shareMedia.api.share("https://foundry.vtt/image.jpg");

// Share with popout mode to all users
await game.modules.shareMedia.api.share("https://foundry.vtt/video.mp4", {
  mode: "popout",
  optionName: "users",
  optionValue: "all",
});

// Share in fullscreen mode with darkness and immersive settings to selected users
await game.modules.shareMedia.api.share("https://foundry.vtt/image.jpg", {
  mode: "fullscreen",
  optionName: "users",
  optionValue: "selection",
  darkness: true,
  immersive: false,
});

// Share with chat mode to all users
await game.modules.shareMedia.api.share("https://foundry.vtt/video.mp4", {
  mode: "chat",
  optionName: "users",
  optionValue: "all",
});

// Share to scene with display "fit" settings
await game.modules.shareMedia.api.share("https://foundry.vtt/background.jpg", {
  mode: "scene",
  optionName: "display",
  optionValue: "fit",
});

// Share a video in fullscreen mode with loop and mute settings
await game.modules.shareMedia.api.share("https://foundry.vtt/video.mp4", {
  mode: "fullscreen",
  optionName: "users",
  optionValue: "all",
  loop: true,
  mute: true,
});
```

### popoutToAllUsers(options)

```javascript
/**
 * Share a media to all active users in a popout window.
 * @param {Object}  options             Options which may changed how the media is shared.
 * @param {string}  options.src         Source URL of the media to share.
 * @param {string}  [options.caption]   Caption to display.
 * @param {boolean} [options.darkness]  Should darkness be applied.
 * @param {boolean} [options.loop]      Should the video be looped (video only)
 * @param {boolean} [options.mute]      should the video be muted (video only)
 * @returns {Promise<boolean> | void}
 */
await game.modules.shareMedia.api.popoutToAllUsers(options);
```

```javascript
// Share an image with popout mode to all users
await game.modules.shareMedia.api.popoutToAllUsers({
  src: "https://foundry.vtt/image.jpg",
});

// Share a muted video with caption and darkness to all users
await game.modules.shareMedia.api.popoutToAllUsers({
  src: "https://foundry.vtt/video.mp4",
  caption: "Epic battle scene",
  darkness: true,
  mute: true,
});
```

### popoutToSomeUsers(options)

```javascript
/**
 * Share a media to a selection of active users in a popout window.
 * @param {Object}  options             Options which may changed how the media is shared.
 * @param {string}  options.src         Source URL of the media to share.
 * @param {string}  [options.caption]   Caption to display.
 * @param {boolean} [options.darkness]  Should darkness be applied.
 * @param {boolean} [options.loop]      Should the video be looped (video only)
 * @param {boolean} [options.mute]      should the video be muted (video only)
 * @returns {Promise<boolean> | void}
 */
await game.modules.shareMedia.api.popoutToSomeUsers(options);
```

```javascript
// Share an image with popout mode to selected users
await game.modules.shareMedia.api.popoutToSomeUsers({
  src: "https://foundry.vtt/image.jpg",
});

// Share a looping video with caption and darkness to selected users
await game.modules.shareMedia.api.popoutToSomeUsers({
  src: "https://foundry.vtt/video.mp4",
  caption: "Secret scene for players",
  darkness: true,
  loop: true,
});
```

### fullscreenToAllUsers(options)

```javascript
/**
 * Share a media to all active users in fullscreen.
 * @param {Object}  options              Options which may changed how the media is shared.
 * @param {string}  options.src          Source URL of the media to share.
 * @param {string}  [options.caption]    Caption to display.
 * @param {boolean} [options.immersive]  Should immersive mode be applied.
 * @param {boolean} [options.controls]   Should player controls be displayed.
 * @param {boolean} [options.darkness]   Should darkness be applied.
 * @param {boolean} [options.loop]       Should the video be looped (video only)
 * @param {boolean} [options.mute]       should the video be muted (video only)
 * @returns {Promise<boolean> | void}
 */
await game.modules.shareMedia.api.fullscreenToAllUsers(options);
```

```javascript
// Share an image with fullscreen mode to all users
await game.modules.shareMedia.api.fullscreenToAllUsers({
  src: "https://foundry.vtt/image.jpg",
});

// Share a video with caption, immersive mode and darkness
await game.modules.shareMedia.api.fullscreenToAllUsers({
  src: "https://foundry.vtt/video.mp4",
  caption: "Dramatic reveal",
  immersive: true,
  darkness: true,
});
```

### fullscreenToSomeUsers(options)

```javascript
/**
 * Share a media to a selection of active users in fullscreen.
 * @param {Object}  options              Options which may changed how the media is shared.
 * @param {string}  options.src          Source URL of the media to share.
 * @param {string}  [options.caption]    Caption to display.
 * @param {boolean} [options.immersive]  Should immersive mode be applied.
 * @param {boolean} [options.controls]   Should player controls be displayed.
 * @param {boolean} [options.darkness]   Should darkness be applied.
 * @param {boolean} [options.loop]       Should the video be looped (video only)
 * @param {boolean} [options.mute]       should the video be muted (video only)
 * @returns {Promise<boolean> | void}
 */
await game.modules.shareMedia.api.fullscreenToSomeUsers(options);
```

```javascript
// Share an image with fullscreen mode to selected users
await game.modules.shareMedia.api.fullscreenToSomeUsers({
  src: "https://foundry.vtt/image.jpg",
});

// Share a looping, muted video with darkness and caption for selected users
await game.modules.shareMedia.api.fullscreenToSomeUsers({
  src: "https://foundry.vtt/video.mp4",
  caption: "Private cutscene",
  darkness: true,
  loop: true,
  mute: true,
});
```

### chatToAllUsers(options)

```javascript
/**
 * Share a media to all active users in the chat.
 * @param {Object}  options         Options which may changed how the media is shared.
 * @param {string}  options.src     Source URL of the media to share.
 * @param {boolean} [options.loop]  Should the video be looped (video only)
 * @param {boolean} [options.mute]  should the video be muted (video only)
 * @returns {Promise<boolean> | void}
 */
await game.modules.shareMedia.api.chatToAllUsers(options);
```

```javascript
// Share an image with chat mode to all users
await game.modules.shareMedia.api.chatToAllUsers({
  src: "https://foundry.vtt/image.jpg",
});
```

### chatToSomeUsers(options)

```javascript
/**
 * Share a media to a selection of active users in the chat.
 * @param {Object}  options         Options which may changed how the media is shared.
 * @param {string}  options.src     Source URL of the media to share.
 * @param {boolean} [options.loop]  Should the video be looped (video only)
 * @param {boolean} [options.mute]  should the video be muted (video only)
 * @returns {Promise<boolean> | void}
 */
await game.modules.shareMedia.api.chatToSomeUsers(options)
```

```javascript
// Share an image with chat mode to selected users
await game.modules.shareMedia.api.chatToSomeUsers({
  src: "https://foundry.vtt/image.jpg",
});
```


### sceneFit(options)

```javascript
/**
 * Share a media to the scene with "fit" mode.
 * @param {Object}  options               Options which may changed how the media is shared.
 * @param {string}  options.src           Source URL of the media to share.
 * @param {string}  [options.targetArea]  Region or tile uuid to display to.
 * @param {boolean} [options.loop]        Should the video be looped (video only)
 * @param {boolean} [options.mute]        should the video be muted (video only)
 * @returns {Promise<boolean> | void}
 */
await game.modules.shareMedia.api.sceneFit(options);
```

```javascript
// Share an image to scene with "fit" mode
await game.modules.shareMedia.api.sceneFit({
  src: "https://foundry.vtt/background.jpg",
});

// Share a looping video to a specific region in "fit" mode
await game.modules.shareMedia.api.sceneFit({
  src: "https://foundry.vtt/video.mp4",
  targetArea: "region-id-123",
  loop: true,
});
```

### sceneFill(options)

```javascript
/**
 * Share a media to the scene with "fill" mode.
 * @param {Object}  options               Options which may changed how the media is shared.
 * @param {string}  options.src           Source URL of the media to share.
 * @param {string}  [options.targetArea]  Region or tile uuid to display to.
 * @param {boolean} [options.loop]        Should the video be looped (video only)
 * @param {boolean} [options.mute]        should the video be muted (video only)
 * @returns {Promise<boolean> | void}
 */
await game.modules.shareMedia.api.sceneFill(options);
```

```javascript
// Share an image to scene with "fill" mode
await game.modules.shareMedia.api.sceneFill({
  src: "https://foundry.vtt/background.jpg",
});

// Share a muted video to scene with "fill" mode
await game.modules.shareMedia.api.sceneFill({
  src: "https://foundry.vtt/video.mp4",
  mute: true,
});
```

## Custom Hooks

Share Media fires hooks for integration with other modules.

### Available Hooks

#### shareMedia.init

Called during module initialization:

```javascript
Hooks.on("shareMedia.init", (config) => {
  // Config can be modified before setup
});
```

#### shareMedia.ready

Called when the module is fully ready:

```javascript
Hooks.on("shareMedia.ready", (module) => {
  // Module is ready for use
});
```

#### shareMedia.activateOverlay

Called when the sharing overlay appears:

```javascript
Hooks.on("shareMedia.activateOverlay", (overlay, element, application, context) => {
  // Overlay activated on the element
});
```

#### shareMedia.deactivateOverlay

Called when the sharing overlay disappears:

```javascript
Hooks.on("shareMedia.deactivateOverlay", (overlay) => {
  // Overlay deactivated
});
```

#### shareMedia.executePipeline

Called when the sharing pipeline is executed:

```javascript
Hooks.on("share-media.executePipeline", (pipeline, options) => {
  // Pipeline execution completed
});
```

#### shareMedia.renderPopout

Called when a popout layer is rendered:

```javascript
Hooks.on("shareMedia.renderPopout", (layer, mediaElement, context) => {
  // Popout layer rendered
});
```

#### shareMedia.renderFullscreen

Called when a fullscreen layer is rendered:

```javascript
Hooks.on("shareMedia.renderFullscreen", (layer, mediaElement, context) => {
  // Fullscreen layer rendered
});
```

#### shareMedia.renderSceneSprite

Called when a scene sprite is created:

```javascript
Hooks.on("shareMedia.renderSceneSprite", (sprite, region) => {
  // Scene sprite created and added to the canvas
});
```

#### shareMedia.deleteSceneSprite

Called when a scene sprite is deleted:

```javascript
Hooks.on("shareMedia.deleteSceneSprite", (region) => {
  // Scene sprite deleted from the region
});
```

#### shareMedia.storeMedia

Called when media is stored in the sidebar history:

```javascript
Hooks.on("shareMedia.storeMedia", (media, collection) => {
  // Media stored in the history
});
```

#### shareMedia.deleteMedia

Called when a specific media is deleted from the history:

```javascript
Hooks.on("shareMedia.deleteMedia", (id, collection) => {
  // Specific media deleted from the history
});
```

#### shareMedia.deleteHistory

Called when the entire media history is cleared:

```javascript
Hooks.on("shareMedia.deleteHistory", () => {
  // All media history cleared
});
```
