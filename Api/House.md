

# 房源相关接口



## 关联房源明细接口

<pre>
<code>

Request URL: /api/house/getRelPlatformHouseDetail

Request: {houseId: 1}     // 房源ID

Response: {
            status: 10000,
            msg: "成功",
            data: {
                 houseName: "xxxx",
                 relCount;  2,              // 关联平台数量
                 created:   "2018-11-23",
                 houseStatus: "上线",
                 platformHouseDetailBOList:[
                                            {
                                                platformName: "Airbnb",
                                                platformHouseName:"xx",
                                                platformHousePic: "xx",
                                                platformHouseStatus: "",
                                                platformHousePrice: 120
                                            }
                 ]

            }
          }

</code>
</pre>




