# Spider Lily

Spider Lily is a creative-coding project that lets a viewer control a 3D flower with their hands. One hand controls growth. The other controls how far the flowers open.

[Open Spider Lily](https://spider-lily.kaysan-marinez.chatgpt.site/). The flower starts in an automatic animation mode. Enable your camera and press **D** to switch to hand control.

## Implementation

- MediaPipe Hand Landmarker measures the distance between thumb and index finger on each hand.
- The browser version generates the plant, petals, and stamens in Three.js. A staged anime.js timeline turns the tracked distance into a bloom that can play forward or backward.
- The project also includes a TouchDesigner scene. The browser’s debug mode runs the animation without camera access.

[Back to the portfolio](../README.md)
