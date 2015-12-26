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



思维导图：（待整理）：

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

##### 同步IO和异步IO的区别，阻塞与非阻塞的区别

“阻塞”与"非阻塞"与"同步"与“异步"不能简单的从字面理解，提供一个从分布式系统角度的回答。

1. 同步与异步
同步和异步关注的是**消息通信机制** (synchronous communication/ asynchronous communication)所谓同步，就是在发出一个*调用*时，在没有得到结果之前，该*调用*就不返回。但是一旦调用返回，就得到返回值了。
换句话说，就是由*调用者*主动等待这个*调用*的结果。

而异步则是相反，** *调用*在发出之后，这个调用就直接返回了，所以没有返回结果**。换句话说，当一个异步过程调用发出后，调用者不会立刻得到结果。而是在**调用**发出后，**被调用者**通过状态、通知来通知调用者，或通过回调函数处理这个调用。

典型的异步编程模型比如Node.js.

举个通俗的例子：
你打电话问书店老板有没有《分布式系统》这本书，如果是同步通信机制，书店老板会说，你稍等，”我查一下"，然后开始查啊查，等查好了（可能是5秒，也可能是一天）告诉你结果（返回结果）。
而异步通信机制，书店老板直接告诉你我查一下啊，查好了打电话给你，然后直接挂电话了（不返回结果）。然后查好了，他会主动打电话给你。在这里老板通过“回电”这种方式来回调。

2. 阻塞与非阻塞
阻塞和非阻塞关注的是**程序在等待调用结果（消息，返回值）时的状态**.

阻塞调用是指调用结果返回之前，当前线程会被挂起。调用线程只有在得到结果之后才会返回。非阻塞调用指在不能立刻得到结果之前，该调用不会阻塞当前线程。

还是上面的例子，
你打电话问书店老板有没有《分布式系统》这本书，你如果是阻塞式调用，你会一直把自己“挂起”，直到得到这本书有没有的结果，如果是非阻塞式调用，你不管老板有没有告诉你，你自己先一边去玩了， 当然你也要偶尔过几分钟check一下老板有没有返回结果。在这里阻塞与非阻塞与是否同步异步无关。跟老板通过什么方式回答你结果无关。

在处理 IO 的时候，阻塞和非阻塞都是同步 IO。只有使用了特殊的 API 才是异步 IO。

<table>
    <tr>
        <th rowspan="2">同步</th>
        <th colspan="2">IO multiplexing(select/poll/epoll)</th>
    </tr>
    <tr>
        <td>阻塞</td>
        <td>非阻塞</td>
    </tr>
</table>

<table>
    <tr>
        <th rowspan="2">异步</th>
        <th >Linux</th>
        <th >Windows</th>
        <th >.NET</th>
    </tr>
    <tr>
        <td>AIO</td>
        <td>IOCP</td>
        <td>BeginInvoke/EndInvoke</td>
    </tr>
</table>

