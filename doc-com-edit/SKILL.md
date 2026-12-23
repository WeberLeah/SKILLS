---
name: doc-com-edit
description: 在 Windows 上用 PowerShell + Office COM 批量修改 Word(.doc/.docx) 与 Excel(.xlsx) 文档（逐段/逐表/逐单元格查找替换、增删段落与表格行、标题编号修复、目录与页脚域更新）。当用户要求批量修订生产作业指导书、检验规范、问题清单等 Office 文档，或需要在保留格式的前提下做大量精确文本替换时使用。
---

# Office 文档批量修改（Windows + COM）

用 Word/Excel COM 在**保留原有格式**的前提下改文档。本 skill 来自 IUS2-100K 生产作业指导书（37 页、716 段、9 表、70+ 内嵌图）的实际修订，坑都踩过。

## 铁律

1. **脚本必须存成 UTF-8 with BOM**。Write 工具写出的是无 BOM UTF-8，PowerShell 5.1 会按 ANSI 解析，中文路径/字面量全部乱码。每次写完脚本先转码：
   ```powershell
   $p='...ps1'; $t=[IO.File]::ReadAllText($p,[Text.Encoding]::UTF8)
   [IO.File]::WriteAllText($p,$t,(New-Object Text.UTF8Encoding($true)))
   ```
2. **中文参数不要走命令行**。`-File` 传参时 `|`、`,` 等会被改写；查找词、替换文本一律写进 UTF-8 文本文件，脚本里按行读。
3. **保存后必须校验文件时间戳**。`$doc.Save()` 返回不代表落盘；COM 调用可能静默失败。用 `(Get-Item $docPath).LastWriteTime` 前后对比，并看 `$doc.Saved`（打开即 True = 没改动）。
4. **不要 Save 后立刻 `Stop-Process WINWORD`**。23MB 文档落盘要几秒，强杀会丢数据（实测丢过 3 次替换）。让 `$word.Quit()` 正常退出，或在脚本**开头**清理残留进程。
5. **改前先备份**，备份放工程外的 `..\<工程名>_Debug\backups\`（与 clean-workspace 一致），命名带日期；同一轮任务只备份第一次动手前的原版，最多留 3 份。
6. **逐条确认后再改**。发现的问题先一条一条列出（含待选项），等用户逐条确认后才动手；不要一次性批量改完再汇报，未确认的保持原样。
7. **图片编号必须连续**。改动、增删或合并段落后，回读所有「图号」样式段落的 `Range.ListFormat.ListString`，确认 图1..图N 连续、无重号/跳号；删除/合并段落时确认紧跟的图片段和题注段没有被吞掉。
8. **目录域/页脚域最后统一更新**。每次改动页码都会变，中途更新等于白做。只更新 `TablesOfContents` 与页脚域，不要调 `$doc.Fields.Update()`（大文档会卡死）。
9. **异常中止必须先 `$doc.Close($false)` 再 `Quit()`**。`Quit()` 默认可能保存更改，把只改了一半的文档写回；在 `catch` 里显式无保存关闭，再重新执行。

## 推荐工作流

1. 备份原件。
2. 探测现状：段数/表数/图片数、关键字符串所在段落号（`scripts/find.ps1`）。
3. 逐条与用户确认改法（生产文档涉及工艺判定，不要替用户拍板数值）；一条一条列，用户确认一条改一条，未确认的不动。
4. 用 `scripts/apply.ps1` + ops 文件批量执行，每条打印 `OK/FAIL`。
5. 改完立刻回读验证（`scripts/dump.ps1` 打印段落号/样式/编号/文本），并与改前 dump 做 `Compare-Object` diff，确认差异只落在预期段落。
6. 全部改完再更新目录与页脚域。

## ops 文件格式（制表符分隔，UTF-8）

```
FIND	旧文本	新文本	预期出现次数
PARA	唯一关键片段	整段新文本
HEAD	旧标题文本	新标题文本
STYLE	段落文本	样式ID(-3=标题2)	yes|no(清除编号)
PIDX	段落号	新文本
PDEL	段落号          # 只删空段落
PDELX	段落号          # 删除任意段落
```

- `FIND` 先按全文计数校验，再调用 11 参 `Find.Execute` 全量替换。回读校验：新串不含旧串时要求残留=0；新串含旧串时改为校验新串出现次数 == 预期次数。含 `“”` 的替换改用下面的整段赋值。
- `PARA/HEAD` 要求关键片段在全文**唯一**，否则 FAIL 中止（防止误改）。
- `PIDX/PDEL/PDELX` 用绝对段落号，**删除务必从大号往小号删**。

## 已知坑与解法

| 现象 | 原因 | 解法 |
|---|---|---|
| 循环 `Find.Execute()` 统计命中数时卡死 | 用 `SetRange($rng.End, Content.End)` 推进的循环会死循环 | 不要循环 Find；计数改为遍历 `Paragraphs` 的文本做 `IndexOf` |
| `$doc.Save()` 报成功但文件没变 | 文档没被判定为“已修改”，Save 是空操作；或替换根本没生效 | 看 `$doc.Saved`；替换用 11 参 `Execute`，别用 `$null` 占位 |
| 设置段落 `Style` 后文字消失、后续标题编号从 1 重排 | 列表段落被拆成“空标题 + 原段落”，并给后续标题挂上直接编号（numId） | 不要对列表段落直接改 Style。修复见 `scripts/renumber-headings.ps1`：对每个被挂 numId 的标题执行 `RemoveNumbers()` + `ApplyListTemplateWithLevel(模板, $true, 2, 2)` |
| 表格单元格写值后单元格合并/报错 | 单元格 Range 含结束标记 `\a` | `$r=$cell.Range; $r.MoveEnd(1,-1); $r.Text='...'` |
| 加表格行后格式不对 | — | `$tbl.Rows.Add()` 后逐格赋值；删除用 `$tbl.Rows.Item(n).Delete()` |
| Excel 读 `.Text` 抛 “Specified cast is not valid” | 合并单元格/类型转换 | 一律 `[string]$cell.Value2`，数字写回用 `[double]$v` |
| 中文弯引号 “ ” 让脚本解析失败 | PowerShell 5.1 把弯引号当字符串定界符 | 这类文案放外部 UTF-8 文本文件，脚本里读 |
| 用 `Find.Execute` 替换含中文弯引号的文本，开引号 `“` 变成 `”` | Word 智能引号在替换路径上会改写引号方向 | 替换文本含 `“”` 时不要用 Find：按段落取 `Range`，`MoveEnd(1,-1)` 去段落标记后整体赋 `Text`；改完回读码点确认 U+201C 未被改成 U+201D |
| 替换成功但“残留计数”仍 >0 | 新文本本身包含旧文本（如 `休眠功耗` → `休眠功耗（1）`） | 残留校验分两种：新串不含旧串时查残留=0；含旧串时校验新串出现次数 == 预期次数 |
| 统计 `uA`/`休眠功耗` 等次数比实际多一倍 | dump 同时列出“段落”和“表格”，而 `doc.Paragraphs` 已包含表格单元格段落 | 计数统一用 `doc.Content.Text`，或只统计 dump 的 PARAGRAPHS 区段；TABLES 区段只看合并结构 |
| `$doc.Fields.Update()` 在大文档上长时间无响应 | 全量更新所有域（含大量内嵌图、TOC）会卡死 | 只更新 `TablesOfContents.Item(1).Update()` 和页脚的 `Range.Fields`；页脚 NUMPAGES 前先 `$doc.Repaginate()` |
| Excel 插入整列后格式/宽度异常 | `Columns.Insert` 继承左列格式 | `$ws.Columns.Item(n).Insert(-4161)`（xlToRight）后，从被右移的原列取 `ColumnWidth` 回填；合并标题只写左上角 `Value2` |
| 合并/删除段落时把后面的图片段或题注段吞掉 | 删段落没含段落标记，或段落号前移后没重算 | 合并写法见「合并被硬回车拆开的段落」；处理完回读确认紧跟的 `[IMG]` 段与「图号」段还在 |
| 图号（图片编号）跳号/重号 | 增删/合并段落或改题注后没核对编号 | 遍历「图号」样式段落读 `Range.ListFormat.ListString`，确认 图1..图N 连续；图号是列表编号，不要手写死 |
| 目录页码与 `Range.Information(3)` 差 1 页 | 标题段落以分页符开头，`Information(3)` 返回分页符所在页 | 以 `TablesOfContents.Item(1).Range.Paragraphs` 读到的目录域结果为准，不要据此误判目录错 |
| 页脚 NUMPAGES 刚打开读到 `Total 3` 之类临时值 | 未重排前域结果未刷新 | `$doc.Repaginate()` + 更新页脚域后再读；最终以保存后回读为准 |
| `InsertParagraphBefore()` 插入的新步骤变成 1、后续编号错乱 | 新段继承列表编号并自动重排 | 插入后回读 `Range.ListFormat.ListString` 确认编号连续；后续步骤号顺移属于正常自动重排 |
| Excel 数据验证 `Formula1` 正则校验不中 | `Formula1` 返回带前导 `=`（如 `=$B$30:$B$31`） | 去掉前导 `=` 再比，或直接解 xlsx 的 `workbook.xml`/`sheet1.xml`/`sharedStrings.xml` 核对 |

## 整段改写（引号/长文本首选）

`Find.Execute` 受 255 字符限制，且会改写中文引号方向。长句或含 `“”` 的替换改用整段赋值：

```powershell
$p=$doc.Paragraphs.Item($idx)
if(([string]$p.Range.Text).IndexOf($expect) -lt 0){ throw "P$idx 未命中" }
$r=$p.Range; $r.MoveEnd(1,-1) | Out-Null; $r.Text=$newText
```

保留段落标记与样式；`$expect` 用不含引号、全段唯一的片段做校验。

## 合并被硬回车拆开的段落

原文常把一句话用硬回车拆成多段（如「…6*4厘米标」/「签纸，…」）。合并时保留首段格式，后续段拼入后删除：

```powershell
# 多组处理从大号往小号；删除后段后，后面的段落号整体前移 1
$pieces = @()
for ($k=0; $k -lt $n; $k++) { $pieces += ([string]$doc.Paragraphs.Item($firstIdx+$k).Range.Text).TrimEnd([char]13,[char]7,[char]10) }
$combined = -join $pieces
$r = $doc.Paragraphs.Item($firstIdx).Range; $r.MoveEnd(1,-1) | Out-Null; $r.Text = $combined
for ($k=$n-1; $k -ge 1; $k--) { $doc.Paragraphs.Item($firstIdx+$k).Range.Delete() | Out-Null }
```

- 先确认是独立段落：硬回车拆出的是独立段落；段内手动换行是 `\v`（同一段内），不用合并。
- 合并前看各段的段落格式（`FirstLineIndent`/`LeftIndent`），以首段为准；拼接处标点先对照参考文档原句，不擅自补。
- 合并后回读：首段文本 == 拼接结果，段落总数减少 n-1，紧跟的 `[IMG]` 段与题注段完整。

## Excel 常用写法

```powershell
$wb=$excel.Workbooks.Open($path)
$ws=$wb.Worksheets.Item('物料领料回执单')
$ws.Cells.Item(1,1).Value2='IUS1-40K-DC3.6V-D物料领料回执单'   # 合并单元格只写左上角
$ws.Name='IUS1-40K-DC3.6V-D溯源表'                              # 名称 ≤31 字符
$w=$ws.Columns.Item(4).ColumnWidth
$ws.Columns.Item(4).Insert(-4161) | Out-Null                    # xlToRight
$ws.Columns.Item(4).ColumnWidth=$w
$wb.Save(); $wb.Close($false)
```

- 读值一律 `[string]$ws.Cells.Item($r,$c).Value2`，数字写回用 `[double]`。
- 改表头/加列后重新 dump，确认列顺序、合并单元格和标题行未被破坏。

## 验证清单

- [ ] 每条 ops 都输出 `OK`，`FAIL=0`
- [ ] 文件 `LastWriteTime` 已更新
- [ ] 回读目标段落，确认文本/样式/自动编号正确
- [ ] 替换含 `“”` 的文本后，回读码点确认 U+201C 未被改成 U+201D
- [ ] 标题编号连续（1..N、x.y），无重排
- [ ] 图片（图号）编号 图1..图N 连续、无重号/跳号；合并/删除段落后的图片段与题注段完整
- [ ] 改前改后 dump 做 diff，差异只落在预期段落
- [ ] 目录页码以目录域读数为准（不要用 `Range.Information(3)`）
- [ ] Excel 改表头/加列后重新 dump，列顺序与合并单元格正常
- [ ] 无残留 `WINWORD.EXE` / `EXCEL.EXE`、无 `~$` 锁文件与 `~WRL*.tmp`
- [ ] 最后更新目录域与页脚域，核对总页数
