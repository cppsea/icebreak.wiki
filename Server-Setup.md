# 1) Get `.env` Secrets
- The `.env` file is where we store our environment variables needed for the Icebreak app to run (ie. API keys, etc.).
- Ask the Project Lead or your Team Lead for the `.env` secrets.
- **DO NOT** share the `.env` with anyone, even if you know they are part of the team. Ask them to reach out to the Project Lead or their Team Lead directly.
- Put the `.env` file in `icebreak/packages/server`.

# 2) Run the server
- At icebreak's root directory, run `yarn server:start`

# 3) (Windows-only) Allow through Firewall
- When you first run the command it will prompt you with a firewall.
- Check both and press `Allow Access`.
<img src="https://user-images.githubusercontent.com/30312964/192469271-5fb9bef5-9245-4a19-a2a3-1df3d8fa7cde.png" alt="git wizard">

# 4) Check if server is running
- Head to [http//:localhost:5050](http://localhost:5050) in your browser.
<img src="https://user-images.githubusercontent.com/30312964/192470272-e9c7d6d4-470f-4997-a2ba-09367eeced8d.png" alt="git wizard">

# Ngrok Setup
[Ngrok](https://ngrok.com) will allow us to port forward a local network onto a temporary public URL. This is required since Expo can't access our local network.

## 1) Create an Ngrok account
- https://dashboard.ngrok.com/login
- Login and find your auth token code which you'll use later in the terminal.
![image](https://github.com/cppsea/icebreak/assets/36950420/9f9b31d0-ef8e-4fc6-901a-5f5798c817b4)

## 2) Install Ngrok
- For MacOS users, run `brew install ngrok` in Terminal.
- For Windows users, install ngrok [here](https://ngrok.com/download). I highly recommend you add 

## 3) Connect your account
- Open Terminal
- The command should look something like this:
```
ngrok config add-authtoken <this-is-not-a-real-code>
```

## 4) Fire it up

- Make sure your backend server is running.
- Run `ngrok http 5050`

![image](https://user-images.githubusercontent.com/30312964/193936089-a850e5cf-409e-4c09-8db9-8c6bddc55851.png)

After all those steps, congrats, you are officially finished up your environment on the server.