This tools give a quick way of grabbing drivers from domain joined devices. This will not include all unnecessary file the vendor driver packages usually include to bloat the size of a driver package. Check the [prerequisites](https://github.com/Flowman/ConfigMgr-Quick-Tools/wiki/Driver-Manager#file-system-structure-prerequisites) before continuing.

1. Navigate to the **ConfigMgr Console**. If not already running, click Start, type **Configuration Manager Console**, and click the **Configuration Manager Console** icon.

2. Click **Assets and Compliance**, click **Devices**, right click a device, and select **Quick Tools** -> **Driver Grabber**.

![driver-grabber](https://user-images.githubusercontent.com/212680/57054794-6168df80-6cc9-11e9-819e-95502c4bf0c0.png)

**NB!** This wizard connects to the remote device WMI and admin$ file share. If the WMI service is not started or a firewall rule blocks the connection, an error will be displayed.

![driver-grabber-general](https://user-images.githubusercontent.com/212680/57054857-ca505780-6cc9-11e9-9067-3dbac050a59e.png)

3. If **Source** and **Package** folders are not configured, click the options button and specify the locations.

![driver-grabber-options](https://user-images.githubusercontent.com/212680/57054951-72662080-6cca-11e9-909c-4d86e6705cbe.png)

4. Click **Next**, if the connections are valid click **Next** to continue.

5. Select the drivers to grab, check the capture destination, and then click **Next**.

![driver-grabber-select](https://user-images.githubusercontent.com/212680/57055022-e6082d80-6cca-11e9-99af-e49c932518dd.png)

**NB!** Microsoft drivers are excluded. If you are trying to capture Surface drivers, use the built in ConfigMgr Surface patching instead.

6. Click on **Next** repeatedly, and then click **Close**.

The captured drivers can now be imported with the Driver Package Manager.
