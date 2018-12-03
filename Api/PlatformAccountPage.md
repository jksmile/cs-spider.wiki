
# ☻ 平台账号页面

## ■获取平台列表select选项接口

[获取平台列表select选项](Common#获取未添加账号平台列表接口)

## ■获取平台账号列表接口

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
                    created:       "2018-09-09",
                    updated:       "2018-09-09"
                   },
                   {
                    accountId:     2,
                    account:       "xxxxx@gmail.com",
                    platformName:  "小猪短租",
                    houseCount:    4,
                    accountStatus: "正常",
                    created:       "2018-09-09",
                    updated:       "2018-09-09"
                   }
            ]
          }
</code>
</pre>


## ■添加绑定账号接口

<pre>
<code>

Request URL: /api/platform/addAccount

Request: {
            platformId: 1,
            account: "xxxx@xx.com",
            pass: "xxxxxxx",
            verifyCode: "dsfd"           // 图片验证码
         }

Response: {
            status: 10000,
            msg: "成功",
            data: {
                    accountId: 1,
                    needVerify: false,      // true [短信验证 | 图片验证]
                    needSMSVerify: false,   // true [短信验证]
                    needPicVerify: false,   // true [图片验证]
                    verifyCodeUrl: null,    // needPicVerify=true, 有值
                  }
          }
</code>
</pre>


