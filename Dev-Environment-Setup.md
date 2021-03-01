# Prereqs
## MacOS prereqs
<details>
  <summary>Click to expand</summary>
    <p> </p>
    <ul>
      <li>
        Current version of MacOS: <u>BigSur 11.2.1+</u>
      </li>
      <li>
         <a href="https://apps.apple.com/us/app/xcode/id497799835?mt=12" target"_blank">XCode</a> developer tools
      <li>
        <a href="https://docs.docker.com/docker-for-mac/install/">Docker Desktop</a>
      </li>
    </ul>
</details>

## Windows prereqs
<details>
  <summary>Click to expand</summary>
    <p> </p>
    <ol>
      <li>
        <a href="https://docs.microsoft.com/en-us/windows/wsl/install-win10" target="_blank">Windows Subsystem for Linux</a> with <u><strong>WSL 2</strong></u> and <u><strong>Ubuntu 20.04</strong></u>.
        <ul>
          <li>Follow the installation instructions carefully!</li>
        </ul>
      </li>
      <li>
        <a href="https://docs.docker.com/docker-for-windows/install/" target="_blank">Docker Desktop</a>
      </li>
      <li>
        <a href="https://docs.docker.com/docker-for-windows/wsl/#install" target="_blank">WSL integration</a> to allow executing Docker commands within your Linux subsystem
        <div><img src="https://user-images.githubusercontent.com/25336795/109216955-0a6bae80-776a-11eb-84ea-f203221f1ae5.PNG" width="550px" /></div>
      </li>
      <li>
        <details>
        <summary>
          <strong>Recommended</strong>: <a href="https://www.microsoft.com/store/productId/9N0DX20HK701" target="_blank">Windows Terminal</a>, with the default shell set to Ubuntu-20.04.
        </summary>
        <ul>
          <li>
            To make Ubuntu-20.04 the default shell for Windows Terminal, click Settings, as shown below:
            <div><img src="https://user-images.githubusercontent.com/25336795/108099834-f4f3d780-7039-11eb-8fef-517aafb8b331.PNG" width="750px" /></div>
            Then, in the settings.json file, replace the "defaultProfile" value with the guid of Windows.Terminal.Wsl, as shown below:
            <div><img src="https://user-images.githubusercontent.com/25336795/108099846-f9b88b80-7039-11eb-86df-7b72591dd987.PNG" width="750px" /></div>
          </li>
          <li>
            Alternatively, to open a shell in your Linux subsystem without making WSL the default shell, just click the caret and select Ubuntu 20.04, as shown below:
  <div><img src="https://user-images.githubusercontent.com/25336795/107825095-60d2f900-6d37-11eb-9ac7-6e2f2bc37240.PNG" width="750px" /></div>
          </li>
        </ul>
        </details>
      </li>
    </ol>
</details>

***

## Universal prereqs
### Visual Studio Code IDE
1. Install [Visual Studio Code](https://code.visualstudio.com/).
2. **MacOS users**: To add `code` to PATH, follow the directions at [https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line](https://code.visualstudio.com/docs/setup/mac#_launching-from-the-command-line).
### Storage space
ModularHistory takes up ~7 GB without media files. Including media files (downloaded during setup), it takes up ~14 GB. 

For Windows users, WSL takes up another ~2 GB.

***

# Setup steps
Follow these steps to set up your dev environment:

1. Open a `bash` shell.
   * On MacOS, use your preferred terminal application (e.g., [iTerm2](https://iterm2.com/) or the standard Terminal application).
   * On Windows, open the Ubuntu 20.04 LTS app. (This requires [WSL](#windows-prereqs).)
2. Enter the project directory and pull the latest `main`:
   
   ```
   cd ~/modularhistory
   git checkout main
   git pull
   ```
   Or, **if you haven't yet cloned the project repo**, use the command below to clone the modularhistory repo into your home directory and enter the project directory.

   ```
   cd ~ && git clone https://github.com/ModularHistory/modularhistory.git && cd ~/modularhistory
   ```
3. Run ModularHistory's setup script (using a bash subshell). **Warning**: This could take a while to complete. For the most part, you can leave it running without paying attention to it; however, it may prompt for your password a couple times in order to install packages that require root access.

   ```
   bash setup.sh
   ```
   If you encounter any errors in running the setup script, see [Troubleshooting](#troubleshooting) for guidance.
4. Watch the container logs to make sure things are healthy.

   ```
   docker-compose logs -f
   ```
5. Open the project in Visual Studio Code.

   ```
   code .
   ```
6. Install the Visual Studio Code plugins that are recommended for the project workspace.
7. Setup complete! Read the [Development Guidelines](https://github.com/ModularHistory/modularhistory/wiki/Development-Guidelines) before starting development.

## Troubleshooting
### docker.errors.DockerException: Error while fetching server API version: 502 Server Error ...
Update and/or restart Docker, then run the setup script again.

### Other Docker-related issues on Windows/WSL
Confirm that you've taken care of the [Windows prereqs](#windows-prereqs).

Here are some things you might want to try (in order):
* To verify that you are using WSL version 2, run the following _in Powershell_:
  ```
  wsl --list --verbose
  ```
* Restart your computer. This is the magical solution to so many weird, unexpected issues encountered on Windows.
* If simply restarting your computer does not work,
  1. Uninstall Docker Desktop
  2. Restart your computer
  3. Reinstall Docker Desktop (with WSL 2 integration)
  4. Restart your computer again

### Other issues
If the setup script fails (and doesn't provide instructions on how to proceed), please [report the issue](https://github.com/ModularHistory/modularhistory/issues).