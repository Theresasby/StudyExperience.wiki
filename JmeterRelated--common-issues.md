这里想跟大家share 一下性能测试中遇到的一些问题
### 1.用正则提取器取出response 信息中多个变量value
当我们要在response信息中提取value时大多数情况下会选择用json提取器，可是如果遇到下面的json对象则无法使用
{"success":"true","code":"200","message":"","detailedMessage":"","paymentInfo":{"paymentRequestParams":"vpc_CardNum=5123450000000008&vpc_Version=1&vpc_OrderInfo=ECM210210000001&vpc_AccessCode=90B4FD1E&vpc_Currency=HKD&vpc_ReturnURL=https%3A%2F%2Fishopuat2.aia.com.hk%2Fen%2Fpayment-return-page.html&vpc_Amount=10310&vpc_gateway=ssl&vpc_Locale=en&vpc_MerchTxnRef=**ECM210210000001**&vpc_CardSecurityCode=100&vpc_SecureHashType=SHA256&vpc_Command=pay&vpc_CardExp=2105&vpc_SecureHash=**5A30BC34DA729772BA277EA782B4E6A93778C77A32A54C2E6DF21097536A29D0**&vpc_Merchant=**TEST010814133**","paymentGatewayUrl":"https://migs.mastercard.com.au/vpcpay","policyNo":"M880125147","isNewPolicy":"N","hasOtherActivePolicy":"Y","cashierRefNo":null}}

如果要取出标黄的值可以用正则提取器
 

这时vpc_OrderInfo的值是  ${TravelPayment_g1}  vpc_MerchTxnRef的值是  ${TravelPayment_g3}      vpc_SecureHash的值是  ${TravelPayment_g5}    vpc_Merchant的值是  ${TravelPayment_g7}
### 2.当response信息是html text时用xpath提取器得到目标value
<body onload="onLoad()">
<form name="PAReq" action="https://ap.gateway.mastercard.com/acs/MastercardACS/ac9c4420-dbf5-4603-9bf7-0b28483971dc" method="POST">
<input type="hidden" name="PaReq" value="eAFVUl1vgjAUfTfxPxCy19EP0BBzqcGhkajMONzD3hpohE1A+Zj679eCzI00DedcenruucD0mh21b1FWaZE7OjGwrok8KuI0Pzj6Plw82/qUDQcQJqUQ3puImlIw2Iiq4gehpbGjm3hsURub1pjoDLbuTpwZ3BWZFDQooB7Kg2WU8LxmwKPzzA/YyMRkjAHdIWSi9D2GCbaJRUwTq4cA6mjIeSaY67uaH4TzXeCG/mvgrrW1v/HDuQeorUNUNHld3phpWYB6AE15ZEldn6oJQpfLxTR4yo2oyIzkC5AqAnq42zbKZyVbvaYx4x/N7LbZXVY4p8SdF4s9eV9/BkdqWg4g9QXEvBaMYkrU0jCZWOMJlX21PPBMWWLLlac92dTAtmy4o+CkbnI7YFNV+cuAzLuUA+mb6RGI66nIhdSU6f6+A3r4flmqjKNapjki0uiojVJt6vKuoFRSGZS0PGplFACkjqL7IGUm7agl8+8XGA5+ABNes/4=">
<input type="hidden" name="TermUrl" value="https://migs.mastercard.com.au/ssl?paymentId=4065117798620747459">
<input type="hidden" name="MD" value="30642803461">

<table width="300" cellpadding="0" cellspacing="0" border="0">
    <tr>
        <td width="19" height="20">&nbsp;</td>
        <td width="151">&nbsp;</td>
        <td>&nbsp;</td>
    </tr>
<tr>
如果要取出第一个标黄的值可使用 .//form[@name="PAReq"]/@action
如果要取出第一个标黄的值可使用 .//input[@name="PaReq"]/@value
如果要取出第一个标黄的值可使用 .//input[@name="MD"]/@value
Note: 注意勾选上“Use Tidy” 默认没有勾选
 
### 3.当目标cookie 的name是个变量时如何动态取到他的value
在debug simpler中可以看到带有很多含有COOKIE_ 键值对 这些都是测试中产生的cookie 
 
当我们要取出第一个标黄的cookie的value时可以直接用 ${ COOKIE_JSESSIONID}
当我们要取出第二个标黄的cookie的value时我们发现这个cookie的name是个变量 此时不能再用${COOKIE_PAY4065117798620747459} 需要动态获取
A.	先找到这个cookie是在哪一个request 返回时被set进去的然后在这个request下加一个JSR223后置处理器或者下一个request加一个JSR223前置处理器
B.	在自定义变量中为添加一个新变量 
 
C． 添加一个HTTP Cookie Manager 并在jmeter.properties文件里将CookieManager.save.cookies=false改为CookieManager.save.cookies=true
D． 在JSR223中将对应的cookie的值赋给刚才在B中新添加的变量
 
### 4.SQL Server Management Studio 监控数据库性能
               A，下载SQL Server Management Studio
               B． 连接到数据库 
              C．开启Activity Monitor （右上角红线那个）
 

Note: 这个工具目前只适用于SQL Server 和Azure SQL  而且对权限要求高如果要使用这个工具需要提前跟开发和客户那边确定好是否可以提供相关权限 
     下图是开发UAT那边自己的权限都不够
 
### 5.如果大家选择Blazemeter去跑脚本的话当request非常多的时候会发现Blazemeter展示的report里的request是不全的
            因为Blazemeter的report最多展示120个request这时可以将Blazemter里面的log压缩包下载下来再用jmeter将其转换成jmeter的report， 
A.	选择logs 下载actifacts.zip文件并解压
 
B.	打开Jmeter  tools—> Generate HTML report
 
C.	Result file: 刚刚A里下载的解压文件里的KPI.jtl        
 user.properties file:  Blazemeter的property文件 (please check the attachment)   
output directory: 你希望report输出在哪个文件夹下
 
