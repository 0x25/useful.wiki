https://github.com/codingo/Interlace

```cd /opt  
git clone  https://github.com/maaaaz/nmaptocsv.git  
git clone https://github.com/drwetter/testssl.sh.git  
git clone https://github.com/codingo/Interlace.git  
cd Interlace
sudo apt install python-pip3
pip3 install setuptools
python3 setup.py install
```

interlace -o output -cL cli_discover.txt -p 80,443 -tL targets.txt

cli_discover.txt  
```mkdir -p _output_/nmap/fast _output_/nmap/normal _output_/nmap/full _output_/nikto/ _output_/testssl  
touch _output_/dig.log _output_/whois.log _output_/host.log  
nmap _target_ -F --open -n -Pn -sV -sC -oA _output_/nmap/fast/_target_-fast  
nmap _target_ -Pn --open -n -sV -sC -oA _output_/nmap/normal/_target_-normal  
nmap _target_ -Pn --open -p- -n -oA _output_/nmap/full/_target_-full  
nikto --host _target_:_port_ > _output_/nikto/_target_-nikto.txt  
dig _target_ >> _output_/dig.log  
whois _target_ >> _output_/whois.log  
host _target_ >> _output_/host.log  
/opt/testssl.sh/testssl.sh --htmlfile _output_/testssl/ _target_  
_blocker_  
xsltproc _output_/nmap/fast/_target_-fast.xml -o _output_/nmap/fast/_target_-fast.html  
xsltproc _output_/nmap/normal/_target_-normal.xml -o _output_/nmap/normal/_target_-normal.html  
xsltproc _output_/nmap/full/_target_-full.xml -o _output_/nmap/full/_target_-full.html  
/opt/nmaptocsv/nmaptocsv.py -i _output_/nmap/fast/_target_-fast.nmap > _output_/nmap/fast/_target_-fast.csv  
/opt/nmaptocsv/nmaptocsv.py -i _output_/nmap/normal/_target_-normal.nmap > _output_/nmap/nomrmal/_target_-normal.csv  
/opt/nmaptocsv/nmaptocsv.py -i _output_/nmap/full/_target_-full.nmap > _output_/nmap/full/_target_-full.csv  
```
