此文档主要介绍配置和使用本地模式的single node cluster mode 的Jstrom环境来进大数据实时计算分析的测试

分两个部分来介绍，“如何使用”和“如何搭建”，在我们现有的Hackathon平台里面已经搭建好了该环境的模板,参赛人员或者用户可以直接使用即可；

#1.如何使用
  使用jstorm来进行数据分析计算，实际上就直接通过jstorm的命令行来提交一个Topology任务即可

提交这个任务需要事先准备好一个完整的正确的Jar文件，具体可以通过eclipse把一个项目导出生成该jar文件即可，这边提供一个仅供参考的一个小的project例子。   
  
该project主要包含三个class：`Topology.java`,`Spout.java`和`Bolt.java`，注意在测试手动编写该project的时候，注意提前导入整个project需要的lib库，该库文件存放在jstorm-0.9.6的包里面。   
   
本次测试环境是在/usr/local/jstorm/里面的`jstorm-client-0.9.6.2.jar`和`jstorm-client-extension-0.9.6.2.jar`两个文件导入即可；

  三个java类文件具体内容，如下：
#####Topology.java 
```java
    package storm;
    import backtype.storm.Config;
    import backtype.storm.StormSubmitter;
    import backtype.storm.generated.AlreadyAliveException;
    import backtype.storm.generated.InvalidTopologyException;
    import backtype.storm.topology.TopologyBuilder;
    import backtype.storm.utils.Utils;

    public class Topology {
               public static void main(String[] args) throws AlreadyAliveException, InvalidTopologyException {
            TopologyBuilder builder = new TopologyBuilder();
            builder.setSpout("randomHelloWorld", new Spout(), 10);
            builder.setBolt("HelloWorldBolt", new Bolt(), 1).shuffleGrouping("randomHelloWorld");
            Config conf = new Config();
            conf.put(Config.NIMBUS_HOST, "localhost");   /*指定nimbus的host*/
            conf.put(Config.NIMBUS_THRIFT_PORT, 7627);   /*指定nimbus的port*/
            conf.setDebug(true);
            if(args!=null && args.length > 0) {
                conf.setNumWorkers(3);
                StormSubmitter.submitTopology(args[0], conf, builder.createTopology());
            } else {
            }
        }
    }
```
#####Spout.java
```java
package storm;
import backtype.storm.spout.SpoutOutputCollector;
import backtype.storm.task.TopologyContext;
import backtype.storm.topology.OutputFieldsDeclarer;
import backtype.storm.topology.base.BaseRichSpout;
import backtype.storm.tuple.Fields;
import backtype.storm.tuple.Values;
import java.util.Map;
import java.util.Random;

public class Spout extends BaseRichSpout{
    private SpoutOutputCollector collector;
    private int referenceRandom;
    private static final int MAX_RANDOM = 10;
    public HelloWorldSpout() {
        final Random rand = new Random();
        referenceRandom = rand.nextInt(MAX_RANDOM);
    }

    @Override
    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("sentence"));
    }

    @Override
    public void open(Map conf, TopologyContext topologyContext, SpoutOutputCollector collector) {
        this.collector = collector;
    }

    @Override
    public void nextTuple() {
        final Random rand = new Random();
        int instanceRandom = rand.nextInt(MAX_RANDOM);
        if(instanceRandom == referenceRandom){
            collector.emit(new Values("Hello World"));
        } else {
            collector.emit(new Values("Other Random Word"));
        }
    }
}
```
#####Bolt.java
```java
package storm;
import backtype.storm.task.OutputCollector;
import backtype.storm.task.TopologyContext;
import backtype.storm.topology.OutputFieldsDeclarer;
import backtype.storm.topology.base.BaseRichBolt;
import backtype.storm.tuple.Tuple;
import java.util.Map;

public class Bolt extends BaseRichBolt {

    @Override
    public void prepare(Map map, TopologyContext topologyContext, OutputCollector outputCollector) {
    }

    @Override
    public void execute(Tuple tuple) {
        String test = tuple.getStringByField("sentence");
        if(test == "Hello World"){
            myCount++;
            System.out.println("Found a Hello World! My Count is now: " + Integer.toString(myCount));
        }
    }

    @Override
    public void declareOutputFields(OutputFieldsDeclarer outputFieldsDeclarer) {
    }
}
```
 确认无误之后，通过eclipse或者Java命令行来进行编译并到处生成jar文件，然后就可以通过jstorm命令行来提交计算任务，该命令行如下：
```
  jstorm jar /root/jstorm-localhost.jar jstorm.Topology Test
```   
`/root/jstorm-localhost.jar` 为上文提到的project导出生成的jar文件的绝对路径；   
`jstorm.Topology` 为该project执行入口的main class；   
`Test`   为提交任务的任务名称，可任意取名，但不可缺少；

执行该命令之后，看到如下返回结果，即表明该任务成功提交到服务端
```
0    [main] INFO  backtype.storm.StormSubmitter  - Jar not uploaded to master yet. Submitting jar...
585  [main] INFO  backtype.storm.StormSubmitter  - Uploading topology jar storm1.jar to assigned location: /usr/local/jstorm/data/nimbus/inbox/stormjar-f25d486a-3c7e-4e56-80a8-bb4e9d67aa3f.jar
1402 [main] INFO  backtype.storm.StormSubmitter  - Successfully uploaded topology jar to assigned location: /usr/local/jstorm/data/nimbus/inbox/stormjar-f25d486a-3c7e-4e56-80a8-bb4e9d67aa3f.jar
1402 [main] INFO  backtype.storm.StormSubmitter  - Submitting topology Helloworld in distributed mode with conf {"nimbus.host":"139.219.4.61","topology.workers":3,"topology.debug":true,"nimbus.thrift.port":7627}
2123 [main] INFO  backtype.storm.StormSubmitter  - Finished submitting topology: Test
```
若提交任务报错，请检查相关服务进程的状态信息主要是nimbus,supervisor,zookeeper,tomcat等；   
同时，访问Jstorm UI页面，查看该环境信息；

正常提交任务之后的信息，可以在jstorm UI页面上看到如下信息，截图如下：   
![jstorm UI](http://i.imgur.com/WyRQL2n.png?1)   
可以看到刚刚提交的test的任务信息，点击如下图：
![task info](http://i.imgur.com/Gh7CmzZ.png?1)   
还可以点击进入，查看任务数据信息，截图如下：
![task data infos](http://i.imgur.com/VGhngqX.png?1)


#2.如何搭建
搭建过程，参照[https://hadooptips.wordpress.com/2014/05/26/configuring-single-node-storm-cluster/](https://hadooptips.wordpress.com/2014/05/26/configuring-single-node-storm-cluster/)
主要步骤介绍如下：

#####获取Jstorm
  在本地下载一个storm或者是Jstorm,作为客户端链接到服务端Jstorm程序
  建议选择最新版jStorm 0.9.6.2
  下载地址：[http://42.121.19.155/jstorm/jstorm-0.9.6.2.zip](http://42.121.19.155/jstorm/jstorm-0.9.6.2.zip)

#####下载组件及配置环境变量
命令行下载如下组件包：
```
$ sudo apt-get install git -y
$ sudo apt-get install libtool -y
$ sudo apt-get install automake -y
$ sudo apt-get install uuid-dev
$ sudo apt-get install g++ -y
$ sudo apt-get install gcc-multilib -y
$ sudo apt-get install openjdk-7-jdk
```
下载完成之后，修改/etc/profile文件末尾加入对应需要的环境变量
```
export JAVA_HOME=/usr/lib/jvm/java-7-openjdk-amd64
export JRE_HOME=${JAVA_HOME}/jre
export CLASSPATH=.:${JAVA_HOME}/lib:${JRE_HOME}/lib
export PATH=${JAVA_HOME}/bin:$PATH

export ZOOKEEPER_HOME=/usr/share/zookeeper    #apt-get下载的zookeeper自动安装到/usr/share目录

export STORM_HOME=/usr/local/jstorm           #与后文介绍存放jstorm路径相对应
export PATH=/usr/local/jstorm/bin:$PATH
```

#####下载配置zookeeper
直接命令行下载即可`sudo apt-get -y install zookeeper`
下载完成之后，zookeeper服务会自动起来，采用默认配置就可以，配置文件放在/etc/zookeeper/conf/zoo.cfg  
   
手动开启zookeeper服务的命令行为`/usr/share/zookeeper/bin/zkServer.sh start` 

#####下载配置ZeroMQ
下载地址:[http://download.zeromq.org/zeromq-2.1.7.tar.gz](http://download.zeromq.org/zeromq-2.1.7.tar.gz)
下载下来之后，直接解压编译安装即可：
```
tar -zxvf zeromq-2.1.7.tar.gz
cd zeromq-2.1.7
./configure
make
sudo make install
```

#####下载安装jzmq
通过git方式来下载：`git clone https://github.com/nathanmarz/jzmq.git`
下载下来之后，再进行后续的步骤，命令行如下：
```
cd jzmq
sed -i ‘s/classdist_noinst.stamp/classnoinst.stamp/g’ ./src/Makefile.am 
./autogen.sh 
./configure
make
sudo make install
```
#####下载配置jstorm
下载地址：[http://42.121.19.155/jstorm/jstorm-0.9.6.2.zip](http://42.121.19.155/jstorm/jstorm-0.9.6.2.zip)
下载完解压之后，略作处理：   
`cp -r jstorm-0.9.6.2 /usr/local/jstorm`   
然后修改配置文件:`/usr/local/jstorm/conf/storm.yaml`注意以下相关内容的指定
```
nimbus.host: "localhost"                                 #按实际情况指定服务端nimbus的ip
nimbus.thrift.port: 7627                                 #按实际情况指定服务端nimbus的链接端口
ui.port: 8080                                            #指定JstormUI的wangye端口
storm.local.dir: "/usr/local/jstorm/data"                #按实际情况指定本地storm的绝对路径
java.library.path: "/usr/lib/jvm/java-7-openjdk-amd64"   #指定java的lib库
storm.zookeeper.root: "/usr/share/zookeeper"             #指定zookeeper的主目录
```
  然后在用户的家目录下也拷贝一份,因为在某些默认的情况下是去用户家目录来检测storm的配置信息
```
mkdir ~/.jstorm
cp /data/storm-0.8.2/conf/storm.yaml ~/.jstorm/
```

#####配置jstormUI
tomcat7下载地址：[http://apache.claz.org/tomcat/tomcat-7/v7.0.57/bin/apache-tomcat-7.0.57.tar.gz](http://apache.claz.org/tomcat/tomcat-7/v7.0.57/bin/apache-tomcat-7.0.57.tar.gz)   
下载完成之后解压即可作为tomcat的主目录，然后next
```
tar -zxvf apache-tomcat-7.0.57.tar.gz -C /usr/local
mv /usr/local/apache-tomcat-7.0.57 /usr/local/tomcat
cd /usr/local/tomcat/webapps
cp /usr/local/jstorm/jstorm-ui-0.9.3.war ./
mv ROOT ROOT.old
ln -s jstorm-ui-0.9.3 ROOT
cd ../bin
./startup.sh
```

#####启动Jtorm服务
启动jstorm服务实际上相互关联的有四个服务，按顺序启动如下：   
已经起起来的服务就不需要重复起，注意check下；
```
zookeeper： 通过 /usr/share/zookeeper/bin/zkServer.sh start来启动服务
nimbus:     通过 /usr/local/jstorm/bin/jstorm nimbus & 来启动
supervisor：通过 /usr/local/jstorm/bin/jstorm supervisor & 来启动
jstorm.ui:  通过 /usr/local/tomcat/bin/startup.sh 启动tomcat服务来启动jstorm的UI
```
启动服务都正常无误之后，访问该就stormUI的地址和端口来查看页面信息，截图如下：
![jstorm UI](http://i.imgur.com/wYQV5w0.png?1)
看到正常信息之后，就可以如第一章节介绍“如何使用”的部分   



