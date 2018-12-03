

# ☻ 登陆页面



## ■登陆接口

<pre>
<code>

Request Method: POST

Request URL: /api/login/index

Request:  {
            phone: 13012345678,
            pwd: "123456"
          }


Response: {
            status: 10000,    // 10000表示登陆成功
            msg: "登陆成功"
            data: null
          }

</code>
</pre>
</table>




## ■登出接口

<pre>
<code>
Request Method: POST

Request URL: /api/login/logout

Request:  {
            userId: 13012345678
          }


Response: {
            status: 10001,    // 10001表示登出成功
            msg: "登出成功"
            data: null
          }

</code>
</pre>


