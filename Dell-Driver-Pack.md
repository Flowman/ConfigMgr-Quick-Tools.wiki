This tools give a quick way of downloading Dell Driver Packages. Check the [prerequisites](https://github.com/Flowman/ConfigMgr-Quick-Tools/wiki/Driver-Manager#file-system-structure-prerequisites) before continuing.

![dell-download](https://user-images.githubusercontent.com/212680/57911587-bd7f5680-78ba-11e9-858a-ee4551b3a6b6.gif)[Driver Package Importer](https://github.com/Flowman/ConfigMgr-Quick-Tools/wiki/Driver-Package-Importer)

1. Navigate to the **ConfigMgr Console**. If not already running, click Start, type **Configuration Manager Console**, and click the **Configuration Manager Console** icon.

2. Click **Software Library**, click **Operating Systems**,  right click **Driver Packages**, and select **Quick Tools** -> **Dell Driver Packs**.

![dell-drivers](https://user-images.githubusercontent.com/212680/57055217-93c80c00-6ccc-11e9-91ec-900549245c65.png)

3. On the **General** page, select target **Operating System** and **Architecture**, and then click **Next**.

![dell-drivers-general](https://user-images.githubusercontent.com/212680/57055286-1781f880-6ccd-11e9-8d64-02eb3bb9b0ea.png)

4. If Source folders is not configured, click the options button and specify the locations. Optional change the DriverPackCatalog.cab url and the temporary download path for the package.

![dell-drivers-options](https://user-images.githubusercontent.com/212680/57055375-a5f67a00-6ccd-11e9-9563-2b1758fa3238.png)

5. Select driver packs to download (detected models will be pre-selected), and then click **Next**.

![dell-drivers-select](https://user-images.githubusercontent.com/212680/57055443-169d9680-6cce-11e9-898f-adb5749b16af.png)

6. Click on **Next** repeatedly, and then click **Close**.

The download driver packages can now be imported with the [Driver Package Importer](https://github.com/Flowman/ConfigMgr-Quick-Tools/wiki/Driver-Package-Importer).