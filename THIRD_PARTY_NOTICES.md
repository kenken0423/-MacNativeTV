# 同梱ソフトウェア・ライセンス・ソースの案内

更新日：2026年12月7日

MacNativeTVは複数の独立したソフトウェアを組み合わせた非公式のmacOS向け統合パッケージです。**パッケージ全体に単一のライセンスが適用されるわけではありません。** 各部品の著作権表示・ライセンス本文・配布条件をそれぞれ守ってください。この文書は各条件の日本語での要約で、ライセンス本文の代わりにはなりません。判断に迷う場合は、アーカイブ内の原文と権利者の案内を優先してください。

## 主な部品

| 部品 | 条件の概要 | 対応するソース・原文 |
|---|---|---|
| MacNativeTV受信機、px4_drv由来コード、PIX-DT295用BonDriver | GPL-2.0-only。著作権者表示を維持し、同梱ライセンスに従う。 | `LICENSE`、`receiver/licenses/`、`receiver/source/`、`receiver-native/` |
| EDCBとEDCB由来コード | EDCB同梱のREADMEは、フリーソフトへの改変・組み込みを認め、公開時には該当ソースの同梱を求める一方、商用・シェアウェアへの組み込みは許可なしでは不可と記載。MacNativeTVは無償の実験版として配布する。販売、有料版、有料サポートへ転用する場合は、事前に権利者へ確認が必要。 | `edcb/licenses/EDCB-Readme.txt`、`edcb/licenses/`、`edcb/source/`、`edcb/patches/` |
| Amatsukaze | 上流READMEはGPLライブラリを含むためプログラム全体にGPLが適用される旨を説明。Mac版にはMIT等の異なる条件の依存部品も含まれるため、個別のライセンスも適用される。 | `amatsukaze/licenses/`、`amatsukaze/source/`、`amatsukaze/source/versions.json`、各.NETランタイムの`LICENSE.txt`と`ThirdPartyNotices.txt` |
| KonomiTV | 上流本体はMIT。MacNativeTV独自改修のソースを含む。 | `konomitv/source/KonomiTV-macos.tar.gz`、`konomitv/source/versions.json`、`konomitv/licenses/` |
| KonomiTV用FFmpeg | ビルド設定で`--enable-gpl`、x264、x265を有効化しているためGPL構成。FFmpeg本体・x264・x265の該当ソースとビルド設定を同梱する。 | `konomitv/source/ffmpeg-8.0.1.tar.xz`、`konomitv/source/x265-4.3-build-source.tar.gz`、`amatsukaze/source/x264.tar.gz`、`konomitv/build-media.sh` |
| B25復号補助プロセス | Apache-2.0、MIT等。受信機とは別プロセスで動作する。 | `decoder/LICENSE`、`decoder/LICENSE-MIT`、`decoder/NOTICE`、`decoder/` |
| PIX-DT295対応部品（BonDriver・受信バックエンド・エージェント） | BonDriverと受信バックエンドはGPL-2.0-only。エージェントとデバイスドライバ部はMPL-2.0（denpaプロジェクトの公開コードの移植で、ライセンス原文とNOTICEを同梱）。エージェントはlibusb（LGPL-2.1-or-later）を静的リンクしている。 | `dt295/src/`、`dt295/src/agent/LICENSE`、`dt295/src/agent/NOTICE`、`LICENSE` |
| EDCBのCivetWeb、Lua、Web UI素材 | 部品ごとに異なる条件。 | `edcb/licenses/`、各Web UI素材に付属する通知 |
| .NET、Python、Node.js等のランタイム・依存 | 各配布物・依存パッケージ独自の条件。すべてをMIT等の単一条件として扱わない。 | `amatsukaze/runtime*/`、`konomitv/licenses/`、ランタイム内のライセンス・通知ファイル |

この一覧は主要部品の案内です。細かな依存ライブラリは、各`licenses/`、ランタイムの通知ファイル、同梱ソース内の`LICENSE`・`COPYING`・`NOTICE`を確認してください。上流のライセンス全文は原文のまま収録しています。

なお、PIX-DT295対応部品のエージェントについて、`dt295/src/agent/NOTICE`と`dt295/src/agent-driver/NOTICE`には上流（denpaプロジェクト）の配布形態に関する記述（libusbをリンクした実行ファイルは含まれていない旨）が原文のまま残っていますが、これは上流プロジェクト自身の配布についての説明です。MacNativeTVのパッケージには、libusb（LGPL-2.1-or-later）を静的リンクしたエージェント実行ファイル（`dt295/bin/dt295-agent-card`）が含まれます。各NOTICEの末尾に配布者注記を追加してありますので、あわせて確認してください。

## ソースコードの対応

配布アーカイブには、MacNativeTVの受信機・EDCB・Amatsukaze・KonomiTVと、主要な同梱依存のソーススナップショット、適用パッチ、取得元やコミットを記録した`versions.json`、ビルドスクリプトを収録しています。バイナリだけを配り、対応するソースを後日探す方式ではありません。個別ファイルの条件が異なる場合は、その部品の原文に従ってください。

## ファームウェア

チューナー初期化に使う`it930x-firmware.bin`は配布アーカイブに含めていません。上流のpx4_drv関連資料はWindows用ドライバーからの抽出方法を案内していますが、対象バイナリの再配布権を明確に示すライセンス表示は確認できませんでした。そのためMacNativeTVでは再配布せず、初回初期化時に固定した上流リポジトリのファイルを利用者のMacから取得し、SHA-256を検証します。

- 取得元：`tsukumijima/px4_drv` のコミット `6238187cbd2f334aec55d078fe58eaac7c255125`
- 取得ファイル：`etc/it930x-firmware.bin`
- SHA-256：`5213a5a38872661277a2cc1b2dfdfe88faf06f41205f460f3b51857f0568b484`
- 実装：`firmware.py`

この扱いは、ファームウェア自体をMacNativeTVが再配布できると主張するものではありません。取得元の公開状態・利用条件が変われば、取得処理を停止して見直します。

## 配布上の注意

- このリリースは無償の実験的な配布です。EDCBの記載により、商用・シェアウェアへの組み込みや有料配布を許可があるものとして扱いません。
- ライセンス・著作権表示・ソースを分離したり、MacNativeTV独自の単一ライセンス表示で置き換えたりしないでください。
- 上流プロジェクトはMacNativeTVを公式に承認・サポートしていません。
- 本文は法律相談ではありません。再配布形態を変える場合や有料提供する場合は、該当する権利者または専門家へ確認してください。

## 上流プロジェクト

- [EDCB](https://github.com/xtne6f/EDCB)
- [Amatsukaze](https://github.com/nekopanda/Amatsukaze)
- [KonomiTV](https://github.com/tsukumijima/KonomiTV)
- [px4_drv](https://github.com/tsukumijima/px4_drv)
