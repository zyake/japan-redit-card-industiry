# ICカード（スマートカード）技術 総合調査レポート

> 作成日: 2025年  
> 本レポートは公開情報に基づく技術調査であり、各事実に出典リンクを付記しています。

---

## 目次

1. [ICカードの発明の歴史](#1-icカードの発明の歴史)
2. [フランスのCarte Bancaire B0M4 — 世界初のスマート決済カード](#2-フランスのcarte-bancaire-b0m4--世界初のスマート決済カード)
3. [ICチップの物理的構造](#3-icチップの物理的構造)
4. [ISO/IEC 7816規格の詳細（接触型ICカード）](#4-isoiec-7816規格の詳細接触型icカード)
5. [ISO/IEC 14443規格の詳細（非接触型ICカード・NFC）](#5-isoiec-14443規格の詳細非接触型icカードnfc)
6. [ICカードのセキュリティメカニズム](#6-icカードのセキュリティメカニズム)
7. [SDA・DDA・CDAの技術的違い](#7-sdaddacdaの技術的違い)
8. [ICカードOS（Java Card・MULTOS等）](#8-icカードosjava-cardmultos等)
9. [日本におけるICカードの展開](#9-日本におけるicカードの展開)
10. [接触型ICカードと非接触型ICカードの技術比較](#10-接触型icカードと非接触型icカードの技術比較)
11. [ICカードの製造プロセス](#11-icカードの製造プロセス)

---

## 1. ICカードの発明の歴史

### 1.1 技術的起源 — シリコン集積回路

ICカードの基盤となるシリコン集積回路（IC）チップは、1959年にFairchild SemiconductorのRobert Noyceによって発明された。この発明が、1960年代後半にプラスチックカードへICを組み込むというアイデアにつながった。([出典: Wikipedia - Smart card](https://en.wikipedia.org/wiki/Smart_card))

### 1.2 Helmut Gröttrup（ヘルムート・グレットルップ）の貢献

ICカードの概念を最初に提案したのは、ドイツの技術者Helmut Gröttrup（1916年2月12日 – 1981年7月4日）である。Gröttrupは第二次世界大戦中、Wernher von Braunの下でV-2ロケット計画に従事し、戦後はソ連のロケット開発にも関わった人物である。

- **1967年2月**: Gröttrupは西ドイツにおいて、半導体デバイスに基づく改ざん防止型識別スイッチの特許（DE1574074）を出願した。これはプラスチックキャリアにICチップを組み込むという画期的なアイデアであった。
- **DE1574075**: 同時に出願されたこの特許は、誘導結合による非接触通信を記述しており、後のNFC（近距離無線通信）やRFID技術の基礎となった。
- ドイツ特許商標庁（DPMA）は、これらの特許出願をスマートカードの発明として公式に認定している。

([出典: Wikipedia - Helmut Gröttrup](https://en.wikipedia.org/wiki/Helmut_Gr%C3%B6ttrup))  
([出典: DPMA - Chipkarte Helmut Gröttrup](https://en.wikipedia.org/wiki/Helmut_Gr%C3%B6ttrup#Invention_of_the_smart_card))

### 1.3 Jürgen Dethloff（ユルゲン・デトロフ）の貢献

Jürgen Dethloff（1924年5月12日 – 2002年12月31日）はドイツの発明家・技術者であり、Gröttrupと共同でスマートカードを発明した。

- **1968年9月**: DethloffはGröttrupと共に、まずオーストリアで特許（AT287366）を出願した。
- **1969年**: 米国（US3641316、US3678250）、英国、西ドイツなど各国で後続の特許を出願した。
- **1976年**: Dethloffは「秘密」と呼ばれる既知の要素をゲートユーザー識別に導入した（USP 4105156）。
- **1997年**: Rudolf-Diesel-Medaille（ルドルフ・ディーゼル・メダル）を受賞した。

([出典: Wikipedia - Jürgen Dethloff](https://en.wikipedia.org/wiki/J%C3%BCrgen_Dethloff))

### 1.4 Roland Moreno（ローラン・モレノ）の貢献

Roland Moreno（1945年6月11日 – 2012年4月29日）はフランスの発明家であり、「スマートカードの父」として広く知られている。

- **1974年3月25日**: Morenoは自身の会社Innovatronを通じて、セキュアメモリカードの特許を出願した。当初のコンセプトは印章指輪（シグネットリング）型であったが、実用性の観点からカード型に変更された。
- Morenoは29歳の時にこの特許を出願し、後に「la carte à puce（ICカード）」と呼ばれるようになった。
- 1975年頃に最初のスマートカードプロトタイプを作成した。チップはまだ小型化されておらず、マイクロチップの各ピンが銅コネクタで外部と接続されていた。

([出典: The Guardian - Roland Moreno obituary](https://theguardian.com/technology/2012/apr/30/roland-moreno))  
([出典: Heise - 43 patents and a signet ring](https://www.heise.de/en/background/Zahlen-bitte-43-patents-and-a-signet-ring-the-development-of-the-smart-card-9871149.html))  
([出典: Google Arts & Culture - Roland Moreno](https://artsandculture.google.com/story/roland-moreno-s-ubiquitous-invention-archives-moreno/IgVxBPG64UEjJw?hl=en))

### 1.5 その他の重要な貢献者

| 年 | 人物/組織 | 貢献 |
|---|---|---|
| 1970年3月 | 有村邦孝（日本） | プラスチックカードへのIC組み込みに関する特許を出願 |
| 1971年5月 | Paul Castrucci（IBM） | 「Information Card」と題する米国特許を出願 |
| 1977年 | Michel Ugon（Honeywell Bull） | 2チップ構成の最初のマイクロプロセッサ搭載スマートカードを発明 |
| 1978年 | Michel Ugon | 自己プログラム可能な1チップマイクロコンピュータ（SPOM）を特許取得 |
| 1979年 | Giesecke & Devrient | 最初のスマートカードを製造（最終的に標準化されたID-1サイズ、8パッドの接触エリア） |

([出典: Wikipedia - Smart card](https://en.wikipedia.org/wiki/Smart_card))


---

## 2. フランスのCarte Bancaire B0M4 — 世界初のスマート決済カード

### 2.1 背景 — フランスの決済カード事情

フランスは世界に先駆けてスマートカード技術を決済システムに導入した国である。

- **1971年**: Carte Bleue（フランスの大手銀行が使用する決済カード）に磁気ストライプが搭載され、暗証番号の使用が可能になった。
- **1984年**: CB GIE（Groupement des Cartes Bancaires）が設立された。Carte Bleueの6つの創設銀行に加え、Crédit AgricoleとCrédit Mutuelが参加した。フランスは全国規模のスマートカード決済システムの実装を開始した。

([出典: BNP Paribas History - Smart cards](https://histoire.bnpparibas/en/smart-cards-a-french-invention-that-revolutionised-payments-12-before-the-chip/))

### 2.2 B0M4プロトコルとCarte Bancaire

- **1986年**: フランスのCarte Bancaireシステムは、B0M4（B-zero-M-four）と呼ばれるプロトコルを採用した。これは世界初の大規模なスマートカード決済システムの一つである。
- フランスは世界で初めて、銀行に関係なくすべてのATMを相互接続した国となった。
- **1992年**: すべてのCB（Carte Bancaire）カードがスマートカードとなった。フランスは磁気ストライプカードと署名認証に代わり、スマートカードとPIN認証を主流にした最初の国である。

([出典: Wikipedia - CB Bank Card Group](https://en.wikipedia.org/wiki/CB_Bank_Card_Group))  
([出典: BNP Paribas History - Smart cards across the world](https://histoire.bnpparibas/en/smart-cards-a-french-invention-that-revolutionised-payments-22-across-the-world/))

### 2.3 テレフォンカードからの発展

スマートカードの最初の大量使用は、1983年にフランスの公衆電話（Télécarte）での支払い用テレフォンカードとしてであった。この成功がフランスの銀行業界におけるスマートカード採用を後押しした。

### 2.4 EMV規格への発展

- **1993年**: MasterCard、Visa、Europayが共同でスマートカード仕様の開発に合意した。
- **1994年**: EMV（Europay, MasterCard, Visa）システムの最初のバージョンがリリースされた。
- **1998年**: 仕様が安定化した。
- フランスのB0M4プロトコルの経験は、後のEMV規格の策定に大きな影響を与えた。

([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

---

## 3. ICチップの物理的構造

### 3.1 基本構成

ICカードは通常、以下の要素で構成される：

```
┌─────────────────────────────────────────┐
│  プラスチックカード本体（PVC/PET/PC）     │
│  ┌───────────┐                          │
│  │ コンタクト │  ← 金メッキ接触パッド     │
│  │   パッド   │                          │
│  └─────┬─────┘                          │
│        │                                │
│  ┌─────┴─────┐                          │
│  │  ICチップ  │  ← シリコンダイ          │
│  │ (モジュール)│                          │
│  └───────────┘                          │
│                                         │
│  [アンテナコイル] ← 非接触型の場合       │
│                                         │
└─────────────────────────────────────────┘
```

### 3.2 コンタクトパッド

ISO/IEC 7816-2に準拠した8つの金属パッドが定義されている：

| ピン番号 | 名称 | 説明 |
|---------|------|------|
| C1 | VCC | 電源供給電圧（+5V または +3.3V DC） |
| C2 | RST | リセット信号（カードのマイクロプロセッサをリセット） |
| C3 | CLK | クロック信号（データ通信タイミングの基準） |
| C4 | AUX1 | アプリケーション固有（USBインターフェース等） |
| C5 | GND | グランド（基準電圧） |
| C6 | VPP | プログラミング電圧（旧規格）/ SPU（標準/独自用途） |
| C7 | I/O | シリアル入出力（半二重通信） |
| C8 | AUX2 | アプリケーション固有（USBインターフェース等） |

接触面積は約1平方センチメートルで、金メッキされた接触パッドで構成される。カードをリーダーに挿入すると、これらのパッドが電気的接続を提供する。

([出典: Wikipedia - ISO/IEC 7816](https://en.wikipedia.org/wiki/ISO/IEC_7816))  
([出典: CardWerk - Smart Card Technology](https://cardwerk.com/smart-card-technology/))

### 3.3 マイクロプロセッサ

スマートカードのマイクロプロセッサは以下の機能を持つ：

- **CPU（中央処理装置）**: プログラムの実行を担当。8ビットまたは16ビット、近年は32ビットプロセッサも使用される。
- **暗号コプロセッサ**: RSA、ECC、AES、3DES等の暗号演算を高速に実行する専用ハードウェア。
- **I/Oコントローラ**: データフローの管理を担当。
- **セキュリティロジック**: 不正アクセスの検出と防止。

([出典: Scribd - Understanding Smart Card Technology](https://www.scribd.com/document/322038632/Smart-Card))

### 3.4 メモリ構成

| メモリ種別 | 容量（典型値） | 用途 |
|-----------|--------------|------|
| **ROM**（読み取り専用メモリ） | 32KB〜384KB | OS、固定プログラムの格納 |
| **RAM**（ランダムアクセスメモリ） | 1KB〜16KB | 一時的なデータ処理、作業領域 |
| **EEPROM/Flash** | 32KB〜1MB | アプリケーション、ユーザーデータ、鍵の格納（書き換え可能） |

- **ROM**: 製造時にプログラムが書き込まれ、変更不可。カードOSの基本コードを格納する。
- **RAM**: 電源供給中のみデータを保持する揮発性メモリ。処理中の一時データに使用される。
- **EEPROM**: 電源がなくてもデータを保持する不揮発性メモリ。アプリケーションデータや暗号鍵を格納する。書き換え回数に制限がある（通常10万〜100万回）。

([出典: SSH Academy - Smart Card Authentication](https://www.ssh.com/academy/getting-started-with-smart-card-authentication-for-business-systems))

### 3.5 カード本体の材質

スマートカードは通常、以下の素材で製造される：

- **PVC（ポリ塩化ビニル）**: 最も一般的な素材
- **PET（ポリエチレンテレフタレート）**: 環境に優しい代替素材
- **ABS（アクリロニトリルブタジエンスチレン）**: 耐衝撃性に優れる
- **ポリカーボネート（PC）**: 高耐久性が求められるIDカード等に使用

カードの標準サイズはISO/IEC 7810のID-1規格に準拠し、85.60mm × 53.98mm × 0.76mmである。

([出典: Wikipedia - Smart card](https://en.wikipedia.org/wiki/Smart_card))


---

## 4. ISO/IEC 7816規格の詳細（接触型ICカード）

### 4.1 概要

ISO/IEC 7816は、接触型ICカード（スマートカード）に関する国際規格であり、ISO（国際標準化機構）とIEC（国際電気標準会議）が共同で管理している。ISO/IEC JTC 1（合同技術委員会1）/ SC 17（小委員会17）によって開発されている。

([出典: Wikipedia - ISO/IEC 7816](https://en.wikipedia.org/wiki/ISO/IEC_7816))

### 4.2 規格の各パート

| パート | 名称 | 初版年 | 最新版 | 内容 |
|-------|------|--------|--------|------|
| Part 1 | 物理的特性 | 1987年 | 2011年 | カードの物理的特性（ISO/IEC 7810を参照し、機械的強度等を規定） |
| Part 2 | 接触の寸法と位置 | 1988年 | 2007年 | 8ピン（または6ピン）インターフェースの寸法と位置を定義 |
| Part 3 | 電気インターフェースと伝送プロトコル | 1989年 | 2006年 | T=0（キャラクタレベル）、T=1（ブロックレベル）プロトコル、電圧仕様（5V/3.3V/1.8V） |
| Part 4 | 交換のための構成、セキュリティ、コマンド | 1995年 | 2020年 | APDUプロトコル、ファイル構造、セキュリティアーキテクチャ、セキュアメッセージング |
| Part 5 | アプリケーションプロバイダの登録 | 1995年 | 2004年 | アプリケーション識別子（AID）の使用方法と登録手順 |
| Part 6 | 交換のための業界間データ要素 | 1996年 | 2023年 | データ要素（DE）の識別子、名称、形式、コーディング |
| Part 7 | SCQL用業界間コマンド | 1999年 | — | 構造化カードクエリ言語のコマンド |
| Part 8 | セキュリティ操作のコマンドとメカニズム | 1995年 | 2021年 | 暗号操作のための業界間コマンド（デジタル署名、証明書、非対称鍵） |
| Part 9 | カード管理コマンド | 1995年 | 2017年 | ファイルの作成・削除等のカード管理コマンド |
| Part 10 | 同期カードの電子信号とATR | 1999年 | — | 同期伝送カードの電力・信号構造 |
| Part 11 | バイオメトリクスによる本人確認 | 2004年 | 2017年 | 生体認証データの構造とオンカード照合 |
| Part 12 | USB電気インターフェース | 2005年 | — | USB-ICCの動作条件、USBディスクリプタ、データ転送 |
| Part 13 | マルチアプリケーション環境でのアプリケーション管理 | 2007年 | — | マルチアプリケーション環境でのコマンド |
| Part 15 | 暗号情報アプリケーション | 2004年 | 2016年 | PKCS#15 v1.1に基づく暗号情報のASN.1構文と形式 |

### 4.3 APDUプロトコル（Part 4）

APDU（Application Protocol Data Unit）は、スマートカードとリーダー間のコマンド/レスポンスの基本単位である。

**コマンドAPDU構造:**

```
┌─────┬─────┬─────┬─────┬──────┬──────────┬──────┐
│ CLA │ INS │ P1  │ P2  │  Lc  │   Data   │  Le  │
│(1B) │(1B) │(1B) │(1B) │(1-3B)│ (可変長) │(1-3B)│
└─────┴─────┴─────┴─────┴──────┴──────────┴──────┘
```

- **CLA**: クラスバイト（命令のカテゴリ）
- **INS**: 命令バイト（具体的なコマンド）
- **P1, P2**: パラメータバイト
- **Lc**: コマンドデータの長さ
- **Data**: コマンドデータ
- **Le**: 期待されるレスポンスデータの長さ

**レスポンスAPDU構造:**

```
┌──────────┬─────┬─────┐
│   Data   │ SW1 │ SW2 │
│ (可変長) │(1B) │(1B) │
└──────────┴─────┴─────┘
```

- **SW1, SW2**: ステータスワード（処理結果。例: 0x9000 = 正常終了）

### 4.4 通信プロトコル（Part 3）

| プロトコル | 種別 | 説明 |
|-----------|------|------|
| **T=0** | キャラクタレベル | バイト単位の半二重通信。最も基本的なプロトコル |
| **T=1** | ブロックレベル | ブロック単位の半二重通信。エラー検出・訂正機能を持つ |

ATR（Answer To Reset）は、カードがリセットされた際にリーダーに送信する最初のデータであり、カードの通信パラメータや対応プロトコルを通知する。

### 4.5 ファイルシステム構造

```
MF（マスターファイル = ルートディレクトリ）
├── DF（専用ファイル = サブディレクトリ）
│   ├── EF（基本ファイル = 通常ファイル）
│   └── EF
├── DF
│   ├── DF（ネスト可能）
│   │   └── EF
│   └── EF
└── EF
```

([出典: Wikipedia - ISO/IEC 7816](https://en.wikipedia.org/wiki/ISO/IEC_7816))  
([出典: Microcosm - Smart card standards explained](https://www.microcosm.com/blog/smart-card-standards-explained))

---

## 5. ISO/IEC 14443規格の詳細（非接触型ICカード・NFC）

### 5.1 概要

ISO/IEC 14443は、近接型非接触ICカード（Proximity Cards）の国際規格であり、識別カードとその通信プロトコルを定義する。1990年代初頭に開発が始まり、安全で効率的な短距離無線通信技術のニーズに応えるものである。

ISO/IEC JTC 1 / SC 17 / WG 8（ワーキンググループ8）によって開発されている。

([出典: Wikipedia - ISO/IEC 14443](https://en.wikipedia.org/wiki/ISO/IEC_14443))

### 5.2 規格の4パート構成

| パート | 名称 | 最新版 | 内容 |
|-------|------|--------|------|
| Part 1 | 物理的特性 | 2018年 | カードの物理的特性（ISO/IEC 7810準拠） |
| Part 2 | 無線周波数電力と信号インターフェース | 2020年 | 13.56MHzでの通信、変調方式の定義 |
| Part 3 | 初期化と衝突防止 | 2018年 | カードの初期化手順、複数カードの衝突防止メカニズム |
| Part 4 | 伝送プロトコル | 2018年 | データブロック交換、チェイニング、待機時間延長 |

### 5.3 Type AとType Bの比較

カードはType AとType Bの2種類があり、いずれも13.56MHz（RFID HF）で通信する。

**リーダー → カード通信:**

| 特性 | Type A | Type B |
|------|--------|--------|
| 周波数 | 13.56 MHz | 13.56 MHz |
| 変調方式 | 100% ASK | 10% ASK |
| ビットコーディング | Modified Miller | NRZ-L |
| データレート | 106 kbps | 106 kbps |

**カード → リーダー通信:**

| 特性 | Type A | Type B |
|------|--------|--------|
| 変調方式 | 負荷変調 | 負荷変調 |
| ビットコーディング（変調） | OOK（On-Off Keying） | BPSK |
| サブキャリア周波数 | 847 kHz | 847 kHz |
| ビットコーディング（データ） | Manchester | NRZ |
| データレート | 106 kbps | 106 kbps |

サブキャリア周波数847.5kHzは、リーダーが提供する13.56MHzキャリア周波数の1/16である。

### 5.4 用語定義

- **PCD（Proximity Coupling Device）**: カードリーダー
- **PICC（Proximity Integrated Circuit Card）**: 非接触ICカード

### 5.5 主要な実装例

- **MIFARE**: NXP Semiconductors製。米国・欧州で大きな市場シェアを持つ
- **EMV決済カード**: PayPass（MasterCard）、Visa payWave、ExpressPay（American Express）
- **バイオメトリックパスポート**: 各国の電子パスポート
- **NFC（Near Field Communication）**: ISO/IEC 14443に一部基づき、互換性を持つ
- **Calypso / CIPURSE**: 交通系料金収受のオープンセキュリティ規格

### 5.6 NFCとISO/IEC 14443の関係

NFCは短距離無線通信の汎用プロトコルスイートであり、13.56MHzで動作する。ISO/IEC 14443を含む複数の規格と相互運用可能である。NFCはタップ＆ゴー決済、電子チケットゲート、スマートフォン間のデータ転送などに使用される。ISO/IEC 14443はNFCの中でもより特化した非接触スマートカード通信規格である。

([出典: Thales Group - ISO 14443](https://www.thalesgroup.com/en/markets/digital-identity-and-security/technology/iso14443/))  
([出典: Wikipedia - ISO/IEC 14443](https://en.wikipedia.org/wiki/ISO/IEC_14443))


---

## 6. ICカードのセキュリティメカニズム

### 6.1 暗号化アルゴリズム

ICカードは複数の暗号化アルゴリズムを組み合わせて使用する：

**対称鍵暗号:**

| アルゴリズム | 鍵長 | 用途 |
|------------|------|------|
| **DES** | 56ビット | レガシーシステム（現在は非推奨） |
| **3DES（Triple DES）** | 112/168ビット | トランザクション暗号化、MAC生成 |
| **AES** | 128/192/256ビット | 最新のカードで使用。高速かつ高セキュリティ |

**非対称鍵暗号:**

| アルゴリズム | 鍵長 | 用途 |
|------------|------|------|
| **RSA** | 1024〜4096ビット | デジタル署名、鍵交換、オフラインデータ認証 |
| **ECC（楕円曲線暗号）** | 256〜384ビット | RSAと同等のセキュリティをより短い鍵長で実現 |
| **DSA** | 1024〜3072ビット | デジタル署名 |

([出典: CopyProgramming - Cryptography Behind Chip-Based Credit Cards](https://copyprogramming.com/howto/cryptography-behind-chip-based-credit-cards-smart-cards))

### 6.2 認証メカニズム

ICカードの認証は複数のレイヤーで行われる：

#### 6.2.1 カード認証（Card Authentication）
- **オフラインデータ認証（ODA）**: SDA、DDA、CDAの3方式（詳細は第7章）
- **オンライン認証**: イシュアーへのリアルタイム通信による認証

#### 6.2.2 カード保有者認証（Cardholder Verification Method: CVM）
- **PIN認証**: オンラインPIN（暗号化されてイシュアーに送信）またはオフラインPIN（カード上で検証）
- **署名**: 従来の手書き署名
- **生体認証**: 指紋等のバイオメトリクス
- **CVM不要**: 少額決済等

#### 6.2.3 トランザクション認証
- **ARQC（Authorization Request Cryptogram）**: カードが生成する暗号文。イシュアーに送信して認証を要求
- **TC（Transaction Certificate）**: トランザクション承認時にカードが生成
- **AAC（Application Authentication Cryptogram）**: トランザクション拒否時にカードが生成

### 6.3 鍵管理

ICカードの鍵管理は階層的な公開鍵基盤（PKI）に基づく：

```
認証局（CA）の公開鍵
    │
    ├── イシュアー公開鍵証明書
    │       │
    │       └── ICCの公開鍵証明書
    │               │
    │               └── トランザクション署名
    │
    └── 対称鍵（マスター鍵から派生）
            │
            ├── セッション鍵
            └── MAC鍵
```

- **CA公開鍵**: 決済ブランド（Visa、MasterCard等）が管理。ターミナルに事前格納される
- **イシュアー公開鍵**: カード発行者の公開鍵。CAの秘密鍵で署名された証明書としてカードに格納
- **ICC公開鍵**: カード固有の公開鍵。イシュアーの秘密鍵で署名された証明書としてカードに格納
- **秘密鍵の保護**: カード内の秘密鍵は設計上、外部に取り出すことができない

([出典: SSH Academy - Smart Card Authentication](https://www.ssh.com/academy/getting-started-with-smart-card-authentication-for-business-systems))  
([出典: NumberAnalytics - Cryptography with Smart Cards](https://www.numberanalytics.com/blog/cryptography-with-smart-cards))

### 6.4 物理的セキュリティ

- **耐タンパー性**: チップは物理的な攻撃（酸、研磨剤、溶剤等による分解）に対する保護機構を持つ
- **差分電力解析（DPA）対策**: 暗号演算時の電力消費パターンから鍵を推測する攻撃への対策
- **タイミング攻撃対策**: 処理時間の差異から情報を推測する攻撃への対策
- **光学的攻撃対策**: チップ表面のシールド層による保護

([出典: Wikipedia - Smart card](https://en.wikipedia.org/wiki/Smart_card))

---

## 7. SDA・DDA・CDAの技術的違い

EMV規格におけるオフラインデータ認証（Offline Data Authentication: ODA）には3つの方式がある。これらはカードの真正性を検証し、偽造を防止するための暗号技術である。

### 7.1 SDA（Static Data Authentication: 静的データ認証）

**概要:**
SDAは最も基本的なオフライン認証方式であり、カード上の静的データの完全性を検証する。

**技術的プロセス:**

```
[カード発行時]
1. イシュアーがカードの静的データ（カード番号、有効期限等）のハッシュを計算
2. イシュアーの秘密鍵でハッシュに署名 → 署名付き静的アプリケーションデータ（SSAD）
3. SSADをカードに格納

[トランザクション時]
1. ターミナルがCA公開鍵を使用してイシュアー公開鍵証明書を検証
2. イシュアー公開鍵を使用してSSADを検証
3. 署名が有効であれば、カードデータは改ざんされていないと判断
```

**特徴:**
- カードに暗号コプロセッサが不要（低コスト）
- 署名は毎回同じ（静的）
- **脆弱性**: カードのクローン（スキミング）に対して脆弱。攻撃者が静的データと署名をコピーすれば、偽造カードを作成可能

### 7.2 DDA（Dynamic Data Authentication: 動的データ認証）

**概要:**
DDAはSDAの弱点を克服するため、カードが各トランザクションで固有の動的署名を生成する方式である。

**技術的プロセス:**

```
[カード発行時]
1. カードにRSA秘密鍵（ICC Private Key）を格納
2. ICC公開鍵証明書（イシュアーの秘密鍵で署名）をカードに格納

[トランザクション時]
1. ターミナルがCA公開鍵 → イシュアー公開鍵 → ICC公開鍵の証明書チェーンを検証
2. ターミナルが乱数（Unpredictable Number: UN）をカードに送信
3. カードがICC秘密鍵を使用して、UNと内部データを含む動的署名を生成
4. ターミナルがICC公開鍵で動的署名を検証
```

**特徴:**
- カードに暗号コプロセッサが必要（SDAより高コスト）
- 各トランザクションで異なる署名が生成される
- **クローン耐性**: 秘密鍵はカード外に取り出せないため、カードのクローンが困難
- **制限**: 認証とトランザクション承認が別々のステップで行われるため、中間者攻撃の余地がある

### 7.3 CDA（Combined Dynamic Data Authentication / Application Cryptogram Generation: 複合動的データ認証）

**概要:**
CDAはDDAをさらに強化し、動的データ認証とアプリケーション暗号文（AC）の生成を1つのステップに統合した方式である。

**技術的プロセス:**

```
[トランザクション時]
1. ターミナルがCA公開鍵 → イシュアー公開鍵 → ICC公開鍵の証明書チェーンを検証
2. ターミナルがGENERATE ACコマンドを送信
3. カードが以下のデータを含む署名を生成:
   - トランザクション番号
   - 取引金額
   - ターミナルID
   - 内部カウンタ
   - ターミナル生成の乱数
   - アプリケーション暗号文（AC）
4. ターミナルがICC公開鍵で署名を検証
```

**特徴:**
- 認証とトランザクション承認が一体化（最高レベルのセキュリティ）
- トランザクションの完全性が暗号的に保証される
- 中間者攻撃への耐性が最も高い
- 現代のEMVカードの95%以上がCDAをサポート

### 7.4 3方式の比較表

| 特性 | SDA | DDA | CDA |
|------|-----|-----|-----|
| 署名の種類 | 静的（固定） | 動的（毎回異なる） | 動的（毎回異なる） |
| カード側の暗号処理 | 不要 | 必要（署名生成） | 必要（署名+AC生成） |
| ICC秘密鍵 | なし | あり | あり |
| クローン耐性 | 低い | 高い | 最も高い |
| 中間者攻撃耐性 | なし | 限定的 | 高い |
| トランザクション完全性 | なし | なし | あり |
| コスト | 低い | 中程度 | 中程度〜高い |
| 処理速度 | 高速 | やや遅い | やや遅い |
| 現在の推奨度 | 非推奨 | 推奨 | 最も推奨 |

([出典: EBA - EMV offline data authentication](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2018_4052))  
([出典: Finextra - SDA vs DDA](https://www.finextra.com/blogposting/3355/the-quest-for-security-sda-vs-dda))  
([出典: Medium - Dynamic Data Authentication](https://medium.com/@aymenababsa1/dynamic-data-authentication-dda-0a7345d62c39))  
([出典: OpenSCDP - EMV DDA](https://www.openscdp.org/scripts/tutorial/emv/dda.html))


---

## 8. ICカードOS（Java Card・MULTOS等）

### 8.1 ICカードOSの概要

ICカードのオペレーティングシステム（OS）は、カード上のハードウェアリソースを管理し、アプリケーションの実行環境を提供するソフトウェアである。初期のスマートカードOSは固定機能型であったが、現代のOSはマルチアプリケーション対応が主流となっている。

([出典: SmartCardFocus - Smart card operating systems explained](https://buzz.smartcardfocus.com/smart-card-operating-systems/))

### 8.2 Java Card

#### 概要
Java Cardは、スマートカードおよびセキュアエレメント上でJavaベースのアプリケーション（アプレット）を安全に実行するためのソフトウェア技術である。Javaプラットフォームの中で最も小さなプラットフォームであり、メモリ制約の厳しいデバイス向けに設計されている。

- **初登場**: 1996年、Schlumbergerのカード部門が最初のJava Cardを発表
- **仕様管理**: Oracle Corporation（旧Sun Microsystems）
- **最新バージョン**: Java Card 3.2（2023年1月30日リリース）

#### 主要な設計目標
1. **ポータビリティ**: 異なるスマートカード上で同じアプレットを実行可能
2. **セキュリティ**: データカプセル化、アプレットファイアウォール、暗号機能
3. **後方互換性**: 古いアプレットが新しいデバイスで動作可能

#### 技術的特徴

| 特性 | 詳細 |
|------|------|
| 仮想マシン | Java Card VM（Java VMのサブセット） |
| バイトコード | Java 2バイトコードの機能的サブセット（サイズ最適化エンコーディング） |
| サポートする型 | byte, short, int, boolean（char, double, float, longは非サポート） |
| メモリ管理 | オブジェクトはデフォルトで永続メモリに格納 |
| アトミシティ | 永続的更新のアトミック性を保証（トランザクション機構） |
| アプレット分離 | ファイアウォールによる異なるアプレット間の分離 |
| 暗号サポート | DES, 3DES, AES, RSA, ECC, SHA系ハッシュ |

#### バージョン履歴（主要なもの）

| バージョン | リリース年 | 主な追加機能 |
|-----------|-----------|-------------|
| 2.1 | 1999年 | 基本仕様 |
| 2.2 | 2002年 | AES、ECC、Diffie-Hellman鍵交換 |
| 3.0 | 2008年 | Classic EditionとConnected Editionに分離 |
| 3.0.5 | 2015年 | Diffie-Hellman、RSA-3072、SHA3、AES CMAC |
| 3.1 | 2018年 | Named Elliptic Curves、中国暗号アルゴリズム（SM2/SM3/SM4） |
| 3.2 | 2023年 | (D)TLS 1.3プロトコルサポート |

#### 市場での利用
- **SIMカード / eSIM**: 無線通信
- **銀行カード**: EMV決済
- **IDカード / パスポート**: 政府発行の身分証明
- **IoTデバイス**: クラウドサービスとのセキュア通信

([出典: Wikipedia - Java Card](https://en.wikipedia.org/wiki/Java_Card))  
([出典: Oracle - Java Card](https://www.oracle.com/java/java-card/))

### 8.3 MULTOS

#### 概要
MULTOSは、マルチアプリケーション対応のスマートカードOSであり、チップ＆PIN決済からオンカード生体認証マッチングまで、多様なアプリケーションを1枚のカードで実行可能にする。MULTOSコンソーシアム（30社以上が参加）がオープン標準として開発を監督している。

#### 技術的特徴

| 特性 | 詳細 |
|------|------|
| アーキテクチャ | 仮想マシン上にアプリケーション実行環境を提供 |
| 開発言語 | C言語（MULTOSバイトコードにコンパイル） |
| メモリ管理 | スタックマシン（LIFO）、静的メモリ（永続的）と動的メモリ |
| アプリケーション分離 | 厳格なメモリ空間の分離（他アプリケーションのデータにアクセス不可） |
| 鍵管理 | 公開鍵暗号に基づくKMA（Key Management Authority）システム |
| アプリケーション管理 | カードのアクティブライフサイクル中にアプリケーションの動的ロード・更新・削除が可能 |

#### Java Cardとの主な違い

MULTOSの最大の特徴は、公開鍵暗号に基づくアプリケーション管理メカニズムである。対称鍵の共有ではなく、デジタル証明書を使用してカードの製造、発行、フィールドでの動的更新を制御する。これにより、カードプラットフォームを共有する当事者間で対称鍵を共有する必要がなく、信頼関係の構築が容易になる。

#### 市場での利用
- 銀行・政府機関を中心に世界中で数億枚のMULTOSスマートカードが発行されている
- 非接触決済、インターネット認証、ロイヤルティ、国民ID、eパスポート、ヘルスケア、軍事基地アクセス制御等

([出典: Wikipedia - MULTOS](https://en.wikipedia.org/wiki/MULTOS))  
([出典: CardWerk - MULTOS](https://cardwerk.com/multos-multi-application-smart-chip-card-operating-system/))

### 8.4 その他のICカードOS

| OS名 | 開発元 | 特徴 |
|------|--------|------|
| **JCOP（Java Card OpenPlatform）** | IBM Zürich Research Laboratory | Java Cardプラットフォーム上のスマートカードOS |
| **BasicCard** | ZeitControl | BASIC言語でプログラム可能 |
| **STARCOS** | Giesecke+Devrient | 高セキュリティ向けOS |
| **CardOS** | Atos（旧Siemens） | 欧州で広く使用 |
| **COS（Card Operating System）** | 各メーカー独自 | 固定機能型の独自OS |

### 8.5 Java Card vs MULTOS 比較

| 比較項目 | Java Card | MULTOS |
|---------|-----------|--------|
| 開発言語 | Java（サブセット） | C言語 |
| 実行方式 | Java Card VM上でバイトコード実行 | MULTOS VM上でバイトコード実行 |
| 標準化 | Oracle（旧Sun）が仕様管理 | MULTOSコンソーシアムがオープン標準管理 |
| 鍵管理 | GlobalPlatform仕様に依存 | 独自のKMA（公開鍵暗号ベース） |
| 市場シェア | 圧倒的に大きい（SIMカード市場を含む） | ニッチだが高セキュリティ分野で強い |
| 主な推進者 | Visa、多数のカードメーカー | 当初はMasterCard、American Express |
| セキュリティ認証 | Common Criteria（実装依存） | Common Criteria EAL認証 |

([出典: ExtremeTech - Application Security Solutions](https://www.extremetech.com/archive/72886-application-security-solutions-cards-and-keys))  
([出典: SCMP - Smartcard rivals](https://www.scmp.com/article/215937/smartcard-rivals-see-co-operation-not-tech-warfare))


---

## 9. 日本におけるICカードの展開

### 9.1 FeliCa技術

#### 概要
FeliCa（フェリカ）は、ソニーが開発した非接触型RFID ICカードシステムであり、主に電子マネーカードに使用されている。名称は「Felicity Card（幸福のカード）」に由来する。日本では事実上の非接触ICカード標準となっている。

([出典: Wikipedia - FeliCa](https://en.wikipedia.org/wiki/FeliCa))  
([出典: Sony - Overview of FeliCa](https://www.sony.co.jp/en/Products/felica/about/scheme.html))

#### 技術仕様

| 項目 | 仕様 |
|------|------|
| 動作周波数 | 13.56 MHz |
| 通信速度 | 212 kbps / 424 kbps |
| 通信方式 | 対称通信（サブキャリア不要） |
| 変調方式 | Manchester符号化 |
| 通信距離 | 10cm以下 |
| トランザクション時間 | 約0.1秒 |
| 同時アクセス | 最大8ブロック（1ブロック = 16オクテット） |
| 暗号化 | 動的鍵生成（相互認証時）、AES（新世代チップ） |
| 電源 | 外部給電（バッテリー不要、リーダーからの電磁波で動作） |

#### 規格上の位置づけ
- FeliCaはISO/IEC 14443 Type Cとして提案されたが、却下された
- ISO/IEC 18092（Near Field Communication）は類似の変調方式を使用
- JIS X6319-4（高速近接カード）に準拠
- ISO 15408 EAL4（セキュリティ評価保証レベル4）を取得
- 2020年発表の最新世代チップはEAL6+認証を取得

#### データ保護機構
- 暗号鍵は相互認証のたびに動的に生成され、なりすまし等の不正を防止
- セッション中にカードが電力供給範囲外に移動した場合、不完全なデータを自動的に破棄し、前の状態を復元する

### 9.2 Suica（スイカ）

#### 概要
Suicaは、東日本旅客鉄道（JR東日本）が2001年11月18日に開始した、プリペイド・リチャージ可能な非接触型ICカードおよび電子マネーシステムである。FeliCa技術を基盤としている。

([出典: Wikipedia - Suica](https://en.wikipedia.org/wiki/Suica))  
([出典: Heise - Suica in Tokyo](https://www.heise.de/en/news/Suica-in-Tokyo-How-a-railroad-company-invented-electronic-money-10253348.html))

#### 主な機能
- **交通系IC**: 鉄道、地下鉄、バスの運賃支払い
- **電子マネー**: コンビニ、自動販売機、店舗での少額決済
- **自動精算**: 乗車区間の運賃を自動計算

#### 歴史的経緯
- **2001年11月**: JR東日本がSuicaサービスを開始
- **2004年**: 電子マネー機能を追加
- **2013年3月**: 全国相互利用サービス開始（10種類の交通系ICカードが相互利用可能に）
- **2023年**: 世界的な半導体不足によりカード販売を一時停止
- **2025年**: カード販売を再開

### 9.3 日本の主要交通系ICカード

| カード名 | 発行事業者 | 地域 |
|---------|-----------|------|
| **Suica** | JR東日本 | 関東・東北・新潟 |
| **PASMO** | 関東の鉄道・バス事業者 | 関東 |
| **ICOCA** | JR西日本 | 関西・中国・北陸 |
| **TOICA** | JR東海 | 東海 |
| **Kitaca** | JR北海道 | 北海道 |
| **SUGOCA** | JR九州 | 九州 |
| **nimoca** | 西日本鉄道等 | 九州 |
| **はやかけん** | 福岡市交通局 | 福岡 |
| **manaca** | 名鉄等 | 東海 |
| **PiTaPa** | 関西の鉄道・バス事業者 | 関西 |

### 9.4 おサイフケータイ（Osaifu-Keitai）

#### 概要
おサイフケータイは、NTTドコモが開発し2004年7月に導入した「ウォレットフォン」コンセプトである。Mobile FeliCa（FeliCa Networks社が開発したモバイル向けFeliCa技術）を基盤としている。FeliCa Networksは、NTTドコモとソニーの合弁子会社である。

([出典: Wikipedia - FeliCa](https://en.wikipedia.org/wiki/FeliCa))

#### 技術的仕組み
- 携帯電話にFeliCa ICチップを内蔵
- 1台のスマートフォンから複数のFeliCaシステム（Suica、Edy等）にアクセス可能
- NTTドコモが開発し、後にau（KDDI）、SoftBank（旧Vodafone Japan）にもライセンス供与

#### 主要な対応サービス

| サービス名 | 種別 | 提供元 |
|-----------|------|--------|
| **Suica** | 交通系IC / 電子マネー | JR東日本 |
| **楽天Edy** | 電子マネー | 楽天 |
| **iD** | 電子マネー | NTTドコモ |
| **QUICPay** | 電子マネー | JCB |
| **nanaco** | 電子マネー | セブン＆アイ |
| **WAON** | 電子マネー | イオングループ |

### 9.5 Apple Pay / Google PayとFeliCa

- **2016年9月**: AppleがApple PayにFeliCa技術を搭載することを発表。日本で購入したiPhone 7 / Apple Watch Series 2でSuicaカードをApple Payウォレットに追加可能に
- **2017年9月**: iPhone 8、iPhone X、Apple Watch Series 3で「Global FeliCa」を搭載。日本国内販売モデルだけでなく、全世界で販売されるデバイスにNFC-FとライセンスされたFeliCaミドルウェアを組み込み
- **2018年10月**: GoogleがPixel 3でFeliCaをサポートすることを発表（日本販売モデル）。Google Payおよびおサイフケータイシステムを通じてWAON、Suica等のFeliCaベースサービスに対応

([出典: Wikipedia - FeliCa](https://en.wikipedia.org/wiki/FeliCa))

### 9.6 日本のICカードエコシステムの特徴

日本のICカードエコシステムは以下の点で世界的にユニークである：

1. **FeliCaの事実上の標準化**: ISO/IEC 14443ではなくFeliCa（JIS X6319-4）が交通・電子マネー分野の標準
2. **高速処理**: 0.1秒のトランザクション時間は、ラッシュ時の大量乗客処理に不可欠
3. **全国相互利用**: 2013年以降、主要10種類の交通系ICカードが全国で相互利用可能
4. **モバイル統合**: おサイフケータイにより、早期からモバイル決済が普及
5. **多機能統合**: 1枚のカード/1台のスマートフォンで交通、電子マネー、ポイント、会員証等を統合


---

## 10. 接触型ICカードと非接触型ICカードの技術比較

### 10.1 基本的な違い

| 比較項目 | 接触型（Contact） | 非接触型（Contactless） |
|---------|-------------------|------------------------|
| **通信方式** | 物理的な電気接触 | 無線周波数（RF） |
| **主要規格** | ISO/IEC 7816 | ISO/IEC 14443 / FeliCa |
| **動作周波数** | N/A（直接接触） | 13.56 MHz |
| **通信距離** | 0mm（挿入必須） | 〜10cm |
| **データレート** | 9.6 kbps〜115.2 kbps（T=0/T=1） | 106〜848 kbps（14443）/ 212〜424 kbps（FeliCa） |
| **電源供給** | リーダーから接触パッド経由 | リーダーからの電磁誘導 |
| **トランザクション時間** | 数秒 | 0.1〜0.5秒 |

### 10.2 物理的構造の違い

**接触型:**
```
┌──────────────────────┐
│  ┌────────┐          │
│  │コンタクト│          │
│  │ パッド  │          │
│  └───┬────┘          │
│      │               │
│  ┌───┴───┐           │
│  │ICチップ│           │
│  └───────┘           │
│                      │
└──────────────────────┘
```

**非接触型:**
```
┌──────────────────────┐
│  ┌─────────────────┐ │
│  │  アンテナコイル   │ │
│  │  ┌───────┐      │ │
│  │  │ICチップ│      │ │
│  │  └───────┘      │ │
│  │                 │ │
│  └─────────────────┘ │
│                      │
└──────────────────────┘
```

**デュアルインターフェース型:**
```
┌──────────────────────┐
│  ┌────────┐          │
│  │コンタクト│          │
│  │ パッド  │          │
│  └───┬────┘          │
│      │               │
│  ┌───┴────────────┐  │
│  │  ICチップ       │  │
│  │  (共有)        │  │
│  └───┬────────────┘  │
│      │               │
│  ┌───┴────────────┐  │
│  │ アンテナコイル   │  │
│  └────────────────┘  │
└──────────────────────┘
```

### 10.3 セキュリティの比較

| セキュリティ項目 | 接触型 | 非接触型 |
|----------------|--------|---------|
| 物理的盗聴リスク | 低い（直接接触が必要） | やや高い（RF信号の傍受可能性） |
| スキミングリスク | リーダーへの物理的アクセスが必要 | 近距離からの不正読み取りの可能性 |
| 暗号化レベル | 高い（EMV準拠） | 高い（EMV準拠 + 追加のRFセキュリティ） |
| PIN認証 | 標準的に使用 | 少額決済ではPIN不要の場合あり |
| 相互認証 | サポート | サポート（FeliCaは動的鍵生成） |

### 10.4 耐久性と利便性の比較

| 項目 | 接触型 | 非接触型 |
|------|--------|---------|
| 物理的摩耗 | 接触パッドの摩耗あり | 物理的接触なし（摩耗が少ない） |
| カード寿命 | 接触部の劣化により短い | 物理的接触がないため長い |
| 使用の手軽さ | カードの挿入・取り出しが必要 | タッチまたはかざすだけ |
| 処理速度 | 遅い | 高速 |
| 大量処理適性 | 低い | 高い（交通系に最適） |
| 環境耐性 | 接触部の汚れ・腐食に弱い | 密封されているため環境耐性が高い |

### 10.5 用途別の適性

| 用途 | 推奨タイプ | 理由 |
|------|-----------|------|
| 銀行ATM | 接触型 | 高セキュリティ、PIN入力との組み合わせ |
| POS決済 | デュアルインターフェース | 接触・非接触両方に対応 |
| 交通系 | 非接触型 | 高速処理、大量乗客対応 |
| 入退室管理 | 非接触型 | 利便性、スピード |
| SIMカード | 接触型 | デバイス内に常時挿入 |
| 電子パスポート | 非接触型 | 国際規格（ICAO）準拠 |
| PKI認証 | 接触型 | 高セキュリティ要件 |

### 10.6 デュアルインターフェースカードの台頭

現代の決済カードの多くは、接触型と非接触型の両方のインターフェースを1枚のカードに統合したデュアルインターフェースカード（ハイブリッドカード）である。

- 接触部分は高セキュリティのネットワークアクセスやATM取引に使用
- 非接触部分は店舗での迅速な決済や入退室管理に使用
- 1つのICチップが両方のインターフェースを共有し、ストレージと処理を統合

([出典: TxSystems - Smart Cards Contact vs Contactless](https://www.txsystems.com/2014/05/23/smart-cards-contact-vs-contactless))  
([出典: RFID-Pro - Contact IC Cards vs Contactless RFID Cards](https://rfid-pro.com/contact-ic-cards-vs-contactless-rfid-cards/))  
([出典: CopyProgramming - Smart Card Readers](https://copyprogramming.com/howto/are-all-smart-card-readers-the-same))

---

## 11. ICカードの製造プロセス

### 11.1 製造工程の全体像

ICカードの製造は、大きく4つのコアフェーズに分けられる。全工程は約22週間を要する。

```
[Phase 1]          [Phase 2]          [Phase 3]          [Phase 4]
チップ製造    →    モジュール     →    カード製造    →    パーソナライ
(ウェーハ加工)      封止               (埋め込み)         ゼーション
```

([出典: PiotecGlobal - Chip Module Packaging](https://www.piotecglobal.com/chip-module-packaging-machine-in-smart-card-manufacturing.html))  
([出典: Scribd - Smart Card Manufacturing](https://www.scribd.com/document/347021371/ia-smart-card-manufacturing-pdf))

### 11.2 Phase 1: チップ製造（ウェーハ加工）

1. **ウェーハ製造**: シリコンウェーハ上にICチップの回路パターンをフォトリソグラフィで形成
2. **マスクROM書き込み**: カードOSの基本コードをROMに書き込み
3. **ウェーハテスト**: 各チップの電気的特性をテスト
4. **ダイシング**: ウェーハを個々のチップ（ダイ）に切断

### 11.3 Phase 2: モジュール封止（パッケージング）

1. **ダイボンディング（Die Bonding）**: ベアICチップをモジュール基板（キャリアエレメント）に搭載
2. **ワイヤボンディング（Wire Bonding）**: 金の極細ワイヤでチップのパッドとモジュール基板の接触パッドを接続
3. **封止（Encapsulation）**: トランスファーモールドコンパウンドでICチップを封止し、物理的損傷から保護
4. **プリパーソナライゼーション**: 基本的なデータの書き込み
5. **テスト**: モジュールの機能テスト

ICモジュールは、片面に金メッキされたISO 7816-2準拠の外部接触パッド、反対面にICチップが搭載された構造となる。

([出典: PiotecGlobal - IC Module Assembly](https://www.piotecglobal.com/high-integration-of-automation-equipment.html))

### 11.4 Phase 3: カード製造（カードボディ製造とチップ埋め込み）

#### 11.4.1 カードボディ製造

1. **印刷**: PVCシートにオフセット印刷またはシルクスクリーン印刷でデザインを印刷
2. **シート照合**: 印刷されたシートを正しい順序で重ね合わせ
3. **ラミネーション（積層）**: 複数のPVCシートを高温・高圧で積層し、1枚のカードボディを形成
   - **ホットラミネーション**: 標準的な方法。高温（約150°C）で積層
   - **コールドラミネーション**: バッテリー搭載カード等、熱に弱い部品を含む場合に使用
4. **シアカッティング**: 積層されたシートをカードサイズに切断
5. **パンチング**: 個々のカードを打ち抜き

#### 11.4.2 チップ埋め込み

**接触型カードの場合:**
1. **キャビティミリング（Cavity Milling）**: カードボディの所定位置にICモジュールを埋め込むための凹部（キャビティ）をエンドミルで切削
2. **モジュール埋め込み**: ICモジュールをキャビティに接着剤で固定
3. **ホットプレス**: モジュールをカードボディに圧着

**非接触型カードの場合:**
1. **インレイ製造**: アンテナコイルをPETまたはエポキシ基板上にエッチングまたは巻線で形成
2. **チップ接続**: ICチップをアンテナに接続
3. **プリラミネーション**: インレイを保護層で覆う
4. **ラミネーション**: インレイを2枚のカード表面シートの間に挟んで積層

([出典: PlasticsDecorating - Card Market Introduction](https://plasticsdecorating.com/articles/2017/the-card-market-an-introduction-to-process-and-materials/))  
([出典: ICMA - Prelaminated Inlays](https://icma.com/prelaminated-inlays-the-brain-of-a-smart-card/))  
([出典: RFID-Pro - How Is A Smart Card Produced](https://rfid-pro.com/how-is-a-smart-card-produced/))

### 11.5 Phase 4: パーソナライゼーションと仕上げ

1. **ホログラム貼付**: セキュリティホログラムの貼付
2. **署名パネル**: 署名欄の印刷
3. **エンボス加工**: カード番号、氏名等の凸文字加工（近年は減少傾向）
4. **レーザー刻印**: カード番号、氏名等のレーザー刻印
5. **磁気ストライプ**: 磁気ストライプの書き込み（デュアルインターフェースカードの場合）
6. **電気的パーソナライゼーション**: 
   - カード固有のデータ（カード番号、有効期限、暗号鍵等）をICチップに書き込み
   - アプリケーションのロード
   - 暗号鍵の生成・格納
7. **品質検査**: 外観検査、電気的テスト、通信テスト
8. **封入・発送**: カードを台紙に貼付し、PIN通知書と共に封入・発送

### 11.6 品質管理と規格準拠

製造されたカードは以下の規格への準拠が検証される：

- **ISO/IEC 7810**: カードの物理的寸法（85.60mm × 53.98mm × 0.76mm）
- **ISO/IEC 7811**: エンボス加工と磁気ストライプ
- **ISO/IEC 7816**: 接触型ICカードの電気的・物理的特性
- **ISO/IEC 14443**: 非接触型ICカードの通信特性
- **EMV仕様**: 決済カードとしての機能要件

カード厚の表面全体のばらつきは0.0005インチ（約0.013mm）以内に抑える必要がある。

([出典: Justia Patents - Hot lamination process](https://patents.justia.com/patent/6036099))

---

## よくある疑問（FAQ）

### Q1: FeliCaとEMV（ISO/IEC 14443）は何が違うのか？なぜ日本だけFeliCaなのか？

**A:** FeliCaとEMV非接触決済（ISO/IEC 14443 Type A/B）は、どちらも13.56MHzで動作する非接触IC技術だが、設計思想と通信方式が大きく異なる。FeliCaは212kbps/424kbpsの高速通信とManchester符号化を採用し、トランザクション完了まで約0.1秒という圧倒的な処理速度を実現している。一方、ISO/IEC 14443 Type A/Bは106kbpsが基本で、EMV決済処理を含めると数百ミリ秒〜数秒を要する。日本でFeliCaが標準となった理由は、1990年代後半にJR東日本がSuicaを開発する際、東京のラッシュ時に1分間に60人以上が改札を通過する要件を満たす必要があったためである。ソニーが開発したFeliCaはこの高速処理要件を満たす唯一の技術であった。FeliCaはISO/IEC 14443 Type Cとして国際標準化が提案されたが却下され、代わりにISO/IEC 18092（NFC）の一部として取り込まれた。結果として、日本では交通・電子マネー分野でFeliCa（JIS X6319-4）が事実上の標準となり、世界の他地域ではISO/IEC 14443ベースのEMV非接触決済が主流となった。

([出典: Wikipedia - FeliCa](https://en.wikipedia.org/wiki/FeliCa))
([出典: SK Electronics - FeliCa Glossary](https://www.sk-el.co.jp/sales/rfid/en/glossary/b04.html))

### Q2: ICカードの秘密鍵は本当に取り出せないのか？物理的に分解したら？

**A:** ICカードの秘密鍵は、設計上カードの外部に読み出すことができない。カード内のセキュアマイクロコントローラは、秘密鍵を使った暗号演算をチップ内部で完結させ、鍵そのものを外部インターフェースに出力するAPIを持たない。物理的な攻撃（酸によるパッケージ除去、レーザーカッティング、集束イオンビーム（FIB）操作、マイクロプロービング等）によってチップの内部回路に直接アクセスする手法は理論上存在するが、現代のスマートカードチップはこれらに対する多層的な防御機構を備えている。具体的には、アクティブシールド層（回路パターンを覆う金属メッシュ）、光センサー（パッケージ開封を検知）、電圧・周波数異常検知、メモリスクランブリング（物理的なメモリ配置と論理アドレスの対応をランダム化）などがある。また、差分電力解析（DPA）やタイミング攻撃といったサイドチャネル攻撃への対策も実装されている。物理的に分解して鍵を抽出するには、数百万円規模の専門機器、高度な専門知識、そして多大な時間が必要であり、しかもカードは破壊される。Common Criteria EAL5+以上の認証を受けたチップでは、このような攻撃への耐性が第三者機関によって検証されている。

([出典: Security StackExchange - SmartCard Key Extraction](https://security.stackexchange.com/questions/264761/how-do-rsa-smartcards-prevent-key-exfiltration))
([出典: USENIX - Design Principles for Tamper-Resistant Smartcard Processors](https://www.usenix.org/legacyurl/usenix-technical-program-paper-smartcard-99-2))

### Q3: SuicaとクレジットカードのICチップは同じ技術なのか？

**A:** 基本的に異なる技術である。Suicaはソニーが開発したFeliCa技術を使用する非接触専用のICカードであり、JIS X6319-4に準拠している。通信速度は212kbps/424kbpsで、カード内にプリペイド残高や乗車履歴を直接保持するストアドバリュー型の仕組みである。一方、クレジットカードのICチップはEMV規格に準拠しており、接触型はISO/IEC 7816、非接触型（タッチ決済）はISO/IEC 14443 Type A/Bを使用する。クレジットカードのICチップはトランザクションごとに動的な暗号文（ARQC）を生成し、オンラインでイシュアー（カード発行会社）に認証を要求する仕組みが中心である。チップ内部のハードウェアも異なり、FeliCaチップはソニー独自のセキュアマイクロコントローラを使用し、EMVカードはNXP、Infineon、Samsung等のセキュアマイクロコントローラにJava Card等のOSを搭載している。ただし、近年のデュアルインターフェースカードやスマートフォンでは、1つのセキュアエレメント上にEMVアプレットとFeliCaアプレットの両方を搭載するケースもある（例: Apple PayでのSuica対応）。

([出典: Wikipedia - Suica](https://en.wikipedia.org/wiki/Suica))
([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

### Q4: なぜICカードの「挿入」は磁気ストライプの「スワイプ」より遅いのか？

**A:** 磁気ストライプのスワイプは、カード上の静的なデータ（カード番号、有効期限等）を1回読み取るだけの単純な処理であり、1秒未満で完了する。一方、ICカードの挿入（EMVチップ取引）では、カードとターミナル間で複雑な暗号処理を伴う双方向通信が行われる。具体的には、(1) ATR（Answer To Reset）によるカードの初期化、(2) アプリケーション選択（PSE/PPSE）、(3) カードデータの読み取り、(4) オフラインデータ認証（SDA/DDA/CDA）、(5) カード保有者認証（PIN検証等）、(6) ターミナルリスク管理、(7) アプリケーション暗号文（AC）の生成、(8) オンライン認証（イシュアーへの通信）、(9) スクリプト処理といった多段階のプロセスが実行される。制御された環境では、EMV取引は磁気ストライプより約3〜4秒長くかかるとされる。この「遅さ」はセキュリティの代償であり、トランザクションごとに一意の暗号文を生成することで、磁気ストライプでは防げなかったスキミングやカード偽造を防止している。なお、非接触EMV（タッチ決済）ではこのプロセスが最適化され、0.5秒程度で完了する。

([出典: Ingenico - 3 Reasons Why EMV Transactions Seem Slower](https://ingenico.com/us-en/newsroom/blogs/3-reasons-why-emv-transactions-seem-slower-myth-busting-with-allen-friedman-part-ii))
([出典: CardFellow - Quick Chip Slow Chip Card Transactions](https://cardfellow.com/blog/quick-chip-slow-chip-card-transactions))

### Q5: Java CardとAndroidのJavaは同じものか？

**A:** 名前に「Java」を含むが、Java CardとAndroid（やPC）のJavaは大きく異なる技術である。Java Cardは、メモリが数十KB〜数百KBしかないスマートカード上で動作するために設計された、Java言語の極めて限定的なサブセットである。Java Card VMはJava SE/Android VMとは別物であり、サポートするデータ型はbyte、short、int、booleanのみで、char、float、double、longは使用できない。ガベージコレクションは基本的になく、マルチスレッドも非サポート、標準Javaライブラリ（java.util、java.io等）もほぼ利用できない。オブジェクトはデフォルトで永続メモリ（EEPROM）に格納され、電源が切れてもデータが保持される点も通常のJavaとは根本的に異なる。Java Cardのアプレットは「アプレットファイアウォール」によって互いに隔離され、暗号API（DES、AES、RSA、ECC等）が標準で提供される。一方、AndroidのJavaはART（Android Runtime）上で動作し、フルスペックのJava SE APIの大部分を利用可能で、GBクラスのメモリを前提としている。両者の共通点は、Javaの構文を使用すること、バイトコードにコンパイルされてVM上で実行されること程度である。

([出典: Wikipedia - Java Card](https://en.wikipedia.org/wiki/Java_Card))
([出典: Oracle - An Introduction to Java Card Technology](https://www.oracle.com/java/technologies/java-card/javacard1.html))

### Q6: ICカードに電池は入っていないのに、なぜ動作するのか？

**A:** ICカードには電池が内蔵されていない。接触型ICカードの場合、カードリーダーに挿入すると、コンタクトパッドのC1（VCC）ピンを通じてリーダーから直接電力が供給される（5V、3.3V、または1.8V DC）。非接触型ICカードの場合は、電磁誘導の原理を利用する。カード内部にはアンテナコイル（銅線を数回巻いたループアンテナ）が埋め込まれており、リーダーが発する13.56MHzの電磁波をこのアンテナで受信する。受信した交流信号は整流回路で直流に変換され、ICチップの動作電力として使用される。この仕組みは変圧器（トランス）と同じ原理であり、リーダー側のコイルが一次側、カード側のコイルが二次側として機能する。カードが必要とする電力は非常に小さく（数ミリワット程度）、この電磁誘導で十分に賄える。データ通信も同じ電磁波を利用し、カード側はアンテナの負荷を変化させる「負荷変調」という手法でリーダーにデータを返送する。この電池不要の設計により、ICカードは薄型・軽量で、理論上は半永久的に動作可能である。

([出典: Identisys - Contactless Encoding](https://www.identisys.com/idcore2/using_contactless_encoding.html))
([出典: TuttoSemplice - The Invisible Power Grid Inside Your Contactless Card](https://blog.tuttosemplice.com/en/the-invisible-power-grid-inside-your-contactless-card/))

### Q7: 非接触決済で「かざす」だけで支払えるのは、セキュリティ上問題ないのか？

**A:** 非接触決済には複数のセキュリティ対策が組み込まれている。まず、EMV非接触決済ではトランザクションごとに一意の暗号文（動的データ）が生成されるため、通信を傍受しても再利用（リプレイ攻撃）はできない。次に、PIN不要で決済できる金額には上限（フロアリミット）が設定されており、日本では通常1万〜1.5万円、英国では£100、欧州では€50〜€150程度である。この上限を超える取引ではPIN入力が求められる。また、一定回数のPIN不要取引が続くと、次回はPIN入力を強制する累積制限も設けられている。通信距離が10cm以下と極めて短いため、遠距離からの不正読み取りは困難である。ただし、リスクが皆無ではない。NFC中継攻撃（リレーアタック）は、被害者のカード付近に置いたデバイスとPOS端末付近のデバイスをインターネット経由で接続し、遠隔地で決済を行う手法であり、2024〜2025年にかけて「Ghost Tap」と呼ばれる攻撃が報告されている。これに対し、決済ネットワーク側ではトランザクションの地理的整合性チェックや異常パターン検知などの対策を強化している。総合的には、磁気ストライプよりも格段に安全であり、不正利用時のカード保有者の責任も限定されている。

([出典: Cleafy - NFC Relay Attack](https://www.cleafy.com/insights/nfc-relay-attack-understanding-and-preventing-contactless-payment-fraud))
([出典: Wikipedia - Contactless payment](https://en.wikipedia.org/wiki/Contactless_payment))

### Q8: ICカードの寿命はどのくらいか？何回使えるのか？

**A:** ICカードの寿命は、物理的な耐久性と電子的な耐久性の2つの側面から考える必要がある。電子的な面では、データを保持するEEPROMの書き換え回数に制限があり、一般的に10万〜100万回（チップメーカーや製品による）とされている。NXP製チップの場合、各EEPROMセルは最低50万回の書き換えに耐えるとされる。データ保持期間（書き換えなしでデータを維持できる期間）は、室温で10年〜数十年以上とされている。物理的な面では、接触型カードはリーダーへの挿入・抜去による接触パッドの摩耗が主な劣化要因であり、金融カード市場では5年程度の寿命が一般的である。近年のポリカーボネート素材や改良された埋め込み技術により、10年の物理的寿命も実現可能になっている。非接触型カードは物理的な接触がないため、接触パッドの摩耗がなく、カード本体の物理的劣化（曲げ、傷等）が主な寿命要因となる。Suicaのような交通系ICカードは、1日2回（往復）使用しても、EEPROMの書き換え回数上限に達するまで100年以上かかる計算になり、実質的にはカード本体の物理的劣化が先に来る。

([出典: Advantidge - Smart Card Durability](https://advantidge.com/smart-card-durability-government-id-card-printing-applications/))
([出典: Nitrokey - Durability of EEPROM](https://support.nitrokey.com/t/durability-of-nitrokey-hsm-what-is-a-write-cycle/5627))

### Q9: なぜクレジットカードのICチップは左側に配置されているのか？

**A:** ICチップの位置はISO/IEC 7816-2で厳密に規定されている。具体的には、カードの左端から約8.5mm（0.34インチ）、上端から約25.4mm（1インチ）の位置にチップの中心が来るよう定められている。この位置が左側に設定された理由は、カードリーダーの機械的設計と人間工学に基づいている。カードリーダーは、カードが挿入された際に接触バネがチップのパッドに確実に接触する必要があり、カードの挿入方向（通常は長辺方向）に対して手前側にチップを配置することで、カードが完全に挿入されなくても接触が確立しやすくなる。また、右利きの人がカードを持って挿入する際の自然な動作を考慮し、チップが視認しやすい位置に配置されている。この規格は1988年に初版が発行され、世界中のカードリーダーとの互換性を確保するために、すべてのICカード発行者がこの位置を遵守している。なお、磁気ストライプの位置（カード裏面上部）もISO/IEC 7811で規定されており、両者が干渉しないよう設計されている。

([出典: Wikipedia - ISO/IEC 7816](https://en.wikipedia.org/wiki/ISO/IEC_7816))
([出典: Remitly - Credit Card Size Facts](https://blog.remitly.com/finance/credit-card-size/))

### Q10: デュアルインターフェースカードとは何か？接触と非接触で同じチップを使っているのか？

**A:** デュアルインターフェースカードとは、1枚のカードに接触型インターフェース（ISO/IEC 7816準拠のコンタクトパッド）と非接触型インターフェース（ISO/IEC 14443準拠のアンテナ）の両方を搭載したカードである。最大の特徴は、接触・非接触の両方が同一のICチップを共有している点にある。チップ内部には接触用と非接触用の2つの通信インターフェースコントローラが搭載されており、どちらのインターフェースからアクセスしても、同じセキュアメモリ、同じアプリケーション、同じ暗号鍵にアクセスできる。これにより、ATMではカードを挿入してPIN認証付きの高額取引を行い、コンビニではカードをかざしてPIN不要の少額決済を行うといった使い分けが1枚のカードで可能になる。なお、「ハイブリッドカード」という類似の用語があるが、これは接触用チップと非接触用チップを別々に搭載したカードを指す場合があり、デュアルインターフェースカード（単一チップ）とは区別される。現代のクレジットカード・デビットカードの多くはデュアルインターフェースカードであり、カード表面のコンタクトパッドとカード内部のアンテナコイルが同一チップに接続されている。

([出典: VARIUSCARD - Dual Interface Chip Card](https://www.variuscard.com/plastic-cards/smartcard-rfid-nfc-mifare/dual-interface-chip-card/?lang=en))
([出典: SuperMoney - Dual Interface Chip Cards](https://www.supermoney.com/encyclopedia/dual-card))

### Q11: ICカードのOSがハッキングされた事例はあるのか？

**A:** ICカードのOSやセキュリティが破られた事例はいくつか報告されている。最も有名なのは、2008年にオランダのラドバウド大学の研究者がNXP製MIFARE Classicチップの独自暗号「CRYPTO1」を解読した事件である。MIFARE Classicはロンドンの交通系ICカード「Oyster Card」をはじめ世界中で10億枚以上使用されていたが、暗号の設計が脆弱であり、数分で秘密鍵を回復できることが実証された。セキュリティ専門家のBruce Schneierはこの暗号を「幼稚園レベル」と評した。2013年には、ドイツのセキュリティ研究者Karsten Nohlが、古いDES暗号を使用するSIMカード（Java Cardベース）の脆弱性を発見し、推定7.5億枚のSIMカードが遠隔攻撃に対して脆弱であることを報告した。2019年には、ポーランドのSecurity Explorations社がOracle Java Card 3.1に18件の脆弱性を発見し、Java Card VMのメモリ安全性を破ってカードメモリへの完全アクセスやネイティブコード実行が可能であることを実証した。ただし、これらの多くは研究環境での実証であり、現代の高セキュリティカード（Common Criteria EAL5+/EAL6+認証取得チップ）への実用的な攻撃は極めて困難である。MIFARE Classic以降、NXPはMIFARE DESFire（AES暗号）等のより安全な後継製品に移行している。

([出典: The Guardian - Why Being Open about Security Makes Us All Safer](https://www.theguardian.com/technology/2008/aug/07/hacking.security))
([出典: Security Explorations - Java Card Vulnerabilities](https://security-explorations.com/java-card-news1.html))
([出典: The Guardian - SIM Card Flaw](https://www.theguardian.com/technology/2013/aug/01/sim-card-flaw-cellphone-hackers-karsten-nohl))

### Q12: ICカードにアプリケーションを後から追加できるのか？

**A:** マルチアプリケーション対応のICカードOS（Java Card、MULTOS等）を搭載したカードであれば、カード発行後にアプリケーション（アプレット）を追加・更新・削除することが可能である。Java Cardの場合、GlobalPlatform仕様に基づくセキュアチャネルを通じて、認証されたカード管理者がリモートでアプレットをインストールできる。GlobalPlatformは、カード上のアプリケーションのライフサイクル管理（インストール、有効化、無効化、削除）を標準化した業界仕様であり、Issuer Security Domain（ISD）と呼ばれる管理領域を通じてセキュアなアプリケーション管理を実現する。MULTOSでは、公開鍵暗号に基づくKMA（Key Management Authority）システムにより、カードのアクティブライフサイクル中にアプリケーションの動的ロード・更新・削除が可能である。ただし、すべてのICカードがこの機能を持つわけではない。固定機能型のネイティブOS搭載カードや、メモリカード（MIFARE Classic等）では、製造時に書き込まれた機能のみが利用可能であり、後からアプリケーションを追加することはできない。スマートフォンのおサイフケータイやApple Payでは、セキュアエレメント上のJava Card環境にOTA（Over The Air）でアプレットを配信する仕組みが実用化されている。

([出典: Wikipedia - GlobalPlatform](https://en.wikipedia.org/wiki/GlobalPlatform))
([出典: Wikipedia - MULTOS](https://en.wikipedia.org/wiki/MULTOS))

---

## 参考文献・出典一覧

### Wikipedia
- [Smart card](https://en.wikipedia.org/wiki/Smart_card)
- [Helmut Gröttrup](https://en.wikipedia.org/wiki/Helmut_Gr%C3%B6ttrup)
- [Jürgen Dethloff](https://en.wikipedia.org/wiki/J%C3%BCrgen_Dethloff)
- [ISO/IEC 7816](https://en.wikipedia.org/wiki/ISO/IEC_7816)
- [ISO/IEC 14443](https://en.wikipedia.org/wiki/ISO/IEC_14443)
- [FeliCa](https://en.wikipedia.org/wiki/FeliCa)
- [Suica](https://en.wikipedia.org/wiki/Suica)
- [Java Card](https://en.wikipedia.org/wiki/Java_Card)
- [MULTOS](https://en.wikipedia.org/wiki/MULTOS)
- [EMV](https://en.wikipedia.org/wiki/EMV)
- [CB Bank Card Group](https://en.wikipedia.org/wiki/CB_Bank_Card_Group)

### 企業・組織サイト
- [Sony - FeliCa Overview](https://www.sony.co.jp/en/Products/felica/about/)
- [Sony - FeliCa Scheme](https://www.sony.co.jp/en/Products/felica/about/scheme.html)
- [Thales Group - ISO 14443](https://www.thalesgroup.com/en/markets/digital-identity-and-security/technology/iso14443/)
- [CardWerk - Smart Card Technology](https://cardwerk.com/smart-card-technology/)
- [CardWerk - MULTOS](https://cardwerk.com/multos-multi-application-smart-chip-card-operating-system/)
- [Oracle - Java Card](https://www.oracle.com/java/java-card/)
- [Microcosm - Smart card standards explained](https://www.microcosm.com/blog/smart-card-standards-explained)

### 技術解説・ニュース
- [BNP Paribas History - Smart cards (Part 1)](https://histoire.bnpparibas/en/smart-cards-a-french-invention-that-revolutionised-payments-12-before-the-chip/)
- [BNP Paribas History - Smart cards (Part 2)](https://histoire.bnpparibas/en/smart-cards-a-french-invention-that-revolutionised-payments-22-across-the-world/)
- [Heise - 43 patents and a signet ring](https://www.heise.de/en/background/Zahlen-bitte-43-patents-and-a-signet-ring-the-development-of-the-smart-card-9871149.html)
- [Heise - Suica in Tokyo](https://www.heise.de/en/news/Suica-in-Tokyo-How-a-railroad-company-invented-electronic-money-10253348.html)
- [The Guardian - Roland Moreno obituary](https://theguardian.com/technology/2012/apr/30/roland-moreno)
- [Google Arts & Culture - Roland Moreno](https://artsandculture.google.com/story/roland-moreno-s-ubiquitous-invention-archives-moreno/IgVxBPG64UEjJw?hl=en)
- [SmartCardFocus - Smart card operating systems](https://buzz.smartcardfocus.com/smart-card-operating-systems/)
- [EBA - EMV offline data authentication](https://www.eba.europa.eu/single-rule-book-qa/qna/view/publicId/2018_4052)
- [Finextra - SDA vs DDA](https://www.finextra.com/blogposting/3355/the-quest-for-security-sda-vs-dda)
- [Medium - Dynamic Data Authentication](https://medium.com/@aymenababsa1/dynamic-data-authentication-dda-0a7345d62c39)
- [SSH Academy - Smart Card Authentication](https://www.ssh.com/academy/getting-started-with-smart-card-authentication-for-business-systems)

### 製造関連
- [PiotecGlobal - Chip Module Packaging](https://www.piotecglobal.com/chip-module-packaging-machine-in-smart-card-manufacturing.html)
- [ICMA - Prelaminated Inlays](https://icma.com/prelaminated-inlays-the-brain-of-a-smart-card/)
- [RFID-Pro - How Is A Smart Card Produced](https://rfid-pro.com/how-is-a-smart-card-produced/)
- [PlasticsDecorating - Card Market Introduction](https://plasticsdecorating.com/articles/2017/the-card-market-an-introduction-to-process-and-materials/)

---

> **免責事項**: 本レポートは公開情報に基づく技術調査であり、情報の正確性について最善の努力を払っていますが、完全性を保証するものではありません。各出典の情報は参照時点のものであり、最新の状況と異なる場合があります。
