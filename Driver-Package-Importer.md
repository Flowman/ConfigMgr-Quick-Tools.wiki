This tools give a quick way to import driver packages. Check the [prerequisites](https://github.com/Flowman/ConfigMgr-Quick-Tools/wiki/Driver-Manager#file-system-structure-prerequisites) before continuing.

The speed of this tools come from that it only process the changes and not every driver on a import. The first full import will always be slow but all consecutive imports will be faster.

![driver-importer](https://user-images.githubusercontent.com/212680/57911175-9e33f980-78b9-11e9-8921-665c33758846.gif)

1. Navigate to the **ConfigMgr Console**. If not already running, click Start, type **Configuration Manager Console**, and click the **Configuration Manager Console** icon.

2. Click **Software Library**, click **Operating Systems**,  right click **Driver Packages**, and select **Quick Tools** -> **Driver Package Importer**.

![package-importer](https://user-images.githubusercontent.com/212680/57060602-a18d8980-6cec-11e9-990e-e301fd147ce1.png)

3. Confirm that the source location is correct, and then click **Next**.

![driver-importer-general](https://user-images.githubusercontent.com/212680/57060796-3f815400-6ced-11e9-8c96-424febd73122.PNG)

3. If **Source** and **Package** folders are not configured, click the options button and specify the locations.

![driver-grabber-options](https://user-images.githubusercontent.com/212680/57054951-72662080-6cca-11e9-909c-4d86e6705cbe.png)

4. The importer will crunch through the file system for driver packages.

![driver-importer-process](https://user-images.githubusercontent.com/212680/57061216-ac491e00-6cee-11e9-9952-826931ab02da.PNG)

5. Select the driver packages to import, and then click **Next**.

![driver-importer-select](https://user-images.githubusercontent.com/212680/57061463-83755880-6cef-11e9-804e-5a944a4698ba.PNG)

6. Click on **Next** repeatedly, and then click **Close**.