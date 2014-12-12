此文档主要介绍配置和使用本地模式的single node cluster mode 的Jstrom环境来进大数据实时计算分析的测试

#1.获取Jstorm
  在本地下载一个storm或者是Jstorm,作为客户端链接到服务端Jstorm程序
  建议选择最新版0.9.6.2
  下载地址：[http://42.121.19.155/jstorm/jstorm-0.9.6.2.zip](http://42.121.19.155/jstorm/jstorm-0.9.6.2.zip)
  

#2.创建一个项目并导出为jar文件
  在现有的“黑客松”活动平台环境当中提供的image里面，已经搭建好了eclipse的开发环境，通过执行`eclipse`直接使用
  
  打开之后，即可开始构建一个的例子，实际上这个例子就只是三个java class即可
  
  注意事先把storm需要的jar库文件导入到peojects里面，上文介绍的下载下来的storm包里面就有该jar文件
  
  三个java类代码，具体如下：

  Topology.java 
```
    package storm;
    import backtype.storm.Config;
    import backtype.storm.StormSubmitter;
    import backtype.storm.generated.AlreadyAliveException;
    import backtype.storm.generated.InvalidTopologyException;
    import backtype.storm.topology.TopologyBuilder;
    import backtype.storm.utils.Utils;

    public class Topology {
        /*
         * main class in which to define the topology and a LocalCluster object (enables you to test and debug the
         * topology locally). In conjunction with the Config object, LocalCluster allows you to try out different
         * cluster configurations.
         *
         * Create a topology using 'TopologyBuilder' (which will tell storm how the nodes area arranged and how they
         * exchange data)
         * The spout and the bolts are connected using 'ShuffleGroupings'
         *
         * Create a 'Config' object containing the topology configuration, which is merged with the cluster configuration
         * at runtime and sent to all nodes with the prepare method
         *
         * Create and run the topology using 'createTopology' and 'submitTopology'
         */
        public static void main(String[] args) throws AlreadyAliveException, InvalidTopologyException {
            TopologyBuilder builder = new TopologyBuilder();
            builder.setSpout("randomHelloWorld", new Spout(), 10);
            builder.setBolt("HelloWorldBolt", new Bolt(), 1).shuffleGrouping("randomHelloWorld");
            Config conf = new Config();
            conf.put(Config.NIMBUS_HOST, "localhost");
            conf.put(Config.NIMBUS_THRIFT_PORT, 6627);
            conf.setDebug(true);
            if(args!=null && args.length > 0) {
                conf.setNumWorkers(3);
                StormSubmitter.submitTopology(args[0], conf, builder.createTopology());
            } else {
            }
        }
    }
```


Spout.java
```
package storm;
import backtype.storm.spout.SpoutOutputCollector;
import backtype.storm.task.TopologyContext;
import backtype.storm.topology.OutputFieldsDeclarer;
import backtype.storm.topology.base.BaseRichSpout;
import backtype.storm.tuple.Fields;
import backtype.storm.tuple.Values;
import java.util.Map;
import java.util.Random;
/**
 * Desc: spout essentially emits a stream containing 1 of 2 sentences 'Other Random Word' or 'Hello World' based on
 *       random probability. It works by generating a random number upon construction and then generating subsequent
 *       random numbers to test against the original member variable's value. When it matches "Hello World" is emitted,
 *       during the remaining executions the other sentence is emitted.
 */
public class Spout extends BaseRichSpout{
    private SpoutOutputCollector collector;
    private int referenceRandom;
    private static final int MAX_RANDOM = 10;
    public HelloWorldSpout() {
        final Random rand = new Random();
        referenceRandom = rand.nextInt(MAX_RANDOM);
    }
    /*
     * declareOutputFields() => you need to tell the Storm cluster which fields this Spout emits within the
     *  declareOutputFields method.
     */
    @Override
    public void declareOutputFields(OutputFieldsDeclarer declarer) {
        declarer.declare(new Fields("sentence"));
    }
    /*
     * open() => The first method called in any spout is 'open'
     *           TopologyContext => contains all our topology data
     *           SpoutOutputCollector => enables us to emit the data that will be processed by the bolts
     *           conf => created in the topology definition
     */
    @Override
    public void open(Map conf, TopologyContext topologyContext, SpoutOutputCollector collector) {
        this.collector = collector;
    }
    /*
     * nextTuple() => Storm cluster will repeatedly call the nextTuple method which will do all the work of the spout.
     *  nextTuple() must release the control of the thread when there is no work to do so that the other methods have
     *  a chance to be called.
     */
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


Bolt.java
```
package storm;
import backtype.storm.task.OutputCollector;
import backtype.storm.task.TopologyContext;
import backtype.storm.topology.OutputFieldsDeclarer;
import backtype.storm.topology.base.BaseRichBolt;
import backtype.storm.tuple.Tuple;
import java.util.Map;
/**
 * Desc: This bolt will consume the produced Tuples from HelloWorldSpout and implement the required counting logic
 */
public class Bolt extends BaseRichBolt {
    private int myCount = 0;
    /*
     * prepare() => on create
     */
    @Override
    public void prepare(Map map, TopologyContext topologyContext, OutputCollector outputCollector) {
    }
    /*
     * execute() => most important method in the bolt is execute(Tuple input), which is called once per tuple received
     *  the bolt may emit several tuples for each tuple received
     */
    @Override
    public void execute(Tuple tuple) {
        String test = tuple.getStringByField("sentence");
        if(test == "Hello World"){
            myCount++;
            System.out.println("Found a Hello World! My Count is now: " + Integer.toString(myCount));
        }
    }
    /*
     * declareOutputFields => This bolt emits nothing hence no body for declareOutputFields()
     */
    @Override
    public void declareOutputFields(OutputFieldsDeclarer outputFieldsDeclarer) {
    }
}
```
确认无误之后，通过eclipse编译并到处生成jar文件

#3.配置storm

  修改storm.yaml文件主要是确保调用jstorm服务端来执行计算，虽然代码当中已经指定了nimbus的变量值，但保险起见还是通过配置文件的指定来确保是通过远端的Jstorm服务来做计算，具体增加的配置信息如下：
```
nimbus.host:  "139.219.4.61"                #按实际情况指定服务端nimbus的ip
nimbus.thrift.port:  "7627"                 #按实际情况指定服务端nimbus的链接端口
storm.local.dir:  "/data/storm-0.8.2"       #按实际情况指定本地storm的绝对路径
storm.cluster.mode:  "distributed"          #指定cluster模式为“远程模式”，区别于“本地模式”
```
  然后在用户的家目录下也拷贝一份,因为在某些默认的情况下是去用户家目录来检测storm的配置信息
```
mkdir ~/.storm
cp /data/storm-0.8.2/conf/storm.yaml ~/.storm/
```
  最后记得要把storm加入到系统的$PATH里面,并及时生效
```
echo "export PATH=/data/storm-0.8.2/bin:$" >> /etc/profile
source /etc/profile
```
#4.执行storm命令提交任务
  通过storm的命令行，把任务提交到服务端的Jstom环境上去执行计算，命令如下：
```
storm jar /root/storm.jar storm.Topology HelloWorld
```
`/root/storm.jar` 为上文提到的project导出生成的jar文件路径；

`storm.Topology` 为该project执行入口的main class；

`HelloWorld`   为提交任务的任务名称，可任意取名，但不可缺少；


执行该命令之后，看到如下返回结果，即表明该任务成功提交到服务端
```
0    [main] INFO  backtype.storm.StormSubmitter  - Jar not uploaded to master yet. Submitting jar...
585  [main] INFO  backtype.storm.StormSubmitter  - Uploading topology jar storm1.jar to assigned location: /usr/local/jstorm/data/nimbus/inbox/stormjar-f25d486a-3c7e-4e56-80a8-bb4e9d67aa3f.jar
1402 [main] INFO  backtype.storm.StormSubmitter  - Successfully uploaded topology jar to assigned location: /usr/local/jstorm/data/nimbus/inbox/stormjar-f25d486a-3c7e-4e56-80a8-bb4e9d67aa3f.jar
1402 [main] INFO  backtype.storm.StormSubmitter  - Submitting topology Helloworld in distributed mode with conf {"nimbus.host":"139.219.4.61","topology.workers":3,"topology.debug":true,"nimbus.thrift.port":7627}
2123 [main] INFO  backtype.storm.StormSubmitter  - Finished submitting topology: Helloworld

```