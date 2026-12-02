# Week 9 Journal: Audio Alert Integration

**Name:** Tarushi  
**Roll Number:** 1024030730

### Goals for the Week
- Add audible notifications for signs of drowsiness and yawning.
- Connect the alert feature with the current detection workflow.

### Progress Made
1. Built an `AlertManager.kt` component to handle alert sounds with Android's `ToneGenerator`.
2. Set up distinct tones for drowsiness and yawning events.
3. Linked the alert calls to the EAR and MAR detection checks.
4. Added a guard so an ongoing condition does not trigger the same alert repeatedly.
5. Ensured audio resources are released during cleanup.

### Challenges
Connecting the new alerts to the existing detection flow took careful coordination. I also had to account for repeated detections and make sure the audio resources were properly managed.

### Result
The monitoring system now provides separate audio notifications for drowsiness and yawning, with repeat alerts controlled while a condition remains active.
