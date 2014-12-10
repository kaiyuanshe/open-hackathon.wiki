此文档主要介绍通过远程模式来使用Jstorm的一个实际小例子

1.在本地上通过下载一个storm或者是Jstorm，作为客户端链接到服务端Jstorm程序
  下载地址：[https://github.com/nathanmarz/storm/downloads](https://github.com/nathanmarz/storm/downloads)
  建议选择最新版0.8.1

2.编写简单的project，并导出为jar文件

  在现有的“黑客松”活动平台环境当中提供的image里面，已经搭建好了eclipse的开发环境，通过执行eclipse直接使用

  打开之后，即可开始构建一个的例子，实际上这个例子只需要三个class即可，具体如下：

`package storm.cookbook;	`<br/>
`import backtype.storm.Config;`<br/>
`import backtype.storm.StormSubmitter;`<br/>
`import backtype.storm.generated.AlreadyAliveException;`<br/>
`import backtype.storm.generated.InvalidTopologyException;`<br/>
`import backtype.storm.topology.TopologyBuilder;`<br/>
`import backtype.storm.utils.Utils;`<br/>
`/**`<br/>
` * Author: ashrith`<br/>
` * Date: 8/26/13`<br/>
` * Time: 12:03 PM`<br/>
` * Desc: setup the topology and submit it to either a local of remote Storm cluster depending on the arguments`<br/>
` *       passed to the main method.`<br/>
` */`<br/>
`public class HelloWorldTopology {`<br/>
`    /*`<br/>
`     * main class in which to define the topology and a LocalCluster object (enables you to test and debug the`<br/>
`     * topology locally). In conjunction with the Config object, LocalCluster allows you to try out different`<br/>
`     * cluster configurations.`<br/>
`     *`<br/>
`     * Create a topology using 'TopologyBuilder' (which will tell storm how the nodes area arranged and how they`<br/>
`     * exchange data)`<br/>
`     * The spout and the bolts are connected using 'ShuffleGroupings'`<br/>
`     *`<br/>
`     * Create a 'Config' object containing the topology configuration, which is merged with the cluster configuration`<br/>
`     * at runtime and sent to all nodes with the prepare method`<br/>
`     *`<br/>
`     * Create and run the topology using 'createTopology' and 'submitTopology'`<br/>
`     */`<br/>
`    public static void main(String[] args) throws AlreadyAliveException, InvalidTopologyException {`<br/>
`        TopologyBuilder builder = new TopologyBuilder();`<br/>
`        builder.setSpout("randomHelloWorld", new HelloWorldSpout(), 10);`<br/>
`        builder.setBolt("HelloWorldBolt", new HelloWorldBolt(), 1).shuffleGrouping("randomHelloWorld");`<br/>
`        Config conf = new Config();`<br/>
`        conf.put(Config.NIMBUS_HOST, "localhost");`<br/>
`        conf.put(Config.NIMBUS_THRIFT_PORT, 6627);`<br/>
`        conf.setDebug(true);`<br/>
`        if(args!=null && args.length > 0) {`<br/>
`            conf.setNumWorkers(3);`<br/>
`            StormSubmitter.submitTopology(args[0], conf, builder.createTopology());`<br/>
`        } else {`<br/>
`        }`<br/>
`    }`<br/>
`}`<br/>
3.修改配置文件storm.yaml

4.配置环境变量

5.执行storm使用jar文件的命令