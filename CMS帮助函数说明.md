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
5. $mode：文章内容规模 只能设置为： `0` `1` 或 `2` 默认为:2 可不传值   
    > 0: 简单数据  
    > 1: 简单数据 + TAG  
    > 2: 详细数据 
6. $orderby： 排序方法  只能设置为： `new` 或 `hot` 默认为:new 可不传值  
    > new : 最新  
    > hot : 最热  
7. $ordertype： 排序方法  只能设置为： `desc` 或 `asc` 默认为:desc 可不传值   
    > desc : 倒序
    > asc : 正序

如：

`get_article('', 'news')`  
只在第二个参数中传入`news`, 即获取 `news`栏目中的最新的一篇文章  

`get_article('', ''， 'show')`  
只在第三个参数中传入`show`, 即获取TAG名为 `show`的最新的一篇文章  

`get_article('', 'news'， '', 'recommend')`  
在第二个参数中传入`news`,同时第四个参数中传入`recommend`, 即获取 `news`栏目中的最新的一篇 **推荐** 文章 

## 获到文章列表
函数名: ```get_articles```   
参数说明：
1. $count：获到的文章数  
除了第一个参数，其它参数与函数：`get_article` 一样，不再重复说明  

## 高级使用
参数2、参数3 和参数4可能使用组合传值，组合的方式分为: `&`(与) `|`(或) 两种 
以下用参数4 $flag： 文章标志举例：  
如： `get_articles(5, ''， '', 'recommend')`   
$flag 只传入一个`recommend`， 即获取 `推荐` 的 5 篇文章   

如： `get_articles(5, ''， '', 'recommend|top')`   
$flag 传入了`recommend` 和 `top`,用了 `|`(或) 计算， 即获取 `推荐` 或者 `置顶` 的 5 篇文章   

如： `get_articles(5, ''， '', 'recommend&top')`   
$flag 传入了`recommend` 和 `top`,用了 `&`(与) 计算， 即获取 `推荐` 并且 `置顶` 的 5 篇文章  

如： `get_articles(5, ''， '', 'recommend&top|cover')`   
$flag 传入了`recommend` `top` 和 `cover`, 同时用了 `&`(与) 和 `|`(或) 计算， 这是一个组合计算，系统的处理顺序是先计算 `|`(或)  再计算 `&`(与)。文章必须有 `推荐` 标志,而且同时有 `置顶` 或 `封面`中的至少一种标志，即获取 `推荐` 并且 （`置顶` 或 `封面`) 的 5 篇文章，

栏目参数 和 TAG参数，都具有 组合传值 的特性，可能自由组合，获到文章数据


## 获到专题
函数名: ```get_specials```   
1. $count：获到的专题数  
2. $flag：专题标志 只能设置为： `recommend` `top` `cover` 或 `special` 默认为空 可不传值
    > recommend : 推荐  
    > top : 置顶  
    > cover : 封面  
    > special : 特殊  
  
如： 
```
$specials = get_specials(2);  
```   
获取最先的两个专题

```   
$specials = get_specials(2, 'top');
```   
获取最先的两个置顶专题

**返回数据**
> s_id: 专题ID  
> code: 专题名称，可组成url  
> title: 专题标题    
> img: 专题图片      
> abstract: 专题介绍  
> content: 专题内容  
> s_extended: 扩展信息    

## 数组拆分
函数名: ```sub_articles```   
1. $articles：需要拆分的源文章列表  
2. $start：拆分的起始位置
3. $length： 拆分的长度


如： 
```
$articles = get_articles(5, 'news');
$sub_articles = sub_articles($articles, 3, 2);
```   
$articles为文章列表源，一般用get_articles获到，   $start传入 `3`，即从第三个位置开始，$length传入 `2`，即拆出两篇文章。所以合起来就是：获到`news`是最新的5篇文章，并拆出第3 、第4篇文章放入$sub_articles变量中


## 数组过滤
函数名: ```filter_articles```   
1. $articles：源文章列表  
2. $filter：要过滤的文章列表 或 单篇文章
3. $length： 需要的长度  

如： 
```
$yczn_recommends_articles = get_articles(2, 'yczn', '', 'recommend'); // 需求 yczn 中推荐的2篇文章
$yczn_articles = get_articles(7, 'yczn'); // 需求 yczn 中7篇文章
$yczn = filter_articles($yczn_articles, $yczn_recommends_articles, 5); // 从$yczn_articles中过滤掉$yczn_recommends_articles，并返回指定长度的文章列表
```   
