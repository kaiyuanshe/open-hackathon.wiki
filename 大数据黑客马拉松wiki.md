欢迎来到实时大数据黑客松wiki

我们特别鼓励参赛选手可以使用自带数据参赛，如果没有自己的数据，我们很荣幸从合作伙伴得到如下数据，供黑客松使用：


### 1. 全国火车票务实时数据
   **来源：**聚合数据<br>
   **URL：**http://www.juhe.cn/docs/api/id/22<br>
   **Key: ** [非公开] - 只提供给参赛选手.<br>
   **时效：**实时<br>
   **样本：**<br>
   `{`
    `"reason": "查询成功",`
    `"result": [`
        `{`
            `"train_no": "D2287",	/*车次*/`
            `"start_station_name": "上海虹桥",		/*车次始发站*/`
            `"end_station_name": "深圳北",			/*车次终点站*/`
            `"from_station_name": "上海虹桥",		/*出发站*/`
            `"to_station_name": "温州南",		/*到达站*/`
            `"start_time": "06:25",		/*出发时间*/`
            `"arrive_time": "10:53",			/*到达时间*/`
            `"train_class_name": "动车",		/*车次类型*/`
            `"day_difference": "0",		/*历时天数*/`
            `"lishi": "04:28",			/*总历时时间*/`
            `"gr_num": "--",	/*高级软卧：-- 说明无该席位*/`
            `"qt_num": "--",	/*其他*/`
            `"rw_num": "--",	/*软卧*/`
            `"rz_num": "--",	/*软座*/`
            `"tz_num": "--",	/*特等座*/`
            `"wz_num": "无",	/*无座*/`
            `"yw_num": "--",	/*硬卧*/`
            `"yz_num": "--",	/*硬座*/`
            `"ze_num": "无",	/*二等座*/`
            `"zy_num": "无",	/*一等座*/`
            `"swz_num": "--"	/*商务座*/`
        `},`
        `{`
            `"train_no": "D3203",`
            `"start_station_name": "上海虹桥",`
            `"end_station_name": "厦门北",`
            `"from_station_name": "上海虹桥",`
            `"to_station_name": "温州南",`
            `"start_time": "06:30",`
            `"arrive_time": "11:09",`
            `"train_class_name": "动车",`
            `"day_difference": "0",`
            `"lishi": "04:39",`
            `"gr_num": "--",`
            `"qt_num": "--",`
            `"rw_num": "--",`
            `"rz_num": "--",`
            `"tz_num": "--",`
            `"wz_num": "无",`
            `"yw_num": "--",`
            `"yz_num": "--",`
            `"ze_num": "无",`
            `"zy_num": "无",`
            `"swz_num": "--"`
        `},`
        `{`
            `"train_no": "G7501",`
            `"start_station_name": "上海虹桥",`
            `"end_station_name": "苍南",`
            `"from_station_name": "上海虹桥",`
            `"to_station_name": "温州南",`
            `"start_time": "07:00",`
            `"arrive_time": "11:00",`
            `"train_class_name": "",`
            `"day_difference": "0",`
            `"lishi": "04:00",`
            `"gr_num": "--",`
            `"qt_num": "--",`
            `"rw_num": "--",`
            `"rz_num": "--",`
            `"tz_num": "--",`
            `"wz_num": "165",`
            `"yw_num": "--",`
            `"yz_num": "--",`
            `"ze_num": "无",`
            `"zy_num": "无",`
            `"swz_num": "15"`
        `}`
    `],`
    `"error_code": 0`
`}` <br>

_示范场景：火车票数据和目的地的结合，或者和地图数据的结合，乃至动态推荐转车路线_

###2. 全国飞机航班状态实时数据
   **来源：**聚合数据<br>
   **URL：**http://www.juhe.cn/docs/api/id/20<br>
   **Key: ** [非公开] - 只提供给参赛选手<br>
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
   **parsed data：【只提供给参赛选手】<br>
   **时效：**历史数据<br>
   **样本：**[文本] - 需要parsing <br>

_示范场景：实时招投标和采购聚类分析，应用于商业情报或者股票分析，广告等_

###6. 武汉环卫局空气质量定时发布数据
   **来源：**武汉市环境保护局<br>
   **URL：**http://www.whepb.gov.cn/airInfoView.jspx<br>
   **parsed data: 【只提供给参赛选手】<br>
   **时效：**历史数据 1/1/2014 - 11/25/2014<br>
   **样本：**
     `【日期， 监测点位， 二氧化硫， 二氧化氮， 可吸入颗粒物， 一氧化碳， O₃(8h)， O₃(1h)， 细颗粒物， 空气质量指数， 首要污染物， 空气质量指数级别， 指数类别  】： {【2014年11月25日， 城 区， 9， 59， 56， 31， 10， 10， 108， 108， PM2.5， 三级， 轻度污染 】}`

_示范场景：实时空气污染可视化，预警，趋势分析_