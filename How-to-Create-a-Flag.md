First you'll want to decide what kind of flag you want to create. There are several different types of flags you can choose from:

### Static Flags
A static flag is a simple string, when a team attempts to capture a flag of this type they simply submit a string and it is compared to the flag's string on the server, and must be an exact match in order for the team to capture the flag.

### Regex Flags
A regex flag is compared using a regular expression provided by the administrators. Teams submit a string, if the sting matches the regular expression they awarded the flag. This allows for versatility in what a team can submit and still successfully capture the flag (e.g. a insensitive comparison)

### File Flags
Teams must capture and submit a file in order to capture these flags. Note that only the SHA1 of the file is stored on the server, not the entire file. Because of the nature of SHA1 teams must submit the __exact__ same file in order to successfully capture the flag.


## Create a Flag
From the administrator account and select **Create** => **New Flag** => *{Flag Type}* based on the type of flag you want to create (as described above):

[![Create a New Flag](http://root-the-box.com/screenshots/create-flag/create-flag1.png)](http://root-the-box.com/screenshots/create-flag/create-flag1.png)

Next enter the following information (may differ slightly depending on flag type):

1. **Flag Name:** A publicly visible name for this flag, it can be anything but should go along with the narrative of the game.

1. **Description:** A publicly visible description of the flag, this should describe what the flag *is*. For example, *The sql database administrative password* or *The `/root/secret.jpg` file*, something along those lines.

1. **Capture Message:** This is an optional message that appears when a player successfully captures the flag.

1. **Reward:** The reward value (in $$$) for capturing this flag, this should be based on the difficulty of getting the flag.

1. **Box:** The box on which the flag resides. If you don't see any options here you need to go [create a box](https://github.com/moloch--/RootTheBox/wiki/How-to-Create-a-Box) first.

When you're ready just click the **Create Flag** button.

[![Create a New Flag](http://root-the-box.com/screenshots/create-flag/create-flag2.png)](http://root-the-box.com/screenshots/create-flag/create-flag2.png)