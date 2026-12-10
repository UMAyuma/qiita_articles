---
title: 色々なライフサイクル
tags:
  - AdventCalendar
  - ソフトウェア開発
  - Security
  - sdlc
  - ライフサイクル
private: false
updated_at: '2026-12-07T07:08:59+09:00'
id: af8c21eec36cf1560ea4
organization_url_name: null
slide: false
ignorePublish: false
posting_campaign_uuid: null
agreed_posting_campaign_term: false
---

本記事は[WOLF VILLAGE Advent Calendar 2026](https://qiita.com/advent-calendar/2026/wolf_village)の2026年12月07日の記事です。

# はじめに

社会に出て約1年が経過しようとしているUMA(ゆーま)です。
業務を進めるにあたって様々なドキュメントを読んでいると「ライフサイクル」がよく出てくると感じました。
そこでIT業界におけるライフサイクルにはどのようなものがあるのかを調査しました。

# 開発・運用に関わるライフサイクル

## システムライフサイクル(SLCP)

ハードウェア、ソフトウェア、人、運用手順を含む、一般的なシステム開発全体のライフサイクルとしてどのように進めていくかを示したものです。
[ISO/IEC/IEEE 15288:2023](https://www.iso.org/standard/81702.html)ではconception(構想) -> development(開発) -> production(製造) -> utilization(利用) -> support(サポート) -> retirement(廃棄)を定義しています。

```mermaid
flowchart LR
    conception[構想] --> development[開発]
    development[開発] --> production[製造]
    production[製造] --> utilization[利用]
    utilization[利用] --> support[サポート]
    support --> retirement[廃棄]
```

## ソフトウェア開発ライフサイクル(SDLC)

SDLC(Software Development Life Cycle)はアプリケーションやライブラリのライフサイクルを示したものです。国際規格として[ISO/IEC/IEEE 12207:2026](https://www.iso.org/standard/90219.html)では、要求 -> 設計 -> 検証・保守 -> 廃止

詳しい解説は文書本文または[IPA 国際規格SLCP：システム＆ソフトウェアのライフサイクル・プロセス](https://www.ipa.go.jp/digital/kaihatsu/slcp/index.html)をご覧ください。

https://www.iso.org/standard/90219.html

https://www.ipa.go.jp/digital/kaihatsu/slcp/index.html

## セキュア開発(Secure SDLC)

SSDF(Secure Software Development Framework)は[NIST SP800-218](https://csrc.nist.gov/pubs/sp/800/218/final)で示されているセキュア開発のためのフレームワークです。
このフレームワークでは実行するべきことを4つのグループに分け、プラクティスとタスクで示しています。

| グループ | プラクティス |
|---|---|
| 1. 組織の準備(PO) | 1.1 ソフトウェア開発のセキュリティ要件を定義 |
|                   | 1.2 役割と責任を決定 |
|                   | 1.3 支援ツールチェーンを実装 |
|                   | 1.4 ソフトウェアセキュリティチェックの基準を定義し使用 |
|                   | 1.5 ソフトウェア開発のためのセキュアな開発環境を提供し維持 |
| 2. ソフトウェアの保護(PS) | 2.1 全ての形式のコードを不正アクセスや改ざんから保護|
|                           | 2.2 ソフトウェアリリースの完全性を検証する仕組みを提供 |
|                           | 2.3 各ソフトウェアリリースをアーカイブして保護 |
| 3. 安全性の高いソフトウェアを作成する(PW) | 3.1 セキュリティ要件を満たしセキュリティリスクを軽減するソフトウェアを実装 |
|                                           | 3.2 ソフトウェア設計をレビューしセキュリティ要件とリスク情報への準拠を検証 |
|                                           | 3.3 機能を複製するのではなく、可能な限り既存のセキュリティ対策済みソフトウェアを再利用 |
|                                           | 3.4 セキュアコーディングプラクティスに従ってソースコードを作成 |
|                                           | 3.5 コンパイル、インタプリタ、ビルドの各プロセスを設定して、実行可能ファイルのセキュリティを向上 |
|                                           | 3.6 脆弱性を特定し、セキュリティ要求事項への準拠を検証するために、人間の読むことができるコードをレビューし、解析 |
|                                           | 3.7 脆弱性を特定し、セキュリティ要件への準拠を検証するため実行可能コードをテスト |
|                                           | 3.8 ソフトウェアをデフォルトで安全な設定にする |
| 4. 脆弱性に対応する(RV) | 4.1 継続的に脆弱性を特定し確認 |
|                         | 4.2 脆弱性の評価、優先順位付け、修正 |
|                         | 4.3 脆弱性を分析し、その根本原因を特定 |

表では省略しましたが、プラクティスをさらに分解したタスク、想定する実装例とそれぞれの参考文献もまとめられています。

### 参考

https://www.saj.or.jp/uploads/ckfinder/Commitee/cybersec/SSDF/SP800-218JapaneseTranslation.pdf

https://www.pwc.com/jp/ja/knowledge/column/awareness-cyber-security/ssdf.html

https://note.com/nikinusu318/n/nd00cfe3b2749

https://www.meti.go.jp/shingikai/mono_info_service/sangyo_cyber/wg_seido/wg_bunyaodan/software/pdf/015_s01_00.pdf

## リリースデプロイ

[GoogleのSREs(Site Reliability Engineers)について解説しているエッセイ](https://sre.google/sre-book/table-of-contents/)があります。
第8章の[リリースエンジニアリング](https://sre.google/sre-book/release-engineering/)という章で継続的なビルドとデプロイメントを行うためのソフトウェアライフサイクルを開発したフレームワークとともに紹介しています。

```mermaid
flowchart LR
    branching[分岐] --> building[ビルド]
    building --> testing[テスト]
    testing --> packaging[パッケージ]
    packaging --> deployment[デプロイ]
```

それぞれでは次のようなことを行います:

| 工程 | 何をするか |
|---|---|
| 1. 分岐 | メインブランチからリリース用ブランチを作成して修正など対象の変更のみを取り込む |
| 2. ビルド | 選んだソースコードから実行ファイルを作成。コンパイラや依存ライブラリを固定し再現可能な状態にする |
| 3. テスト | リリース用ブランチでテストを実行し、テストが通ることを確認 |
| 4. パッケージ | ビルド成果物をパッケージにまとめバージョンをつけて署名。成果物は独立した環境で再度テスト |
| 5. デプロイ | サービスのリスクに応じて展開 |

SREsについてはO’Reillyで[セキュアで信頼性のあるシステム構築 ―Google SREが考える安全なシステムの設計、実装、保守](https://amzn.asia/d/04IGI9cd)でさらに深めることができます。

# データ・資産・セキュリティに関わるライフサイクル

## データライフサイクル

社内データだろうがサービスで扱うデータであろうが、データの生成から破棄まで耐用年数や保存する国によって正しく管理する必要があります。
[IBMがデータライフサイクル管理](https://www.ibm.com/jp-ja/think/topics/data-lifecycle-management)についてまとめており、5つのフェーズに分けて整理しています:

| フェーズ | 概要 |
|---|---|
| 1. データの作成・収集 | アプリケーション、IoT機器、フォームへの入力などからデータを収集するフェーズ |
| 2. データの保存 | 収集したデータを保存するフェーズ。データの構造化の決定や機密データの要件を満たす要件整理を行う。さらに冗長性の確保も行う |
| 3. データの共有と使用 | ビジネスでデータを使うフェーズ。目的に応じて共有先や利用先の決定を行う |
| 4. データのアーカイブ | 一定期間利用しなくなったデータをアーカイブしておくことで監査や調査の時に利用することができる |
| 5. データの削除 | 不要になったデータや保管期間を過ぎたデータをアーカイブから削除するフェーズ |

よくCTFに参加している人にはフラグという形で見えなくなっているデータなので、CTFに飽きてきたらもう一歩進んだデータ管理やプライバシーリスクといった領域を学んでみると面白いかもしれません。
また、データの削除については面白い話がたくさんあるのでぜひ調べてみてください(例としては、[HDDの不適切な削除によるデータ復元](https://news.mit.edu/2003/diskdrives-0129)や[退会したはずのサービスにデータが残ってしまい情報漏洩のデータに含まれてしまった例](https://fs2.magicalir.net/tdnet/2026/9278/20261016552215.pdf)などがあります)。

## 暗号鍵ライフサイクル

通信の安全性を一身に背負っている暗号ですが、鍵管理を適切に行わなければ数学的に安全でも実装や運用でミスがあれば、攻撃者に突かれてしまいます。
[NIST SP800-57](https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-57pt1r5.pdf)は暗号鍵管理について推奨事項を示した文書です。
ここで示されている鍵のライフサイクルは次になります:

| フェーズ | 内容 |
|---|---|
| 1. 運用前フェーズ | 鍵の生成、登録、配布を行うフェーズ。実際に利用できるのは次のフェーズから |
| 2. 運用フェーズ | 鍵を有効化して、暗号化や署名など定められた用途に利用するフェーズ |
| 3. 運用後フェーズ | 通常利用はできないがデータの復号や署名検証のためのアクセスは可能なフェーズ |
| 4. 破棄フェーズ | 鍵を無効化して利用できなくする、または完全に削除するフェーズ |

このフェーズを一から順にたどっていくのではなく、鍵が不要になった場合や危殆化した場合などは運用前フェーズから破棄フェーズへ遷移するなど、鍵の状態によって遷移状態が変わっていきます。

```mermaid
flowchart LR
    pre-operational[運用前] --> operational[運用]
    operational --> post-operational[運用後]
    post-operational --> destroyed[破棄]
    pre-operational --> post-operational
    pre-operational --> destroyed
```

## TLS証明書ライフサイクル

証明書の自動更新プロトコルであるACME(Automatic Certificate Management Environment)の中でTLS証明書のライフサイクルを示しています。
公開用Webサーバーのドメイン認証証明書では、証明書の申請、ドメインの検証、証明書の発行・取得、サーバーへの配置を行い、期限が切れる前に更新を行い、不要になれば失効手続きを行います。

```mermaid
flowchart LR
    apply[申請] --> verify[検証]
    verify --> issuance[発行・取得]
    issuance --> put[配置]
    put --> update{更新?}
    update -- Yes --> apply
    update -- No  --> revocation[失効]
```

処理の名前の通りなので細かいことは書きませんが、暗号化通信が当たり前の世の中なのでこのライフサイクルは知っておいて損はないと思います。
詳しいことは[RFC8555](https://datatracker.ietf.org/doc/html/rfc8555)に書いてありますので、AIとともに読んでいくといいでしょう。

https://datatracker.ietf.org/doc/html/rfc8555

# AIに関わるライフサイクル

## AIシステムライフサイクル

OECDがAIシステムの評価ポリシー作成を助けるための分類フレームワークを策定しています。

https://www.oecd.org/en/publications/oecd-framework-for-the-classification-of-ai-systems_cb6d9eca-en.html

その中でAIシステムの特性や相互作用の主要な側面をライフサイクルにして整えています。
分類としては次のようになっています:

![oecd_ai_system_lifecycle.drawio.png](https://qiita-image-store.s3.ap-northeast-1.amazonaws.com/0/3638216/3339d316-be3a-47e6-9e74-1bbf37597b85.png)

それぞれの役割としては次のようになっています:

| ライフサイクルステージ | 内容 |
|---|---|
| コンテキスト | 法的・規則的要件および倫理的配慮に照らしてシステムを文書化。AIシステムを運用し影響を継続的に評価 |
| データと入力 | コンテキストに沿ったデータ収集と検証を行い、メタデータと特性を文書化 |
| AIモデル     | アルゴリズムの作成・選択、モデルの訓練を行い、出力の妥当性を検証 |
| タスクと出力 | 試験運用、互換性の確認、コンテキスト遵守の検証、ユーザー体験の評価 |
| 人と地球     | システム / 技術を活用し、影響を監視・評価 |

これを元にNIST AI RMF 1.0ではAI開発によるリスク管理についてまとめている。

https://nvlpubs.nist.gov/nistpubs/ai/nist.ai.100-1.pdf

# 最後に

今回の調査ではできるだけ数を増やして概要のみをまとめました。
それぞれ深掘りをしていくと面白い発見があるので、ぜひ読んでみましょう(AIに補助してもらうのはアリ派です)。
特に学生の方はこのような仕組みを知ることで学んでいる技術が広がり深まるので読んでみることを推奨します。

