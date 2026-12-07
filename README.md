# World · Execute Me

[![Release](https://img.shields.io/github/v/release/Ac7ea/World.Exeucute-me-?label=release)](https://github.com/Ac7ea/World.Exeucute-me-/releases/latest)

一个 Java 小彩蛋项目：运行后会用系统默认浏览器打开 [B 站视频](https://www.bilibili.com/video/BV1g1DbYYEVr)《[Mili/熟肉] world.execute(me);》。

灵感来自 Mili 的同名歌曲《world.execute(me);》，把 me 交给 World.execute 来“执行自己”。

## 下载即用

不想编译？直接去 [Releases](https://github.com/Ac7ea/World.Exeucute-me-/releases/latest) 下载 World.jar，然后运行：

```powershell
java -jar World.jar
```

Jar 的入口已在 manifest 中指定为 com.Main，运行后会直接打开目标视频。

> Windows 上如果已把 .jar 关联到 Java，也可以直接双击运行。

## 功能与实现

- [`Kill.me()`](./src/com/Kill.java) 返回要打开的目标链接：
  `https://www.bilibili.com/video/BV1g1DbYYEVr`
- [`World.execute(String url)`](./src/com/World.java) 用系统默认浏览器打开链接，按顺序尝试：
  1. `java.awt.Desktop#browse`：优先使用
  2. 系统命令回退：Windows 用 rundll32，macOS 用 open，Linux 用 xdg-open
  3. `RuntimeException`：全部失败时抛出
- [`Main`](./src/com/Main.java) 是程序入口：

  ```java
  String me = Kill.me();
  World.execute(me);
  ```

## 环境要求

- JDK 或 JRE 21 及以上：运行 jar 只需要 JRE，开发源码使用 JDK 21（见 [.vscode/settings.json](./.vscode/settings.json)）
- 图形桌面与默认浏览器：无图形界面的服务器无法打开浏览器

## 从源码运行

```powershell
git clone https://github.com/Ac7ea/World.Exeucute-me-.git
cd World.Exeucute-me-
```

### VS Code

用 Java 扩展打开 [`Main.java`](./src/com/Main.java)，点击 main 上方的 **Run** 即可。

### 命令行

在项目根目录编译并运行：

```powershell
javac -encoding UTF-8 -d bin src\com\*.java
java -cp bin com.Main
```

运行成功后浏览器会自动打开目标视频。

World 也可以单独运行，会打开 https://www.example.com ：

```powershell
java -cp bin com.World
```

## 项目结构

```
World.Exeucute-me-
├─ src/com
│  ├─ Main.java    # 入口：World.execute(me)
│  ├─ Kill.java    # 提供目标 URL，另含打印 URL 的 main
│  └─ World.java   # 打开浏览器，另含打开 example.com 的 main
├─ lib             # 第三方依赖（当前为空）
├─ bin             # 编译输出
└─ .vscode         # VS Code / Java 插件配置
```

## 说明

- 项目无第三方依赖，lib 目录为空。
- 可作为程序入口的类：
  - [`com.Main`](./src/com/Main.java) 是主入口，运行后打开目标视频
  - [`com.World`](./src/com/World.java) 也有 main，打开 example.com
  - [`com.Kill`](./src/com/Kill.java) 的 main 是 protected，仅用于包内调试，不能直接作为 JVM 入口
- bin 下是编译产物，删除后按上面的命令重新生成即可。
- 想自己打包成 Jar：

  ```powershell
  javac -encoding UTF-8 -d bin src\com\*.java
  jar --create --file World.jar --main-class com.Main -C bin .
  ```
