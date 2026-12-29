# YouTube AI Content Disclosure

A Tampermonkey userscript that makes YouTube’s existing AI disclosures easier to spot.

- Marks disclosed videos in content feeds with a prominent warning and a blurred thumbnail.
- Displays an **AI CONTENT** badge near the watch-page title and a brief warning over the player. A creator’s own YouTube Info Card can take over the in-player Info Card slot.
- Checks YouTube’s disclosure metadata and caches results locally. (It does not scan the video or detect AI independently, instead relying on disclosure via YouTube's own interface; thus, no label does not guarantee no AI was used in the applicable content.)

## Installation:
1) In Tampermonkey, choose **Create a new script**
2) Replace the template script with the contents of [`youtube-ai-content-disclosure.js`](./youtube-ai-content-disclosure.js)
3) Save the script and reload YouTube. 

For updates, replace the installed script with the newest version from this repo.

*This script relies on YouTube’s current page structure, therefore it is not guaranteed to function in perpetuity.*