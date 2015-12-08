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

- [ ] 3.实现单用户登录，输入用户名和密码，实现多条信息通过socket发送和接收，密码验证，sql命令拼接，字符串比较，服务器发送给客户端登陆成功
- [ ] 4.多用户登陆，fork进程，参考UNP多线程echo-server程序

- [ ] 5.邮件表，读取邮件表纪录航，读取之后删除邮件表的纪录行，发送和接收使用同一张邮件表，发送负责插入记录，接收方负责检索和删除表

- [ ] 6.md5对密码进行加密，并将加密后的客户端传过来的密码，与数据库中的加密存储的密码进行校验。

- [ ] 7.select/epoll模型优化多用户






