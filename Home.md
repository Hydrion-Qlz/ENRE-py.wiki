# 自定义装饰器

## 函数格式

### 不带参数

格式：

```python
def log(f):
    # @functools.wraps(f)
    def func1(*args, **kwargs):
        print(f.__name__)
        print(*args, **kwargs)
        return f(*args, **kwargs)
    return func1
```

调用：

```python
@log
def f3(x, y):
    return x + y

print(f3(1, 2))
```

输出：

```python
func1
3
```

### 带参数

格式：

```python
def log_parameter(content):
    def log(f):
        # @functools.wraps(f)
        def func2(*args, **kwargs):
            print('[%s]: %s' % (content, f.__name__))
            return f(*args, **kwargs)
        return func2
    return log
```

调用：

```python
@log_parameter("Info")
def f2(x, y):
    return x + y

f2(1, 2)
```

输出：

```python
[Info]: f2
3
```

> 存在问题，函数的`__name__`属性有问题，可以使用`@functools.wraps(f)`注解来解决这个问题

## 处理

带参数的是ast.Call，参数在args参数中，函数名在func.id中

不带参数的是ast.Name

# PYCG

> https://arxiv.org/pdf/2103.00587.pdf
>
> [[vitsalis/PyCG: Static Python call graph generator (github.com)](https://github.com/vitsalis/pycg)](https://github.com/vitsalis/pycg)

## 曾经的研究

曾经做过的研究中静态分析更关注完整性，但是对于动态语言来说，关注完整性就以为着性能损失，因此，这种方法就因为很难规模化而很少使用

[[pyan](https://github.com/davidfraser/pyan)](https://github.com/davidfraser/pyan)通过对抽象语法树进行分析得到调用图，但是在处理值和模块导入的过程间流动的方式上也有缺点

code2graph可视化了pyan构造的调用图

[[Depends](https://github.com/multilang-depends/depends)](https://github.com/multilang-depends/depends)通过推断源代码实体之间的语法关系以生成调用图，无法处理函数赋值给变量或者作为参数传递给其他变量

## 优缺点

可以分析高阶函数，模块，函数闭包，和多继承关系

没有对循环和条件做额外的分析

使用基于命名空间的变量分析来确保分析准确性

准确率和召回率都很高，速度快（对于1K行左右的项目分析时间0.38秒）

## 贡献

- 提出了一种在Python中生成实用调用图的静态方法
- 开发了一个基准套件，可以作为评估Python中调用图生成方法的标准
- 在自己开发的suite和其他一些套件中均获得了比较好的结果
- 



## 步骤

该方法包括两步：

- 计算整个模块的assignment graph，来表示各标识符之间的赋值关系
- 使用assignment graph来构造call graph，利用图来解析被调用方变量可能指向的所有函数