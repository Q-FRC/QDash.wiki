The number display displays a number in a large font without any editing ability.

![image](https://github.com/user-attachments/assets/6bb0efc7-dc1a-41a5-8437-a8a3f275db97)

## Robot Code
To display a large number, send any number value to NetworkTables:

```java
SmartDashboard.putNumber("Match Time", DriverStation.getMatchTime());
```

To get a number display, right-click a spin box, dial, gauge, or progress bar widget and select "Number Display":

![image](https://github.com/user-attachments/assets/5f9f67e7-39f8-4b5c-9e6a-760ad0aa5b20)

## Configuration

![image](https://github.com/user-attachments/assets/5b4a021d-df64-4c87-b272-63c8e6ad2e35)

- **Title Font Size**: The font size of the title text.
- **Max Font Size**: The maximum font size of the displayed value. The widget will make the font as large as possible without exceeding this size or clipping the widget.
- **Number of Decimals**: How many decimals to show on the number. Note that if using an Integer (using `NetworkTableEntry`), this option is unavailable.
- **Topic**: What NetworkTables topic to use.