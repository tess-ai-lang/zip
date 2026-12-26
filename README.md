# Tess.Zip

Zip 压缩/解压库 for Tess language —— Tess L2 插件库（`tess_zip`），产出可由其它 Tess 项目引用的 `.tlb` 专用库。

## 能力清单

- **完整 ZIP 读写**：创建归档、追加文件/内存字节条目、递归打包目录、列出条目（JSON）、按名查询大小/压缩大小/压缩方法、读取条目内容（缓冲区句柄）、单条目解压与整归档解压。
- **纯 Tess DEFLATE 实现**（无第三方库依赖，自包含）：
  - 解压（INFLATE）支持 STORED（0）、固定 Huffman（1）、动态 Huffman（2）全部块类型；
  - 压缩（DEFLATE）使用 LZ77（哈希链）+ 固定 Huffman 块，不可压缩或 `level = 0` 时回退 STORED；
  - 产物为标准 ZIP，可被 zlib / Python `zipfile` / 7-Zip / unzip 等工具读取，也可读取它们生成的归档（含数据描述符与动态 Huffman）。
- **ZIP64**：读取兼容 ZIP64 扩展信息与 ZIP64 EOCD/定位器；写入在条目大小/偏移/数量超限时自动写入 ZIP64 结构。
- **CRC-32**（IEEE 802.3）校验与独立导出；解压时校验长度与 CRC。
- **路径安全**：解压/读取时拒绝绝对路径、盘符、`:`、NUL 与 `..` 路径段（`unsafe path` 错误）；忽略符号链接条目；解压覆盖同名已存在文件。
- **跨平台后端**：Windows（`kernel32.dll`）与 POSIX（`libc.so.6`）实现一致的公开签名（原生内存分配、单级建目录、目录枚举）。

## 设计边界与已知限制

- **压缩率**：编码器只生成固定 Huffman 块（BTYPE=01）+ LZ77，不生成动态 Huffman 块（解码支持动态）；压缩率略低于 zlib。`level` 0 为 STORED，1..9 调整哈希链搜索深度（8/24/96），非逐级独立算法。
- **性能与内存**：纯 Tess 逐字节实现；归档读写为内存操作（整文件读入/整归档构建后写出），超大文件受内存与速度限制。
- **不支持的格式**：加密 ZIP（ZipCrypto/AES）报 `encrypted entry`；压缩方法不是 0/8（BZIP2/LZMA/XZ 等）报 `unsupported method`；多卷/分卷 ZIP 报 `invalid archive`。
- **符号链接**：解压整归档时忽略符号链接条目；按名读取符号链接条目报 `unsafe path`。打包目录时 `std::fs::is_dir` 会跟随符号链接（存在链接环时请自行避免）。
- **元数据**：写入使用固定 DOS 时间戳 1980-01-01 00:00（保证确定性），不保留源文件时间、权限位与归档注释；目录遍历包含所有条目（含点文件，但排除 `.`/`..`）。
- **追加语义**：向已有归档追加条目时整文件重写（保留旧条目数据区与元数据，重建中央目录/EOCD）；重复条目名报 `invalid argument`（不覆盖）；归档注释不保留。
- **解压语义**：覆盖同名已存在文件；不设置文件权限位；空目录通过目录条目保留。
- **UTF-8 文件名**：非 ASCII 名称写入时设置通用标志位 `0x0800`；读取按 UTF-8 解码（非法字节序列替换为 U+FFFD）。
- **句柄**：缓冲区句柄为原生指针（`Int`），只能传入本库返回的句柄；关闭后句柄控制块保留以支持幂等关闭与 `closed` 错误判定（每次最多占用 64 字节原生内存），数据区在关闭时释放。
- **内存回收边界**：宿主与构建工具链建议使用 `tessc >= 0.6.16`（该版本修复了 String 的 `+`/`format` 表达式临时值与重赋值中间结果不回收问题）；长循环大对象仍应避免长期持有返回结果。

## 内存与字符串构建（0.1.1）

测试报告 `tailor-server/output/memory-leak-report.md` 指出 tessc 0.6.15 下 String 的 `+` 拼接与 `format(...)` 中间结果不回收且呈 O(n²) 增长（`[UInt8].push` 不泄漏）。tessc 0.6.16 已修复表达临时值与普通函数内 String 重赋值回收，但实测仍有保留边界：`Result<[UInt8]/结构体>` 返回值、按值传入 helper 的数组参数、`[String]` 数组元素，以及含提前返回函数内的 String 重赋值。本插件 0.1.1 完成插件侧低分配改造，公开导出 API 与返回语义保持不变：

- **字节缓冲构建**：`json_escape_bytes` 改为 `append_json_escaped_bytes` 直接向 `[UInt8]` 追加转义 UTF-8 字节；`entries_to_json` 使用 `[UInt8]` 缓冲 + `push_int_dec` + 字节级 JSON 转义，最后一次 `bytes_to_string`；`bytes_to_string` 按 32 码点 chunk 聚合后拼入结果串。
- **路径规范化**：`normalize_entry_name_into` 基于字节下标扫描并输出到调用方字节缓冲，消除 `[String]` 段数组与提前返回函数内的 String 重赋值；`normalize_entry_name` 仅做一次 `bytes_to_string`。
- **错误判定**：`is_error_kind` 改为字节前缀比较，不再每次拼接 `kind + ": "`。
- **借用参数**：纯逻辑/封装层热路径的 `[UInt8]`/`[Int]`/`String` 参数改为只读借用 `&[UInt8]`/`&[Int]`/`&String`，避免按值传给 helper 时被运行期保留。
- **DEFLATE 编码器**：`head`/`prev` 哈希表以借用传入 `find_match`；匹配结果与长度/距离编码改为打包 `Int`（消除每个 token 的 `[Int]` 临时数组）。
- **INFLATE 解码器**：新增 `inflate_into(data, limit, out)` 写入调用方缓冲；`build_huffman_into` 把 Huffman 表写入调用方结构；原 `inflate`/`build_huffman` 包装保留供纯逻辑调用。
- **归档与文件路径**：新增 `read_archive_directory_into`、`read_entry_data_into`、`read_entry_by_name_into`、`parse_directory_into`、`builder_from_bytes_into`、`read_file_into` 等输出参数版本，高层 API 不再经过 `Result<[UInt8]/ZipDirectory/ArchiveBuilder>` 返回值；`fileio::write_file_bytes` 以只读借用的数据为参数并在内部拷贝后写盘。
- **内存探针结果**（Windows x64，tessc 0.6.16，进程私有提交内存基线约 0.9 MB）：长路径规范化（2000 次、100 段）242.8 MB → 2.86 MB；DEFLATE（100 次、4000 字节输入）34.8 MB → 0.97 MB；INFLATE（100 次、4000 字节输出，`inflate_into`）9.34 MB → 1.43 MB；文件写入（100 次、4200 字节）7.95 MB → 0.96 MB；文件读取入缓冲（100 次、4200 字节）8.34 MB → 1.35 MB；目录解析（100 次）约 1.11 MB；多条目清单 JSON（500 次、100 条目）9.95 MB → 7.20 MB。剩余增长主要与返回给调用方的 String 长度线性相关（API 返回值本身）。

## 与参考工程的关系

目录布局、分层、`tess.toml`、`build.ps1`、测试与示例结构参照同工作区的 `Tess.Thread`（平台后端 + 原生控制块句柄 + 后端测试）与 `Tess.Json`（纯逻辑层插件 + 根导出层 + 冒烟测试 + 示例）。

## 目录结构

```text
.
├── VERSION                         版本号（0.1.1，与 tess.toml 一致）
├── tess.toml                       根 L2 插件清单
├── build.ps1                       打包脚本：产出 dist/tess.zip.<version>.tlb
├── README.md                       本文件
├── CLAUDE.md                       AI/开发者速查
├── LICENSE
├── doc/                            Tess 手册与项目规范
├── src/zip/
│   ├── tess.zip.tess               插件根模块与扁平导出层（[lib] root / .tlb 入口）
│   ├── zip.tess                    纯逻辑：常量、错误消息与判定、原生内存与字节工具、UTF-8/UTF-16 转换、路径安全、JSON 转义
│   ├── crc32.tess                  纯逻辑：CRC-32
│   ├── deflate.tess                纯逻辑：DEFLATE 编码（LZ77 + 固定 Huffman + STORED 回退）
│   ├── inflate.tess                纯逻辑：DEFLATE 解码（STORED / 固定 / 动态 Huffman）
│   ├── format.tess                 纯逻辑：ZIP 本地头/中央目录/EOCD/ZIP64 解析与序列化、条目解压校验
│   ├── archive.tess                纯逻辑：增量归档构建、条目查找、清单 JSON
│   ├── handle.tess                 句柄层：原生缓冲区句柄控制块（依赖平台后端）
│   ├── fileio.tess                 封装层：文件读写、递归建目录、目录遍历
│   ├── api.tess                    封装层：高层 API（归档操作、条目读取、原始算法）
│   ├── win.tess                    Windows 后端（kernel32.dll：HeapAlloc/HeapFree、CreateDirectoryW、FindFirstFileW/FindNextFileW）
│   └── posix.tess                  POSIX 后端（libc.so.6：malloc/free/memset、mkdir、opendir/readdir/closedir）
├── tests/
│   ├── zip_logic_test.tess         纯逻辑层单元测试（tessc test）
│   ├── zip_backend_test.tess       封装层 + 后端实测（tessc test）
│   └── zip_plugin_smoke.tess       插件导出层冒烟（tessc run，覆盖全部 36 个导出）
├── examples/                       独立示例工程（自带 tess.toml 与 build.ps1）
│   ├── tess.toml
│   ├── build.ps1
│   ├── README.md
│   ├── src/main.tess
│   ├── libs/                       放置示例引用的 .tlb（不纳入 Git）
│   └── dist/                       示例可执行产物（不纳入 Git）
├── dist/                           根构建产物 .tlb（不纳入 Git）
└── output/                         临时校验输出（不纳入 Git）
```

分层（单向无环）：纯逻辑层（`zip`/`crc32`/`deflate`/`inflate`/`format`/`archive`，无 `extern`）← 句柄层（`handle`）← 封装层（`fileio`/`api`）← 插件根导出层（`tess.zip.tess`）；平台后端（`win.tess`/`posix.tess`）只依赖纯逻辑层。

## 构建

```powershell
# Windows 宿主（默认 Platform=win）：产出 dist/tess.zip.0.1.1.tlb
powershell -File build.ps1

# POSIX 后端编译校验：在系统临时目录以 posix.tess 覆盖 win.tess 并替换平台字面量后构建
powershell -File build.ps1 -Platform posix                 # 产物覆盖 dist/ 下的同名文件
powershell -File build.ps1 -Platform posix -OutputDir output/posix   # 不影响 dist/ 中的 win 产物
```

| 参数 | 默认 | 说明 |
| --- | --- | --- |
| `-SourceDir` | `src/zip` | 插件源码目录 |
| `-OutputDir` | `dist` | 产物输出目录（不存在自动创建） |
| `-Platform` | 宿主平台 | `win` 直接构建；`posix` 在系统临时目录暂存替换后构建，`finally` 清理 |

- 产物文件名由 `tess.toml` 的 `[package].version` 生成：`tess.zip.<version>.tlb`。
- 脚本逐步回显 `> 命令`，任一步失败立即终止；POSIX 暂存文件不写入仓库。
- 交叉目标（在 Linux 宿主运行 POSIX 产物）需在 Linux x86-64 上构建与运行。

## 宿主接入

宿主 `tess.toml`：

```toml
[package]
name = "my_app"
version = "0.1.0"

[build]
plugin-mode = "static"

[plugins.tess_zip]
tlb = "libs/tess.zip.0.1.1.tlb"
```

宿主源码：

```tess
import plugin::tess_zip;

fn main() -> Result<Unit, Error> {
    let archive = "out/data.zip";
    let entry = "docs/hello.txt";
    let content: [UInt8] = [104, 105, 33];
    tess_zip::zip_add_bytes(&archive, &entry, &content, true)?;
    let target = "out/unpacked";
    let count = tess_zip::zip_extract_archive(&archive, &target)?;
    print(format("extracted {}\n", count));
    return ok(());
}
```

（归档父目录须已存在；`zip_extract_archive` 会自动创建目标目录及多级子目录。完整示例见 `examples/`。）

## 测试与示例

```bash
tessc fmt src tests examples/src
tessc check --diagnostics=json src/zip tests examples/src
tessc test --format=json tests/zip_logic_test.tess
tessc test --format=json tests/zip_backend_test.tess
powershell -File build.ps1
powershell -File build.ps1 -Platform posix -OutputDir output/posix
tessc run tests/zip_plugin_smoke.tess
powershell -File build.ps1 -OutputDir examples/libs && powershell -File examples/build.ps1
examples/dist/tess_zip_examples.exe demo
tessc fmt --check src tests examples/src
```

- `tessc check` 在根清单引用的 `.tlb` 尚未构建时报告 `E9007`，先执行 `build.ps1`。
- `tests/zip_logic_test.tess` 直接导入纯逻辑层源码（含大文本/长路径/多条目 JSON 内存回归用例）；`tests/zip_backend_test.tess` 导入封装层并经默认 `win.tess` 后端做真实文件测试（含长名称与大文本归档往返，产物流入 gitignored 的 `output/`）；冒烟测试经 `tessc run` 加载根清单的 `.tlb`。

## 导出 API 表

共 36 个导出（`[lib.exports]` 与根模块 `pub fn` 一一对应）。宿主调用经插件桥接统一返回 `Result<T, Error>`（`?` 传播或 `match` 处理）。

### 元数据

| 导出 | 签名 | 说明 |
| --- | --- | --- |
| `package_name` | `() -> String` | 返回 `"tess.zip"` |
| `package_version` | `() -> String` | 返回 `"0.1.1"` |
| `package_platform` | `() -> String` | 返回 `"win-x64"` / `"posix-x64"` |

### 错误判定

错误消息形如 `{kind}: {detail}`，`is_<kind>` 与类别前缀一一对应。

| 导出 | 签名 | 说明 |
| --- | --- | --- |
| `is_error_kind` | `(&String, &String) -> Bool` | 消息是否属于指定类别 |
| `is_invalid_argument` | `(&String) -> Bool` | 参数非法（空路径、空条目名、重复条目、压缩级别越界、读取目录条目等） |
| `is_invalid_archive` | `(&String) -> Bool` | 归档结构非法（缺 EOCD、中央目录损坏、多卷、ZIP64 字段缺失等） |
| `is_unsupported_method` | `(&String) -> Bool` | 压缩方法不是 STORED/DEFLATE |
| `is_encrypted_entry` | `(&String) -> Bool` | 条目已加密（标志位 bit0） |
| `is_corrupt_data` | `(&String) -> Bool` | DEFLATE 数据损坏、长度不符或输出超限 |
| `is_crc_mismatch` | `(&String) -> Bool` | 解压内容 CRC-32 与条目记录不一致 |
| `is_io_error` | `(&String) -> Bool` | 文件读写、建目录、列目录、原生内存分配失败 |
| `is_not_found` | `(&String) -> Bool` | 源文件/源目录/归档条目/归档文件不存在 |
| `is_closed` | `(&String) -> Bool` | 缓冲区句柄已关闭或无效（`<= 0`） |
| `is_unsafe_path` | `(&String) -> Bool` | 条目路径不安全（绝对路径、盘符、`:`、NUL、`..`）或符号链接条目 |

### 归档创建与压缩

写入条目名会先校验并规范化（`\`→`/`、丢弃空段与 `.` 段，拒绝不安全路径）；写入使用固定时间戳 1980-01-01 00:00，非 ASCII 名称设置 UTF-8 标志位。`compress = true` 时尝试 DEFLATE（默认级别 6），不可压缩自动 STORED。

| 导出 | 签名 | 说明 |
| --- | --- | --- |
| `zip_create_archive` | `(&String) -> Result<Unit, Error>` | 创建（覆盖）空归档 |
| `zip_compress_file` | `(&String, &String, &String, Bool) -> Result<Unit, Error>` | `(source_file, archive_path, entry_name, compress)` 将单文件压缩为独立归档（覆盖）；`entry_name` 为空时用源文件名 |
| `zip_add_file` | `(&String, &String, &String, Bool) -> Result<Unit, Error>` | `(archive_path, entry_name, file_path, compress)` 追加文件条目（归档不存在时自动创建）；`entry_name` 为空时用源文件名 |
| `zip_add_bytes` | `(&String, &String, &[UInt8], Bool) -> Result<Unit, Error>` | `(archive_path, entry_name, data, compress)` 追加内存字节条目（归档不存在时自动创建） |
| `zip_add_directory` | `(&String, &String, &String, Bool) -> Result<Int, Error>` | `(archive_path, source_dir, prefix, compress)` 递归追加目录（含目录条目，保留空目录），返回新增文件数 |
| `zip_compress_directory` | `(&String, &String, Bool) -> Result<Int, Error>` | `(source_dir, archive_path, compress)` 递归压缩目录为归档（覆盖），返回文件条目数 |

### 归档查看

| 导出 | 签名 | 说明 |
| --- | --- | --- |
| `zip_entry_count` | `(&String) -> Result<Int, Error>` | 条目总数（含目录条目） |
| `zip_entry_exists` | `(&String, &String) -> Result<Bool, Error>` | 条目是否存在（名称先规范化） |
| `zip_entry_size` | `(&String, &String) -> Result<Int, Error>` | 条目解压后大小（字节） |
| `zip_entry_compressed_size` | `(&String, &String) -> Result<Int, Error>` | 条目压缩后大小（字节） |
| `zip_entry_method` | `(&String, &String) -> Result<Int, Error>` | 压缩方法：`0`=STORED，`8`=DEFLATE |
| `zip_list_entries` | `(&String) -> Result<String, Error>` | 条目清单 JSON 数组：`[{"name","method","size","compressed_size","crc32","is_dir"}]` |

### 条目读取与解压

| 导出 | 签名 | 说明 |
| --- | --- | --- |
| `zip_read_entry` | `(&String, &String) -> Result<Int, Error>` | 读取并解压条目到缓冲区句柄，返回句柄（校验长度与 CRC） |
| `zip_extract_entry` | `(&String, &String, &String) -> Result<Int, Error>` | `(archive_path, entry_name, dest_path)` 解压单条目到文件（自动建父目录，覆盖已有文件），返回字节数 |
| `zip_extract_archive` | `(&String, &String) -> Result<Int, Error>` | `(archive_path, target_dir)` 解压全部条目到目录（忽略符号链接，拒绝不安全条目，覆盖已存在文件），返回文件数 |

### 缓冲区句柄

| 导出 | 签名 | 说明 |
| --- | --- | --- |
| `zip_buffer_len` | `(Int) -> Result<Int, Error>` | 缓冲区字节长度（无效/已关闭返回错误） |
| `zip_buffer_bytes` | `(Int) -> [UInt8]` | 缓冲区全部字节（无效/已关闭返回空数组） |
| `zip_buffer_write_file` | `(Int, &String) -> Result<Int, Error>` | 将缓冲区写入文件（自动建父目录，覆盖），返回写入字节数 |
| `zip_buffer_close` | `(Int) -> Unit` | 关闭句柄并释放数据区（幂等；无效句柄忽略） |

### 原始算法

| 导出 | 签名 | 说明 |
| --- | --- | --- |
| `zip_crc32` | `(&[UInt8]) -> Int` | CRC-32（0..0xFFFFFFFF；`"123456789"` → `0xCBF43926`） |
| `zip_deflate_bytes` | `(&[UInt8], Int) -> Result<Int, Error>` | 原始 DEFLATE 压缩（`level` 0..9，0=STORED；越界报 `invalid argument`），返回缓冲区句柄 |
| `zip_inflate_bytes` | `(&[UInt8]) -> Result<Int, Error>` | 原始 INFLATE 解压（支持 STORED/固定/动态 Huffman），返回缓冲区句柄 |

## 平台与语义说明

- **平台值**：Windows 构建 `package_platform()` 为 `win-x64`；POSIX 构建脚本在暂存目录替换字面量为 `posix-x64`。
- **后端职责**：`win.tess`（`HeapAlloc`/`HeapFree`、`CreateDirectoryW`、`FindFirstFileW`/`FindNextFileW`/`FindClose`）与 `posix.tess`（`malloc`/`free`/`memset`、`mkdir`、`opendir`/`readdir`/`closedir`）公开签名一致：`alloc_zero(bytes) -> Int`、`free_mem(ptr) -> Unit`、`make_dir(path) -> Result<Unit, Error>`、`list_dir(path) -> Result<[String], Error>`。
- **目录枚举**：由后端系统调用实现（避免运行时 `std::fs::list_dir` 在 Windows 上的单上下文限制），结果不含 `.`/`..`，按字节序升序。
- **ZIP64**：读取时按 EOCD 饱和字段与 ZIP64 定位器解析 ZIP64 EOCD 与 `0x0001` 扩展字段；写入时单条目大小 ≥ 0xFFFFFFFF、偏移 ≥ 0xFFFFFFFF、条目数 ≥ 0xFFFF 或目录大小/偏移 ≥ 0xFFFFFFFF 自动写 ZIP64。
- **读取兼容**：数据描述符（标志位 bit3）以中央目录记录的尺寸/CRC 为准；本地头名称/扩展长度用于定位数据。
- **时间参数**：本库无超时参数。
- **UTF-8 路径**：Windows 后端以 UTF-16 宽字符 API 建目录；目录枚举以 UTF-16 `WIN32_FIND_DATAW` 读取名称再转 UTF-8；文件读写经运行时 `std::fs`（UTF-8 路径）。
- **错误消息约定**：全部错误以 `{kind}: {detail}` 开头，例如 `unsafe path: entry path contains '..': ../x`、`unsupported method: compression method 12: a.txt`、`closed: buffer is closed`。
