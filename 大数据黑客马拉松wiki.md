欢迎来到实时大数据黑客松wiki

我们特别鼓励参赛选手可以使用自带数据参赛，如果没有自己的数据，我们很荣幸从合作伙伴得到如下数据，供黑客松使用：


### 1. 全国火车票务实时数据
   **来源：**聚合数据<br>
   **数据源URL：**http://odata.juhe.cn/train/JeffersonServlet.cn/$metadata?key=e0b47155b2c3d9544934a82d58d55955<br>
        ****参数描述:****key为客户向聚合申请的key<br>
   **余票查询URL：**http://odata.juhe.cn/train/yp?from=苏州北&to=北京南&date=2014-12-17&tt=G&key=e0b47155b2c3d9544934a82d58d55955<br>
        ****参数描述:****key为客户申请的key;from为出发站(注：必须为准确的站名，如苏州北，不能输入只输入苏州);to为到达站(注：同from);date为日期,tt为车类型(注：默认查询所有)<br>
   **Key: ** [非公开] - 只提供给参赛选手. 需要这个数据的参赛选手请发email至[zhshang@microsoft.com]索取<br>
   **时效：**实时<br>
   **样本：**<br>
```
   `{`<br>
    `"reason": "查询成功",`<br>
    `"result": [`<br>
        `{`<br>
            `"train_no": "D2287",	/*车次*/`<br>
            `"start_station_name": "上海虹桥",		/*车次始发站*/`<br>
            `"end_station_name": "深圳北",			/*车次终点站*/`<br>
            `"from_station_name": "上海虹桥",		/*出发站*/`<br>
            `"to_station_name": "温州南",		/*到达站*/`<br>
            `"start_time": "06:25",		/*出发时间*/`<br>
            `"arrive_time": "10:53",			/*到达时间*/`<br>
            `"train_class_name": "动车",		/*车次类型*/`<br>
            `"day_difference": "0",		/*历时天数*/`<br>
            `"lishi": "04:28",			/*总历时时间*/`<br>
            `"gr_num": "--",	/*高级软卧：-- 说明无该席位*/`<br>
            `"qt_num": "--",	/*其他*/`<br>
            `"rw_num": "--",	/*软卧*/`<br>
            `"rz_num": "--",	/*软座*/`<br>
            `"tz_num": "--",	/*特等座*/`<br>
            `"wz_num": "无",	/*无座*/`<br>
            `"yw_num": "--",	/*硬卧*/`<br>
            `"yz_num": "--",	/*硬座*/`<br>
            `"ze_num": "无",	/*二等座*/`<br>
            `"zy_num": "无",	/*一等座*/`<br>
            `"swz_num": "--"	/*商务座*/`<br>
        `},`<br>
        `{`<br>
            `"train_no": "D3203",`<br>
            `"start_station_name": "上海虹桥",`<br>
            `"end_station_name": "厦门北",`<br>
            `"from_station_name": "上海虹桥",`<br>
            `"to_station_name": "温州南",`<br>
            `"start_time": "06:30",`<br>
            `"arrive_time": "11:09",`<br>
            `"train_class_name": "动车",`<br>
            `"day_difference": "0",`<br>
            `"lishi": "04:39",`<br>
            `"gr_num": "--",`<br>
            `"qt_num": "--",`<br>
            `"rw_num": "--",`<br>
            `"rz_num": "--",`<br>
            `"tz_num": "--",`<br>
            `"wz_num": "无",`<br>
            `"yw_num": "--",`<br>
            `"yz_num": "--",`<br>
            `"ze_num": "无",`<br>
            `"zy_num": "无",`<br>
            `"swz_num": "--"`<br>
        `},`<br>
        `{`<br>
            `"train_no": "G7501",`<br>
            `"start_station_name": "上海虹桥",`<br>
            `"end_station_name": "苍南",`<br>
            `"from_station_name": "上海虹桥",`<br>
            `"to_station_name": "温州南",`<br>
            `"start_time": "07:00",`<br>
            `"arrive_time": "11:00",`<br>
            `"train_class_name": "",`<br>
            `"day_difference": "0",`<br>
            `"lishi": "04:00",`<br>
            `"gr_num": "--",`<br>
            `"qt_num": "--",`<br>
            `"rw_num": "--",`<br>
            `"rz_num": "--",`<br>
            `"tz_num": "--",`<br>
            `"wz_num": "165",`<br>
            `"yw_num": "--",`<br>
            `"yz_num": "--",`<br>
            `"ze_num": "无",`<br>
            `"zy_num": "无",`<br>
            `"swz_num": "15"`<br>
        `}`<br>
    `],`<br>
    `"error_code": 0`<br>
`}` <br>
```
_示范场景：火车票数据和目的地的结合，或者和地图数据的结合，乃至动态推荐转车路线_

###2. 全国飞机航班状态实时数据
   **来源：**聚合数据<br>
   **URL：**http://www.juhe.cn/docs/api/id/20<br>
   **Key: ** [非公开] - 只提供给参赛选手，如有需要的参赛选手请发送email至[zhshang@microsoft.com]索取<br>
   **时效：**实时<br>
   **样本：**
`{`<br>
 `"resultcode":"200",`<br>
 `"reason":"Successed!",`<br>
 `"result":[<br>`
     `{`<br>
      `"name":"3U8632",`<br>
      `"complany":"川航",`<br>
      `"AirModel":"null",`<br>
      `"AirAge":"null",`<br>
      `"start":"昆明",`<br>
      `"end":"成都",`<br>
      `"DepCode":"KMG",`<br>
      `"ArrCode":"CTU",`<br>
      `"status":"到达",`<br>
      `"DepTime":"2012-12-27 13:15",`<br>
      `"ArrTime":"2012-12-27 14:30",`<br>
      `"Dexpected":"2012-12-27 13:15",`<br>
      `"Aexpected":"2012-12-27 14:25",`<br>
      `"Dactual":"2012-12-27 13:22",`<br>
      `"Aactual":"2012-12-27 14:19",`<br>
      `"food":"1",`<br>
      `"OnTimeRate":"null",`<br>
      `"FlyTime":"57"`<br>
     `}`<br>
   `]`<br>
`}`<br>

_示范场景：飞机和火车信息结合，提供实时优化路线推荐，或者全国实时航班可视化_

###3. 天猫店铺交易记录公开数据
   **来源：**聚合数据<br>
   **URL：** trade_20141110.json.bz2	https://hackathon.blob.core.chinacloudapi.cn/alibabadata/trade_20141110.json.bz2
2014/12/4 18:33:26	326.36 MB<br>
trade_20141111.json.bz2	https://hackathon.blob.core.chinacloudapi.cn/alibabadata/trade_20141111.json.bz2
2014/12/4 18:37:20	4.39 GB<br>
trade_20141112.json.bz2	https://hackathon.blob.core.chinacloudapi.cn/alibabadata/trade_20141112.json.bz2
2014/12/4 18:34:19	443 MB<br>
trade_20141113.json.bz2	https://hackathon.blob.core.chinacloudapi.cn/alibabadata/trade_20141113.json.bz2
2014/12/4 18:33:31	380.78 MB<br>
trade_20141114.json.bz2	https://hackathon.blob.core.chinacloudapi.cn/alibabadata/trade_20141114.json.bz2
2014/12/4 18:33:24	348.18 MB<br>
trade_20141115.json.bz2	https://hackathon.blob.core.chinacloudapi.cn/alibabadata/trade_20141115.json.bz2
2014/12/4 18:33:34	340.33 MB<br>
trade_20141116.json.bz2	https://hackathon.blob.core.chinacloudapi.cn/alibabadata/trade_20141116.json.bz2
2014/12/4 18:32:42	358.39 MB<br>
trade_20141117.json.bz2	https://hackathon.blob.core.chinacloudapi.cn/alibabadata/trade_20141117.json.bz2
2014/12/4 18:32:40	395.52 MB<br>
<br>
   **时效：**历史数据 11/10-11/17<br>
   **样本：** 【非公开】- 只提供给参赛选手<br>

_示范场景：类似阿里实时监控大屏；峰值实时预警；实时趋势可视化。。。_

###4. 某城市出租汽车GPS历史信息 （仅供测试）
   **来源：** 政府机构<br>
   **URL：**http://wuhanedz.chinacloudapp.cn/dataset/gps-shi-li<br>
   **数据接口：**http://wuhanedz.chinacloudapp.cn/datastore/odata3.0/d8d4fef8-4738-403c-bc00-763e543445d0<br>
   **时效：**历史数据带时间戳<br>
   **样本：**
`[id,startdate,lon,lat,color] ： {[1088,'2013-10.12',115,28,'white'].......}`<br>

_示范场景：汽车实时位置，密度可视化，监控_

###5. 武汉市政府招投标和采购数据
   **来源：**武汉市政府<br>
   **URL：**http://www.wedz.gov.cn/publish/zkjjkfq/zwbd/zfcg/ptp_GroupList.html<br>
   **parsed data：https://hackathon.blob.core.chinacloudapi.cn/alibabadata/zbgg.tar.gz    324.05 KB  <br>
                  https://hackathon.blob.core.chinacloudapi.cn/alibabadata/cggg.tar.gz   558.34 KB <br>
   **时效：**历史数据<br>
   **样本：**[文本] - 需要parsing <br>

_示范场景：实时招投标和采购聚类分析，应用于商业情报或者股票分析，广告等_

###6. 武汉环卫局空气质量定时发布数据
   **来源：**武汉市环境保护局<br>
   **URL：**http://www.whepb.gov.cn/airInfoView.jspx<br>
   **parsed data:  由于数据源网站有自动的反爬虫机制，所以很难拿到全的数据<br>
   **时效：**历史数据 1/1/2014 - 11/25/2014<br>
   **样本：**
     `【日期， 监测点位， 二氧化硫， 二氧化氮， 可吸入颗粒物， 一氧化碳， O₃(8h)， O₃(1h)， 细颗粒物， 空气质量指数， 首要污染物， 空气质量指数级别， 指数类别  】： {【2014年11月25日， 城 区， 9， 59， 56， 31， 10， 10， 108， 108， PM2.5， 三级， 轻度污染 】}`

_示范场景：实时空气污染可视化，预警，趋势分析_