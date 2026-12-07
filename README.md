# MacNativeTV

MacNativeTVは、macOS上でEDCB・Amatsukaze・KonomiTVと対応チューナーを連携させる、非公式の実験的な統合パッケージです。各上流プロジェクトがMacNativeTVを公式にサポートしているわけではありません。

> **状態：2026年12月7日版（v0.2.0-test.1）の配布候補。** 別のMacでの初回インストールや長時間録画は未確認です。安定動作を保証する製品ではありません。

## ダウンロードと初回準備

リリース公開後、「Releases」から `MacNativeTV-v0.2.0-test.1-macOS-Intel-AppleSilicon.tar.gz` と同名の `.sha256` ファイルをダウンロードします。展開前にターミナルで次を実行し、`OK` と表示されることを確認してください。

```sh
shasum -a 256 -c MacNativeTV-v0.2.0-test.1-macOS-Intel-AppleSilicon.tar.gz.sha256
```

展開後は、アーカイブ内の `MacNativeTV/README.md` と `MacNativeTV/docs/配布利用ガイド.md` に沿って初回準備を行います。初回準備にはインターネット接続が必要です。チューナーのファームウェア本体はアーカイブに含めず、初期化時に指定済みの上流ソースから取得してハッシュを確認します。

## v0.1.0-test.1 からの主な変更

- KonomiTV の生放送・録画再生で AV1 形式に対応しました（録画はデータ量が H.265 の約半分が目安です。副音声の切り替えにも対応しました）。AV1 を使うには SVT-AV1 対応の ffmpeg が別途必要です。
- PIX-DT295 に対応しました（実験的対応です。Apple Silicon のみ。受信エージェント、受信ホスト、BonDriver、EDCB への登録スクリプトを同梱し、同梱の手順で使えます）。
- EDCB の Web 画面の表示崩れを直しました。
- 受信の計測と、視聴まわりの安定化を進めました。

詳しくはリリースノートをご覧ください。

## 必要なもの

- macOS 15以降のIntel MacまたはApple Silicon Mac
- DTV02A-5TS-PまたはPLEX PX-MLT5PEチューナーと、対応する給電ケース・アンテナ設備（PIX-DT295 は実験的対応で、Apple Silicon のみです）
- 暗号化放送を視聴する場合は、正規のB-CASカードと視聴契約
- 初回準備時に使えるインターネット接続
- AV1 形式で再生する場合は、SVT-AV1 に対応した ffmpeg（別途用意が必要です）

## ご利用前に

- まず短い試験録画を行い、大切な録画は別の場所にもバックアップしてください。
- 長時間録画、スリープ復帰、全チューナー・全チャンネルの動作は確認できていません。
- ブラウザーや画質によって再生状況が異なる場合があります。開発環境では iPhone の Safari で AV1 の生放送・録画再生を確認しています。
- 録画の AV1 再生では字幕は表示されません。
- EDCBやKonomiTVのポートをインターネットへ直接公開しないでください。
- macOSのアプリはAppleの公証を受けていません。警告が出てもGatekeeper全体を無効にしないでください。
- 各部品のライセンスは異なります。同梱の `THIRD_PARTY_NOTICES.md`、ライセンス文書、ソースを確認してください。特にEDCBの条件では、商用・シェアウェアへの組み込みに許可が必要です。

## 上流プロジェクト

- [EDCB](https://github.com/xtne6f/EDCB)
- [Amatsukaze](https://github.com/nekopanda/Amatsukaze)
- [KonomiTV](https://github.com/tsukumijima/KonomiTV)
- [px4_drv](https://github.com/tsukumijima/px4_drv)
