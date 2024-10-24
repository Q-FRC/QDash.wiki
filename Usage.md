When first opening QFRCDashboard, you will be greeted by a blank screen and a few buttons.

![image](https://github.com/user-attachments/assets/a56983b0-3cf6-4c2f-bd61-7c78e82c3f18)

To get started, connect to your robot WiFi. If you're running the Driver Station, QFRCDashboard should automatically connect to the robot. Otherwise, go to Settings -> Server Settings... (Shortcut: Ctrl+E). Input your roboRIO IP, or team number:

![image](https://github.com/user-attachments/assets/f53350b1-aa12-4916-9e18-2044e8cf1bb6)

Then hit OK. You should now be connected.

Table of Contents:
- [Tabs](#tabs)
- [Widgets](#widgets)
- [File Management](#file)
- [Theming](#themes)

<a name="tabs"/>

## Tabs
Begin by creating a new tab: Tab -> New Tab, or Ctrl+T. Enter your desired name and press OK.

![image](https://github.com/user-attachments/assets/8a7cf85b-a409-4b3a-ba01-38a88d104b84)

Tabs are, by default, 3 rows by 5 columns. You can change this via Tab -> Tab Size (Ctrl+R).

![image](https://github.com/user-attachments/assets/d4656d7e-4936-4d91-8a5a-dda2e8aa54dd)

You can rename the tab via Tab -> Rename Tab (Ctrl+N).

![image](https://github.com/user-attachments/assets/a78cf4ce-462b-4968-84bb-4056f61c0109)

Finally, you can close the tab via Tab -> Close Tab or Ctrl+W.

![image](https://github.com/user-attachments/assets/9f951520-e6a2-48a6-8cd3-be6c26c73a70)

<a name="widgets"/>

## Widgets
Click the arrows at the top left to open the widget menu.

![image](https://github.com/user-attachments/assets/6254255e-e317-4901-a794-a175ca3b8655)

From here, you can expand the tree to find all of your SmartDashboard and other widgets.

![image](https://github.com/user-attachments/assets/0974bac3-849e-4ffa-b7c0-d44ec0bcd837)

To add the widget to your tab, click the desired topic and drag it onto the page. Release the mouse button to put it at the currently hovered spot.

![NewWidget](https://github.com/user-attachments/assets/1a504474-cdcf-4b97-b836-3d263fbe5258)

### Widget Management
Once added, you can move around and resize the widget with the mouse.

![DragNDrop](https://github.com/user-attachments/assets/d9ddd210-3965-4932-8f07-98200c2fadd0)

You can double-click on the bold title text to change it.

Right-click on the widget to access additional options:
- Delete, to remove the widget
- Copy, to copy the widget
- Configure, to configure the widget
- Switch Widget, to change the widget's type (if applicable)

![image](https://github.com/user-attachments/assets/5224ca19-3212-4824-9407-1cb71700bb9f)

#### Copy & Paste
After copying a widget, use Widget -> Paste or Ctrl+V to paste the widget in the same or a different tab. All changes made to the widget will be transferred over.

![CopyPaste](https://github.com/user-attachments/assets/d7ebf542-51fb-4a8b-b08e-26667490d267)

#### Configuring Widgets
Press the configure button on the right-click menu to access additional configuration options for the widget. These will vary depending on the type of widget, but are, for the most part, self-explanatory.

![image](https://github.com/user-attachments/assets/10306a7b-5db6-4f4a-8dcc-79f37e6a8005 =250x)

#### Switch Widgets
Some widgets offer the option to switch to a different display method; any common configurations will be copied, but other changes will be discarded.

<a name="file"/>

## File Management
You can save your tabs at any time via File -> Save (Ctrl+S) or File -> Save As (Ctrl+Shift+S). If no filename has been specified or if Save As was selected, you will be prompted to change the location and filename of your file.

To open a file, use File -> Open (Ctrl+O). Opening or saving a file will add it to the Recent Files list, where you can choose to open any recent files.

![image](https://github.com/user-attachments/assets/7dd8efc1-7d02-407e-9498-f36d6f9b9033)

Additionally, it's recommended that you configure the dashboard to open the most recently opened file at launch. This can be done via the Settings menu:

![image](https://github.com/user-attachments/assets/e7e77c60-b288-497a-80b8-713e7548074c)

<a name="themes"/>

## Theming
You can change the theme and accent of the dashboard via the Settings menu.

### Theme
Theme options are: light, dark, midnight.

![image](https://github.com/user-attachments/assets/fead8f46-fad1-49e5-af3f-b7d60aa43197)

Light:

![image](https://github.com/user-attachments/assets/a89fc17e-4eb4-439e-9b8e-e3dd7b49e312)

Dark:

![image](https://github.com/user-attachments/assets/01199784-52f0-43bb-93e3-20be6ba9a2aa)

Midnight:

![image](https://github.com/user-attachments/assets/45d243a9-09a9-4e8d-b162-0f6155cc8ad1)

### Accent
Accent options are: red, blue, purple.

![image](https://github.com/user-attachments/assets/04a1e00e-bfc1-4631-810f-a479c1d960bf)

Red:

![image](https://github.com/user-attachments/assets/1d40ade4-2323-45cc-8944-2ee8185b685a)

Blue:

![image](https://github.com/user-attachments/assets/c7540474-609d-4ce2-a4b3-58b6b83c2b89)

Purple:

![image](https://github.com/user-attachments/assets/531592eb-fe53-4dc6-a86f-a56bc219c02b)

Changes to these settings are permanent and persist through closing.