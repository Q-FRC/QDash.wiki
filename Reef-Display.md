The reef display depicts a level of the reef.

![image](https://github.com/user-attachments/assets/740209dd-84a2-4f5c-aae4-2e24239f8b58)

## Robot Code

To show the reef on the dashboard, you must send a boolean array to NetworkTables, e.g.:

```java
// Reef tracking is up to you!
boolean[] m_reefStatus = ...;
SmartDashboard.putBooleanArray("Reef", m_reefStatus);
```

This will put the reef object under `/SmartDashboard/Reef`. Drag that widget onto your tab to show the reef.

![image](https://github.com/user-attachments/assets/0bc865a1-dac2-4e67-a3f8-94e14df1ca95)

The reef is displayed as in the driver perspective; that is, index 0 is section "A", or the closest section to your left, and the rest go counterclockwise.

## Configuration
![image](https://github.com/user-attachments/assets/74ddbc10-146d-408f-bc8d-0c4812657cfb)

- **Title Font Size**: The font size of the title text.
- **Topic**: What NetworkTables topic to use.