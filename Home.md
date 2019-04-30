Welcome to the CrackDict wiki!
### 
**1.什么是 CrackDict**
### 
CrackDict旨在解决hashcat在猜解中文wifi密码时遇到的各种问题

**2.软件如何运行**
### 
软件时Python程序,启动代码为python3 ./cuslist.py

**3.软件有哪些内建列表**
### 
* M = 1-12 # 月份
* D = 1-31 # 日期
* d = 0-9 # 数字
* s = q,w,e,r,t,y,u,i,o,p,a,s,d,f,g,h,j,k,l,z,x,c,v,b,n,m # 26个键盘字母
* S = s 的大写形式
* f = `,~,!,@,#,$,%,^,&,*,(,),_,-,+,=,[,],{,},\,|,;,:,,,<,.,>,/,?,空格
* p = b,p,m,f,d,t,n,l,g,k,h,j,q,x,r,z,c,s,zh,ch,sh # 汉语拼音中的声母
* P = p 的大写形式
* y = 388个汉语发音 例如 zhanghaoran|张浩然

**4.如何生成+86手机号码**
### 
↪ python3 ~/Downloads/GitHub/CrackDict/CusList.py -c1 1 -c2 3456789 -l 12ddddddddd
解析 -c1 1 +86 手机第一位数字都是 1，第二位数字 3-9，第三位数字为0-9 所以是d 后面八位等同，其中前四位为区域码，后面四位为随机数字
↪ python3 ~/Downloads/GitHub/CrackDict/CusList.py -c1 1 -c2 3456789 -c3 8721, -l 12d3dddd
指定中间区域码为 8721 然后生成号码
Restore.Point....: 700000/700000 (100.00%)
Candidates.#2....: 19587215353 -> 19987219992