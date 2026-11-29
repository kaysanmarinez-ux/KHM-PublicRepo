# HandWave

HandWave is a macOS app that turns hand movements into pointer, click, and scroll controls. It processes camera frames on the Mac and shows hand landmarks in the preview.

## Try HandWave

[Open the browser preview](https://handwave-preview.kaysan-marinez.chatgpt.site/). Choose **Enable camera**, hold a fist for three seconds to start, point at a target, then pinch and release. Camera frames are processed in your browser. Choose **Try sample controls** to practice with a mouse or keyboard.

The preview runs the practice surface inside the page. The native macOS app also controls the desktop pointer and supports scrolling.

## Implementation

- AVFoundation provides camera frames. Apple Vision detects the hand and its landmarks.
- A gesture classifier and state machine turn landmark motion into intentional actions. Smoothing reduces pointer jitter.
- The SwiftUI app includes calibration, gesture practice, and an acceptance bench for testing controls. It starts paused and provides a keyboard shortcut to pause input.

I rebuilt the native Mac app and verified that it opened in its paused state. The Swift test suite passed 142 tests covering gesture classification, calibration, and control behavior.

[Back to the portfolio](../README.md)
