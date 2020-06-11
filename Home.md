# Documentation
## Getting started
```
git clone https://github.com/briskinfosec/BHHIT.git
cd BHHIT
chmod +x hhi_check.py
```
## Requirements and Dependencies
* Python-3x 
* Windows or Linux operating system
```
pip3 install -r requirements.txt
```
## Usecases
This will show the help option.
```
Run: ./hhi_check.py -h
```
![](https://github.com/briskinfosec/BHHIT-v1.0/blob/master/images/screenshot_1.png)

By only using this `-u` or `--url` option this option will make the call to scrapy spider and crawl all the links from the target website and perform the attack on redirected urls.
```
./hhi_check.py -u http://testphp.vulnweb.com
```
![](https://github.com/briskinfosec/BHHIT-v1.0/blob/master/images/screenshot_2.png)

Perhaps if you prefer the `-w` or `--wordlist` wordlist integration, this option doesn't invoke the spider but it performs brute-force like test.
```
./hhi_check -u http://testphp.vulnweb.com -w path\to\wordlist.txt 
``` 
![](https://github.com/briskinfosec/BHHIT-v1.0/blob/master/images/screenshot_3.png)
