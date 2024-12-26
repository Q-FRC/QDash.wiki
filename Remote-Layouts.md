QFRCDashboard supports remote layouts stored on robots.

## Adding Layouts
Due to WPILib limitations, QFRCDashboard does not yet support deploying remote layouts. Instead, add the following line to your robot code (requires WPILib 2025 Beta 3):

```
WebServer.start(5800, Filesystem.getDeployDirectory().getPath());