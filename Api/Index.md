

# 接口文档规范



<table>
    <tr>
        <td>API</td>
        <td colspan=4>http://baidu.com/search</td>
    </tr>
    <tr>
            <td>Req/Resp</td>
            <td colspan=3>Field</td>
            <td>Type</td>
            <td>Todo</td>
    </tr>
    <tr>
                <td rowspan=2>Req</td>
                <td colspan=3>keyword</td>
                <td>String</td>
                <td>搜索关键字</td>
    </tr>
    <tr>
                <td colspan=3>datetime</td>
                <td>String</td>
                <td>日期格式：2018/01/01</td>
    </tr>
    <tr>
                <td rowspan=5>Resp</td>
                <td rowspan=3>result</td>
                <td colspan=2>status</td>
                <td>int</td>
                <td>状态码</td>
    </tr>
    <tr>
                <td colspan=2>msg</td>
                <td>String</td>
                <td>返回信息</td>
    </tr>
    <tr>
                <td colspan=2>data</td>
                <td>List[Object] </td>
                <td>返回数据</td>
    </tr>
    <tr>
                    <td></td>
                    <td rowspan=2>Object</td>
                    <td>title</td>
                    <td>String</td>
                    <td>标题</td>
    </tr>
    <tr>
                <td></td>
                <td>content</td>
                <td>String</td>
                <td>内容</td>
    </tr>



</table>