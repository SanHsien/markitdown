# Repository review（Windows-only）

- Review date: 2026-11-20（增量審查）
- Review range: `aa9b84c..c8377f4`（52 commits，111 檔）
- Remediation: 2026-11-21，fork-local（不回貢）
- Upstream reviewed through: `ed178952a6672abdfd35b5f9e76a80b6cefc086e`（PR 水位 `#2852`，見 `tools/upstream_baseline.json`）
- Primary environment: Windows 11、PowerShell 7.7、Python 3.14.10；產品 Python 要求 `>=3.10`
- Status: 本輪 F-1、F-2、H-1、H-2 已修，F-3 於 2026-12-27 實測通過。前一輪全庫審查（2026-09-11，baseline `9480644`）的 R-01～R-10 已全數修復，紀錄見 git 歷史。

## 結論

產品行為跟隨上游，加上本 fork 的 Windows／CJK 例外移植。本輪增量審查找到兩個實際缺陷：OCR plugin 啟用時 XLSX 缺圖會讓 OCR converter 整份失敗；CLI 管線輸出一律 UTF-8 讓繁中 PowerShell 擷取與接 cmdlet 變亂碼。兩者都已修並補上修前會失敗的測試。

## 已修 findings

| ID | 嚴重度 | 問題 | 修正 | Commit（2026-11-21） |
|---|---|---|---|---|
| F-1 | P2 | 啟用 OCR plugin（即使沒設 LLM）時，XLSX 的圖片關聯指向不存在的媒體檔，`XlsxConverterWithOCR` 丟 `KeyError` | 沒有 OCR service 時直接委派原生 `XlsxConverter`，完全不解析圖片；測試：`test_no_service_never_parses_images_so_broken_media_stays_native`、`test_plugin_without_llm_converts_workbook_with_missing_image_directly`。後續（獨立驗收發現有 service 且 `enable_builtins=False`／直接呼叫時仍整份失敗）：核心加 `_unreadable_image` hook（預設 re-raise，保留上游 #2506 行為），OCR plugin 覆寫成警告並只跳過壞圖，其餘圖片照常 OCR。測試：`test_broken_image_is_skipped_with_warning_and_other_images_still_ocr`（缺媒體檔、懸空關聯兩例）。再後續：缺 drawing part 也走同一 hook（跳過整個 drawing、表格照出）；OCR plugin 加單圖大小上限 `max_image_bytes`（預設 20 MiB：宣告值超限不讀，否則 64 KiB 分段讀、超限即停；`8d4eded` 原本只看宣告值、`archive.read()` 仍整段解壓，偽造宣告值時峰值 616 MB，已更正）。測試：`test_missing_drawing_part_warns_and_keeps_tables_without_fallback`、`test_images_over_the_byte_limit_are_skipped_before_reading`、`test_oversized_image_is_never_read_into_memory`、`test_default_byte_limit_is_20_mib_and_none_disables_it`、`test_forged_declared_size_does_not_decompress_the_whole_member`、`test_bounded_read_stops_after_limit_plus_one_bytes` | `a88c8e4`、`b6b2a3c`、`8d4eded`；分段讀取見本 commit（2026-11-21） |
| H-1 | hardening | plugin 啟用時不論有無 service 都把所有嵌入圖讀進記憶體 | 與 F-1 同一修正：沒有 service 不建 `_XlsxImages` | `a88c8e4` |
| F-2 | P2 | `c4b726c` 讓非 tty stdout 一律寫 UTF-8；PowerShell（OutputEncoding 950）的 `$x = markitdown f`、`\| Select-String` 變亂碼 | 依消費端選編碼：`PYTHONIOENCODING`／UTF-8 mode 優先；Windows pipe 用主控台輸出碼頁；檔案與其他情況 UTF-8。實測表與取捨見 `docs/DECISIONS.md` 2026-11-21。測試：`test_redirected_encoding_follows_the_consumer_without_explicit_override`、`test_explicit_python_encoding_overrides_the_console_code_page`、`test_explicit_pythonioencoding_is_honored_for_redirected_output`、`test_stdout_redirected_to_a_file_is_utf8`、`test_piped_output_in_a_code_page_replaces_unencodable_text` | `c0f3ad6` |
| H-2 | hardening | `_pre_process_styles` 改嚴格 lxml 解析後，styles.xml 不是 well-formed 時雙刪除線正規化一起失效 | 嚴格解析失敗改用 `recover=True` 重試，保留 `resolve_entities=False, no_network=True`。測試：`test_not_well_formed_styles_still_normalize_double_strike`、`test_recovering_malformed_styles_does_not_expand_external_entities` | `8c0d54b` |

修復過程額外更正：`docs/DECISIONS.md` 2026-11-02 #2803 條目「cp950 讓繁中文字直接變 `?`」與實測不符（cp950 可編碼一般繁中字，只有碼頁外字元變 `?`），已加更正註記（DECISIONS 更正與本 REVIEW 同一 commit）。

## 未驗證

| ID | 內容 | 狀態 |
|---|---|---|
| F-3 | Windows PowerShell 5.1（`powershell.exe`）的 `markitdown f > out.md` | 2026-12-27 在 5.1.26100（主控台碼頁 950）實測：`>`、`$x = …`、`\| Out-File` 與 `-o` 四種寫法讀回都是正確的繁體中文與 `€`。環境設了 `PYTHONIOENCODING=utf-8` 或 `PYTHONUTF8=1` 時，前三種在碼頁 950 下會亂碼：程式照設定輸出 UTF-8，5.1 卻用 950 解讀；改用 `-o`，或先設 `[Console]::OutputEncoding` 為 UTF-8 |

## 接受、不改契約

| ID | 處理 |
|---|---|
| pwsh 7 `>` 輸出碼頁 | PowerShell 7 的 `>` 對 Python 而言與擷取同為 pipe，無法區分；pwsh `>` 得到主控台碼頁位元組（與 `c4b726c` 之前相同）。要 UTF-8 檔案用 `-o` 或 `PYTHONIOENCODING=utf-8`，README 已寫明 |

## 驗證證據

- 修復時更正：本表原記 F-1／H-1 commit `ea28184` 不在任何分支上（改寫前的舊 hash），實際落在 `main` 的是 `a88c8e4`。
- F-1 後續：`test_broken_image_is_skipped_with_warning_and_other_images_still_ocr` 兩例在修前皆 `KeyError` 失敗（缺媒體檔、懸空關聯 `missing`），修後通過。
- F-1 再後續：缺 drawing part 測試修前 `KeyError`，三個大小上限測試修前 `TypeError`／`AttributeError`（無 `max_image_bytes`），修後通過；`test_base_hook_without_skip_override_keeps_upstream_raise` 修前修後都過，是上游行為的回歸防護。
- 分段讀取：`test_forged_declared_size_does_not_decompress_the_whole_member` 在 `8d4eded` 上失敗（64 MB 偽造 member，tracemalloc 峰值 148,586,187 bytes），修後通過。
- 新測試在未修的原始碼上失敗（F-1 3 個、F-2 12 個、H-2 2 個），修正後通過；`test_stdout_redirected_to_a_file_is_utf8` 與 `PYTHONIOENCODING=utf-8` 案例修前修後都過，是保護 #1219 修正的回歸測試。
- 聚焦套件（`packages/markitdown-ocr/tests`、`packages/markitdown-sample-plugin/tests`、核心 `test_docx.py`、`test_cli_misc.py`、`test_xlsx.py`）：279 passed、1 skipped。核心與 MCP 全套未跑完（核心全套在本機約 15 分鐘只跑到 5%，預估逾一小時，中途停止），不宣稱全套綠燈。
- `pwsh -NoProfile -File tools\dev_check.ps1`：WINDOWS DEV CHECK GREEN。
- 環境：全新 venv，`requirements-dev.txt`＋`requirements-all.txt`＋四個套件 editable 安裝（mammoth 1.13.0，滿足 `>=1.12.2`）。

## 尚未宣稱範圍

- **沒有**測試跨平臺音訊硬體裝置或雲端即時 Document Intelligence 授權轉譯。
- **不宣稱** 本 fork 發佈獨立 PyPI 套件取代官方發行（本 fork 採 0.2.0 自主維護里程碑版號，不對外發佈 PyPI）。
- **不宣稱** 已將任何修改提交回微軟上游。
