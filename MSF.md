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
