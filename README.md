# 从零搭建 Android 应用

用 Kotlin 和 XML 视图，从空项目开始，一步一步做出可以运行的小应用。

这个仓库是一份 Android 开发学习笔记和示例集合：把项目结构、布局、控件、事件、页面跳转、数据存储、列表、弹窗和调试拆成短篇，配上 BMI、在线点单、打车三个完整小项目。适合刚接触 Android、想复习基础写法、或者想找一份可以直接改的模板的人。

## 环境

- Android Studio Otter 2025.2.1 或相近版本
- Android 13 / API 33（Pixel 2 模拟器）
- Kotlin + XML 视图（另附 Java 对照）
- Gradle Kotlin DSL

## 学习路线

1. 新建项目，认识 `app/src/main` 下的目录。
2. 用 XML 写页面，理解 `LinearLayout`、`ConstraintLayout`、`ScrollView`。
3. 放上 `EditText`、`Button`、`RadioGroup`、`CheckBox`、`Spinner` 等控件。
4. 用 `setOnClickListener` 处理点击，用 `Intent` 在页面之间传数据。
5. 用 `SharedPreferences` 或 SQLite 保存数据。
6. 用 `RecyclerView` 或 `ListView` 显示列表。
7. 用 Toast、Snackbar、AlertDialog 给用户反馈。
8. 学会看 Logcat，定位空指针、数字解析和页面未注册的问题。

## 目录导航

| 主题 | 内容 |
|---|---|
| [项目搭建流程](docs/00-项目搭建流程.md) | 新建项目、建模拟器、运行、生成 APK |
| [项目结构与 Gradle](docs/01-项目结构与Gradle.md) | 目录、Manifest、`R`、依赖、SDK 配置 |
| [布局速查](docs/02-布局速查.md) | LinearLayout、ConstraintLayout、TableLayout、ScrollView |
| [控件速查](docs/03-控件速查.md) | EditText、Button、CheckBox、RadioButton、Spinner、SeekBar |
| [Activity 与 Intent](docs/04-Activity与Intent.md) | 生命周期、页面跳转、传值、返回结果 |
| [事件处理](docs/05-事件处理.md) | 点击、长按、文字变化、列表点击 |
| [数据存储](docs/06-数据存储.md) | SharedPreferences、内部文件、SQLite |
| [列表与适配器](docs/07-列表与适配器.md) | ListView、RecyclerView、Adapter、item 布局 |
| [弹窗与提示](docs/08-弹窗与提示.md) | Toast、Snackbar、AlertDialog、日期时间选择 |
| [输入校验与计算](docs/09-输入校验与计算.md) | 空值、数字解析、范围校验、格式化 |
| [旋转与生命周期](docs/10-旋转与生命周期.md) | 横屏布局、状态保存、Activity 重建 |
| [调试与常见错误](docs/11-调试与常见错误.md) | Logcat、断点、常见异常、Gradle 报错 |
| [Java 对照](docs/12-Java对照.md) | Kotlin 与 Java 的写法对照 |
| [一页速查](cheatsheet.md) | 常用代码集中在一页 |

## 三个小项目

- [BMI 计算器](examples/01-BMI.md)：两个页面、输入校验、`Intent` 传值、SharedPreferences、AlertDialog。
- [在线点单](examples/02-在线点单.md)：RecyclerView 菜单、购物车数量、总价、确认订单页。
- [打车](examples/03-打车.md)：Spinner 选地点、SeekBar 选距离、车型计价、确认弹窗、历史记录。

每个例子都按“题目要求 → 页面结构 → 完整 XML → 完整 Kotlin → 变体 → 测试点”组织，可以直接对照修改。

## 练习与问答

- [练习题清单](questions/编程题.md)：14 道由易到难的 Android 小练习，附解题骨架。
- [理论问答](questions/理论问答.md)：38 个基础问题，覆盖生命周期、布局、存储、适配器和调试。

## 怎么用

- 先按“学习路线”顺序读，或者直接跳到当前需要的主题。
- 例子不要只看代码，先把项目跑起来，再改一两个字段看效果。
- 复制代码时记得同步修改包名、控件 id、页面名和字符串资源。
- 遇到报错先看 [调试与常见错误](docs/11-调试与常见错误.md)，再搜索具体异常。

## 许可

MIT License。示例代码可以自由用于学习和自己的项目。
