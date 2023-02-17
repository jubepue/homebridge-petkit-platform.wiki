With the Petkit Homebridge plugin, you can easily control smart devices connected to the Petkit IoT Cloud by using HomeKit. This tutorial describes how to install the Petkit Homebridge plugin to connect smart devices and develop Homebridge plugins.

## Prerequisites

- You have installed Homebridge.
   Check out the [Official Homebridge docs](https://github.com/homebridge/homebridge/blob/master/README.md?_source=db0560c4f139fac4ef1f5d89e01cf841) and install Homebridge on your preferred system.  We have it installed on **[macOS](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-macOS?_source=ef9a2b4bd3529d39f262a4fa8bc76ca3)** and use the built-in Terminal to run commands. The following lists the options for installing Homebridge:

   * [Official Homebridge Raspberry Pi Image](https://github.com/homebridge/homebridge-raspbian-image/wiki/Getting-Started?_source=97e78b11a585edf02019ae3a2bee03a3)
   * [Install Homebridge on Raspbian](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Raspbian?_source=9fafe89d7cffdf4007985561396fae45)
   * [Install Homebridge on Debian or Ubuntu Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Debian-or-Ubuntu-Linux?_source=4c97c2b3131bc1e2bb57dc25ae97ae28)
   * [Install Homebridge on Red Hat, CentOS or Fedora Linux](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Red-Hat%2C-CentOS-or-Fedora-Linux?_source=a9552e2230685b8c6521cb05d4b4324d)
   * [Install Homebridge on macOS](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-macOS?_source=ef9a2b4bd3529d39f262a4fa8bc76ca3)
   * [Install Homebridge on Windows 10](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Windows-10?_source=4dbc7419fb95ee155a837436a40296dd)
   * [Install Homebridge on Docker (Linux)](https://github.com/homebridge/homebridge/wiki/Install-Homebridge-on-Docker?_source=38a801bb0fe1f9fd638c1e061d919f42)
   * [Other Platforms](https://github.com/homebridge/homebridge/wiki/Other-Platforms?_source=b48d2ad264524b1a00ddd09959004147)

## Install the plugin

1. Open the **Terminal** on your Mac.

   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/16191602132dfd87f5eab.png" alt="Terminal" />

2. Install Petkit Homebridge plugin.

   > **Note**: If you encounter any problems with the installation, you may need to preface this command with `sudo` to make it run as an administrator.

   1. Install plugins.

        ```
        npm install homebridge-petkit-platform
        ```
   2. Wait for the plugin to install and check whether the installation is successful.

## Edit the configuration file

Before you run the plugin, you need to edit the `config.json` file of the Homebridge plugin.

1. Navigate to the directory `homebridge-petkit-platform/config`. 

    ```
    cd ./node_modules/homebridge-petkit-platform/config
    ```

2. Edit the `config.json` file.

    ```
    vim config.json
    ```

3. Specify values for `options`.<span id="config"></span>

   <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622170243e741924d64f.png" height="500pt"/>

   - `username` and `password`: The username and password of the **Petkit app** that you used.
   - `lang`: Keep the default value `en`.
   - `endPoint`: The availability zone of your cloud project that is available to the region of your Petkit app account (**Now no need to select the endpoint, Plugin will automatically fetch it for you**).

      | Availability zone | Endpoint |
      | :---- | :---- |
      | International | http://api.petkt.com/latest |
      | China | http://api.petkit.cn/6 |
      | Asia | http://api.petktasia.com/latesy |

4. Save and exit.


## Run the plugin

1. Navigate to the directory `homebridge-petkit-platform`.

	```
	cd ..
	```
2. Run the plugin.

	```
	homebridge -D -U ./config/ -P ./
	```
   
## Bridge to HomeKit

1. Open the **Home** app on your Apple device.
2. Pair with Homebridge by scanning the QR code printed in the step of running the plugin, or entering the 8-digit PIN code. You can also find the PIN code in the `config.json` file.

    <img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622020689799f0e1884c.png" height="500pt"/>


## Control devices on HomeKit

Now, you can see and control all the smart devices connected to the Petkit app on the HomeKit dashboard.

<img src="https://airtake-public-data-1254153901.cos.ap-shanghai.myqcloud.com/content-platform/hestia/1622018906a352b1e1ba6.png" height="500pt"/>