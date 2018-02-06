# 说明：此文档仅适用于版本1.3及之前的插件
#                             HTTP API FOR CoolQ 说明文档 兼容版
# **静态功能（插件向接口提交并接收返回处理）**
_注：静态功能交互中变量大驼峰法命名（首字母大写）_
## 插件向接口提交信息数据类型：（JSON）
### [查看Type详细说明](#%E6%8F%92%E4%BB%B6%E5%90%91%E6%8E%A5%E5%8F%A3%E6%8F%90%E4%BA%A4%E6%95%B0%E6%8D%AEtype%E5%8F%8Asubtype)
```````
{ 
    "Myqq": "机器人QQ",
    "Type": "接收到消息类型，如 1 好友信息 2,群信息 3,讨论组信息 ",
    "SubType": "",
    "Group": "来源群号",
    "Discuss": "来源讨论组号",
    "Comments": "接收到转账时留言",
    "Money": "接收到转账时金额（数字）",
    "Number": "接收到转账时订单号",
    "QQ": "主动发送这条消息的QQ，踢人时为踢人管理员QQ",
    "ObjectQQ": "被动触发的QQ，如某人被踢出群，则此参数为被踢出人QQ",
    "Msg": "此参数有多重含义，常见为：对方发送的消息内容，但当消息类型为 某人申请入群，则为入群申请理由"
}
```````

## 插件处理接口返回数据：（JSON,可多条消息发送）
### [查看Type及SubType详细说明](#%E6%8F%92%E4%BB%B6%E8%BF%94%E5%9B%9E%E5%A4%84%E7%90%86type%E5%8F%8Asubtype)
```````
{
    "data": [
        {
            "Type": "发送消息类型， 1 好友信息 2,群信息 3,讨论组信息 ",
            "SubType": "",
            "Group": "发送的群号或者讨论组号",
            "QQ": "发送的QQ",
            "Msg": "消息",
            "Send": "1"
        },
        {
            "Type": "发送消息类型， 1 好友信息 2,群信息 3,讨论组信息 ",
            "SubType": "",
            "Group": "发送的群号或者讨论组号",
            "QQ": "发送的QQ",
            "Msg": "消息",
            "Send": "1"
        }
    ]
}
```````

# **动态功能（PHP SDK）**

_注：按函数头注释描述，部分兼容功能无法使用，后期修复_
```````
**
/**
     * IRSDK constructor. 构造函数，必须调用
     * @param null $URL 推送地址及端口
     * @param null $serverKey 验证key
     * @param null $serverSecret 验证secret
     * @param null $serverVerfy 是否开启验证
     */
    public function __construct($URL=null,$serverKey=null,$serverSecret=null,$serverVerfy=null)
```````
```````
/**
     * 获取陌生人信息
     * @param $QQ
     * @return mixed  返回包含 Old Name Gender
     */
    public function getStrangerInfo($QQ)
```````
```````
 /**
     * @param $QQ
     * @return mixed
     */
    public function getLoginQQ()
```````
```````
  /**
     * @return mixed  直接返回群列表数组
     */
    public function getGroupList()
```````
```````
 /**
     * @return mixed
     */
    public function getFriendList()
```````
```````
/**
     * @param $groupid
     * @return mixed
     */
    public function getGroupMemberList
```````
```````
 /**
     * 获取群公告
     * @param $groupid
     * @return mixed
     */
    public function getGroupNotice($groupid)
```````
```````
 /**
     * 获取收取图片信息
     * @param $imageFile  即[CQ:image,file=04AE5073B45B24AAC93841D010603049.jpg]中的04AE5073B45B24AAC93841D010603049.jpg
     * @return mixed json['url'=>,'width'=>,...]
     */
    public function getImageInfo($imageFile)
```````
```````
/**
     * 发送私聊消息
     * @param $QQ
     * @param $Msg
     * @param int $type 消息类型 1普通消息，2 XML消息，3 JSON消息
     * @param int $subtype  type=1：气泡ID，默认-1。type=2：xml消息子类型 ，0为基本（默认），2为点歌。type=3：JSON消息发送方式，1为普通（默认），2为匿名
     * @return mixed
     */
    public function sendPrivateMsg($QQ,$Msg,$type=1,$subtype=-1)
```````
```````
 /**
     * 发送群消息
     * @param $Group
     * @param $Msg
     * @param int $type 消息类型 1普通消息，2 XML消息，3 JSON消息
     * @param int $subtype type=1：气泡ID，默认-1。type=2：xml消息子类型 ，0为基本（默认），2为点歌。type=3：JSON消息发送方式，1为普通（默认），2为匿名
     * @return mixed
     */
    public function sendGroupMsg($Group,$Msg,$type=1,$subtype=-1)
```````
```````
  /**
     * @param $Discuss
     * @param $Msg
     * @param int $type 消息类型 1普通消息，2 XML消息，3 JSON消息
     * @param int $subtype type=1：气泡ID，默认-1。type=2：xml消息子类型 ，0为基本（默认），2为点歌。type=3：JSON消息发送方式，1为普通（默认），2为匿名
     * @return mixed
     */
    public function sendDiscussMsg($Discuss,$Msg,$type=1,$subtype=-1)
```````
```````
/**
     * 发送窗口抖动
     * @param $QQ
     * @return mixed 失败返回-1
     */
    public function sendShake($QQ)
```````
```````
 /**
     * 向QQ点赞
     * @param $QQ
     * @return mixed
     */
    public function sendLike($QQ,$count=1)
```````
```````
 /**
     * 退群
     * @param $Group
     * @return mixed 失败返回-1
     */
    public function setGroupQuit($Group)
```````
```````

    /**
     * 申请加群
     * @param $Group
     * @param string $Msg
     * @return mixed 失败返回-1
     */
    public function setGroupJoin($Group,$Msg='加群理由')
```````
```````
 /**
     * @param $Group
     * @param null $QQ 为空时表示全群禁言
     * @param int $time 为0时表示解除禁言 单位秒，至少10秒
     * @return mixed 失败返回-1
     */
    public function setGroupBan($Group,$QQ=null,$time=10)
```````
```````
 /**
     * 设置踢人
     * @param $Group
     * @param $QQ
     * @param bool $neverIn 为真时不允许申请加入
     * @return mixed 失败返回-1
     */
    public function setGroupKick($Group,$QQ,$neverIn=false)
```````
```````
 /**
     * 设置群名片
     * @param $Group
     * @param $QQ
     * @param null $card
     * @return mixed 失败返回-1
     */
    public function setGroupCard($Group,$QQ,$card=null)
```````
```````
 /**
     * 设置群管理员
     * @param $Group
     * @param $QQ
     * @param bool $become true设置，false 取消
     * @return mixed 失败返回-1
     */
    public function setGroupAdmin($Group,$QQ,$become=false) 
```````
```````

    /**
     * 入群请求处理
     * @param $Group
     * @param $QQ
     * @param $inType
     * @param bool $agree
     * @param null $Msg 拒绝时的理由
     * @return mixed 失败返回-1
     */
    public function setGroupRequest($Group,$QQ,$inType,$agree=true,$Msg=null)
```````
```````
  /**
     * 发群公告
     * @param $Group
     * @param $title
     * @param $content
     * @return mixed 失败返回-1
     */
    public function setGroupNotice($Group,$title,$content)
```````
```````
  /**
     * 发群作业
     * @param $Group
     * @param $homeworkName
     * @param $title
     * @param $content
     * @return mixed 失败返回-1
     */
    public function setGroupHomework($Group,$homeworkName,$title,$content)
```````




# **数据类型**
## 插件向接口提交数据Type及SubType

Type 说明 其子消息类型(SubType，没说明默认为空)
* 1 私聊信息 
* 2 群消息 
* 3 讨论组信息 





## 插件返回处理Type及SubType
Type 说明 其子消息类型(SubType，没说明默认为空)
* 1 私聊信息 
* 2 群消息 
* 3 讨论组信息 


# **使用说明**
## 插件使用说明
首次使用请打开插件设置，提供两种模式。如下：
### 纯使用者
可直接使用对接的功能，许多功能只需要一个插件。
在设置页面选择QQ->点击启动标记->填入授权码（在[http://work.ksust.com](http://work.ksust.com)申请授权码）->保存重载即可
### 开发者
在设置页面选择QQ->点击启动标记->设置接收服务器->设置监听端口（需要开启点击开启标记）->设置定时任务（需要开启点击开启标记）->进入文档界面

## SDK使用说明
```````
//SDK放在lib目录下时
include "lib/CQSDK.php";
$IR=new CQSDK("http://插件所在服务器IP:监听端口");
$IR->sendPrivateMsg('接收者QQ','Hello word!');
//即可实现主动发送QQ消息
```````
## 自定义标签说明（卡片，注意标签中不要出现空格或换行）
**标签 功能（暂时只用在IRQQ）**


### **交流群 537419179（校园在线-开发群）**