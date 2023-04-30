# Getting Started

## Text Editor
- We will primarily use [Visual Studio Code](https://code.visualstudio.com/) as our editor of choice but feel free to use your own if you wish.
- There are alternatives such as Sublime, Vim, Emacs, Nano, Atom, Notepad++, etc.
- Choosing a text editor doesn't matter since the server and the client will be run through the terminal.

## Set Up Your Editor to use [Prettier](https://prettier.io/docs/en/editors.html)
We use Prettier to automatically format our code to maintain readability and consistency.

## Install [Brew.sh](brew.sh)
- Open the Terminal
- Run `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

## Install [Node.js](https://nodejs.org/en/)
- Open the Terminal
- Run `brew install node`

## Setup Monorepo

### 1) Clone Repository
- I highly recommend you place the monorepo on your documents or a child directory of Documents so it's easy to find.
- Open Terminal if it isn't open already.
- Run `cd ~/Documents` with the following line below right after.
```
git clone https://github.com/cppsea/icebreak
```
- There should be a new folder called `icebreak`.

### 2) Install Yarn
- Since our repo uses Yarn Workspaces, we must use yarn as our package manager.
- Don't use npm for this project or it will cause problems with our `.lock` files.
- Run `npm install --global yarn` in the Terminal

### 3) Install Package Dependencies
- Run `yarn`, this will install all required dependencies needed for both client and backend node_modules.
- If you run `ls` on the icebreak's directory, it should have a directory called `node_modules`.

## Setting up the Server

### 1) Get `.env` Secrets
- The `.env` is found in our private discord channel #secrets.
- Please don't share the `.env` with anyone, even if you know they are part of the team. Ask them to reach out to the Tech Lead directly.
- Run `code .`, this will open Visual Studio Code directly where icebreak's root directory is.
- In Visual Studio Code, navigate into `packages/server`, and paste the `.env` there.

### 2) Run the server
- At icebreak's root directory, run `yarn server:start`

### 3) Check if server is running
- Head to [http//:localhost:5050](http://localhost:5050) in your browser.
<img src="https://user-images.githubusercontent.com/30312964/192470272-e9c7d6d4-470f-4997-a2ba-09367eeced8d.png" alt="git wizard">

## Setup [Ngrok](https://ngrok.com)
This program will allow us to port forward a local network onto a temporary public URL. This is required since Expo can't access our local network.

### 1) Create an account
- https://dashboard.ngrok.com/login
- You can just log in using OAuth to make things go faster.

### 2) Install Ngrok
- Open Terminal
- Run `brew install ngrok`

### 3) Connect your account
- Open Terminal
- The command should look something like this:
```
ngrok config add-authtoken <this-is-not-a-real-code>
```

### 4) Fire it up
- Make sure your backend server is running.
- Run `ngrok http 5050`

![image](https://user-images.githubusercontent.com/30312964/193936089-a850e5cf-409e-4c09-8db9-8c6bddc55851.png)

After all those steps, congrats, you are officially finished up your environment on the server.

# React Native 

### 1) Install Expo
- Open Terminal
- Run `npm i -g expo-cli`

### 2) Register an Expo Account
- Run `npx expo login -u YOUR-USERNAME -p YOUR-PASSWORD`
- If login doesn't work, try using your email instead of your username.

### 3) Download Expo on your phone
- Go to your phone's AppStore or Play Store
- Search up Expo
- Login

Should look like something like:
![image](https://user-images.githubusercontent.com/30312964/193938117-4743e003-1fde-4ee0-8d38-fa42bbda53b3.png)

## Run the app
- Run `yarn dev`
