
# ☻ 注册页面


## ■图片验证码接口

<pre>
<code>

Request Method: GET

Request URL: /api/register/getCaptcha

Response: {
            status: 10000,
            msg: "成功",
            data: "img stream"
          }
</code>
</pre>

## ■手机短信验证码接口

<pre>
<code>

Request Method: POST

Request URL: /api/register/sms

Request: {phone: 13012345678}

Response: {
            status: 10000,    // 10003表示登陆成功
            msg: "发送成功"
            data: null
           }
</code>
</pre>



## ■会员注册接口

<pre>
<code>
Request Method: POST

Request URL: /api/register/index

Request: {
            token: "afdsfsdfsdf"
            phone: 13012345678,
            imgCode: 4323,
            smsCode: 3232,
            pass:12e32132,
            confirmPass: 12e32132,
          }

Response: {
            status: 10000,    // 10000表示注册成功
            msg: "注册成功"
            data: null
           }
</code>
</pre>







