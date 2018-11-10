

# 添加账号接口



## 添加Airbnb账号接口

<pre>
<code>

Request URL: /api/platform/addAccount

Request: {
            platformId: 1,
            account: "xxxx@xx.com",
            pass: "xxxxxxx"
         }

Response: {
            status: 10000,
            msg: "成功",
            data: 1         // accountId 账号ID
          }
</code>
</pre>


## 获取账号下房源信息接口

<pre>
<code>

Request URL: /api/platform/getAccountHouseInfo

Request: { accountId: 1}

Response: {
            status: 10000,
            msg: "成功",
            data: {
                accountId:     1,
                account:       "xjksmile@gmail.com",
                platformName:  "Airbnb",
                houseCount:    2,
                accountStatus: "正常",
                created:       "2018-09-09"
            }
          }
</code>
</pre>