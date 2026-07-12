# SSOIER C++ Solution Skill

> WorkBuddy (CodeBuddy) Skill — C++ 信息学奥赛（OI）题解自动生成器
>
> **作者：小C**
>
> | 平台 | 主页 |
> |------|------|
> | GitHub | https://github.com/xiaoxihahaha |
> | 微信 | XWL362700（+V 联系） |
> | CSDN | https://blog.csdn.net/xiaoxi_hahaha |
> | 公众号 | 小C哈哈哈 |
> | B站 | https://space.bilibili.com/369237646 |
> | X (推特) | https://x.com/dashen9999 |

给出一道 OJ 题目链接，自动抓取题目、分析解题思路、生成带注释的 C++ 参考代码，并输出结构化 Markdown 题解文件。

---

## 效果演示

只需发送一个题目链接：

```
https://bas.ssoier.cn/problem_show.php?pid=3302
```

Skill 自动完成全流程，生成如下结构的标准题解 Markdown：

| 模块 | 内容 |
|------|------|
| 题目信息 | 题号、标题、时间/内存限制 |
| 题目描述 | 原样保留（描述、输入输出格式、样例） |
| 解题思路 | 考点定位 + 算法分析 + 样例验证 |
| 参考代码 | 带逐行注释的 C++ 代码 + 代码说明 + 小贴士 |
| 知识点总结 | 本题涉及的考点提炼 |

完整示例见 [`examples/`](./examples/) 目录。

---

## 支持的 OJ 平台

| 平台 | 域名 | 状态 |
|------|------|------|
| 信息学奥赛一本通 | bas.ssoier.cn | ✅ 已验证 |
| 洛谷 | luogu.com.cn | ✅ 支持 |
| Codeforces | codeforces.com | ✅ 支持 |
| 其他 OJ | 任意可访问的题目页面 | ✅ 支持 |

---

## 安装

### 方式一：手动安装

1. 下载或 clone 本仓库

```bash
git clone https://github.com/YOUR_USERNAME/ssoier-cpp-solution.git
```

2. 将 `SKILL.md` 复制到 WorkBuddy skills 目录：

```bash
# 用户级（所有项目可用，推荐）
cp ssoier-cpp-solution/SKILL.md ~/.workbuddy/skills/ssoier-cpp-solution/SKILL.md

# 或项目级（仅当前项目）
cp ssoier-cpp-solution/SKILL.md .workbuddy/skills/ssoier-cpp-solution/SKILL.md
```

3. 重启 WorkBuddy，skill 自动生效。

### 方式二：仅保留目录结构

```bash
# 直接把整个目录放到 skills 下
cp -r ssoier-cpp-solution ~/.workbuddy/skills/ssoier-cpp-solution
```

---

## 使用方式

安装后，在 WorkBuddy 对话中直接发送题目链接即可，无需任何额外指令：

```
# 以下任一方式都会自动触发
https://bas.ssoier.cn/problem_show.php?pid=3001
帮我做这道题 https://bas.ssoier.cn/problem_show.php?pid=3302
求题解 luogu.com.cn/problem/P1001
```

**触发词**：题解、解题、信奥、OI、AC、C++竞赛、ssoier、洛谷、题目链接等。

---

## 生成的题解长什么样

以 [3302 插入元素](./examples/3302_插入元素_题解.md) 为例：

```markdown
# 3302：【例51.2】插入元素

> 来源：信息学奥赛一本通-编程启蒙（C++版）
> 题目链接：https://bas.ssoier.cn/problem_show.php?pid=3302

## 题目信息
| 时间限制 | 1000 ms |
| 内存限制 | 65536 KB |

## 解题思路
本题考查数组插入操作，核心是「后移腾位法」——从最后一个元素
开始倒序后移，腾出空位后插入新值...

## 参考代码
for (int i = n; i >= x; i--)   // 从后往前后移
    a[i + 1] = a[i];
a[x] = y;                       // 插入新值

## 知识点总结
- 一维数组的基本使用
- 数组元素的插入操作（后移腾位法）
- 顺序表的时间复杂度分析
```

---

## Skill 工作流程

```
题目链接
  │
  ▼
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  1. 提取题目  │ ──▶ │  2. 解题思路  │ ──▶ │  3. 参考代码  │
│  WebFetch    │     │  考点+算法   │     │  带注释 C++  │
│  抓取页面     │     │  样例验证    │     │  代码说明    │
└─────────────┘     └─────────────┘     └─────────────┘
                                                │
                                                ▼
                    ┌─────────────┐     ┌─────────────┐
                    │  5. 展示文件  │ ◀── │  4. 生成 MD   │
                    │  present_files│     │  标准结构     │
                    └─────────────┘     └─────────────┘
```

---

## 适用场景

- **信奥教师**：快速批量生成题解，导入知识库供学生查阅
- **信奥学生**：自学刷题时获取标准格式题解，对照学习
- **培训机构**：统一题解格式，建立标准化教学资料库

---

## 示例文件

| 文件 | 题目 | 考点 |
|------|------|------|
| [3001_Hello_World_题解.md](./examples/3001_Hello_World_题解.md) | 【例2.1】Hello World | C++ 基本程序结构 |
| [3110_比大小_题解.md](./examples/3110_比大小_题解.md) | 练19.3 比大小 | 面积计算与多分支条件判断 |
| [3302_插入元素_题解.md](./examples/3302_插入元素_题解.md) | 【例51.2】插入元素 | 数组插入操作（后移腾位法） |

---

## 技术要求

- [WorkBuddy (CodeBuddy)](https://www.codebuddy.cn/) — AI 助手平台
- 需要网络访问能力（用于 WebFetch 抓取题目页面）

---

## License

[MIT](./LICENSE) (c) 小C | GitHub：https://github.com/xiaoxihahaha

---

## Contributing

欢迎提交 Issue 或 PR：
- 发现某类题目生成效果不佳 → 提 Issue 附上题目链接和问题描述
- 有改进建议 → 直接提 PR
- 想添加其他 OJ 平台的支持 → 欢迎贡献
