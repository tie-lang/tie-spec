# tie-spec

**tie 语言语法规范**（版本 2026.2）的正文源与排版产物。

正文是 tdoc 文档源，用 tie 自己写的文档工具链 [tofflib](https://github.com/tie-lang/tofflib)
渲染为 PDF：格式、字体嵌入、xref 偏移与字形轮廓都在构建里自检。规范即自举产物。

## 定位

这份文档是**参考手册**，不是文法定义。语法本体是编译器前端
（[tie](https://github.com/tie-lang/tie) 的 `lib/front`：记号表、保留字表与解析形态），
冲突时以本体为准。文档与本体的一致性由 tie 仓的门禁核对，方式见下。

## 产物

| 文件 | 说明 |
| --- | --- |
| `tie-20262.pdf` | 版本化产物（2026.2），入库 |
| `tie.pdf` | 同一份内容的「最新」别名，入库 |
| `source/20262/tie-20262.tdoc` | 正文唯一源 |

## 构建

需要 [tie](https://github.com/tie-lang/tie) 仓提供引导编译器（`tiec`）与运行时静态库。

```sh
# 在 tie-spec 仓库根执行
<tsh> -f source/20262/make.tsh.tie <tiec路径>
```

脚本编译 `source/20262/build.tie`、生成 PDF、把 `tie.pdf` 同步为最新别名，并按自检结论
设置退出码。手工两步与自检细节见 [`source/20262/README.md`](source/20262/README.md)。

## 一致性核对

在 **tie 仓根**执行：

```sh
<tsh> -f tools/spec-gate/gate.tsh.tie
```

两层：**指纹**（前端两张数据表的 SHA-256 与 §15.9 钉住的值比对）与**语料**
（`source/20262/corpus/*.tie`，每条按文件头的 `//@expect` 断言编译/运行结果）。

## 范围

17 章：词法与记号、类型系统、运算符与表达式、语句、函数、数据结构、接口、错误处理、
模块与导入、并发、不安全机制、宏与元编程、所有权与移动、界面元素块与图语法、
工具链与语言服务、速查表、生态协议与格式（td / zd / tink / tsha1）。

语法仍在演进，本标准随实现修订；版本号写进文件名，历史产物按版本归档。

## 许可

Tie Public License v2.3，见 `LICENSE`。
