### CIDR to Network id, broadcast id and uable address 
192.168.60.55/20


NID
BID
Usable IDs


20 - 
11111111 11111111 11110000 00000000
255		255		240		0


1. Convert CIDR to 4 octal notation
2. Calculate Network ID - It will be  same as the original IP wherever there is 255 and 0 wherever its 0 - so in our case 192.168.something.0. Now  we need to find out what is something- now we have to AND 3rd octate from  CIDR notation and the 3rd octane of original IP and put the resulting IP as something.
3. Calculate the Broadcast ID- get the cidr last active bit translate it into 2 to the power and add to the network id 3rd octane. Minus 1
4. Usable IPs is network id +1 tp Broadbcast id -1 


New example - 172.10.85.60/22

Step 1- 22.          01010101
11111111 11111111 11111100 00000000
255		255		252		0
                             01010100
NID - 172.10.84.0
BID- 172.10.87.255
Range - 172.10.84.1 to 172.10.87.254

Last example:
172.10.60.16/29.                            00010000
CIDR - 11111111 11111111 11111111 11111000
		255		255	255		248
NID - 172.10.60. 16                        00010000
BID - 172.10.60.23
Usable- 172.10.60.17 172.10.60.22

128 64 32 16 8 4 2 1
1.     1.    1.   1.  1.  1 1 1