# 项目结构与 Gradle

## 一个 Android 项目里最重要的文件

```text
app/
├─ src/main/
│  ├─ AndroidManifest.xml          # 应用配置、Activity 注册、权限
│  ├─ java/com/example/bmi/
│  │  ├─ MainActivity.kt           # 页面逻辑
│  │  └─ ReportActivity.kt
│  └─ res/
│     ├─ layout/activity_main.xml  # 页面布局
│     ├─ layout/activity_report.xml
│     ├─ values/strings.xml        # 文案
│     ├─ values/colors.xml         # 颜色
│     ├─ values/themes.xml         # 主题
│     ├─ drawable/                 # 图片、形状
│     └─ mipmap/                   # 应用图标
├─ build.gradle.kts                # 模块级构建配置
└─ build/outputs/apk/debug/        # 生成的 APK
build.gradle.kts                   # 项目级构建配置
settings.gradle.kts                # 包含哪些模块
gradle/libs.versions.toml          # 依赖版本目录（Otter 模板默认有）
local.properties                   # 本机 SDK 路径，不要提交
```

## `R` 是什么

`R` 是编译时自动生成的资源索引。XML 里写了：

```xml
<TextView
    android:id="@+id/tvTitle"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="标题" />
```

代码里就能用：

```kotlin
val tvTitle = findViewById<TextView>(R.id.tvTitle)
```

常用对应关系：

| XML | 代码 |
|---|---|
| `@+id/btnSubmit` | `R.id.btnSubmit` |
| `@string/app_name` | `R.string.app_name` |
| `@layout/activity_main` | `R.layout.activity_main` |
| `@drawable/ic_add` | `R.drawable.ic_add` |
| `@color/purple_500` | `R.color.purple_500` |

如果 `R` 变红：

1. 看 XML 是否有语法错误。
2. **Build → Clean Project**，再 **Rebuild Project**。
3. 检查 `package` 和 `namespace` 是否一致。
4. 不要手写 `import android.R`，删掉它。

## `AndroidManifest.xml`

最小结构：

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.MyApp">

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

要点：

- 每个 Activity 都要有 `<activity>`，否则 `startActivity` 会 `ActivityNotFoundException`。
- 带 `intent-filter` 的 Activity 在 API 31+ 必须写 `android:exported`，启动页写 `true`，内部页写 `false`。
- 需要网络时加：

```xml
<uses-permission android:name="android.permission.INTERNET" />
```

- 需要读写存储、定位、相机时，还要在运行时申请权限。如果只做本地计算，通常不需要。

## `app/build.gradle.kts`

Otter 新建项目默认使用版本目录，长这样：

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
}

android {
    namespace = "com.example.bmi"

    // Otter / AGP 8.13 的模板可能写成这种新写法
    compileSdk {
        version = release(36)
    }
    // 如果你的模板是旧写法，则等价于：
    // compileSdk = 36

    defaultConfig {
        applicationId = "com.example.bmi"
        minSdk = 24
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"
    }

    buildTypes {
        release {
            isMinifyEnabled = false
        }
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
    }
}

dependencies {
    implementation(libs.androidx.core.ktx)
    implementation(libs.androidx.appcompat)
    implementation(libs.material)
    implementation(libs.androidx.activity)
    implementation(libs.androidx.constraintlayout)
}
```

平时不需要改这些，除非 Sync 报错。

## SDK 33 的两种处理方式

先分清两件事：

- **设备是 API 33**：Pixel 2 模拟器跑 Android 13。
- **compileSdk 是编译用的 SDK**：不需要等于 33，只要 `minSdk <= 33`，App 就能装到 API 33 设备上。

### 情况 A：电脑上已经装了 API 36（推荐）

直接保留模板的 `compileSdk` 36、`targetSdk` 36。App 仍然可以安装到 API 33 的 Pixel 2 上。

```kotlin
compileSdk {
    version = release(36)
}
// 旧写法：compileSdk = 36

targetSdk = 36
```

这是最省事的做法。**不要因为设备是 API 33 就主动把 compileSdk 降到 33**，新版 AndroidX 依赖可能跟着报错。

### 情况 B：电脑上只有 API 33，模板 Sync 报找不到 android-36

再考虑降级。把 `compileSdk`、`targetSdk` 改成 33，并把 AndroidX 依赖固定到兼容版本：

```kotlin
android {
    namespace = "com.example.exam"
    compileSdk {
        version = release(33)
    }
    // 旧写法：compileSdk = 33

    defaultConfig {
        applicationId = "com.example.exam"
        minSdk = 24
        targetSdk = 33
        versionCode = 1
        versionName = "1.0"
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_11
        targetCompatibility = JavaVersion.VERSION_11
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

降级后还有一件事：Otter 模板的 `MainActivity` 可能自带下面两段：

```kotlin
enableEdgeToEdge()
```

```kotlin
ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { view, insets ->
    val bars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
    view.setPadding(bars.left, bars.top, bars.right, bars.bottom)
    insets
}
```

它们来自 `androidx.activity:activity` 1.8+，在 compileSdk 33 的兼容组合里可能找不到。**直接删掉 `enableEdgeToEdge()`、`ViewCompat...` 代码块，以及 `androidx.activity` 依赖**，保留普通 `setContentView` 即可，不影响功能。

如果继续用模板里的 `libs.*` 并且报错：

```text
Dependency 'androidx.core:core-ktx:1.16.0' requires libraries and applications
that depend on it to compile against version 35 or later of the Android APIs.
```

说明依赖要求更高的 `compileSdk`。两种解法：

1. 把 `compileSdk` 提高到它要求的版本（需要 SDK Manager 已安装）。
2. 把依赖降到上表中的兼容版本。建议优先保住能跑，不要花时间追最新版。

## Gradle 常见报错

| 报错 | 处理 |
|---|---|
| `SDK location not found` | 打开项目根目录 `local.properties`，确认 `sdk.dir=...` 指向本机 SDK；或 File → Sync |
| `Failed to find target with hash string 'android-33'` | SDK Manager 安装 Android 13 (API 33) |
| `compileSdk 33 ... requires 34` | 依赖版本太高，按上一节换成兼容版本 |
| `Unsupported class file major version` | JDK 版本不对；File → Project Structure → SDK Location 选 Android Studio 自带 JDK 17 |
| Gradle sync 卡住 | 检查网络；不要反复点 Sync；等进度条结束 |
| `Duplicate class` | 依赖重复，删掉重复的 `implementation` |

## 主题与控件

新建的 Empty Views Activity 通常使用 Material3 主题：

```xml
<style name="Theme.MyApp" parent="Theme.Material3.DayNight.NoActionBar" />
```

这带来两个影响：

- 可以用 `MaterialButton`、`TextInputLayout`、`MaterialAlertDialogBuilder`。
- 如果改成 `Theme.AppCompat`，Material 控件可能崩溃，普通 `AlertDialog` 仍然可用。

求稳：**按钮用 `Button`，弹窗用 `AlertDialog.Builder`，不要混用没把握的 Material 组件**。

## 包名与目录

`namespace`、`applicationId`、`package` 三者尽量保持一致：

```text
namespace = "com.example.bmi"
applicationId = "com.example.bmi"
package com.example.bmi
```

不一致通常也能跑，但 `R` 和 Manifest 容易出问题。新建项目时一次填好，后面不要改。
