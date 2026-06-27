## Requirements
- Windows 10 or newer
- VRChat (for OSC use)
- TikTok account (optional)
- PiShock / OwO devices (optional)

---

## Installation Steps

1. Download Stream Connector from Gumroad From The [Full Version](https://vixenlicous.gumroad.com/l/StreamConnector)
2. Extract the files
3. Launch the application
4. Allow firewall access when prompted
5. Configure your integrations

---

## First-Time Setup

1. Open the program and enter your License Key When prompted, This only applies to full purchases otherwise
2. Click the Drop Down in the top left and click on Configuration
3. Click the config button
4. Enter your TikTok Username (Case Sensitive) (Optional Skip if not using this)
5. Enter your PiShock Username you get from [here](https://login.pishock.com/Account) (Case Sensitive) (Optional Skip if not using this)
6. Enter your PiShock Api Key you get from [here](https://login.pishock.com/Account) (Optional Skip if not using this)
7. Enter your Supporter Key if you have one from [here](https://vixenlicous.gumroad.com/l/StreamConnectorSupporter)
8. Click Save
9. Close the app
11. Open TikFinity this requires the [desktop app](https://tikfinity.zerody.one/app/) to function for this control (Optional Skip if not using this)
11. Re-open the app
12. PiShock Connects and you should see your devices pull in after waiting for sync
13. Log into [VRChat](https://store.steampowered.com/app/438100/VRChat/) (Optional Skip if not using this)
14. Open your radial menu, go up one into options, then OSC, Enable (Optional Skip if not using this)
15. Click the drop down menu again
16. Click Chain Controls
17. Click Create Chain
18. Configure to your hearts content

---

## This Next Part is for [Streamer.bot](https://streamer.bot/)

1. Download the latest version [here](https://streamer.bot/downloads)
2. Unpack or Unzip the files into their own location
3. Start the Streamer.bot exe in the main folder like so F:\Streamer.bot-x64-1.0.4\Streamer.bot.exe
4. When Streamer.bot loads up, Scroll down on the left hand column till you see "Servers/Clients" and click to expand it
5. Click on WebSocket Server, Click the Start Server Button, We want to leave this to default address `127.0.0.1` and port `8080`
6. Once Streamer.bot is started you'll see Stream Connector connect in automatically and auth with a subscribtion status
7. At this point you should see `Address`, `Subscriptions`, `Authenticated` show `127.0.0.1` with a value of `1` and `False` for Authenticated
8. That's It! We're Connected! That Easy! Now Go back to the Actions tab by scrolling back up in the left hand column and click on it
9. After we've done that, we want to click the Import button at the top of Streamer.bot's Ui
10. This will look scary but don't fear young padawan, this is only a text box!
11. In your Streamer Kit folder under Stream Connector's Main Folder like so `F:\VRChat Extra Toys\Stream Connector\Streamer Kit`
12. I have provided the needed beginner actions under `F:\VRChat Extra Toys\Stream Connector\Streamer Kit\Streamerbot Example`
13. Right Click on `Streamer Bot Export Example` and edit with `Notepad`
14. Right Click in that opened file now, click `Select All` then `Right Click` again and click `Copy`
15. Now navigate back to that open Streamer.bot import window and `Right Click` and click `Paste`
16. Streamer.bot will `warn you` that it contains custom code and to trust your sources but you should be seeing it say now `Stream Connector StreamerBot Basic` as the `Details` Name and contain `1` Action as the starter and `1` Trigger Que
17. Your going to click `Import` and click `Yes` when warned again to make sure, this is by design of Streamer.bot's strict Sandbox Security
18. Now when you click on the Action that showed up after import was done, it should show your beginner trigger example, action example and sub action
19. Right Click on the sub action and click `Edit Sub-Action`
20. You will need to change this code here! `string commandId = args.ContainsKey("commandId") ? args["commandId"].ToString() : "test";` to target the name of the chain in Stream Connector, where `test` is the name and its all `lower cased`!
21. Once Edited Click `Save and Compile` and if done correctly you should be able to Right Click on the `Trigger` and click `Test Trigger`
22. For me it showed in Stream Connectors Live Log below the Gui this output confirming the action `[PISHOCK] chunk_sent → {"count": 1, "duration_ms": 15000, "intensity": 100, "device_ids": ["21171"]}`
23. That's it! Your all set to login into your accounts Hosted through Streamer.bot! Have Fun!

---

That Easy! That Simple!
Everything runs locally!
No cloud setup required!

---
