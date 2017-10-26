# IF 函数和嵌套 IF 函数
## IF 函数
IF 函数是 Excel 中最常用的一个函数*。它的作用是：如果函数的条件为真，则执行A，如果为假则执行B。
在 Excel（测试环境 Office Excel 2016）中输入 `=IF(` 后，我们能看到这个函数的格式提示：

```
IF(logical_test, [value_if_true], [value_if_false])
```
* `logical_test` 就是条件，这个条件会根据实际情况返回一个值（真为1，假为0）
* `value_if_true` 就是当函数为真时，执行的内容。这里可以输出的内容，也可以是函数。
* `value_if_false` 就是当函数为假时，执行的内容。这里可以输出的内容，也可以是函数。

举个简单的例子

```
假设 a, b 是两个变量

IF(a > b, "a is bigger", "b is bigger")
```
上面函数中，条件就是 `a 大于 b`，那么当这个条件成立（为真），就会输出 `a is bigger`，如果条件不成立，就会输出 `b is bigger`。

>注：如果在 `[value_if_true]` 和 `[value_if_false]` 的区域你想输出文字，你的文字需要使用英文双引号框起来：`e.g.: "Hello!"`

## 嵌套 IF 函数
嵌套 IF 函数 (Nested IF function) 属于 IF 函数的拓展使用方法，因为一个 IF 函数只能有一个条件，如果你有需要的话，你可以在一个 IF 函数中的 `[value_if_true]` 或 `[value_if_false]` 位置，继续写一个 IF 函数，达到函数嵌套的效果。


*说法来自 Microsoft Office 支持

> reference:
> 1. https://support.office.com/en-us/article/IF-function-69aed7c9-4e8a-4755-a9bc-aa8bbff73be2
> 2. https://support.office.com/en-us/article/IF-function-%E2%80%93-nested-formulas-and-avoiding-pitfalls-0b22ff44-f149-44ba-aeb5-4ef99da241c8?ui=en-US&rs=en-US&ad=US