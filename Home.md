Welcome to the PythonWar wiki!
# Python Learning

## 一、过滤、映射和归约

reduce函数是 Python 标准库functools模块中的函数，它可以实现对一组数据的归约操作，第一个参数是代表运算的函数，第二个参数是运算的数据，第三个参数是运算的初始值。很显然，reduce函数也是高阶函数，它和filter函数、map函数一起构成了处理数据中非常关键的三个动作：归约、过滤和映射。

这里对map函数进行解释：
map() 是 Python 中的一个内置函数，用于将一个函数应用到可迭代对象​（如列表、元组等）的每个元素上，并返回一个迭代器。它通常用于简化对多个元素进行相同操作的代码。

语法为 `map(function, iterable, ...)` <br>
​**function**：要应用的函数。<br>
​**iterable**：一个或多个可迭代对象（如列表、元组等）。<br>
**​返回值**：返回一个迭代器，包含将 function 应用到 iterable 中每个元素后的结果。

## 二、面向对象编程