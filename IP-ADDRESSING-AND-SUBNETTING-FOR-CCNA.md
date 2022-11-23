IP Address - House Address - Internet Protocol address is the unique number that gets assigned to your connected device
Network Address - Street Address/name - logical or physical address that uniquely identifies a host or a machine in a telecommunication network
Broadcast Address - Brgy. Address - Network address used to transmit to all devices connected to a multiple access communication network

Binary Introduction 
 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1
 128  192  224  240 248 252 254 255

Decimal to Binary Conversion
 204 = 11001100       175 = 10101111
-128                - 128 
= 76                =  47 
- 64                -  32
= 12                =  15
-  8                -   8
=  4                =   7
-  4                -   4
=  0                =   3 
                    -   2
                    =   1
                    -   1
                    =   0

Binary to Decimal Conversion - Divide to two parts the binary value to make it easy to convert.
1 1 1 1   1 1 1 1
= 240       = 15   =  255

1 0 1 0   1 1 0 1
= 160       = 13   =  173

0 1 1 1   1 1 1 0  
=  112     = 14  =    126

1 1 1 0   1 1 0 0
= 224      = 12   =   236 

Binary to Hexadecimal Conversion 
Hexadecimal = 4 bits    0 1 2 3 4 5 6 7 8 9 10=A 11=B 12=C 13=D 14=E 15=F
1 1 1 1
= 15 - Semi-decimal
binary > Semi-decimal
Semi-decimal - Hexadecimal
1 1 1 1   1 1 1 1            1 0 1 0   1 0 0 1          0 0 1 1  1 1 1 0
=  15       = 15  = FF        = 10     = 9    = A9       = 3      = 14   = 3E

Hexadecimal to Decimal Conversion 
*Always convert back to binary
Hexadecimal > Semi-decimal
Semi-decimal > Binary
Binary > Decimal = return to 8 bits

A E = 10 14  > 1 0 1 0  1 1 1 0  > 160 14 = 174
7 F =  7 15  > 0 1 1 1  1 1 1 1  > 112 15 = 127
9 5 =  9  5  > 1 0 0 1  0 1 0 1  > 144  5 = 149  

Decimal to Hexadecimal Conversion
*Always convert back to binary 
Decimal > Binary
Binary  > Semi-decimal
Semi-decimal > Hexadecimal

 187 > 1 0 1 1  1 0 1 1 > 11 11 =  BB         72 > 0 1 0 0  1 0 0 0 > 4 8 = 48                100 > 0 1 1 0  0 1 0 0 > 6  4 = 64
-128                                         -64                                             - 64
= 59                                         = 8                                             = 36 
- 32                                         - 8                                             - 32  
= 27                                         = 0                                             =  4
- 16                                                                                         -  4 
= 11                                                                                         =  0
-  8
=  3
-  2
=  1
-  1
=  0

IPv4 Address Structure
8 bit = 1 octet 

IP Address classes
Class       Ranges    N = Network add H = Host add                201.60.45.81  -> IP address      Network Address                Broadcast Address
  A       0   -> 127   N H H H                                     N   N  N  H                       N = copy address H = 0        N = Copy add H = 255 
  B       128 -> 191   N N H H                                    201.60.45.0  = Network Address
  C       192 -> 223   N N N H                                    201.60.45.255 = Broadcast Address                           
 D & E    224 -> 255                                              
                                                                  192.168.1.1  -> IP address                 172.16.42.101  -> IP address
                                                                   N   N  N H                                  N  N  H  H
                                                                  192.168.1.0  -> Network Address            172.16.0.0     -> Network Address
                                                                  192.168.1.255 -> Broadcast Address         170.16.255.255 -> Broadcast Address

SUBNETS MASKS - Points to Network bits
CIDR - Classless InterDomain Routing

Class       Ranges    N = Network add H = Host add   Subnet Mask Long Format     Subnet Mask CIDR slash/format          LEGEND* N = 255 H = 0     
  A       0   -> 127   N H H H                        255.0.0.0                     /8                                   number of N * 8 = Subnet Mask
  B       128 -> 191   N N H H                        255.255.0.0                   /16                                              CIDR slash/format      
  C       192 -> 223   N N N H                        255.255.255.0                 /24                   
 D & E    224 -> 255                     


CLASSES OF IP ADDRESES
1. Classful - Strictly follows IP Addresses Classes
2. Classless - Does not follow IP Addresses Classes
             - Subnetted
IPv4 = 32 bits
IPv6 = 128 bits
# of IP addresses = 2 ** numbers of zeroes remaining in Subnet Mask - 2
Class                                                               legend* numbers of zeroes remaining in subnet mask = numbers of H * 8
 A     N H H H  = 2 ** 24 - 2 = 16 million +                                     H = 0 
 B     N N H H  = 2 ** 16 - 2 = 65,534 
 C     N N N H  = 2 **  8 - 2 =  254

IANA - Internet Assigned Numbers Authority
    _____________|______________
          |                |
Internet Corporation      Regional Internet 
for assigned names and        Registry (RIR)
number (ICAN)                        |--ARIN = American Registry for Internet Number
          |                          |--APNIC = Asia Pacific Network Information Centre
-Domain Name Registration            |--AFRINIC = African Network Information Centre
-Association of Public IP            |--LACNIC = Latin America Caribbean Network Information Centre
Addresses to its Domain Name         |--RIPE NCC = Reseaux IP Europeens Network Coordination Centre 

Ways to Conserve IP Addresses
1. Public and Private Network
     Reserved Private Network Ranges
  Class A = 10.0.0/8  = 16 million +
  Class B = 172.16.0.0/16 - 172.31.0.0/16 = 65,534
  Class C = 192.168.0.0/24 - 192.168.255.0/24 = 254 
2 Classless Addressing 

Subnetting by Network Requirement Class C
Sample - 192.168.50.0/24 Subnet into 10 Networks
Step 1. Check the network required? Ans. 10 nets 
Step 2. How many bits? - Convert to binary - Check where the network get the 1 and add the remaining Answer = 4 bits
Step 3. Get New Subnet Mask (NSM) = current subnet mask + bits --> /24 + 4 bits = /28 
                                                                              LF= 255.255.255.240
Step 4. Get the increment = Binary value of NSM Ans = 16
Step 5. Get the Range
     5.1 Copy Classful network address base on class
     5.0 Add increment to octet where subnet mask stops

Network = 10 network
Bits = 4 bits
NSM =  /24 + 4 bits = /28
  LF = 255.255.255.240
Increment = 16 
Range = 192.168.50.0 ---- 192.168.50.15 - .1 -- .14 = usable IP address
      = 192.168.50.16 --- 192.168.50.31 - .17 - .30 = usable IP address
      = 192.168.50.32 --- 192.168.50.47 - .33 - .46 = usable IP address
      = 192.168.50.48 --- 192.168.50.64 - 
until   192.168.50.48 --- 192.168.50.255 - Stop when you reach the current subnet mask base on octet
Actual Network = 2 ** (NSM - CSM) 
               = 2 **(/28 - /24)
               = 2 ** 4 
               = 16 Actual Network
Usable Host = 2 **(32bits - NSM) - 2 
            = 2 **(32bits - /28) -2 
            = 2 ** 4 - 2 
            = 16 - 2 
            = 14 UH

Subnetting by Network Requirement Class B
172.16.0.0/16,  1500 Networks
Network = 1500
Bits = 11 bits   hint* if required Network is > 128, 128 ** 2 until you achieve the first 1 then add up = 128 256 512 1024 2048 
NSM = Current subnet Mask + bits 
    = 16 + 11
    = 27 NSM
LF  = 255.255.255.224
Increment = Binary value of NSM
          = 32
Range = 172.16.0.0 --   172.16.0.31  --  .1 -- .30 = Usable IP add
        172.16.0.32 --  172.16.0.63  --  .31 --.62 = Usable IP add
        172.16.0.64 --  172.16.0.95  --  .65 --.94 = Usable IP add 
        172.16.0.96 --
               Until   172.16.255.255
Actual Network = 2 ** (NSM - CSM)
               = 2 ** (27 - 16)
               = 2 ** 11
               = 2048 Actual Network
Usable Host = 2 ** (32 bits - NSM) - 2
            = 2 ** (32 bits - 27) - 2
            = 2 ** 5 - 2
            = 32 - 2
            = 30 Usable Host

Subnetting by Network Requirement Class A
10.0.0.0/8 3500 Networks
Network = 3500
Bits = 12 bits   --- 128 ** 2 until you get the first 1 
NSM = CSM + bits
    = /8 + 12 bits
    = /20
LF  = 255.255.240.0
Increment = Binary value of NSM
          = 16
Range = 10.0.0.0 ---- 10.0.15.255 =  0.1 --- 15.254 = Usable IP add 
        10.0.16.0 --- 10.0.31.255 =  16.1 -- 31.254 = Usable IP add
        10.0.32.0 --- 10.0.47.255 =  32.1 -- 47.254 = Usable IP add
        10.0.48.0 --- 10.0.63.255 =  48.1 -- 63.254 = Usable IP add
        10.0.64.0
Actual Network = 2 ** (NSM - CSM)
               = 2 ** (/20 - 8)
               = 2 ** 12
               = 4096 Actual Network
Usable Host = 2 ** (32 bits - NSM) - 2
            = 2 ** (32 bits - /20) - 2
            = 2 ** 12 - 2
            = 4096 - 2
            = 4094 Usable host
Subnetting - Alter the value the subnet mask to fit the requirement
   Subnetting Objectives
  1. Subnet by Network Requirement
  2. Subnet by Host Requirement

