## Create a toolchain with remote credentials

1. Go to **Settings / Preferences | Build, Execution, Deployment | Toolchains** and select **Remote Host** from the list of toolchains or click **+** and select **Remote Host** from the drop-down menu to create a new toolchain.

2. Click the gear icon next to the **Credentials** field. In the dialog that opens, create an SSH configuration and provide the credentials for accessing you remote machine. Existing SSH configurations are available from the drop-down list.

<div align="center">
  <img src="images/remote-debugging-with-clion/001_ssh_configurations.png" width="70%" alt="SSH Configurations">
</div>
<br />

3. After establishing the connection, CLion attempts to detect the tools in default remote locations `/usr/bin/cmake` and `/usr/bin/gdb` (or using the full paths, if you have provided manually). When the checks finish successfully, the toolchains is ready for use.

<div align="center">
  <img src="images/remote-debugging-with-clion/002_toolchains.png" width="70%" alt="Toolchains">
</div>
<br />

## Create the corresponding CMake profile

- Go to **Settings / Preferences | Build, Execution, Deployment | CMake**, click **+** to create a new CMake profile, and connect it to your remote toolchain using the **Toolchain** field.

<div align="center">
  <img src="images/remote-debugging-with-clion/003_cmake.png" width="70%" alt="CMake">
</div>
<br />

## Check and adjust the deployment configuration

1. When you create a connection entity for the remote toolchain, CLion puts it in the list of server access configurations in **Settings / Preferences | Build, Execution, Deployment | Deployment**.

<div align="center">
  <img src="images/remote-debugging-with-clion/004_deployment_connection.png" width="70%" alt="Deployment - Connection">
</div>
<br />

2. CLion automatically configures the paths for your project code synchronization. Use the **Mappings** tab to change the default mappings (for example, to set a particular remote directory for the copied sources instead of the default `tmp` folder).

<div align="center">
  <img src="images/remote-debugging-with-clion/005_deployment_mappings.png" width="70%" alt="Deployment - Mappings">
</div>
<br />

## For more information

- [Full Remote Mode](https://www.jetbrains.com/help/clion/remote-projects-support.html)
