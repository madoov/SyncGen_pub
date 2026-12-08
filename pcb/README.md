# 基板 (KiCad)

OUTLAW ビデオ信号ジェネレータの回路図と基板です (KiCad 10)。

- `Video_signal_checker.kicad_sch` 回路図
- `Video_signal_checker.kicad_pcb` 基板 (4 層)
- `Video_signal_checker.kicad_pro` / `.kicad_prl` プロジェクトの設定
- `Outlaw.pretty/` このプロジェクト用のフットプリント (XH コネクタ・書き込み用のピンヘッダなど)
- `production/` JLCPCB 用に出力したデータ (ガーバー・BOM・部品の位置)。2026-11-10 (`old`)・11-12 (`new`) に出力したもので、今の基板ファイルより古い。発注するときは今の基板ファイルから出力し直してください。`fabrication-toolkit-options.json` はその出力の設定

## ライセンス

このフォルダ (`pcb/`) の設計データは **CERN Open Hardware Licence Version 2 - Strongly Reciprocal (CERN-OHL-S-2.0)** です。全文は [`LICENSE`](LICENSE) にあります。
リポジトリのほかの部分 (RTL・ツール・資料) は BSD 3-Clause License です (リポジトリの直下の [`LICENSE`](../LICENSE))。

```
SPDX-License-Identifier: CERN-OHL-S-2.0
Copyright (c) 2026 madoov

This source describes Open Hardware and is licensed under the CERN-OHL-S v2.
You may redistribute and modify this source and make products using it under
the terms of the CERN-OHL-S v2 (https://ohwr.org/cern_ohl_s_v2.txt).
This source is distributed WITHOUT ANY EXPRESS OR IMPLIED WARRANTY, INCLUDING
OF MERCHANTABILITY, SATISFACTORY QUALITY AND FITNESS FOR A PARTICULAR PURPOSE.
Please see the CERN-OHL-S v2 for applicable conditions.

Source location: https://github.com/madoov/SyncGen_pub
As per CERN-OHL-S v2 section 4, should you produce hardware based on this
source, you must where practicable maintain the Source Location visible
on the external case of the product or in its documentation, and in any
modified version of this source.
```

この設計をもとに基板を作って配る・売る場合は、受け取る人に設計データ (改変したならその改変版) の入手先を知らせ、改変版もこのライセンスで公開してください。詳しくはライセンスの本文をご覧ください。
