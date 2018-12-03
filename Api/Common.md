

# 通用公共接口



## 获取未添加账号平台列表接口

<pre>
<code>

Request URL: /api/common/getPlatformType

Request: null

Response: {
            status: 10000,
            msg: "成功",
            data: [
                    {id:1,platformName:"Airbnb"},
                    {id:2,platformName:"小猪短租"}
                   ]

          }
</code>
</pre>


## 获取房源关联平台列表接口

<pre>
<code>

Request URL: /api/common/getRelPlatform

Request: { houseId: 1 }

Response: {
            status: 10000,
            msg: "成功",
            data: [
                    {id:1,platformName:"Airbnb"},
                    {id:2,platformName:"小猪短租"}
                   ]

          }
</code>
</pre>
