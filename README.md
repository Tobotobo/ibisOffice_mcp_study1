# ibisOffice_mcp_study1

## 概要

* 株式会社アイビスが開発するオープンソースのオフィススイート ibisOffice に MCP 機能が追加されたので試す
* Codex や Kiro など AI エージェントと組み合わせて、社内ワークフローの自動化に活用できるか

GitHub - ibisOffice  
https://github.com/ibisjp/ibis-office/blob/main/docs/README-ja.md  
> Rust と GPU で作った、Microsoft Office と同じ見た目で開ける次世代のオフィス スイート
Word（.docx）・Excel（.xlsx）・PowerPoint（.pptx）を、速く、正確に、どこでも。

## 詳細

### ibisOffice のインストール

https://github.com/ibisjp/ibis-office/releases  

ibisOffice-0.8.10-Windows.zip

zip の中身

![alt text](docs/images/2026-12-03T12-02-29-511Z.png)

### ibisOffice の起動

解凍した zip の中にある `ibisOffice.exe` を実行するだけ

![alt text](docs/images/2026-12-03T12-03-55-422Z.png)

試しに Excel ファイルを開いてみる  
※開いているファイルはネットで拾ったサンプルファイルです。

![alt text](docs/images/2026-12-03T12-04-55-772Z.png)

### MCP を利用する

AI アシスタントから ibisOffice を使う（MCP）  
https://github.com/ibisjp/ibis-office/blob/main/docs/mcp-ja.md  

~~フルパスの指定が必要になるため、~~ 実験用に `C:/` 直下に `wk` フォルダを作ってそこで試す。  
※試してたら普通に相対パスでいけそう

![alt text](docs/images/2026-12-03T12-13-51-702Z.png)

![alt text](docs/images/2026-12-03T12-14-00-960Z.png)

![alt text](docs/images/2026-12-03T12-14-14-314Z.png)

```sh
# ibisOffice のバージョン
./ibisOffice-mcp.exe --call app_get_version
```

![alt text](docs/images/2026-12-03T12-15-40-369Z.png)

```sh
# ファイルを開き、その説明（document_id・種類・revision など）を表示する
./ibisOffice-mcp.exe --allow-dir ../docs --call app_open_document --args '{"path":"sample.xlsx"}'
```

![alt text](docs/images/2026-12-03T12-18-50-491Z.png)


.kiro/settings/mcp.json  
```json
{
  "mcpServers": {
    "ibisoffice": {
      "command": "C:/wk/ibisOffice/ibisOffice-mcp.exe",
      "args": [
        "--allow-dir",
        "C:/wk/docs"
      ],
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

エラーが発生し Kiro から MCP に接続できず...  
（以下のイシューで報告したので詳細はそちらを参照）

MCP: tools/list のレスポンスに resultType がなく、AWS Kiroから接続できない
#371  
https://github.com/ibisjp/ibis-office/issues/371  

上記のイシューに記載した回避策を実施して接続できることを確認

![alt text](docs/images/2026-12-03T13-14-04-512Z.png)

![alt text](docs/images/2026-12-03T13-14-33-680Z.png)


### MCP で Excel の内容について聞いてみる

以下の「形状」でどれが選択されているかを聞いてみた。  
（正解は「２　ステーションワゴン」）

![alt text](docs/images/2026-12-03T13-21-59-249Z.png)

結果、正解したが以下の課題が見つかった。
* ずっと MCP を使ってあれやこれや調べて回答が返ってこなくなった
* 中断させて状況を聞いたら、丸の位置を計算で出したが、視覚的な裏付けが取りたいため、画像に出力して目視しようとしたとのこと
* 許可して続きをやらせたが、出力された画像が代替フォントで作成されていて、丸の位置がズレていた
* それを理由に「２　ステーションワゴン」だと思われるが確定と言えないという回答になった
* 課題
  * 今回の丸の位置のように簡単に確認できない内容の場合は、AI が試行錯誤してあっという間にトークンを消費するので、事前に確認方法をスキル等で渡しておいた方がよさそう
  * 出力画像と画面を見比べたところ、フォントだけではなく文字色も変わっていた（以下のイシューで報告）

xlsx: MCP 経由で PNG 出力すると文字色・フォント・図形の位置が正しく再現されない
 #372  
https://github.com/ibisjp/ibis-office/issues/372



![alt text](docs/images/2026-12-03T13-22-22-813Z.png)

![alt text](docs/images/2026-12-03T13-22-45-700Z.png)

![alt text](docs/images/2026-12-03T13-23-01-411Z.png)

![alt text](docs/images/2026-12-03T13-23-40-923Z.png)

![alt text](docs/images/2026-12-03T13-23-58-110Z.png)

出力画像  
※画面とフォントだけではなく文字色も違う
![alt text](docs/images/2026-12-03T13-26-46-014Z.png)

画面  
![alt text](docs/images/2026-12-03T13-21-59-249Z.png)