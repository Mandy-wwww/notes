# 代码用法速查表（看懂代码用）

> 看到一行代码不知道什么意思时来这里查。左边是"长什么样"，右边是"白话意思"。
> 例子都来自本人 BMI 作业（A02–A05）。
> 另见：[考试笔记 README](README.md) · [BMI 项目演进笔记](BMI_evolution.md)

## 目录

1. [怎么读一段 Android 代码](#1-怎么读一段-android-代码)
2. [Java 基础：类和结构](#2-java-基础类和结构)
3. [Java 基础：变量和类型](#3-java-基础变量和类型)
4. [Java 基础：修饰词](#4-java-基础修饰词)
5. [Java 基础：判断、循环、运算](#5-java-基础判断循环运算)
6. [Java 基础：特殊写法](#6-java-基础特殊写法)
7. [Android：页面（Activity）](#7-android页面activity)
8. [Android：控件和事件](#8-android控件和事件)
9. [Android：跳转和传值](#9-android跳转和传值)
10. [Android：菜单和对话框](#10-android菜单和对话框)
11. [Android：线程和网络](#11-android线程和网络)
12. [Android：存储](#12-android存储)
13. [Android：架构（MVP / MVVM）](#13-android架构mvp--mvvm)
14. [Android：列表和 Fragment](#14-android列表和-fragment)
15. [XML 布局属性](#15-xml-布局属性)
16. [Manifest 和 Gradle](#16-manifest-和-gradle)
17. [看懂报错信息](#17-看懂报错信息)

---

## 1. 怎么读一段 Android 代码

拿到一个 Java 文件，按这个顺序看：

1. **第一行 `package`**：这个文件属于哪个包（文件夹），一般不用管
2. **`import` 那几行**：用到了哪些别人写好的类，一般不用管（Android Studio 自动加）
3. **`public class Xxx extends Yyy implements Zzz`**：这是什么东西 —— 一个页面？一个工具类？
4. **最上面的变量**（字段）：这个类要记住哪些东西
5. **`onCreate`**（如果是页面）：页面打开时做了什么 —— 从这里开始读
6. **其他方法**：被谁调用？一般是按钮点击、菜单选择、回调

**读一行代码的技巧**：从等号右边往左读。
`EditText vHeight = findViewById(R.id.heightET);`
→ "在布局里找到 id 叫 heightET 的控件" → "把它存进名叫 vHeight 的变量" → "这个变量的类型是 EditText（输入框）"

---

## 2. Java 基础：类和结构

| 长什么样 | 白话意思 | 例子 |
|---|---|---|
| `package com.example.bmi;` | 这个文件放在 com/example/bmi 文件夹里 | 每个文件第一行 |
| `import android.widget.Toast;` | 我要用别人写好的 Toast 这个类 | 用到什么就 import 什么 |
| `public class MainActivity { ... }` | 定义一个"类"（一个设计图），名字叫 MainActivity，大括号里是它的内容 | 每个 .java 文件一个主类 |
| `extends AppCompatActivity` | **继承**：我是 AppCompatActivity 的一种，自动拥有它的所有能力 | 所有页面都 `extends AppCompatActivity` |
| `implements BmiContract.View` | **实现接口**：我保证会写出这个接口里规定的所有方法 | `MainActivity implements BmiContract.View` |
| `interface Xxx { void a(); }` | **接口**：一张"必须实现的方法清单"，只有方法名没有内容 | `BmiContract` |
| `abstract class` / `abstract` 方法 | **抽象**：不完整的类 / 没有内容的方法，要由别人补全 | `BmiDatabase`（Room 自动补全） |
| `void showError(int resId) { ... }` | 定义一个**方法**（一段可重复执行的代码）：名字 showError，需要一个整数参数，`void` = 不返回结果 | View 接口里的方法 |
| `double calc(double h) { return h * 2; }` | 方法返回一个 double；`return` = 把结果交回去并结束方法 | |
| `new BmiPresenter(this)` | 按照 BmiPresenter 的设计图**造一个对象**，括号里是给它的材料 | `presenter = new BmiPresenter(...)` |
| `public BmiPresenter(BmiContract.View view) { ... }` | **构造方法**：名字和类名一样、没有返回类型；`new` 的时候自动执行，用来接收材料 | |
| `this` | **我自己**（当前这个对象） | `new BmiPresenter(this)` = 把我自己交给 Presenter |
| `this.view = view;` | 左边是"我的变量 view"，右边是"传进来的参数 view"；同名时用 this 区分 | 构造方法里常见 |
| `super.onCreate(savedInstanceState);` | 先执行**父类**原本的 onCreate，再执行我自己加的部分 | 重写生命周期方法时**必须写** |
| `@Override` | 标记：这个方法是**重写**父类 / 接口的；写错名字时编译器会提醒 | 几乎每个 onXxx 方法上面 |
| `BmiContract.View` | 点号 = "里面的"：BmiContract 里面的 View | 内部接口 / 内部类 |
| `// 注释` 、`/* 注释 */` 、`/** 文档注释 */` | 给人看的说明，程序不执行 | |

---

## 3. Java 基础：变量和类型

| 长什么样 | 白话意思 | 例子 |
|---|---|---|
| `int age = 20;` | 整数 | `int tableIndex = (int) age - 6;` |
| `double bmi = 22.5;` | 小数 | `double bmi = weight / (height * height);` |
| `boolean isMale = true;` | 真 / 假 | `boolean isMale = (gender == 1.0);` |
| `long time = 1700000000000L;` | 很大的整数（时间戳用） | `System.currentTimeMillis()` |
| `String name = "Tom";` | 文字（字符串） | `String height = vHeight.getText().toString();` |
| `double[] arr = {1, 2, 3};` | 数组：一排同类型的数据，`arr[0]` 是第一个 | `limitTable[0]` |
| `double[][] table = {{...}, {...}};` | 二维数组：表格，`table[行][列]` | `boysTable[tableIndex]` 取一整行 |
| `List<BmiRecord> list = new ArrayList<>();` | 列表：可以增减的一串数据；`<>` 里写装的是什么类型 | `list.add(x)` 加、`list.get(0)` 取、`list.size()` 个数 |
| `null` | 空：这个变量现在什么都没指向 | `if (INSTANCE == null)` |
| `final int MAX = 10;` | `final` = 赋值后不能再改 | |
| `(int) age` 、`(EditText) findViewById(...)` | **强制类型转换**：把小数变整数（去掉小数部分）/ 告诉 Java 这是 EditText | A02 的写法 |

**文字 ↔ 数字的转换（最常用）**

| 长什么样 | 白话意思 |
|---|---|
| `Double.parseDouble("170")` | 文字 → 小数（不是数字会抛 NumberFormatException） |
| `Integer.parseInt("20")` | 文字 → 整数 |
| `String.valueOf(22.5)` | 数字 → 文字 |
| `String.format(Locale.US, "%.2f", bmi)` | 数字 → 保留两位小数的文字："22.50"。`%d` 整数、`%s` 文字、`%+.2f` 带正负号 |
| `new DecimalFormat("0.00").format(bmi)` | 同上，另一种写法（A02 用的） |
| `"BMI: " + bmi` | 文字 + 数字 = 拼成一段文字 |

---

## 4. Java 基础：修饰词

| 长什么样 | 白话意思 |
|---|---|
| `public` | 公开：任何地方都能用 |
| `private` | 私有：只有这个类自己能用 |
| `protected` | 自己和子类能用（`onCreate` 是 protected） |
| （什么都不写） | 同一个包（文件夹）里能用 |
| `static` | 属于**类本身**而不是某个对象，大家共享一份；可以 `类名.xxx` 直接用，例如 `BmiRepository.today()` |
| `final` | 不能再改 |
| `static final` | 常量，例如 `private static final String KEY_HEIGHT = "height";` |
| `volatile` | 多线程时保证大家看到的是最新值（单例模式用） |
| `synchronized (X.class) { ... }` | 加锁：同一时间只允许一个线程进入这段代码 |

---

## 5. Java 基础：判断、循环、运算

| 长什么样 | 白话意思 |
|---|---|
| `if (条件) { A } else if (条件2) { B } else { C }` | 如果……就 A，否则如果……就 B，都不是就 C |
| `==` | 数字是否相等（`gender == 1.0`） |
| `s.equals("")` 、`s.isEmpty()` | **文字**是否相等 / 是否为空 —— 文字比较不要用 `==` |
| `!=` | 不等于 |
| `&&` 、`\|\|` 、`!` | 并且、或者、不是 |
| `a ? b : c` | a 成立就取 b，否则取 c：`isMale ? boysTable[i] : girlsTable[i]` |
| `for (int i = 0; i < n; i++) { }` | 重复 n 次，i 从 0 数到 n-1 |
| `for (BmiRecord r : records) { }` | 把 records 里的每一个依次拿出来叫 r |
| `while (条件) { }` | 条件成立就一直重复 |
| `return;` | 立刻结束这个方法（常用在判空失败后） |
| `i++` 、`x += 2` | i 加 1；x 加 2 |
| `Math.min(a, b)` 、`Math.max` 、`Math.round` | 取小、取大、四舍五入 |

---

## 6. Java 基础：特殊写法

**try / catch：可能出错的代码**

```java
try {
    double h = Double.parseDouble(text);   // 可能出错的代码
} catch (NumberFormatException e) {        // 如果出了这种错，就执行这里（e 是错误信息）
    view.showError(R.string.input_invalid);
} finally {
    // 不管有没有出错，最后都会执行（关连接用）
}
```

`throws Exception` 写在方法后面 = "这个方法可能出错，调用我的人要自己 try-catch"。

**Lambda（箭头函数）：把"一段要做的事"当作参数传进去**

| 长什么样 | 白话意思 |
|---|---|
| `v -> presenter.handleAboutClick()` | "收到 v 时，执行箭头右边这句"。v 是被点的控件，用不到可以不管 |
| `() -> { ...多句... }` | 没有参数，执行大括号里的几句 |
| `(dialog, which) -> { }` | 有两个参数 |
| `state -> render(state)` | 收到新状态时调用 render |
| `adapter::submitList` | **方法引用**，等于 `list -> adapter.submitList(list)` |

**匿名内部类：Lambda 的老写法（A02 用的）**

```java
submit.setOnClickListener(new View.OnClickListener() {   // 当场造一个"点击监听器"
    @Override
    public void onClick(View v) {                        // 必须实现的方法
        // 点击后做的事
    }
});
// 等价于 Lambda：submit.setOnClickListener(v -> { /* 点击后做的事 */ });
```

只有一个方法的接口才能写成 Lambda；有多个方法的（例如 `RoomDatabase.Callback`、`LlmService.Callback`）只能用匿名内部类。

**注解（@开头）**：给编译器 / 框架看的标签

| 长什么样 | 白话意思 |
|---|---|
| `@Override` | 这是重写的方法 |
| `@NonNull` / `@Nullable` | 这个值不会是 null / 可能是 null（提醒用，不影响运行） |
| `@Entity` `@Dao` `@Database` `@Query` `@Insert` `@PrimaryKey` | Room 的标签，告诉 Room 这是表 / 操作 / 数据库 / SQL |

**泛型 `<T>`**：尖括号里写"装的是什么类型"
`List<String>` 装文字的列表；`MutableLiveData<String>` 装文字的 LiveData；`Callback<List<BmiRecord>>` 回调结果是记录列表。

---

## 7. Android：页面（Activity）

| 长什么样 | 白话意思 |
|---|---|
| `public class MainActivity extends AppCompatActivity` | 这是一个页面 |
| `protected void onCreate(Bundle savedInstanceState)` | 页面**创建时**自动执行（只一次）；页面的代码从这里开始 |
| `savedInstanceState` | 旋转屏幕前保存的数据；第一次打开时是 null |
| `setContentView(R.layout.activity_main);` | 显示 activity_main.xml 这个布局 |
| `onResume()` | 页面**每次**回到前台时执行（适合刷新数据） |
| `onDestroy()` | 页面关闭时执行（适合收尾） |
| `finish();` | 关闭当前页面，回到上一页 |
| `R.layout.xxx` 、`R.id.xxx` 、`R.string.xxx` 、`R.drawable.xxx` 、`R.menu.xxx` | 自动生成的资源编号：布局、控件、文字、图片、菜单 |
| `getString(R.string.bmi_result)` | 取出 strings.xml 里的文字（自动按语言选中文 / 英文） |
| `getString(R.string.trend_range, a, b, 3)` | 取文字并把 `%1$s`、`%2$s`、`%3$d` 替换成后面的值 |
| `getResources().getConfiguration().locale.getLanguage()` | 当前系统语言："zh" 或 "en" |
| `Context` / `this`（在 Activity 里） | "上下文"：很多方法需要知道"在哪个页面 / 哪个 App 里"，传 `this` 即可 |
| `getApplicationContext()` | 整个 App 的 Context（单例里用，避免拖住页面） |
| `MainActivity.this` | 在匿名内部类里指"外面那个页面"（因为里面的 this 指的是内部类自己） |

---

## 8. Android：控件和事件

| 长什么样 | 白话意思 |
|---|---|
| `EditText vHeight = findViewById(R.id.heightET);` | 在布局里找到 id 为 heightET 的输入框，存进变量 |
| `vHeight.getText().toString()` | 取输入框里的文字 |
| `.trim()` | 去掉前后空格 |
| `vHeight.setText("170");` | 往输入框 / 文字框里放内容 |
| `textView.setText(R.string.xxx);` | 放 strings.xml 里的文字 |
| `vWeight.requestFocus();` | 把光标移到这个输入框 |
| `image.setImageResource(R.drawable.bot_fat);` | 换图片 |
| `result.setTextColor(0xFF008000);` | 改文字颜色。`0xAARRGGBB`：AA 透明度（FF 不透明）、RR 红、GG 绿、BB 蓝 |
| `result.setBackgroundColor(0xFFFF0000);` | 改背景色（纯红） |
| `view.setVisibility(View.GONE);` | 隐藏（不占位置）；`INVISIBLE` 隐藏但占位置；`VISIBLE` 显示 |
| `button.setOnClickListener(v -> ...);` | 按钮被点击时做什么 |
| `Toast.makeText(this, R.string.bmi_warning, Toast.LENGTH_LONG).show();` | 屏幕下方弹出一行提示，几秒后消失。`this` 在哪个页面、中间是内容、`LENGTH_LONG/SHORT` 时长。**别忘了 `.show()`** |

---

## 9. Android：跳转和传值

| 长什么样 | 白话意思 |
|---|---|
| `Intent intent = new Intent(this, ReportActivity.class);` | 准备一张"从这里去 ReportActivity"的通知单 |
| `Bundle bundle = new Bundle();` | 一个装数据的袋子 |
| `bundle.putString("height", h);` | 往袋子里放数据：标签 "height"，内容 h |
| `intent.putExtras(bundle);` | 把袋子贴到通知单上 |
| `intent.putExtra("height", h);` | 不用袋子，直接贴（更简单） |
| `startActivity(intent);` | 出发，打开新页面 |
| `Bundle bundle = getIntent().getExtras();` | 在新页面里：拿到通知单上的袋子 |
| `bundle.getString("height")` | 按标签取出数据（标签必须和放的时候一样） |
| `new Intent(Intent.ACTION_VIEW, Uri.parse("https://..."))` | **隐式** Intent：不指定页面，让系统找能打开网址的 App（浏览器） |

---

## 10. Android：菜单和对话框

| 长什么样 | 白话意思 |
|---|---|
| `onCreateOptionsMenu(Menu menu)` | 系统问："右上角菜单长什么样？" |
| `getMenuInflater().inflate(R.menu.menu_options, menu);` | 回答：照 menu_options.xml 做。**inflate = 把 XML 变成真正的界面** |
| `onOptionsItemSelected(MenuItem item)` | 用户点了某个菜单项 |
| `item.getItemId()` | 点的是哪一项（和 `R.id.menu_about` 比较） |
| `return true;` | "我处理好了" |
| `registerForContextMenu(bmiIcon);` | 让这个控件支持长按菜单 |
| `onCreateContextMenu` / `onContextItemSelected` | 长按菜单的"长什么样" / "点了哪项" |
| `new AlertDialog.Builder(this).setTitle(...).setMessage(...).setPositiveButton("OK", null).show();` | 弹出对话框：标题、内容、OK 按钮（null = 点了就关闭）。一串 `.xxx()` 是**逐步设置**，最后 `.show()` 显示 |

---

## 11. Android：线程和网络

**两条规则**：网络 / 数据库**不能在主线程**（会卡死或报错）；改界面**只能在主线程**。

| 长什么样 | 白话意思 |
|---|---|
| `new Thread(() -> { ... }).start();` | 开一个新的后台线程执行大括号里的事 |
| `runOnUiThread(() -> tv.setText(x));` | 回到主线程改界面（Activity 里用） |
| `new Handler(Looper.getMainLooper())` | 一个"送信员"，专门把事情送回主线程 |
| `mainHandler.post(() -> callback.onSuccess(reply));` | 让送信员把这件事带回主线程执行 |
| `Executors.newSingleThreadExecutor()` | 一个固定的后台工人（线程池），活按顺序排队做 |
| `executorService.execute(() -> dao.insert(r));` | 把这件活交给后台工人 |
| `URL url = new URL("https://...");` | 网址对象 |
| `(HttpURLConnection) url.openConnection()` | 打开网络连接 |
| `conn.setRequestMethod("GET")` / `"POST"` | GET = 只拿数据；POST = 带着数据发过去（A04 用 POST） |
| `conn.setRequestProperty("Authorization", "Bearer " + key)` | 请求头：附带 API Key |
| `conn.getResponseCode()` | 服务器回复的状态码：200 成功、401 key 无效、404 找不到 |
| `conn.getInputStream()` + `BufferedReader` + `readLine()` | 一行一行读服务器的回复 |
| `StringBuilder sb; sb.append(line); sb.toString()` | 把很多段文字高效地拼起来 |
| `conn.disconnect()` | 关闭连接 |
| `interface Callback { void onSuccess(String r); void onError(String m); }` | **回调**：后台做完后"打电话"通知你结果 |

**JSON**（网络数据的格式：`{}` 是对象，`[]` 是数组）

| 长什么样 | 白话意思 |
|---|---|
| `new JSONObject(text)` | 把一段 JSON 文字变成可以取值的对象 |
| `json.getJSONObject("usd")` | 取里面名叫 usd 的 `{}` |
| `json.getJSONArray("choices")` | 取里面名叫 choices 的 `[]` |
| `arr.getJSONObject(0)` | 取数组第 1 个 |
| `json.getString("name")` / `getDouble("rate")` / `getInt` | 取文字 / 小数 / 整数 |
| `json.optString("k", "")` | 取文字，没有就用默认值（不会报错） |
| `new JSONObject().put("model", "x")` | 自己拼一个 JSON（POST 发送用） |
| `json.toString()` | JSON 对象 → 文字 |

A04 的 `json.getJSONArray("choices").getJSONObject(0).getJSONObject("message").optString("content")`
= 取 choices 数组 → 第 1 个 → 里面的 message → 里面的 content 文字。

---

## 12. Android：存储

**SharedPreferences**（存少量设置）

| 长什么样 | 白话意思 |
|---|---|
| `getSharedPreferences("BMI", MODE_PRIVATE)` | 打开名叫 BMI 的小本子（只有本 App 能读） |
| `prefs.edit()` | 开始改写 |
| `editor.putString("height", "170")` | 写一条：标签 height，内容 "170" |
| `editor.apply()` | 保存（后台慢慢写，不卡界面）；`commit()` 立即保存 |
| `prefs.getString("height", "")` | 读一条；没有时返回第二个参数（默认值） |
| `prefs.contains("height")` | 有没有保存过这一条 |

**Room**（存多条记录的数据库）

| 长什么样 | 白话意思 |
|---|---|
| `@Entity(tableName = "bmi_records")` | 这个类 = 一张表；每个对象 = 表里一行 |
| `@PrimaryKey` | 主键：每行唯一的编号；`autoGenerate = true` 自动编号 |
| `@ColumnInfo(name = "record_date")` | 这个变量对应的列名 |
| `@Dao` | 这个接口 = 对表的操作清单 |
| `@Insert(onConflict = OnConflictStrategy.REPLACE)` | 插入；主键重复就**覆盖**（A05"同一天保留最新"靠它） |
| `@Query("SELECT * FROM bmi_records WHERE record_date >= :fromDate ORDER BY record_date ASC")` | 查询：取所有列，日期 ≥ 参数 fromDate，按日期从小到大。`:fromDate` = 方法参数 |
| `@Database(entities = {...}, version = 1)` | 数据库包含哪些表、版本号 |
| `Room.databaseBuilder(context, BmiDatabase.class, "bmi_database").build()` | 创建数据库（文件名 bmi_database） |
| `getInstance()` + `static volatile INSTANCE` + 两次 `if (INSTANCE == null)` | **单例模式**：全 App 只造一个数据库对象 |
| `BmiDatabase.getInstance(ctx).bmiRecordDao()` | 拿到数据库 → 拿到操作清单 |

常见 SQL：`SELECT * FROM 表` 查全部；`WHERE 条件` 过滤；`ORDER BY 列 ASC/DESC` 升序 / 降序；`LIMIT 1` 只要一条；`DELETE FROM 表` 删全部；`INSERT INTO 表 (列) VALUES (值)` 插入。

---

## 13. Android：架构（MVP / MVVM）

| 长什么样 | 白话意思 |
|---|---|
| `BmiContract` | 合同：规定 View 和 Presenter 各有哪些方法 |
| `presenter.handleSubmit(...)` | 页面把用户操作**转交**给 Presenter |
| `view.showError(...)` | Presenter **命令**页面显示结果 |
| `detachView()` / `view = null` | 页面关了，断开联系，防止往已关闭的页面写东西而闪退 |
| `extends ViewModel` | MVVM 的"大脑"，旋转屏幕也不会被销毁 |
| `new ViewModelProvider(this).get(BmiViewModel.class)` | 拿到这个页面的 ViewModel（没有就新建，有就复用） |
| `MutableLiveData<T>` | 可以改值的"可观察数据" |
| `LiveData<T>` | 只能看不能改的版本（交给外面用） |
| `liveData.setValue(x)` / `postValue(x)` | 改值：主线程用 setValue，后台线程用 postValue |
| `liveData.observe(this, x -> ...)` | **订阅**：值一变就自动执行箭头右边（页面关了自动停止） |

---

## 14. Android：列表和 Fragment

**RecyclerView**

| 长什么样 | 白话意思 |
|---|---|
| `RecyclerView` | 能高效显示很长列表的控件（滚出屏幕的行会被回收再用） |
| `Adapter` | "翻译员"：把数据列表变成一行行界面 |
| `ViewHolder` | 一行界面里的控件（找一次存起来，不用每次 findViewById） |
| `onCreateViewHolder` | 新造一行（inflate item 布局） |
| `onBindViewHolder(holder, position)` | 把第 position 条数据填进这一行 |
| `getItemCount()` | 一共几条 |
| `notifyDataSetChanged()` | 数据变了，整个列表刷新 |
| `setLayoutManager(new LinearLayoutManager(this))` | 一行一个往下排（`GridLayoutManager(this, 2)` 两列网格） |
| `LayoutInflater.from(parent.getContext()).inflate(R.layout.item_x, parent, false)` | 把 item_x.xml 变成一行真正的界面 |

**Fragment**

| 长什么样 | 白话意思 |
|---|---|
| `extends Fragment` | 页面的一块"组件"，要放在 Activity 里 |
| `onCreateView(...)` → `inflater.inflate(R.layout.fragment_x, container, false)` | 这一块长什么样 |
| `onViewCreated(view, ...)` → `view.findViewById(...)` | 界面建好后找控件、设置点击（注意是 `view.` 开头） |
| `getSupportFragmentManager().beginTransaction().replace(R.id.container, new XFragment()).commit()` | 在 container 这个位置换上 XFragment |
| `.addToBackStack(null)` | 按返回键能回到上一块 |
| `requireActivity()` / `requireContext()` | 在 Fragment 里拿所属的页面 / Context |

---

## 15. XML 布局属性

| 属性 | 白话意思 |
|---|---|
| `android:id="@+id/heightET"` | 给控件起名字（`@+id` 新建，`@id` 引用已有的） |
| `android:layout_width` / `layout_height` | 宽 / 高 |
| `match_parent` | 和外面的容器一样大（撑满） |
| `wrap_content` | 刚好包住内容 |
| `0dp` | 在 ConstraintLayout 里 = 撑满约束范围；在 LinearLayout 里配合 `layout_weight` 按比例分 |
| `dp` / `sp` | 尺寸单位（不同屏幕看起来一样大）/ 字号单位（会跟随系统字体大小） |
| `android:padding` | **内**边距：内容和自己边框之间的空隙 |
| `android:layout_margin` / `layout_marginTop` | **外**边距：自己和别人之间的空隙 |
| `android:gravity="center"` | 自己**里面的内容**怎么对齐 |
| `android:layout_gravity="center_horizontal"` | **自己**在父容器里怎么对齐（LinearLayout 里用） |
| `android:orientation="vertical"` | LinearLayout 里的东西竖着排（`horizontal` 横着排） |
| `android:layout_weight="1"` | 按比例分剩余空间 |
| `app:layout_constraintTop_toBottomOf="@id/weightET"` | 我的**顶部**贴着 weightET 的**底部**（ConstraintLayout） |
| `app:layout_constraintStart_toStartOf="parent"` | 我的左边贴着父容器左边 |
| `android:text="@string/bmi_btn"` | 显示的文字（引用 strings.xml） |
| `android:hint="..."` | 输入框里灰色的提示文字 |
| `android:inputType="number"` | 只能输入数字（`numberDecimal` 可带小数） |
| `android:textSize="20sp"` 、`textStyle="bold"` 、`textColor` | 字号、粗体、颜色 |
| `android:src="@drawable/bot_fit"` | 图片来源（ImageView） |
| `android:visibility="gone"` | 一开始隐藏 |
| `xmlns:android=...` 、`xmlns:app=...` | 声明"命名空间"，让 `android:`、`app:` 前缀能用；放在最外层标签 |
| `<!-- 注释 -->` | XML 里的注释 |

---

## 16. Manifest 和 Gradle

| 长什么样 | 白话意思 |
|---|---|
| `<uses-permission android:name="android.permission.INTERNET" />` | 申请上网权限 |
| `<activity android:name=".ReportActivity" />` | 登记一个页面（**不登记就跳转闪退**） |
| `<intent-filter> MAIN + LAUNCHER </intent-filter>` | 点 App 图标时打开这个页面 |
| `android:exported="true"` | 允许系统（桌面）打开它；启动页必须写 |
| `android:parentActivityName=".MainActivity"` | 左上角返回箭头回到哪个页面 |
| `android:icon="@drawable/icon_128"` | App 图标 |
| `implementation "androidx.room:room-runtime:2.4.3"` | 引入别人写好的库（Room） |
| `annotationProcessor "androidx.room:room-compiler:2.4.3"` | 编译时自动生成代码的工具（Room 需要） |
| `buildConfigField "String", "LONGCAT_API_KEY", "..."` | 生成一个 `BuildConfig.LONGCAT_API_KEY` 常量给 Java 用 |
| `buildFeatures { viewBinding true }` | 打开 ViewBinding 功能 |
| `minSdk` / `targetSdk` / `compileSdk` | 最低支持的 Android 版本 / 目标版本 / 编译用的版本 |
| **Sync Now**（改完 gradle 后出现的提示） | 必须点：让改动生效、下载新库 |

---

## 17. 看懂报错信息

App 闪退时，打开底部 **Logcat**，找红色的 `FATAL EXCEPTION`，往下看：

```
java.lang.NumberFormatException: empty String            ← 第 1 行：错误类型 + 原因
    at java.lang.Double.parseDouble(...)
    at com.example.bmi.ReportActivity.onCreate(ReportActivity.java:58)   ← 找自己包名的那一行：哪个文件第几行
Caused by: ...                                           ← 如果有，这里是真正的原因
```

| 错误类型 | 白话意思 |
|---|---|
| `NullPointerException` | 对一个空（null）的东西调用了方法 —— 通常是 findViewById 的 id 写错了 |
| `NumberFormatException` | 把不是数字的文字（或空文字）转成数字 |
| `ActivityNotFoundException` | 页面没在 Manifest 登记 |
| `NetworkOnMainThreadException` | 在主线程上网 |
| `CalledFromWrongThreadException` | 在后台线程改界面 |
| `IllegalStateException: Cannot access database on the main thread` | 在主线程用 Room |
| `ArrayIndexOutOfBoundsException` | 数组下标超出范围（例如 `boysTable[13]`，只有 0–12） |
| `ClassCastException` | 类型转换错了（例如把 TextView 当 Button） |
| `Resources$NotFoundException` | `setText(数字)` —— 把数字当成资源编号了，改成 `setText(String.valueOf(x))` |

**编译错误（红色波浪线）**：鼠标放上去看提示；按 **Alt + Enter**（Mac：Option + Enter）让 Android Studio 自动修复（常见：自动 import、自动补全接口方法）。
