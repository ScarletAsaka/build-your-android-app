# Android 学习与练习计划

这份笔记记录学习 Android 的顺序、常用链接和练习节奏。内容以 Kotlin + XML 视图为主，环境是 Android Studio Otter、Pixel 2 模拟器、Android 13 / API 33。

## 学习顺序

1. 新建项目，认识 `app/src/main` 下的目录。
2. 写 XML 布局，理解 `LinearLayout`、`ConstraintLayout`、`ScrollView`。
3. 熟悉输入框、按钮、单选、复选、下拉框、拖动条。
4. 用监听器处理点击，用 Intent 在页面之间传数据。
5. 用 SharedPreferences 或 SQLite 保存数据。
6. 用 RecyclerView 或 ListView 显示列表。
7. 用 Toast、Snackbar、AlertDialog 给用户反馈。
8. 学会看 Logcat，处理空指针、数字解析、页面未注册等问题。

## 常用页面

- [项目搭建流程](../docs/00-项目搭建流程.md)
- [项目结构与 Gradle](../docs/01-项目结构与Gradle.md)
- [布局速查](../docs/02-布局速查.md)
- [控件速查](../docs/03-控件速查.md)
- [Activity 与 Intent](../docs/04-Activity与Intent.md)
- [事件处理](../docs/05-事件处理.md)
- [数据存储](../docs/06-数据存储.md)
- [列表与适配器](../docs/07-列表与适配器.md)
- [弹窗与提示](../docs/08-弹窗与提示.md)
- [输入校验与计算](../docs/09-输入校验与计算.md)
- [旋转与生命周期](../docs/10-旋转与生命周期.md)
- [调试与常见错误](../docs/11-调试与常见错误.md)
- [Java 对照](../docs/12-Java对照.md)
- [一页速查](../cheatsheet.md)

## 三个小项目

- [BMI 计算器](../examples/01-BMI.md)
- [在线点单](../examples/02-在线点单.md)
- [打车](../examples/03-打车.md)

## 三小时练习节奏

1. **前 10 分钟**：读题目，写下有几个页面、每页显示什么、数据存在哪里。
2. **前 20 分钟**：建项目，先跑空页面；确认 SDK、Gradle、模拟器正常。
3. **第 30–100 分钟**：按页面写 XML，所有控件先摆上去，`id` 一次起好。
4. **第 100–160 分钟**：写 Activity 逻辑：读控件 → 校验 → 计算 → 跳转 / 存储 / 刷新。
5. **第 160–175 分钟**：跑主流程，再跑空输入、非法数字、旋转屏幕、返回键。
6. **最后 5 分钟**：确认 APK 能安装、关键页面能打开，不再大改。

## 核心知识地图

- **一个页面 = 一个 Activity + 一个布局 XML**。`setContentView(R.layout.xxx)` 把两者接起来。
- **找控件**：`findViewById<T>(R.id.xxx)`。`id` 在 XML 里写 `@+id/xxx`，代码里用 `R.id.xxx`。
- **用户操作 = 监听器**：`setOnClickListener { ... }`。
- **页面跳转 = Intent**：显式 Intent 带类名；`putExtra` 传数据；`getStringExtra` / `getDoubleExtra` 取数据。
- **临时数据放变量，持久数据放存储**：小配置用 SharedPreferences，结构化列表用 SQLite。
- **列表 = 数据集合 + 适配器 + item 布局**：简单列表用 ListView，每行有按钮用 RecyclerView。
- **输入必须校验**：空字符串、`toDoubleOrNull()` 返回 null、范围、除数为 0。
- **横屏 = 新建 `res/layout-land/` 同名布局**；旋转会重建 Activity，重要状态用 `onSaveInstanceState` 或 SharedPreferences 保存。

## 使用建议

- 把 [一页速查](../cheatsheet.md) 和三个例子的页面收藏起来。
- 先查目录，再跳到具体页面。
- 代码块可以直接选中复制，但变量名、控件 id、页面名要跟着自己的项目改。
- 如果项目要求 Java，看 [Java 对照](../docs/12-Java对照.md)，把 Kotlin 的 lambda 换成匿名内部类。

## 许可

MIT License。示例代码可以自由用于学习和自己的项目。
