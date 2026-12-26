# Tess.Zip 示例项目

基于 Tess.Zip L2 插件（`plugin::tess_zip`）的独立示例项目，拥有独立的 `tess.toml` 清单与单入口源码 `src/main.tess`（子命令切换案例）：

| 子命令 | 说明 |
| --- | --- |
| `info` | 打印包元数据（包名 / 版本 / 平台） |
| `list <archive.zip>` | 打印条目清单 JSON 数组 |
| `pack <dir> <archive.zip> [store]` | 递归压缩目录为归档（默认 DEFLATE；末尾传 `store` 则仅存储） |
| `unpack <archive.zip> <dir>` | 解压整个归档到目录 |
| `add <archive.zip> <entry> <file>` | 向归档追加文件条目 |
| `extract <archive.zip> <entry> <dest>` | 解压单个条目到文件 |
| `read <archive.zip> <entry> <dest>` | 经缓冲区句柄读取条目并写出文件 |
| `deflate <file> <out>` | 原始 DEFLATE 压缩文件 |
| `inflate <file> <out>` | 原始 INFLATE 解压文件 |
| `crc32 <text>` | 打印文本的 CRC-32 |
| `demo` | 依次运行全部自检 |

## 项目结构

```text
examples/
  tess.toml                 独立项目清单（[package]/[build]/[plugins.tess_zip]）
  build.ps1                 构建脚本：校验清单引用的 .tlb 后编译为独立可执行文件
  src/main.tess             单入口示例宿主（子命令切换）
  README.md                 本说明
  libs/tess.zip.0.1.1.tlb   插件专用库（按宿主平台构建；不纳入 Git，需先生成）
  dist/                     构建产物目录（不纳入 Git）
```

## 准备 `.tlb`

`tess.toml` 中 `[plugins.tess_zip]` 引用 `libs/tess.zip.0.1.1.tlb`（tessc 要求 `tlb` 路径相对清单目录且不得含 `..`）。
在仓库根目录执行打包脚本，将产物直接输出到 `examples/libs`：

```powershell
# Windows 宿主（win-x64 目标）
powershell -File build.ps1 -OutputDir examples/libs

# POSIX 目标（需在 Linux x86-64 宿主上执行与运行）
pwsh -File build.ps1 -Platform posix -OutputDir examples/libs
```

> 也可以直接把仓库根目录 `dist/tess.zip.0.1.1.tlb` 复制到 `examples/libs/`（须与宿主平台一致）。

## 构建可执行文件

```powershell
# 默认输出到 examples/dist/tess_zip_examples.exe（非 Windows 宿主无 .exe 后缀）
powershell -File examples/build.ps1

# 自定义输出目录（相对 examples/ 或绝对路径）
powershell -File examples/build.ps1 -OutputDir dist
```

失败即报错：`tessc` 缺失、清单/源码/`.tlb` 缺失、构建非零退出或未产出可执行文件均直接退出。

## 运行示例

在 `examples` 目录下执行（`tessc` 自动读取同目录 `tess.toml`）：

```bash
tessc run src/main.tess -- info
tessc run src/main.tess -- list path/to/archive.zip
tessc run src/main.tess -- pack some_dir out.zip
tessc run src/main.tess -- pack some_dir out.zip store
tessc run src/main.tess -- unpack out.zip extracted_dir
tessc run src/main.tess -- add out.zip docs/note.txt local_file.txt
tessc run src/main.tess -- extract out.zip docs/note.txt restored.txt
tessc run src/main.tess -- read out.zip docs/note.txt copy.txt
tessc run src/main.tess -- deflate input.bin input.deflate
tessc run src/main.tess -- inflate input.deflate restored.bin
tessc run src/main.tess -- crc32 123456789
tessc run src/main.tess -- demo
```

`demo` 在相对 `output/zip_examples_demo/`（不纳入 Git）下创建自检目录与归档并在结束时删除临时根级归档；预期输出（`win-x64` 构建）：

```text
package : tess.zip 0.1.1
platform: win-x64
entries: 2
list: [{"name":"docs/hello.txt","method":0,"size":27,"compressed_size":27,"crc32":3940783841,"is_dir":false},{"name":"docs/repeat.txt","method":8,"size":680,"compressed_size":25,"crc32":1563359987,"is_dir":false}]
repeat method=8 size=680 compressed=25
extract: 2
pack: 2
unpack: 2
extract entry: 27
deflate: 660 -> 30
inflate: 30 -> 660
crc32: 3421780262
zip: ok
demo: ok
```

> `crc32 123456789` 子命令输出标准校验值 `3421780262`（`0xCBF43926`）。

## 静态检查与格式化

```bash
# 在 examples 目录下
tessc fmt --check src/main.tess
tessc check src/main.tess
```
