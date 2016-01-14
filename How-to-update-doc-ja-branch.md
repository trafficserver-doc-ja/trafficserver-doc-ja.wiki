apache/trafficserver リポジトリの変更に追従するために trafficserver-doc-ja/trafficserver リポジトリの doc-ja ブランチを更新する際の手順です。

## 1) Issue を立てる
trafficserver-doc-ja/trafficserver-doc-ja リポジトリに作業用の Issue を立てます。
ex: Summer 2015 Update PO files

## 2) master を最新の状態に更新
```
$ git checkout master
$ git pull --ff-only upstream master
```

## 3) doc-ja を最新の状態に更新
```
$ git checkout doc-ja
$ git pull --ff-only origin doc-ja
```

## 4) doc-ja に master をマージ
```
$ git merge master
```

## 5) PO ファイルを整形
```
$ cd doc
$ find . -name "*.po" -exec msgcat -w 78 -o {} {} \;
```

## 6) PO ファイルの更新前の状態を一旦コミット
```
$ git commit -a -m 'Doc: Format po files'
```

## 7) PO ファイルを更新
```
$ sphinx-build -b gettext . _build/locale/pot
$ sphinx-intl update -p _build/locale/pot/ -d locale -l ja
```

## 8) 更新後の PO ファイルを整形
```
$ find . -name "*.po" -exec msgcat -w 78 -o {} {} \;
```

## 9) 更新、追加された PO ファイルを add
```
$ git add <更新、追加された PO ファイル>
```

## 10) 更新をコミット
```
$ git commit -m 'Doc: Update po files'
```

## 11) Pull-Request

ここまでの差分を Pull-Request して Review & Merge

## 12) 修正が必要な PO ファイルの洗い出し

9) のコミットの差分を確認し、行番号以外に変更があった PO ファイルを 1) のチケットにチェックリストとしてコメント。

## 13) 各 PO ファイルの修正

修正の Pull-Request から 1) のチケットを参照すること。

# TODO
- 自動化 (https://github.com/trafficserver-doc-ja/trafficserver-doc-ja/issues/11)