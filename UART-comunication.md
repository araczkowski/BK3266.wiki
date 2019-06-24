### temporarily suppress all kernel logging to the console
> sudo dmesg -n 1

### set permissions
> chmod 666 /dev/ttyS0

### set baud speed for ttyS0
> stty -F /dev/ttyS0 9600

### cat
> cat < /dev/ttyS0

### volume plus
> echo 'COM+VP\r\n' > /dev/ttyS0