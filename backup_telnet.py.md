A script which automates the configuration backup process for Cisco devices managed over Telnet.

It opens a file containing a list of the management IPs, then performs a for loop and reads it line by line, connecting to each device.

After sending the show commands to the device, it stores the output in a logfile.
The management IP address and a timestamp are added to the file name. 