# Beanz Lab Silly Scripts
Most of this is just me messing around and learning how to script. I am learning a lot and I put tidbits in the README's
as well as in comments in the code that detail what things do and which lines can/need to be changed for the script to work. 
I would like to put it out there, I wrote these all on Arch Linux and all of these scripts worked ON MY MACHINE an there is 
no guarentee they will work on yours. I also generalized a lof of the commands so you will need to comb through these scripts
and replace the necesarry elements. All in all, these scripts ARE NOT PLUG AND PLAY.

## Liability Notice
I made this repository public to teach and administer scripting tools. These scripts are tools meant for silly things and learning,
so please keep it that way. That being said, I (Beanz) nor Beanz Lab and its affiliates are responsible for anything nefarious that
that happens with these scripts. Don't be that guy, be smart about what your doing and to who, and YOU take responsibility for YOUR
actions. Enough said, go bonkers and flip the world!

## Hardware
These scripts are written for two different devices. [USB Army Knife](https://github.com/i-am-shodan/USBArmyKnife) which is a
[Lillygo esp32 s3 T-dongle](https://lilygo.cc/en-us/products/t-dongle-s3) with the USB Army Kinfe firmware. The other scritps here
are written for the [Flipper Zero](https://flipper.net/). There are pros and cons for each. The flipper can only use .txt files to run
scripts. This limits it in what it can do, mostly to prank scripts but it also makes it really simple to write scripts for. The USB Army
Kinfe is far more powerful with the full power of DuckyScript as well as custom USB Army Kife commands. The tradeoff is that it's no where
near as simple or reliable. Nonetheles, when it works it works exelently. 

## Things I'm discovering

- Things are finikey. Scripts that worked 30 seconds ago don't work when you try again
- No such thing as space. Despite using the litteral example scripts that work with the code split up into sections, when
I try to split my code with blankspace to make it easier to read, it doesn't work
- .Trash-1000. When you delete a script it doesn't actually get deleted. You need to rm -rf .Trash-1000 or teh scripts will still
show up and not be really deleted.
- REM makes it a real script. At least for me, if the script file doesn't begin with a remark it doesnt appear the same as a script
that does

## How to use

### USB Army Kinfe
- Take out the sd card and plug it into your computer
- Go into the folder for the script that you want
- Copy only the .ds file to the sd card (the README isn't needed for the script to work)
- Put the sd card back into the USB Army Kife
- Plug the USB Army Kinfe into your computer
- Connect to the false ap it gives off
- Go to http://4.3.2.1:8080/ in your browser
- Find the script and execute
- Watch the chaos unfold

Extra: if you name the file autorun.ds it runs automatically when you plug it in

### Flipper Zero
- Take out the sd card or open qFlipper
- Go to the badusb folder
- Copy the .txt script into there
- Go to apps and then to badkb/badusb
- Find the script and press run when prompted

Note: If the menu for running a script is open, qFlipper won't work. This is because the badkb app is using the serial port
and it takes priority. 