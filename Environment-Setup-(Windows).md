# Getting Started
I tried my best to go step by step, so if there is any confusion in any of the steps, feel free to reach out. The environment setup should take around an hour; assuming you don't run into any errors or issues. If you run into any errors and don't know how to resolve don't be hesitant to reach out to the Tech Lead or ask your team for help.

## Text Editor
- We will primarily be using [Visual Studio Code](https://code.visualstudio.com/) as our editor of choice, but feel free to use your own if you wish.
- There are alternatives such as Sublime, Vim, Emacs, Nano, Atom, Notepad++, etc.
- Choosing a text editor doesn't matter since the server and the client will be run through the terminal.

## Set Up Your Editor to use Prettier
We use [Prettier](https://prettier.io/docs/en/editors.html) to automatically format our code to maintain readability and consistency.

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

## Install [Node.js](https://nodejs.org)

### 1) Download Long-term Support (LTS) 16.17.1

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

## Setup [Ngrok](https://ngrok.com)
This program will allow us to port forward a local network onto a temporary public URL. This is required since Expo can't access our local network.

### 1) Create an account
- https://dashboard.ngrok.com/login
- You can just log in using OAuth to make things go faster.

### 2) Install Ngrok
- In their dashboard, there should be a download button.
- Once Ngrok is downloaded onto your machine, make sure to unzip it.

### 3) Connect your account
- Open Ngrok, it should open the Command Prompt.
- The command should look something like this:
```
ngrok config add-authtoken <this-is-not-a-real-code>
```

![image](https://user-images.githubusercontent.com/30312964/193935886-9db4e389-5669-49c5-9619-1f9cd1ec9ab9.png)

### 4) Fire it up
- Make sure your backend server is running.
- Run `ngrok http 5050`

![image](https://user-images.githubusercontent.com/30312964/193936089-a850e5cf-409e-4c09-8db9-8c6bddc55851.png)

After all those steps, congrats, you are officially finished up your environment on the server.

## React Native

### 1) Install Expo
- Open `Git Bash`
- Run `npm i -g expo-cli`

### 2) Register an Expo Account
- Run `npx expo login -u YOUR-USERNAME -p YOUR-PASSWORD`
- If login doesn't work, try using your email instead of your username.

![image](https://user-images.githubusercontent.com/30312964/193937858-7c979194-ea5e-4df4-8906-b50374b58286.png)

### 3) Download Expo on your phone
- Go to your phone's AppStore or Play Store
- Search up Expo
- Login

Should look like something like:
![image](https://user-images.githubusercontent.com/30312964/193938117-4743e003-1fde-4ee0-8d38-fa42bbda53b3.png)

## Run the app

### 1) Run the server
- Open `Git Bash`
- Run `yarn server:start`

### 2) Run Ngrok
- Open Ngrok
- Run `ngrok http 5050`
- Copy the Port Forward URL
![image](https://user-images.githubusercontent.com/30312964/193938607-f23433d9-839e-43ca-862a-f88b6934e79a.png)
- Open the Icebreak Project; go to `packages/app/utils/constants.js` and paste the generated URL into `URL`.
![image](https://user-images.githubusercontent.com/30312964/193938956-3869caba-500b-4d24-b970-f846b715ddef.png)

### 3) Allow Execution Policy
- Open `Windows PowerShell` as Administrator 
- Run `Set-ExecutionPolicy unrestricted` as press on `Y`

![image](https://user-images.githubusercontent.com/30312964/193939821-ef78bbba-ca36-4b26-bc7a-89d07f80dbec.png)

### 4) Run Expo
- Open `Windows PowerShell`
- Run `yarn app:start`

![image](https://user-images.githubusercontent.com/30312964/193940164-b5122dfc-71e7-4275-a66f-6807883c9d51.png)

- Scan the QRCode and the app should appear on your phone.


