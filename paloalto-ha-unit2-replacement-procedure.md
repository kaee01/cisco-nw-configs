# Palo Alto HA構成 2号機 交換手順書（PA-440）

対象：PA-440 × 2台、PAN-OS 11.1.6-h40、Active/Passive構成。
〈 〉内は実機に合わせて置き換えること。

## 状況と前提

- 1号機：Active、単独で正常稼働中。操作はSSH／GUIでよい。
- 旧2号機：**HA状態はUnknown**（Panorama上はActiveと表示されるが実状態ではない）。**SSH／GUIは使用不可**のため、旧機への操作はすべてコンソール（CLI）で行う。状態がUnknown＝正常なPassiveではないことが交換理由であり、旧機の撤去でフェイルオーバーは発生しない。
- **SCP／TFTPサーバは使用できない。** そのため旧機からの設定取得は、コンソールに表示されるコンフィグ全文をコピー＆ペーストでテキストファイル化する方法で行う（手順1-2）。
- 新2号機：**設定は手入力しない。** 手順1-2で取得したコンフィグファイルをインポートして復元する（手順4-2）。
- ライセンスとPAN-OS／コンテンツのバージョン合わせは事前に確認・対応済みのため、本手順には含めない。
- PA-440には専用HAポートはない。HA1／HA2は通常ポートをHA用に使う（この現場ではポート7＝HA1、ポート8＝HA2）。
- 1号機側の業務通信への影響はなし（手順6のフェイルオーバーテスト実施時を除く）。

---

## 0. 事前確認

1. 1号機でHA状態を確認する。

```
show high-availability all
show high-availability state
```

   - 1号機がActiveで単独稼働していること。
   - 旧2号機がUnknownであること（PanoramaのActive表示は実状態ではない）。
2. シリアル番号を記録する（旧機・新機とも）。

```
show system info
```

---

## 1. バックアップと旧機コンフィグの取得

### 1-1. 1号機（稼働機）のバックアップ

作業中の事故に備え、1号機の設定をローカルに保存する。

```
save config to backup-before-replace-〈日付〉.xml
configure
save device-state
exit
```

### 1-2. 旧2号機のコンフィグ取得 ※コンソールのみ・新機へのインポート元

ファイル転送が使えないため、コンソール表示をそのままテキスト化して取得する。

1. ターミナルソフトのログ保存（キャプチャ）を開始する。
2. コンソールで旧2号機にログインし、オペレーションモード（`>` プロンプト。コンフィグモードの場合は `exit` で戻る）で実行する。

```
show config running
```

3. 出力はXML形式で、以下の形をしている。この `<config>` から `</config>` までの全文をコピーし、テキストエディタに貼り付ける。

```
<config version="11.1" ...>
    （ここに旧2号機の設定内容がすべて入る）
</config>
```

4. 先頭のコマンド行・プロンプト行と、末尾のプロンプト行を取り除き、`<config ...>` で始まり `</config>` で終わる形だけが残るように整形して、ファイル名 `unit2-config.xml` として保存する。**このファイルが手順4-2のインポート元になる。**
5. ログ保存を停止する。

※ コンソールでもログインできない場合は取得不可。その旨を作業記録に残し、方式を再検討すること。

---

## 2. 配線の記録

**ケーブルを抜く前に必ず実施する。** 復旧時に同じ配線へ戻すための記録。

1. 旧2号機の現行配線を配線一覧に記録する。

| No | 自ポート | 接続先 | 用途 |
|----|---------|--------|------|
| 1 | MGMT | L3スイッチ Gi1/0/19 | 管理 |
| 2 | ポート7 | 1号機 ポート7 | HA1（Control Link） |
| 3 | ポート8 | 1号機 ポート8 | HA2（Data Link） |
| 4 | ポート4 | L3スイッチ Gi2/0/36 | データ |
| 5 | 電源 | 〈PDU〉 | 電源（ACアダプタ） |

2. ラック搭載位置（U数）も記録する。

---

## 3. 旧機の撤去（コンソールで実施）

旧2号機は状態Unknownのため、コマンドに応答しない可能性が高い。応答しなければ無理に操作せず、そのまま電源断で撤去してよい（1号機は単独Active稼働中のため影響なし）。

1. コマンドが通る場合のみ、HAから切り離してシャットダウンする。

```
request high-availability state suspend
request shutdown system
```

2. 配線一覧を確認しながらケーブルを抜き、ポート順に束ねる。
3. 旧機を取り外す。

---

## 4. 新2号機の準備とコンフィグのインポート（手元作業）

作業用端末を新機に直接つないで行う手元作業。本番ネットワークにはまだ接続しないため、この段階では他拠点からSSH／GUIで到達できなくて正常。
**管理IP等の事前設定は入れない。** インポートしたコンフィグのLoad＋Commitで、管理IPを含む設定一式が旧2号機の値に切り替わる（通常、再起動は不要）。

1. 作業用端末を接続し、ログインする（コンソールケーブル接続、またはMGMTポートに端末を直結して初期IP 192.168.1.1 のGUIでもよい。初期認証情報 admin / admin。バージョンにより異なる場合あり。パスワード変更を求められたら変更する）。
2. コンフィグファイルをインポートして読み込む。
   1. GUI（Device > Setup > Operations > Import named configuration snapshot）で `unit2-config.xml` を取り込む。
   2. 取り込んだコンフィグを読み込んでCommitする（GUIの Load named configuration snapshot でも、CLIでもよい）。

```
configure
load config from unit2-config.xml
commit
exit
```

   - ホスト名・管理IP・HA設定を含む旧2号機の設定一式が入る。Commitの時点で管理IPが旧2号機の値に切り替わり、GUIセッションは切断される（正常）。
3. インポート結果を確認する（切り替わった管理IPへのGUIで）。

```
show system info
show high-availability state
```

   - HA状態が **Initial**（ピア未検出）であること。この状態ではトラフィックを転送しない。
4. 単独でActiveになるのを防ぐため、Suspendedにする（コンソールで実施）。

```
request high-availability state suspend
show high-availability state
```

   - 状態が **Suspended** であること。Suspendedの間はトラフィックを転送せず、単独でActiveにもならない。

---

## 5. 設置・配線（Suspendedのまま、MGMTのみ先に接続）

手順4が終わってから実施する。**新機はSuspendedのまま作業する**ため、単独でActiveになることはなく、時間に追われる手順にはならない。

1. 新機をラックの同じ位置に搭載する。
2. 電源とコンソールを接続し、電源を入れる。起動完了をコンソールで確認する。
3. HA状態を確認する。再起動でSuspendedが解除されていた場合は、再度Suspendedにする。

```
show high-availability state
request high-availability state suspend
```

4. MGMTを配線一覧どおり接続する（L3スイッチ Gi1/0/19）。本番の管理ネットワークにつながるため、以降は他拠点からもSSH／GUIで到達可能になる。
   - データリンクとHAケーブルはまだ接続しない（手順6で順に接続する）。

---

## 6. HAケーブル接続と同期確認（Suspendedのまま進める）

Suspendedのままでも、HA1を接続すればConfig Syncは進む。Active／Passiveの役割が決まるのは、手順6-4のfunctional（解除）操作の時である。

1. HA1（ポート7）を接続する。
2. Config Syncの完了を確認する。

```
show jobs all
show high-availability all | match "Running Configuration"
```

   - Running Configuration が **synchronized** であること。
   - 同期していない場合は、1号機から `request high-availability sync-to-remote running-config` で手動同期する。
3. HA2（ポート8）を接続する。
4. Suspendedを解除し、Passiveになることを確認する。

```
request high-availability state functional
show high-availability state
show high-availability state-synchronization
```

   - 1号機：Active / 新2号機：Passive であること。
   - セッション同期（state-synchronization）が進んでいること。
5. データリンク（ポート4）を配線一覧どおり接続し、リンクアップを確認する。

```
show interface all
```

---

## 7. 動作確認

1. 業務通信とルーティングを確認する。

```
show routing route
show session all
```

2. システムログに異常がないことを確認する。

```
show log system
```

3. フェイルオーバーテスト（実施可能な場合のみ。**瞬断が発生するため事前に関係者へ周知すること**）。

```
（1号機で）request high-availability state suspend
```

   - 新2号機がActiveに昇格し、業務通信が継続することを確認する。

```
（1号機で）request high-availability state functional
```

   - 1号機がActive、新2号機がPassiveに戻ることを確認する。

---

## 8. 作業後処理

1. 最終状態のConfigを両機で保存する（手順1-1と同じ）。
2. 配線一覧・機器管理台帳を新シリアル番号に更新する。Panorama上のデバイス登録も新シリアルへ更新する。
3. 旧機は設定情報が残っているため、必要に応じて工場出荷時リセットをしてから返却・廃棄する。

---

## トラブル時の確認ポイント

- **インポート／Load／Commitが失敗する**：ファイル整形ミス（`<config>` の前後に余分な行が残っていないか）、別機種のコンフィグでないか。
- **新機が単独でActiveになってしまう**：Suspendedにし忘れた可能性。直ちにデータリンクを外し、手順5の順序（Suspendedにしてから配線）でやり直す。
- **Config Syncが終わらない／失敗する**：1号機で手動再同期を試す。

```
request high-availability sync-to-remote running-config
```

  その他：HA1の疎通不良（IP／ネットマスク／ケーブル）、Group IDの不一致。
- **HAが組めない**：両機ともPA-440か、HA1/HA2の配線ミスがないか。
