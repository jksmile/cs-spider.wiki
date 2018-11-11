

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
