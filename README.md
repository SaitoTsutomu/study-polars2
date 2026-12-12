# Polars100+ノック

## はじめに

これはPolars 2.0.0の知識を網羅的に確認するための100問超の演習です。

https://docs.pola.rs/

次の関数を扱っています。

https://github.com/SaitoTsutomu/study-polars2/blob/master/notebooks/index.md

## 準備

`uv`をインストールしてください。

https://docs.astral.sh/uv/

リポジトリ一式をダウンロードして解凍してください。

```
curl -L -o study-polars2.zip https://github.com/SaitoTsutomu/study-polars2/archive/refs/heads/master.zip
unzip study-polars2.zip
cd study-polars2-master
```

## 演習開始

演習用のオリジナルファイルは、`notebooks/study_polars2.ipynb`です。
次のコマンドを実行すると、このファイルを`work/study_polars2.ipynb`にコピーし、`work`ディレクトリでJupyterが起動します。

```
uv run study-polars2
```

※ `work/study_polars2.ipynb`が存在する場合はコピーしません。2回目以降は続きから学習できます。もし、新規に始めたい場合は、`uv run study-polars2 --new`としてください。

`study_polars2.ipynb`を開いて学習を始めてください。

### 手順

* 青いセルの説明を読む
* 白いセルに問題の解答を書く
* 黄色いセルを実行して確認する

セル内でしか使わない変数は、`_`で始まります。

## 進捗

下記のコマンドで、進捗を確認できます。

```sh
uv run notebooks/status.py
```

## 復習

復習したい問題のセルに「review」タグを付けてください。
「review」タグは、右上のProperty inspectorのAdd Tagで追加・削除可能です。

下記のコマンドで、復習したい問題を抜き出すことができます。

```sh
uv run notebooks/make_review.py
```

抜き出した問題が依存しているオブジェクトがあれば、そのオブジェクトの生成を問題に含めてください。

## ベンチマーク問題

以下では生成AIのベンチマーク問題として本リポジトリを題材にしています。
また各問題は単独で解けるようにアレンジしています。

https://github.com/SaitoTsutomu/benchmark-tools

## 参考

https://github.com/SaitoTsutomu/study-polars2

https://qiita.com/SaitoTsutomu/items/1a19dd484c88b77a4f2a
