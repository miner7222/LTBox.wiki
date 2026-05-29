# Connecting a Device

Most tasks in LTBox only work while a device is connected. This page shows how to set up the drivers and connect your tablet.

## Install the Qualcomm USB drivers (Windows)

If LTBox shows that the required drivers are missing, you will see the **"Qualcomm USB drivers are missing"** banner on the dashboard.

![driver](https://github.com/user-attachments/assets/441cdea0-3301-4773-b73b-77ba210791fd)

1. Close LTBox, then run it again **as Administrator**.
2. Click the **Download & Install** button.
3. LTBox downloads and installs the drivers from the official [qualcomm/qcom-usb-kernel-drivers](https://github.com/qualcomm/qcom-usb-kernel-drivers) release.
4. When the log says the install finished, **reboot your PC once**. This is recommended.

## Connect the device

1. On the tablet, open **Developer options** and turn on **USB debugging**.
2. Connect the tablet to your PC and start LTBox.
3. When the **Allow USB debugging** pop-up appears on the tablet, tap **Allow**.

![adb](https://github.com/user-attachments/assets/d7738508-882b-4d62-87b4-02ef94559ff6)

### If you see an adb server conflict

If the dashboard shows:

> An external adb server is holding the USB interface. Kill it to let LTBox connect.

click the **Kill Server** button next to the message. This stops the other adb server so LTBox can take over the USB connection.

![server](https://github.com/user-attachments/assets/6bc51742-8d53-43ca-8e8b-07335718a553)

## Confirm the connection

When the dashboard shows your device information (Model, RAM, Storage, Slot, Anti-Rollback, Firmware), the device is connected.

![LTBox dashboard](https://github.com/user-attachments/assets/fc9394ca-2cb0-47bf-8afe-662efe986f98)

The status indicator at the **bottom-left** corner shows the current connection mode (for example **ADB**, **Bootloader**, or **EDL**).

> **Bootloader** mode also shows device information on the dashboard.
> **EDL** mode does **not** show device information. Check the status indicator at the bottom-left instead.
