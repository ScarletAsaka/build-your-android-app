# Java 对照

课程教程同时给 Java 和 Kotlin。如果项目要求 Java，或者你更熟 Java，看这一页。布局 XML、Manifest、资源文件完全一样，只改 Activity 代码。

## 最小 Activity

Kotlin：

```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        val etName = findViewById<EditText>(R.id.etName)
        val btnOk = findViewById<Button>(R.id.btnOk)
        val tvResult = findViewById<TextView>(R.id.tvResult)

        btnOk.setOnClickListener {
            val name = etName.text.toString().trim()
            if (name.isEmpty()) {
                etName.error = "请输入姓名"
                return@setOnClickListener
            }
            tvResult.text = "你好，$name"
        }
    }
}
```

Java：

```java
public class MainActivity extends AppCompatActivity {

    private EditText etName;
    private TextView tvResult;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etName = findViewById(R.id.etName);
        Button btnOk = findViewById(R.id.btnOk);
        tvResult = findViewById(R.id.tvResult);

        btnOk.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                String name = etName.getText().toString().trim();
                if (name.isEmpty()) {
                    etName.setError("请输入姓名");
                    return;
                }
                tvResult.setText("你好，" + name);
            }
        });
    }
}
```

Java 8 以上可以用 lambda：

```java
btnOk.setOnClickListener(v -> {
    String name = etName.getText().toString().trim();
    if (name.isEmpty()) {
        etName.setError("请输入姓名");
        return;
    }
    tvResult.setText("你好，" + name);
});
```

## 语法对照

| Kotlin | Java |
|---|---|
| `val x = 1` | `final int x = 1;` |
| `var x = 1` | `int x = 1;` |
| `val name: String? = null` | `String name = null;` |
| `name ?: ""` | `name != null ? name : ""` |
| `name?.length` | `name != null ? name.length() : 0` |
| `lateinit var et: EditText` | `private EditText et;` |
| `findViewById<EditText>(R.id.et)` | `(EditText) findViewById(R.id.et)` |
| `when (x) { 1 -> ... }` | `switch (x) { case 1: ... }` |
| `"$name"` | `name`（字符串拼接用 `+`） |
| `text.toDoubleOrNull()` | `try { Double.parseDouble(text); } catch (...) {}` |
| `listOf("a", "b")` | `Arrays.asList("a", "b")` |
| `mutableListOf<String>()` | `new ArrayList<>()` |
| `items.add(x)` | `items.add(x)` |
| `items.size` | `items.size()` |
| `object : OnClickListener { ... }` | `new OnClickListener() { ... }` |

## 数字解析与校验

Kotlin：

```kotlin
val height = etHeight.text.toString().trim().toDoubleOrNull()
if (height == null || height <= 0) {
    etHeight.error = "请输入有效身高"
    return@setOnClickListener
}
```

Java：

```java
String text = etHeight.getText().toString().trim();
double height;
try {
    height = Double.parseDouble(text);
} catch (NumberFormatException e) {
    etHeight.setError("请输入有效身高");
    return;
}
if (height <= 0 || Double.isNaN(height) || Double.isInfinite(height)) {
    etHeight.setError("请输入有效身高");
    return;
}
```

## Intent 传数据

Kotlin：

```kotlin
val intent = Intent(this, ReportActivity::class.java)
intent.putExtra("bmi", bmi)
intent.putExtra("name", name)
startActivity(intent)
```

Java：

```java
Intent intent = new Intent(MainActivity.this, ReportActivity.class);
intent.putExtra("bmi", bmi);
intent.putExtra("name", name);
startActivity(intent);
```

接收：

```kotlin
val bmi = intent.getDoubleExtra("bmi", 0.0)
val name = intent.getStringExtra("name") ?: ""
```

```java
double bmi = getIntent().getDoubleExtra("bmi", 0.0);
String name = getIntent().getStringExtra("name");
if (name == null) name = "";
```

## SharedPreferences

Kotlin：

```kotlin
val prefs = getSharedPreferences("app", Context.MODE_PRIVATE)
prefs.edit().putString("name", name).apply()
val saved = prefs.getString("name", "") ?: ""
```

Java：

```java
SharedPreferences prefs = getSharedPreferences("app", Context.MODE_PRIVATE);
prefs.edit().putString("name", name).apply();
String saved = prefs.getString("name", "");
```

## Toast 与 AlertDialog

Kotlin：

```kotlin
Toast.makeText(this, "保存成功", Toast.LENGTH_SHORT).show()

AlertDialog.Builder(this)
    .setTitle("确认")
    .setMessage("确定删除吗？")
    .setPositiveButton("确定") { dialog, which ->
        deleteItem()
    }
    .setNegativeButton("取消", null)
    .show()
```

Java：

```java
Toast.makeText(this, "保存成功", Toast.LENGTH_SHORT).show();

new AlertDialog.Builder(this)
    .setTitle("确认")
    .setMessage("确定删除吗？")
    .setPositiveButton("确定", new DialogInterface.OnClickListener() {
        @Override
        public void onClick(DialogInterface dialog, int which) {
            deleteItem();
        }
    })
    .setNegativeButton("取消", null)
    .show();
```

## Java 版 RecyclerView Adapter

数据类：

```java
public class Dish {
    private final String name;
    private final double price;

    public Dish(String name, double price) {
        this.name = name;
        this.price = price;
    }

    public String getName() { return name; }
    public double getPrice() { return price; }
}
```

Adapter：

```java
public class DishAdapter extends RecyclerView.Adapter<DishAdapter.DishViewHolder> {

    public interface OnAddListener {
        void onAdd(Dish dish);
    }

    private final List<Dish> dishes;
    private final OnAddListener listener;

    public DishAdapter(List<Dish> dishes, OnAddListener listener) {
        this.dishes = dishes;
        this.listener = listener;
    }

    public static class DishViewHolder extends RecyclerView.ViewHolder {
        TextView tvName;
        TextView tvPrice;
        Button btnAdd;

        public DishViewHolder(View itemView) {
            super(itemView);
            tvName = itemView.findViewById(R.id.tvName);
            tvPrice = itemView.findViewById(R.id.tvPrice);
            btnAdd = itemView.findViewById(R.id.btnAdd);
        }
    }

    @Override
    public DishViewHolder onCreateViewHolder(ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.item_dish, parent, false);
        return new DishViewHolder(view);
    }

    @Override
    public void onBindViewHolder(DishViewHolder holder, int position) {
        Dish dish = dishes.get(position);
        holder.tvName.setText(dish.getName());
        holder.tvPrice.setText(String.format(Locale.CHINA, "¥%.2f", dish.getPrice()));
        holder.btnAdd.setOnClickListener(v -> listener.onAdd(dish));
    }

    @Override
    public int getItemCount() {
        return dishes.size();
    }
}
```

Activity：

```java
RecyclerView recyclerView = findViewById(R.id.recyclerView);
List<Dish> dishes = new ArrayList<>();
dishes.add(new Dish("牛肉面", 18.0));
dishes.add(new Dish("蛋炒饭", 15.0));

DishAdapter adapter = new DishAdapter(dishes, dish -> {
    Toast.makeText(this, "加入 " + dish.getName(), Toast.LENGTH_SHORT).show();
});

recyclerView.setLayoutManager(new LinearLayoutManager(this));
recyclerView.setAdapter(adapter);
```

## Java 版生命周期

```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
}

@Override
protected void onStart() {
    super.onStart();
}

@Override
protected void onResume() {
    super.onResume();
}

@Override
protected void onPause() {
    super.onPause();
}

@Override
protected void onStop() {
    super.onStop();
}

@Override
protected void onDestroy() {
    super.onDestroy();
}
```

## Java 版状态保存

```java
@Override
protected void onSaveInstanceState(Bundle outState) {
    super.onSaveInstanceState(outState);
    outState.putString("draft", etInput.getText().toString());
    outState.putDouble("total", total);
}
```

```java
if (savedInstanceState != null) {
    etInput.setText(savedInstanceState.getString("draft", ""));
    total = savedInstanceState.getDouble("total", 0.0);
}
```

## 选择建议

- 如果课程作业一直用 Kotlin，继续用 Kotlin，不要临场换语言。
- 如果项目要求 Java，用上面的模板；布局和 XML 不用改。
- Java 的匿名内部类更长，但逻辑和 Kotlin 一一对应，照抄结构即可。
