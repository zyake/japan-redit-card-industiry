# EMV規格 技術調査レポート

> 作成日: 2025年  
> 本レポートは公開情報に基づく技術調査であり、各事実に出典リンクを付記している。  
> Content was rephrased for compliance with licensing restrictions.

---

## 目次

1. [EMV規格の誕生背景](#1-emv規格の誕生背景)
2. [EMVバージョン変遷（1.0〜4.3）](#2-emvバージョン変遷1043)
3. [EMVCoの組織構造と意思決定プロセス](#3-emvcoの組織構造と意思決定プロセス)
4. [EMV仕様書（Book 1〜4）の各巻詳細](#4-emv仕様書book-14の各巻詳細)
5. [EMVカーネル（Kernel）とは何か](#5-emvカーネルkernelとは何か)
6. [コンタクト（接触型）とコンタクトレス（非接触型）の技術的違い](#6-コンタクト接触型とコンタクトレス非接触型の技術的違い)
7. [EMV 3-D Secure（オンライン認証）の仕組み](#7-emv-3-d-secureオンライン認証の仕組み)
8. [EMVトークナイゼーション（トークン化）の仕組み](#8-emvトークナイゼーショントークン化の仕組み)
9. [各国のEMV移行状況](#9-各国のemv移行状況)
10. [EMVの脆弱性と過去のセキュリティインシデント](#10-emvの脆弱性と過去のセキュリティインシデント)
11. [JCBのJ/Smart、J/Secureの技術的位置づけ](#11-jcbのjsmartjsecureの技術的位置づけ)

---

## 1. EMV規格の誕生背景

### 1.1 なぜEuropay, Mastercard, Visaが共同で作ったのか

EMVは「Europay, Mastercard, Visa」の頭文字であり、この3社が1990年代に共同で策定した決済カードの技術標準である。

**背景となった課題:**

- **磁気ストライプカードの脆弱性**: 1970年代から普及した磁気ストライプカードは、スキミング（磁気情報の不正読取）やカード偽造が容易であり、世界的にカード不正利用が深刻化していた。磁気ストライプのデータは静的であり、コピーすれば同一のカードを複製できた。([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

- **各国独自規格の乱立**: フランスでは1986年にBull-CP8社が開発したCarte Bancaire B0M4規格が導入され、ドイツではGeldkarteが独自に展開されていた。各国・各ブランドが独自のICカード規格を持つことで、国際的な相互運用性（インターオペラビリティ）が確保できなかった。([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

- **統一規格の必要性**: Europay International、Mastercard、Visaの3社は、ICチップベースの決済カードについてグローバルに統一された技術標準を策定し、カード不正を削減しつつ国際的な相互運用性を確保することを目指した。([出典: Photonpay](https://www.photonpay.com/hk/blog/article/emv-europay-mastercard-and-visa?lang=en))

**フランスの先駆的役割:**

フランスは世界で最も早くICカード決済を実用化した国である。1988年にチップカードが全国展開され、1992年までに全てのCB（Carte Bancaire）カードがスマートカード化された。フランスはICカード＋PIN認証を磁気ストライプ＋署名に代わる主流方式として世界で初めて大規模導入した国となった。この成功がEMV規格策定の大きな推進力となった。([出典: BNP Paribas Historical Archives](https://histoire.bnpparibas/en/smart-cards-a-french-invention-that-revolutionised-payments-22-across-the-world/))([出典: Wikipedia - Carte Bleue](https://en.wikipedia.org/wiki/Carte_Bleue))


### 1.2 EMVCoの設立

最初のEMV規格は1994年にEuropay、Mastercard、Visaの3社によって策定が開始された。2002年にEuropay InternationalがMastercardに吸収合併された後も、EMVの名称はそのまま維持された。現在はEMVCo, LLCという組織が規格の管理・発展を担っている。([出典: Stellarpay](https://www.stellarpay.com/load.html))([出典: Stax Payments](https://staxpayments.com/blog/emv-technology-impact-on-transactions/))

---

## 2. EMVバージョン変遷（1.0〜4.3）

EMV規格は1994年の初版以降、複数回の改訂を経て現在に至る。以下にバージョン変遷の詳細を示す。

| バージョン | リリース時期 | 通称 | 主な変更点 |
|-----------|------------|------|-----------|
| EMV 1.0 | 1994年 | - | 最初の仕様。3部構成。ICカードと端末間の基本的なインターフェースを定義 |
| EMV 2.0 | 1995年 | - | 最初の公式リリース版。基本的なトランザクションフローを確立 |
| EMV 3.0 | 1996年 | EMV '96 | 大幅改訂。仕様書がICカード仕様、端末仕様、アプリケーション仕様等に分割 |
| EMV 3.1.1 | 1998年 | - | EMV '96の修正版。相互運用性の問題を修正 |
| EMV 4.0 | 2000年12月 | EMV 2000 | 大規模改訂。4冊のBook構成に再編。2004年6月に発効 |
| EMV 4.1 | 2007年6月 | - | セキュリティ強化、CDA（Combined DDA/AC Generation）の改善 |
| EMV 4.2 | 2008年6月 | - | 追加的なセキュリティ機能と相互運用性の改善 |
| EMV 4.3 | 2011年11月 | - | 生体認証のサポート追加（2017年）、最新の暗号アルゴリズム対応 |
| EMV 4.4 | 2023年頃 | - | 最新版。セキュリティ要件の更新 |

([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))([出典: Scribd - Comprehensive EMV Specification Overview](https://www.scribd.com/document/336400823/lkjaclkajhdlkajshdlkajhdas))

**バージョン変遷の特徴:**

- **EMV 1.0〜2.0（1994-1995年）**: 初期の仕様は3部構成で、ICカードと端末間の基本的な通信プロトコルとデータ構造を定義した。
- **EMV 3.0/EMV '96（1996年）**: 仕様が大幅に拡張され、ICカード仕様、端末仕様、アプリケーション仕様に分割された。実運用に向けた具体的な要件が追加された。
- **EMV 4.0/EMV 2000（2000年）**: 現在の4冊構成（Book 1〜4）に再編された画期的な改訂。アプリケーション選択プロセスの改善、セキュリティ機能の強化が行われた。
- **EMV 4.1〜4.3（2007-2011年）**: 段階的な改善。DDA（Dynamic Data Authentication）やCDAの強化、新しい暗号アルゴリズムへの対応が進められた。

---

## 3. EMVCoの組織構造と意思決定プロセス

### 3.1 メンバー構成

EMVCoは以下の6社が均等に所有権を持つコンソーシアムである:

| メンバー | 加入時期 |
|---------|---------|
| Visa | 創設メンバー |
| Mastercard | 創設メンバー（Europayを吸収） |
| American Express | 後に加入 |
| JCB | 2009年2月 |
| China UnionPay | 2013年5月 |
| Discover | 2013年9月 |

各メンバーはEMVCoの均等な持分を保有し、組織内の各種ワーキンググループに代表者を派遣している。([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))([出典: Digital Transactions](https://www.digitaltransactions.net/magazine_articles/getting-heard-by-emvco/))

### 3.2 組織構造

EMVCoの組織は以下の4つのユニットに分かれている:

1. **仕様ユニット（Specification Unit）**: 仕様書の策定とセキュリティ要件の確立を担当
2. **セキュリティユニット（Security Unit）**: セキュリティ評価プロセスと関連する運用プロセスを担当。セキュリティ評価事務局（Security Evaluation Secretariat）の支援を受ける
3. **テストユニット（Testing Units）**: テストと承認のテスト計画および関連プロセスを担当
4. **機能運用ユニット（Functional Operations Unit）**: 日常的な運用活動（登録、一次サポート、運用ツールの認定等）を担当

([出典: EMVCo - Organisation Structure](https://www.emvco.com/about/organisation-structure/))

### 3.3 ガバナンス

- **Board of Managers（理事会）**: 各メンバー組織から2名ずつ、計12名で構成。EMVCoの業務全体を監督する最高意思決定機関。
- **Executive Committee（執行委員会）**: メンバー組織の代表者で構成。EMVCoの長期戦略に関するガイダンスを提供。
- **Director of Technology（技術ディレクター）**: 複数のワーキンググループにまたがる技術開発を監督。
- **Director of Engagement and Operations（エンゲージメント・運用ディレクター）**: 業界エンゲージメント戦略を主導し、ビジネス・法務・コミュニケーション活動を監督。

([出典: EMVCo - Organisation Structure](https://www.emvco.com/about/organisation-structure/))

### 3.4 外部参加の仕組み

EMVCoは6社のメンバー以外にも、以下の形で外部組織の参加を受け入れている:

- **アソシエイト（Associates）**: より深い協力関係を持つ組織。仕様策定プロセスへの参加が可能。
- **サブスクライバー（Subscribers）**: 仕様書へのアクセスと一定の参加権を持つ組織。
- **パブリックコメント**: ドラフト仕様に対する一般からのコメントを受け付ける。

([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))


---

## 4. EMV仕様書（Book 1〜4）の各巻詳細

EMV 4.0以降、仕様書は4冊の「Book」と追加文書で構成されている。

### 4.1 Book 1: Application Independent ICC to Terminal Interface Requirements（アプリケーション非依存のICCと端末間インターフェース要件）

Book 1は、ICカード（ICC）と決済端末間の物理的・電気的・論理的インターフェースを定義する。

**主な内容:**
- ICカードと端末間の通信プロトコル（ISO/IEC 7816-3に基づくAPDU通信）
- アプリケーション選択プロセス（AID: Application Identifier の仕組み）
- ATR（Answer to Reset）の処理
- データ要素の符号化規則（BER-TLV形式）
- アプリケーション選択だけで15ページを費やすほど詳細な仕様

アプリケーション選択では、RID（Registered Application Provider Identifier、5バイト）とPIX（Proprietary Application Identifier Extension）からなるAIDを使用して、カード上のアプリケーションを識別する。([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))([出典: Scribd - EMV v4.4 Book 1](https://www.scribd.com/document/703472166/EMV-v4-4-Book-1-ICC-to-Terminal-Interface))

### 4.2 Book 2: Security and Key Management（セキュリティと鍵管理）

Book 2は、EMVトランザクションにおけるセキュリティメカニズムと暗号鍵の管理を定義する。

**主な内容:**
- **オフラインデータ認証（ODA）**:
  - SDA（Static Data Authentication）: カード発行者が署名した静的データの検証。データ改ざんは防止するがカード複製は防止できない
  - DDA（Dynamic Data Authentication）: 動的データによる認証。データ改ざんとカード複製の両方を防止
  - CDA（Combined DDA/Application Cryptogram Generation）: DDAとアプリケーション暗号文生成を組み合わせた方式
- **公開鍵基盤（PKI）**: EMV認証局（CA）がカード発行者にデジタル証明書を発行する仕組み
- **暗号アルゴリズム**: Triple DES、RSA、SHAなどの使用
- **PIN暗号化**: オフラインPIN検証における暗号化方式
- **セッション鍵の導出と管理**

([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))([出典: Scribd - EMV v4.4 Book 2](https://www.scribd.com/document/660872960/EMV-v4-4-Book-2-Security-and-Key-Management))

### 4.3 Book 3: Application Specification（アプリケーション仕様）

Book 3は、EMV決済アプリケーションの具体的な処理フローとデータ要素を定義する。

**主な内容:**
- **トランザクションフロー全体の定義**:
  1. アプリケーション選択
  2. アプリケーション処理の開始（Get Processing Options）
  3. アプリケーションデータの読取
  4. 処理制限チェック
  5. オフラインデータ認証
  6. カード保有者認証（CVM: Cardholder Verification Method）
  7. 端末リスク管理
  8. 端末アクション分析
  9. 第1カードアクション分析
  10. オンライントランザクション承認
  11. 第2カードアクション分析
  12. 発行者スクリプト処理
- **データ要素の定義**: EMVタグ値とデータオブジェクトの完全な定義
- **アプリケーション暗号文**: TC（Transaction Certificate）、ARQC（Authorization Request Cryptogram）、AAC（Application Authentication Cryptogram）の生成と検証

([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))([出典: Scribd - EMV v4.4 Book 3](https://www.scribd.com/document/648236969/EMV-v4-4-Book-3-Application-Specification-1))

### 4.4 Book 4: Cardholder, Attendant, and Acquirer Interface Requirements（カード保有者・店員・アクワイアラーインターフェース要件）

Book 4は、人間とシステムのインターフェースに関する要件を定義する。

**主な内容:**
- カード保有者に対する表示・操作要件
- 店員（アテンダント）向けのインターフェース要件
- アクワイアラー（加盟店契約会社）向けの要件
- 端末の物理的要件とユーザーインターフェース
- レシート印刷要件
- エラー処理とフォールバック手順

### 4.5 追加文書

- **Common Payment Application Specification（共通決済アプリケーション仕様）**: 複数ブランドに共通するアプリケーション要件
- **EMV Card Personalisation Specification（カード個人化仕様）**: カードへのデータ書込み（パーソナライゼーション）の仕様

([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

---

## 5. EMVカーネル（Kernel）とは何か

### 5.1 カーネルの定義

EMVカーネルとは、決済端末上で動作するソフトウェアコンポーネントであり、ICチップカードと端末間のトランザクション処理を制御する。カーネルはトランザクションデータの処理と認証を担当し、EMV規格に基づくセキュリティ機能の中核を成す。([出典: EverExpanse](https://www.everexpanse.com/what-is-emv-kernel-and-their-types-how-it-enhances-the-security-of-card-based-transactions.html))

### 5.2 カーネルの種類

#### コンタクト（接触型）カーネル

接触型カーネルは、ICカードをPOS端末やATMに物理的に挿入して使用する場合のトランザクション処理を担当する。カード上のチップと端末が物理的に接続され、ISO/IEC 7816規格に基づいてデータが交換される。

#### コンタクトレス（非接触型）カーネル

コンタクトレスカーネルは、カードを端末にタップまたはかざして使用する非接触決済のトランザクション処理を担当する。従来、各決済ブランドが独自のカーネルを定義していた:

| カーネル | 対応ブランド | 説明 |
|---------|------------|------|
| C-1 | JCB | JCBコンタクトレス決済用 |
| C-2 | Mastercard | Mastercard PayPass用 |
| C-3 | Visa | Visa payWave用 |
| C-4 | American Express | ExpressPay用 |
| C-5 | JCB | J/Speedy用 |
| C-6 | Discover | D-PAS用 |
| C-7 | UnionPay | QuickPass用 |
| **C-8** | **共通（全ブランド）** | **EMVCo統一カーネル（新規）** |

([出典: Chargeback Gurus](https://www.chargebackgurus.com/blog/emv-contactless-kernel))([出典: Payhuddle](https://www.payhuddle.com/post/emvco-c-8-kernel-specification))

### 5.3 C-8カーネル：統一コンタクトレスカーネル

C-8は、EMVCoが策定した初の統一コンタクトレスカーネル仕様である。

**C-8の意義:**
- 従来、端末ベンダーは各ブランド固有のカーネル（C-2〜C-7）を個別に実装・保守する必要があり、コストと複雑性が増大していた
- C-8は全決済ブランドが共通で使用できる単一のカーネルを提供し、端末ベンダーとアクワイアラーの負担を大幅に軽減する
- 既存の端末アーキテクチャを活用し、レガシーカーネルとの共存が可能
- EMVコンタクトチップ仕様と同じロイヤリティフリー条件でライセンス可能

([出典: EMVCo - Contactless Kernel Specification](https://www.emvco.com/knowledge-hub/coming-soon-first-emv-contactless-kernel-specification/))([出典: RegTech Africa](https://regtechafrica.com/global-emvco-publishes-emv-contactless-kernel-specification/))

### 5.4 カーネルの承認プロセス

コンタクトレスカーネルは、端末決済アプリケーションの一部として使用される前に、EMVCoによる承認を受ける必要がある。EMVCoはカーネルの処理ロジックとデータが正しくコンタクトレストランザクションを実行できることを検証する。([出典: TokenEx](https://www.tokenex.com/blog/ab-the-emvco-update-that-can-simplify-your-nfc-contactless-payments/))


---

## 6. コンタクト（接触型）とコンタクトレス（非接触型）の技術的違い

### 6.1 通信方式の違い

| 項目 | コンタクト（接触型） | コンタクトレス（非接触型） |
|------|-------------------|----------------------|
| 通信規格 | ISO/IEC 7816 | ISO/IEC 14443（Type A/B） |
| 物理接続 | カードを端末に挿入（Dip） | カードを端末にかざす（Tap） |
| 通信距離 | 物理的接触（接点パッド経由） | 約4cm以内（NFC） |
| 通信速度 | 最大115.2kbps | 最大848kbps |
| 電力供給 | 端末から接点パッド経由で供給 | 端末のRFフィールドから誘導電力で供給 |
| 周波数 | N/A | 13.56MHz |

### 6.2 トランザクション処理の違い

**接触型トランザクション:**
- カードを端末に挿入し、トランザクション完了まで挿入状態を維持
- 完全なEMVトランザクションフロー（Book 3の12ステップ全て）を実行
- オフライン認証（SDA/DDA/CDA）を完全にサポート
- PIN入力による本人確認が標準
- 処理時間: 数秒〜十数秒

**コンタクトレストランザクション:**
- カードを端末にタップするだけで完了（通常0.5秒以内）
- 高速処理のため、トランザクションフローが簡略化されている
- 少額決済ではPIN入力不要（各国で上限額が設定されている）
- ARPC処理やIssuer Script処理は省略される場合がある（カードがリーダーから離れるため）
- Visa Quick ChipやMastercard M/Chip Fastなどの高速化技術が適用

([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))([出典: IndiBlogHub](https://indibloghub.com/topical-map/contactless-payments-and-digital-wallet-compatibility/emv-contactless-vs-chip-and-pin-vs-magstripe))

### 6.3 セキュリティの違い

**共通のセキュリティ機能:**
- 動的データ認証（各トランザクションで一意の暗号文を生成）
- アプリケーション暗号文（TC/ARQC/AAC）
- カード偽造防止

**接触型固有:**
- オフラインPIN検証（暗号化PIN/平文PIN）
- オンラインPIN検証
- 完全なCDA（Combined DDA/AC Generation）

**コンタクトレス固有:**
- fDDA（fast Dynamic Data Authentication）: 高速化されたDDA
- CVM上限額以下ではPIN不要（利便性とセキュリティのトレードオフ）
- モバイルデバイスでのCDCVM（Consumer Device CVM）: スマートフォンの生体認証等を利用

### 6.4 コンタクトレス仕様書の構成

コンタクトレス仕様は接触型とは別の文書体系で定義されている:

- **Book A**: Architecture and General Requirements（アーキテクチャと一般要件）
- **Book B**: Entry Point Specification（エントリーポイント仕様）
- **Book C**: Kernel Specifications（カーネル仕様、C-1〜C-8）
- **Book D**: Contactless Communication Protocol（コンタクトレス通信プロトコル）

([出典: Scribd - EMV Contactless Book A](https://www.scribd.com/document/427476708/EMV))

---

## 7. EMV 3-D Secure（オンライン認証）の仕組み

### 7.1 概要

EMV 3-D Secure（3DS）は、オンラインでのカード決済（Card-Not-Present: CNP取引）における本人認証プロトコルである。「3-D」は「Three Domain」を意味し、3つのドメイン間で認証情報をやり取りする。([出典: Wikipedia - 3-D Secure](https://en.wikipedia.org/wiki/3-D_Secure))

### 7.2 3つのドメイン

| ドメイン | 役割 | 主要コンポーネント |
|---------|------|-----------------|
| **イシュアードメイン（Issuer Domain）** | カード発行者側。認証判定とリスクベース分析を実行 | ACS（Access Control Server） |
| **アクワイアラードメイン（Acquirer Domain）** | 加盟店・アクワイアラー側。認証リクエストを開始 | 3DS Server、3DS Client |
| **インターオペラビリティドメイン（Interoperability Domain）** | 2つのドメイン間の通信を仲介 | DS（Directory Server）、DS-CA |

([出典: Finon.tech](https://finon.tech/blog/3d-secure-overview-acs-3ds-server-sdk))([出典: Microsoft Azure](https://learn.microsoft.com/en-us/azure/compliance/offerings/offering-pci-3ds))

### 7.3 3DS 1.0 vs 3DS 2.0の違い

**3DS 1.0（旧バージョン）:**
- Visaが「Verified by Visa」として開発した初期プロトコル
- ブラウザリダイレクト方式: 決済時に銀行のページにリダイレクトされ、静的パスワードやセキュリティ質問に回答
- ユーザー体験が悪く、カート離脱率が高かった
- モバイルアプリに非対応

**3DS 2.0/2.x（EMV 3DS、現行バージョン）:**
- EMVCoが管理する新プロトコル
- **リスクベース認証（RBA）**: 100以上のデータ要素（デバイス情報、取引履歴、位置情報等）をイシュアーに送信し、リスク分析を実行
- **フリクションレス認証**: 低リスク取引は追加認証なしで承認（約95%の取引）
- **チャレンジ認証**: 高リスク取引のみ追加認証（OTP、生体認証等）を要求
- **アプリベース認証**: モバイルアプリ内での認証をネイティブサポート
- **最新バージョン**: EMV 3DS 2.3（2025年時点）

([出典: GPayments](https://www.gpayments.com/blog/article/what-is-3d-secure-a-complete-2026-guide-for-enterprise-payment-teams/))([出典: GPayments - 3DS comparison](https://www.gpayments.com/blog/article/emv-3ds-2-x-vs-3ds-1-0-what-changed-and-why-it-matters/))

### 7.4 認証フロー

```
カード保有者 → 加盟店 → 3DS Server → Directory Server → ACS（イシュアー）
                                                          ↓
                                                    リスク分析実行
                                                          ↓
                                              低リスク → フリクションレス承認
                                              高リスク → チャレンジ認証要求
                                                          ↓
                                                    認証結果を返却
                                                          ↓
                                              加盟店 → オーソリゼーション実行
```

### 7.5 ライアビリティシフト

3DS認証が成功した場合、不正利用によるチャージバックの責任が加盟店からカード発行者（イシュアー）に移転する。これが「ライアビリティシフト」であり、加盟店が3DS導入する大きなインセンティブとなっている。([出典: InyoGlobal](https://inyoglobal.com/news/3d-secure-2-guide))

### 7.6 PSD2/SCAとの関係

EU圏では、PSD2（第2次決済サービス指令）がSCA（Strong Customer Authentication: 強力な顧客認証）を義務化しており、EMV 3DS 2.xがSCA要件を満たす主要な技術的手段として位置づけられている。SCAでは「知識」「所持」「生体」の3要素のうち2つ以上を使用した認証が求められる。([出典: GPayments - PSD2 Guide](https://www.gpayments.com/blog/article/3d-secure-and-psd2-strong-customer-authentication-a-guide-for-european-and-uk-psps/))


---

## 8. EMVトークナイゼーション（トークン化）の仕組み

### 8.1 概要

EMVトークナイゼーションとは、カードのPAN（Primary Account Number: 主要口座番号）を、数学的に元に戻せない代替値（トークン）に置き換えるセキュリティ技術である。トークンは元のPANと同じ形式（16桁の数字）を持つが、それ自体には価値がなく、不正に取得されても悪用できない。([出典: EMVCo - Payment Tokenisation](https://www.emvco.com/knowledge-hub/the-what-why-and-how-of-emv-payment-tokenisation/))([出典: Razorpay](https://razorpay.com/blog/network-tokenization-explained/))

### 8.2 トークナイゼーションの仕組み

**主要な参加者:**

| 参加者 | 役割 |
|--------|------|
| **Token Requestor（トークン要求者）** | トークンの発行を要求する主体（加盟店、ウォレット事業者等） |
| **Token Service Provider（TSP）** | トークンの生成・管理・マッピングを行う主体（通常はカードネットワーク） |
| **Token Vault（トークン保管庫）** | PANとトークンのマッピングを安全に保管するデータベース |
| **Issuer（イシュアー）** | カード発行者。トークン発行の承認を行う |

**トークンライフサイクル:**

1. **トークン要求（Token Provisioning）**: Token RequestorがTSPにトークン発行を要求
2. **本人確認**: イシュアーがカード保有者の本人確認を実施
3. **トークン発行**: TSPがPANに対応するトークンを生成し、Token Vaultに登録
4. **トークン使用**: 決済時にPANの代わりにトークンが使用される
5. **デトークナイゼーション**: TSPがトークンを元のPANに変換し、イシュアーに送信
6. **トークン管理**: トークンの一時停止、再開、削除等のライフサイクル管理

([出典: Scribd - EMVCo Payment Tokenisation Specification v2.0](https://www.scribd.com/document/373734755/EMVCo-Payment-Tokenisation-Specification-Technical-Framework-v2-0-pdf))

### 8.3 仕様バージョン

| バージョン | リリース時期 | 主な内容 |
|-----------|------------|---------|
| v1.0 | 2014年3月 | 初版。基本的なトークナイゼーションフレームワークを定義 |
| v2.0 | 2017年9月 | 拡張版。複数のユースケースをサポート、エコシステムの役割を拡大 |

([出典: PointofSale.com](https://ftp.pointofsale.com/PointofSale.com-Blog/EMVCo-Publishes-Version-2-of-the-EMV-Payment-Tokenisation-Technical-Framework.html))

### 8.4 主要なユースケース

- **モバイル決済**: Apple Pay、Google Pay等のモバイルウォレットでPANの代わりにトークンを使用
- **EC決済**: オンラインショッピングでのカード情報保護
- **IoT決済**: コネクテッドデバイスでの決済
- **カードオンファイル（CoF）**: 加盟店がカード情報を保存する際にトークンを使用

### 8.5 各ブランドのトークンサービス

| ブランド | サービス名 |
|---------|-----------|
| Visa | Visa Token Service（VTS） |
| Mastercard | Mastercard Digital Enablement Service（MDES） |
| American Express | American Express Token Service |
| JCB | JCB Token Service |

([出典: Cryptomathic](https://www.cryptomathic.com/blog/the-challenges-and-advantages-of-emv-tokenization))

---

## 9. 各国のEMV移行状況

### 9.1 グローバル統計

2023年末時点のEMVCo公式統計:
- 世界で約139億枚のEMVチップカードが流通
- 全世界で発行されるカードの70%以上がEMV対応
- 対面取引の約95%がEMVチップ技術を使用

([出典: Paragon Edge](https://www.paragonedge.com/blog/a-current-guide-to-emv-certification-and-testing-requirements))([出典: Stax Payments](https://staxpayments.com/blog/emv-technology-impact-on-transactions/))

### 9.2 フランス

| 項目 | 詳細 |
|------|------|
| 導入開始 | 1988年（チップカード全国展開） |
| 完全移行 | 1992年（全CB カードがスマートカード化） |
| 独自規格 | Carte Bancaire B0M4（1986年〜）→ EMVへ移行 |
| 不正削減効果 | 導入後、カード不正を80%以上削減 |
| 特徴 | 世界初のICカード＋PIN認証の大規模導入国 |

フランスは世界で最も早くICカード決済を実用化した国であり、EMV規格策定の原動力となった。1993年までに全ての銀行カードがチップ搭載となり、英国の最初のスマートカード試験プログラムより4年先行していた。([出典: BNP Paribas Historical Archives](https://histoire.bnpparibas/en/smart-cards-a-french-invention-that-revolutionised-payments-22-across-the-world/))([出典: Finance Digest](https://financedigest.com/france-fintech-smart-card-innovators-still-leading-wayhtml))

### 9.3 英国

| 項目 | 詳細 |
|------|------|
| 試験開始 | 2003年5月（ノーサンプトンで試験運用） |
| 全国展開 | 2006年2月14日（「Safety in Numbers」キャンペーン） |
| ライアビリティシフト | 2005年1月1日（Mastercard）、2006年1月1日（Visa） |
| 方式 | Chip and PIN（チップ＋暗証番号） |

英国では2003年から2006年にかけてChip and PINが段階的に導入された。2025年には導入20周年を迎え、対面決済の方法を根本的に変革したと評価されている。ただし、導入当初は銀行が不正利用の立証責任を顧客に転嫁しているとの批判もあった。2009年11月のPayment Services Regulations施行により、立証責任が銀行側に移された。([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))([出典: Evening Standard](https://www.standard.co.uk/business/money/uk-finance-financial-conduct-authority-banking-banks-link-b1271020.html))([出典: ACM](https://cacm.acm.org/opinion/emv/))

### 9.4 米国

| 項目 | 詳細 |
|------|------|
| EMV移行発表 | 2012年3月（Visa、Mastercard、Discover） |
| ライアビリティシフト | 2015年10月1日（POS端末） |
| ガソリンスタンド | 2020年10月1日（COVID-19により延期） |
| ATM | 2016年10月（Mastercard）、2017年10月（Visa） |
| 方式 | 主にChip and Signature（チップ＋署名） |

米国はEMV移行が最も遅れた主要国の一つである。2013-2014年のTarget、Home Depotなどの大規模情報漏洩事件が移行を加速させた。2016年4月時点で米国消費者の70%がEMVカードを保有していたが、加盟店のEMV対応は約50%にとどまっていた。米国では欧州と異なりChip and Signature方式が主流であり、PIN認証は一般的ではない。([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

**不正削減効果**: EMV導入後の最初の3年間（2015年9月〜2018年12月）で、EMV対応端末を導入した加盟店では偽造カード不正が76%減少した。([出典: ATM Marketplace](https://www.atmmarketplace.com/blogs/a-current-guide-to-emv-testing-and-certification/))

### 9.5 日本

| 項目 | 詳細 |
|------|------|
| 法的根拠 | 2018年改正割賦販売法（2018年6月施行） |
| IC化義務期限 | 2020年3月末（対面取引のIC対応義務化） |
| ライアビリティシフト | Mastercard: 2006年1月（国際取引）、Visa: 2010年10月（POS） |
| 特徴 | 国内取引のライアビリティシフトは他国より遅れて適用 |

日本では2018年の改正割賦販売法により、クレジットカード取引のIC化（EMV対応）が法的に義務化された。対面取引については2020年3月末までにIC対応端末の設置が求められた。しかし、日本は他の先進国と比較してEMV移行が遅れた国の一つであり、Visaの国内ATMライアビリティシフトは2017年10月まで延期されていた。([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

### 9.6 各国比較まとめ

| 国 | IC化開始 | 完全移行 | 方式 | 特徴 |
|----|---------|---------|------|------|
| フランス | 1988年 | 1992年 | Chip+PIN | 世界初の大規模導入。EMV以前の独自規格から移行 |
| 英国 | 2003年 | 2006年 | Chip+PIN | 全国キャンペーンで推進。セキュリティ研究者から批判も |
| 米国 | 2012年発表 | 進行中 | Chip+Signature | 最も遅い移行。大規模情報漏洩が契機 |
| 日本 | 2018年法制化 | 2020年目標 | Chip+PIN | 法的義務化で推進。コンタクトレス普及は遅れ気味 |
| マレーシア | 2003年 | 2005年 | Chip+PIN | 世界初の完全EMV移行達成国 |
| カナダ | 2008年〜 | 2012-2016年 | Chip+PIN | 移行後5年間で対面不正が大幅減少 |

([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))


---

## 10. EMVの脆弱性と過去のセキュリティインシデント

EMVは磁気ストライプカードと比較して大幅にセキュリティを向上させたが、完全ではない。以下に主要な脆弱性研究とインシデントを時系列で整理する。

### 10.1 Cambridge大学「Chip and PIN is Broken」（2010年）

**研究者**: Steven Murdoch, Saar Drimer, Ross Anderson, Mike Bond（Cambridge大学コンピュータ研究所）

**発見内容**: EMVプロトコルにおけるPIN検証バイパス攻撃（Man-in-the-Middle攻撃）を実証。盗まれたカードを使い、正しいPINを知らなくても決済を完了できることを示した。

**攻撃手法**:
- 盗まれたカードと偽のカードを電子回路で接続
- 偽のカードを端末に挿入し、任意の4桁（例: 0000）を入力
- 中間者（Man-in-the-Middle）が端末に対して「PIN検証成功」と応答
- カードに対しては「PIN入力なし（署名取引）」と通知
- 端末はPIN検証が成功したと認識し、カードはPIN不要の取引として処理

**影響**: EMVCoは「理論的には可能だが、実行は極めて困難で高コスト」と反論したが、Cambridge大学チームは市販の部品で容易に実行可能であると反論した。BBC Newsnightで実演が放映され、大きな反響を呼んだ。

([出典: Cambridge University - PIN verification wedge vulnerability](http://www.cl.cam.ac.uk/research/security/banking/nopin/))([出典: ResearchGate - Chip and PIN is Broken](https://www.researchgate.net/publication/232638908_Chip_and_PIN_is_broken))([出典: Light Blue Touchpaper](http://www.lightbluetouchpaper.org/2010/02/11/chip-and-pin-is-broken/))

### 10.2 CVM Downgrade攻撃（2011年）

**研究者**: Andrea Barisani, Daniele Bianco（CanSecWest 2011で発表）

**発見内容**: EMVカードのCVM（Cardholder Verification Method）リストを改ざんし、PIN検証をオフラインPINにダウングレードすることで、任意のPINを収集できる脆弱性を発見。CVMリストのデジタル署名が無効であっても、POS端末がそれを受け入れてしまう問題。

**攻撃手法**: チップスキマーを使用してCVMリストを改ざんし、端末にオフラインPIN検証を強制。これにより入力されたPINを傍受可能。

([出典: Aperture Labs - Chip & PIN is definitely broken](https://wallethub.com/edu/cc/chip-and-pin-is-broken/25670))

### 10.3 Pre-play攻撃「Chip and Skim」（2012-2014年）

**研究者**: Mike Bond, Omar Choudary, Steven Murdoch, Sergei Skorobogatov, Ross Anderson（Cambridge大学）

**発見内容**: EMVプロトコルで使用される「予測不能番号（Unpredictable Number: UN）」の生成に重大な欠陥を発見。一部のATMやPOS端末が、真にランダムな番号ではなく、カウンター、タイムスタンプ、または独自アルゴリズムを使用してUNを生成していた。

**攻撃手法**:
1. 攻撃者がターゲット端末のUN生成パターンを分析・予測
2. 将来生成されるUNを予測し、事前に認証コードを計算
3. この認証コードを使用して、カードの物理的な複製なしにトランザクションを実行
4. 銀行のログからは正規のカード使用と区別不可能

**影響**: カード複製はEMVが防止すべき不正の核心であり、この攻撃はEMVの根本的な前提を揺るがすものだった。2014年のIEEE Symposium on Security and Privacyで正式に発表された。

([出典: ResearchGate - Chip and Skim](https://www.researchgate.net/publication/230839731_Chip_and_Skim_Cloning_EMV_Cards_with_the_Pre-play_Attack))([出典: Light Blue Touchpaper](https://www.lightbluetouchpaper.org/2014/05/19/the-pre-play-vulnerability-in-chip-and-pin))([出典: The Register](https://www.theregister.com/2014/05/19/chip_and_skim/))

### 10.4 PED（PIN Entry Device）の物理的改ざん（2006-2008年）

**インシデント（2006年）**: Shell（石油会社）の英国内ガソリンスタンドで、EMV端末が改ざんされ、100万ポンド以上が顧客から不正に引き出された。Shellは全店舗でEMV認証を一時停止する事態となった。([出典: BBC News](https://en.wikipedia.org/wiki/EMV))

**インシデント（2008年）**: 英国、アイルランド、オランダ、デンマーク、ベルギー向けの数百台のEMVカードリーダーが、中国での製造中または製造直後に改ざんされていたことが発覚。9ヶ月間にわたり、クレジットカードとデビットカードの詳細とPINがパキスタンのラホールに送信されていた。改ざされた端末は追加回路により約100グラム重くなっていた。数千万ポンドの被害が推定された。([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

### 10.5 ETH Zurich: Visaコンタクトレス PIN バイパス（2020年）

**研究者**: David Basin, Ralf Sasse, Jorge Toro-Pozo（ETH Zurich）

**発見内容**: Visaのコンタクトレスカードにおいて、カードから端末に送信される重要なデータ（CVM方式を決定するデータ）に暗号学的保護が欠如していることを発見。

**攻撃手法**:
- 2台のNFC対応スマートフォンを使用
- 1台を物理カードの近くに、もう1台を決済端末の近くに配置
- カードから端末に送信されるデータを改ざんし、「PIN不要（デバイスCVMで検証済み）」と偽装
- 物理的なVisaカードをモバイル決済（Apple Pay等）に見せかけ、PIN不要で高額決済を実行

**影響**: 2021年のIEEE Symposium on Security and Privacyで発表。概念実証用のAndroidアプリも開発された。

([出典: ETH Zurich](https://ethz.ch/en/news-and-events/eth-news/news/2020/09/outsmarting-the-pin-code.html))([出典: The Hacker News](https://thehackernews.com/2020/09/emv-payment-card-pin-hacking.html?hl=ja_JP&m=1))

### 10.6 ETH Zurich: Mastercardブランド偽装攻撃（2021年）

**研究者**: 同上（ETH Zurich）

**発見内容**: 前述のVisaに対するPINバイパス攻撃を拡張し、Mastercardのコンタクトレスカードに対しても同様の攻撃が可能であることを実証。端末に対してMastercardカードをVisaカードとして認識させる「ブランド偽装（Card Brand Mixup）」攻撃を発見。

**攻撃手法**: MastercardカードのAIDをVisaのAIDに書き換え、端末にVisaカードとして処理させる。その上でVisaに対するPINバイパスを適用し、MastercardカードでもPIN不要の高額決済を実行。

([出典: ETH Zurich - Second flaw](https://ethz.ch/en/news-and-events/eth-news/news/2021/02/security-flaw-detected-for-the-second-time-in-credit-cards.html))([出典: Technadu](https://www.technadu.com/researchers-find-way-bypass-visa-pin-disguise-mastercards/249562/))

### 10.7 脆弱性の分類まとめ

| 脆弱性 | 発見年 | 種類 | 影響範囲 | 修正状況 |
|--------|-------|------|---------|---------|
| PIN検証バイパス | 2010 | プロトコル設計欠陥 | 全EMVカード | 部分的に対策 |
| CVM Downgrade | 2011 | 実装欠陥 | POS端末 | 端末ソフトウェア更新で対応 |
| Pre-play攻撃 | 2012-2014 | 実装欠陥＋プロトコル欠陥 | ATM/POS端末 | 乱数生成の改善 |
| PED物理改ざん | 2006-2008 | サプライチェーン攻撃 | 端末ハードウェア | SPVA等の管理強化 |
| Visa PIN バイパス | 2020 | プロトコル設計欠陥 | Visaコンタクトレス | Visa側で対策実施 |
| ブランド偽装 | 2021 | プロトコル設計欠陥 | Mastercard/Visa | Mastercard側で対策実施 |


---

## 11. JCBのJ/Smart、J/Secureの技術的位置づけ

### 11.1 J/Smart（ジェイ・スマート）

J/Smartは、JCBが設計した独自のEMV準拠クレジットアプリケーションである。

**技術的特徴:**
- ISO 7816規格およびEMV仕様に完全準拠
- JCBブランドのICカード決済アプリケーションとして、EMVCoの認定プロセスを経て承認
- AID: `A0000000651010`（RID: A000000065 = JCB、PIX: 1010）
- EMV Book 1〜4で定義されるトランザクションフロー（アプリケーション選択、ODA、CVM、端末リスク管理等）を完全に実装
- コンタクトレス版として「J/Speedy」も存在（カーネルC-5に対応）

**EMVエコシステムにおける位置づけ:**

EMV規格では、各決済ブランドがEMV仕様に準拠した独自のアプリケーション実装を持つことが認められている。J/Smartは、Visa VSDC、Mastercard MChip、American Express AEIPS、Discover D-PASと並ぶ、JCBのEMV準拠アプリケーション実装である。端末がEMVCo共通テストに合格した後、各ブランド固有の認定テスト（JCBの場合はJ/Smart認定）を通過する必要がある。

([出典: JCB Global - J/Smart](https://www.global.jcb/en/products/security/jsmart/))([出典: Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV))

### 11.2 J/Secure（ジェイ・セキュア）

J/Secureは、JCBが提供するオンライン決済の本人認証サービスであり、EMV 3-D Secure仕様に完全準拠している。

**技術的特徴:**
- EMV 3-D Secure（3DS 2.x）プロトコルに完全準拠
- Visaの「Visa Secure」（旧Verified by Visa）、Mastercardの「Mastercard Identity Check」（旧SecureCode）と同等の位置づけ
- 3DS ServerまたはSDKが複数の決済ブランドをサポートしている場合、J/Secureと他ブランドの認証プログラムを同一のインフラで運用可能
- リスクベース認証（RBA）をサポートし、低リスク取引ではフリクションレス認証を実現

**各ブランドの3DS実装比較:**

| ブランド | サービス名 | プロトコル |
|---------|-----------|----------|
| Visa | Visa Secure（旧Verified by Visa） | EMV 3-D Secure |
| Mastercard | Mastercard Identity Check（旧SecureCode） | EMV 3-D Secure |
| JCB | J/Secure | EMV 3-D Secure |
| American Express | American Express SafeKey | EMV 3-D Secure |
| Discover | ProtectBuy | EMV 3-D Secure |

([出典: JCB Global - J/Secure FAQ](https://www.global.jcb/en/products/security/jsecure/faq/))

### 11.3 JCBのEMVCoにおける役割

JCBは2009年2月にEMVCoに加入し、6社の均等メンバーの一つとして以下の役割を担っている:

- **Board of Managers**: 田中淳也氏（JCB International、Executive Fellow）と Soumya Chakrabarty氏（JCB International、Head of Emerging Technologies）の2名が理事として参加
- **Executive Committee**: 田中淳也氏がJCB代表として参加
- **Interoperability Working Group**: 田中淳也氏が議長を務める
- **各種ワーキンググループ**: コンタクト、コンタクトレス、3DS、トークナイゼーション等の技術ワーキンググループにJCB代表者が参加

([出典: EMVCo - Organisation Structure](https://www.emvco.com/about/organisation-structure/))

### 11.4 J/SmartとJ/Secureの関係

| 項目 | J/Smart | J/Secure |
|------|---------|----------|
| 対象取引 | 対面取引（Card Present） | 非対面取引（Card Not Present） |
| 技術基盤 | EMV Contact/Contactless Chip仕様 | EMV 3-D Secure仕様 |
| 認証方式 | ICチップ＋PIN/署名 | リスクベース認証＋チャレンジ認証 |
| 端末要件 | EMV対応POS端末/ATM | 3DS Server/SDK |
| 不正対策 | カード偽造防止、本人確認 | CNP不正防止、ライアビリティシフト |

両者はJCBのセキュリティ戦略の二本柱であり、対面取引と非対面取引の両方をカバーする包括的な不正対策フレームワークを構成している。

---

## 参考文献・出典一覧

1. [Wikipedia - EMV](https://en.wikipedia.org/wiki/EMV)
2. [EMVCo - Organisation Structure](https://www.emvco.com/about/organisation-structure/)
3. [EMVCo - Worldwide EMV Deployment Statistics](https://www.emvco.com/about-us/worldwide-emv-deployment-statistics/)
4. [EMVCo - EMV Chip Evolution, Security & Approvals](https://www.emvco.com/knowledge-hub/emv-chip-evolution-security-approvals/)
5. [EMVCo - Contactless Kernel Specification](https://www.emvco.com/knowledge-hub/coming-soon-first-emv-contactless-kernel-specification/)
6. [EMVCo - Payment Tokenisation](https://www.emvco.com/knowledge-hub/the-what-why-and-how-of-emv-payment-tokenisation/)
7. [Wikipedia - 3-D Secure](https://en.wikipedia.org/wiki/3-D_Secure)
8. [Wikipedia - Carte Bleue](https://en.wikipedia.org/wiki/Carte_Bleue)
9. [BNP Paribas Historical Archives - Smart cards](https://histoire.bnpparibas/en/smart-cards-a-french-invention-that-revolutionised-payments-22-across-the-world/)
10. [Cambridge University - PIN verification wedge vulnerability](http://www.cl.cam.ac.uk/research/security/banking/nopin/)
11. [Cambridge University - Pre-play attack](https://www.lightbluetouchpaper.org/2014/05/19/the-pre-play-vulnerability-in-chip-and-pin)
12. [ETH Zurich - Outsmarting the PIN code](https://ethz.ch/en/news-and-events/eth-news/news/2020/09/outsmarting-the-pin-code.html)
13. [ETH Zurich - Second security flaw](https://ethz.ch/en/news-and-events/eth-news/news/2021/02/security-flaw-detected-for-the-second-time-in-credit-cards.html)
14. [JCB Global - J/Smart](https://www.global.jcb/en/products/security/jsmart/)
15. [JCB Global - J/Secure FAQ](https://www.global.jcb/en/products/security/jsecure/faq/)
16. [Stax Payments - EMV Technology Impact](https://staxpayments.com/blog/emv-technology-impact-on-transactions/)
17. [Paragon Edge - EMV Testing Guide](https://www.paragonedge.com/blog/a-current-guide-to-emv-certification-and-testing-requirements)
18. [GPayments - 3D Secure Guide](https://www.gpayments.com/blog/article/what-is-3d-secure-a-complete-2026-guide-for-enterprise-payment-teams/)
19. [Chargeback Gurus - EMV Contactless Kernel](https://www.chargebackgurus.com/blog/emv-contactless-kernel)
20. [Payhuddle - C-8 Kernel Specification](https://www.payhuddle.com/post/emvco-c-8-kernel-specification)
21. [Digital Transactions - Getting Heard by EMVCo](https://www.digitaltransactions.net/magazine_articles/getting-heard-by-emvco/)
22. [ResearchGate - Chip and Skim](https://www.researchgate.net/publication/230839731_Chip_and_Skim_Cloning_EMV_Cards_with_the_Pre-play_Attack)
23. [ResearchGate - Chip and PIN is Broken](https://www.researchgate.net/publication/232638908_Chip_and_PIN_is_broken)
24. [Razorpay - Network Tokenization](https://razorpay.com/blog/network-tokenization-explained/)
25. [Cryptomathic - EMV Tokenization](https://www.cryptomathic.com/blog/the-challenges-and-advantages-of-emv-tokenization)
26. [ACM - EMV](https://cacm.acm.org/opinion/emv/)
27. [Finon.tech - 3DS Overview](https://finon.tech/blog/3d-secure-overview-acs-3ds-server-sdk)
28. [Photonpay - EMV Overview](https://www.photonpay.com/hk/blog/article/emv-europay-mastercard-and-visa?lang=en)

---

> 本レポートは公開情報に基づいて作成されており、各セクションに出典リンクを付記している。EMV仕様の詳細はEMVCo公式サイト（https://www.emvco.com）で公開されている仕様書を参照されたい。
