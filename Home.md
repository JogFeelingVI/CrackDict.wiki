Welcome to the CrackDict wiki!
### 
**1.什么是 CrackDict**
### 
CrackDict旨在解决hashcat在猜解中文wifi密码时遇到的各种问题

###### @lifelse -> 不会开枪的特工 lifelse$outlook^com -_*||

**2.软件如何运行**
### 
软件时Python程序,启动代码为 `python3 ./cuslist.py`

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

**4.运行参数**
### 

* -c1 -c2 -c3 -c4 自定义数据段
* -l 密码生成规则 -c1-4 对应1，2，3，4
* -o 密码输出文件 默认为./cuslist.lst
* -psmin 最小密码位数 默认为8
* -addz 主要针对内建表M,D 默认为1.2.3.4..10.11.12. 加入-addz 之后变更为01.02.03.04...10.11.12

##### `注意 -l 中允许的数值为 1.2.3.4及内建数据表的名称,M.D.d.S.s.P.p.y.f,-c1-4 只允许两种数据类型, 例如 123456 及 abc,dsa,qwe.-c1 123456 将’123456‘识别为列表，python list('123456'), -c1 abc,dsa,qwe 则相当于 python list('abc','dsa','qwe')`

**5.如何生成+86手机号码**
### 
* `↪ python3 ~/Downloads/GitHub/CrackDict/CusList.py -c1 1 -c2 3456789 -l 12ddddddddd`
##### 解析 -c1 1 +86 手机第一位数字都是 1，第二位数字 3-9，第三位数字为0-9 所以是d 后面八位等同，其中前四位为区域码，后面四位为随机数字
* `↪ python3 ~/Downloads/GitHub/CrackDict/CusList.py -c1 1 -c2 3456789 -c3 8721, -l 12d3dddd`
##### 解析 指定中间区域码为 8721 然后生成号码
> * Restore.Point....: 700000/700000 (100.00%)
> * Candidates.#2....: 19587215353 -> 19987219992

**6.如何生成—张XX-的汉语拼音**
###
* `↪ python3 ~/Downloads/GitHub/CrackDict/CusList.py -c1 zhang,Zhang -l 1yy`
##### `解析 -c1 Zhang,zhang 设定姓名拼音，之后用yy补充两个汉字拼音，在-l中 1代表自定义数据段 -c1 y为内置数据列表，密码总数为2*388*388 = 1,400,000`