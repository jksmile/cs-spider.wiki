
# ☻ 平台订单页面

## ■获取订单状态列表接口

<pre>
<code>

Request Method: GET / POST

Request URL: /api/common/getOrderStatusList

Request:null

Response: {
            "code": 10000,
            "msg": null,
            "data": [
                     { orderStatus:     10,
                       orderStatusDesc: "待付款"
                     },
                     { orderStatus:     20,
                       orderStatusDesc: "待确认"
                     },
                     { orderStatus:     30,
                       orderStatusDesc: "待入住"
                     },
                     { orderStatus:     40,
                       orderStatusDesc: "已入住"
                     },
                     { orderStatus:     50,
                       orderStatusDesc: "已完成"
                     },
                     { orderStatus:     60,
                       orderStatusDesc: "已取消"
                     },

                    ]

          }

</code>
</pre>


## ■获取房源列表(带平台房源ID信息)

<pre>
<code>

Request Method: GET / POST

Request URL: /api/common/getHouseListWithRel

Request:null

Response: {
            "code": 10000,
            "msg": null,
            "data": [
                     { id:            1,
                       name:          "上下铺",
                       targetHouseId: [1032,12323,1231]
                     },
                     { id:            2,
                       name:          "次卧",
                       targetHouseId: [20922,15423,53231]
                     }
                    ]
          }
</code>
</pre>




## ■获取订单列表接口

<pre>
<code>

Request Method: POST

Request URL: /api/platformOrder/getOrderList

Request:{
         pageNum:       1,
         pageSize:      10,
         platformId:    1,                  //不传或者传0，查所有平台
         orderStatus:   20,                 //不传或者传空，查所有状态
         checkInDate:   "20181212",         //不传或者传空，查所有日期
         orderDate:     "20181212",         //不传或者传空，查所有日期
         targetHidList: [1032,12323,1231]   //不传，查所有房源，空值表示无关联
        }


Response: {
            "code": 10000,
            "msg": null,
            "data": {
                "pageNum": 1,
                "pageSize": 5,
                "size": 5,
                "startRow": 1,
                "endRow": 5,
                "total": 12,
                "pages": 3,
                "prePage": 0,
                "nextPage": 2,
                "isFirstPage": true,
                "isLastPage": false,
                "hasPreviousPage": false,
                "hasNextPage": true,
                "navigatePages": 8,
                "navigatepageNums": [
                    1,
                    2,
                    3
                ],
                "navigateFirstPage": 1,
                "navigateLastPage": 3,
                "firstPage": 1,
                "lastPage": 3,
                "list": [
                    {
                        "housePic": "https://p0.meituan.net/iphoenix/c35bc807ed306b5dc901f2a01369e6251597101.jpg@168h",
                        "houseName": "【轩斋阁|上下铺】奥森公园旁、书阁民宿、近地铁8号线林萃桥站",
                        "houseUrl": "https://www.zhenguo.com/housing/4070579",
                        "platformName": "榛果",
                        "orderStatus": 41,
                        "orderStatusDesc": "待房东评价",
                        "orderIncomePrice": 261,
                        "orderSumPrice": 290,
                        "orderDate": "2018-12-11 23:42:41",
                        "checkInDate": "2018-12-12",
                        "checkOutDate": "2018-12-15",
                        "tenantName": "lKm660318251",
                        "tenantContact": "18843151503"
                    }
                ]
          }
</code>
</pre>

