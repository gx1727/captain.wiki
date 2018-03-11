## 架构
基于传统的M-V-C的思路设计，增加了路由机制和有模块的概念。  

### 模块
在`app`目录下，即为模块，目录名即为模块名，由小写字母组成

### C控制器
模块下目录 `controllers`，下即为控制器，控制器名首字母大写，且类名和文件名相同,如下：
```
class Index extends Controller
{
    function __construct()
    {
        parent::__construct(__NAMESPACE__, 'system');
        $this->return_status[10] = '不服来战';
    }
}
```
控制器必须包括`__construct`且必须调用`parent::__construct(__NAMESPACE__, 'system');`  
**__NAMESPACE__**: 当前命名空间  
**system**： 当前模块名

### M模型
模块下目录 `models` 下即为模型，控制器名首字母大写，以Model结尾，如：UserModel，且类名和文件名相同
```
class UserModel extends Model
{
    function __construct()
    {
        parent::__construct(__NAMESPACE__, 'system');
        $this->return_status[10] = '不服来战';
    }
}
```
控制器必须包括`__construct`且必须调用`parent::__construct(__NAMESPACE__, 'system');`  
**__NAMESPACE__**: 当前命名空间  
**system**： 当前模块名

### V视图
模块下目录 `views` 下即为模型，视图可以任意名，可以分目录

## 调用方法
不论是在控制器、模型或是在library中，都可以调用其它 `model`、`library` 和 `helper`,方法如下：
```
$this->model('\captain\system\UserModel', 'userMod', 'system');
```
**\captain\system\UserModel**:类名，带命名空间  
**userMod**：别名 可不传  
**system**：Model所在模块  可不传   
然后就可以使用`$this->userMod`了 
> 如果第一个参数，只使用类名而不来命名空间，则使用当前的命名空间   
> 如果第二个参数，将直接用类名为对象名    
> 如果第三个参数，将默认使用当然的的模块名  

如：
```
$this->model('UserModel');
$this->UserModel...  
```
