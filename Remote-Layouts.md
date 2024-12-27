QFRCDashboard supports remote layouts stored on robots.

## Adding Layouts
Due to WPILib limitations, QFRCDashboard does not yet support deploying remote layouts. Instead, add the following line to your robot code (requires WPILib 2025 Beta 3):

```java
WebServer.start(5800, Filesystem.getDeployDirectory().getPath());
```

You may alternatively use [QFRCLib](https://github.com/Q-FRC/Dashboard/wiki/QFRCLib):

```java
QFRCLib.startWebServer();
```

Then, place your layout JSON(s) into the deploy directory:

![image](https://github.com/user-attachments/assets/570b8166-5fb6-4475-ac2d-e499d688fd6b)

Note that only layouts placed in the root deploy directory are accessible.

## Accessing Layouts
First, connect to your robot, and then go to File -> Remote Layouts (Ctrl+L). This will open a dialog:

![image](https://github.com/user-attachments/assets/88f379f7-6c5a-47aa-b924-7081871e459e)

Double-click your desired layout (or click once and press OK). This will bring up a dialog to choose what to save it as:

![image](https://github.com/user-attachments/assets/2f0e502b-ac28-4184-b7e4-befff7bae269)

Press Save, and your layout will be opened automatically. Note that any unsaved changes to your current layout will be discarded.