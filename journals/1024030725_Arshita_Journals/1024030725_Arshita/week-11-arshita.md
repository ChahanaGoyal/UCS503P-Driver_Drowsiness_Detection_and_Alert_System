# Week 11 Journal: Android Deployment and Demonstration Readiness

**Name:** ARSHITA GUPTA  
**Roll Number:** 1024030725

### Weekly Objectives
- Bring the project into an installable form for a physical Android device.
- Organize the final demonstration around observable application behaviour.

### Project Work Covered
1. Reviewed the final application structure, including the camera input, MediaPipe landmark processing, EAR/MAR calculations, and alert handling.
2. Reviewed the DriveAware interface, which brings camera monitoring, awareness signals, session statistics, and history into a consistent dark theme.
3. Followed the Android build and packaging process, including SDK setup and verification of the Gradle distribution checksum.
4. Documented APK installation as a practical alternative when USB debugging is unavailable.
5. Organized a demonstration sequence: launch the app, grant camera access, start monitoring, demonstrate eye closure and mouth opening, and inspect the resulting session information.

### Deployment Result
The project produced a debug APK successfully. Installation on the team's Android tablet was completed, and camera access and live detection were confirmed. Session persistence and individual alert behaviours should be checked separately before the presentation.

### Challenges and Learning
Preparing an Android demonstration involves both application code and the development environment. SDK downloads, build configuration, device connections, and camera permissions can affect readiness even when the source code is available.

### Final Reflection
The project combines a pretrained facial-landmark model with geometric measurements and duration-based rules. The working demonstration establishes functionality; it does not establish accuracy, recall, or F1 scores without a separate labelled evaluation.

### Remaining Checks
- Confirm audible warnings at the tablet's current alarm volume.
- Reopen the app and verify that saved sessions remain available.
- Keep the APK and a short demonstration recording as presentation backups.
