# 三小时练习计划

## 第 0–10 分钟：读题目，不写代码

在纸上或注释里写清楚三件事：

1. **有几个页面？** 首页、结果页、历史页。
2. **每个页面显示什么？** 标题、输入框、按钮、结果文字、列表。
3. **数据从哪里来、到哪里去？** 用户输入 → 计算 → 显示 / 传给下一页 / 存起来。

把题目里的动词圈出来：

- “输入” → EditText
- “选择” → RadioGroup / Spinner / CheckBox
- “计算” → 公式 + 校验
- “显示” → TextView
- “跳转” → Intent
- “保存” → SharedPreferences / SQLite
- “列表” → RecyclerView / ListView
- “确认” → AlertDialog

## 第 10–30 分钟：建项目，先跑空页面

- 新建 **Empty Views Activity**。
- 包名 `com.example.项目名`。
- 等 Sync 完成。
- 启动 Pixel 2 API 33。
- Run，确认空白页能打开。

**空页面跑不起来，不要开始写业务代码。** 先解决 SDK、Gradle、模拟器问题。

## 第 30–60 分钟：把所有 XML 摆出来

顺序：

1. 主页面布局。
2. 第二个页面布局（如果有）。
3. `strings.xml` 里的标题、按钮文字。
4. 每个控件起好 `id`，命名统一：

```text
etHeight, etWeight       输入框
tvResult, tvTotal        显示文字
btnCalculate, btnSubmit  按钮
rgGender, rbMale         单选
cbCheese                 复选
rvOrders, listView       列表
```

布局先能看，不要求好看。用 `ScrollView + LinearLayout` 最快。题目明确要求 ConstraintLayout 时再用。

## 第 60–110 分钟：写主流程

每个页面按同一个模板：

```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    setContentView(R.layout.activity_main)

    bindViews()
    setupListeners()
    loadData()
}

private fun bindViews() {
    // findViewById
}

private fun setupListeners() {
    // setOnClickListener
}

private fun loadData() {
    // SharedPreferences / 初始列表
}
```

主流程只做一件事：**输入 → 校验 → 计算 → 显示 / 跳转**。

先不要加：

- 动画
- 复杂配色
- 历史记录
- 删除、排序、搜索
- 横屏

## 第 110–145 分钟：加题目要求的附加功能

按重要程度和实现难度排序：

1. 第二个页面 + Intent 传数据（通常必做）。
2. SharedPreferences 记住输入（很容易，加分稳）。
3. 列表展示（RecyclerView 或 ListView）。
4. 删除 / 清空 / 重置。
5. 历史记录（SQLite 或 JSON）。
6. 横屏布局。
7. 美化。

每加一个功能，Run 一次。不要一次写 200 行再跑。

## 第 145–170 分钟：测试清单

按这个顺序点：

1. **冷启动**：杀掉 App，重新打开，首页正常。
2. **正常输入**：合法数据，结果正确。
3. **空输入**：不闪退，有提示。
4. **非法输入**：字母、符号、负数、0。
5. **边界值**：身高 0、1000；数量 0、999。
6. **跳转**：进第二页，数据显示正确。
7. **返回**：按返回键回上一页，不重复建页面。
8. **旋转**：如果题目要求，转一次看数据。
9. **列表**：为空时有提示；添加/删除后刷新。
10. **重复点击**：连点按钮不会加两次（如果会，加禁用或判断）。

## 第 170–180 分钟：收尾

- 把 `TODO`、测试 Toast、无用按钮删掉。
- 确认 App 名称、标题和题目一致。
- **Build → Build APK(s)**，确认能生成。
- 如果需要打包项目，确认 `app/src`、`build.gradle.kts`、`settings.gradle.kts` 都在。
- 不要再改核心逻辑。

## 不同题型的起手式

### 计算类（BMI、汇率、成绩）

单页面：

```text
EditText 输入 → Button 计算 → TextView 显示
```

先写校验，再写公式。

### 两页面类（BMI 报告、订单确认）

```text
MainActivity → Intent → ReportActivity
```

先把 Intent 跑通，传一个字符串，再传数字。

### 列表类（点单、任务、历史）

```text
List<数据> + Adapter + item 布局 + RecyclerView
```

先写死 3 条数据，确认列表能显示，再接输入。

### 选择类（打车车型、支付方式）

```text
RadioGroup + when(checkedRadioButtonId)
```

先让选择能改变一个 TextView，再参与计算。

### 持久化类（记住上次输入、历史记录）

```text
SharedPreferences 存小配置
SQLite 存多条记录
```

先写保存，再写读取，最后在 `onCreate` 里回填。

## 时间不够时的保底方案

如果只剩 30 分钟：

1. 保证首页能打开。
2. 保证主按钮能算出结果。
3. 保证空输入不闪退。
4. 第二页可以只显示一个固定文字 + 传过来的一个值。
5. 放弃历史记录、横屏、美化。

如果只剩 10 分钟：

1. 不要再加功能。
2. 跑一次主流程。
3. 生成 APK。
4. 确认保存路径。

## 完成度检查

- 页面是否完整、文字是否对应题目。
- 主流程是否能跑通。
- 计算结果是否正确。
- 输入校验是否做了。
- 页面跳转和数据传递是否正确。
- 代码结构是否清楚（变量名、函数拆分）。
- 是否有题目要求的附加功能。

**能跑但丑 > 好看但跑不起来。**

## 完成前 60 秒

- [ ] App 能冷启动。
- [ ] 主流程能走通。
- [ ] 空输入不闪退。
- [ ] 没有红色报错。
- [ ] APK 已生成 / 项目已保存。
- [ ] 保存到指定位置。
