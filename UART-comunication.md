### temporarily suppress all kernel logging to the console
> sudo dmesg -n 1

### set permissions
> chmod 666 /dev/ttyS0

### cat
> cat < /dev/ttyS0


### set baud speed for ttyS0
> stty -F /dev/ttyS0 9600


### volume plus
> echo 'COM+VP\r\n' > /dev/ttyS0

stty -F /dev/ttyS0 9600 && echo 'COM+VP\r\n' > /dev/ttyS0


## TODO

### unblock 
sudo fuser /dev/ttyS0
sudo kill -9 2911


###  Disable shell on the serial connection


###  Disable kernel messages on the serial connection
