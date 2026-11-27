# BMI 项目演进笔记：从 T01 到 A05

> 按时间顺序讲清楚：每一版**在做什么**、**新增 / 修改了哪些文件**、**改了文件的哪一部分**、**为什么这样写**。
> 所有内容对照本人 Assignment 02–05 的真实代码整理。包名统一为 `com.example.bmi`。

## 目录

- [全局路线图](#全局路线图)
- [第 0 步 · T01：开发环境 & 项目结构](#第-0-步--t01开发环境--项目结构)
- [第 1 步 · T02：BMI 基础版（两个页面）](#第-1-步--t02bmi-基础版两个页面)
- [第 2 步 · A02：加年龄 / 性别 + 成人、儿童两套标准](#第-2-步--a02加年龄--性别--成人儿童两套标准)
- [第 3 步 · A03：多语言 + 菜单 + 横屏 + 三种架构](#第-3-步--a03多语言--菜单--横屏--三种架构)
- [第 4 步 · A04：调用 LLM 获取健康建议](#第-4-步--a04调用-llm-获取健康建议)
- [第 5 步 · A05：SharedPreferences + Room + 趋势图](#第-5-步--a05sharedpreferences--room--趋势图)
- [文件演进总表](#文件演进总表)
- [考试时从零写一个类似 App 的顺序](#考试时从零写一个类似-app-的顺序)

---

## 全局路线图

| 周 | 课 / 作业 | 这一步做了什么 | 学到的技术 |
|---|---|---|---|
| W1 | T01 | 装 Android Studio，跑通 My Calendar | 项目结构、模拟器 |
| W2 | T02 → **A02** | 两个页面的 BMI 计算器 → 加年龄、性别、儿童表 | 布局、控件、Intent、Bundle、Toast |
| W3–W7 | T03 / T04 → **A03** | 中英文、菜单、横屏、MVP/MVVM/MVI | 资源限定符、Menu、AlertDialog、架构、LiveData |
| W9 | T09 → **A04** | 报告页加入 AI 健康建议 | 线程、Handler、HttpURLConnection、JSON |
| W10 | Storage → **A05** | 记住输入 + 每天保存 BMI + 趋势页 | SharedPreferences、Room、Repository、Executor |

每一版都**在上一版基础上修改**：A03 用 A02 的代码，A04 用 A03 的 MVP 版，A05 用 A04。

---

## 第 0 步 · T01：开发环境 & 项目结构

T01 做的不是 BMI，而是一个 **"My Calendar"** 小程序，目的是认识 Android Studio 和项目结构。BMI 是在 T02 开始写的。

**新建项目的设置**：Empty Activity，Language 选 Java，Minimum SDK 选 API 21。会自动生成 `MainActivity` 和 `activity_main.xml`。

**项目里每个部分是干什么的**

```
app/
├── manifests/
│   └── AndroidManifest.xml      ← App 的"登记表"：有哪些页面、图标、名字、权限
├── java/com/example/xxx/
│   └── MainActivity.java        ← 页面的逻辑（Java 代码）
├── res/                         ← 所有"不是代码"的资源
│   ├── layout/activity_main.xml ← 页面长什么样（XML）
│   ├── drawable/                ← 图片
│   ├── mipmap/                  ← App 图标
│   └── values/strings.xml       ← 文字、颜色、尺寸等常量
└── Gradle Scripts
    ├── build.gradle (Module)    ← SDK 版本、依赖库
    └── local.properties         ← 本机 SDK 路径（不要分享）
```

**最小的 Activity**：每个页面 = 一个 Java 类 + 一个布局 XML，用 `setContentView` 连起来。

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);   // 把 activity_main.xml 显示出来
    }
}
```

`R` 是 Android 自动生成的类：`res` 里每个资源都会对应一个 `R.xxx.名字` 编号，Java 通过它找到资源。

---

## 第 1 步 · T02：BMI 基础版（两个页面）

**目标**：输入身高、体重 → 点按钮 → 跳到报告页显示 BMI、图片和建议。
**结构**：两个 Activity，用 **显式 Intent** 连接。

```
MainActivity (activity_main.xml)  ──Intent + Bundle──►  ReportActivity (activity_report.xml)
   输入身高、体重、按钮                                   计算 BMI，显示图片 + 结果 + 建议
```

**课件里的编写顺序（考试时也按这个顺序）**

| 顺序 | 做什么 | 文件 |
|---|---|---|
| 1 | 新建项目 BMI，包名 `com.example.bmi` | — |
| 2 | 放入图片 `bot_fat.png`、`bot_fit.png`、`bot_thin.png`、`icon_128.png` | `res/drawable/` |
| 3 | 写所有文字常量 | `res/values/strings.xml` |
| 4 | 画输入页：ImageView + TextView 标签 + EditText + Button（ConstraintLayout） | `res/layout/activity_main.xml` |
| 5 | 写输入页逻辑：findViewById、按钮点击、取值、Intent 跳转 | `MainActivity.java` |
| 6 | 新建报告页：右键包名 → New → Activity → Empty Activity（或手动建类 + 布局） | `ReportActivity.java`、`activity_report.xml`（LinearLayout） |
| 7 | 注册报告页、改 App 图标 | `AndroidManifest.xml` |
| 8 | 运行 | — |
| 9 | **数据校验**：空输入会闪退，加判空 + Toast | `MainActivity.java` |

**strings.xml（节选，你的 A02 版）**

```xml
<string name="bmi_h">Height (cm)</string>
<string name="bmi_w">weight (kg)</string>
<string name="bmi_btn">See BMI Report Now</string>
<string name="bmi_result">Your BMI value is</string>
<string name="bmi_warning">Height/Weight/Gender/Age can not be empty.</string>
<string name="advice_light">You need more calories!!</string>
<string name="advice_average">You look perfect!!</string>
<string name="advice_heavy">You should be on diet!!</string>
```

> 下面 T02 的代码是按课件整理的简化示意（只有身高、体重两个输入；阈值 20 / 25 来自 T02 课件），A02 起都是你自己的真实代码。

**MainActivity 的三件事**：① 找到控件 ② 监听按钮 ③ 打包数据跳转

```java
vHeight = (EditText) findViewById(R.id.heightET);        // ① 找到控件
submit  = (Button)  findViewById(R.id.reportBtn);

submit.setOnClickListener(new View.OnClickListener() {   // ② 监听按钮
    @Override
    public void onClick(View v) {
        String height = vHeight.getText().toString();
        if (height.equals("")) {                          // 第 9 步：数据校验
            Toast.makeText(MainActivity.this, R.string.bmi_warning, Toast.LENGTH_LONG).show();
        } else {
            Intent intent = new Intent(getApplicationContext(), ReportActivity.class);
            Bundle bundle = new Bundle();                 // ③ 打包数据
            bundle.putString("height", height);
            intent.putExtras(bundle);
            startActivity(intent);                        //   跳转
        }
    }
});
```

**ReportActivity 的三件事**：① 取数据 ② 计算 ③ 显示

```java
Bundle bundle = getIntent().getExtras();                               // ① 取数据
double height = Double.parseDouble(bundle.getString("height")) / 100;  // cm → m
double weight = Double.parseDouble(bundle.getString("weight"));
double bmi = weight / (height * height);                               // ② 计算

TextView result = findViewById(R.id.report_result);                    // ③ 显示
result.setText(getString(R.string.bmi_result) + " " + new DecimalFormat("0.00").format(bmi));
ImageView image = findViewById(R.id.report_image);
TextView advice = findViewById(R.id.report_advice);
if (bmi > 25)      { image.setImageResource(R.drawable.bot_fat);  advice.setText(R.string.advice_heavy); }
else if (bmi < 20) { image.setImageResource(R.drawable.bot_thin); advice.setText(R.string.advice_light); }
else               { image.setImageResource(R.drawable.bot_fit);  advice.setText(R.string.advice_average); }
```

**AndroidManifest.xml**：新页面必须登记，否则跳转时闪退。

```xml
<application android:icon="@drawable/icon_128" ...>
    <activity android:name=".MainActivity" android:exported="true">
        <intent-filter>                       <!-- 这一段表示"启动 App 时打开它" -->
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
    <activity android:name=".ReportActivity" />
</application>
```

> T02 课件最后还演示了 **User Preference（SharedPreferences）** 记住身高体重 —— 这就是后来 A05 的第一项要求。

---

## 第 2 步 · A02：加年龄 / 性别 + 成人、儿童两套标准

**作业要求**：加年龄、性别输入；成人用成人标准，≤18 岁用儿童表；严重偏瘦 / 超重要有醒目的警告样式。

**改动一览**

| 文件 | 改了哪里 | 做什么 |
|---|---|---|
| `activity_main.xml` | 新增 2 组 TextView + EditText：`genderET`、`ageET` | 多两个输入框 |
| `strings.xml` | 新增 `bmi_g`、`bmi_a`；`bmi_warning` 改成四项不能为空 | 标签文字 |
| `MainActivity.java` | `onClick` 里多取两个值、判空加两项、Bundle 多放两个 key | 传 4 个数据 |
| `ReportActivity.java` | 新增 `boysTable`、`girlsTable` 二维数组；`onCreate` 改成三段判断 | 核心逻辑 |

**MainActivity 的变化**（只看 onClick 里面）

```java
String age    = vAge.getText().toString();      // 新增
String gender = vGender.getText().toString();   // 新增（1 = 男，0 = 女）
if (height.equals("") || weight.equals("") || gender.equals("") || age.equals("")) { ... }
bundle.putString("age", age);                   // 新增
bundle.putString("gender", gender);             // 新增
```

**ReportActivity 的结构**

```java
// 1) 两张儿童标准表：一行对应一个年龄（6~18 岁），五列是四个分界值
private final double[][] boysTable  = { {12.8, 13.1, 18.8, 23.0, 23.1},   // 6 岁
                                        ...                                // 7~17 岁
                                        {16.1, 16.6, 27.4, 32.4, 32.5} };  // 18 岁
private final double[][] girlsTable = { ... };

// 2) onCreate 里按年龄分三段
if (age > 18) {
    // 成人：>=23 偏胖，<18.5 偏瘦，其余正常 → 换图片 + 建议
} else if (age >= 6 && age <= 18) {
    int tableIndex = (int) age - 6;                         // 6 岁 → 第 0 行
    double[] limit = isMale ? boysTable[tableIndex] : girlsTable[tableIndex];
    if (bmi <= limit[0]) {                                  // 严重偏瘦
        result.setBackgroundColor(0xFFFF0000);              // 红底
        result.setTextColor(0xFFFFFFFF);                    // 白字
        Toast.makeText(this, "警告：严重偏瘦！", Toast.LENGTH_LONG).show();
    } else if (bmi <= limit[1]) { /* 偏瘦 */ }
    else if (bmi <= limit[2])   { result.setTextColor(0xFF008000); /* 正常：绿字 */ }
    else if (bmi <  limit[4])   { /* 超重 */ }
    else                        { /* 严重超重：红底白字 + Toast */ }
} else {
    // < 6 岁：不支持
}
```

**学到的点**：二维数组查表、`setBackgroundColor` / `setTextColor` 改样式、颜色写法 `0xAARRGGBB`。
⚠️ 这一版有些文字（"严重偏瘦""警告"）直接写在 Java 里 —— A04 才把它们搬进 strings.xml。

---

## 第 3 步 · A03：多语言 + 菜单 + 横屏 + 三种架构

**作业要求**：① 中英文 ② Options Menu + Context Menu ③ 横屏 ④ 同一个 App 做 MVP / MVVM / MVI 三个版本。
**对应课件**：T03（布局、控件、AlertDialog）、T04（多语言、多屏幕、菜单）、L04（架构）。

### 3.1 多语言

| 文件 | 改动 |
|---|---|
| `res/values-zh/strings.xml` | **新建**：复制一份 `values/strings.xml`，**name 不变**，内容翻译成中文 |
| `res/values/strings.xml` | 加上新功能需要的字符串（about、menu 等） |

系统语言是中文时自动用 `values-zh`，否则用 `values`。**前提：代码和布局里都引用 `@string/...` / `R.string...`，不能写死文字。**

### 3.2 横屏

| 文件 | 改动 |
|---|---|
| `res/layout-land/activity_main.xml` | **新建**：横屏时的输入页（左边图片、右边输入框 + 按钮） |
| `res/layout-land/activity_report.xml` | **新建**：横屏时的报告页（左图右文字） |

横屏时系统自动用 `layout-land` 里的同名文件。**控件 id 必须和竖屏版一样**，Java 代码不用改。

### 3.3 About 按钮 + 对话框

`activity_main.xml` 加一个 `aboutBtn`；点击后弹出 AlertDialog：

```java
new AlertDialog.Builder(this)
        .setTitle(R.string.about_button)
        .setMessage(R.string.about_msg)
        .setPositiveButton("OK", null)
        .show();
```

### 3.4 Options Menu（右上角）

| 文件 | 改动 |
|---|---|
| `res/menu/menu_options.xml` | **新建**：三项 `menu_about`（ifRoom 显示在标题栏）、`menu_wiki`、`menu_exit`（收在三个点里） |
| `MainActivity.java` | **新增两个方法** `onCreateOptionsMenu`、`onOptionsItemSelected` |

```java
@Override
public boolean onCreateOptionsMenu(Menu menu) {
    getMenuInflater().inflate(R.menu.menu_options, menu);    // 加载菜单
    return true;
}
@Override
public boolean onOptionsItemSelected(@NonNull MenuItem item) {
    int id = item.getItemId();
    if (id == R.id.menu_about)      { showAboutDialog(); return true; }
    else if (id == R.id.menu_wiki)  { openWikiBrowser(); return true; }   // 隐式 Intent 打开网页
    else if (id == R.id.menu_exit)  { finish();          return true; }
    return super.onOptionsItemSelected(item);
}
```

### 3.5 Context Menu（长按图片）

| 文件 | 改动 |
|---|---|
| `res/menu/menu_context.xml` | **新建**：`context_about`、`context_wiki` |
| `MainActivity.java` | `onCreate` 里 `registerForContextMenu(bmiIcon)`；新增 `onCreateContextMenu`、`onContextItemSelected` |

```java
private void openWikiBrowser() {     // 隐式 Intent：交给系统浏览器
    startActivity(new Intent(Intent.ACTION_VIEW, Uri.parse("https://en.wikipedia.org/wiki/Body_mass_index")));
}
```

### 3.6 三种架构：只改 MainActivity 和"逻辑类"，ReportActivity 不变

A02 的问题：判空、跳转等逻辑全写在 Activity 里（"God Activity"）。三种架构都把**判断逻辑**拿出去。

**MVP**（`BMIMVP/`）

| 文件 | 内容 |
|---|---|
| `BmiContract.java`（新） | 两个接口：`View`（showError / navigateToReport / showAboutDialog）、`Presenter`（handleSubmit / handleAboutClick） |
| `BmiPresenter.java`（新） | 判空写在这里，然后**主动调用** `view.showError()` 或 `view.navigateToReport()` |
| `MainActivity.java`（改） | `implements BmiContract.View`；按钮点击只调用 `presenter.handleSubmit(...)`；实现接口里的显示方法 |

```java
// BmiPresenter
public void handleSubmit(String h, String w, String a, String g) {
    if (h.isEmpty() || w.isEmpty() || a.isEmpty() || g.isEmpty()) view.showError(R.string.bmi_warning);
    else view.navigateToReport(h, w, a, g);
}
// MainActivity.onCreate
presenter = new BmiPresenter(this);
submit.setOnClickListener(v -> presenter.handleSubmit(vHeight.getText().toString(), ...));
```

**MVVM**（`BMIMVVM/`）

| 文件 | 内容 |
|---|---|
| `BmiViewModel.java`（新） | `MutableLiveData<UiState>`；`calculate()` 判空后 `uiState.setValue(...)`（ERROR 或 NAVIGATE） |
| `MainActivity.java`（改） | `new ViewModelProvider(this).get(BmiViewModel.class)`；`observe` 状态 → 弹 Toast 或跳转 |

```java
viewModel.getUiState().observe(this, state -> {
    if (state.action == BmiViewModel.Action.ERROR) { Toast... }
    else if (state.action == BmiViewModel.Action.NAVIGATE) { startActivity(...); }
});
submit.setOnClickListener(v -> viewModel.calculate(h, w, a, g));
```

区别：MVP 是 Presenter **命令** View；MVVM 是 View **观察** ViewModel，ViewModel 不知道 View 的存在。

**MVI**（`BMIMVI/`）

| 文件 | 内容 |
|---|---|
| `BmiIntent.java`（新） | 用户操作：`Calculate(h, w, a, g)` |
| `BmiState.java`（新） | 不可变状态：`errorMsg`、`result` |
| `BmiViewModel.java`（新） | `processIntent(Calculate)` → 产生新的 `BmiState`；`clearState()` 处理完清空 |
| `MainActivity.java`（改） | 点击 → `processIntent(new BmiIntent.Calculate(...))`；观察 state → 渲染 → `clearState()` |

数据只往一个方向走：**用户操作 → Intent → ViewModel → 新 State → View 渲染**。

> 你的 BMIMVI 文件夹里还留着从 MVP 复制来的 `BmiPresenter.java` / `BmiContract.java`（没被使用），以及空文件夹 `layout/layout_2`、`values-land`，不影响运行。

**学到的点**：资源限定符（`-zh`、`-land`）、Menu、AlertDialog、隐式 Intent、Lambda `v -> ...`、接口、LiveData、观察者模式。

---

## 第 4 步 · A04：调用 LLM 获取健康建议

**作业要求**：把 BMI、性别、年龄发给 LLM，报告页显示 AI 建议；中文模式下 AI 用中文回答；选一种架构（用的是 **MVP**）。
**对应课件**：L09（线程）、T09（HttpURLConnection + JSON）。
**基础**：A03 的 BMIMVP。**MainActivity / BmiPresenter / BmiContract 不变**，改动都在报告页。

**改动一览（按编写顺序）**

| 顺序 | 文件 | 改了哪里 | 为什么 |
|---|---|---|---|
| 1 | `AndroidManifest.xml` | 加 `<uses-permission android:name="android.permission.INTERNET" />` | 没有它不能上网 |
| 2 | `local.properties` | 加 `LONGCAT_API_KEY=...`、`LONGCAT_MODEL=...` | Key 不写进代码 |
| 3 | `app/build.gradle` | 读 local.properties → `buildConfigField` 生成 `BuildConfig.LONGCAT_API_KEY`；`buildFeatures { buildConfig true }` | Java 里用 `BuildConfig.xxx` 读取 |
| 4 | `LlmService.java`（新） | 网络请求类（Model 层） | 见下 |
| 5 | `ReportContract.java`（新） | Report 页的 View / Presenter 接口 | MVP |
| 6 | `ReportPresenter.java`（新） | 按语言拼提示词 → 调 LlmService → 回调 View | MVP |
| 7 | `ReportActivity.java`（改） | `implements ReportContract.View`；硬编码中文改成 `getString(R.string.cat_...)`；末尾调用 presenter | 显示 AI 结果 + 多语言 |
| 8 | `activity_report.xml`（竖、横都改） | 外面包 `ScrollView`；加 "AI 健康建议" 标题、`ProgressBar`、`ai_advice` TextView | AI 回复很长 |
| 9 | `strings.xml`（中、英都改） | 加 `cat_*`（BMI 等级）、`warn_*`、`ai_title`、`ai_loading`、`ai_error` | 多语言 |

**LlmService：线程 + 网络 + JSON + 回主线程**

```java
public void chat(String systemPrompt, String userPrompt, Callback callback) {
    new Thread(() -> {                                    // ① 网络不能在主线程
        // ② 用 JSONObject 拼请求体 {"model":..., "messages":[{role,content},...]}
        // ③ HttpURLConnection：POST，Header 带 Authorization: Bearer <key>，写入请求体
        // ④ 读响应，用 JSONObject 取 choices[0].message.content
        mainHandler.post(() -> callback.onSuccess(reply)); // ⑤ 回主线程（才能改 UI）
    }).start();
}
```

**ReportPresenter：语言决定提示词**

```java
boolean chinese = language.startsWith("zh");     // language 来自 Activity：
                                                 // getResources().getConfiguration().locale.getLanguage()
systemPrompt = chinese ? "你是一位……请务必只使用简体中文回答……" : "You are ... Always reply in English ...";
view.showAiLoading();
llmService.chat(systemPrompt, userPrompt, new LlmService.Callback() {
    public void onSuccess(String reply) { if (view != null) view.showAiAdvice(reply); }
    public void onError(String msg)     { if (view != null) view.showAiError(msg); }
});
```

`detachView()`：Activity 销毁时把 `view` 设为 null，防止网络回来后更新已经不存在的页面而闪退。

**数据流**

```
ReportActivity.onCreate ─► presenter.requestHealthAdvice(bmi, age, isMale, category, language)
                              │
                              ├─► view.showAiLoading()          （显示进度条）
                              └─► LlmService.chat()  ── 后台线程 ──► LLM 服务器
                                                                        │
          view.showAiAdvice(reply) ◄── Handler 回主线程 ◄── 解析 JSON ◄──┘
```

**学到的点**：INTERNET 权限、主线程 / 后台线程、Handler、HttpURLConnection、JSON 构造与解析、BuildConfig、回调接口。

---

## 第 5 步 · A05：SharedPreferences + Room + 趋势图

**作业要求**：① 用 SharedPreferences 记住身高 / 年龄 / 性别并自动填入 ② 用 SQLite 保存每天的 BMI（同一天保留最新）③ 新页面用折线图显示趋势。
**对应课件**：L10 Storage（SharedPreferences、Room、Repository）。
**基础**：A04。报告页（AI 部分）不变。

### 5.1 SharedPreferences：记住输入

| 文件 | 改动 |
|---|---|
| `UserPrefs.java`（新） | 封装 `getSharedPreferences("BMI", MODE_PRIVATE)`；`save(h, a, g)`；`getHeight()` 等；首次使用预置 170 / 20 / 1 |
| `BmiContract.java`（改） | View 加 `fillSavedInput()`、`navigateToTrend()`；Presenter 加 `loadSavedInput()`、`handleTrendClick()` |
| `BmiPresenter.java`（改） | 构造函数多两个参数（prefs、repository）；提交时 `prefs.save(...)` |
| `MainActivity.java`（改） | `onCreate` 末尾 `if (savedInstanceState == null) presenter.loadSavedInput();`；实现 `fillSavedInput` 填 EditText |

```java
// UserPrefs.save
SharedPreferences.Editor editor = prefs.edit();
editor.putString("height", height);
editor.putString("age", age);
editor.putString("gender", gender);
editor.apply();
```

为什么判断 `savedInstanceState == null`：旋转屏幕时 Activity 重建，EditText 会自己恢复正在输入的内容，不应该再用旧值覆盖。

### 5.2 Room：每天保存一条 BMI

| 顺序 | 文件 | 内容 |
|---|---|---|
| 1 | `app/build.gradle` | 加 `room-runtime` + `annotationProcessor room-compiler`（2.4.3），Sync |
| 2 | `BmiRecord.java`（新） | `@Entity(tableName = "bmi_records")`；**日期 `record_date` 做主键**（一天只能有一条） |
| 3 | `BmiRecordDao.java`（新） | `@Insert(onConflict = REPLACE)` → 同一天再算就覆盖 = "保留最新"；`@Query` 按日期查询 |
| 4 | `BmiDatabase.java`（新） | `@Database` + 单例 `getInstance()`；`Callback.onCreate` 首次建库时插入 5 条示例数据 |
| 5 | `BmiRepository.java`（新） | 单例；`ExecutorService` 后台读写（Room 禁止主线程）；`Handler` 把结果送回主线程 |
| 6 | `BmiPresenter.handleSubmit`（改） | 判空 → 保存 prefs → 算 BMI → `repository.saveToday(bmi, h, w)` → 跳转 |

```java
// BmiPresenter.handleSubmit（A05 版）
prefs.save(h, a, g);                              // 1. SharedPreferences
double m = heightCm / 100.0;
double bmi = weightKg / (m * m);
repository.saveToday(bmi, heightCm, weightKg);    // 2. Room（后台线程）
view.navigateToReport(h, w, a, g);                // 3. 跳转
```

"同一天保留最新一条"的实现 = **日期做主键 + REPLACE 策略**，不需要自己先查再删。

### 5.3 趋势页（新页面，同样用 MVP）

| 文件 | 内容 |
|---|---|
| `TrendContract.java`（新） | View：`showTrend(records, start, end)`、`showEmpty(...)`；Presenter：`loadTrend()`、`detachView()` |
| `TrendPresenter.java`（新） | 算出"今天往前 30 天"的日期范围 → `repository.getRecordsSince(...)` → 回调 View |
| `TrendActivity.java`（新） | `onResume` 里 `loadTrend()`（每次回来都刷新）；显示统计和记录列表；左上角返回箭头 |
| `BmiLineChartView.java`（新） | 自定义 View，`onDraw` 里用 `drawLine` / `drawCircle` / `drawText` 画折线（Graphics 课件内容，**考试不考**） |
| `activity_trend.xml`（新） | ScrollView：日期范围 + 折线图 + 统计 + 历史记录 |
| `AndroidManifest.xml`（改） | 注册 `TrendActivity`，`parentActivityName=".MainActivity"` |
| `activity_main.xml`（竖、横都改） | 加 `trendBtn` 按钮 |
| `menu_options.xml`（改） | 加 `menu_trend` 菜单项 |
| `strings.xml`（中、英都改） | 加 `trend_*`、`input_invalid` |

**数据流**

```
提交 ─► BmiPresenter ─► UserPrefs.save()            ─► shared_prefs/BMI.xml
                    └─► BmiRepository.saveToday()   ─► (后台线程) Dao.insertOrReplace ─► bmi_database

TrendActivity.onResume ─► TrendPresenter.loadTrend()
     ─► BmiRepository.getRecordsSince() ─(后台线程)─► Dao 查询 ─(Handler)─► view.showTrend(list)
```

**学到的点**：SharedPreferences、Room 四件套（Entity / DAO / Database / Repository）、单例模式、ExecutorService、`onResume` 刷新、新页面注册与返回。

---

## 文件演进总表

✚ = 新建　✎ = 修改　· = 不变　— = 不存在

| 文件 | T02 | A02 | A03(MVP) | A04 | A05 |
|---|---|---|---|---|---|
| `AndroidManifest.xml` | ✚ 两个 Activity | · | · | ✎ INTERNET | ✎ TrendActivity |
| `app/build.gradle` | ✚ | · | · | ✎ BuildConfig | ✎ Room |
| `MainActivity.java` | ✚ | ✎ 4 个输入 | ✎ MVP + 菜单 | · | ✎ 自动填入 + 趋势按钮 |
| `ReportActivity.java` | ✚ | ✎ 儿童表 | · | ✎ AI + 去硬编码 | · |
| `BmiContract` / `BmiPresenter` | — | — | ✚ | · | ✎ prefs + 数据库 |
| `ReportContract` / `ReportPresenter` / `LlmService` | — | — | — | ✚ | · |
| `UserPrefs` | — | — | — | — | ✚ |
| `BmiRecord` / `BmiRecordDao` / `BmiDatabase` / `BmiRepository` | — | — | — | — | ✚ |
| `Trend*` / `BmiLineChartView` | — | — | — | — | ✚ |
| `layout/activity_main.xml` | ✚ | ✎ +2 输入框 | ✎ +About | · | ✎ +趋势按钮 |
| `layout/activity_report.xml` | ✚ | · | · | ✎ AI 区域 | · |
| `layout-land/*` | — | — | ✚ | ✎ report | ✎ main |
| `layout/activity_trend.xml` | — | — | — | — | ✚ |
| `menu/menu_options.xml`、`menu_context.xml` | — | — | ✚ | · | ✎ +趋势 |
| `values/strings.xml` | ✚ | ✎ | ✎ | ✎ | ✎ |
| `values-zh/strings.xml` | — | — | ✚ | ✎ | ✎ |

---

## 考试时从零写一个类似 App 的顺序

把上面的过程浓缩成固定套路（完整代码模板见 README 笔记）：

1. **建项目**（Empty Views Activity，Java）→ 先运行一次空项目确认模拟器正常
2. **资源**：图片放 `drawable`，所有文字写进 `values/strings.xml`
3. **第一个页面**：布局 XML → Activity 里 findViewById → 按钮点击 → 判空 → Toast
4. **第二个页面**：新建 Activity + 布局 → **Manifest 注册** → Intent 传值 → 取值显示
5. **核心功能**（按题目要求选）：
   - 要存设置 / 上次输入 → SharedPreferences
   - 要存多条记录 → Room（Entity → DAO → Database → 后台线程）
   - 要显示列表 → RecyclerView（item 布局 → Adapter → setLayoutManager / setAdapter）
   - 要拿网络数据 → INTERNET 权限 → 后台线程 GET → JSON 解析 → 回主线程显示
   - 要一个页面里分区域 / 切换 → Fragment
6. **加分项**：中文 `values-zh`、横屏 `layout-land`、菜单、About 对话框
7. **架构**：题目要求才拆 MVP / MVVM；没要求时先保证功能能跑
8. **收尾**：每加一个功能就运行一次；最后截图、Build APK、打包
