# Getting Started

## Text Editor
- We will primarily be using [Visual Studio Code](https://code.visualstudio.com/) as our editor of choice, but feel free to use your own if you wish.
- There are alternates such as Sublime, Vim, Emacs, Nano, Atom, Notpad++ and etc.
- Choosing a text editor doesn't matter, since the server and the client will be run through the terminal.

## Install [Git](https://git-scm.com/download/win)

### 1) Git's Setup Wizard
- You can keep on pressing next until you reach `Choosing the default editor used by Git`:  

<img src="https://user-images.githubusercontent.com/30312964/192446302-8b8238e3-a483-4b7d-a89d-593f181867e5.png" width="500" alt="git wizard">

### 2) Git Bash
- During the Git installation wizard, it will ask you if you want Git Bash; make sure Git Bash is also being installed.
<img src="https://user-images.githubusercontent.com/30312964/192447239-e71540dc-ba06-4b13-8748-f8fada36db0b.png" width="500" alt="git wizard">

### 3) Git's default editor
- When you reached `Choosing the default editor used by Git`, you want to select your editor of choice.  
<img src="https://user-images.githubusercontent.com/30312964/192446996-8d1b3222-195c-411d-bea7-2c527c06727e.png" width="500" alt="git wizard">

### 4) Set `Main` as default branch
- There will also be a section called `Adjusting the name of the initial branch in new repositories`.  
- Choose `Override the default branch name for new repositories`.  
- After all those steps, you should be able to keep on pressing `Next` until your finish with your installation.
<img src="https://user-images.githubusercontent.com/30312964/192448017-eb51fb66-50ec-41ef-9087-4df12d0f2b39.png" width="500" alt="git wizard">

### 5) Check if it's successfully installed.
- Open `Git Bash`, it can be found as a program.
- Run `which git`; it should return a path that's similar below.

<img src="https://user-images.githubusercontent.com/30312964/192449980-aaf934ba-e00c-425d-9680-1bc55b13dcd5.png" width="500" alt="git wizard">

## Install Chocolatey

### 1) Open Window Powershell (as Administrator)
<img src="https://user-images.githubusercontent.com/30312964/192451955-ea092f4e-4f69-4a38-8717-895b77255d54.png" width="500" alt="git wizard">

### 2) Allow Get-ExecutionPolicy
- Run `Set-ExecutionPolicy AllSigned`
- Press `Y`
<img src="https://user-images.githubusercontent.com/30312964/192454863-4d1b6dcf-6549-4e66-98d8-e84a6e776753.png" width="500" alt="git wizard">

### 3) Installing [Chocolatey](https://chocolatey.org/install)
- Run the following line below:
```
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```
- Should look like below once finish installing
<img src="https://user-images.githubusercontent.com/30312964/192456282-429dd709-ddfa-4615-a84d-c4c74dd5db1a.png" width="500" alt="git wizard">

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
<img src="https://user-images.githubusercontent.com/30312964/192458137-f5188618-9bff-44cd-82b0-778de6332d0f.png" width="500" alt="git wizard">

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

## Clone Monorepo
- I highly recommend you place the monorepo on your documents or a child directory of Documents so it's easy to find.
- Open `Git Bash` as Administrator, if it isn't open already.
- Run `cd ~/Documents` with the following line below right after.
```
git clone https://github.com/cppsea/icebreak
```

# Frontend
- Keep in mind that we're not using React Native Expo; instead, we will use the CLI.


# Backend
