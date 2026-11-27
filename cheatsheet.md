# 一页速查

## 1. 新建项目（Otter）

1. **New Project → Empty Views Activity**。不要选 `Empty Activity`，那个默认是 Compose。
2. Name 填题目名，Package 填 `com.example.xxx`，Language 选 Kotlin，Minimum SDK 选 API 24。
3. 等 Gradle Sync 完成，选 Pixel 2 API 33，点绿色 Run，先确认空页面能跑。
4. 第二个页面：右键包名 → **New → Activity → Empty Views Activity**，会自动生成类、布局并在 Manifest 注册。

## 2. 页面骨架

`activity_main.xml`：

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="16dp">

        <TextView
            android:id="@+id/tvTitle"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="标题"
            android:textSize="24sp"
            android:textStyle="bold" />

        <EditText
            android:id="@+id/etInput"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:hint="请输入"
            android:inputType="numberDecimal" />

        <Button
            android:id="@+id/btnSubmit"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="提交" />

        <TextView
            android:id="@+id/tvResult"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:textSize="18sp" />
    </LinearLayout>
</ScrollView>
```

## 3. Activity 模板

```kotlin
package com.example.exam

import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val etInput = findViewById<EditText>(R.id.etInput)
        val btnSubmit = findViewById<Button>(R.id.btnSubmit)
        val tvResult = findViewById<TextView>(R.id.tvResult)

        btnSubmit.setOnClickListener {
            val text = etInput.text.toString().trim()
            if (text.isEmpty()) {
                etInput.error = "不能为空"
                return@setOnClickListener
            }
            tvResult.text = "你输入了：$text"
        }
    }
}
```

## 4. 页面跳转与传数据

发送：

```kotlin
val intent = Intent(this, ReportActivity::class.java)
intent.putExtra("name", "小明")
intent.putExtra("score", 88.5)
startActivity(intent)
```

接收：

```kotlin
val name = intent.getStringExtra("name") ?: ""
val score = intent.getDoubleExtra("score", 0.0)
```

返回结果（新写法）：

```kotlin
private val launcher = registerForActivityResult(
    ActivityResultContracts.StartActivityForResult()
) { result ->
    if (result.resultCode == RESULT_OK) {
        val reply = result.data?.getStringExtra("reply")
    }
}

launcher.launch(Intent(this, SecondActivity::class.java))
```

第二个页面里：

```kotlin
setResult(RESULT_OK, Intent().putExtra("reply", "ok"))
finish()
```

## 5. SharedPreferences

```kotlin
val prefs = getSharedPreferences("app", Context.MODE_PRIVATE)

prefs.edit()
    .putString("name", name)
    .putFloat("height", 170f)
    .apply()

val name = prefs.getString("name", "") ?: ""
val height = prefs.getFloat("height", 0f)
```

## 6. 输入校验

```kotlin
val text = etHeight.text.toString().trim()
val height = text.toDoubleOrNull()
if (height == null || height <= 0) {
    etHeight.error = "请输入有效身高"
    return@setOnClickListener
}
```

## 7. 列表

```kotlin
val items = mutableListOf("苹果", "香蕉", "橙子")
val adapter = ArrayAdapter(this, android.R.layout.simple_list_item_1, items)
listView.adapter = adapter

listView.setOnItemClickListener { _, _, position, _ ->
    Toast.makeText(this, items[position], Toast.LENGTH_SHORT).show()
}
```

## 8. 弹窗与提示

```kotlin
Toast.makeText(this, "保存成功", Toast.LENGTH_SHORT).show()

AlertDialog.Builder(this)
    .setTitle("确认")
    .setMessage("确定删除吗？")
    .setPositiveButton("确定") { _, _ ->
        // 执行删除
    }
    .setNegativeButton("取消", null)
    .show()
```

## 9. Manifest 注册新页面

```xml
<activity
    android:name=".ReportActivity"
    android:exported="false" />
```

主页面保留：

```xml
<activity
    android:name=".MainActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

## 10. SDK 33 兼容的 Gradle

设备是 API 33，不代表 `compileSdk` 必须是 33。**模板默认 36 能跑就保留**，只在 SDK Manager 没装 36、Sync 报错时才降级。

降级时 `app/build.gradle.kts` 关键部分：

```kotlin
android {
    namespace = "com.example.exam"
    compileSdk = 33
    // Otter 新写法：compileSdk { version = release(33) }

    defaultConfig {
        applicationId = "com.example.exam"
        minSdk = 24
        targetSdk = 33
        versionCode = 1
        versionName = "1.0"
    }
}

dependencies {
    implementation("androidx.core:core-ktx:1.10.1")
    implementation("androidx.appcompat:appcompat:1.6.1")
    implementation("com.google.android.material:material:1.9.0")
    implementation("androidx.constraintlayout:constraintlayout:2.1.4")
    implementation("androidx.recyclerview:recyclerview:1.3.1")
}
```

如果模板 `MainActivity` 有 `enableEdgeToEdge()` 和 `ViewCompat.setOnApplyWindowInsetsListener`，降级到 33 时删掉这两段和 `androidx.activity` 依赖，保留 `setContentView` 即可。

## 11. 常见错误速查

| 现象 | 原因 / 处理 |
|---|---|
| `Unresolved reference: R` | 包名和目录不一致；Build → Clean Project；检查 XML 是否有错 |
| `findViewById` 返回 null | `setContentView` 写错布局，或 `R.id` 与 XML 不一致 |
| 一输入空值就闪退 | 没做空值和 `toDoubleOrNull()` 校验 |
| 页面打不开 | 新 Activity 没在 Manifest 注册 |
| 安装失败 `exported` | API 31+ 的带 intent-filter 的 Activity 必须写 `android:exported` |
| 模拟器没出现 | Tools → Device Manager 启动 Pixel 2 API 33；等完全开机再 Run |
| Gradle 报 SDK 找不到 | Tools → SDK Manager 安装 Android 13 (API 33)，再 Sync |
| 按钮文字全大写 | Button 加 `android:textAllCaps="false"` |
| 横屏控件挤在一起 | 新建 `res/layout-land/同名.xml` |
| 旋转后输入丢失 | 用 `onSaveInstanceState` 或 SharedPreferences 保存 |
