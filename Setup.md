1.) **Install Python 3.6 - 3.11.4 (https://www.python.org/downloads/).**

2.) **Download the BlueStacks emulator (https://www.bluestacks.com/download.html)**
This will act as the 'phone' where you will play the game.

3.) **Install Android Debug Bridge (ADB), and add the path to the ADB executable path to your PATH environment variable.**

The ADB enables us to communicate with the emulator.

4.) **Clone the repository + Install the requirements**
```bash
git clone https://github.com/Pbatch/ClashRoyaleBuildABot.git
cd ClashRoyaleBuildABot
pip install -r requirements.txt
```

5.) **Start ADB.**
```bash
adb start-server
```

This should print the following to the shell:
```bash
* daemon not running; starting now at tcp:5037
* daemon started successfully
```

If `adb` cannot be found, it is because the `adb.exe` executable is not on your path.
If there is no output, it is probably because the ADB server is already running.

Some people have had trouble with this step, but fixed it by killing and then restarting ADB.
```bash
adb kill-server
adb start-server
```

6.) **Start the BlueStacks emulator, and start configuration.**
    
* In Settings >> Advanced >> Android debug bridge, turn "Connect to Android at 127.0.0.1:<PORT>" on.

![](https://github.com/Pbatch/ClashRoyaleBuildABot/wiki/images/adb.png)

* In Settings >> Display >> Display resolution, set the orientation to "Portrait" and the resolution to "720x1280".

![](https://github.com/Pbatch/ClashRoyaleBuildABot/wiki/images/resolution.png)

7.) **Adding ClashRoyaleBuildABot-main to the Python Path**

* Open the Start Menu and search for "Environment Variables."
* Click on "Edit the system environment variables" > "Environment Variables."
* Under "System variables," find "PYTHONPATH." Add the folder path to ClashRoyaleBuildABot-main; separate from existing paths with a semicolon (;).

Close all open terminal or command prompt to apply the changes.

8.) **Connect ADB to the Bluestacks emulator**
```bash
adb connect 127.0.0.1:<PORT>
```

If successful, you should get this message:
```bash
connected to 127.0.0.1:<PORT>
```

To check that the connection is working try taking a screenshot:
```bash
python clashroyalebuildabot/screen.py
```

9.) **Install the Clash Royale app, and try running `example/main.py` in the Clash Royale lobby**
That should start a game, and run a basic bot. If the bot is not starting the game, click the play button to get it going.

The setup is a bit tricky, so if you have any questions post them in the Issues tab and I will try my best to help you :)