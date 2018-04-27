## 获到单篇文章
函数名: ```get_article```   

参数说明：
1. $code：文章CODE，用于获到指定code的单篇，当设置该参数后，其它参数将不处理  
2. $sort：栏目名
3. $tag： TAG标签
4. $flag：文章标志 只能设置为： `recommend` `top` `cover` 或 `special` 默认为空 可不传值
    > recommend : 推荐  
    > top : 置顶  
    > cover : 封面  
    > special : 特殊  
5. $mode：文章内容规模
6. $orderby： 排序方法  只能设置为： `new` 或 `hot` 默认为:new 可不传值  
    > new : 最新  
    > hot : 最热  
7. $ordertype： 排序方法  只能设置为： `desc` 或 `asc` 默认为:desc 可不传值   
    > desc : 倒序
    > asc : 正序

如：

`get_article('', 'news', '', '',)`
