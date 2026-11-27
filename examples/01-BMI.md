# 例 1：BMI 计算器（两个页面 + 校验 + SharedPreferences）

## 题目要求

做一个 BMI 计算 App：

- 首页输入身高（cm）、体重（kg），选择性别。
- 点击按钮计算 BMI，跳转到报告页。
- 报告页显示 BMI 数值、分类（偏瘦 / 正常 / 超重）和输入信息。
- 空输入或非法数字要提示，不能闪退。
- 下次打开 App 自动回填上次的身高、体重、性别。
- 首页有“关于 BMI”按钮，点击弹出说明对话框。

## 页面结构

```text
MainActivity（activity_main.xml）
    │  输入身高、体重、性别
    │  点击“查看 BMI 报告”
    ↓  Intent 传 bmi / category / height / weight / gender
ReportActivity（activity_report.xml）
    │  显示结果
    │  点击“返回” → finish()
```

## 文件清单

```text
app/src/main/java/com/example/bmi/MainActivity.kt
app/src/main/java/com/example/bmi/ReportActivity.kt
app/src/main/res/layout/activity_main.xml
app/src/main/res/layout/activity_report.xml
app/src/main/res/values/strings.xml
app/src/main/AndroidManifest.xml
```

## strings.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">BMI</string>
    <string name="title_main">BMI 计算器</string>
    <string name="hint_height">身高（cm）</string>
    <string name="hint_weight">体重（kg）</string>
    <string name="gender_male">男</string>
    <string name="gender_female">女</string>
    <string name="btn_calculate">查看 BMI 报告</string>
    <string name="btn_about">关于 BMI</string>
    <string name="error_height">请输入 50–250 之间的身高</string>
    <string name="error_weight">请输入 10–300 之间的体重</string>
    <string name="about_title">关于 BMI</string>
    <string name="about_message">BMI = 体重(kg) / 身高(m) 的平方。\n低于 20 偏瘦，20–25 正常，高于 25 超重。</string>
    <string name="report_title">BMI 报告</string>
    <string name="report_bmi_label">你的 BMI</string>
    <string name="report_detail">身高 %.0f cm · 体重 %.1f kg · %s</string>
    <string name="category_thin">偏瘦</string>
    <string name="category_normal">正常</string>
    <string name="category_fat">超重</string>
    <string name="btn_back">返回</string>
</resources>
```

## activity_main.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fillViewport="true">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="vertical"
        android:padding="24dp">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/title_main"
            android:textSize="28sp"
            android:textStyle="bold" />

        <EditText
            android:id="@+id/etHeight"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="24dp"
            android:hint="@string/hint_height"
            android:inputType="numberDecimal"
            android:maxLines="1" />

        <EditText
            android:id="@+id/etWeight"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="12dp"
            android:hint="@string/hint_weight"
            android:inputType="numberDecimal"
            android:maxLines="1" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="16dp"
            android:text="性别"
            android:textSize="16sp" />

        <RadioGroup
            android:id="@+id/rgGender"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:orientation="horizontal">

            <RadioButton
                android:id="@+id/rbMale"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:checked="true"
                android:text="@string/gender_male" />

            <RadioButton
                android:id="@+id/rbFemale"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:text="@string/gender_female" />
        </RadioGroup>

        <Button
            android:id="@+id/btnCalculate"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="24dp"
            android:text="@string/btn_calculate"
            android:textAllCaps="false" />

        <Button
            android:id="@+id/btnAbout"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:text="@string/btn_about"
            android:textAllCaps="false" />
    </LinearLayout>
</ScrollView>
```

## activity_report.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<ScrollView xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:fillViewport="true">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:gravity="center_horizontal"
        android:orientation="vertical"
        android:padding="24dp">

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="@string/report_title"
            android:textSize="26sp"
            android:textStyle="bold" />

        <TextView
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="32dp"
            android:text="@string/report_bmi_label"
            android:textSize="16sp" />

        <TextView
            android:id="@+id/tvBmi"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="0.00"
            android:textColor="#1565C0"
            android:textSize="56sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/tvCategory"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="8dp"
            android:textSize="24sp"
            android:textStyle="bold" />

        <TextView
            android:id="@+id/tvDetail"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginTop="24dp"
            android:gravity="center"
            android:textSize="16sp" />

        <Button
            android:id="@+id/btnBack"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:layout_marginTop="40dp"
            android:text="@string/btn_back"
            android:textAllCaps="false" />
    </LinearLayout>
</ScrollView>
```

## MainActivity.kt

```kotlin
package com.example.bmi

import android.content.Context
import android.content.Intent
import android.os.Bundle
import android.widget.Button
import android.widget.EditText
import android.widget.RadioGroup
import androidx.appcompat.app.AlertDialog
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    private lateinit var etHeight: EditText
    private lateinit var etWeight: EditText
    private lateinit var rgGender: RadioGroup

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        etHeight = findViewById(R.id.etHeight)
        etWeight = findViewById(R.id.etWeight)
        rgGender = findViewById(R.id.rgGender)
        val btnCalculate = findViewById<Button>(R.id.btnCalculate)
        val btnAbout = findViewById<Button>(R.id.btnAbout)

        // 启动时回填上次输入
        val prefs = getSharedPreferences("bmi_prefs", Context.MODE_PRIVATE)
        etHeight.setText(prefs.getString("height", ""))
        etWeight.setText(prefs.getString("weight", ""))
        val savedGender = prefs.getString("gender", "男")
        rgGender.check(if (savedGender == "女") R.id.rbFemale else R.id.rbMale)

        btnCalculate.setOnClickListener { calculateAndOpenReport() }
        btnAbout.setOnClickListener { showAboutDialog() }
    }

    private fun calculateAndOpenReport() {
        // 1. 读输入
        val heightText = etHeight.text.toString().trim()
        val weightText = etWeight.text.toString().trim()

        // 2. 校验：空、非数字、NaN、范围
        val height = heightText.toDoubleOrNull()
        if (height == null || !height.isFinite() || height !in 50.0..250.0) {
            etHeight.error = getString(R.string.error_height)
            return
        }
        etHeight.error = null

        val weight = weightText.toDoubleOrNull()
        if (weight == null || !weight.isFinite() || weight !in 10.0..300.0) {
            etWeight.error = getString(R.string.error_weight)
            return
        }
        etWeight.error = null

        // 3. 计算
        val heightM = height / 100.0
        val bmi = weight / (heightM * heightM)

        val category = when {
            bmi < 20.0 -> getString(R.string.category_thin)
            bmi <= 25.0 -> getString(R.string.category_normal)
            else -> getString(R.string.category_fat)
        }

        // 4. 保存输入，下次打开自动回填
        val gender = if (rgGender.checkedRadioButtonId == R.id.rbFemale) "女" else "男"
        getSharedPreferences("bmi_prefs", Context.MODE_PRIVATE)
            .edit()
            .putString("height", heightText)
            .putString("weight", weightText)
            .putString("gender", gender)
            .apply()

        // 5. 跳转并传数据
        val intent = Intent(this, ReportActivity::class.java)
        intent.putExtra("bmi", bmi)
        intent.putExtra("category", category)
        intent.putExtra("height", height)
        intent.putExtra("weight", weight)
        intent.putExtra("gender", gender)
        startActivity(intent)
    }

    private fun showAboutDialog() {
        AlertDialog.Builder(this)
            .setTitle(R.string.about_title)
            .setMessage(R.string.about_message)
            .setPositiveButton("知道了", null)
            .show()
    }

    override fun onPause() {
        super.onPause()
        // 即使没点计算，退出前也保存一次草稿
        val gender = if (rgGender.checkedRadioButtonId == R.id.rbFemale) "女" else "男"
        getSharedPreferences("bmi_prefs", Context.MODE_PRIVATE)
            .edit()
            .putString("height", etHeight.text.toString())
            .putString("weight", etWeight.text.toString())
            .putString("gender", gender)
            .apply()
    }
}
```

## ReportActivity.kt

```kotlin
package com.example.bmi

import android.os.Bundle
import android.widget.Button
import android.widget.TextView
import androidx.appcompat.app.AppCompatActivity
import java.util.Locale

class ReportActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_report)

        // 读取上一页传来的数据
        val bmi = intent.getDoubleExtra("bmi", 0.0)
        val category = intent.getStringExtra("category") ?: ""
        val height = intent.getDoubleExtra("height", 0.0)
        val weight = intent.getDoubleExtra("weight", 0.0)
        val gender = intent.getStringExtra("gender") ?: ""

        val tvBmi = findViewById<TextView>(R.id.tvBmi)
        val tvCategory = findViewById<TextView>(R.id.tvCategory)
        val tvDetail = findViewById<TextView>(R.id.tvDetail)
        val btnBack = findViewById<Button>(R.id.btnBack)

        tvBmi.text = String.format(Locale.US, "%.2f", bmi)
        tvCategory.text = category
        tvDetail.text = getString(R.string.report_detail, height, weight, gender)

        btnBack.setOnClickListener { finish() }
    }
}
```

## AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.BMI">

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
    </application>
</manifest>
```

主题名 `Theme.BMI` 要和 `themes.xml` 里一致。新建项目时保持模板默认主题即可，不用改。

## 变体 1：只用一个页面

如果题目只要求“点击后显示结果”，不要第二个 Activity：

- 删除 `ReportActivity`、`activity_report.xml`。
- 首页加三个 TextView：`tvBmi`、`tvCategory`、`tvDetail`。
- 点击按钮直接：

```kotlin
tvBmi.text = String.format(Locale.US, "%.2f", bmi)
tvCategory.text = category
tvDetail.text = "身高 $height cm，体重 $weight kg，$gender"
```

## 变体 2：加图片

根据分类切换图片：

```kotlin
val ivResult = findViewById<ImageView>(R.id.ivResult)
ivResult.setImageResource(
    when {
        bmi < 20.0 -> R.drawable.bot_thin
        bmi <= 25.0 -> R.drawable.bot_fit
        else -> R.drawable.bot_fat
    }
)
```

图片放 `res/drawable/bot_thin.png` 等位置，文件名小写。

## 变体 3：横屏

复制 `activity_main.xml` 到 `res/layout-land/activity_main.xml`，把 `ScrollView` 里面的 `LinearLayout` 改成横向，左边放标题/图片，右边放输入控件。

## 本题考点

- `EditText` 取文字、`inputType="numberDecimal"`
- `toDoubleOrNull()` 空值和非法字符校验
- 范围校验、`isFinite()`
- `RadioGroup` 读取选中项
- 显式 Intent 传多个基本类型
- `setResult` 不需要，直接 `finish()` 返回
- SharedPreferences 保存和回填
- `AlertDialog` 显示说明
- `String.format` 保留两位小数

## 测试点

- [ ] 输入 170 / 65，BMI 约 22.49，显示“正常”。
- [ ] 输入 170 / 45，显示“偏瘦”。
- [ ] 输入 170 / 90，显示“超重”。
- [ ] 空输入，输入框变红，不跳转、不闪退。
- [ ] 输入字母，提示错误。
- [ ] 输入 0 或负数，提示错误。
- [ ] 点“关于 BMI”，弹窗出现，点“知道了”关闭。
- [ ] 返回后再次进入，身高、体重、性别还在。
- [ ] 杀掉 App 重开，输入还在。
- [ ] 报告页按返回键回到首页，首页输入还在。
