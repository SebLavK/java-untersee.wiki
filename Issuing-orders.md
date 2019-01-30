As Captain of the submarine, there is little you should do yourself. Instead, you will rely on your crew to follow your orders.

To issue orders and control your boat, type the commands into the Log and Command screen. There is no need to move your mouse and focus on the command line, **type at any moment and press Enter** to issue a command. A crew member will acknowledge in the Log and carry out your command, or will inform you that they don't understand it.

![unterzee-console](https://user-images.githubusercontent.com/44443629/51947354-e15e7f80-2424-11e9-9b0f-056f34d0f851.gif)

For example, by typing **speed 5**, **heading 270** and **depth 60** you will have ordered the helm to make turns for 5 knots, change course to the West and dive to 60 feet.

**Note:** There will be a help command implemented in a future version.

See the full list of available commands below.

## Command list
These are the commands available to you as of version 0.1.
### Basic navigation commands
Command|Use
---|---
**speed** X|Sets your desired speed to X knots.
**heading** X|Sets your desired heading to X degrees.
**depth** X|Sets your desired depth to X feet.

### Ahead, back and all stop
There are some predetermined speed settings your crew will understand.

Command|Use
---|---
**ahead flank**|Sets the speed to **35 knots**. This is your maximum speed
**ahead full**|Sets the speed to **20 knots**.
**ahead standard**|Sets the speed to **15 knots**.
**ahed 2/3**|Sets the speed to **10 knots**.
**ahead 1/3**|Sets the speed to **5 knots**.
**all stop**|Sets the speed to **0 knots**.
**back 1/3**|Sets the speed to **4 knots reverse**.
**back 2/3**|Sets the speed to **8 knots reverse**.
**back full**|Sets the speed to **12 knots reverse**.
**back emergency**|Sets the speed to **16 knots reverse**.

### Depth related commands
Command|Use
---|---
**depth** X|Sets your desired depth to X feet.
**surface boat**|Makes submarine reach the surface.
**periscope depth**|Sets the depth to be able to use the periscope (63ft).
**emergency dive**|Dives as quickly as possible.
**emergency blow**|Blows ballast, try to reach the surface as quickly as possible.

**Note:** as of version 0.1 ballast mechanics are not yet implemented

### Targeting and weapons commands
Command|Use
---|---
**target** X|Sets your target as X, as designated by Sonar and displayed on the map.
**launch tube** X|Launches the torpedo loaded in tube X.
