## 安装插件
**方法一： 通过 VSCode 安装**
1. 打开 VSCode，在 `Extensions` 中输入 `OJ Assistant`。
2. 点击 `OJ Assistant` (发布者为 SparkleL)，点击 `Install`。

**方法二：通过 VS Markplace 安装**
1. 打开[这里](https://marketplace.visualstudio.com/items?itemName=SparkleL.oj-assistant)。
2. 点击 **Install**。
## 创建配置文件
OJ-Assistant 的原则是一个工作区对应一个 OJ 服务器。 在使用本插件之前，先创建一个目录来存放源代码和测试数据，然后使用 VSCode 打开它。

> Tip: 对于 Windows 用户，可以右键文件夹，然后选择 `通过 Code 打开`。

在目录下新建一个名为 `.ojassistconfig.json`，
然后按照下面这份 **示例** 来改：

```json
{
    "backend": "把这里修改为你的OJ名称",
    "credentials": {
        "username": "把这里修改为登录用户名",
        "password": "把这里修改为你的密码"
    },
    "pathParseRule": {
        "contestProblem": "c\\/(\\w+)\\/(\\w+)[\\.\\w]*\\.(\\w+)$",
        "normalProblem": "a\\/(\\w+)[\\.\\w]*\\.(\\w+)$"
    }
}
```

### backend

OJ名称，目前支持的 OJ 有：

* [fjutacm](http://www.fjutacm.com)
* [Codeforces](https://codeforces.com)

对于不同 OJ 的使用方法，请参考[这里](oj-describe)。

如果您有意向加入对其他OJ的支持，欢迎向我提交 Pull Request。

### pathParseRule

路径解析正则表达式。 `contestProblem` 和 `normalProblem`分别代表的是比赛题目和在问题集中题目的解析规则。

您可以在[这里](https://regex.godcheese.com/)测试您输入的正则表达式是否正确。 
> Tip: 别忘了转义 `\` 为 `\\` ！

示例中的规则可以匹配以下格式的文件路径：

```
对于比赛题目：
当你这样写的时候：
c\\/(\\w+)\\/(\\w+)[\\.\\w]*\\.(\\w+)$
-~~|------~~|------|~~~~~~~~~~|-------
2  |3       |4     |          |5
它会按照这样的路径识别：
file:///path/to/folder/c/1233/a.cpp
----------------------|-|----|-|---
1                     |2|3   |4|5
1: 工作区所在的路径
2: 文件夹前缀，这个文件夹存放所有比赛文件夹
3: 比赛ID文件夹，这个文件夹存放所有的题目源码。ID 通常可以在OJ网站上找到（比如说地址栏中）
4: 题目ID
5: 源码后缀名

对于问题集题目：
当你这样写的时候：
a\\/(\\w+)[\\.\\w]*\\.(\\w+)$
-~~|-----|~~~~~~~~~~~|------
2  |3    |           |4
它会按照这样的路径识别：
file:///path/to/folder/a/1233.cpp
----------------------|-|----|---
1                     |2|3   |4
1: 工作区所在的路径
2: 文件夹前缀，这个文件夹存放所有的题目源码。
3: 题目ID
4: 源码后缀名

这时，你的目录结构可以是这样：
├─a
│      2150.cpp
│      1266.cpp
│      1245.cpp
│      1314.cpp
│      1000.cpp
│      5404.cpp
│      3154.cpp // 题目ID
│      2454.cpp
│      2454.1223.cpp  // 这样也行
│      
└─c
    ├─900 // 比赛ID
    │      a.cpp // 问题编号
    │      e.cpp
    │      d.cpp
    │      b.cpp
    │      f.cpp
    │      c.cpp
    │      g.cpp
    │
    ├─901
    │      a.cpp
    │      e.cpp
    │      d.cpp
    │      b.cpp
    │      f.cpp
    │      c.cpp
    │      g.cpp
    │
    ├─903
    │      a.cpp
    │      e.cpp
    │      d.cpp
    │      b.cpp
    │      f.cpp
    │      c.cpp
    │      g.cpp
    │
    ├─904
    │      a.cpp
    │      e.cpp
    │      d.cpp
    │      b.cpp
    │      f.cpp
    │      c.cpp
    │      g.cpp
    │
    └─902
            a.cpp
            e.cpp
            d.cpp
            b.cpp
            f.cpp
            c.cpp
            g.cpp
```

#### 不是，你到底在说啥啊？

如果你完全不知道正则表达式是个啥，或者看了前面一大票文字感到有点难受，那么可以参考下面的做法：  

直 接 跳 过。

按照示例的那份配置，你只要知道在 `a` 文件夹下放平时做的题目， `c` 文件夹下放比赛的文件夹，里面放比赛题目就行。

保存这个文件，按下 <kbd>Ctrl</kbd> + <kbd>R</kbd> 或者 <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd> 执行 `Developer: Reload Window` 来重新载入 VSCode。  
然后试着提交一道  `A+B Problem` 来验证一下是否成功吧！

## 调试功能配置

插件提供命令 `ojassist.dataFile` 来返回当前打开题目的测试文件路径。搭配它来编写 VSCode 的调试配置来实现自动读入配置文件。

示例：

`.vscode/launch.json`:

```json
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "type": "java",
            "name": "java - Launch and Attach Current File",
            "request": "attach",
            "hostName": "localhost",
            "port": 5006,
            "preLaunchTask": "Java: active current file",
            "postDebugTask": "Java: javac clean up"
        },
        {
            "name": "g++ - Build and debug active file",
            "type": "cppdbg",
            "request": "launch",
            "program": "${fileDirname}/${fileBasenameNoExtension}",
            "args": ["-D", "-DDEBUG=true","-g", "${file}", "-o", "${fileDirname}/${fileBasenameNoExtension}", "<",  "${command:ojassist.dataFile}"],
            "stopAtEntry": false,
            "cwd": "${workspaceFolder}",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            "preLaunchTask": "C/C++: g++ build active file",
            "miDebuggerPath": "/usr/bin/gdb"
        }
    ]
}
```
其中，起到作用的一行是：
```json
            "args": ["-D", "-DDEBUG=true","-g", "${file}", "-o", "${fileDirname}/${fileBasenameNoExtension}", "<",  "${command:ojassist.dataFile}"],
```

`.vscode/tasks.json`:

```json
{
    "tasks": [
        {
            "type": "cppbuild",
            "label": "C/C++: g++ build active file",
            "command": "/usr/bin/g++",
            "args": [
                "-g",
                "${file}",
                "-o",
                "${fileDirname}/${fileBasenameNoExtension}"
            ],
            "options": {
                "cwd": "${workspaceFolder}"
            },
            "problemMatcher": [
                "$gcc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "detail": "Task generated by Debugger."
        },
        {
            "type": "shell",
            "label": "Java: Rename source file before compile",
            "command": "cp",
            "args": [
                "${file}",
                "Main.java"
            ],
            "options": {
                "cwd": "${fileDirname}"
            },
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "detail": "Compile the java file."
        },
        {
            "type": "shell",
            "label": "Java: javac clean up",
            "command": "rm",
            "args": [
                "Main.class",
                "Main.java"
            ],
            "options": {
                "cwd": "${fileDirname}"
            },
            "presentation": {
                "echo": false,
                "reveal": "silent",
                "clear": false
            },
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "detail": "Compile the java file."
        },
        {
            "type": "process",
            "label": "Java: javac build current file",
            "command": "/usr/bin/javac",
            "args": [
                "Main.java"
            ],
            "options": {
                "cwd": "${fileDirname}"
            },
            "group": {
                "kind": "build",
                "isDefault": true
            },
            "presentation": {
                "echo": false,
                "reveal": "silent",
                "clear": true
            },
            "dependsOn": [
                "Java: Rename source file before compile"
            ],
            "detail": "Compile the java file."
        },
        {
            "label": "Java: active current file",
            "type": "shell",
            "command": "java -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5006 Main < ${command:ojassist.dataFile}",
            "options": {
                "cwd": "${fileDirname}"
            },
            "isBackground": true,
            "dependsOn": [
                "Java: javac build current file"
            ],
            "presentation": {
                "echo": true,
                "reveal": "always",
                "clear": true,
            },
            "problemMatcher": [
                {
                    "pattern": [
                        {
                            "regexp": "\\b\\B",
                            "file": 1,
                            "location": 2,
                            "message": 3
                        }
                    ],
                    "background": {
                        "activeOnStart": true,
                        "beginsPattern": "^.*Listening for",
                        "endsPattern": "^.*transport dt_socket at address.*"
                    }
                }
            ]
        }
    ],
    "version": "2.0.0"
}
```
其中，起到作用的一行是：
```json
            "command": "java -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=5006 Main < ${command:ojassist.dataFile}",
```

>  Tip: 这份示例基于 Ubuntu 系统，支持 Java 和 G++。您可能需要修改其中 gdb, g++ 和 javac 的位置。
>
> Tip2: 如果您不需要 Java ，可以把与 Java有关的代码删掉。

接下来，对着源码按下 <kbd>F5</kbd> ，就可以在终端看见测试结果了。





