The Radial Gauge widget showcases a number in a format akin to a spedometer or compass, with tick marks and a progress bar for ease of viewing.

![image](https://github.com/user-attachments/assets/5074543e-1fa6-4022-88ae-01750062fb2d)

## Robot Code
Similarly to a spin box or dial, to display a radial gauge value, you must put a number onto NetworkTables:

```java
SmartDashboard.putNumber("Velocity (m/s)", m_drivetrain.getVelocity());
```

To get a radial gauge, right-click a spin box or dial widget and select "Radial Gauge":

![image](https://github.com/user-attachments/assets/c50859a9-18de-4954-a1a3-e7abb54e4f24)

## Configuration

![image](https://github.com/user-attachments/assets/741e0732-95dc-4ccd-9ed1-731aef336846)

- **Title Font Size**: The font size of the title text.
- **Font Size**: The font size of the displayed value.
- **Number of Ticks**: How many ticks/numbers to show around the gauge.
- **Minimum Value**: The minimum displayed value of the gauge.
- **Maximum Value**: The maximum displayed value of the gauge.
- **Start Angle**: What angle the gauge should have at its minimum value.\*
- **End Angle**: What angle the gauge should have at its maximum value.\*
- **Topic**: What NetworkTables topic to use.

\* 0/360 degrees is north, 270/-90 degrees is west, 90 degrees is east, and 180/-180 degrees is south.

## Common Configurations

### Spedometer
To display the robot's velocity, use a configuration such as the following, replacing the maximum value with your robot's approximate max speed:

![image](https://github.com/user-attachments/assets/d3b761e7-e727-46ba-825f-97e0a20a324c)

### Gyro
To display the robot's heading as a gyro, use a configuration such as the following:

![image](https://github.com/user-attachments/assets/afd4919a-05d7-4bbb-a19e-ed585e03aaa5)

This sets the minimum and maximum values to display as north. Change the number of ticks depending on how much precision you desire.

![image](https://github.com/user-attachments/assets/57d95f91-24ef-4890-ac6c-9a557d34c90a)

Alternatively, you may set the maximum value to 6.28 if displaying the heading in radians, or use -180 and 180 if that's your convention.