## Frequently Asked Questions

### General Usage

**Q: Why don't I see the sharing overlay when hovering over media?**
A: Only Game Masters can share media. Ensure you're logged in as a GM and the media is in a supported location (journals, character sheets, item sheets).

**Q: Can players share media with each other?**
A: No, only Game Masters have permission to share media. This is intentional to maintain game flow control.

**Q: What media formats are supported?**
A: Share Media supports any image or video format that FoundryVTT can display natively.

**Q: Why can't I share media from certain sheets?**
A: Share Media only works in text editor areas (ProseMirror editors) within journal entries, character sheets, and item sheets. It doesn't detect media in headers, tabs, settings, compendiums, or other interface elements. Additionally, some game systems that use non-standard FoundryVTT elements may not be compatible with media detection.

### Scene Sharing

**Q: I don't see any regions/tiles when trying to share to scene**
A: You need to create at least one region with the "Share Media Region" behavior type or at least one tile with Share Media Enabled. Ensure the region is enabled and has at least one shape drawn.

**Q: How do I create regions/tiles for scene sharing?**
A: Use the layer drawing tools, draw your desired area, then right-click and configure to add the "Share Media Region" behavior type.

**Q: Can I have multiple regions on one scene?**
A: Yes! You can create multiple regions and choose which one to use when sharing. The selector will show all available regions.

### Media History

**Q: Why don't I see media history in the sidebar?**
A: Check that the sidebar is enabled in module settings and that tracking is enabled for the sharing methods you're using.

**Q: Can players see the media history?**
A: By default, yes. You can restrict it to GMs only in the Media Sidebar Settings.

**Q: How do I clear media history?**
A: Use the "Clear history" button in the media sidebar. This permanently deletes all tracked media.
