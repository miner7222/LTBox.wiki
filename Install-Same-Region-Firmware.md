# Install Same Region Firmware

This page uses one example: installing the original China firmware on a China **Yoga Pad Pro AI**.

You can do this even if a different-region firmware is currently installed.

You can start once the device is connected in **USB debugging** mode or **Bootloader** mode. See [Connecting a Device](Connecting-a-Device) for help.

In the sidebar, click **Flash Firmware** and follow the wizard.

## Region

Choose your device's **original** hardware region, no matter which firmware is currently installed. In this example it is **PRC**.

![Select Device Region](https://github.com/user-attachments/assets/7e4e5b94-0cc0-4746-8d9d-f844b8e1cdc5)

## Flash Target

Compare the device's original region with the firmware region. In this example, the regions are the same, so choose **Install same region firmware**.

![Select Flash Target](https://github.com/user-attachments/assets/8df130ac-948d-4ec6-84da-70d592883e05)

## Data Mode

Choose whether to keep or erase user data. When the installed firmware region and the target firmware region are different, you must choose **Wipe Data**. Even for the same region, you should usually **Wipe Data** when downgrading, or the device may fail to boot.

![Select Data Mode](https://github.com/user-attachments/assets/a95b0342-6fcf-49d4-9372-58718338a9e2)

## Country Code

If you chose **Wipe Data**, LTBox asks for a country code. Because you are installing or restoring firmware for the same region, choose **CN**.

![Select Country Code](https://github.com/user-attachments/assets/8a5e739d-179f-4e80-9f03-1f98edc64474)

## Firmware Folder

Select the folder that contains the firmware images. In this example it is the `TB520_ZUXOS_1.5.10.186_Tool\image` folder.

![Select Firmware Folder](https://github.com/user-attachments/assets/429900b7-2ce0-414f-aa63-e0c5467c8183)

## Confirm

Check the options you selected, then click **Start**. The task begins and the device reboots several times as needed.

![Confirm](https://github.com/user-attachments/assets/213080c5-9fe3-4e16-a143-1af82eb011d2)

## Flash

The **Flash firmware partitions** step takes the longest. You can click **Show log** to see more detailed progress.

![Executing](https://github.com/user-attachments/assets/ca5394ea-bf89-4fb3-b466-f423d473c602)

## Done

When it finishes, the Yoga Pad Pro AI boots with its original China firmware installed.
