QFRCLib is a one-file robot-side library that allows you to interact with the dashboard.

Simply add the [QFRCLib.java](https://github.com/Q-FRC/Dashboard/blob/master/java/QFRCLib.java) file to your robot project.

![TabAndErrors](https://github.com/user-attachments/assets/2d914912-6e14-4b56-b95c-83414503ccea)

## Tab Selection
To switch tabs from the robot code side, use `QFRCLib.setTab(String)`. For example, to have separate tabs for Autonomous and Teleop modes:
```java
// Robot.java

public void autonomousInit() {
    QFRCLib.setTab("Autonomous");
}

public void teleopInit() {
    QFRCLib.setTab("Teleop");
}
```

## Errors
To report errors from the robot, use `QFRCLib.reportError(level, message)`. `level` can be any of: Critical, Warning, Information.

Examples:
```java
QFRCLib.reportError(ErrorLevel.Critical, "Browned out!");
QFRCLib.reportError(ErrorLevel.Warning, "Battery Voltage is low");
QFRCLib.reportError(ErrorLevel.Information, "Robot is ready.");
```

To show these on the dashboard, add the `QFRCDashboard -> Errors` widget:

![image](https://github.com/user-attachments/assets/9d51afc7-a07f-462c-8c29-c0464e646eca)

Then, your errors will show as such:

![image](https://github.com/user-attachments/assets/3957617a-f71d-4acf-9ea4-b63323058621)

By default, a maximum of 5 errors will be shown at a given time, rotated via FIFO. You can configure this with `QFRCLib.setErrorHistoryLength(int)`.

```java
QFRCLib.setErrorHistoryLength(10);
```

![image](https://github.com/user-attachments/assets/c793b030-bdb4-44bc-a42c-7681351ff11f)

## Notifications
See the [Notifications](https://github.com/Q-FRC/Dashboard/wiki/Notifications) page.

## Miscellaneous
You can start the web server used for [Remote Layouts](https://github.com/Q-FRC/Dashboard/wiki/Remote-Layouts) via `startWebServer`:

```java
QFRCLib.startWebServer();
```