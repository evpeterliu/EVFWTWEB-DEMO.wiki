Welcome to the EVFWTWEB-DEMO wiki!
# CRM系统快速对接经验


## CRM对接最常用的接口：接口详情可以查询关键词获取，部分接口复制时可能个别符号有错误或多包含了空格，请接口文档为准。注意命令有空格，有中文符号会指令报错。

### **一、基础连接**
* websocket服务的对心跳包间隔要求，这是协议自身需要的；发送心跳包 建议 30s-60s 发一次。
* 连接地址ws://127.0.0.1:8555/api
* 请确保web客户端已经启动，如果还是连接失败请检查windows 8555端口是否被占用。
* 对浏览器没有特殊要求，演示demo 建议使用谷歌或IE或 Edge 等打开调试，对于火狐等浏览器需要进行安全权限设定方可连接。
* 服务连接详情：
[服务连接](服务连接.md)
* 调用“已连接设备列表”接口获取已连接设备序列号，只需要针对已连接的**设备序列号**交互信息就可以了。通过序列号指定设备操作。
[已连接设备列表](已连接设备列表.md)


### **二、呼叫动作相关接口**
* 通话状态会在JS消息里主动上报。具体查看 “参数格式” 资料即可。
  RealTimeState     //设备实时状态（状态变化时上报）  
Server Send [45aa623ec8ba41b3b4ce03cb5a50946e]: {"data":null,"devicename":"EV78520201206413","type":"RealTimeState","message":null,"dynamicdata":{"realtimestate":"outgoing","number":"13893137607","talkid":"EV7852020120641320210701091031429","type":"out","extraparam":""}}
* 实时状态有：呼入，呼入，呼出接通，呼入接通，挂断，空闲，对方振铃等参数。（振铃状态有的运营商可能没有返回，不宜依赖。）
* 拨号时可以传入自定义参数，作为呼叫对应，
* talkid，由客户端生成作为通话标记。用于web断开再连接判断是否当前通话。
* extraparam ，为自定义参数用拨号时，CRM自定义参数。
* 设备外呼屏幕号码可以设置为隐藏中间4位： 138xxxx9400 。
webSocket.send('{"command":"SetOutHideNumber\_Multi","arguments":{"content":"1","devicename":"EV78520200600112"}}');
webSocket.send('{"command":"SetInHideNumber_Multi","arguments":{"content":"1","devicename":"EV78520200600112"}}');
* 客户端可以提供弹窗，开启接口为 来点弹窗 “InCallPoPup” 与 去电弹窗 “OutCallPoPup”
webSocket.send('{"command":"OutCallPoPup","arguments":{"content":"1"}}');
webSocket.send('{"command":"InCallPoPup","arguments":{"content":"1"}}');
* 通话后拨分机功能，参考“DTMF发送”接口，实现通话中输入按键转接分机。
* 关于"呼入接听动作","挂断动作"，拨号动作不需要做特殊状态关联。（例如没注册到网络不能拨号这种关联可以不做，因为个别电信卡需要拨打一个电话才能快速注册网络可能。）
* 每个动作都会有成功与失败，注意遇到失败时，逻辑不要卡死。**拨号动作返回失败**，相当于挂断。因为没有发起呼叫所以不会有挂断上报。
* 建议设备断开再连接时，调用[获取当前通话状态](获取当前通话状态.md)接口，查询USB断开前是不是还有通话进行。有的话进行状态显示录音等。


* 接口详情：
[呼叫功能](呼叫功能.md)
[参数格式](%E5%8F%82%E6%95%B0%E6%A0%BC%E5%BC%8F.md)

### **三、换卡操作**
* **顺序换卡接口 CBSwitchNext_Multi（推荐）**
该接口会开启自动判断是否有SIM卡的判断，当前使用位置sim卡被拔出时，会自动跳到下一个可使用的卡槽位置。
调用该接口时，会自动关闭“指定换卡接口”。
webSocket.send('{"command":"CBSwitchNext_Multi","arguments":{"devicename":"EV78520200600112"}}');
* **指定换卡接口 CBSwitch\_Multi（手动换卡）**
该接口相当于手动换卡接口，关闭了是否有sim卡的判断。当前使用位置sim卡被拔出，sim卡位置也不会跳走。
启动指定换卡接口后，自动关闭顺序换卡接口。
* **获取当前使用卡槽位置**
webSocket.send('{"command":"GetCBCurrSim_Multi","arguments":{"devicename":"EV785B20210600005"}}');
返回：
{"data":{"cid":null,"invoke_command":"GetCBCurrSim_Multi","state":true},"devicename":"EV785B20210600005","type":"CommandResponse","message":null,"dynamicdata":{"simid":1,"layerid":0}}

* **获取所有卡槽状态**
(英文逗号分隔 0：无卡 1：有卡) (考虑兼容卡板产品所以返回是16个卡槽位置，只需要对应产品卡槽数量·X，取前X位即可。) 
webSocket.send('{"command":"GetCBCurrState_Multi","arguments":{"devicename":"EV78520200600112"}}');
返回：{"data":{"cid":null,"invoke_command":"GetCBCurrState_Multi","state":true},"devicename":"EV785B20210600005","type":"CommandResponse","message":null,"dynamicdata":"1,1,0,0,0,0,0,0,0,0,0,0,0,0,0,0"}
* 接口详情
[换卡功能](%E6%8D%A2%E5%8D%A1%E5%8A%9F%E8%83%BD.md)


### **四、通话录音与通话记录**


#### ***4.1 自动录音并自动推送到指定位置（推荐）***
* 该接口配置后，在电话接通后会自动开始录音，通话结束生成录音文件与通话记录；自动通过指定方式传输至指定位置。
* 连接设置一次，不修改不需要每次拨号都设置。
* 自动推送通话记录，建议只取自己需要的字段，这样后期通话记录增加字段可以不受影响。
* 可以应对客户拨号后关闭网页的场景，客户拨号后关闭网页仍然可以传送通话录音与通话记录；有效的防止通话录音的丢失。
* 可以通过自定义参数实现“唯一性” ，“对应性”。
   "pid":"123",                                 //企业pid  
   "userWid":"321",                        //用户id
   "callId":"test\_1",                        //callid
* 自动推送失败可通过重传机制继续重传。
* 通话记录自动推送为POST 表单方式，建议配置为校验通话记录是否成功。
autouploadlogtype //上传通话记录类型 0：http发送不验证返回结果 1：http发送验证返回结果(接收成功后，需要服务器返回 "true" 字符串)
* 通话录音推送方式目前 “POST表单方式”，“阿里OSS云存储”，“腾讯COS云存储” 等三种方式。
* 接口详情如下：
[自动录音&推送](%E8%87%AA%E5%8A%A8%E5%BD%95%E9%9F%B3%E6%8E%A8%E9%80%81.md)


#### ***4.2 手动控制录音及手动推送到指定位置***
* 手动控制录音与手动推送的优点是可以灵活控制，缺点是依赖网页，如果网页关闭则失去控制，造成漏掉操作。
* 手动推送录音也有三种方式: “POST表单方式”，“阿里OSS云存储”，“腾讯COS云存储” 等三种方式。
* 通话记录需要在JS 消息中 获取。
  CallRecord //通话记录（通话结束后上报）  
                 dynamicdata参数结构：                      
                 type                                                 //类型 0：呼出 1：呼入  
                 state                                                //应答状态  
                 {  
                          0：                                         // 呼出 ，对方未振铃，可能是空号  
                          1：                                         // 呼出 ，对方未接听  
                          2：                                          //接通  
                          3：                                         // 呼入，未接来电  
                 }  
                 starttime                                          //开始时间  
                 answertime                                      //接听时间  
                 endtime                                            //结束时间  
                 number                                            //号码  
                 talkid                                            //通话id
* 通话中呼入的号码会自动挂断并生成一条特殊的通话记录CallRecordLast。
  dynamicdata参数结构：   （CallRecord 与CallRecordLast 结构相同）                   
* 接口详情如下：
[录音放音](%E5%BD%95%E9%9F%B3%E6%94%BE%E9%9F%B3%E7%9B%B8%E5%85%B3.md)










