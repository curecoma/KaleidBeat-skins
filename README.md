# KaleidBeat-skins

[KaleidBeat](https://github.com/curecoma/KaleidBeat-releases)の公式スキンの配布場所です。
スキンのファイルは [Releases](../../releases) にあります。

## 自動で更新する

Kaleidスキンが導入されている環境では、KaleidBeatがこのリポジトリを参照し、アップデートがあった場合は自動で導入します。<br>
自動で導入されるのは、ランチャーの「自動アップデート」がONの時です。OFFの場合はランチャーの「今すぐアップデート」で更新できます。<br>
スキンのフォルダに自前で追加したファイル (背景の画像など) はノータッチです。<br>
スキンのファイルを書き換えていた場合は、置き換える前の物が`KaleidBeatFiles/skin_backup/Kaleid/<日時>/` に残ります。<br>
改造する場合はフォルダごと複製して別の名前にしてください。 (名前が`Kaleid`のフォルダだけが更新対象です)

## 手動導入

1. [Releases](../../releases) の一番新しい版から `Kaleid_skin.zip` を落とします。
2. 展開してできた `Kaleid` フォルダを、`KaleidBeatFiles/skin/fhd/` の中に置きます
3. KaleidBeat の SKIN タブで選びます。
4. 終わり

古いバージョンのKaleidBeatだと動かない可能性があるので可能であれば最新版を導入してください。<br>
スキンの正しい動作に必要なKaleidBeatのバージョンはReleaseの説明に書いてあります。

## 添付ファイルについて

| ファイル | 中身 |
|---|---|
| `Kaleid_skin.zip` | スキンのフルパッケージ |
| `Kaleid_skin_delta.zip` | 自動更新用ファイル、自動アップデーター参照用なのでDLしなくてOK|
| `Kaleid_skin_manifest.json` | ファイルの一覧、こっちも自動アップデーター参照用 |
