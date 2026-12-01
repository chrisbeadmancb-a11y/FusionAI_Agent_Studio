# Install Node.js on Windows

Node.js lets you run JavaScript on your PC. You’ll install it with its package manager, npm, and check both tools in Windows Command Prompt.

Allow **10 minutes**. You’ll need an internet connection and permission to install software on your Windows PC.

## Download the Windows installer

Open the [official Node.js download page](https://nodejs.org/en/download) and choose the latest release labelled **LTS** (long-term support). Scroll down to the **prebuilt** downloads and select **Windows**.

To find your processor type, open **Start → Settings → System → About**. Under **Device specifications**, read **System type** and match it to the architecture on the download page.

| Processor listed in 64-bit Windows | Architecture to select |
| --- | --- |
| x64-based processor (Intel or AMD) | **x64** |
| ARM-based or ARM64-based processor | **ARM64** |
| {: title="Windows installer architectures"} | |

If **System type** shows a 32-bit operating system, ask your facilitator for a 64-bit Windows lab PC.

Select **Windows Installer (.msi)**. When the download finishes, open your browser’s downloads list. The file name should end in `-x64.msi` or `-arm64.msi`, matching your choice.

## Run the setup wizard

1. Open the downloaded `.msi` file and select **Next** in the Node.js Setup wizard.
2. Read the licence agreement and accept it to continue. Keep the default installation folder.
3. On **Custom Setup**, keep **Node.js runtime**, **npm package manager** and **Add to PATH** selected. PATH lets Windows find the commands you’ll run in the next task.
4. If you see **Tools for Native Modules**, leave the optional tools unchecked and select **Next**.
5. Select **Install**. If Windows asks for administrator credentials on a managed PC, ask your facilitator or IT team to approve the installation. When setup completes, select **Finish**.

## Verify Node.js and npm

Open **Start**, type `cmd`, and select **Command Prompt** to open a fresh window. Use **Copy** beside each command, paste it into the window and press **Enter**.

Check the Node.js version. The result should start with `v` followed by the version you downloaded.

```
<copy>node --version</copy>
```

Check npm. It prints its own version number, which can differ from the Node.js version.

```
<copy>npm --version</copy>
```

Now ask Node.js to evaluate a JavaScript expression and print the result.

```
<copy>node -p "6 * 7"</copy>
```

When you see **42** and both tools have printed their versions, your installation is ready to use.

## If Windows cannot find a command

If Command Prompt says that `node` or `npm` “is not recognized”, close the terminal app and reopen **Command Prompt** from **Start**. Run the version checks again so the new window picks up the updated PATH.

If a command is still missing, reopen the same installer, select **Change** if offered, and check that **Node.js runtime**, **npm package manager** and **Add to PATH** are enabled. Finish setup and repeat the checks in a fresh Command Prompt.
