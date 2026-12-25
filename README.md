# PowerPlatform-PowerApps-BarcodeReaderVariousControls

Power Apps で実装したバーコードリーダーアプリ（バーコード系コントロールの比較）

キャンバスアプリで使用できる 3 種類のコントロールでバーコードを読み取り、結果を 1つの履歴に並べて比較するサンプルです。

![比較の画面](Images/App05.png)

画像の結果は、表示の確認に使用した架空の値です。

---

## 構成

| ファイル、フォルダー | 内容 |
| --- | --- |
| [Solutions/BarcodeReaderVariousControls_1_1_0_0.zip](Solutions/BarcodeReaderVariousControls_1_1_0_0.zip) | ソリューション (アンマネージド) |
| [Solutions/src](Solutions/src) | ソリューションを展開したソース |
| [Apps](Apps) | 以前のバージョン (キャンバスアプリのパッケージ) |
| [Images](Images) | 画面の画像。`App05.png` 以外は以前のバージョンのもの |

ソリューション `BarcodeReaderVariousControls` に含まれるのは、キャンバスアプリ「BarcodeReaderVariousControls」だけです。接続とテーブルは使用しません。

## 導入

1. [Solutions/BarcodeReaderVariousControls_1_1_0_0.zip](Solutions/BarcodeReaderVariousControls_1_1_0_0.zip) を、Power Apps の [ソリューション] からインポートします。
2. 利用者にアプリを共有します。
3. 比較に使用するデバイスの Power Apps と、Web ブラウザーでアプリを開きます。

以前のバージョンを `Apps` のパッケージから導入している場合、以前のアプリは更新されず、別のアプリとして追加されます。

## 使い方

1. QR コードだけを読み取る場合は、[QR コードのみ] をオンにします。
2. 使用するコントロールで読み取ります。
   - バーコードスキャナー: [スキャナーで読み取る] を押します。
   - バーコードリーダー: [リーダーで読み取る] を押します。
   - Web バーコードスキャナー: カメラの映像にバーコードを写します。使用するには、ブラウザーでカメラへのアクセスを許可します。
3. 履歴で、時刻、コントロール、種類、値を比較します。

- [すべてコピー] を押すと、時刻、コントロール、種類、値をタブ区切りで、古い順にコピーします。Excel などに貼り付けられます。
- [消去] を押すと、履歴をすべて消去します。次に読み取るまでは、[元に戻す] で戻せます。

履歴は保存されません。アプリを閉じると消えます。

## コントロールの違い

2026 年 12 月に、Microsoft Learn の各ページで確認した内容です。

| 項目 | バーコードスキャナー | バーコードリーダー | Web バーコードスキャナー |
| --- | --- | --- | --- |
| ドキュメント | [Barcode scanner](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-new-barcode-scanner) | [Barcode reader](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-barcodereader) | [Web barcode scanner](https://learn.microsoft.com/en-us/power-apps/maker/canvas-apps/controls/control-barcodescanner) |
| 段階 | 廃止。バーコードリーダーへの置き換えを推奨 | 現行。ほかの 2つの後継 | 性能の問題により旧式。後継はバーコードリーダー |
| 動作する環境 | Android、iOS、Windows の Power Apps | Android、iOS、Windows の Power Apps | Web ブラウザー (Edge、Chrome、Firefox、Opera) |
| 読み取りの開始 | ボタンを押す | ボタンを押す | 映像から自動で検出 |
| 値の取得 | `Value` | `Barcodes` (値と種類の表) | `Text` |
| 種類の取得 | `Type` | `Barcodes` の `Type` | なし |
| 読み取り時の処理 | `OnScan` | `OnScan` | なし |

新しくアプリを作成する場合は、バーコードリーダーを使用してください。

### 読み取れる種類

| 種類 | スキャナー: Android | スキャナー: iOS | スキャナー: Windows | リーダー: Android、iOS | リーダー: Windows | Web |
| --- | :-: | :-: | :-: | :-: | :-: | :-: |
| QR コード | ○ | ○ | ○ | ○ | ○ | - |
| EAN (JAN)、UPC | ○ | ○ | ○ | ○ | ○ | ○ |
| Code 39、Code 128 | ○ | ○ | ○ | ○ | ○ | ○ |
| Codabar (NW-7) | ○ | - | - | ○ | ○ | ○ |
| ITF (Interleaved 2 of 5) | ○ | ○ | ○ | ○ | - | ○ |
| Code 93、Data Matrix | ○ | ○ | - | ○ | - | - |
| PDF417、Aztec | ○ (1) | ○ (1) | - | ○ | - | - |
| GS1 DataBar (RSS-14) | ○ | - | ○ | ○ | - | - |
| GS1 DataBar 拡張型 | ○ | - | - | ○ | - | - |
| マイクロ QR コード | - | - | - | ○ | - | - |

- 「-」は、ドキュメントの対応する種類に記載がないことを表します。
- (1) 種類を自動で判別する設定 (`Auto`) では読み取れません。

Web バーコードスキャナーのドキュメントには、QR コードの記載がありません。[QR コードのみ] をオンにした場合の動作は、カメラのあるデバイスで確認してください。

## Power Apps Studio のプレビューで返る見本の値

Power Apps Studio のプレビューでボタンを押すと、読み取りをしなくても `OnScan` が実行され、見本の値が返ります。

| コントロール | 種類 | 値 |
| --- | --- | --- |
| バーコードスキャナー | `CODE_128` | `サンプルの値` |
| バーコードリーダー (1.0.25) | `DATA_MATRIX` | `1231412` |

公開したアプリを Web ブラウザーで開いてボタンを押しても、値は返らず、対応するデバイスで開くよう案内するメッセージが表示されます。

以前のバージョンでは、値が `1231412` と同じ場合に結果を無視していました。このバージョンでは無視せず、Web ブラウザーで返った値に「（見本）」と付けて履歴に残します。実際に `1231412` を読み取った場合も、履歴に残ります。

## 使用している式

バーコードリーダーの `OnScan` では、読み取った値の表 `Barcodes` に、時刻とコントロールの名前を付けてコレクションに追加します。

```powerfx
Set(gAt, Now());
Collect(
    Scans,
    ForAll(
        BarcodeReader1.Barcodes As b,
        {
            At: gAt,
            Control: "バーコード リーダー",
            Type: b.Type,
            Value: b.Value,
            Sample: !IsBlank(Host.BrowserUserAgent)
        }
    )
)
```

Web バーコードスキャナーには `OnScan` がないため、値の変化を非表示の切り替えコントロール `WebChanged` で検出します。

| プロパティ | 式 |
| --- | --- |
| `Default` | `!IsBlank(Barcode1.Text) && Barcode1.Text <> gWebLast` |
| `OnCheck` | `Set(gWebLast, Barcode1.Text)` を実行し、履歴に追加する |

同じ値を続けて読み取った場合、履歴に残るのは 1 回だけです。

## 以前のバージョンからの変更点

- 1つの欄に上書きしていた結果を、時刻、コントロール、種類、値の履歴に変更しました。
- 履歴のコピーと消去を追加しました。
- 見本の値と同じ値を無視する処理を削除しました。
- Web バーコードスキャナーの結果を、[反映] を押さなくても履歴に追加するようにしました。
- バーコードリーダーコントロールを 1.0.10 (プレビュー) から 1.0.25 に更新しました。
- 配布の形式を、キャンバスアプリのパッケージからソリューションに変更しました。

---

Copyright (c) 2022 YA-androidapp(https://github.com/YA-androidapp) All rights reserved.
