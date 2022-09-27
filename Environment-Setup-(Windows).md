# Getting Started
I tried my best to go step by step, so if there is any confusion in any of the steps feel free to reach out. The environment setup should take around 2 hours; assuming you don't run into any errors or issues. If you do run into any errors and don't know how to resolve don't be hesitant to reach out to the Tech Lead or ask your team for help.

## Text Editor
- We will primarily be using [Visual Studio Code](https://code.visualstudio.com/) as our editor of choice, but feel free to use your own if you wish.
- There are alternates such as Sublime, Vim, Emacs, Nano, Atom, Notpad++ and etc.
- Choosing a text editor doesn't matter, since the server and the client will be run through the terminal.

## Install [Git](https://git-scm.com/download/win)

### 1) Git's Setup Wizard
- You can keep on pressing next until you reach `Choosing the default editor used by Git`:  

<img src="https://user-images.githubusercontent.com/30312964/192446302-8b8238e3-a483-4b7d-a89d-593f181867e5.png" alt="git wizard">

### 2) Git Bash
- During the Git installation wizard, it will ask you if you want Git Bash; make sure Git Bash is also being installed.
<img src="https://user-images.githubusercontent.com/30312964/192447239-e71540dc-ba06-4b13-8748-f8fada36db0b.png" alt="git wizard">

### 3) Git's default editor
- When you reached `Choosing the default editor used by Git`, you want to select your editor of choice.  
<img src="https://user-images.githubusercontent.com/30312964/192446996-8d1b3222-195c-411d-bea7-2c527c06727e.png" alt="git wizard">

### 4) Set `Main` as default branch
- There will also be a section called `Adjusting the name of the initial branch in new repositories`.  
- Choose `Override the default branch name for new repositories`.  
- After all those steps, you should be able to keep on pressing `Next` until your finish with your installation.
<img src="https://user-images.githubusercontent.com/30312964/192448017-eb51fb66-50ec-41ef-9087-4df12d0f2b39.png" alt="git wizard">

### 5) Check if it's successfully installed.
- Open `Git Bash`, it can be found as a program.
- Run `which git`; it should return a path that's similar below.

<img src="https://user-images.githubusercontent.com/30312964/192449980-aaf934ba-e00c-425d-9680-1bc55b13dcd5.png" alt="git wizard">

## Install Chocolatey

### 1) Open Window Powershell (as Administrator)
<img src="https://user-images.githubusercontent.com/30312964/192451955-ea092f4e-4f69-4a38-8717-895b77255d54.png" alt="git wizard">

### 2) Allow Get-ExecutionPolicy
- Run `Set-ExecutionPolicy AllSigned`
- Press `Y`
<img src="https://user-images.githubusercontent.com/30312964/192454863-4d1b6dcf-6549-4e66-98d8-e84a6e776753.png" alt="git wizard">

### 3) Installing [Chocolatey](https://chocolatey.org/install)
- Run the following line below:
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
- Should look like below once finish installing
<img src="https://user-images.githubusercontent.com/30312964/192456282-429dd709-ddfa-4615-a84d-c4c74dd5db1a.png" alt="git wizard">

### 4) Check if Choco is successfully installed
- Close `Git Bash` and reopen Git Bash as Administrator
- Run `which choco` and it should return the following path:
```
deric@DESKTOP-H6SPIQK MINGW64 ~
$ which choco
/c/ProgramData/chocolatey/bin/choco
```

## Install Node.js & Java Developer Kit (JDK) 11

### 1) Open `Git Bash` as Administrator
- Run `choco install -y nodejs-lts openjdk11`
- Should look like the below, once the installation is complete.
<img src="https://user-images.githubusercontent.com/30312964/192458137-f5188618-9bff-44cd-82b0-778de6332d0f.png" alt="git wizard">

### 2) Check if Node.js & Node Package Manager (NPM) is installed
- Close `Git Bash` and reopen Git Bash as Administrator
- Run `node -v` and `npm -v` it should return the following path:
```
deric@DESKTOP-H6SPIQK MINGW64 ~
$ node -v
v16.17.1

deric@DESKTOP-H6SPIQK MINGW64 ~
$ npm -v
8.15.0
```

### 3) Check if JDK11 is installed
- Run `java --version` it should return the following path:
```
deric@DESKTOP-H6SPIQK MINGW64 ~
$ java --version
openjdk 11.0.16.1 2022-08-12
OpenJDK Runtime Environment Temurin-11.0.16.1+1 (build 11.0.16.1+1)
OpenJDK 64-Bit Server VM Temurin-11.0.16.1+1 (build 11.0.16.1+1, mixed mode)
```

## Setup Monorepo
### 1) Clone Repository
- I highly recommend you place the monorepo on your documents or a child directory of Documents so it's easy to find.
- Open `Git Bash` as Administrator, if it isn't open already.
- Run `cd ~/Documents` with the following line below right after.
```
git clone https://github.com/cppsea/icebreak
```
- After successfully running the commands above, your `Git Bash` output should look like this:
- There should be a new folder called `icebreak`.
```
deric@DESKTOP-H6SPIQK MINGW64 ~
$ cd ~/Documents

deric@DESKTOP-H6SPIQK MINGW64 ~/Documents
$ git clone https://github.com/cppsea/icebreak
Cloning into 'icebreak'...
remote: Enumerating objects: 310, done.
remote: Counting objects: 100% (310/310), done.
remote: Compressing objects: 100% (205/205), done.
remote: Total 310 (delta 88), reused 294 (delta 72), pack-reused 0
Receiving objects: 100% (310/310), 384.50 KiB | 2.93 MiB/s, done.
Resolving deltas: 100% (88/88), done.

deric@DESKTOP-H6SPIQK MINGW64 ~/Documents
$ cd icebreak/

deric@DESKTOP-H6SPIQK MINGW64 ~/Documents/icebreak (main)
$
```

### 2) Install Yarn
- Since our repo uses Yarn Workspaces, we must use yarn as our package manager.
- Don't use npm for this project or it will cause problems with our `.lock` files.
- Run `npm install --global yarn`

```
deric@DESKTOP-H6SPIQK MINGW64 ~/Documents/icebreak (main)
$ npm install --global yarn

added 1 package, and audited 2 packages in 595ms
```

### 3) Install Package Dependencies
- Run `yarn`, this will install all required dependencies needed for both client and backend node_modules.
- If you run `ls` on the icebreak's directory, it should have a directory called `node_modules`.

# Setting up the Server

### 1) Get `.env` Secrets
- The `.env` is shared among developers. If you didn't receive it please contact the Tech Lead.
- Please don't share the `.env` with anyone, even if you know they are part of the team. Ask them to reach out to the Tech Lead directly.
- Run `code .`, this will open Visual Studio Code directly where icebreak 's root directory is.
- In Visual Studio Code, navigate into `packages/server`, and paste the `.env` there.

<img src="https://user-images.githubusercontent.com/30312964/192468760-56e964b9-ab21-4fae-83f7-c422bdf90640.png" alt="git wizard">

### 2) Run the server
- At icebreak's root directory, run `yarn server:start`
```
deric@DESKTOP-H6SPIQK MINGW64 ~/Documents/icebreak (main)
$ yarn server:start
yarn run v1.22.19
$ yarn workspace server start
$ nodemon index.js
[nodemon] 2.0.19
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,json
[nodemon] starting `node index.js`
Server listening on port 5050

```

### 2) Allow through Firewall
- When you first run the command it will prompt you with a firewall.
- Check both and press `Allow Access`.
<img src="https://user-images.githubusercontent.com/30312964/192469271-5fb9bef5-9245-4a19-a2a3-1df3d8fa7cde.png" alt="git wizard">

### 3) Check if server is running
- Head to [http//:localhost:5050](http://localhost:5050) in your browser.
<img src="https://user-images.githubusercontent.com/30312964/192470272-e9c7d6d4-470f-4997-a2ba-09367eeced8d.png" alt="git wizard">

### 4) Check if Database is connected
- Head to [http//:localhost:5050/api/users](http://localhost:5050/api/users) in your browser.
- You should be able to see some data which was grabbed from the database.
<img src="https://user-images.githubusercontent.com/30312964/192470945-3abfabd1-cd68-4e9f-8141-17f8c166b2b9.png" alt="git wizard">

After all those steps, you are officially set up for the server.

# Setting up the Client

## Install [Android Studio](https://developer.android.com/studio/)
### 1) While on Android Studio installation wizard, make sure the boxes next to all of the following items are checked:
  - Android SDK
  - Android SDK Platform
  - Android Virtual Device

<img src="https://user-images.githubusercontent.com/30312964/192472269-27ac5664-b5ef-4a1c-acf2-216e63467d63.png" alt="git wizard">

Then, click "Next" to install all of these components.  
Once setup has finalized and you're presented with the Welcome screen, proceed to the next step.

- Install Type; Choose Standard
<img src="https://user-images.githubusercontent.com/30312964/192473193-3357af43-7a36-4b12-a594-63d98342afba.png" alt="git wizard">

- Accept All License Agreement
<img src="https://user-images.githubusercontent.com/30312964/192473609-e5cd7ecb-d38e-4054-a55c-b0c9395f6060.png" alt="git wizard">

- Installation is complete, once you reach the Welcome UI
<img src="https://user-images.githubusercontent.com/30312964/192475975-8881af9f-063e-4a50-a0cd-0a6150cdcab0.png" alt="git wizard">

### 2) Install the Android SDK
- Press `More Actions` -> `SDK Manager`, you should see the prompt below.
- Under the SDK Platforms, check `Android 12.0 (S)`, if it's not installed.

![image](https://user-images.githubusercontent.com/30312964/192476956-3d4b9d64-6350-497b-96dd-54441750dd84.png)

- Go to `SDK Tools` Tab, in the right corner check `Show Package Details`
- Check `31.0.0`, if it's not installed.

![image](https://user-images.githubusercontent.com/30312964/192477587-da731ce4-1fd3-47fe-9705-80a24cd28f48.png)

- Press `OK` and the installation will begin.

### 3) Configure the ANDROID_HOME environment variable
- The React Native tools require some environment variables to be set up in order to build apps with native code.
1. Open the **Windows Control Panel**.
2. Click on **User Accounts**, then click **User Accounts** again
3. Click on **Change my environment variables**
4. Click on **New...** to create a new `ANDROID_HOME` user variable that points to the path to your Android SDK:  

![image](https://user-images.githubusercontent.com/30312964/192479272-b93d578a-3a99-4282-ad80-d37310cc8dfd.png)

### 4) Add platform-tools to Path
1. Open the **Windows Control Panel**.
2. Click on **User Accounts**, then click **User Accounts** again
3. Click on **Change my environment variables**
4. Select the **Path** variable.
5. Click **Edit**.
6. Click **New** and add the path to platform-tools to the list.

The default location for this folder is:
```
%LOCALAPPDATA%\Android\Sdk\platform-tools
```

![image](https://user-images.githubusercontent.com/30312964/192480735-b4974494-8252-4819-8b29-2bea28c43325.png)

## Install Android Virtual Device (AVD)


