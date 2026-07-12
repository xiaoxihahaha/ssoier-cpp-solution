# 3001：【例2.1】Hello World

> 信息学奥赛一本通-编程启蒙（C++版）
> 题目链接：https://bas.ssoier.cn/problem_show.php?pid=3001

---

## 题目信息

| 项目 | 内容 |
|------|------|
| 时间限制 | 1000 ms |
| 内存限制 | 32768 KB |

### 【题目描述】

输出著名短句 "hello world"。

### 【输入】

无

### 【输出】

输出 "hello world"。

### 【输入样例】

```
无
```

### 【输出样例】

```
hello world
```

---

## 解题思路

这是 C++ 信息学奥赛的入门第一题，主要考察最基本的 C++ 程序结构：

1. **程序框架**：每个 C++ 程序都需要 `#include <iostream>` 引入输入输出库，并用 `int main()` 作为程序入口。
2. **输出语句**：使用 `cout << "..."` 来向屏幕输出内容，需要配合 `using namespace std;` 或写成 `std::cout`。
3. **换行处理**：题目样例输出末尾有换行，建议加上 `endl` 或 `\n`，养成良好习惯。
4. **返回值**：`main` 函数末尾返回 `0`，表示程序正常结束。

整体逻辑非常简单：**无需任何输入，直接输出一行字符串即可。**

---

## 参考代码

```cpp
#include <iostream>
using namespace std;

int main()
{
    cout << "hello world" << endl;
    return 0;
}
```

### 代码说明

- `#include <iostream>`：引入标准输入输出流库，让我们可以使用 `cout`。
- `using namespace std;`：声明使用标准命名空间，省去每次写 `std::` 的麻烦。
- `cout << "hello world" << endl;`：输出字符串 "hello world" 并换行。
- `return 0;`：程序正常结束，返回 0。

### 小贴士

对于这道题，`endl` 不是必须的（题目不强校验末尾换行），但竞赛中养成输出后换行的习惯能避免很多后续题目的格式错误。

---

## 知识点总结

- C++ 程序基本结构（头文件、main 函数、return 语句）
- 标准输出流 `cout` 的使用
- 命名空间 `std` 的引入方式
- 字符串字面量的输出
