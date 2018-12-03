

# 添加房源页面接口


## 获取各平台账号下房源列表

<pre>
<code>

Request URL: /api/platformHouse/getHouseList

Request: null

Response: {
            status: 10000,
            msg: "成功",
            data: [
                   {
                    platformId:            1,               // 平台ID
                    platformName:          "AIRBNB",        // 平台房源ID
                    accountId:             1,
                    account:               "xxxx@mail.com",
                    platformHouseList:[
                                       {
                                        id:                 4,
                                        platformHouseName:  "次卧",
                                        platformHouseUrl:   "xxx",
                                        platformHouseTag:   0
                                       }
                                       ]
                   }
                  ]
          }

---------------------------------------------
Todo:
[■]platformHouseTag：0正常、1下线、2已关联


</code>
</pre>


## 添加房源接口

<pre>
<code>

Request URL: /api/house/addHouse

Request: {
          name: "上下铺",
          houseIdList:[1,2,3]
         }

Response: {
            status: 10000,
            msg: "成功",
            data: null
Todo:
[■]houseIdList：null 或者 空值 拒绝请求，返回14000
[■]houseIdList：值不属于当前用户下的房源ID，返回14001



</code>
</pre>

## 更新房源及关联接口
<pre>
<code>

Request URL: /api/house/updateHouse

Request: {
          id:   1
          name: "上下铺",
          houseIdList:[1,2,3]
         }

Response: {
            status: 10000,
            msg: "成功",
            data: null

</code>
</pre>



## 获取房源列表接口

<pre>
<code>

Request URL: /api/house/getHouseList

Request: null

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
                             platformName: "Airbnb"
                            }
                           ]
                   }
                  ]

</code>
</pre>


## 获取房源信息接口
<pre>
<code>

Request URL: /api/house/getHouse

Request: { houseId: 1}

Response: {
            status: 10000,
            msg: "成功",
            data: [
                   {
                     id:                        1,
                     houseName:                 "上下铺",
                     platformHouseRelBOList: [
                                                {
                                                 platformId:   1,
                                                 platformName: "Airbnb",
                                                 platformHouseBOList:[
                                                                      {
                                                                       id:                1,
                                                                       platformHouseName: "上下铺",
                                                                       platformHouseUrl:  "xxxx",
                                                                       platformHouseTag:  0
                                                                      }
                                                                      ]
                                                }
                                              ]
                   }
                  ]

Todo:
[■]platformHouseTag：0在线无关联、1下线无关联、2与其它房源关联、3与本房源关联

</code>
</pre>




## 编辑房源日历状态接口

<pre>
<code>

Request URL: /api/house/updateStatus

Request: {
           houseId:    1,
           platformIdStr: "1,2,3",
           startDate:  "2018-11-03",
           endDate:    "2018-11-03",
           houseStatus: 0,             // 0开启、1屏掉
           platformHousePriceVOList:[
                                        {
                                            platformId: 1,
                                            price:      120
                                        },
                                        {
                                            platformId: 2,
                                            price:      240
                                        },
                                        {
                                            platformId: 3,
                                            price:      200
                                        }
           ]
         }

Response: {
            status: 10000,
            msg: "成功",
            data: null
          }

</code>
</pre>


## 编辑房源日历价格接口

<pre>
<code>

Request URL: /api/house/updatePrice

Request: {
           houseId:    1,
           platformIdStr: "1,2,3",
           startDate:  "2018-11-03",
           endDate:    "2018-11-03",
           housePrice: 100              // 价格只能是整数
         }

Response: {
            status: 10000,
            msg: "成功",
            data: null
          }
</code>
</pre>


