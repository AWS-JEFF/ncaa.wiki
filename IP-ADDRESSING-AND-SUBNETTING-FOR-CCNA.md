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

Subnetting by Host Requirement Class C
192.168.10.0/24  50 hosts subnet
Host = 50
Bits = 6 bits
NSM = 32 - bits
    = 32 - 6 bits
    = /26
LF  = 255.255.255.192
Increment = Binary value of NSM
          = 64
Range = 192.168.10.0    ----- 192.168.10.63  ----- 10.1 ---- 10.62 Usable IP address
        192.168.10.64   ----- 192.168.10.67        10.64 --- 10.66
        192.168.10.128  ----- 192.168.10.191       10.129 -- 10.190
        192.168.10.192  ----- 192.168.10.255       10.193 -- 10.254
Actual Network = 2 ** (/26 - 24)
               = 2 ** 2
               = 4 Actual network
Usable Host  = 2 ** (32bit - 26) - 2
             = 2 ** 6 - 2
             = 64 - 2
             = 62 Usable host

Subnetting by Host Requirement Class B
172.50.0.0/16 2000 Host per subnets
Host = 2000
Bits =  11 bits
NSM = 32 - bits
    = 32 - 11
    = /21
LF = 255.255.248.0
Increment = Binary value of NSM
          = 8
Range = 172.50.0.0  ------  172.50.7.255    ----- 0.1 ---- 7.254 Usable IP address
        172.50.8.0          172.50.15.255         8.1      15.254
        172.50.16.0         172.50.23.255         16.1     23.254
        172.50.24.0         172.50.31.255         24.1     31.254
        172.50.32.0
Actual Network = 2 ** (/21 - 16 )
               = 2 ** 5
               = 32 Actual Network
Usable Host = 2 ** (32 bits - 21) - 2
            = 2 ** 11 - 2
            = 2048 - 2
            = 2046 Usable Host

Subnetting by Host Requirement Class A
50.0.0.0/8 3000 hosts per subnets
Host = 3000
Bits =  12 bits
NSM = 32bit - bits
    = 32 - 12
    = /20
LF = 255.255.240.0
Increment = 16
Range = 50.0.0.0  -------- 50.0.15.255  ----- 0.1 -----15.254  Usable IP Address
        50.0.16.0          50.0.31.255        16.1     31.254
        50.0.32.0          50.0.47.255        32.1     47.254
        50.0.48.0          50.0.63.255        48.1     63.254
        50.0.64.0
Actual Network = 2 ** (/20 - 8 )
               = 2 ** 12
               = 4096 Actual network
Usable Host = 2 ** (32bit - 20) -2
            = 2 ** 12 - 2
            = 4096 -2
            = 4094 Usable Host
IP SUBNET ZERO = The first subnet range of Network
            = 50.0.0.0  -------- 50.0.15.255
NO IP SUBNET ZERO = The first subnet range of Network that disregard the range start with zero
            = 50.0.16.0          50.0.31.255
Subnetting - Alter the value the subnet mask to fit the requirement
   Subnetting Objectives
  1. Subnet by Network Requirement
  2. Subnet by Host Requirement

RESERVED AND CAN'T BE ASSSIGNED ADDRESSES
1. Network Address
2. Broadcast Address
3. Loopback IP / Loopback Network
       - 127.0.0.1/8 - used for self testing
       - 127.0.0.0/8 - use for self testing
4. Subnet Zero
       - 0.0.0.0/0
5.APIPA Network = Automatic IP Addressing
       - 192.254.0.0/16

VARIABLE LENGTH SUBNET MASK (VLSM)
- Subnetting subnets to use multiple masks for different subnets of a single Class A B or C network
172.16.0.0/16, 100,50,25,2,2,2
Host = 100
Bits = 7
NSM = 32bits -bits = 32 - 7 = /25
FL = 255.255.255.128
Increment = 128
Range = 172.16.0.0   ------ 172.16.0.127 
        172.16.0.128 -- this will the starting range for the second host

HOST = 50
BITS = 6
NSM = 32 BITS - BITS = 32 - 6 = /26
FL = 255.255.255.64
INCREMENT = 64
RANGE = 172.16.0.128 ----  172.16.0.191/26
        172.16.0.192  --- this will be the starting range for 3rd host

HOST = 25
BITS = 5
NSM = 32BITS - BITS = 32 - 5 = /27
LF = 255.255.255.32
INCREMENT = 32
RANGE = 172.16.0.192 --- 172.16.0.191/27    
        172.16.0.224 --- THIS WILL BE THE STARTING RANGE FOR 4TH HOST

HOST = 2
BITS = 2
NSM = 32BITS - BITS = 32 - 2 = /30
LF = 255.255.255.252
INCREMENT = 4
RANGE = 172.16.0.224 ---- 172.16.0.227/30
        172.16.0.228 ---- 172.16.0.331/30
        172.16.0.332 ---- 172.16.0.335/30
        172.16.0.336

EXERCISE
172.16.0.0/16, 300,200,100,50,20,10 HOSTS
HOST = 300
BITS = 9
NSM = 32 BITS - BITS = 32BITS - 9 = /23
LF = 255.255.254.0
INCREMENT = 2
RANGE = 172.16.0.0 ----- 172.16.1.255/23 ---- 0.1 ---- 1.254 USABLE IP ADDRESS 
        172.16.2.0 --- THIS WILL BE THE STARTING RANGE FOR 2ND HOST

HOST = 200
BITS = 8
NSM = 32 BITS - BITS = 32 - 8 = /24
LF = 255.255.254.0
INCREMENT = 1
RANGE = 172.16.2.0 ----- 172.16.2.255/24 --- 2.1 --- 2.254 USABLE IP ADDRESS
        172.16.3.0 --- THIS WILL BE THE STARTING RANGE FOR 3RD HOST

HOST  = 100
BITS = 7
NSM = 32BITS - BITS = 32 - 7 = /25
LF = 255.255.255.128
INCREMENT = 128
RANGE = 172.16.3.0 ---- 172.16.3.127/25 --- .1 --- .127 USABLE IP ADDRESS
        172.16.3.128 --- THIS WILL BE STARTING RANGE FOR THE 4TH HOST

HOST = 50
BITS = 6
NSM = 32BITS - BITS = 32 - 6 = /26
LF = 255.255.255.192
INCREMENT = 64
RANGE = 172.16.3.128 ----- 172.16.3.191/26 --- .129 ---- .191  USABLE IP ADDRESS
        172.16.3.192 --- THIS WILL THE STARTING RANGE FOR NEXT HOST

HOST = 20
BITS = 5
NSM = 32 BITS - BITS = 32 - 5 = /27
LF = 255.255.255.224
INCREMENT = 32
RANGE = 172.16.3.192 --- 172.16.3.223/27 -- .193 --- .223 USABLE IP ADDRESS  
        172.16.3.224 --- THIS WILL BE STARTING RANGE FOR NEXT HOST

HOST = 10
BITS = 4
NSM = 32BITS - BITS = 32 - 4 = /28
LF = 255.255.255.240
INCREMENT = 16
RANGE = 172.16.3.224 ---- 172.16.4.239/28 --- .225 --- .238 USABLE IP ADDRESS 
        172.16.3.240 --- THIS WILL BE STARTING RANGE FOR NEXT HOST

HOST = 2
BITS = 2
NSM = 32BITS - BITS = 32 - 2 = /30
LF = 255.255.255.252
INCREMENT = 4
RANGE = 172.16.3.240 ---- 172.16.3.243/30 --- .241 --- .242  USABLE IP ADDRESS
        172.16.3.244 ---- 172.16.34.247/30 --- .243 --- .246  USABLE IP ADDRESS
        172.16.3.248 ---- 172.16.3.251/30 --- .247 --- .249  USABLE IP ADDRESS
        172.16.4.252

REVERSE SUBNETTING  = USED TO FIND BROADCAST ADDRESS, NETWORK ADDRESS, USABLE/VALID RANGE, 1ST USABLE/VALID IP, LAST USABLE/VALID IP
DEFAULT GW = 192.162.10.130/26
PC1 IP = 192.168.10.126/26
PC2 IP = 192.168.10.185/26
QUESTION: WHY PC1 CANT CONNECT TO THE INTERNET OF DEFAULT GW?
ANSWER: PC1 IS NOT OF THE SAME NETWORK OF PC2 AND DEFAULT GW
STEP 1. GET THE INCREMENT (GET FROM NSM)
 /26 = 64
CHANGE THE NSM CIDR TO LF = 255.255.255.192
STEP 2. COPY THE CLASSFUL NETWORK ADDRESS BASE ON CLASS, ADD INCREMENT TO OCTET WHERE SUBNET MASK STOPS
RANGE =  192.162.10.0  ------
         192.162.10.64 ------ 192.162.10.127  -- .65 -- .126 USABLE IP IDD  = NETWORK RANGE OF PC1 CONNECTED
         192.162.10.128 ----- 192.162.10.191 --  .129 -- .190 USABLE IP ADD = NETWORK RANGE OF PC2 AND DEFAULT GW CONNECTED 
         192.162.10.192

QUESTION: WHAT VALID HOST RANGE IS THE IP ADDRESS 172.31.110.146/28 A PART OF?
SOLUTION
GET INCREMENT = /28
              = 16
LF = 255.255.255.240
COPY CLASSFULL NETWORK ADD BASE ON CLASS, ADD INCREMENT
RANGE = 172.31.0.0
        172.31.0.16
            |
        172.31.110.144 ------ 172.31.110.159 -- .145 -- .158 USABLE IP ADDRESS
        172.31.110.160

ANSWER: 172.31.110.145 ---- 172.31.110.158 

QUESTION: WHAT IS THE 1ST VALID HOST ON THE SUBNETWORK THAT THE NODE 172.31.237.138 255.255.255.224 BELONGS TO?
SOLUTION
GET INCREMENT = 32
RANGE = 172.31.0.0
        172.31.0.32
        172.31.0.64
            |
        172.31.237.128 ------ 172.31.237.159 --- .129 --- .158 USABLE IP ADDRESS
        172.31.237.160   

ANSWER: 172.31.237.129

QUESTION: WHAT VALID HOST RANGE IS THE IP ADDRESS 192.168.97.137 255.255.255.192 A PART OF?
SOLUTION
GET INCREMENT = 64
RANGE = 192.168.97.0 
        192.168.97.64
        192.168.97.128 ---- 192.168.97.191 -- .129 --- .190 USABLE IP ADDRESS
        192.168.97.192

ANSWER: 192.168.97.129 --- 192.168.97.190

QUESTION: WHAT VALID HOST RANGE IS THE IP ADDRESS 172.23.75.23/23 A PART OF?
SOLUTION
GET INCREMENT = 2
LF = 255.255.254.0
RANGE = 172.23.0.0
        172.23.2.0
            |
        172.23.74.0 ------ 172.23.75.255 --- 74.1 ---- 75.254 USABLE IP ADDRESS
        172.23.76.0

ANSWER: 172.23.74.1 ---- 172.23.75.254

QUESTION: WHAT VALID HOST RANGE IS THE IP ADDRESS 172.28.141.133/27  A PART OF?
SOLUTION
GET INCREMENT = 32
LF = 255.255.255.224
RANGE = 172.28.0.0
        172.28.0.32
        172.28.0.64
              |
        172.28.141.128 ------ 172.28.141.159 ---- .129 ---- .158 USABLE IP ADDRESS
        172.28.141.160

ANSWER: 172.28.141.129 ---- 172.28.141.158

QUESTION: HOW MANY SUBNETS AND HOSTS PER SUBNET CAN YOU GET FROM THE NETWORK 172.30.0.0  255.255.254.0?

CONVERT CURRENT LF SUBNET MASK TO CIDR - 255.255.254.0 = 8 + 8 + 7 + 0 = /23
CHECK THE CLASS OF NETWORK TO GET THE ORIGINAL SUBNET MASK -- 172. = CLASS B = /16
SOLUTION
ACTUAL NETWORK = 2 ** (NSM - CSM)
               = 2 ** (/23 - 16)
               = 2 ** 7
               = 128 ACTUAL NETWORK
USABLE HOST = 2 ** (32BITS - NSM) - 2 
            = 2 ** 32 BITS - 23 - 2
            = 2 ** 9 - 2
            = 512 - 2
            = 510 UH
ANSWER: 128 SUBNET AND 510 HOSTS PER SUBNET 

QUESTION: YOU ARE DESIGNING A SUBNET MASK FOR THE 192.168.5.0. YOU WANT 30 SUBNETS WITH UP TO 4 HOSTS ON EACH SUBNET. WHAT SUBNET MASK SHOUD YOU USE?
SOLUTION
NETWORK = 30
BITS = 5
NSM = CSM + BITS     *GET CSM BY CHECKING THE NETWORK CLASS -- 192. = C = /24
    = /24 + 5
    = /29
LF = 255.255.255.248

HOST = 4
BITS = 3
NSM = 32BITS - BITS
    = 32 - 3
    = /29
ANSWER: /29

EXCEPTION TO SUBNETTING

1. EXACT NETWORK REQUIRMENT = 2,4,8,16,32,64,128
    SOLUTION: SUBRACT 1 FOR NETWORK REQUIREMENT
    EXAMPLE: NETWORK  = 64
                      = 64 - 1  = 63
2. LESS 1 HOST REQUIREMENT = 3,5,7,15,31,63,127
    SOLUTION: ADD 2 FOR THE HOST EQUIRMENT
    EXAMPLE: HOST = 63
                  = 63 + 2 = 65

SUPERNETTING/ROUTE SUMMARIZATION/ROUTE AGGREGATION
172.16.16.0/24 --- 172.16.31.0/24

1. COUNT THE # OF NETWORK/IP ADDRESSES TO BE SUMMARIZED   * SUBRACT THE OCTET THAT NOT THE SAME VALUE,ADD 1 = .31 - .16 = 15 + 1 = 16 NETWORK
NETWORK = 16 
2. GET THE INCREMENT NEAREST OR EQUAL TO THE NETWORK
INCREMENT = 16
3. GET SUMMARY RANGE, ADD RANGE TO THE OCTET WHERE VALUE CHANGE HAPPEN
RANGE = 172.16.0.0
        172.16.16.0 ----- 172.16.31.0
        172.16.32.0
4. GET LOWER AND UPPER IP LIMIT (NSM)
LOWER/STARTING = 172.16.16.0 = 8 8 00010000 0 
UPPER/ENDING =   172.16.31.0 = 8 8 00010000 0 
     ADD BIT WITH SAME VALUE = 8+8+4+0 = /20
5.GET SUMMARY ADDRESS LOWER LIMIT/NSM
172.16.31.0/20

SUPERNETTING UNEQUAL NETWORK
155.42.62.0/24 ---- 155.42.131.0/24

1. NETWORK = 70 
2. INCREMENT = 64
3. RANGE = 155.42.0.0
           155.42.64.0 ----- 155.42.127.0
           155.42.128.0
4.LOWER = 155.42.64.0  = 8 8 01000000 0 
  UPPER = 155.42.127.0 = 8 8 01111111 0
                       = 8+8+2+0=/18

5.155.42.64.0/18 -- 1ST RANGE

 FOR IP RANGE 155.42.62.0 --- 155.42.63.0
LOWER = 155.42.62.0 = 8 8 00111101 0
UPPER = 155.42.63.0 = 8 8 00111111 0
                    = 8+8+7+0 =/23

5.155.42.62.0/23 --2ND RANGE

FOR IP RANGE 155.42.128.0 --- 155.42.131.0 
155.42.128.0 = 8 8 10000000 0
155.42.131.0 = 8 8 10000011 0
             = 8+8+6 = /22

5.155.42.128.0/22 -- 3RD RANGE


WILDCARD MASK - POINTS TO HOST BITS
STEP 1. COUNT THE NUMBER OF WHOLE 8S 
 1PC OF 8 = 0 AS WIDCARD MASK
FOR THE RAMAINDER  WILDCARD MASK = BITS VALUE - 1 
SAMPLE
/8 = 0.255.255.255
/16 = 0.0.255.255
/24 = 0.0.0.0.255
/32 = 0.0.0.0
/27 = 0.0.0.32 - 1 
    = 0.0.0.31
/20 = 0.0.16-1.255
    = 0.0.15.255
/11 = 0.32-1.255.255
    = 0.31.255.255
/23 = 0.0.2-1.255
    = 0.0.1.255


REVERSED SUPERNETTING W/ WILDCARD MASKS
  
STEP 1. CONVERT WILDCARD MASK TO SUBNET MASK
1 PC OF '0' WM = 1 PC '8' SM
GET REMAINDER + 1, GET HOW MANY BITS

SAMPLE
192.168.10.64    0.0.0.63
1. 0.0.0.63 = 8.8.8.63+1
            = 8.8.8.64  -- GET HOW MANY BITS FROM LEFT
            = 8.8.8.2
            = /26
STEP 2. DO REVERSE SUBNETTING
> INCREMENT = 64
> COPY CLASSFULL ADDRESS BASE ON CLASS
> ADD INCREMENT TO OCTET WHERE SUBNET MASK STOPS

RANGE = 192.168.10.0
        192.168.10.64  ----------- 192.168.10.127 
                  .128
ANSWER - 192.168.10.64 ---- 192.168.10.127

172.16.16.0   0.0.15.255
SOLUTION
0.0.15.255 = 8.8.15+1.0
           = 8.8.16.0  -- GET HOW MANY BITS FROM LEFT
           = /20
LF = 255.255.240.0
172.16.16.0/20

INCREMENT = 16
COPY CLASSFUL  = 172.16.0.0
ADD INC        = 172.16.16.0 -------- 172.16.31.0
                 172.16.32.0      

ANSWER = 172.16.16.0 ---- 172.16.31.0

                   





   
