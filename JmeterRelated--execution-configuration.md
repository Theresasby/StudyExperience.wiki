### 1. Change granularity in overall report 
a. find /bin/user.properties in Jmeter bin folder
b. search parameter "jmeter.reportgenerator.overall_granularity" 
c. change it to expected granularity
### 2. memeory issue caused failure
a. sometimes may face error message below
Uncaught Exception java.lang.StackOverflowError in thread Thread
Uncaught Exception java.lang.OutOfMemoryError
before: 
 if not defined HEAP (
    rem See the unix startup file for the rationale of the following parameters,
    rem including some tuning recommendations
    set HEAP=-Xms1g -Xmx1g -XX:MaxMetaspaceSize=256m
)
After:
 if not defined HEAP (
    rem See the unix startup file for the rationale of the following parameters,
    rem including some tuning recommendations
    set HEAP=-Xms512m -Xmx4000m
    set NEW=-XX:NewSize=256m -XX:MaxNewSize=512m 
)
### 3. Cli mode command 

Mstsc →remote to TAIWKSWPOOL19

CMD→D:→cd D:\CloudMigrationTest\apache-jmeter-5.3\bin→

jmeter -n -t D:\CloudMigrationTest\script\AgentPortal\AgentPortal_onPremUAT.jmx -e -o D:\CloudMigrationTest\reports\AgentPortal\20201127_onpremUAT -l D:\CloudMigrationTest\reports\AgentPortal\20201127_onpremUAT\result.jtl
-n: this specifies JMeter is to run in CLI mode这是指定JMter在CLI模式下运行

-t: name of JMX file that contains the test plan这是要打开的JMX文件

-e: generate report dashboard after load test这是让负载测试后生成报告
-o: output folder where to generate the report dashboard after load test. Folder must not exist or be empty这是生成报告的文件夹。注意文件夹必须是未创建的或文件夹里面是空的
-l: name of JTL file to log sample result to这是要记录示例结果的JTL文件的名称
4. HTML report generated with failure
 if you executed script, only jtl file generated , HTML report is not generated successfully, you can follow below step to re-generate HTML report manually: 
1.在cmd处于jmeter的bin目录下
2.输入以下命令：
jmeter -g D:\CloudMigrationTest\reports\RCON\20201230_RCON_OnpremUATdebugcase1\result.jtl -o D:\CloudMigrationTest\reports\RCON\20201231_RCON_OnpremUAT_1xPeakLoad_Case1
-g：后跟test.jtl（结果树文件）所在的路径
 -o：后跟生成的HTML文件存放的路径
注意：

a.存放HTML报告的文件夹，必须是一个新建的空文件夹;
b.可使用于cmd跑完性能j脚本不生成HTML报告的时候，也可适用于用JMeter跑性能后产生的结果树去生成报告，但是JMeter跑性能的时候只能保存一定数量的结果树，所以太长的case只能在cmd跑，以便于报告保存的完整性。


