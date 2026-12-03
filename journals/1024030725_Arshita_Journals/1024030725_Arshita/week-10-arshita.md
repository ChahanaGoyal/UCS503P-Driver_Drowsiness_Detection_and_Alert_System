# Week 10 Journal: Monitoring Workflow and Session Review

**Name:** ARSHITA GUPTA  
**Roll Number:** 1024030725

### Weekly Objectives
- Review how live facial measurements are converted into monitoring states.
- Examine how individual detection events are represented in a saved session.

### Project Work Covered
1. Reviewed the relationship between eye aspect ratio (EAR), mouth aspect ratio (MAR), and the displayed driver status.
2. Examined the duration checks used to distinguish sustained eye closure and mouth opening from brief changes in expression.
3. Traced the monitoring sequence from starting the camera to stopping and saving a session.
4. Reviewed the separation of drowsiness and yawning event counts, including how a continuous condition is treated as one event.
5. Examined the session summary, activity timeline, and timestamped alert entries as complementary ways to understand a monitoring session.

### Technical Observations
A low EAR or high MAR reading alone does not immediately indicate an alert. The Android implementation also checks how long the condition persists. Missing face detections reset continuity, so positioning and visibility remain important during a demonstration.

### Challenges and Learning
Interpreting a changing live measurement is different from interpreting an event count. The dashboard needs to distinguish the current state from the number of completed detection events to avoid confusing the user.

### Weekly Outcome
The monitoring workflow and session information were reviewed together, with emphasis on explaining detection decisions and presenting recorded events clearly.

### Next Focus
Review the final Android package and prepare a clear demonstration of the application's working features and limitations.
