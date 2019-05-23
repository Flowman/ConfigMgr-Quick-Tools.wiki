This tools give a quick way of downloading HP Driver Packages. Check the [prerequisites](https://github.com/Flowman/ConfigMgr-Quick-Tools/wiki/Driver-Manager#file-system-structure-prerequisites) before continuing.

![hp-downloads](https://user-images.githubusercontent.com/212680/58232080-29563900-7d6b-11e9-8623-4868c6f641a9.gif)


1. Navigate to the **ConfigMgr Console**. If not already running, click Start, type **Configuration Manager Console**, and click the **Configuration Manager Console** icon.

2. Click **Software Library**, click **Operating Systems**,  right click **Driver Packages**, and select **Quick Tools** -> **HP Driver Packs**.

3. On the **General** page, select target **Operating System** and **Architecture**, and then click **Next**.

4. If Source folders is not configured, click the options button and specify the locations. Optional change the DriverPackCatalog.cab url and the temporary download path for the package.

![hp-drivers-options](https://user-images.githubusercontent.com/212680/58232198-84882b80-7d6b-11e9-8772-417a48117936.png)

5. Select driver packs to download (detected models will be pre-selected), and then click **Next**.

6. Click on **Next** repeatedly, and then click **Close**.

The download driver packages can now be imported with the [Driver Package Importer](https://github.com/Flowman/ConfigMgr-Quick-Tools/wiki/Driver-Package-Importer).