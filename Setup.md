1.) Install Python 3.6 - 3.9 (https://www.python.org/downloads/). Anything else does not support the ONNX runtime.

2.) Download the BlueStacks emulator (https://www.bluestacks.com/download.html).
This will act as the 'phone' where you will play the game.

3.) Install Android Debug Bridge (ADB), and add the path to the ADB executable path to your PATH environment variable.
The ADB enables us to communicate with the emulator.

4.) Clone the repository and install the requirements.
```bash
git clone https://github.com/Pbatch/ClashRoyaleBuildABot.git
cd ClashRoyaleBuildABot
pip install -r requirements.txt
```

5.) Start ADB.
```bash
adb start-server
```

This should return print the following to the shell:
```bash
* daemon not running; starting now at tcp:5037
* daemon started successfully
```

If `adb` cannot be found, it is because the `adb.exe` executable is not on your path.
If there is no output, it is probably because the ADB server is already running.

6.) Start the BlueStacks emulator, and change the following:
    
* In Settings >> Advanced >> Android debug bridge, turn "Connect to Android at 127.0.0.1:5555" on.

![adb](images/adb.png)

* In Settings >> Display >> Display resolution, set the orientation to "Portrait" and the resolution to "720x1280".

![resolution](images/resolution.png)

7.) Install the Clash Royale app, and try running `main.py` in the Clash Royale lobby. 
That should start a game, and run a basic bot called `PeteBot`.

The setup is a bit tricky, so if you have any questions post them in the Issues tab and I will try my best to help you :)