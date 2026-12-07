# World · Execute Me

一个 Java 小彩蛋项目：`World.execute(me)` 会调用系统默认浏览器打开一个网页（目前是一首 Bilibili 上的歌）。

灵感来自 Mili 的《world.execute(me);》。

## 功能

- [`Kill.me()`](./src/com/Kill.java) 返回要打开的 URL。
- [`World.execute(String url)`](./src/com/World.java) 用系统默认浏览器打开该 URL，并带跨平台回退：
  - 优先使用 `java.awt.Desktop#browse`
  - 失败时按平台调用 `rundll32`（Windows）、`open`（macOS）或 `xdg-open`（Linux）
- [`Main`](./src/com/Main.java) 把两者串起来：`World.execute(Kill.me())`。

## 环境要求

- JDK 21（见 [.vscode/settings.json](./.vscode/settings.json)）
- 桌面环境与默认浏览器（无图形界面的服务器上无法打开浏览器）

## 项目结构

```
World
├─ src/com
│  ├─ Main.java    # 入口：World.execute(Kill.me())
│  ├─ Kill.java    # 提供目标 URL，另含打印 URL 的 main
│  └─ World.java   # 打开浏览器，另含打开 example.com 的 main
├─ lib             # 第三方依赖（当前为空）
├─ bin             # 编译输出
└─ .vscode         # VS Code / Java 插件配置
```

## 运行

### VS Code

用 Java 扩展打开 [`Main.java`](./src/com/Main.java)，点击 `main` 上方的 **Run** 即可。

### 命令行

在项目根目录执行：

```powershell
javac -encoding UTF-8 -d bin src\com\*.java
java -cp bin com.Main
```

`World` 也可以单独运行（会打开 `https://www.example.com`）：

```powershell
java -cp bin com.World
```

> `Kill` 的 `main` 是 `protected`，仅用于包内调试，不能作为 JVM 入口直接运行。

## 说明

- 项目无第三方依赖，`lib` 目录为空。
- `Desktop` 不可用时（例如无桌面环境）会走系统命令回退；两者都失败时抛出 `RuntimeException`。
