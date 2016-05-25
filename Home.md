#主站PC端2016评论接口

----


**返回数据格式规范**

```json
{
    status: true,
    message: "",
    data: []
}

```
status -- 状态, true为正确, false为错误

message -- 返回消息, 直接输出

data -- 附加数据, 可以时数组, 也可以时对象, 详情看返回数据格式 (空返回数组格式)

例:

```json
{
    status: false,
    message: "XXX",
    data: []
}
```

----------

**加载更多评论**

GET

http://www.biketo.com.cn/app.php?m=comment&a=getComment&classid=38&id=23697&plid=123058

id -- 文章id

classid -- 文章classid

plid -- 评论id (最后一条评论id)

```json
{
    status: true,
    message: "",
    data: {
        newcomment: [
            {
                id: "23697",
                classid: "38",
                plid: "12267",
                topid: "0",
                username: "kuso",
                userid: "466816",
                saytime: "2015-09-15 09:39",
                zcnum: "0",
                saytext: "哈哈好好呀....",
                is_zan: "0",
                commentChild: [
                    {
                        id: "23697",
                        classid: "38",
                        plid: "12289",
                        topid: "12267",
                        username: "yplam",
                        userid: "324648",
                        saytime: "2015-10-15 16:58",
                        platform: "",
                        replynum: "0",
                        zcnum: "0",
                        saytext: "哈哈哈哈的合法化的算法的是",
                        quoteUserID: "",
                        quoteUserName: "",
                        is_zan: "0",
                        isFirstComment: "1"
                    }
                ],
                is_more: "0",
                platform: "",
                replynum: "1"
            },
            {
                id: "23697",
                classid: "38",
                plid: "12259",
                topid: "0",
                username: "昏晨。",
                userid: "346460",
                saytime: "2015-08-05 22:20",
                zcnum: "1",
                saytext: "卧槽，打几个简单的字就提醒“包含禁止字符”<img width='30' src='/e/data/face/35.png' border=0>",
                is_zan: "1",
                commentChild: [
                    
                ],
                is_more: "0",
                platform: "",
                replynum: "0"
            }
        ],
        is_more: "0"
    }
}

错误返回
{
    status: false,
    message: "参数错误！",
    data: []
}
```
commentChild -- 当前评论的子评论列表

zcnum -- 点赞数

replynum -- 评论数

topid -- 上级评论id

quoteUserID -- 上级评论会员id

quoteUserName -- 上级评论会员名

is_more -- 是否还有更多


----------

**加载更多子评论**

GET

http://www.biketo.com.cn/app.php?m=comment&a=getChildComment&plid=12236&cplid=123071

plid -- 评论id

cplid -- 子评论id (最后一条评论id)

```json
{
    status: true,
    message: "",
    data: {
        childcomment: [
            {
                id: "23697",
                classid: "38",
                plid: "123072",
                topid: "12236",
                username: "kuso",
                userid: "466816",
                saytime: "2016-03-15 17:23",
                zcnum: "0",
                saytext: "fdsafdsa",
                quoteUserID: "",
                quoteUserName: "",
                is_zan: "0",
                isFirstComment: "1",
                platform: "",
                replynum: "0"
            }
        ],
        is_more: "0"
    }
}

错误返回
{
    status: false,
    message: "参数错误！",
    data: []
}
```
zcnum -- 点赞数

replynum -- 评论数

topid -- 上级评论id

quoteUserID -- 上级评论会员id

quoteUserName -- 上级评论会员名

is_more -- 是否还有更多

















