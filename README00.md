# EE5415 编程考试笔记（Java）

> 依据：L01–L09、T01–T09、Storage、RecyclerView 课件 + 本人 Assignment 02–05。
> 只收录编程考试（Week 13）用得到的写法。Multimedia / Graphics(Canvas、动画) 课件注明**不考**。
>
> 另见：[BMI 项目演进笔记（T01 → A05 每一步改了什么）](BMI_evolution.md)

## 目录

0. [考场流程 & 开局检查](#0-考场流程--开局检查)
1. [项目结构 & 资源](#1-项目结构--资源)
2. [布局模板](#2-布局模板)
3. [常用控件 & 事件 & 提示框](#3-常用控件--事件--提示框)
4. [多页面：Intent](#4-多页面intent)
5. [多语言 / 横屏 / 菜单](#5-多语言--横屏--菜单)
6. [生命周期 & 保存状态](#6-生命周期--保存状态)
7. [架构：MVP / MVVM / MVI](#7-架构mvp--mvvm--mvi)
8. [线程：后台执行 + 回主线程](#8-线程后台执行--回主线程)
9. [网络：GET + JSON 解析](#9-网络get--json-解析)
10. [SharedPreferences](#10-sharedpreferences)
11. [Room 数据库](#11-room-数据库)
12. [RecyclerView](#12-recyclerview)
13. [Fragment](#13-fragment)
14. [ViewBinding / DataBinding](#14-viewbinding--databinding)
15. [常见报错速查](#15-常见报错速查)
16. [我的作业文件速查](#16-我的作业文件速查)

---

## 0. 考场流程 & 开局检查

**新建项目**：File → New → New Project → **Empty Views Activity** → Language 选 **Java** → Minimum SDK 选 API 24。

**时间分配（3 小时）**

| 时间 | 做什么 |
|---|---|
| 0–15 分钟 | 读题，画页面草图，列出需要的技术（列表？存储？网络？） |
| 15–30 分钟 | 建项目，加依赖，**先跑一次空项目**确认模拟器能用 |
| 30–150 分钟 | 一个功能一个功能做，**每做完一个就运行一次** |
| 150–180 分钟 | 补多语言、横屏、截图、打 APK、打包提交 |

**每加一样东西要改的地方**
- 新页面：layout XML + Activity 类 + **Manifest 注册** + Intent 跳转
- 用网络：Manifest 加 `INTERNET` 权限 + 后台线程
- 用 Room：build.gradle 加依赖 + Sync
- 新文字：`values/strings.xml` 和 `values-zh/strings.xml` 都加

**build.gradle 写法**（新项目默认是 `build.gradle.kts`，旧项目是 `build.gradle`）

```kotlin
// app/build.gradle.kts（Kotlin DSL）
android {
    buildFeatures {
        viewBinding = true          // 需要 ViewBinding 时
    }
}
dependencies {
    // Room（需要数据库时）
    implementation("androidx.room:room-runtime:2.6.1")
    annotationProcessor("androidx.room:room-compiler:2.6.1")
    // RecyclerView / Fragment / ViewModel / LiveData 已经包含在 appcompat + material 里，不用另加
}
```

```groovy
// app/build.gradle（Groovy，旧项目，例如我的作业）
android {
    buildFeatures { viewBinding true }
}
dependencies {
    def room_version = "2.4.3"   // compileSdk 32 用 2.4.3；compileSdk 34+ 可用 2.6.1
    implementation "androidx.room:room-runtime:$room_version"
    annotationProcessor "androidx.room:room-compiler:$room_version"
}
```

**AndroidManifest.xml**

```xml
<manifest ...>
    <uses-permission android:name="android.permission.INTERNET" />

    <!-- usesCleartextTraffic：API 地址是 http:// 而不是 https:// 时必须加 -->
    <application
        android:usesCleartextTraffic="true"
        ...>
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <!-- 每个新 Activity 都要注册！parentActivityName 让左上角出现返回箭头 -->
        <activity android:name=".DetailActivity"
                  android:parentActivityName=".MainActivity" />
    </application>
</manifest>
```

---

## 1. 项目结构 & 资源

```
app/
├── manifests/AndroidManifest.xml   组件注册、权限
├── java/com/example/xxx/           Java 代码
└── res/
    ├── layout/       activity_main.xml（竖屏）
    ├── layout-land/  activity_main.xml（横屏，控件 ID 必须和竖屏一致）
    ├── menu/         menu_options.xml、menu_context.xml
    ├── drawable/     图片
    ├── values/       strings.xml（英文/默认）、colors.xml、dimens.xml
    └── values-zh/    strings.xml（中文）
```

| 在 XML 里 | 在 Java 里 |
|---|---|
| `@string/app_name` | `getString(R.string.app_name)` |
| `@drawable/bot_fit` | `R.drawable.bot_fit` |
| `@+id/heightET`（定义） `@id/heightET`（引用） | `findViewById(R.id.heightET)` |
| `@dimen/margin` | `getResources().getDimension(R.dimen.margin)` |

带参数的字符串：`<string name="result">BMI: %1$.2f</string>` → `getString(R.string.result, bmi)`

---

## 2. 布局模板

**ConstraintLayout（默认推荐）**：每个控件至少要有一个水平约束和一个垂直约束。

```xml
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:padding="16dp">

    <!-- 宽度 0dp = 撑满左右约束之间的范围 -->
    <EditText
        android:id="@+id/inputET"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:hint="@string/hint"
        android:inputType="numberDecimal"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- 左右都约束到 parent = 水平居中 -->
    <Button
        android:id="@+id/submitBtn"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="@string/submit"
        app:layout_constraintTop_toBottomOf="@id/inputET"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

    <!-- 上下都约束 + 高度 0dp = 填满剩余高度 -->
    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/rv"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintTop_toBottomOf="@id/submitBtn"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />
</androidx.constraintlayout.widget.ConstraintLayout>
```

**LinearLayout + weight（等分/按比例分）**

```xml
<LinearLayout
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal">
    <!-- horizontal = 横着排；vertical = 竖着排 -->
    <Button android:layout_width="0dp" android:layout_weight="1" ... />
    <Button android:layout_width="0dp" android:layout_weight="1" ... />
</LinearLayout>
```

**内容太长时外面包 ScrollView**（ScrollView 只能有一个子元素）

```xml
<ScrollView android:layout_width="match_parent" android:layout_height="match_parent">
    <LinearLayout android:layout_width="match_parent"
        android:layout_height="wrap_content" android:orientation="vertical">
        ...
    </LinearLayout>
</ScrollView>
```

单位：尺寸用 `dp`，字号用 `sp`。

---

## 3. 常用控件 & 事件 & 提示框

```java
// ---- 取值 ----
EditText et = findViewById(R.id.inputET);
String s = et.getText().toString().trim();
if (s.isEmpty()) { Toast.makeText(this, R.string.warning, Toast.LENGTH_SHORT).show(); return; }
double value;
try { value = Double.parseDouble(s); }
catch (NumberFormatException e) { /* 提示输入错误 */ return; }

// ---- 点击 ----
Button btn = findViewById(R.id.submitBtn);
btn.setOnClickListener(v -> { /* 点击后执行 */ });

// ---- CheckBox ----
CheckBox cb = findViewById(R.id.checkBox);
boolean checked = cb.isChecked();
cb.setOnCheckedChangeListener((buttonView, isChecked) -> { });

// ---- RadioGroup（单选）----
RadioGroup rg = findViewById(R.id.genderGroup);
int id = rg.getCheckedRadioButtonId();          // 没选时是 -1
boolean isMale = (id == R.id.maleRB);
rg.setOnCheckedChangeListener((group, checkedId) -> { });

// ---- ToggleButton / Switch ----
ToggleButton tb = findViewById(R.id.toggle);    // Switch 用法一样
tb.setOnCheckedChangeListener((b, on) -> { });

// ---- RatingBar ----
RatingBar rb = findViewById(R.id.ratingBar);
rb.setOnRatingBarChangeListener((bar, rating, fromUser) -> { });

// ---- 显示 ----
TextView tv = findViewById(R.id.resultTV);
tv.setText(getString(R.string.result, value));
tv.setTextColor(Color.RED);                     // 或 0xFFFF0000
ImageView iv = findViewById(R.id.img);
iv.setImageResource(R.drawable.bot_fit);
view.setVisibility(View.GONE);                  // VISIBLE / INVISIBLE / GONE
```

XML 里单选按钮：

```xml
<RadioGroup android:id="@+id/genderGroup" android:orientation="horizontal"
    android:layout_width="wrap_content" android:layout_height="wrap_content">
    <RadioButton android:id="@+id/maleRB" android:text="@string/male"
        android:layout_width="wrap_content" android:layout_height="wrap_content" />
    <RadioButton android:id="@+id/femaleRB" android:text="@string/female"
        android:layout_width="wrap_content" android:layout_height="wrap_content" />
</RadioGroup>
```

**提示框**

```java
// Toast
Toast.makeText(this, "Saved", Toast.LENGTH_SHORT).show();

// Snackbar（material 库）
Snackbar.make(findViewById(android.R.id.content), R.string.warning, Snackbar.LENGTH_SHORT).show();

// AlertDialog（androidx.appcompat.app.AlertDialog）
new AlertDialog.Builder(this)
        .setTitle(R.string.about_title)
        .setMessage(R.string.about_msg)
        .setPositiveButton(android.R.string.ok, (dialog, which) -> { /* 确定 */ })
        .setNegativeButton(android.R.string.cancel, null)
        .show();
```

---

## 4. 多页面：Intent

```java
// ===== 显式 Intent：跳到自己的 Activity 并传数据 =====
Intent intent = new Intent(this, ReportActivity.class);
intent.putExtra("height", 170.0);
intent.putExtra("name", "Tom");
startActivity(intent);

// ===== 在 ReportActivity.onCreate 里取数据 =====
double h = getIntent().getDoubleExtra("height", 0);     // 第二个参数是默认值
String name = getIntent().getStringExtra("name");

// 也可以用 Bundle（我的 A02 用的写法）
Bundle bundle = new Bundle();
bundle.putString("height", "170");
intent.putExtras(bundle);
// 接收：getIntent().getExtras().getString("height")

// ===== 隐式 Intent：用系统应用打开 =====
startActivity(new Intent(Intent.ACTION_VIEW, Uri.parse("https://en.wikipedia.org/wiki/Body_mass_index")));

// ===== 关闭当前页面，返回上一页 =====
finish();
```

返回箭头：Manifest 里写 `android:parentActivityName=".MainActivity"`，或者在代码里：

```java
getSupportActionBar().setDisplayHomeAsUpEnabled(true);
@Override public boolean onSupportNavigateUp() { finish(); return true; }
```

---

## 5. 多语言 / 横屏 / 菜单

**多语言**：`res/values/strings.xml`（英文）和 `res/values-zh/strings.xml`（中文）用**同一个 name**。代码里**不要写死文字**。
判断当前语言：`String lang = getResources().getConfiguration().locale.getLanguage(); // "zh" / "en"`

**横屏**：在 `res/layout-land/` 下放同名 XML，控件 ID 与竖屏完全一致。

**Options Menu（右上角三个点）**：`res/menu/menu_options.xml`

```xml
<menu xmlns:android="http://schemas.android.com/apk/res/android"
      xmlns:app="http://schemas.android.com/apk/res-auto">
    <!-- showAsAction：never = 收在三个点里；ifRoom = 有空位就显示在标题栏 -->
    <item android:id="@+id/menu_about" android:title="@string/about"
          app:showAsAction="never" />
    <item android:id="@+id/menu_wiki" android:title="@string/wiki" />
</menu>
```

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.menu_options, menu);
    return true;
}

@Override
public boolean onOptionsItemSelected(@NonNull MenuItem item) {
    int id = item.getItemId();
    if (id == R.id.menu_about) { showAbout(); return true; }
    if (id == R.id.menu_wiki)  { openWiki();  return true; }
    return super.onOptionsItemSelected(item);
}
```

**Context Menu（长按）**

```java
// onCreate 里注册要长按的控件
registerForContextMenu(findViewById(R.id.imageView));

@Override
public void onCreateContextMenu(ContextMenu menu, View v, ContextMenu.ContextMenuInfo menuInfo) {
    super.onCreateContextMenu(menu, v, menuInfo);
    getMenuInflater().inflate(R.menu.menu_context, menu);
}

@Override
public boolean onContextItemSelected(@NonNull MenuItem item) {
    if (item.getItemId() == R.id.ctx_share) { /* ... */ return true; }
    return super.onContextItemSelected(item);
}
```

---

## 6. 生命周期 & 保存状态

| 场景 | 回调顺序 |
|---|---|
| 第一次启动 | onCreate → onStart → onResume |
| 跳到别的页面再返回 | onPause → onStop → onRestart → onStart → onResume |
| **旋转屏幕 / 切换语言** | onPause → onStop → onDestroy → onCreate → onStart → onResume |
| 按 Home 键 | onPause → onStop |

- `onCreate`：setContentView、findViewById、设置监听（**只执行一次**）
- `onResume`：每次回到页面都要刷新的数据（例如从数据库重新加载列表）
- `onDestroy`：释放资源、取消回调

**旋转后保持数据**（方法一：Bundle；方法二：ViewModel，见第 7 节）

```java
private int count = 0;

@Override
protected void onSaveInstanceState(@NonNull Bundle outState) {
    super.onSaveInstanceState(outState);
    outState.putInt("count", count);
}

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity_main);
    if (savedInstanceState != null) {
        count = savedInstanceState.getInt("count", 0);
    }
}
```

EditText 有 id 时会自动保存内容；TextView 和普通变量不会。

---

## 7. 架构：MVP / MVVM / MVI

### MVP（Presenter 主动更新 View）

```java
// Contract.java
public interface MainContract {
    interface View {
        void showResult(String text);
        void showError(int resId);
    }
    interface Presenter {
        void onSubmit(String input);
    }
}

// MainPresenter.java
public class MainPresenter implements MainContract.Presenter {
    private final MainContract.View view;
    public MainPresenter(MainContract.View view) { this.view = view; }

    @Override
    public void onSubmit(String input) {
        if (input.isEmpty()) { view.showError(R.string.warning); return; }
        double v = Double.parseDouble(input);
        view.showResult(String.valueOf(v * 2));      // 业务逻辑写在这里
    }
}

// MainActivity：implements MainContract.View
//   presenter = new MainPresenter(this);
//   btn.setOnClickListener(v -> presenter.onSubmit(et.getText().toString()));
```

### MVVM（View 观察 ViewModel；旋转屏幕数据不丢）

```java
// MainViewModel.java
public class MainViewModel extends ViewModel {
    private final MutableLiveData<String> result = new MutableLiveData<>();
    public LiveData<String> getResult() { return result; }

    public void calculate(String input) {
        if (input.isEmpty()) { result.setValue("ERROR"); return; }
        result.setValue(String.valueOf(Double.parseDouble(input) * 2));
        // 在后台线程里要用 result.postValue(...)
    }
}

// MainActivity.onCreate
MainViewModel vm = new ViewModelProvider(this).get(MainViewModel.class);
vm.getResult().observe(this, text -> resultTV.setText(text));
btn.setOnClickListener(v -> vm.calculate(et.getText().toString()));
```

### MVI（单向数据流：Intent → ViewModel → 新 State → View）

```java
public class CalcIntent {                       // 用户的操作
    public final String input;
    public CalcIntent(String input) { this.input = input; }
}
public class CalcState {                        // 不可变的界面状态
    public final String result; public final boolean error;
    public CalcState(String result, boolean error) { this.result = result; this.error = error; }
}
public class CalcViewModel extends ViewModel {
    private final MutableLiveData<CalcState> state = new MutableLiveData<>(new CalcState("", false));
    public LiveData<CalcState> getState() { return state; }
    public void process(CalcIntent intent) {
        if (intent.input.isEmpty()) state.setValue(new CalcState("", true));
        else state.setValue(new CalcState(String.valueOf(Double.parseDouble(intent.input) * 2), false));
    }
}
// Activity：vm.getState().observe(this, s -> render(s));
//           btn.setOnClickListener(v -> vm.process(new CalcIntent(et.getText().toString())));
```

---

## 8. 线程：后台执行 + 回主线程

**两条铁律**：① 网络 / 数据库 / 耗时操作**不能在主线程**；② 更新 UI **只能在主线程**。

```java
// 写法 1：Thread + runOnUiThread（Activity 里最简单）
new Thread(() -> {
    String data = doSlowWork();                  // 后台
    runOnUiThread(() -> resultTV.setText(data)); // 回主线程
}).start();

// 写法 2：Handler（不在 Activity 里时用，例如 Repository / Service 类）
Handler mainHandler = new Handler(Looper.getMainLooper());
new Thread(() -> {
    String data = doSlowWork();
    mainHandler.post(() -> resultTV.setText(data));
}).start();

// 写法 3：View.post
new Thread(() -> {
    String data = doSlowWork();
    resultTV.post(() -> resultTV.setText(data));
}).start();

// 写法 4：ExecutorService（线程池，可复用线程；课件推荐和 Handler 一起用）
ExecutorService executor = Executors.newSingleThreadExecutor();
executor.execute(() -> {
    String data = doSlowWork();
    mainHandler.post(() -> resultTV.setText(data));
});
```

ViewModel 里在后台线程更新 LiveData：用 `liveData.postValue(x)`（`setValue` 只能在主线程调用）。

---

## 9. 网络：GET + JSON 解析

前提：Manifest 加 `INTERNET` 权限；如果网址是 `http://`，还要加 `usesCleartextTraffic="true"`。

**通用 GET 工具类**（直接复制）

```java
public class HttpUtil {
    /** 在后台线程调用！返回响应正文 */
    public static String get(String urlString) throws Exception {
        HttpURLConnection conn = null;
        try {
            URL url = new URL(urlString);
            conn = (HttpURLConnection) url.openConnection();
            conn.setRequestMethod("GET");
            conn.setConnectTimeout(10000);
            conn.setReadTimeout(10000);
            int code = conn.getResponseCode();
            if (code != HttpURLConnection.HTTP_OK) {
                throw new Exception("HTTP " + code);
            }
            BufferedReader reader = new BufferedReader(
                    new InputStreamReader(conn.getInputStream(), StandardCharsets.UTF_8));
            StringBuilder sb = new StringBuilder();
            String line;
            while ((line = reader.readLine()) != null) {
                sb.append(line);
            }
            reader.close();
            return sb.toString();
        } finally {
            if (conn != null) conn.disconnect();
        }
    }
}
```

**在 Activity 里使用（T09 汇率例子）**

```java
// http://www.floatrates.com/daily/hkd.json 格式：
// {"usd":{"code":"USD","name":"U.S. Dollar","rate":0.1274,"inverseRate":7.848, ...}, "eur":{...}, ...}
private void loadRate() {
    new Thread(() -> {
        try {
            // 若 https 连不上，改用 http:// 并在 Manifest 加 usesCleartextTraffic="true"
            String json = HttpUtil.get("https://www.floatrates.com/daily/hkd.json");
            JSONObject root = new JSONObject(json);
            JSONObject usd = root.getJSONObject("usd");          // 对象里取对象
            double rate = usd.getDouble("rate");                 // 取数字
            String name = usd.getString("name");                 // 取字符串
            runOnUiThread(() -> resultTV.setText(name + ": " + rate));
        } catch (Exception e) {
            runOnUiThread(() -> Toast.makeText(this, "Error: " + e.getMessage(),
                    Toast.LENGTH_LONG).show());
        }
    }).start();
}
```

**JSON 常用操作**

```java
JSONObject root = new JSONObject(jsonString);

// 遍历对象里所有 key（例如所有币种）
Iterator<String> keys = root.keys();
while (keys.hasNext()) {
    String key = keys.next();                     // "usd", "eur" ...
    JSONObject item = root.getJSONObject(key);
    String code = item.getString("code");
    double rate = item.getDouble("rate");
}

// 数组 [ ... ]（例如课件里的地震数据 {"earthquakes":[{...},{...}]}）
JSONArray arr = root.getJSONArray("earthquakes");
for (int i = 0; i < arr.length(); i++) {
    JSONObject eq = arr.getJSONObject(i);
    double mag = eq.getDouble("magnitude");
    String time = eq.getString("datetime");
}

// 不确定字段存不存在时用 opt：不存在返回默认值，不会抛异常
String s = root.optString("key", "");
double d = root.optDouble("key", 0);

// 构造 JSON（POST 请求体，参考 A04 LlmService）
JSONObject body = new JSONObject();
body.put("model", "xxx");
body.put("messages", new JSONArray().put(new JSONObject().put("role", "user").put("content", "hi")));
String bodyText = body.toString();
```

网络结果 + RecyclerView：在后台把 JSON 解析成 `List<Item>`，然后 `runOnUiThread(() -> adapter.setData(list));`

---

## 10. SharedPreferences

适合保存少量键值对，例如设置、上次输入的内容。

```java
// 写
SharedPreferences prefs = getSharedPreferences("BMI", MODE_PRIVATE);
SharedPreferences.Editor editor = prefs.edit();
editor.putString("height", "170");
editor.putInt("age", 20);
editor.putBoolean("isMale", true);
editor.apply();                         // apply 异步；commit 同步并返回 boolean

// 读（第二个参数 = 没有保存过时的默认值）
String h = prefs.getString("height", "");
int age = prefs.getInt("age", 0);
boolean male = prefs.getBoolean("isMale", true);

// 删除
prefs.edit().remove("height").apply();
prefs.edit().clear().apply();
```

自动填入：在 `onCreate` 里读取，然后 `et.setText(h)`；在提交按钮里保存。

---

## 11. Room 数据库

四个文件：**Entity**（表）→ **DAO**（SQL 操作）→ **Database**（单例）→ **Repository**（后台线程）。
⚠️ Room **不能在主线程**访问，否则报 `Cannot access database on the main thread`。

```java
// ===== Note.java：Entity =====
@Entity(tableName = "notes")
public class Note {
    @PrimaryKey(autoGenerate = true)
    public int id;

    @ColumnInfo(name = "title")
    public String title;

    public double value;
    public long time;                          // System.currentTimeMillis()

    public Note(String title, double value, long time) {
        this.title = title;
        this.value = value;
        this.time = time;
    }
}
// 如果用字符串做主键（例如日期），要加 @NonNull：
//   @PrimaryKey @NonNull public String date;
```

```java
// ===== NoteDao.java =====
@Dao
public interface NoteDao {
    @Insert(onConflict = OnConflictStrategy.REPLACE)   // 主键重复就覆盖
    void insert(Note note);

    @Update
    void update(Note note);

    @Delete
    void delete(Note note);

    @Query("SELECT * FROM notes ORDER BY time DESC")
    List<Note> getAll();                               // 普通查询：要在后台线程调用

    @Query("SELECT * FROM notes ORDER BY time DESC")
    LiveData<List<Note>> getAllLive();                 // 返回 LiveData：Room 自动在后台查，数据变化自动通知

    @Query("SELECT * FROM notes WHERE title = :title")
    List<Note> findByTitle(String title);

    @Query("DELETE FROM notes")
    void deleteAll();
}
```

```java
// ===== AppDatabase.java：单例 =====
@Database(entities = {Note.class}, version = 1, exportSchema = false)
public abstract class AppDatabase extends RoomDatabase {
    public abstract NoteDao noteDao();

    private static volatile AppDatabase INSTANCE;

    public static AppDatabase getInstance(Context context) {
        if (INSTANCE == null) {
            synchronized (AppDatabase.class) {
                if (INSTANCE == null) {
                    INSTANCE = Room.databaseBuilder(context.getApplicationContext(),
                                    AppDatabase.class, "app_database")
                            .fallbackToDestructiveMigration()   // 改了表结构时直接重建
                            .build();
                }
            }
        }
        return INSTANCE;
    }
}
```

```java
// ===== NoteRepository.java：写操作放后台线程 =====
public class NoteRepository {
    private final NoteDao dao;
    private final ExecutorService executor = Executors.newSingleThreadExecutor();
    private final Handler mainHandler = new Handler(Looper.getMainLooper());

    public interface Callback<T> { void onResult(T result); }

    public NoteRepository(Context context) {
        dao = AppDatabase.getInstance(context).noteDao();
    }

    public void insert(Note note) {
        executor.execute(() -> dao.insert(note));
    }

    public void delete(Note note) {
        executor.execute(() -> dao.delete(note));
    }

    public LiveData<List<Note>> getAllLive() {       // 配合 observe 使用，最省事
        return dao.getAllLive();
    }

    public void getAll(Callback<List<Note>> callback) {   // 不用 LiveData 时
        executor.execute(() -> {
            List<Note> list = dao.getAll();
            mainHandler.post(() -> callback.onResult(list));
        });
    }
}
```

```java
// ===== Activity 里使用 =====
NoteRepository repo = new NoteRepository(this);
repo.getAllLive().observe(this, notes -> adapter.setData(notes));   // 列表自动刷新
saveBtn.setOnClickListener(v -> repo.insert(new Note(title, value, System.currentTimeMillis())));
```

改了 Entity 字段后：把 `version` 加 1（有 `fallbackToDestructiveMigration` 就不用写迁移），或者卸载 App 重装。

---

## 12. RecyclerView

**四步**：① 页面布局放 RecyclerView ② 写一行的布局 `item_xxx.xml` ③ 写 Adapter + ViewHolder ④ Activity 里设置 LayoutManager 和 Adapter。

```xml
<!-- res/layout/item_note.xml：一行的样子
     ⚠️ 根布局高度必须 wrap_content，写成 match_parent 会一行占满整屏 -->
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="horizontal"
    android:padding="12dp">
    <TextView android:id="@+id/titleTV"
        android:layout_width="0dp" android:layout_weight="1"
        android:layout_height="wrap_content" android:textSize="16sp" />
    <TextView android:id="@+id/valueTV"
        android:layout_width="wrap_content" android:layout_height="wrap_content" />
</LinearLayout>
```

```java
// ===== NoteAdapter.java =====
public class NoteAdapter extends RecyclerView.Adapter<NoteAdapter.NoteViewHolder> {

    public interface OnItemClickListener { void onItemClick(Note note); }

    private final List<Note> data = new ArrayList<>();
    private OnItemClickListener listener;

    public void setOnItemClickListener(OnItemClickListener listener) { this.listener = listener; }

    public void setData(List<Note> list) {           // 更新数据
        data.clear();
        data.addAll(list);
        notifyDataSetChanged();
    }

    // ViewHolder：保存一行里的控件
    public static class NoteViewHolder extends RecyclerView.ViewHolder {
        TextView titleTV, valueTV;
        public NoteViewHolder(@NonNull View itemView) {
            super(itemView);
            titleTV = itemView.findViewById(R.id.titleTV);
            valueTV = itemView.findViewById(R.id.valueTV);
        }
    }

    @NonNull
    @Override
    public NoteViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext())
                .inflate(R.layout.item_note, parent, false);   // 第三个参数必须 false
        return new NoteViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull NoteViewHolder holder, int position) {
        Note note = data.get(position);
        holder.titleTV.setText(note.title);
        holder.valueTV.setText(String.format(Locale.US, "%.2f", note.value));
        holder.itemView.setOnClickListener(v -> {
            if (listener != null) listener.onItemClick(note);
        });
    }

    @Override
    public int getItemCount() { return data.size(); }
}
```

```java
// ===== Activity.onCreate =====
RecyclerView rv = findViewById(R.id.rv);
rv.setLayoutManager(new LinearLayoutManager(this));        // 列表
// rv.setLayoutManager(new GridLayoutManager(this, 2));    // 两列网格
NoteAdapter adapter = new NoteAdapter();
rv.setAdapter(adapter);
adapter.setOnItemClickListener(note ->
        Toast.makeText(this, note.title, Toast.LENGTH_SHORT).show());
adapter.setData(list);
// 加分割线：rv.addItemDecoration(new DividerItemDecoration(this, DividerItemDecoration.VERTICAL));
```

**ListAdapter + DiffUtil**（课件进阶：只刷新变化的行，用 `submitList`）

```java
public class NoteListAdapter extends ListAdapter<Note, NoteAdapter.NoteViewHolder> {

    public NoteListAdapter() { super(DIFF_CALLBACK); }

    private static final DiffUtil.ItemCallback<Note> DIFF_CALLBACK =
            new DiffUtil.ItemCallback<Note>() {
                @Override
                public boolean areItemsTheSame(@NonNull Note oldItem, @NonNull Note newItem) {
                    return oldItem.id == newItem.id;              // 是不是同一条
                }
                @Override
                public boolean areContentsTheSame(@NonNull Note oldItem, @NonNull Note newItem) {
                    return oldItem.title.equals(newItem.title) && oldItem.value == newItem.value;
                }
            };

    @NonNull
    @Override
    public NoteAdapter.NoteViewHolder onCreateViewHolder(@NonNull ViewGroup parent, int viewType) {
        View view = LayoutInflater.from(parent.getContext()).inflate(R.layout.item_note, parent, false);
        return new NoteAdapter.NoteViewHolder(view);
    }

    @Override
    public void onBindViewHolder(@NonNull NoteAdapter.NoteViewHolder holder, int position) {
        Note note = getItem(position);                           // 用 getItem 取数据
        holder.titleTV.setText(note.title);
        holder.valueTV.setText(String.valueOf(note.value));
    }
}
// 使用：adapter.submitList(newList);   不需要 getItemCount、不需要 notifyDataSetChanged
// 配合 Room：repo.getAllLive().observe(this, adapter::submitList);
```

**多种行类型**（例如标题行 + 普通行）：重写 `getItemViewType(position)` 返回不同 int，`onCreateViewHolder` 按 `viewType` inflate 不同布局，`onBindViewHolder` 用 `instanceof` 判断 ViewHolder 类型。Adapter 泛型写 `RecyclerView.Adapter<RecyclerView.ViewHolder>`。

```java
private static final int TYPE_HEADER = 0, TYPE_ITEM = 1;
@Override public int getItemViewType(int position) { return position == 0 ? TYPE_HEADER : TYPE_ITEM; }
```

**网格里某项占满一行**

```java
GridLayoutManager glm = new GridLayoutManager(this, 2);
glm.setSpanSizeLookup(new GridLayoutManager.SpanSizeLookup() {
    @Override public int getSpanSize(int position) { return position == 0 ? 2 : 1; }
});
rv.setLayoutManager(glm);
```

---

## 13. Fragment

**Fragment = 页面的一部分**，必须放在 Activity 里。三步：继承 `Fragment` → 写布局 → 在 `onCreateView` 里 inflate。

```java
// ===== InputFragment.java（带"回调接口"：通知 Activity）=====
public class InputFragment extends Fragment {

    public interface OnSubmitListener { void onSubmit(String text); }
    private OnSubmitListener listener;

    @Override
    public void onAttach(@NonNull Context context) {
        super.onAttach(context);
        if (context instanceof OnSubmitListener) {
            listener = (OnSubmitListener) context;      // Activity 实现了这个接口
        }
    }

    @Nullable
    @Override
    public View onCreateView(@NonNull LayoutInflater inflater, @Nullable ViewGroup container,
                             @Nullable Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_input, container, false);  // 只负责 inflate
    }

    @Override
    public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);
        EditText et = view.findViewById(R.id.inputET);   // ⚠️ 用 view.findViewById
        view.findViewById(R.id.submitBtn).setOnClickListener(v -> {
            if (listener != null) listener.onSubmit(et.getText().toString());
        });
    }
}
```

```java
// ===== DetailFragment.java（带参数创建 + 可被更新）=====
public class DetailFragment extends Fragment {
    private TextView detailTV;

    public static DetailFragment newInstance(String text) {   // 带参数创建，固定写法
        DetailFragment f = new DetailFragment();
        Bundle args = new Bundle();
        args.putString("text", text);
        f.setArguments(args);
        return f;
    }

    @Nullable
    @Override
    public View onCreateView(@NonNull LayoutInflater inflater, @Nullable ViewGroup container,
                             @Nullable Bundle savedInstanceState) {
        return inflater.inflate(R.layout.fragment_detail, container, false);
    }

    @Override
    public void onViewCreated(@NonNull View view, @Nullable Bundle savedInstanceState) {
        super.onViewCreated(view, savedInstanceState);
        detailTV = view.findViewById(R.id.detailTV);
        if (getArguments() != null) {
            detailTV.setText(getArguments().getString("text", ""));
        }
    }

    public void updateDetail(String text) {
        if (detailTV != null) detailTV.setText(text);
    }
}
```

**动态添加**：Activity 布局里放容器 `FrameLayout`（不是 `<fragment>`）

```xml
<LinearLayout android:orientation="horizontal" ...>
    <FrameLayout android:id="@+id/container_left"
        android:layout_width="0dp" android:layout_weight="1" android:layout_height="match_parent" />
    <FrameLayout android:id="@+id/container_right"
        android:layout_width="0dp" android:layout_weight="2" android:layout_height="match_parent" />
</LinearLayout>
```

```java
public class MainActivity extends AppCompatActivity implements InputFragment.OnSubmitListener {
    private DetailFragment detailFragment;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        if (savedInstanceState == null) {               // 避免旋转后重复添加
            detailFragment = DetailFragment.newInstance("Hello");
            getSupportFragmentManager().beginTransaction()
                    .replace(R.id.container_left, new InputFragment())
                    .replace(R.id.container_right, detailFragment, "detail")
                    .commit();
        } else {
            detailFragment = (DetailFragment) getSupportFragmentManager().findFragmentByTag("detail");
        }
    }

    @Override
    public void onSubmit(String text) {                 // InputFragment 回调过来
        if (detailFragment != null) detailFragment.updateDetail(text);
    }
}
```

**按按钮切换页面（类似 Tab）+ 返回键回到上一个**

```java
private void show(Fragment f) {
    getSupportFragmentManager().beginTransaction()
            .replace(R.id.container, f)
            .addToBackStack(null)                       // 按返回键回到上一个 Fragment
            .commit();
}
tab1Btn.setOnClickListener(v -> show(new InputFragment()));
tab2Btn.setOnClickListener(v -> show(DetailFragment.newInstance("...")));
```

**静态添加**：直接写在 Activity 的 XML 里

```xml
<!-- android:name 要写完整包名 -->
<fragment
    android:id="@+id/fragment_detail"
    android:name="com.example.myapp.DetailFragment"
    android:layout_width="0dp" android:layout_weight="2"
    android:layout_height="match_parent" />
```

取得静态 Fragment：`(DetailFragment) getSupportFragmentManager().findFragmentById(R.id.fragment_detail)`

**两个 Fragment 共享数据（另一种做法）**：都用 Activity 范围的 ViewModel

```java
SharedViewModel vm = new ViewModelProvider(requireActivity()).get(SharedViewModel.class);
vm.getText().observe(getViewLifecycleOwner(), t -> detailTV.setText(t));   // Fragment 里用 getViewLifecycleOwner()
```

Fragment 里拿 Context：`requireContext()`；拿 Activity：`requireActivity()`。
生命周期：onAttach → onCreate → onCreateView → onViewCreated → onStart → onResume → … → onDestroyView → onDestroy → onDetach

---

## 14. ViewBinding / DataBinding

**ViewBinding**（替代 findViewById）：build.gradle 加 `viewBinding = true`，然后 Sync。
`activity_main.xml` 会生成 `ActivityMainBinding`；`item_note.xml` 会生成 `ItemNoteBinding`；控件 id `height_input` 会变成 `binding.heightInput`。

```java
// Activity
private ActivityMainBinding binding;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    binding = ActivityMainBinding.inflate(getLayoutInflater());
    setContentView(binding.getRoot());
    binding.submitBtn.setOnClickListener(v -> {
        String s = binding.inputET.getText().toString();
        binding.resultTV.setText(s);
    });
}

// Fragment
private FragmentDetailBinding binding;
@Override
public View onCreateView(@NonNull LayoutInflater inflater, ViewGroup container, Bundle b) {
    binding = FragmentDetailBinding.inflate(inflater, container, false);
    return binding.getRoot();
}
@Override public void onDestroyView() { super.onDestroyView(); binding = null; }

// RecyclerView 的 ViewHolder
public static class VH extends RecyclerView.ViewHolder {
    final ItemNoteBinding b;
    VH(ItemNoteBinding b) { super(b.getRoot()); this.b = b; }
}
// onCreateViewHolder:
//   return new VH(ItemNoteBinding.inflate(LayoutInflater.from(parent.getContext()), parent, false));
// onBindViewHolder:
//   holder.b.titleTV.setText(note.title);
```

**DataBinding**（数据变化自动更新界面）：`dataBinding = true`；XML 外层包 `<layout>`

```xml
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>
        <variable name="name" type="String" />
    </data>
    <LinearLayout ...>
        <!-- @{} 单向绑定；@={} 双向绑定（用于输入框） -->
        <TextView android:text="@{name}" ... />
    </LinearLayout>
</layout>
```

```java
ActivityMainBinding binding = DataBindingUtil.setContentView(this, R.layout.activity_main);
binding.setName("John");
binding.setLifecycleOwner(this);   // 绑定 LiveData 时需要
```

---

## 15. 常见报错速查

| 报错 / 现象 | 原因 | 解决 |
|---|---|---|
| `ActivityNotFoundException` / 点了没反应就闪退 | 新 Activity 没在 Manifest 注册 | Manifest 加 `<activity android:name=".XxxActivity"/>` |
| `NetworkOnMainThreadException` | 在主线程访问网络 | 放进 `new Thread(...)` |
| `CalledFromWrongThreadException: Only the original thread...` | 在后台线程改 UI | 用 `runOnUiThread` / `handler.post` |
| `SecurityException: Permission denied (missing INTERNET permission?)` | 没加网络权限 | Manifest 加 `INTERNET` |
| `Cleartext HTTP traffic not permitted` | 网址是 http | `android:usesCleartextTraffic="true"` 或改 https |
| `Cannot access database on the main thread` | Room 在主线程查询 | 用 Executor，或者返回 LiveData |
| `NullPointerException` 在 `findViewById(...).setXxx` | id 写错 / 布局不对 / Fragment 里没用 `view.findViewById` | 检查 id 与 setContentView 的布局 |
| `NumberFormatException` | 输入框是空的或者不是数字 | 先判空，再 try-catch |
| `Resources$NotFoundException` | `setText(int)` 传了数字 | 改成 `setText(String.valueOf(x))` |
| RecyclerView 什么都不显示 | 没设 LayoutManager / 数据为空 / 没 notify | 检查 `setLayoutManager`、`getItemCount`、`setData` |
| RecyclerView 一行占满整屏 | item 根布局高度是 match_parent | 改成 `wrap_content` |
| Room 改了字段后闪退 | 表结构变化 | version + 1，或卸载重装 |
| `Cannot resolve symbol R` / 生成类找不到 | Gradle 没同步 / XML 有错 | File → Sync Project with Gradle Files；Build → Rebuild |
| 旋转屏幕后数据没了 | Activity 被重建 | `onSaveInstanceState` 或 ViewModel |
| Fragment 旋转后叠了两层 | 每次 onCreate 都 add | 加 `if (savedInstanceState == null)` |

**调试**：`Log.d("TAG", "value=" + x);` 在下方 Logcat 用 TAG 过滤；闪退时在 Logcat 里找红色的 `FATAL EXCEPTION` 和 `Caused by`。

---

## 16. 我的作业文件速查

| 想参考 | 去看 |
|---|---|
| 输入 → 跳转 → 报告页、Bundle 传值、儿童/成人表、红底警告 | A02：`MainActivity.java`、`ReportActivity.java` |
| 中英文、横屏布局、Options/Context 菜单、打开网页、About 对话框 | A03（BMIMVP）：`values-zh/`、`layout-land/`、`menu/`、`MainActivity.java` |
| MVP / MVVM / MVI 三个版本对照 | A03：`BMIMVP`、`BMIMVVM`（`BmiViewModel` + `observe`）、`BMIMVI`（`BmiIntent`/`BmiState`） |
| HttpURLConnection POST + JSON + Handler 回主线程、Presenter 拼提示词、读 local.properties 的 BuildConfig | A04：`LlmService.java`、`ReportPresenter.java`、`app/build.gradle` |
| SharedPreferences 自动填入 | A05：`UserPrefs.java`、`MainActivity.fillSavedInput` |
| Room（Entity/DAO/Database/Callback 预置数据）+ Repository + Executor | A05：`BmiRecord`、`BmiRecordDao`、`BmiDatabase`、`BmiRepository` |
| 新页面 + 返回箭头 + onResume 刷新 | A05：`TrendActivity.java`、`AndroidManifest.xml` |

> 作业里**没有**的：RecyclerView、Fragment、GET + JSON 解析 —— 用本笔记第 9、12、13 节。
