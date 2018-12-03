

# ☻ 房源管理页面

## ■获取房源列表接口

<pre>
<code>

Request Method: GET

Request URL: /api/house/getHouseList

Response: {
            status: 10000,
            msg: "成功",
            data: [
                   {
                     id:     1,
                     name:   "上下铺",
                     status: 0,                      // 0上线、1下线
                     bind: [
                            {
                             platformId:   1,
                             platformName: "Airbnb",
                             platformPrice: 240
                            }
                           ]
                   }
                  ]

</code>
</pre>


## ■编辑房源获取信息接口

<pre>
<code>

Request Method: GET

Request URL: /api/house/getHouse?houseId=1

Response: {
            status: 10000,
            msg: "成功",
            data: [
                   {
                     id:          1,
                     houseName:   "上下铺",
                     platformHouseRelBOList: [
                           {
                             platformId:   1,
                             platformName: "Airbnb",
                             platformHouseBOList:[
                                {
                                  id:                1,
                                  platformHouseName: "上下铺AIRBNB",
                                  platformHouseUrl:  "http://xxxx",
                                  platforHouseTag:   1               // 1上线未关联、2下线未关联、3其它关联、4自己关联
                                }
                             ]
                            }
                     ]
                   }
                  ]

</code>
</pre>



## ■更新房源名称及关联平台房源接口

<pre>
<code>

Request Method: POST

Request URL: /api/house/updateHouse

Request:{
          id:           1,
          name:         "上下铺",
          houseIdList:  [1,2,3]
        }

Response: {
            status: 10000,
            msg:    "成功",
            data:   null

</code>
</pre>


## ■房源日历屏蔽接口

<pre>
<code>

Request Method: POST

Request URL: /api/house/updateStatus

Request:{
          houseId:                  1,
          houseStatus:              0,              // 0上线，1下线
          housePrice:               230,
          startDate:                "2018-11-01",
          endDate:                  "2018-11-01",
          platformIdStr:            "1,2,3",
          platformHousePriceList:[
                                   {
                                     platformId: 1,
                                     price:      240
                                   }
          ]
        }

Response: {
            status: 10000,
            msg:    "成功",
            data:   null

</code>
</pre>





## ■房源日历价格接口

<pre>
<code>

Request Method: POST

Request URL: /api/house/updatePrice

Request:{
          houseId:                  1,
          houseStatus:              0,              // 0上线，1下线
          housePrice:               230,
          startDate:                "2018-11-01",
          endDate:                  "2018-11-01",
          platformIdStr:            "1,2,3",
          platformHousePriceList:[
                                   {
                                     platformId: 1,
                                     price:      240
                                   }
          ]
        }

Response: {
            status: 10000,
            msg:    "成功",
            data:   null

</code>
</pre>