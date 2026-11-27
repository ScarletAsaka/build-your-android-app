# Activity 与 Intent

## Activity 是什么

一个 Activity 通常对应一个屏幕。每个 Activity 都继承 `AppCompatActivity`，并重写 `onCreate()`：

```kotlin
class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        // 在这里 findViewById、设置监听器
    }
}
```

`setContentView(R.layout.activity_main)` 把 `res/layout/activity_main.xml` 显示出来。

## 生命周期

```text
onCreate() → onStart() → onResume() → 运行中
                ↑                        │
                │                        ↓
             onRestart() ← onStop() ← onPause()
                                             │
                                             ↓
                                        onDestroy()
```

常见顺序：

| 操作 | 回调顺序 |
|---|---|
| 第一次打开 | `onCreate → onStart → onResume` |
| 按 Home 键 | `onPause → onStop` |
| 从后台回来 | `onRestart → onStart → onResume` |
| 打开另一个 Activity | 当前页 `onPause → onStop` |
| 按返回键回到上一页 | 当前页 `onPause → onStop → onDestroy`，上一页 `onRestart → onStart → onResume` |
| 旋转屏幕 | `onPause → onStop → onDestroy → onCreate → onStart → onResume` |

常见问题：

- **保存数据**放 `onPause()` 或 `onSaveInstanceState()`。
- **恢复数据**放 `onCreate()`，判断 `savedInstanceState != null`。
- **旋转屏幕会重建 Activity**，所有成员变量会重置。输入框的文字系统会自动保存，但你自己定义的 `total`、`cart` 不会。

## 显式 Intent：跳到另一个页面

```kotlin
val intent = Intent(this, ReportActivity::class.java)
startActivity(intent)
```

`this` 是当前 Activity，`ReportActivity::class.java` 是目标页面。目标页面必须在 Manifest 注册。

## 传数据

发送页：

```kotlin
val intent = Intent(this, ReportActivity::class.java)
intent.putExtra("name", "小明")
intent.putExtra("bmi", 22.5)
intent.putExtra("isFat", false)
intent.putStringArrayListExtra("items", ArrayList(cartList))
startActivity(intent)
```

接收页：

```kotlin
val name = intent.getStringExtra("name") ?: ""
val bmi = intent.getDoubleExtra("bmi", 0.0)
val isFat = intent.getBooleanExtra("isFat", false)
val items = intent.getStringArrayListExtra("items") ?: arrayListOf()
```

支持的常用类型：

| 发送 | 接收 |
|---|---|
| `putExtra("k", "abc")` | `getStringExtra("k")` |
| `putExtra("k", 1)` | `getIntExtra("k", 0)` |
| `putExtra("k", 1.5)` | `getDoubleExtra("k", 0.0)` |
| `putExtra("k", true)` | `getBooleanExtra("k", false)` |
| `putStringArrayListExtra("k", list)` | `getStringArrayListExtra("k")` |

注意：

- key 必须两边一致，大小写敏感。
- `getStringExtra` 返回可空类型，用 `?: ""` 兜底。
- `getIntExtra` / `getDoubleExtra` 要传默认值。
- 不要传很大的对象；一般传字符串、数字、布尔、字符串列表足够。

## 传自定义对象

简单做法：让数据类实现 `Serializable`。

```kotlin
data class Order(
    val dishName: String,
    val count: Int,
    val total: Double
) : java.io.Serializable
```

发送：

```kotlin
val order = Order("牛肉面", 2, 36.0)
intent.putExtra("order", order)
```

接收：

```kotlin
val order = intent.getSerializableExtra("order") as? Order
```

更简单的做法：在接收页用 `putExtra` 分别传字段，不要传对象。

## 返回结果：新写法

第一个页面：

```kotlin
private val launcher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == RESULT_OK) {
        val reply = result.data?.getStringExtra("reply") ?: ""
        tvResult.text = reply
    }
}

// 点击按钮时
launcher.launch(Intent(this, SecondActivity::class.java))
```

第二个页面：

```kotlin
val data = Intent()
data.putExtra("reply", "操作成功")
setResult(RESULT_OK, data)
finish()
```

`registerForActivityResult` 必须作为 Activity 的成员变量初始化，不能写在 `onCreate` 里的 `setOnClickListener` 里面。

## 返回结果：旧写法（很多教材还在用）

```kotlin
val intent = Intent(this, SecondActivity::class.java)
startActivityForResult(intent, 100)
```

```kotlin
override fun onActivityResult(requestCode: Int, resultCode: Int, data: Intent?) {
    super.onActivityResult(requestCode, resultCode, data)
    if (requestCode == 100 && resultCode == RESULT_OK) {
        val reply = data?.getStringExtra("reply")
    }
}
```

新项目会提示 `startActivityForResult` 已废弃，但仍然能编译运行。求稳可以用新写法。

## 隐式 Intent：调用系统应用

打开网页：

```kotlin
val uri = Uri.parse("https://www.example.com")
startActivity(Intent(Intent.ACTION_VIEW, uri))
```

拨号盘：

```kotlin
val uri = Uri.parse("tel:12345678")
startActivity(Intent(Intent.ACTION_DIAL, uri))
```

分享文字：

```kotlin
val intent = Intent(Intent.ACTION_SEND).apply {
    type = "text/plain"
    putExtra(Intent.EXTRA_TEXT, "看看这个 App")
}
startActivity(Intent.createChooser(intent, "分享到"))
```

需要 `import android.net.Uri`。

## 关闭页面

```kotlin
finish()
```

从 `ReportActivity` 回到上一页。不要用 `startActivity(Intent(this, MainActivity::class.java))` 来“返回”，那样会新建一个 MainActivity，栈会越来越深。

## Manifest 注册

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>

<activity
    android:name=".ReportActivity"
    android:exported="false" />
```

第二个页面不需要 `intent-filter`。只有启动页需要 `MAIN` + `LAUNCHER`。

## 传数据的替代方案

如果两个页面只是共享一个小配置（用户名、身高、是否登录），用 SharedPreferences 比 Intent 更简单：

```kotlin
getSharedPreferences("app", Context.MODE_PRIVATE)
    .edit()
    .putString("name", "小明")
    .apply()
```

下一个页面直接读。缺点是数据会一直留着；Intent 只对这一次跳转有效。

## 常见错误

| 现象 | 原因 |
|---|---|
| `ActivityNotFoundException` | 目标 Activity 没在 Manifest 注册 |
| 接收页拿到空字符串 | key 写错，或发送时没放进去 |
| `ClassCastException` | `getSerializableExtra` 强转类型不对 |
| 返回后数据丢了 | 没有用 `setResult` + `finish`，或启动方式不对 |
| 旋转后页面重置 | 正常现象，用 `onSaveInstanceState` 保存状态 |
