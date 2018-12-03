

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
            data: {
                    accountId: 1,
                    needVerify: true
                  }
          }
</code>
</pre>


## 验证账号

<pre>
<code>

Request URL: /api/platform/verifyAccount

Request: {
            accountId: 1,
            verifyCode: "1223"
         }

Response: {
            status: 10000,
            msg: "成功",
            data: null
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



## 获取所有平台账号信息接口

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


## 获取平台账号下房源信息列表接口

<pre>
<code>

Request URL: /api/platform/getAllHouseListForAccount

Request: { accountId: 1}

Response: {
            status: 10000,
            msg: "成功",
            data: [
                   {
                    id:               1,                    // 房源ID
                    platformHouseId:       29192071,        // 平台房源ID
                    platformHouseName:     "次卧",
                    platformHousePic:      "pic_url",       // 图片URL
                    platformHousePrice:     0,
                    platformHouseStatus:    0               // 0上线、1下线
                   }
                  ]
          }
</code>
</pre>

