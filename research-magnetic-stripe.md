# 磁気ストライプカード技術 — 総合調査レポート

---

## 目次

1. [磁気ストライプ以前の技術](#1-磁気ストライプ以前の技術)
2. [磁気ストライプの発明 — Forrest Parryの物語](#2-磁気ストライプの発明--forrest-parryの物語)
3. [IBM Information Records Divisionでの開発過程](#3-ibm-information-records-divisionでの開発過程)
4. [磁気ストライプの物理的構造](#4-磁気ストライプの物理的構造)
5. [ISO規格の詳細](#5-iso規格の詳細)
6. [保磁力（Coercivity）の違い：Lo-Co vs Hi-Co](#6-保磁力coercivityの違いlo-co-vs-hi-co)
7. [磁気ストライプに記録されるデータフォーマット](#7-磁気ストライプに記録されるデータフォーマット)
8. [POS端末の発展史](#8-pos端末の発展史)
9. [スキミング技術と対策の歴史](#9-スキミング技術と対策の歴史)
10. [磁気ストライプの段階的廃止の動き](#10-磁気ストライプの段階的廃止の動き)

---

## 1. 磁気ストライプ以前の技術

磁気ストライプカードが登場する以前、消費者信用の世界では様々な物理的識別手段が使われていた。

### 1.1 チャージコイン（Charge Coin）

チャージコインは、1890年頃から百貨店や小売店が信用顧客に発行した小型の金属トークンである。形状は円形、シャツ型、靴下型など多様で、裏面に顧客の口座番号が刻印されていた。店員はこのコインを売上伝票に押し付けて口座番号を転写し、信用取引を記録した。一部の店舗では1959年まで使用が続いた。
([出典: American Credit Card Collectors Society](https://www.creditcollectibles.com/charge-coins-circa-1865-1959/))
([出典: Jewish Museum of Maryland](https://jewishmuseummd.org/charge-it/))

### 1.2 チャージプレート（Charga-Plate）

1928年に開発されたCharga-Plateは、クレジットカードの直接的な前身である。Farrington Manufacturing Co.の商標で、軍の認識票（ドッグタグ）に似た金属製プレートに顧客の名前・住所・口座番号がエンボス加工されていた。小さな紙のカードが裏面に挟まれ、署名欄として機能した。1930年代から1950年代後半にかけて米国で広く使用され、大規模小売店が常連客に発行した。一部のケースでは、プレートは顧客ではなく発行店舗側で保管されていた。
([出典: National Museum of American History](https://americanhistory.si.edu/collections/search/object/nmah_1251614))
([出典: History of Information](https://historyofinformation.com/detail.php?id=1710))

### 1.3 手動インプリンター（Knuckle Buster）

クレジットカードのエンボス文字を利用した手動インプリンター（通称「ナックルバスター」「ZipZap機」）は、電子POS端末が普及する以前の主要な決済処理手段であった。カードを装置にセットし、カーボンコピー式の売上伝票の上でスライダーを往復させることで、カード番号・名義人名・有効期限を物理的に転写した。操作時に指の関節を痛めやすいことから「ナックルバスター」の俗称がついた。
([出典: Wikipedia - Credit card imprinter](https://en.wikipedia.org/wiki/Credit_card_imprinter))

---

## 2. 磁気ストライプの発明 — Forrest Parryの物語

### 2.1 Forrest Corry Parry（1921年7月4日 – 2005年12月31日）

Forrest Parryは、ユタ州シーダーシティ生まれのアメリカ人エンジニアである。Branch Agricultural College（現サザンユタ大学）を経て、1942年にアナポリスの米国海軍兵学校に入学、1945年6月に卒業した。朝鮮戦争では駆逐艦USS Walkeに乗艦し、魚雷または機雷の被弾で26名が戦死・40名が負傷する事態に際し、第一士官兼ダメージコントロール担当として武勇銅星章（Bronze Star with Valor）を受章した。
([出典: Wikipedia - Forrest Parry](https://en.wikipedia.org/wiki/Forrest_Parry))

1952年に海軍を退役後、ローレンス・リバモア国立研究所に勤務し、Dorothea Tilliaと結婚。5人の子供を育てた。その後Dow Chemical、Unette Corporationを経て、1957年5月にIBMでのキャリアを開始した。主にミネソタ州ロチェスターで勤務し、高速プリンター、光学文字読取装置、UPC（統一商品コード）チェックアウトシステム、郵便物のバーコード印刷用先進光学文字読取装置（AOCR）などを開発した。
([出典: Wikipedia - Forrest Parry](https://en.wikipedia.org/wiki/Forrest_Parry))

### 2.2 発明の経緯 — 妻Dorotheaのアイロン

1960年、Parryは米国政府（CIA）向けのセキュリティIDカード開発プロジェクトに従事していた。当時主流だったリール式磁気テープの技術を応用し、プラスチックカードに短い磁気テープ片を貼り付けるというアイデアを思いついた。しかし、試したあらゆる接着剤がテープを歪ませ、データの読み取りが不可能になるという問題に直面した。

ある日、解決策が見つからないまま帰宅したParryは、妻のDorotheaがアイロンで衣服をプレスしているところに出くわした。彼が接着の問題を説明すると、Dorotheaは「そのアイロンを使ってテープをカードに溶着させてみたら？」と提案した。Parryが試したところ、アイロンの熱がちょうどテープをカードに接着させるのに十分な温度であり、見事に成功した。この偶然の発見が、磁気ストライプカードの誕生につながった。
([出典: IBM History - The magnetic stripe](https://www.ibm.com/history/magnetic-stripe))
([出典: Wikipedia - Forrest Parry](https://en.wikipedia.org/wiki/Forrest_Parry))
([出典: Hackaday - Farewell Magnetic Stripe](https://hackaday.com/2024/08/21/farewell-magnetic-stripe/))

Parryの最初の技術開示は、IBM Technical Disclosure Bulletin, "Identification Card", Vol. 3, No. 6, 1960年11月6日に掲載された。

---

## 3. IBM Information Records Divisionでの開発過程

### 3.1 標準化への道（1969年〜）

1960年代後半、銀行業界・小売業界・交通業界など複数の産業がPOS取引の効率化を求めていた。1969年、IBMはプロジェクトマネージャーのJerome Svigalsの主導のもと、磁気ストライプ技術の標準化を推進し始めた。
([出典: IBM History - The magnetic stripe](https://www.ibm.com/history/magnetic-stripe))

### 3.2 社内の抵抗

IBM内部では、磁気ストライプ市場への積極的な参入に対して全員が賛成していたわけではなかった。Svigalsは後に、IBM取締役会でのプレゼンテーション中にCEOのThomas J. Watson Jr.が戦略に完全には賛同していなかったことを回想している。その理由は「母がクレジットカードを好まない」というものだった。また、エンジニアリング部門はセキュリティの欠如を懸念し、マーケティング部門はIBMの大口顧客が提案する代替技術との競合を問題視した。それでもIBMは事業に参入し、すぐにリーダーとなった。
([出典: IBM History - The magnetic stripe](https://www.ibm.com/history/magnetic-stripe))
([出典: Computer History Museum](https://www.computerhistory.org/collections/catalog/102746035))

### 3.3 マーケティング組織の移管

1970年、IBMのDPD（Data Processing Division）からInformation Records Divisionへマーケティング組織が移管され、磁気ストライプ付きエンコードカードの販売・マーケティング戦略が本格的に開始された。
([出典: Daray JG - Magnetic Stripe Reader](https://darayjg.wordpress.com/magnetic-stripe-reader/))

### 3.4 実証実験：オヘア空港（1970年）

1970年、IBMはアメリカン航空およびアメリカン・エキスプレスと提携し、シカゴ・オヘア空港でセルフサービス発券システムの実証実験を行った。乗客は磁気ストライプ付きクレジットカードをキオスクに通して予約・購入ができ、チケットと搭乗券をキオスクまたは有人カウンターで受け取ることができた。乗客はキオスクに殺到し、実験は成功を収めた。
([出典: IBM History - The magnetic stripe](https://www.ibm.com/history/magnetic-stripe))

### 3.5 銀行業界の採用とコスト低下

銀行業界は導入コストの高さから磁気ストライプの採用に慎重だった。高速で磁気ストライプを安定的に貼付できる機械の開発には数年を要し、当初のカード1枚あたりのコストは約2ドルと高額だった。しかし、生産量の増加に伴いコストは5セント未満にまで低下した。1970年には米国家庭のわずか16%しか銀行カードを保有していなかったが、1998年には3分の2以上が保有するようになった。
([出典: IBM History - The magnetic stripe](https://www.ibm.com/history/magnetic-stripe))

---

## 4. 磁気ストライプの物理的構造

### 4.1 概要

磁気ストライプは、カード裏面に貼付された酸化鉄を含む磁性体の帯であり、最大3本の平行なトラックにデータが記録される。各トラックの高さは約0.110インチ（約2.79mm）で、それぞれ独立したデータ行として機能する。
([出典: SecureID News](https://www.secureidnews.com/news-item/magnetic-stripes-more-than-you-ever-wanted-to-know/))

### 4.2 Track 1（IATA — 国際航空運送協会）

| 項目 | 仕様 |
|------|------|
| 記録密度 | 210 BPI（bits per inch） |
| 文字構成 | 6ビット + パリティビット（7ビット/文字） |
| 最大文字数 | 79文字（英数字） |
| 文字セット | ALPHA（英数字・記号） |
| 用途 | 航空券予約システム用に国際航空運送協会（IATA）が策定。カード名義人名を含む |
| 読み書き | 読み取り専用（Read-Only） |

Track 1はIATAが開発したフォーマットで、英数字を含むため名義人名などの情報を格納できる。金融取引カードではISO/IEC 7813で規定されるFormat Code "B"が使用される。
([出典: HowStuffWorks](http://money.howstuffworks.com/personal-finance/debt-management/magnetic-stripe-credit-card1.htm))
([出典: Wikipedia - ISO/IEC 7813](https://en.wikipedia.org/wiki/ISO/IEC_7813))

### 4.3 Track 2（ABA — 米国銀行協会）

| 項目 | 仕様 |
|------|------|
| 記録密度 | 75 BPI |
| 文字構成 | 4ビット + パリティビット（5ビット/文字） |
| 最大文字数 | 40文字（数字のみ） |
| 文字セット | BCD（二進化十進数） |
| 用途 | 米国銀行協会（ABA）が策定。金融取引の主要トラック |
| 読み書き | 読み取り専用（Read-Only） |

Track 2は金融取引で最も広く使用されるトラックであり、口座番号・有効期限・サービスコードなどの基本情報を格納する。Track 1より低密度だが、よりコンパクトな文字エンコーディングを使用する。
([出典: HowStuffWorks](http://money.howstuffworks.com/personal-finance/debt-management/magnetic-stripe-credit-card1.htm))
([出典: Authorize.Net](https://support.authorize.net/knowledgebase/Knowledgearticle/?code=000001235))

### 4.4 Track 3（THRIFT — 貯蓄金融機関）

| 項目 | 仕様 |
|------|------|
| 記録密度 | 210 BPI |
| 文字構成 | 4ビット + パリティビット（5ビット/文字） |
| 最大文字数 | 107文字（数字のみ） |
| 文字セット | BCD（二進化十進数） |
| 用途 | 貯蓄金融機関向け。読み書き可能 |
| 読み書き | 読み書き可能（Read-Write） |

Track 3はISO 4909で規定され、読み書き可能な唯一のトラックである。主要な国際カードネットワークではほとんど使用されておらず、多くの決済カードには物理的に存在しない場合もある。ドイツでは例外的に、EMV ICCの「SECCOS」規格が採用される以前、デビットカード処理の認証・清算情報の主要ソースとしてTrack 3が国内で使用されていた。
([出典: Wikipedia - ISO/IEC 7813](https://en.wikipedia.org/wiki/ISO/IEC_7813))
([出典: Authorize.Net](https://support.authorize.net/knowledgebase/Knowledgearticle/?code=000001235))

### 4.5 3トラックの比較表

| 特性 | Track 1 | Track 2 | Track 3 |
|------|---------|---------|---------|
| 策定機関 | IATA | ABA | THRIFT |
| 記録密度 | 210 BPI | 75 BPI | 210 BPI |
| ビット/文字 | 7 | 5 | 5 |
| 最大文字数 | 79 | 40 | 107 |
| 文字種 | 英数字 | 数字のみ | 数字のみ |
| 読み書き | 読み取り専用 | 読み取り専用 | 読み書き可能 |
| 主な用途 | 航空・金融 | 金融（主要） | ほぼ未使用 |

---

## 5. ISO規格の詳細

### 5.1 ISO/IEC 7810 — 識別カードの物理的特性

ISO/IEC 7810は、識別カードの物理的特性を規定する国際規格である。3種類のカードサイズを定義している。

| カード種別 | 寸法 | 主な用途 |
|-----------|------|---------|
| ID-1 | 85.60 × 53.98 × 0.76 mm | クレジットカード、銀行カード、運転免許証 |
| ID-2 | 105 × 74 mm | ドイツの身分証明書など |
| ID-3 | 125 × 88 mm | パスポート |

ID-1カードの角の半径は3.18mmと規定されている。材質はポリ塩化ビニル（PVC）、ポリ塩化ビニル酢酸塩、または「同等以上の性能を持つ材料」が要求される。この規格に準拠することで、カードリーダーやインプリンターでの確実な読み取りとエンボス文字の転写が保証される。
([出典: ISO/IEC 7810 規格情報](https://webstore.ansi.org/standards/iso/isoiec78107811identification))

### 5.2 ISO/IEC 7811 — 識別カードの記録技術

ISO/IEC 7811は、識別カードの記録技術に関する9部構成の規格群である。

| パート | 内容 |
|--------|------|
| Part 1 | エンボス加工 |
| Part 2 | 磁気ストライプ — 低保磁力（Lo-Co） |
| Part 3 | ID-1カードのエンボス文字の位置（Part 1に改訂統合済） |
| Part 4 | 読み取り専用磁気トラックの位置 — Track 1, 2（Part 2に改訂統合済） |
| Part 5 | 読み書き磁気トラックの位置 — Track 3（Part 2に改訂統合済） |
| Part 6 | 磁気ストライプ — 高保磁力（Hi-Co） |
| Part 7 | 磁気ストライプ — 高保磁力・高密度（Part 6の10倍の容量） |
| Part 8 | 磁気ストライプ — 保磁力 51.7 kA/m（650 Oe）（ホテルキーカード向け） |
| Part 9 | 触覚識別マーク（視覚障害者向け） |

([出典: Wikipedia - ISO/IEC 7811](https://en.wikipedia.org/wiki/ISO/IEC_7811))
([出典: ISO公式 - Part 2](https://www.iso.org/standard/73638.html))
([出典: ISO公式 - Part 6](https://www.iso.org/standard/73639.html))

### 5.3 ISO/IEC 7813 — 金融取引カード

ISO/IEC 7813は、ATMカードやクレジットカードなどの金融取引カードの特性を定義する国際規格である。以下を規定する：

- 物理的特性（サイズ、形状、磁気ストライプの位置など — ISO/IEC 7811を参照）
- エンボス文字（ISO/IEC 7811を参照）
- 有効期限のエンボス形式（MM/YYまたはMM-YY）
- 接触型ICチップ（ISO/IEC 7816-1を参照）
- 非接触型ICチップ（ISO/IEC 10536-1、ISO/IEC 14443-1、ISO/IEC 15693-1を参照）
- Track 1およびTrack 2の磁気トラックデータ構造

([出典: Wikipedia - ISO/IEC 7813](https://en.wikipedia.org/wiki/ISO/IEC_7813))
([出典: ISO/IEC 7813:2006](https://www.standards.iteh.ai/catalog/standards/iso/7f23d4af-d5c5-40e3-bf9c-3d9bdba4da1d/iso-iec-7813-2006))

---

## 6. 保磁力（Coercivity）の違い：Lo-Co vs Hi-Co

### 6.1 保磁力とは

保磁力（Coercivity）とは、磁化された材料の磁化を消去するために必要な外部磁場の強さを示す指標であり、単位はエルステッド（Oe）で表される。保磁力が高いほど、データの消去・書き換えが困難であり、耐久性が高い。

### 6.2 Lo-Co（低保磁力）カード

| 項目 | 仕様 |
|------|------|
| 保磁力 | 約300 Oe |
| ストライプの色 | 茶色（ブラウン） |
| エンコード強度 | 低強度磁場 |
| 耐久性 | 低い（外部磁場の影響を受けやすい） |
| コスト | 安価 |
| 主な用途 | ホテルキーカード、ギフトカード、短期利用カード |

Lo-Coカードは低強度の磁場でエンコードされるため、製造コストが低い反面、強い磁石や電子機器の近くに置くとデータが消去されるリスクがある。
([出典: ANSI Blog - Low Coercivity](https://blog.ansi.org/ansi/iso-iec-7811-2-2018-low-coercivity-magnetic-stripe/))
([出典: Alphacard](https://www.alphacard.com/id-cards/hi-co-lo-co))

### 6.3 Hi-Co（高保磁力）カード

| 項目 | 仕様 |
|------|------|
| 保磁力 | 2,750 Oe（標準）〜 4,000 Oe以上 |
| ストライプの色 | 黒色（ブラック） |
| エンコード強度 | 高強度磁場 |
| 耐久性 | 高い（消磁されにくい） |
| コスト | Lo-Coより高価 |
| 主な用途 | クレジットカード、デビットカード、社員証、長期利用カード |

Hi-Coカードはより強い磁場でエンコードされるため、日常的な磁場への曝露に対して高い耐性を持つ。クレジットカードやデビットカードなど、頻繁に使用され長寿命が求められるカードに適している。
([出典: ANSI Blog - High Coercivity](https://blog.ansi.org/ansi/iso-iec-7811-6-2018-high-coercivity-magnetic-stripe/))
([出典: Allegion](http://kc.allegion.com/kb/article/magnetic-stripe-card-coersivity/))

### 6.4 中間保磁力（650 Oe）

ISO/IEC 7811-8で規定される保磁力51.7 kA/m（650 Oe）のカードは、Lo-CoとHi-Coの中間に位置し、主にホテルの客室入退室システムで世界的に使用されている。
([出典: ANSI Webstore - ISO/IEC 7811-8](https://webstore.ansi.org/standards/incits/incitsisoiec781120082011))

### 6.5 比較表

| 特性 | Lo-Co | 中間 | Hi-Co |
|------|-------|------|-------|
| 保磁力 | 300 Oe | 650 Oe | 2,750〜4,000 Oe |
| ISO規格 | 7811-2 | 7811-8 | 7811-6 |
| ストライプ色 | 茶色 | — | 黒色 |
| 耐久性 | 低 | 中 | 高 |
| コスト | 低 | 中 | 高 |
| 主な用途 | 短期カード | ホテルキー | 金融カード |

---

## 7. 磁気ストライプに記録されるデータフォーマット

### 7.1 Track 1 データ構造（ISO/IEC 7813 Format B）

```
%B4815881002867896^YATES/EUGENE JOHN         ^37829821000123456789?
```

| フィールド | 記号 | 内容 |
|-----------|------|------|
| SS | `%` | 開始センチネル（Start Sentinel） |
| FC | `B` | フォーマットコード（"B" = 金融取引用、"A" = 独自用途予約） |
| PAN | — | 支払カード番号（最大19桁） |
| FS | `^` | フィールドセパレータ |
| NM | — | カード名義人名（2〜26文字、姓/名の区切りを含む） |
| FS | `^` | フィールドセパレータ |
| ED | — | 有効期限（4桁：YYMM）または `^` |
| SC | — | サービスコード（3桁）または `^` |
| DD | — | 任意データ（残りの文字数分） |
| ES | `?` | 終了センチネル（End Sentinel） |
| LRC | — | 縦方向冗長検査（Longitudinal Redundancy Check） |

([出典: Wikipedia - ISO/IEC 7813](https://en.wikipedia.org/wiki/ISO/IEC_7813))

### 7.2 Track 2 データ構造

```
;4815881002867896=3782982100012345678?
```

| フィールド | 記号 | 内容 |
|-----------|------|------|
| SS | `;` | 開始センチネル |
| PAN | — | 主口座番号（最大19桁、ISO/IEC 7812-1準拠） |
| FS | `=` | フィールドセパレータ |
| ED | — | 有効期限（YYMM）または `=`（なしの場合） |
| SC | — | サービスコード（3桁）または `=`（なしの場合） |
| DD | — | 任意データ（残りの桁数分） |
| ES | `?` | 終了センチネル |
| LRC | — | 縦方向冗長検査 |

([出典: Wikipedia - ISO/IEC 7813](https://en.wikipedia.org/wiki/ISO/IEC_7813))

### 7.3 サービスコードの意味

サービスコードは3桁の数字で、カードの利用条件を示す。

| 桁 | 値 | 意味 |
|----|---|------|
| 第1桁 | 1 | 国際利用可能 |
| | 2 | 国際利用可能（ICチップ搭載） |
| | 5 | 国内利用のみ |
| | 6 | 国内利用のみ（ICチップ搭載） |
| 第2桁 | 0 | 制限なし |
| | 2 | 発行者に認証要求 |
| | 4 | ATMのみ |
| 第3桁 | 0 | 制限なし、PIN不要 |
| | 1 | 制限なし |
| | 3 | ATMのみ、PIN必要 |
| | 7 | 制限なし、PIN必要 |

### 7.4 Luhnチェックディジット

カード番号（PAN）の妥当性は、Luhnアルゴリズム（Mod 10アルゴリズム）で検証される。偶数桁の数字を2倍し（9を超える場合は9を引く）、全桁を合計して10の倍数になれば有効な番号である。
([出典: QSL.net - Magnetic stripe examples](https://www.qsl.net/kb1efz/magstripe/extrawork/magexam1.html))

### 7.5 CVV（Card Verification Value）

磁気ストライプの任意データ領域には、CVV（Card Verification Value）と呼ばれる秘密コードが含まれる。これはカード番号・有効期限・サービスコードと発行者の暗号鍵から生成される値で、カードの真正性を検証するために使用される。ただし、磁気ストライプのCVVは静的データであるため、一度コピーされると偽造カードの作成に悪用される脆弱性がある。
([出典: Wired](https://www.wired.com/2014/09/emv/))

---

## 8. POS端末の発展史

### 8.1 前史：機械式レジスター（1879年〜）

1879年、オハイオ州の酒場経営者James Rittyが最初のキャッシュレジスターを発明した。従業員の不正を防止するため、取引を機械的に記録する装置として考案された。その後、National Cash Register Company（NCR）がこの技術を商業化し、小売業の基盤技術となった。
([出典: The Retail Exec](https://theretailexec.com/payment-processing/pos-system-history/))

### 8.2 手動インプリンター時代（1950年代〜1970年代）

クレジットカードの普及に伴い、手動インプリンター（ナックルバスター）が標準的な決済処理手段となった。加盟店はカードのエンボス文字をカーボンコピー伝票に転写し、伝票を銀行に送付して精算を行った。この方式では、取引の承認はカード番号を電話で確認するか、定期的に配布される「無効カードリスト」（ホットリスト）と照合する必要があった。
([出典: Wikipedia - Credit card imprinter](https://en.wikipedia.org/wiki/Credit_card_imprinter))

### 8.3 電子キャッシュレジスター（ECR）の登場（1970年代）

1970年代初頭、電子キャッシュレジスター（ECR）が登場した。売上データの記録と基本的な在庫管理が可能になったが、カード決済の電子処理はまだ実現していなかった。
([出典: Silkpay](https://www.silkpay.eu/blog/from-traditional-to-smart-the-modernization-of-pos-terminals))

### 8.4 電子決済端末の誕生（1980年代）

1980年代に入り、カードベースの電子決済を可能にするPOS端末が登場した。

- **1980年**: フランスでIngenico社が設立。Carte Bleueネットワーク向けの決済端末を開発
- **1981年**: ハワイでWilliam MeltonがVeriFone社を設立。電子決済端末の先駆者となる
- **1981年**: EFTPOS（Electronic Funds Transfer at Point of Sale）技術が米国で開発され、1982年に展開開始
- **1978年**: オーストラリアでHypercom社が設立（後に2011年にVeriFoneに買収）

これらの端末は、磁気ストライプリーダーを内蔵し、電話回線を通じてカード発行者のホストコンピュータに接続して、リアルタイムでの取引承認を可能にした。
([出典: Ingenico 40th Anniversary](https://ingenico.com/en/newsroom/blogs/ingenico-40th-anniversary-early-years))
([出典: VeriFone - Wikiwand](https://www.wikiwand.com/en/articles/VeriFone))
([出典: Wikipedia - EFTPOS](https://en.wikipedia.org/wiki/EFTPOS))
([出典: Wikipedia - Hypercom](https://en.wikipedia.org/wiki/Hypercom))

### 8.5 ネットワーク化とリアルタイム処理（1990年代〜）

1990年代には、POS端末のネットワーク化が進み、取引の承認・精算がリアルタイムで行われるようになった。磁気ストライプリーダー、POS端末、データネットワーク、メインフレームコンピュータの組み合わせが、グローバルなクレジットカード産業の触媒となった。年間500億回以上のカードスワイプが行われるようになった。
([出典: IBM History - The magnetic stripe](https://www.ibm.com/history/magnetic-stripe))

### 8.6 EMVチップ端末への移行（2000年代〜）

2000年代以降、EMV（Europay, Mastercard, Visa）チップカード対応端末への移行が進んだ。欧州では比較的早期に移行が進んだが、米国では2015年10月のライアビリティシフト（不正取引の責任が、EMV非対応の加盟店に移転する制度変更）を契機に本格化した。
([出典: Wikiwand - EMV](https://www.wikiwand.com/en/articles/Credit_card_chip))

---

## 9. スキミング技術と対策の歴史

### 9.1 スキミングの出現（1990年代）

磁気ストライプカードの広範な普及に伴い、1990年代にスキミング犯罪が出現した。犯罪者は、ATMや決済端末に小型の不正読取装置（スキマー）を取り付け、カードの磁気ストライプデータをコピーする手法を開発した。初期のスキマーは比較的大型で発見しやすかったが、技術の進歩とともに小型化・精巧化が進んだ。
([出典: MarketingScoop](https://www.marketingscoop.com/tech/what-is-credit-card-skimming-and-how-to-protect-yourself/))
([出典: OneProxy - ATM Skimming](https://oneproxy.pro/wiki/atm-skimming/))

### 9.2 スキミングの手法の進化

#### 第1世代：物理的スキマー（1990年代〜2000年代）
- ATMのカード挿入口に被せる形で設置される外付け型読取装置
- PINを盗むための小型カメラまたは偽キーパッドの併用
- データは内蔵メモリに記録され、犯罪者が後で回収

#### 第2世代：薄型スキマー（2000年代後半〜）
- より薄型・小型化され、発見が困難に
- Bluetooth等の無線通信でデータをリアルタイム送信する機能を搭載

#### 第3世代：シマー（Shimmer）（2010年代〜）
- EMVチップカードを標的とした超薄型デバイス
- カードスロット内部に挿入され、チップとリーダー間の通信を傍受
- 紙のように薄いフレキシブル基板を使用

#### 第4世代：デジタルスキミング（2010年代後半〜）
- オンライン決済ページに悪意のあるJavaScriptコードを注入
- 物理的なデバイスを必要とせず、ソフトウェアベースで動作
- 「Magecart」と呼ばれる攻撃グループが代表的
([出典: Mastercard - Digital Skimming](https://www.mastercard.com/am/en/news-and-trends/stories/2025/digital-skimming-card-testing-defense.html))
([出典: FasterCapital - Card Reader Hacking](https://fastercapital.com/content/Card-Reader-Hacking--Card-Reader-Hacking--The-Frontline-of-Skimming-Fraud.html))

### 9.3 磁気ストライプの根本的脆弱性

磁気ストライプの最大の脆弱性は、データが静的（static）であることにある。ストライプに記録された口座番号・有効期限・CVVは毎回同じデータが読み取られるため、一度コピーされれば完全な偽造カードを作成できる。FBIの推計によると、スキミング犯罪による被害額は年間10億ドル以上に達する。
([出典: Wired](https://www.wired.com/2014/09/emv/))
([出典: Astrill](https://www.astrill.com/blog/credit-card-skimmers/))

### 9.4 対策技術の発展

| 時期 | 対策 |
|------|------|
| 1990年代 | ホログラムシール、署名パネルの改良 |
| 2000年代 | CVV2/CVC2（カード裏面の3桁コード）の導入 |
| 2000年代〜 | EMVチップカードの導入（動的認証データの生成） |
| 2010年代 | 非接触決済（NFC）、トークナイゼーション |
| 2020年代 | AI駆動の不正検知、生体認証、デジタルスキミング対策 |

EMVチップカードは、取引ごとに一意の暗号化コードを生成するため、磁気ストライプのような静的データのコピーによる偽造が原理的に不可能となる。
([出典: Wikiwand - EMV](https://www.wikiwand.com/en/articles/Credit_card_chip))

---

## 10. 磁気ストライプの段階的廃止の動き

### 10.1 Mastercardの廃止計画

Mastercardは2021年8月、磁気ストライプの段階的廃止計画を正式に発表した。

| 時期 | マイルストーン |
|------|-------------|
| 2024年 | 欧州を皮切りに、新規発行カードへの磁気ストライプ搭載が不要に |
| 2027年 | 米国で新規発行チップカードへの磁気ストライプ搭載が不要に |
| 2029年 | 全市場で新規発行カードに磁気ストライプを搭載しない（米国・カナダのプリペイドカードを除く） |
| 2033年 | 流通する全てのMastercardクレジット・デビットカードから磁気ストライプが完全に消滅 |

([出典: Mastercard Newsroom](https://newsroom.mastercard.com/news/perspectives/2021/magnetic-stripe/))
([出典: The Verge](https://www.theverge.com/2021/8/17/22628455/mastercard-magnetic-stripe-phase-out-2024-2033))
([出典: Fintech Futures](https://www.fintechfutures.com/paytech/mastercard-confirms-timescale-for-phasing-out-magnetic-stripe))

### 10.2 Visaおよび業界全体の動向

Visa、Mastercard両社とも、EMVチップ技術への移行を推進している。米国では2015年10月のEMVライアビリティシフトが転換点となり、チップ対応端末の導入が加速した。Visa・Mastercardは磁気ストライプ要件の撤廃タイムラインを発表し、業界全体でチップ専用カードへの移行が進んでいる。
([出典: American Banker](https://www.americanbanker.com/payments/news/how-banks-can-manage-magstripe-cards-extinction))
([出典: Luqra - Magnetic Stripe](https://www.luqra.com/glossary/magnetic-stripe))

### 10.3 磁気ストライプが残る理由

完全廃止までに長い移行期間が設けられている理由は以下の通り：

1. **巨大なインフラ基盤**: 世界中に設置された膨大な数の磁気ストライプリーダーの更新が必要
2. **発展途上国での依存**: チップ対応インフラが未整備の地域が存在
3. **低コスト**: 磁気ストライプカードの製造コストは5セント未満と極めて安価
4. **フォールバック機能**: チップ読取に失敗した場合のバックアップ手段として機能
5. **プリペイドカード市場**: 低コストが重視されるプリペイドカードでは依然として需要がある

### 10.4 磁気ストライプの遺産

磁気ストライプ技術は60年以上にわたり、グローバルな決済インフラの基盤として機能してきた。2018年時点で年間7兆ドル以上のクレジット・デビットカード取引が処理され、年間500億回以上のカードスワイプが行われている。チップカードやモバイル決済に置き換えられつつあるが、現在のグローバルな金融・取引システムは磁気ストライプの遺産の上に構築されている。
([出典: IBM History - The magnetic stripe](https://www.ibm.com/history/magnetic-stripe))

---

## よくある疑問（FAQ）

### Q1: なぜ磁気ストライプは黒色と茶色の2種類があるのか？

**A:** 磁気ストライプの色の違いは、保磁力（Coercivity）の違いに由来する。茶色（ブラウン）のストライプはLo-Co（低保磁力、約300 Oe）カードであり、黒色のストライプはHi-Co（高保磁力、約2,750〜4,000 Oe）カードである。色の違いは磁性体材料の組成の違いによるもので、Lo-Coカードは酸化鉄（γ-Fe₂O₃）を主成分とし茶色を呈する。一方、Hi-Coカードはバリウムフェライトなどの高保磁力材料を使用するため黒色になる。Hi-Coカードは強い磁場でエンコードされるため消磁されにくく、クレジットカードやデビットカードなど長期間・高頻度で使用されるカードに採用される。Lo-Coカードは製造コストが安いため、ホテルキーカードやギフトカードなど短期利用のカードに使われる。
([出典: ANSI Blog - Low Coercivity](https://blog.ansi.org/ansi/iso-iec-7811-2-2018-low-coercivity-magnetic-stripe/))
([出典: ANSI Blog - High Coercivity](https://blog.ansi.org/2018/09/iso-iec-7811-6-2018-high-coercivity-magnetic-stripe/))
([出典: Proxsource - Understanding Magnetic Stripe Encoding](https://www.proxsource.com/resources/understanding-card-technology/overview-encoding-options/magnetic-stripes/))

### Q2: 磁気ストライプのデータはスマートフォンで読み取れるのか？

**A:** 通常のスマートフォンでは磁気ストライプのデータを直接読み取ることはできない。スマートフォンに搭載されているNFC（近距離無線通信）は13.56MHzの電磁波を使用する技術であり、磁気ストライプの物理的な磁気パターンとは原理が全く異なる。磁気ストライプの読み取りには、カードをスワイプして磁気ヘッドで磁束変化を検出する専用のハードウェアが必要である。ただし、SquareリーダーのようなスマートフォンのオーディオジャックやBluetooth接続の外付け磁気カードリーダーを使えば、スマートフォン経由でデータを読み取ることは技術的に可能である。また、かつてSamsung Payが採用していたMST（Magnetic Secure Transmission）技術は、スマートフォンから磁気信号を「送信」して従来の磁気ストライプリーダーで決済を行う仕組みだったが、Galaxy S21（2021年）以降の機種ではMSTのサポートが廃止された。
([出典: Blackview - If NFC can read credit card](https://blackview.hk/blog/guides/if-nfc-can-read-credit-card))
([出典: Wikipedia - Magnetic secure transmission](https://en.wikipedia.org/wiki/Magnetic_secure_transmission))
([出典: The Verge - Galaxy S21 MST](https://on.theverge.com/2021/1/14/22231392/samsung-pay-mst-feature-discontinued-galaxy-s21))

### Q3: なぜTrack 3はほとんど使われなかったのか？

**A:** Track 3が普及しなかった主な理由は、業界標準の策定過程における政治的・技術的な事情にある。Track 1はIATA（国際航空運送協会）、Track 2はABA（米国銀行協会）がそれぞれ策定し、航空業界と金融業界という巨大な利用基盤を持っていた。一方、Track 3はTHRIFT（貯蓄金融機関）向けに設計され、読み書き可能（Read-Write）という特徴を持っていたが、利用基盤が限定的だった。さらに、Track 2だけで金融取引に必要な口座番号・有効期限・サービスコードを十分に格納できたため、Track 3を追加で使用する必要性が薄かった。読み書き可能という特性はオフライン取引の残高管理などに有用だったが、オンラインリアルタイム認証が主流になるにつれ、その利点も失われた。例外的にドイツでは、EMV ICCの「SECCOS」規格が採用される以前、デビットカードの認証・清算にTrack 3が国内で使用されていた。
([出典: Authorize.Net - Magnetic stripe tracks](https://support.authorize.net/knowledgebase/Knowledgearticle/?code=000001235))
([出典: Wikipedia - ISO/IEC 7813](https://en.wikipedia.org/wiki/ISO/IEC_7813))
([出典: ClearlyPayments - Track 1, 2, and 3 Data](https://www.clearlypayments.com/blog/what-is-track-1-2-and-3-data-in-magnetic-stripe-credit-cards/))

### Q4: 磁気ストライプカードを磁石の近くに置くと本当にデータが消えるのか？

**A:** はい、十分に強い磁石に近づけると磁気ストライプのデータは消去（消磁）される。磁気ストライプは微小な酸化鉄粒子の磁化方向のパターンとしてデータを記録しており、外部の強い磁場がこのパターンを乱すとデータが読み取れなくなる。ただし、影響の程度はカードの保磁力に依存する。Lo-Coカード（300 Oe）は冷蔵庫のマグネット程度でも長時間接触すれば消磁される可能性がある。一方、Hi-Coカード（2,750 Oe以上）は日常的な磁場（スマートフォンのスピーカー、財布の磁気留め具など）では通常影響を受けない。ただし、ネオジム磁石のような強力な磁石（数千〜1万Oe以上）に直接接触させれば、Hi-Coカードでも消磁される。なお、EMVチップやNFCアンテナは磁場の影響を受けないため、磁気ストライプが消磁されてもチップ決済やタッチ決済は引き続き利用可能である。
([出典: Goudsmit UK - Credit cards vs magnets](https://www.goudsmit.co.uk/credit-cards-vs-magnets-how-does-it-work-goudsmit-uk))
([出典: AccountingInsights - How to Prevent Demagnetized Credit Card](https://accountinginsights.org/how-to-prevent-and-fix-a-demagnetized-credit-card/))
([出典: Stanford Magnets - Can magnets erase magnetic stripes](https://stanfordmagnets.wordpress.com/2014/09/10/can-magnets-erase-the-magnetic-stripes-on-your-credit-cards/))

### Q5: CVV1（磁気ストライプ上）とCVV2（カード裏面印刷）は何が違うのか？なぜ2つあるのか？

**A:** CVV1とCVV2は、いずれもカード番号・有効期限と発行者の暗号鍵から生成される検証値だが、用途と格納場所が異なる。CVV1は磁気ストライプのTrack 2の任意データ領域に暗号化されて記録されており、カードを物理的にスワイプする「対面取引（Card-Present）」で使用される。POS端末がストライプを読み取る際に自動的に検証され、カードが物理的に存在することを確認する。一方、CVV2はカード裏面（Amexの場合は表面）に印刷された3桁（Amexは4桁）のコードで、オンラインショッピングや電話注文など「非対面取引（Card-Not-Present）」で使用される。CVV2が別途必要になった背景には、1990年代後半からのEコマースの急成長がある。磁気ストライプを読み取れないオンライン取引では、CVV1による検証ができないため、カードの物理的所持を間接的に確認する手段としてCVV2が導入された。Visaは1994年にCVV1を導入し、その後CVV2を追加した。両者は異なるアルゴリズムで生成されるため、CVV1の値からCVV2を推測することはできない。
([出典: Host Merchant Services - CVV Codes](https://hostmerchantservices.com/2013/07/cvv-codes-why-do-they-exist/))
([出典: Luqra - CVV/CVV2](https://www.luqra.com/glossary/cvv-cvv2/))
([出典: Santander - What is the CVV](https://www.santander.com/en/stories/cvv-bank-card))

### Q6: なぜ磁気ストライプの廃止に2033年までかかるのか？もっと早くできないのか？

**A:** Mastercardが2033年を完全廃止の目標としている理由は、グローバルな決済インフラの規模と複雑さにある。第一に、世界中に設置された数千万台のPOS端末・ATMの更新が必要であり、特に発展途上国ではチップ対応インフラが未整備の地域が多い。第二に、クレジットカードの有効期限は通常3〜5年であるため、磁気ストライプ付きカードが市場から自然に消滅するまでに数年のサイクルが必要となる。第三に、プリペイドカード市場では低コストの磁気ストライプが依然として重要であり、代替手段への移行に時間がかかる。Mastercardの段階的計画では、2024年に欧州で新規カードへの搭載を任意化し、2027年に米国で同様の措置を取り、2029年に全市場で新規カードから磁気ストライプを排除、そして2033年に流通する全カードから完全消滅させるという4段階のアプローチを採用している。この慎重な移行期間は、加盟店・発行者・消費者すべてが混乱なく移行できるよう設計されている。
([出典: Mastercard Newsroom - Magnetic stripe](https://newsroom.mastercard.com/news/perspectives/2021/magnetic-stripe/))
([出典: The Verge - Mastercard phase out](https://www.theverge.com/2021/8/17/22628455/mastercard-magnetic-stripe-phase-out-2024-2033))
([出典: Fintech Futures - Mastercard phase out](https://www.fintechfutures.com/paytech/mastercard-confirms-timescale-for-phasing-out-magnetic-stripe))

### Q7: スキミングはどのくらい簡単にできるのか？技術的なハードルは？

**A:** 残念ながら、磁気ストライプのスキミングは技術的に比較的容易である。磁気ストライプリーダー/ライター（MSR）は合法的な業務用途で市販されており、100〜200ドル程度で入手可能である。これらの機器は本来、IDカードやギフトカードのエンコード用だが、不正目的にも転用できる。犯罪者が使用する専用のスキミングデバイスは、ATMのカード挿入口に被せるオーバーレイ型や、POS端末に内蔵する超薄型など多様化しており、Bluetooth通信でリアルタイムにデータを送信する高機能モデルも存在する。磁気ストライプの根本的な脆弱性は、データが「静的」であることにある。ストライプに記録された口座番号・有効期限・CVV1は毎回同じ値が読み取られるため、一度コピーすれば完全な複製カードを作成できる。FBIの推計では、スキミング犯罪による年間被害額は10億ドル以上に達する。これに対し、EMVチップは取引ごとに一意の暗号コードを生成するため、データをコピーしても再利用できない。
([出典: Krebs on Security - ATM Skimmers](https://krebsonsecurity.com/2013/07/getting-skimpy-with-atm-skimmers/))
([出典: Wired - EMV](https://www.wired.com/2014/09/emv/))
([出典: Mastercard - What is Skimming](https://www.mastercard.com/us/en/news-and-trends/Insights/2024/what-is-skimming-in-cybersecurity.html))

### Q8: エンボス加工（浮き彫り文字）はなぜまだ残っているのか？インプリンターはもう使われていないのでは？

**A:** 手動インプリンター（ナックルバスター）は先進国ではほぼ使われなくなったが、エンボス加工が完全に消えていない理由はいくつかある。第一に、一部のカードネットワークのチャージバック規則では、対面取引でチップ読取やスワイプが失敗した場合の最終手段として手動インプリントによる伝票作成を認めており、その際にエンボス文字が必要となる。第二に、エンボス加工は視覚障害者がカード番号を触覚で確認する手段として機能する（ISO/IEC 7811-9では触覚識別マークも規定されている）。第三に、エンボス文字はカードに高級感・信頼感を与えるデザイン要素として消費者に好まれる傾向がある。American Bankerの報道によれば、フラット印刷カードへの移行は技術的には可能だが、消費者の心理的抵抗が根強い。ただし、近年はApple CardやN26など、エンボスを廃止したフラットデザインのカードも増加しており、長期的にはエンボス加工は消滅に向かうと見られている。
([出典: American Banker - Flat Cards Prove a Tough Sell](https://www.americanbanker.com/payments/news/flat-cards-prove-a-tough-sell-as-fans-of-embossing-persist))
([出典: Federal Reserve Bank of Atlanta - Why Are Cards Still Embossed?](https://fraser.stlouisfed.org/title/take-payments-6545/credit-debit-cards-still-embossed-618380/fulltext))
([出典: Verifee - Embossing](https://verifee.com/glossary/embossing/))

### Q9: 磁気ストライプとICチップの両方があるカードで、どちらが優先されるのか？

**A:** EMV対応端末では、ICチップが常に優先される。これはカードの磁気ストライプに記録されたサービスコードの第1桁によって制御される。サービスコードが「2」または「6」で始まるカードはICチップ搭載カードであることを示し、EMV対応端末はこのコードを検出するとチップの挿入（またはタッチ）を要求する。チップの読取に失敗した場合にのみ、「フォールバック」として磁気ストライプによる処理が許可される。ただし、このフォールバック取引は高リスクとみなされ、2015年10月の米国EMVライアビリティシフト以降、EMV対応端末を導入していない加盟店がフォールバック取引で不正被害を受けた場合、その損失は加盟店側が負担する。Mastercardのチャージバック理由コード4870「Chip Liability Shift」は、チップで処理すべき取引を磁気ストライプで処理した場合に適用される。このため、加盟店にはチップ優先の強い経済的インセンティブがある。
([出典: CardFellow - EMV Fallback Fees](https://www.cardfellow.com/blog/emv-fallback-fees-definitions/))
([出典: Elavon Developer Portal - Fallback Scenarios](https://developer.elavon.com/docs/viaconex/1.0.0/emv-integration-guide/5-fallback-scenarios))
([出典: Chargeblast - EMV Liability](https://www.chargeblast.com/blog/emv-liability-counterfeit-fraud-explained-clearly/))

### Q10: Forrest Parryの発明がなければ、決済カードはどうなっていたのか？

**A:** Parryの磁気ストライプがなかったとしても、決済カードの電子化は別の形で実現されていた可能性が高い。実際、1960年代〜1970年代には複数の競合技術が存在していた。IBM社内でもSvigalsが標準化を推進する際、大口顧客が提案する代替技術との競合が問題視されていた。最も有力な代替候補はICチップ技術であり、フランスのRoland Morenoが1974年にスマートカード（ICカード）の特許を取得している。フランスは1984年に世界初の全国規模のICカード決済ネットワークを構築し、1988年には全土に展開した。もし磁気ストライプが発明されなければ、ICチップ技術の採用が10〜20年早まっていた可能性がある。ただし、1960年代のICチップは高価で信頼性も低かったため、磁気ストライプの「低コスト・大量生産可能」という特性が決済カードの爆発的普及を可能にしたことは間違いない。磁気ストライプカードの製造コストが5セント未満にまで低下したことで、1970年の米国家庭のカード保有率16%が1998年には3分の2以上に急増した。この大衆化なくして、現在のグローバル決済インフラは成立しなかっただろう。
([出典: IBM History - The magnetic stripe](https://www.ibm.com/history/magnetic-stripe))
([出典: BNP Paribas - Smart cards, a French invention](https://histoire.bnpparibas/en/smart-cards-a-french-invention-that-revolutionised-payments-22-across-the-world/))
([出典: Google Arts & Culture - Roland Moreno](https://artsandculture.google.com/story/roland-moreno-s-ubiquitous-invention-archives-moreno/IgVxBPG64UEjJw?hl=en))

### Q11: 磁気ストライプのデータはどのような方式で記録されているのか？

**A:** 磁気ストライプのデータ記録には「F/2F（Two-Frequency, Coherent Phase Recording）」と呼ばれるエンコーディング方式が使用されている。これは自己クロッキング型のシリアルデータ記録方式で、磁束反転（flux reversal）のパターンによってビットを表現する。具体的には、各ビットセルの境界で必ず1回の磁束反転（クロッキング遷移）が発生し、ビット値「1」の場合はセルの中間にもう1回の磁束反転（データ遷移）が追加される。ビット値「0」の場合はセル中間の遷移がない。この方式の利点は、カードのスワイプ速度が一定でなくても（手動スワイプのため速度は不均一になる）、クロッキング遷移からタイミングを自己復元できる点にある。Track 1とTrack 3は210 BPI（bits per inch）、Track 2は75 BPIの記録密度で、それぞれ異なるビット/文字構成（Track 1は7ビット、Track 2・3は5ビット）を使用する。
([出典: US Patent 4,626,670 - F2F decoding](https://patents.justia.com/patent/4626670))
([出典: Scribd - Magnetic Card Standards](https://www.scribd.com/document/3251879/magnetic-card-standards))

### Q12: 磁気ストライプカードの物理的な寿命はどのくらいか？

**A:** 磁気ストライプカードの物理的寿命は、カードの材質・保磁力・使用頻度によって異なる。一般的なPVC製クレジットカードは3〜5年の使用を想定して設計されており、これはカードの有効期限とほぼ一致する。Hi-Coカード（2,750 Oe以上）は磁気データの保持力が高く、通常の使用条件下では数千回のスワイプに耐える。一方、Lo-Coカード（300 Oe）は耐久性が低く、2年程度の寿命が想定されている。磁気ストライプの劣化は、物理的な摩耗（スワイプによる表面の削れ）、外部磁場による消磁、汚れや傷による読取エラーなどが原因となる。興味深いことに、磁気データ自体は物理的摩耗よりも長持ちする傾向があり、カードのプラスチック本体が先に劣化するケースが多い。EMVチップカードでは、チップの接点の摩耗が新たな課題となっており、ICカード業界団体ICMAは5年以上の耐用年数を実現するための材料・設計の改良に取り組んでいる。
([出典: ICMA - EMV Challenges: Extending Useful Life](https://icma.com/emv-challenges-extending-useful-life-of-cards-to-5-years/))
([出典: CardSource - Magnetic Stripe](https://www.cardsource.com/options/magnetic-stripe/))
([出典: Proxsource - Understanding Magnetic Stripe Encoding](https://www.proxsource.com/resources/understanding-card-technology/overview-encoding-options/magnetic-stripes/))

---

## 参考文献一覧

1. IBM History - The magnetic stripe: https://www.ibm.com/history/magnetic-stripe
2. Wikipedia - Forrest Parry: https://en.wikipedia.org/wiki/Forrest_Parry
3. Wikipedia - ISO/IEC 7813: https://en.wikipedia.org/wiki/ISO/IEC_7813
4. Wikipedia - ISO/IEC 7811: https://en.wikipedia.org/wiki/ISO/IEC_7811
5. Mastercard Newsroom - Goodbye magnetic stripe: https://newsroom.mastercard.com/news/perspectives/2021/magnetic-stripe/
6. The Verge - Mastercard phase out: https://www.theverge.com/2021/8/17/22628455/mastercard-magnetic-stripe-phase-out-2024-2033
7. ANSI Blog - Low Coercivity: https://blog.ansi.org/ansi/iso-iec-7811-2-2018-low-coercivity-magnetic-stripe/
8. ANSI Blog - High Coercivity: https://blog.ansi.org/ansi/iso-iec-7811-6-2018-high-coercivity-magnetic-stripe/
9. Hackaday - Farewell Magnetic Stripe: https://hackaday.com/2024/08/21/farewell-magnetic-stripe/
10. Computer History Museum - Jerome Svigals lecture: https://www.computerhistory.org/collections/catalog/102746035
11. HowStuffWorks - Magnetic stripe credit card: http://money.howstuffworks.com/personal-finance/debt-management/magnetic-stripe-credit-card1.htm
12. Authorize.Net - Magnetic stripe tracks: https://support.authorize.net/knowledgebase/Knowledgearticle/?code=000001235
13. SecureID News - Magnetic stripes: https://www.secureidnews.com/news-item/magnetic-stripes-more-than-you-ever-wanted-to-know/
14. National Museum of American History - Charga-Plate: https://americanhistory.si.edu/collections/search/object/nmah_1251614
15. History of Information - Charga-Plate: https://historyofinformation.com/detail.php?id=1710
16. American Credit Card Collectors Society - Charge Coins: https://www.creditcollectibles.com/charge-coins-circa-1865-1959/
17. Jewish Museum of Maryland - Charge It: https://jewishmuseummd.org/charge-it/
18. Wikipedia - Credit card imprinter: https://en.wikipedia.org/wiki/Credit_card_imprinter
19. Ingenico 40th Anniversary: https://ingenico.com/en/newsroom/blogs/ingenico-40th-anniversary-early-years
20. Wikipedia - EFTPOS: https://en.wikipedia.org/wiki/EFTPOS
21. Wired - EMV: https://www.wired.com/2014/09/emv/
22. ISO - Part 2 (Low coercivity): https://www.iso.org/standard/73638.html
23. ISO - Part 6 (High coercivity): https://www.iso.org/standard/73639.html
24. Allegion - Coercivity: http://kc.allegion.com/kb/article/magnetic-stripe-card-coersivity/
25. Fintech Futures - Mastercard phase out: https://www.fintechfutures.com/paytech/mastercard-confirms-timescale-for-phasing-out-magnetic-stripe
26. American Banker - Magstripe extinction: https://www.americanbanker.com/payments/news/how-banks-can-manage-magstripe-cards-extinction
27. Innovation Fatigue - Forrest Parry: https://www.innovationfatigue.com/2021/02/the-invention-of-the-magnetic-strip-on-plastic-cards/

---

*本レポートは2025年6月時点の公開情報に基づいて作成されています。各出典の内容は要約・再構成されており、ライセンス制限に準拠しています。*
