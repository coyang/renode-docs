# 平台描述格式（Platform description format）

为便于将外设模型快速组装为完整的平台定义，Renode 基于日常使用中的常见用例设计了类 YAML 的平台描述格式。

此类文件通常使用 `.repl`（REnode PLatform）扩展名。

该格式旨在可读、简洁、易解析，便于复用、扩展与修改。

## 缩进（Indentation）

在 Renode 的平台描述格式中，使用“有意义的缩进”（类似 Python）与花括号（`{`、`}`）并行存在。
规则如下：

1. 仅使用空格进行缩进，缩进量必须是 4 的倍数。
2. 语法上，一层缩进对应一层括号（缩进时为开括号，回退时为闭括号）。
3. 括号内部的缩进不具意义，换行同理，均视为空白字符。
   使用有意义缩进时称为“缩进模式”（与非缩进模式相对）。
   在非缩进模式下分隔元素（对应缩进模式的各行）需使用分号。

例如，以下两种写法等价：

``` none
line1
line2
    line3
    line4
        line5
    line6
```

``` none
line1
line2 { line3; line4 { line5 }; line 6 }
```

## 注释（Comments）

支持两类注释：

- 行注释以 `//` 开始，延续至行末；
- 多行注释由 `/*` 与 `*/` 包围，可跨多行。

两类注释均可用于缩进与非缩进模式，但有一条特殊规则：
当多行注释跨行时，必须在行末结束；否则难以确定该行余下部分的缩进。

换言之，以下写法合法：

``` none
line1 /* here a comment starts
 here it continues
and here ends*/
line2
```

而下列写法不合法：

``` none
line1 /* here a comment starts
 here it continues
and here ends*/ line2
```

## 基本结构（Basic structure）

平台描述文件由“条目”（entry）组成。
条目是外设描述的基本单元。
条目的基本格式如下：

``` none
variableName: TypeName registrationInfo
    attribute1
    attribute2
    ...
    attributeN
```

`TypeName`、`registrationInfo` 与 `attributes` 都是可选的，但至少需出现一个。
若条目包含 TypeName，则为“创建条目”（creating entry），否则为“更新条目”（updating entry）。

每个创建条目会声明一个变量；同一变量只能声明一次。声明可位于文件层级的任意位置。
机器中已注册的外设也会作为变量导入，并可拥有其更新条目（但不可再次创建）。

下面两种写法均合法：

``` none
variable1: SomeType
    property: value

variable1:
    property: otherValue
```

``` none
variable1:
    property: value

variable1: SomeType
    property: otherValue
```

更新条目（未指定类型者）可更新并覆盖之前提供的信息。
最终与同一变量对应的所有条目会被“合并”，合并结果包含各条目的属性。
其中部分属性可能被更新条目覆盖而失效。

```{note}
实际意味着将选取属性的“最新”值——即文件中最后提供的值。
这同样考虑了由 `using` 关键字串联的所有文件。
指定类型的条目不享有特殊待遇，也不在选择属性值时具有优先级。
```

TypeName 通常须包含类型所在的完整命名空间。
但若命名空间以 `Antmicro.Renode.Peripherals` 开头，则该部分可省略。

创建条目（非更新条目）可选以 `local` 作为前缀——该条目中声明的变量称为“局部变量”（local）。

For example:

``` none
local cpu: SomeCPU
    StringProp: "a"

cpu:
    IntProp: 32
```

若变量为局部，则只能在该文件内引用。
下一节将更清晰，但一般而言，若一个文件依赖另一个文件，双方可声明同名的局部变量且彼此完全独立，尤其可以具有不同类型。

## 值（Values）

“值”是平台描述格式中广泛使用的概念。
值分为四类：

- 简单值（simple values）：
  - 字符串（由双引号包围，使用 `\"` 作为转义双引号）；
  - 多行字符串（由三引号 `'''` 包围，使用 `\'''` 作为转义三引号）（见下例）；
  - 布尔值（`true` 或 `false`）；
  - 数值（十进制或带 `0x` 前缀的十六进制）；
  - 范围（下文描述）；
- 引用值（reference values）：指向变量，仅以变量名给出；
- 内联对象（inline objects）：在值中直接描述对象，而不绑定任何变量（后述）；
- 列表（lists）：可包含所有类型的值（后述）。

范围表示一个区间，可有两种形式：

- `<begin, end>` or
- `<begin, +size>` where `begin`, `end` and `size` are decimal or hexadecimal numbers.

示例：`<0, 100>`、`<0x10000, +0x200>`。

列表是由方括号包围、以逗号分隔的值集合。
例如，整数列表可定义为：

``` none
[1, 2, 3]
```

列表可包含所有类型的值，包括其他列表：

``` none
[["a", "b", "c"], ["d", "e", "f"]]
```

也可包含引用值：

``` none
[cpu0, cpu1]
```

亦可包含内联对象：

``` none
[new Point { x: 640; y: 480 }, new Point { x: 5120; y: 2160 }]
```

多行字符串的转义分隔符示例：

``` none
name: '''this is \'''
some
multiline
name'''
```

## 注册信息（Registration info）

注册信息用于指示给定外设应注册到哪个寄存器以及如何注册。
外设可注册到一个或多个寄存器。
单次注册的格式如下：

``` none
@ register registrationPoint as "alias"
```

其中 `registrationPoint` 为一个值，为可选项。
`as "alias"` 部分称为“别名”（alias），同样可选。
使用 `registrationPoint` 时，若指定值为注册点则直接使用，否则将创建注册点；
如未提供注册点，则使用 `NullRegistrationPoint`，或（若不接受 `NullRegistrationPoint`）使用无构造参数或参数全为可选的注册点。

若注册点为简单值，将使用带单一参数（可由该简单值转换而来）且可能具备其他可选参数的构造函数创建注册点。
请注意，以上两种情况的任何歧义都会导致错误。

若注册点为引用值或内联对象，则直接用作注册点。

注册期间，已注册外设通常使用变量名作为名称。
用户也可通过别名覆盖为其他名称。

也支持多次注册；其形式如下：

``` none
@ {
    register1 registrationPoint1;
    register2 registrationPoint2;
    ...
    registerN registrationPointN
} as "alias"
```

各元素的含义与可选性与前述情况相同，唯一不同在于外设被多次注册，且可能位于不同寄存器。
注意——如本文开头所述——花括号内部的缩进不具意义。

注册信息可在任意条目（创建或更新）中给出，亦可出现于多个条目。
此时仅以最新条目的注册信息为准。
也可取消注册，即在不提供新的注册信息的情况下覆盖之。
使用 `@ none` 语法，例如：

``` none
variable: @none
```

## 属性（Attributes）

属性分为三类：

-   constructor or property attributes;
-   interrupt attributes;
-   init attributes.

### 构造器或属性（Constructor or property）属性

构造器或属性属性格式如下：

``` none
name: value
```

`name` 为属性名（首字母大写时）或构造器参数名（否则），`value` 为值。
用于属性时，若值可转换为该属性类型，则设置转换后的值（否则产生错误）。

但需注意，其他条目可能更新该属性，最终仅最后设置该属性的条目生效。

可使用 `none` 关键字替代值。
其含义为不为该属性设置任何值，保持应用描述前的取值。
当某条目设置了某值而我们希望更新该条目但不设置值时，这很有用。

可使用 `empty` 关键字为属性或构造器参数设置默认值：

- numerical values are set to `0`;
- string values are set to `null`;
- enum values are set to value corresponding to `index 0` in this enum;
- reference types are set to `null`;

构造器属性的合并方式类似：分析属于该变量的所有条目中的属性，并对每个名称取最后一个值。
根据合并后的属性集合选择外设的构造器。
对创建条目中指定类型的每个可能构造器，检查：

-   each parameter of the constructor has a default value or corresponding attribute, i.e. attribute having same name as the name of the parameter;
-   the corresponding attribute has value convertible (for simple types) or assignable (otherwise) to the parameter type;
-   all attributes have been used.

若满足所有条件，则将该构造器标记为可用。
若仅有一个可用构造器，则使用其创建对象。
若不存在或多于一个，则产生错误。

为便于调试构造器选择问题，建议将所有数据置于同一处（类型名与构造器属性）；因此当非创建条目包含构造器参数（实际在更新创建条目）时会发出警告。

注意，仅可为“将被创建变量”的条目提供构造器属性；无法为在处理某描述前已存在的外设对应变量提供构造器属性。

### 中断属性（Interrupt attributes）

顾名思义，中断属性用于指定该条目变量的哪些中断被连接，以及连接位置。
最简单的格式如下：

``` none
-> destination@number
```

其中 `destination` 为实现 `IGPIOReceiver` 接口的变量，`number` 为目标中断编号。
注意左侧未指定属性——仅在存在单一 `GPIO` 类型属性，或存在多个但其中一个标注 `DefaultInterrupt` 属性的情况下适用；该默认属性将被连接。

当需要显式指定连接的属性时，可使用更通用形式：

``` none
propertyName -> destination@number
```

其中 `propertyName` 为应连接的 `GPIO` 类型属性名。
若类型实现了 `INumberedGPIOOutput`，也可用编号替代属性名。

若需将多个中断连接到同一目标外设，可使用以下格式：

``` none
[irq1, irq2, ..., irqN] -> destination@[irqDest1, irqDest2, ..., irqDestN]
```

其中 `irq1` 连接至 `irqDest1`，以此类推。
同样，`irq` 可为名称或编号（若实现 `INumberedGPIOOutput`），而 `irqDest` 必须为编号。
源与目标的数量需匹配。

还可使用 `|` 将单一源连接到多个目标，适用于所有中断属性格式：

``` none
-> destination@number | another_destination@number
propertyName -> destination@number | another_destination@number
[irq1, irq2, ..., irqN] -> destination@[irqDest1, irqDest2, ..., irqDestN] | another_destination@[irqDest1, irqDest2, ..., irqDestN]
```

注意，使用 `|` 分隔的每个属性的目标数量需与源数量一致。

本地中断也有相应记法：

``` none
source -> destination#index@interrupt
```

`destination` 必须实现 `ILocalGPIOReceiver`，`index` 为本地 GPIO 接收器索引。
该记法同样适用于多个中断：

``` none
[irq1, irq2, ..., irqN] -> destination#index@[irqDest1, irqDest2, ..., irqDestN]
```

与属性类似，中断属性可更新旧有设置。
基于“源中断”进行更新，即若来自不同条目的两个属性使用相同源中断，仅以后者为准。
同样，用户可能希望取消某中断连接而不指定新连接，可使用关键字 `none`：

``` none
source -> none
```

(init-attributes)=
### 初始化属性（Init attributes）

初始化属性用于在变量上执行 Monitor 命令。
其形式如下：

``` none
init:
    monitorStatement1
    monitorStatement2
    ...
    monitorStatementN
```

``` none
init add:
    monitorStatement1
    monitorStatement2
    ...
    monitorStatementN
```

两者区别在于合并阶段：前者覆盖该变量之前的 init 属性（如存在），后者则将自身与之前的内容拼接。
最终条目会被执行：每条语句前会加上该变量绑定的外设名，并由 Monitor 直接解析。
这意味着 init 段仅对已注册的变量合法。

### 重置属性（Reset attributes）

重置属性用于在对应外设被重置时于该变量上执行 Monitor 命令。
其形式如下：

```none
reset:
    monitorStatement1
    monitorStatement2
    ...
    monitorStatementN
```

```none
reset add:
    monitorStatement1
    monitorStatement2
    ...
    monitorStatementN
```

与 [初始化属性](#init-attributes) 相同，`reset` 覆盖之前的重置属性（如存在），`reset add` 则与之前内容拼接。

在内部，该属性会为给定条目创建 `<entry>.reset` 宏，例如对 `peripheral` 条目，`peripheral.reset` 将定义为 `reset` 属性的内容。
该宏在外设被机器重置时运行，例如在 Monitor 中执行 `machine Reset`。

## 内联对象（Inline objects）

内联对象与引用值类似，但无需创建独立变量再引用，而是在引用位置直接定义。
其形式如下：

``` none
new Type
    attribute1
    attribute2
    ...
    attributeN
```

其效果等同于创建同类型且带相同属性的条目，但不可更新，且仅在引用处可用。
例如如下写法效果相同：

``` none
variable: SomeType
    SomeProperty: point

point: Point
    x: 5
    y: 3
```

``` none
variable: SomeType
    SomeProperty: new Point {x: 5; y: 3}
```

## 依赖其他文件（Depending on other files）

一个描述可依赖另一个，此时可以使用该文件中的所有（非局部）变量。

使用 `using` 关键字声明依赖：

``` none
using "path"
```

上述行称为“using 条目”。
using 条目必须位于其他所有条目之前。

可以为 using 条目添加“前缀”，为所有变量名加上指定前缀。
例如：

``` none
using "path" prefixed "prefix"
```

这会为每个变量名添加“prefix”（例如在 `path` 中定义的 `myvariable` 将显示为 `prefixmyvariable`）。

using 条目可形成任意层级。唯一限制是不得形成循环（将作为错误报告）。

## 条目覆盖顺序（Entry override order）

如前所述，条目可被覆盖。变量按一定顺序收集，后者覆盖前者。
首先自上而下处理 `using` 条目；随后自上而下收集当前文件中的条目。
当存在更多层级的 `using` 时，该过程递归应用。

例如，考虑以下平台定义：
``` none
// myplatform.repl
using "a.repl"
using "b.repl"

variable: SomeType
```

``` none
// a.repl
variable:
    SomeProperty: "set by a, first"

variable:
    SomeProperty: "set by a, second"
```

``` none
// b.repl
variable:
    SomeProperty: "set by b, first"

variable:
    SomeProperty: "set by b, second"
```

`variable.SomeProperty` 的最终值为 “set by b, second”。
原因是这是可用的对 `variable.SomeProperty` 的“最后一次”覆盖。
我们还可在 `myplatform.repl` 中进一步覆盖。
