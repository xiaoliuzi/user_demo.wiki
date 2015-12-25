Welcome to the user_demo wiki!

This little project created a simple server to process the log in requests of the users, and verification the ID & password.

After log in the server, users can send mails to the server, and send mails to ech other users.

Every user can send commands to the server to get the mails, which send to him.

Users ID and messages should be stored in the database of MySQL.

The database has two tables, user table and mails table.

#### Example:

Using the name of the users as the mails address. Such as, someone want to send a mails to 'xlz' with 'aaaaaa' like this:

```
mail xlz aaaaaa
```
Then 'xlz' log in the server, and send the command like this to get mails:
```
getmail
```
Then the server will return the message:
```
1 aaaaaa
```



完成步骤：（待整理）：

- [x] 1.先编写基本的同主机的客户端和服务器通信程序，见chat_simple文件夹下的文件

- [x] 2.编写基本的增删改查操作数据库程序，见mysql目录下，各个文件，详细自己封装的版本，请见main.c

- [x] 3.实现单用户登录，输入用户名和密码，实现多条信息通过socket发送和接收，密码验证，sql命令拼接，字符串比较，服务器发送给客户端登陆成功
- [x] 4.多用户登陆，fork进程，参考UNP多线程echo-server程序
- [X] 5.客户端A登录，验证用户名密码正确以后，发送数据到服务器，并将数据存储到服务器打mail表中，客户端B登录，服务器接收客户端B的请求，并检索数据库，将B的信息返回给B。

- [ ] 5.邮件表，读取邮件表纪录航，读取之后删除邮件表的纪录行，发送和接收使用同一张邮件表，发送负责插入记录，接收方负责检索和删除表

- [ ] 6.md5对密码进行加密，并将加密后的客户端传过来的密码，与数据库中的加密存储的密码进行校验。

- [ ] 7.select/epoll模型优化多用户


优化建议：
- [X] 1.重组项目目录结构
- [ ] 2.把零散的代码封装成函数
- [ ] 3.使用libuv重写邮件服务器
- [X] 4.学习git，看http://iissnan.com/progit/
- [ ] 5.将登录及密码验证的协议解析封装，为以后更多的协议解析做准备
- [ ] 6.优化SQL命令字符串拼接部分，学习SQL注入攻击
- [ ] 7.将字符串判断部分，整合到协议解析中
- [ ] 8.考虑邮件内容长度超过分配的长度，如何处理
- [X] 9.头文件中必须要写include guard。
- [ ] 10.协议解析，数据库，网络操作三者要分离.头文件用来提供每个模块的功能。
- [X] 11.头文件和.c文件对应起来，头文件名和里面的内容对应起来。
- [X] 12.学习C语言的static函数,函数不能写头文件里面，头文件是放函数声明和结构体的。
- [X] 13.代码缩进,对齐
- [X] 14.头文件里面只能放函数，不准放函数定义，函数做什么，头文件里用注释写清楚明白，必须要有。更高的要求：比如，修改记录，版本号，作者名，版权声明等等。
- [ ] 15.参考libuv的头文件uv.h
- [ ] 16.协议解析需要写协议文档，至少要有protocol.txt,来介绍协议格式。
- [X] 17.删除多余的调试用的代码，比如printf
- [ ] 18.考虑登录失败，断线重连怎么办，其他sdk接管了用户密码怎么办？
- [ ] 19.添加合理的登录协议，以及以后的注册协议
- [ ] 20.不断的优化自己的代码
- [ ] 21.使用开源库


