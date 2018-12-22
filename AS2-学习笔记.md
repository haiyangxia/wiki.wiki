1. AS2: Applicability Statement 2（适用性声明）
2. MIME：Multipurpose Internet Mail Extension protocol 多用途的网际邮件扩充协议
3. Receipt：收据，指的是消息接受者发送给消息发送者的一个确认收据。
4. Signed receipt, 经过签名的收据。
5. Synchronous Receipt:同步收据。收据返回和发送者发送的信息在同一个httpsession中发生。
6. Asynchronous Receipt:异步收据，收据返回和发送者发送的信息不在同一个http session中发送
7. Message Disposition Notification (MDN 信息处理声明): 用来传送收据的一种消息格式，一个mdn是一个收据。
8. Non-repudiation of receipt (NRR):收据的认可性（或者说收据的作用）当经过签名edi/ec交换信息的原始发送者验证了接收者返回的签名收据时就标志一个法律事件的发生
9. Cryptographic Message Syntax (CMS):加密消息语法，对任意消息进行加密，数字签名、鉴别的一种方法。
10. SHA-1:  一种安全的、用来进行数字签名的hash算法，在AS2中被推荐使用的算法
11. MIC:The message integrity check (MIC), 消息完整性校验，也称为消息的摘要，是hash算法摘要的输出
12. MIME HEADER：一个采用了 MIME协议的电子邮件就叫做MIME邮件，MIME邮件在RFC822文档中定义的邮件头字段的基础上，扩充了一些自己专用的邮件头字段，如使用：Content-Type头字段指定邮件体的MIME类型。
Content-Type:multipart/mixed; boundary="----=_Part_13_15604459.1297646186406".其中，“multipart/mixed”部分说明邮件体中包含有多段数据，每段数据之间使用boundary属性中指定的字符文本作为分隔标识符。
13. Content-Transfer-Encoding HEADER: Content-Transfer-Encoding头字段用于指定MIME消息体中的内容所采用的邮件编码方式：
7bit:指消息体内容全部是没有经过编码的ASCII字符。
8bit:指消息体内容是没有经过编码的原始数据，且其中包含有非ASCII字符的数据。现在的邮件服务器基本上都支持8Bit编码。
BASE64：Base64是将二进制数据转换成可打印的ASCII字符的一种最常见的编码方式，它的基本原理是将一组连续的字节数据按6个bit位进行分组，然后对每组数据用一个ASCII字符来表示。
BINARY：使用文件源内容（HTTP支持）
14. Content-Disposition:Content- Disposition头字段用于指定邮件阅读程序处理数据内容的方式，有inline和attachment两种标准方式，inline表示直接处理，而attachment表示当做附件处理。
15. AS2： AS2协议是用来让贸易伙伴的双方交换EDI数据的协议，AS2协议中的报文分为两种，一种是发送方发送EDI数据的报文，另一种是接收方对收到数据后发送给发送方的消息（也就是Receipt）；首先来看一下发送方发送给贸易伙伴的消息格式。
AS2协议可以选择签名、加密，或者不选择加密、不选择签名，都可以使用HTTP协议进行传输。不签名不加密时，如下图：
![](http://blog.chinaunix.net/attachment/201102/19/13479983_129808750502HD.png)
报文如下：
`POST / HTTP/1.1
as2-version: 1.2
ediint-features: multiple-attachments, CEM
mime-version: 1.0
recipient-address: http://localhost:10080
message-id: <mendelson_opensource_AS2-1297645774218-2@mycompanyAS2_mendelsontestAS2>
as2-from: mycompanyAS2
as2-to: mendelsontestAS2
subject: AS2 message
from: as2@company.com
Connection: close, TE
date: Mon, 14 Feb 2011 09:09:34 CST
content-type: application/EDI-Consent
disposition-notification-to: http://localhost:8080/as2/HttpReceiver
disposition-notification-options: signed-receipt-protocol=optional, pkcs7-signature; signed-receipt-micalg=optional, sha1, md5
content-disposition: attachment; filename="AS2Message8994276009463294233.as2"
host: localhost:10080
Content-Length: 1075
User-Agent: mendelson opensource AS2 1.1 build 33 - www.mendelson-e-c.com
Expect: 100-Continue

ISA*00*ASCENTIAL *01*92511930 *zz*myPartner *zz*myCompany *940401*0942*U*00201*000000002*0*T*>
GS*PO*006250740*3122721850*940401*0942*1*X*002003
ST*850*1 
BEG**BY*ab100**931028
NTE**This is a header message`

这里一个比较重要的概念就是**disposition-notification-to**，这个配置的是发送方需要接受MDN的地址。
如果HTTP请求中Disposition-Notification-To 和Receipt-Delivery-Option标头都没有，表示发送方不需要返回MDN。
如果HTTP请求中有Disposition-Notification-To标头（值无关紧要），Receipt-Delivery-Option标头没有，表示发送方需要同步返回MDN。
如果HTTP请求中有Disposition-Notification-To标头（值无关紧要），也有Receipt-Delivery-Option标头（表示异步返回MDN的URL），表示发送方需要异步返回MDN。

**disposition-notification-options**标头指示MDN的签名行为。
如：Disposition-Notification-Options:
signed-receipt-protocol=required,pkcs7-signature;
signed-receipt-micalg=required,sha1
其中signed-receipt-protocol键指示MDN是否需要签名，signed-receipt-micalg 键指示MDN签名算法。

参考：
https://blog.csdn.net/j7lfhdxh/article/details/54973796

Disposition-notification-options头标志了MDN的特性。在这些选项中最重要是的是MDN的签名选项标志。
实际样式：disposition-notification-options = signed-receipt-protocol=optional, pkcs7-signature; signed-receipt-micalg=optional, sha1, md5






