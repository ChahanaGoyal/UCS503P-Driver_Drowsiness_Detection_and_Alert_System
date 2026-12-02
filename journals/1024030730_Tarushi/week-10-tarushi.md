# Week 10 Journal: Testing and Refining Audio Alerts

**Name:** Tarushi  
**Roll Number:** 1024030730

### Goals for the Week
- Check that the drowsiness and yawning alerts work as expected.
- Refine when alerts play and how audio resources are handled.

### Progress Made
1. Tried the separate warning tones assigned to drowsiness and yawning.
2. Confirmed that each tone plays when its matching condition is detected.
3. Checked that a continuing detection does not cause the warning to play over and over.
4. Confirmed that the alert feature works with the system's existing detection status.
5. Made sure audio resources are cleaned up when the activity is closed.

### Challenges
It took attention to avoid repeated warnings when a condition stayed active. The alerts also needed to fit into the existing detection flow and release their resources correctly.

### Result
Testing confirmed that the alert mechanism provides distinct warning tones for drowsiness and yawning, with repeat behavior and cleanup handled.
