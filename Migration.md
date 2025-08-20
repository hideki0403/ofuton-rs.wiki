# ofuton v1からの移行方法
セットアップが済んでいない場合はセットアップを行ってください  

## bucketの移行
実行時に引数に`migration <PATH_TO_OLD_DIR>`を付けることで、v1からbucketを移行できます。
```bash
$ ./ofuton-rs migration ../ofuton-v1/bucket
```
> [!NOTE]
> 移行はマシンスペックに依存します (特にi/o)  
> 参考として、SynologyのNAS DS220j (CPU: Realtek RTD1296 1.4GHz / RAM: 512MB) 上で約60万ファイルを移行した際には2時間30分ほどかかりました。  

## ファイル情報のインポート (任意)
Misskeyのデータベースからファイル情報をインポートすることで、移行を行ったファイルの正確なmime-typeとファイル名を提供できるようになります。  
> [!TIP]
> インポートをしなかった場合でも問題なく動作しますが、zipなどの一部ファイルをダウンロードする際に拡張子が不明なファイルとなってしまったり、ファイル名がランダムな文字列 (`1b57d219-e82f-4f99-a389-3decc1527eb4.png`) になってしまいます。

### Misskeyのデータベースからファイル情報のtsvファイルを出力する
```bash
psql misskey -t -c 'SELECT name, type, url FROM drive_file WHERE "userHost" IS NULL' -A -F $'\t' > drive_file.tsv
```

### インポートする
インポートにも時間がかかります (約30万ファイルで3時間ほど)
```bash
$ ./ofuton-rs import ./drive_file.tsv
```
> [!TIP]
> 使用しているデータベースがpostgresの場合は、他の端末からインポートすることも可能です。  
> マシンスペックが十分でない場合や、ダウンタイムをなるべく短くしたい状況下で有用です。  
> <img width="481" height="201" alt="名称未設定ファイル drawio" src="https://github.com/user-attachments/assets/c806f8a3-310b-4579-a335-7d2c3228b43a" />
