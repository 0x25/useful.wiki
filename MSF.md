start postgresql on boot  
`update-rc.d postgresql enable`

init database  
`msfdb init`

start msf  
`msfconsole`

database status in msf  
```
msf > db_status
[*] postgresql connected to msf
```
show workspace (default is *)
```
msf > workspace 
* default
```
add a workspace (-a)
```
msf > workspace -a test
[*] Added workspace: test
msf > workspace
  default
* test
```

delete a workspace (-d)

select workspace
```
msf > workspace test
```

import xml nmap in workspace (see [nmap beautifull HTML](https://github.com/0x25/useful/wiki/nmap))
```
msf > db_import /test/192.168.0.0.nmap.xml
[*] Importing 'Nmap XML' data
[*] Import: Parsing with 'Nokogiri v1.8.1'
[*] Importing host 192.168.0.15
[*] Importing host 192.168.0.45
[*] Importing host 192.168.0.47
[*] Importing host 192.168.0.251
[*] Importing host 192.168.0.254
[*] Importing host 192.168.0.40
[*] Successfully imported /test/192.168.0.0.nmap.xml
```

show hosts in workspace
```
msf >  hosts

Hosts
=====
address        mac                name  os_name     os_flavor  os_sp  purpose  info  comments
-------        ---                ----  -------     ---------  -----  -------  ----  --------
192.168.0.1x   6c:3b:e5:xx:xx:xx        VxWorks                       device         
192.168.0.4x                            Android                2.X    device         
192.168.0.4x   e0:06:e6:xx:xx:xx        Unknown                       device         
192.168.0.4x   54:e1:ad:xx:xx:xx        Windows XP                    client         
192.168.0.25x  00:08:9b:xx:xx:xx        Linux                  2.6.X  server         
192.168.0.25x  00:24:d4:xx:xx:xx        Linux                  2.6.X  server         
```

search in fields (-S <search>)  
```
msf >  hosts -S linux

Hosts
=====

address        mac                name  os_name  os_flavor  os_sp  purpose  info  comments
-------        ---                ----  -------  ---------  -----  -------  ----  --------
192.168.0.25x  00:08:9b:xx:xx:xx        Linux               2.6.X  server         
192.168.0.25x  00:24:d4:xx:xx:xx        Linux               2.6.X  server         
```

show services  
```
msf> services

Services
========

host           port   proto  name          state  info
----           ----   -----  ----          -----  ----
192.168.0.1x   80     tcp    http          open   HP Deskjet 3520 series printer http config Serial CN2CxxxxxK05SY
192.168.0.1x   443    tcp    ssl/http      open   HP Deskjet 3520 series printer http config Serial CN2CxxxxxK05SY
192.168.0.1x   631    tcp    http          open   HP Deskjet 3520 series printer http config Serial CN2CxxxxxK05SY
192.168.0.1x   8080   tcp    http          open   HP Deskjet 3520 series printer http config Serial CN2CxxxxxK05SY
192.168.0.1x   9100   tcp    jetdirect     open   
192.168.0.4x   135    tcp    msrpc         open   Microsoft Windows RPC
...
...
```

filter on services (-S )
```
> services -S smb

Services
========

host           port  proto  name         state  info
----           ----  -----  ----         -----  ----
192.168.0.25x  139   tcp    netbios-ssn  open   Samba smbd 3.X - 4.X workgroup: XXXX
192.168.0.25x  445   tcp    netbios-ssn  open   Samba smbd 4.4.16 workgroup: XXXX
```

set RHOST in msf module (work with multiple result)
```
msf >  hosts -S 0.25x -R

Hosts
=====

address        mac                name  os_name  os_flavor  os_sp  purpose  info  comments
-------        ---                ----  -------  ---------  -----  -------  ----  --------
192.168.0.25x  00:24:d4:xx:xx:xx        Linux               2.6.X  server         

RHOSTS => 192.168.0.25x
```

