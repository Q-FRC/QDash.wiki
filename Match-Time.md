The match time widget displays a time in minutes & seconds in large font.

![image](https://github.com/user-attachments/assets/6eeca3e3-bbb8-4cd4-9f77-ade404d37dc9)

## Robot Code
To display the match time, send the match time value to NetworkTables:

```java
SmartDashboard.putNumber("Match Time", DriverStation.getMatchTime());
```

Note that using an integer will not work.

To get a match time, right-click a spin box, dial, gauge, progress bar, or number display widget and select "Match Time":

![image](https://github.com/user-attachments/assets/5d640126-4042-4413-acbd-d36cae311253)

## Configuration

![image](https://github.com/user-attachments/assets/09cedf8e-cef6-4e59-9de3-b1a5f252d42e)

- **Title Font Size**: The font size of the title text.
- **Max Font Size**: The maximum font size of the displayed value. The widget will make the font as large as possible without exceeding this size or clipping the widget.
- **Warning Color**: What color to change the text to when the match time is under 30 seconds (endgame).
- **Topic**: What NetworkTables topic to use.