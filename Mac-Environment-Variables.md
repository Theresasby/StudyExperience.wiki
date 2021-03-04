1.go to findler to find jdk installed "/Library/JAVA/JavaVirtualMachines/jdk1.8/content/Home"
2. vim ./bash_profile
3. input
JAVA_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_40.jdk/Contents/Home

PATH=$JAVA_HOME/bin:$PATH:.

CLASSPATH=$JAVA_HOME/lib/tools.jar:$JAVA_HOME/lib/dt.jar:.

export JAVA_HOME

export PATH

export CLASSPATH
4. source .bash_profile
5. verify echo $JAVA_HOME


