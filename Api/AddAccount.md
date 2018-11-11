

# 账号相关接口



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

## 更新账号状态接口

<pre>
<code>

Request URL: /api/platform/updateAccountStatus

Request: {
            accountId: 1,
            status:    0      // 0启用、1禁用
         }

Response: {
            status: 10000,
            msg: "成功",
            data: null
          }
</code>
</pre>



## 获取所有平台所有账号房源信息接口

<pre>
<code>

Request URL: /api/platform/getAllHouseList

Request: null

Response: {
            status: 10000,
            msg: "成功",
            data: [
                   {
                    accountId:     1,
                    account:       "xjksmile@gmail.com",
                    platformName:  "Airbnb",
                    houseCount:    2,
                    accountStatus: "正常",
                    created:       "2018-09-09"
                   },
                   {
                    accountId:     2,
                    account:       "xxxxx@gmail.com",
                    platformName:  "小猪短租",
                    houseCount:    4,
                    accountStatus: "正常",
                    created:       "2018-09-09"
                   }
            ]
          }
</code>
</pre>


## 获取当前账号下房源信息接口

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