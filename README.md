# MASM-tools

學 MASM 組合語言時，從網路上收集來的 DOS 工具。

*English: DOS tools collected from the internet for learning MASM assembly, grouped into a 5.x folder and a 6.x folder.*

**[作品頁 Work page](https://evilryo0309.github.io/work/masm-tools/)**

## 這是什麼

這個 repo 放的是現成的工具，沒有原始碼，也不是我寫的程式。學組合語言要用的工具依版本放成 `5.x` 與 `6.x` 兩個資料夾。

| 資料夾 | 檔案 |
| --- | --- |
| `5.x` | `MASM.EXE`、`LINK.EXE`、`LIB.EXE`、`CREF.EXE`、`DEBUG.EXE`、`EXE2BIN.EXE`、`BIN2HEX.EXE`、`TASM.EXE`、`TD.EXE`、`EDIT.COM`、`EDIT.INI` |
| `6.x` | `ML.EXE`、`ML.ERR`、`LINK.EXE`、`DEBUG.EXE`、`EXE2BIN.EXE`、`DOSXNT.EXE`、`EDIT.COM` |

## 我做了什麼

2021 年 4 月把這批工具一次上傳（commit `c005026`）。

## 技術

- MASM 5.x 與 6.x 的 DOS 工具（組譯器、連結器、除錯器、編輯器）
- `5.x` 另有 Borland 的 `TASM.EXE`（Turbo Assembler）與 `TD.EXE`（Turbo Debugger）

## 怎麼執行

repo 內沒有執行說明。除了設定檔 `EDIT.INI` 與錯誤訊息檔 `ML.ERR`，其餘都是 DOS 的 `.EXE` 與 `.COM`。
