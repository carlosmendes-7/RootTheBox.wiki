# A Game of Hackers

**NOTE:** This section assumes you've already completed the [installation](https://github.com/moloch--/RootTheBox/wiki/Installation) phase.

We have found that providing a bit of narrative around Root the Box oftentimes helps players stay engaged. Think about adding a bit to your next CTF, as you're setting everything up it's an important aspect to keep in mind.

## Corporations
A corporation is a set of boxes, for example a corporation may have a Web server and a database server, it is also recommended that the administrators organize their challenges with this in mind (for example re-using passwords between boxes within the same corporation). Corporations allow for challenges to consist of entire networks of machines instead of just one box.

You will want to create corporations first, see [creating corporations](https://github.com/moloch--/RootTheBox/wiki/How-to-Create-a-Corporation) for details.

## Boxes
Each box represents a host that teams can attack, each box belongs to a corporation and contains multiple flags representing some type of information the team is tasked with obtaining (see [flags](https://github.com/moloch--/RootTheBox/wiki/Game-Setup-Tutorial#flags) for details). 

See [creating boxes](https://github.com/moloch--/RootTheBox/wiki/How-to-Create-a-Box) for details on creating new boxes.

## Flags
Teams must capture flags by hacking into boxes and retrieving some information. Flags currently take three forms described below.

See [creating flags](https://github.com/moloch--/RootTheBox/wiki/How-to-Create-a-Flag) for details on creating new boxes.

### Static Flags
A static flag is a simple string, when a team attempts to capture a flag of this type they simply submit a string and it is compared to the flag's string on the server, and must be an exact match in order for the team to capture the flag.

### Regex Flags
A regex flag is compared using a regular expression provided by the administrators. Teams submit a string, if the sting matches the regular expression they awarded the flag. This allows for versatility in what a team can submit and still successfully capture the flag (e.g. a insensitive comparison)

### File Flags
Teams must capture and submit a file in order to capture these flags. Note that only the SHA1 of the file is stored on the server, not the entire file. Because of the nature of SHA1 teams must submit the __exact__ same file in order to successfully capture the flag.