## Yoink
This script copies a file you chose onto the sd card. This is mostly for fun
because this script takes a very long time to execute and you must keep the
terminal open and untouched while it runs. To match the target computer you may 
also want to play around with the delay times. For me, it takes three seconds to 
mount the drive and then almost a whole minute for the file to copy (even though 
this was tested with one small text file). Fortunatley you can keep the script 
going while you wait and it will execute after the copyting is done. After copying,
the script erases the terminal history and closes the terminal. Additionally, /dev/sdb
might need to be changed for you. 