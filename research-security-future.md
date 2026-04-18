# 日本の決済セキュリティ規制と今後の展望

> 調査日: 2025年  
> 本レポートは公開情報に基づく調査結果をまとめたものです。各セクションに出典リンクを付記しています。

---

## 目次

1. [割賦販売法の改正履歴](#1-割賦販売法の改正履歴)
2. [クレジットカード・セキュリティガイドライン](#2-クレジットカードセキュリティガイドライン)
3. [PCI DSSと日本での適用](#3-pci-dssと日本での適用)
4. [日本クレジット協会の役割と統計データ](#4-日本クレジット協会の役割と統計データ)
5. [IC対応端末の普及率の推移](#5-ic対応端末の普及率の推移)
6. [非対面取引（EC）における不正利用対策](#6-非対面取引ecにおける不正利用対策)
7. [2027年のICチップベース本人確認義務化](#7-2027年のicチップベース本人確認義務化)
8. [FIDO認証・パスキーとクレジットカード決済の融合](#8-fido認証パスキーとクレジットカード決済の融合)
9. [CBDCデジタル円とクレジットカード業界への影響](#9-cbdcデジタル円とクレジットカード業界への影響)
10. [生体認証決済の動向](#10-生体認証決済の動向)
11. [オープンバンキングと日本のクレジットカード業界](#11-オープンバンキングと日本のクレジットカード業界)
12. [総括と今後の展望](#12-総括と今後の展望)
13. [よくある疑問（FAQ）](#よくある疑問faq)

---

## 1. 割賦販売法の改正履歴

### 1.1 改正の背景

割賦販売法は、クレジットカード取引を含む分割払い取引を規制する日本の主要法律である。近年のクレジットカード番号の漏洩・不正利用被害の増加、および4者間モデル（カード発行会社とアクワイアラーが異なるモデル）の普及に伴い、加盟店管理の不備が問題となっていた。

### 1.2 2016年改正（2018年施行）の詳細

2016年12月9日に公布された改正割賦販売法は、公布から18ヶ月以内に施行されることが定められ、2018年6月に施行された。

改正の主要ポイントは以下の通り:

**（1）クレジットカード情報の適切な管理と不正利用防止の義務化**
- 加盟店に対し、クレジットカード情報の適切な管理・保護を義務付け
- カード情報の非保持化、またはPCI DSS準拠を要求
- IC（EMV）対応端末の導入による対面取引での不正利用防止
- インターネット取引における不正利用防止措置の実施

**（2）アクワイアラー・PSP（決済代行業者）の登録制度の導入**
- 日本国内の加盟店と契約するアクワイアラーに登録を義務付け
- アクワイアラーとしての業務能力を持つ決済代行業者（PSP）にも登録を要求
- 海外アクワイアラーが日本国内の加盟店と契約する場合、自ら登録するか、登録済みPSPに業務を委託することを義務付け

**（3）加盟店調査義務**
- 登録アクワイアラー・PSPに対し、加盟店の初期調査（契約締結時）および中間調査（契約後）を義務付け
- 悪質な加盟店の是正・排除措置を要求

**（4）改善命令・登録取消**
- 加盟店調査義務に違反した場合、経済産業大臣が登録取消を含む行政処分を行える

出典:
- [経済産業省 - Act for Partial Revision of the Installment Sales Act](https://www.meti.go.jp/english/policy/economy/installment_sales/index.html)
- [アンダーソン・毛利・友常法律事務所 - 改正割賦販売法について（2018年6月）](https://www.amt-law.com/insights/newsletters/publication_0014200_ja_001)

### 1.3 2020年改正

2020年にも割賦販売法の改正が行われ、少額・包括信用購入あっせんに関する認定制度の創設や、書面交付の電子化などが盛り込まれた。フィンテック企業の参入促進と利用者保護の両立を目指す内容となっている。

---

## 2. クレジットカード・セキュリティガイドライン

### 2.1 ガイドラインの概要

クレジットカード・セキュリティガイドラインは、経済産業省が主導し、クレジット取引セキュリティ対策協議会が策定する実務指針である。割賦販売法に基づく「セキュリティ対策義務」の実務上の指針として位置づけられている。

### 2.2 バージョンの推移

| バージョン | 策定時期 | 主な内容 |
|-----------|---------|---------|
| 1.0 | 2016年 | 初版策定。カード情報非保持化・IC対応の方針提示 |
| 2.0 | 2018年 | 改正割賦販売法施行に合わせた改訂 |
| 3.0 | 2020年 | 非対面取引の不正利用対策強化 |
| 4.0 | 2022年 | EMV 3-Dセキュア導入の方向性明確化 |
| 5.0 | 2023年3月 | **EMV 3-Dセキュア（3Dセキュア2.0）の原則義務化を明記** |
| 6.0 | 2025年3月 | 最新版。3Dセキュア義務化の完全施行に対応 |

### 2.3 ガイドライン5.0の重要ポイント

2023年3月15日に公表されたバージョン5.0では、以下が明記された:

- **2025年3月末までに、原則としてすべてのEC加盟店にEMV 3-Dセキュアの導入を義務化**
- 不正利用が多発する加盟店（月間チャージバック額50万円以上が3ヶ月連続）には、3Dセキュアに加えてセキュリティコード確認、住所確認、不正検知システム等の追加対策を要求
- 対面取引ではIC対応端末の100%普及を目標

出典:
- [payabl - Credit Card Security Guidelines 5.0](https://payabl.com/news/credit-card-security-guidelines-5-0-what-to-know-about-japan-s-new-mandate)
- [Adyen - Credit Card Security Guidelines](https://docs.adyen.com/industries/markets/japan/credit-card-security-guidelines-compliance-guide)
- [Flagship - E-commerce Compliance Requirements](https://flagship.cc/en/blogs/columns/3ds-mandate)

---

## 3. PCI DSSと日本での適用

### 3.1 PCI DSSの概要

PCI DSS（Payment Card Industry Data Security Standard）は、Visa、Mastercard、American Express、JCB、Discoverの5大国際ブランドが設立したPCI Security Standards Council（PCI SSC）が策定するグローバルセキュリティ基準である。カード会員データを保存・処理・伝送するすべての事業者に適用される。

### 3.2 バージョンの推移

| バージョン | リリース時期 | 状況 |
|-----------|------------|------|
| v3.2.1 | 2018年5月 | 2024年3月31日に廃止 |
| v4.0 | 2022年3月 | 2024年3月31日より準拠必須 |
| v4.0.1 | 2024年6月 | 明確化のための更新版 |

v4.0の「将来日付要件」（future-dated requirements）は、**2025年3月31日をもってすべて必須化**された。

### 3.3 v4.0の主な変更点

- リスクベースのアプローチ（カスタマイズドアプローチ）の導入
- 多要素認証（MFA）要件の厳格化
- スコープの検証・文書化の強化
- 継続的なモニタリングの重視
- 暗号化要件の強化

### 3.4 日本での適用状況

日本では、改正割賦販売法により、カード情報を保持する事業者にPCI DSS準拠が実質的に義務付けられている。カード情報を保持しない場合は「非保持化」で対応可能だが、非保持化の場合でもセキュリティガイドラインに基づく対策が必要である。

JCBはPCI SSCの設立メンバーであり、日本のカード業界はPCI DSSの策定・普及に積極的に関与している。

出典:
- [PCI SSC - PCI DSS v4.0](https://www.pcisecuritystandards.org/)
- [keepnetlabs - What Is PCI DSS? 2025 Guide to v4.0 & v4.0.1](https://keepnetlabs.com/blog/what-are-payment-card-data-security-standards-pci-dss)
- [SecureTrust - PCI DSS 4.0 Requirements](https://www.securetrust.com/blog/pci-4-0-requirements)

---

## 4. 日本クレジット協会の役割と統計データ

### 4.1 日本クレジット協会（JCA）の役割

一般社団法人日本クレジット協会（Japan Consumer Credit Association / JCA）は、クレジット業界の健全な発展と消費者保護を目的とする業界団体である。主な役割は以下の通り:

- クレジットカード不正利用被害の統計調査・公表
- クレジットカード・セキュリティガイドラインの策定への参画
- 加盟店のセキュリティ対策の推進・啓発
- EMV 3-Dセキュア義務化の実施監督
- 消費者教育・啓発活動

### 4.2 不正利用被害額の推移

日本クレジット協会が公表する統計データに基づく不正利用被害額の推移:

| 年度 | 不正利用被害総額 | うちカード番号盗用 | 備考 |
|------|----------------|------------------|------|
| 2019年 | 約274億円 | 約223億円 | |
| 2020年 | 約253億円 | 約224億円 | コロナ禍で対面取引減少 |
| 2021年 | 約330億円 | 約312億円 | EC取引拡大に伴い急増 |
| 2022年 | 約437億円 | 約411億円 | 過去最高を更新 |
| 2023年 | 約541億円 | 約505億円 | 前年比23.9%増 |
| 2024年 | **約555億円** | **約513.5億円** | **過去最高を再更新** |

2024年の不正利用被害額555億円のうち、**92.5%にあたる約513億円がカード番号盗用**（非対面取引での不正利用）によるものであり、偽造カードによる被害はほぼゼロに近い水準まで減少している。

2025年上半期だけで約314億円の被害が報告されており、年間ベースでさらなる増加が懸念されている。

出典:
- [lock.pub - Credit Card Fraud in Japan](https://lock.pub/en/blog/credit-card-fusei-riyou)
- [nishino-law.com - 増加するクレカ不正利用](https://www.nishino-law.com/publics/index/123/detail=1/b_id=198/r_id=13412)
- [HiTRUST - Japan Mandates EMV 3-D Secure](https://www.hitrust.com/blog_Japan%20Mandates%20EMV%203-D%20Secure.html)
- [impress - 2025年EC不正利用実態](https://b-soudan.impress.co.jp/index.php/article/detail/1523)
- [Statista - Japan credit card fraud losses](https://www.statista.com/statistics/1232728/japan-credit-card-fraud-losses/)

### 4.3 不正利用の傾向分析

不正利用の手口は以下のように変遷している:

- **1997〜2003年**: 偽造カード（スキミング）が主流。被害額がピークに
- **2003年以降**: ICチップ導入により偽造カード被害が急減
- **2014年以降**: カード番号盗用（CNP不正）が急増。フィッシング、ECサイトからの情報漏洩、ダークウェブでの売買が主な手口
- **2020年以降**: コロナ禍によるEC取引拡大で被害が加速度的に増加

---

## 5. IC対応端末の普及率の推移

### 5.1 IC化推進の経緯

日本では、2016年の割賦販売法改正により、対面取引におけるIC（EMV）対応端末の導入が義務付けられた。2020年東京オリンピック・パラリンピックに向けたインバウンド対応も推進力となった。

### 5.2 普及率の推移

| 時期 | IC対応端末普及率 | 備考 |
|------|----------------|------|
| 2015年 | 約20% | 改正前の水準 |
| 2018年 | 約50% | 改正法施行時 |
| 2020年 | 約70% | 東京五輪目標年 |
| 2023年 | 約90%以上 | 大手チェーンはほぼ完了 |
| 2025年 | ほぼ100%に近い水準 | ガイドラインの目標達成に向け推進中 |

グローバルでは、2025年時点でEMV対応の対面取引が全世界の95%以上を占めるとされている。日本のICカード発行率はほぼ100%に達しているが、一部の中小加盟店では旧型端末が残存している。

### 5.3 IC対応の効果

IC対応端末の普及により、偽造カードによる不正利用被害は劇的に減少した。2023年時点で偽造カード被害はほぼゼロに近い水準となっている。一方で、不正利用の主戦場はオンライン（非対面）取引に完全にシフトしている。

出典:
- [EMVCo - Worldwide EMV Deployment Statistics](https://www.emvco.com/about-us/worldwide-emv-deployment-statistics/)
- [HiTRUST - Japan Mandates EMV 3-D Secure](https://www.hitrust.com/blog_Japan%20Mandates%20EMV%203-D%20Secure.html)

---

## 6. 非対面取引（EC）における不正利用対策

### 6.1 3Dセキュア2.0（EMV 3-D Secure）の義務化

#### 義務化の経緯

経済産業省（METI）およびクレジット取引セキュリティ対策協議会は、クレジットカード・セキュリティガイドライン5.0（2023年3月策定）において、**2025年3月末までに原則としてすべてのEC加盟店にEMV 3-Dセキュアの導入を義務化**する方針を明記した。

2025年4月1日より、日本国内のアクワイアリング接続を通じて処理されるすべてのオンラインクレジットカード決済に対し、強力な顧客認証（SCA）が必要となった。

#### 対象範囲

- 国内取引・越境取引の両方が対象
- クレジットカード、プリペイドカード、デビットカード、法人カードを含むすべてのカードブランド
- 対面取引（物理カード使用）は対象外

#### 3Dセキュア2.0の特徴

3Dセキュア2.0（EMV 3-D Secure）は、EMVCoが策定したオンライン取引の認証プロトコルであり、旧バージョン（3Dセキュア1.0）から大幅に改善されている:

- **リスクベース認証**: 低リスク取引は「フリクションレスフロー」で追加認証なしに処理
- **モバイル対応**: アプリ内決済にもネイティブ対応
- **豊富なデータ活用**: 100以上のデータポイントを用いたリスク判定
- **ユーザー体験の向上**: 旧バージョンで問題だったカート離脱率の改善

#### 欧州での先行事例

欧州ではPSD2/SCA規制により3Dセキュアが義務化され、**地域全体で不正利用が40〜60%減少**した。初期にはチェックアウト時の摩擦によるカート離脱率の上昇が懸念されたが、3Dセキュア2.0の導入により多くの問題が解消された。

#### 罰則

現時点では、3Dセキュア未導入に対する直接的な罰金は規定されていない。ただし、日本クレジット協会（JCA）が実施状況を監督し、アクワイアラーが取引の停止や加盟店契約の解除を行う可能性がある。

出典:
- [PCI Proxy - Navigating Japan's EMV 3-D Secure Mandate](https://www.pci-proxy.com/blog-posts/navigating-japans-emv-3dsecure-mandate-what-merchants-need-to-know)
- [Forter - New Guidance from JCA on EMV 3DS Mandate](https://www.forter.com/blog/new-guidance-from-japan-credit-associate-jca-on-emv-3ds-mandate/)
- [Adyen - Credit Card Security Guidelines](https://docs.adyen.com/industries/markets/japan/credit-card-security-guidelines-compliance-guide)
- [HiTRUST - Japan Mandates EMV 3-D Secure](https://www.hitrust.com/blog_Japan%20Mandates%20EMV%203-D%20Secure.html)
- [Medium/Tokyo Fintech - Are you ready for 3DS?](https://medium.com/tokyo-fintech/are-you-ready-for-3ds-aca56a9adbd1)

### 6.2 その他の不正利用対策

3Dセキュアに加え、以下の対策が推奨・義務化されている:

- **セキュリティコード（CVV/CVC）確認**: カード裏面の3〜4桁コードの入力要求
- **住所確認サービス（AVS）**: 請求先住所とカード登録住所の照合
- **不正検知システム**: AIを活用したリアルタイム不正検知
- **トークナイゼーション**: カード番号を一意のトークンに置換して保存
- **属性・行動分析**: デバイス情報、IPアドレス、購買パターン等の分析

---

## 7. 2027年のICチップベース本人確認義務化

### 7.1 背景と概要

日本政府は、対面取引におけるセキュリティをさらに強化するため、**2027年を目標にICチップを活用した本人確認（PIN入力）の完全義務化**を推進している。現在、日本ではICチップ搭載カードの発行率はほぼ100%に達しているが、実際の取引においてPIN入力（暗証番号入力）ではなくサイン（署名）で処理されるケースがまだ残存している。

### 7.2 主な内容

- **サイン取引の廃止**: 対面取引において、署名による本人確認からICチップ+PIN入力への完全移行
- **端末の完全IC対応**: すべての加盟店端末でICチップ読み取り・PIN入力が可能な状態を実現
- **コンタクトレス決済との両立**: タッチ決済（NFC）においてもICチップベースの認証を活用

### 7.3 期待される効果

- 対面取引における「なりすまし」の防止
- 紛失・盗難カードの不正利用リスクの大幅低減
- 国際的なセキュリティ基準との完全整合

### 7.4 課題

- 中小加盟店における端末更新コスト
- 高齢者等のPIN入力に対する心理的障壁
- 一部の業種（飲食店等）における運用フローの変更

出典:
- [経済産業省 - 割賦販売法改正関連](https://www.meti.go.jp/english/policy/economy/installment_sales/index.html)
- [Stripe - Merchant Management Under Japan's Installment Sales Act](https://stripe.com/en-mx/resources/more/japans-installment-sales-act-and-merchant-management)

---

## 8. FIDO認証・パスキーとクレジットカード決済の融合

### 8.1 FIDO認証とパスキーの概要

FIDO（Fast Identity Online）は、FIDO Allianceが策定するパスワードレス認証の国際標準規格である。パスキー（Passkeys）は、FIDOの技術を基盤とした、デバイスに紐づく公開鍵暗号方式の認証クレデンシャルであり、フィッシング耐性を持つ次世代認証手段として注目されている。

### 8.2 日本におけるFIDO/パスキーの普及状況

- **FIDO Japan Working Group**: 64の組織が参加（2025年時点）
- **50以上のパスキープロバイダー**が日本市場でサービスを展開中または計画中
- **Yahoo! JAPAN**: 全プラットフォームでパスキー対応を発表し、FIDO Allianceの事例として紹介
- **NTTドコモ、KDDI、ソフトバンク**: 各キャリアがパスキー対応を推進
- **メガバンク各行**: オンラインバンキングでのFIDO認証導入を検討・実施中

### 8.3 クレジットカード決済との融合

#### Visa Payment Passkey

Visaは「Visa Payment Passkey」を発表し、FIDO標準に基づくデバイスベースの認証をオンライン決済に統合する取り組みを進めている。主な特徴:

- カードオンファイルトークン、手動PAN入力、デジタルウォレットなど多様な決済方法に対応
- デバイスの生体認証（指紋、顔認証等）を決済認証に活用
- 3Dセキュアの認証手段としてパスキーを統合可能

#### 3Dセキュアとの統合

パスキーは、3Dセキュア2.0の認証手段として統合されることが期待されている。従来のSMS OTPやメールOTPに代わり、フィッシング耐性のある認証を提供することで、セキュリティと利便性の両立が可能になる。

### 8.4 金融庁（FSA）の動向

2026年4月16日、金融庁は「フィッシングに耐性のある多要素認証」の普及を促す公開キャンペーンを開始した。主なメッセージ:

- パスワードのみの認証は脆弱
- メール・SMS OTPはもはや十分ではない
- **パスキーおよびPKI認証を推奨**
- 全国の銀行協会、信用金庫、証券業界団体、警察庁と連携した取り組み

これは法律ではないが、規制当局のトーンの変化は、日本の金融業界において実装圧力として機能する可能性が高い。

出典:
- [Visa - Visa Payment Passkey](https://www.visa.com/en-us/products/visa-payment-passkey)
- [FIDO Alliance - Yahoo! JAPAN Passkeys](https://fidoalliance.org/yahoo-japan-announces-support-for-passkeys-across-available-platforms/)
- [Corbado - Japan FSA Passkeys: Push for Phishing-Resistant MFA (2026)](https://www.corbado.com/blog/japan-fsa-passkeys-phishing-resistant-mfa)
- [Corbado - Passkeys in Japan Overview](https://www.corbado.com/blog/passkeys-japan-overview)

---

## 9. CBDCデジタル円とクレジットカード業界への影響

### 9.1 日本銀行のCBDC取り組み

日本銀行（BOJ）は、中央銀行デジタル通貨（CBDC）「デジタル円」の研究・実証を段階的に進めている。

#### 実証実験の経緯

| 時期 | フェーズ | 内容 |
|------|---------|------|
| 2021年4月 | PoC Phase 1 | 基本的な発行・流通・還収の技術検証 |
| 2022年3月 | PoC Phase 2 | 付加機能（利息制限、保有上限等）の検証 |
| 2023年4月 | パイロットプログラム | 民間事業者を交えた実証実験開始 |
| 2025年5月 | パイロット進捗報告 | 実証の進捗を公表 |
| 2026年 | 越境決済パイロット | クロスボーダー決済の実証を計画 |

#### 現在の状況（2025年時点）

- BOJはCBDC発行の最終決定をまだ下していない
- 日本では依然として現金利用率が高い
- ただし、キャッシュレス決済比率は2024年に42.8%に到達し、政府目標の40%を前倒しで達成
- BOJはProject Agoráに参加し、トークン化されたホールセール中央銀行預金による越境決済の効率化を検証中

### 9.2 JCBのCBDC関連プロジェクト

JCBは、IDEMIA、Soft Spaceと共同で「JCBDC」プロジェクトを推進している:

- **Phase 1**: 既存のPOS端末を改修せずにCBDC決済を受け付けるソリューションを開発
- **Phase 2**: オフラインP2P決済の実証実験を実施

このプロジェクトは、既存のクレジットカード決済インフラとCBDCの共存・統合を目指すものとして注目される。

### 9.3 クレジットカード業界への影響

デジタル円が実現した場合、クレジットカード業界には以下の影響が想定される:

- **競合**: 即時決済・低コストのCBDCが、小額決済でクレジットカードと競合する可能性
- **共存**: JCBDCプロジェクトのように、既存決済インフラとの統合による共存モデル
- **新たな役割**: クレジットカード会社がCBDCのウォレット提供者・決済仲介者として機能する可能性
- **越境決済**: デジタル円による越境決済の効率化が、国際ブランドのビジネスモデルに影響

出典:
- [日本銀行 - Central Bank Digital Currency](https://www.boj.or.jp/en/paym/digital/index.htm)
- [JCB - JCBDC Phase 2 Pilot](https://www.global.jcb/en/press/2023/202312131700_others.html)
- [CoinDesk - BOJ explores tokenized central bank money](https://www.coindesk.com/business/2026/03/03/bank-of-japan-expands-blockchain-settlement-sandbox-as-2026-cbdc-decision-nears)
- [EconomyWatch - Japan to Launch Digital Yen Pilot](https://www.economywatch.com/japan-to-launch-digital-yen-pilot-for-cross-border-settlements-in-2026)
- [CoinGeek - Japan becomes more cashless](https://coingeek.com/japan-becomes-more-cashless-but-central-bank-undecided-on-cbdc/)

---

## 10. 生体認証決済の動向

### 10.1 大阪・関西万博2025での顔認証決済

2025年大阪・関西万博では、日本最大規模の顔認証決済システムが導入された。

- **提供**: 三井住友カード（stera terminal standard端末）、NEC（顔認証技術）
- **サービス名**: 「MYAKU-PE!（ミャクペ）」
- **仕組み**: 来場者が事前に顔特徴データと決済手段を登録し、店舗でカメラに顔を向けるだけでハンズフリー決済が可能
- **入場ゲート**: 顔認証による追加認証で、チケットの貸し借りによるなりすましを防止
- **万博会場外**: コンビニやカフェなど日常の場面でもキャッシュレス決済を体験可能

### 10.2 手のひら静脈認証

富士通が開発した手のひら静脈認証技術は、日本発の生体認証技術として世界的に注目されている:

- **原理**: 近赤外線で手のひらの静脈パターンを読み取り、個人を識別
- **特徴**: 体内の血管パターンを利用するため、指紋や顔認証と比較して偽造が極めて困難
- **銀行ATM**: 日本の複数の銀行でATMの本人確認に採用
- **グローバル展開**: UAE、シンガポールでの実証実験、JPMorgan Paymentsによる端末展開

### 10.3 その他の生体認証決済

- **指紋認証**: Apple Pay、Google Payなどのモバイル決済で広く利用
- **虹彩認証**: 高セキュリティ環境での利用が検討
- **行動認証**: タイピングパターン、歩行パターン等による継続的認証

### 10.4 今後の展望

生体認証決済は、以下の方向で発展が見込まれる:

- **マルチモーダル認証**: 複数の生体情報を組み合わせた認証の普及
- **決済端末への統合**: Verifone等の決済端末メーカーが生体認証モジュールを標準搭載
- **プライバシーとの両立**: 生体情報の保護に関する法規制の整備
- **FIDO認証との統合**: デバイスの生体認証をFIDO/パスキーと組み合わせた決済認証

出典:
- [Expo 2025 - Face Payment](https://www.expo2025.or.jp/en/expo-archive/myakupe/myakupe/facepay.html)
- [NEC - Face Recognition System for Expo 2025](https://www.nec.com/en/press/202405/global_20240523_02.html)
- [Sumitomo - MYAKU-PE!](https://www.sumitomo.gr.jp/english/expo2025/tech/smbc/)
- [IT Business Today - Japan's Palm Vein Tech](https://itbusinesstoday.com/tech/japans-palm-vein-tech-the-future-of-biometric-security/)
- [QubeBio - Palm Vein Payments](https://www.qubebio.com/palm-vein-payments/)

---

## 11. オープンバンキングと日本のクレジットカード業界

### 11.1 日本のオープンバンキングの経緯

| 時期 | 出来事 |
|------|--------|
| 2017年 | 銀行法改正。金融庁（FSA）がオープンAPI推進のガイドラインを公表 |
| 2018年6月 | 「電子決済等代行業者」の登録制度が施行 |
| 2019年1月 | 21社が電子決済等代行業者として登録 |
| 2019年3月 | 登録業者数が約40社に倍増 |
| 2020年 | 銀行のオープンAPI公開目標年 |

### 11.2 規制の枠組み

日本のオープンバンキングは、欧州のPSD2のような強制的なデータ共有義務ではなく、**銀行に対するAPI公開の「努力義務」**に基づいている:

- 銀行法改正により、電子決済等代行業者（EPSP）の登録制度を創設
- 銀行はオープンAPIの公開を「奨励」されているが、義務ではない
- 金融庁がセキュアなデータ交換の基準を設定
- フィンテック企業の参入を促進する環境整備

### 11.3 クレジットカード業界への影響

- **アカウントアグリゲーション**: 複数の銀行口座・クレジットカード情報を一元管理するサービスの普及
- **与信判断の高度化**: 銀行口座データを活用した、より精緻な与信審査の可能性
- **決済手段の多様化**: 銀行口座直結型決済がクレジットカードの代替手段として台頭
- **フィンテック連携**: クレジットカード会社とフィンテック企業の協業・競争の加速

### 11.4 2025年資金決済法改正

2025年の資金決済法改正では、以下の変更が導入された:

- ステーブルコインの決済手段としての規制整備
- 資金移動業の送金上限引き上げと3段階ライセンス制度
- 暗号資産交換業の仲介サービスに関する新たなライセンス制度

これらの改正は、クレジットカード業界を含む決済エコシステム全体に影響を与える。

出典:
- [Medium/Tokyo Fintech - Open Banking & Open APIs in Japan](https://medium.com/tokyo-fintech/open-banking-open-apis-in-japan-fc65bd8b1e8e)
- [Ozone API - Japan Open Banking Framework](https://ozoneapi.com/the-open-finance-tracker/library/japan-open-banking-framework/)
- [DSGPay - Open Banking in Japan](https://www.dsgpay.com/blog/open-banking-in-japan/)
- [banq.ai - Open API Banking Japan](https://www.banq.ai/regulation/japan-api-banking)
- [Chambers - Fintech 2026 Japan](https://practiceguides.chambers.com/practice-guides/fintech-2026/japan/trends-and-developments)
- [FINOLAB - Japan's 2025 Payment Services Act Amendment](https://finolab.tokyo/finolabresearch/fr-fintech-topics/summary-amendment-to-the-payment-services-act-2025-summary-of-key-points-fintech-topics-114/)

---

## 12. 総括と今後の展望

### 12.1 現状の課題

日本の決済セキュリティは、規制・技術の両面で急速に進化しているが、以下の課題が残る:

1. **不正利用被害の増加が止まらない**: 3Dセキュア義務化後も、2024年の被害額は555億円と過去最高を更新。対策の効果が被害の増加ペースに追いついていない
2. **中小加盟店の対応遅れ**: IC端末導入や3Dセキュア対応において、中小事業者の負担が大きい
3. **フィッシング攻撃の高度化**: 生成AIを悪用した偽サイト・フィッシングメールの巧妙化

### 12.2 今後のロードマップ

| 時期 | 予定される動き |
|------|--------------|
| 2025年4月〜 | EMV 3-Dセキュア完全義務化の運用開始 |
| 2025年3月 | PCI DSS v4.0.1の全要件必須化 |
| 2026年 | 金融庁によるフィッシング耐性MFA推進キャンペーン、デジタル円越境決済パイロット |
| 2027年 | ICチップベース本人確認（PIN入力）の完全義務化目標 |
| 2026〜2027年 | デジタル円の発行判断（BOJ） |

### 12.3 技術トレンドの融合

今後の日本の決済セキュリティは、以下の技術トレンドの融合により進化すると予想される:

```
┌─────────────────────────────────────────────────┐
│              次世代決済セキュリティ                │
├─────────────┬─────────────┬─────────────────────┤
│  FIDO/パスキー │  生体認証    │  AI不正検知         │
│  (認証基盤)   │  (本人確認)  │  (リスク分析)       │
├─────────────┴─────────────┴─────────────────────┤
│           3Dセキュア2.0 + トークナイゼーション      │
├─────────────────────────────────────────────────┤
│     PCI DSS v4.0 / 割賦販売法 / セキュリティGL     │
├─────────────────────────────────────────────────┤
│  CBDC(デジタル円) │ オープンバンキング │ DeFi/Web3  │
└─────────────────────────────────────────────────┘
```

### 12.4 キャッシュレス社会の進展

日本のキャッシュレス決済比率は2024年に42.8%（141兆円）に到達し、政府目標の40%を前倒しで達成した。クレジットカードはキャッシュレス決済の83%を占め、依然として主要な決済手段である。今後は80%のキャッシュレス比率を目指す中で、セキュリティの強化がさらに重要になる。

出典:
- [japonity - Japan's Fintech Revolution](https://japonity.com/tech/japan-fintech-revolution-cashless/)
- [Wise - Cashless Payment in Japan](https://wise.com/en-jp/blog/cashless-payment-methods-in-japan)
- [FXC Intelligence - Japan's cross-border payments market](https://www.fxcintel.com/research/analysis/japan-cross-border-payments-developments-2025)
- [METI - Results of FY2024 E-Commerce Market Survey](https://www.meti.go.jp/english/press/2025/0826_003.html)

---

## よくある疑問（FAQ）

### Q1: 3Dセキュアが義務化されたのに、なぜ不正利用被害額は増え続けているのか？

**A:** 2025年3月末に3Dセキュア2.0の導入が義務化されたが、2024年の不正利用被害額は555億円と過去最高を更新した。これには複数の構造的要因がある。第一に、義務化の効果が現れるにはタイムラグがあり、全加盟店への完全普及には時間がかかる。第二に、EC市場自体が急拡大しており、取引母数の増加が被害額を押し上げている。第三に、フィッシング攻撃が生成AIの悪用により高度化し、カード情報の窃取ペースが対策の普及速度を上回っている。欧州ではPSD2/SCA規制による3Dセキュア義務化後、不正利用が40〜60%減少した実績があるが、効果が顕在化するまでに数年を要した。日本でも中長期的には抑制効果が期待されるが、短期的にはフィッシング対策やAI不正検知など多層防御の併用が不可欠である。2025年上半期だけで約314億円の被害が報告されており、3Dセキュア単独では不十分であることが明らかになっている。
([出典: impress - 2025年EC不正利用実態](https://b-soudan.impress.co.jp/article/detail/1523))
([出典: HiTRUST - Japan Mandates EMV 3-D Secure](https://www.hitrust.com/blog_Japan%20Mandates%20EMV%203-D%20Secure.html))

### Q2: PCI DSSとクレジットカード・セキュリティガイドラインは何が違うのか？両方守る必要があるのか？

**A:** PCI DSSは、Visa・Mastercard・JCB等の国際ブランド5社が設立したPCI SSCが策定するグローバルなセキュリティ基準であり、カード会員データを保存・処理・伝送するすべての事業者に適用される。一方、クレジットカード・セキュリティガイドラインは、日本の経済産業省が主導しクレジット取引セキュリティ対策協議会が策定する国内向けの実務指針であり、割賦販売法に基づく「セキュリティ対策義務」の具体的な実施基準として機能する。両者の関係は「包含」に近い。ガイドラインはPCI DSS準拠を「カード情報を保持する場合の対策」として内包しつつ、3Dセキュア導入やIC端末対応など日本固有の要件を追加している。カード情報を保持する事業者はPCI DSSとガイドラインの両方を遵守する必要があり、非保持化した事業者はPCI DSS準拠は不要だがガイドラインの他の要件（3Dセキュア導入等）は遵守が必要である。
([出典: PCI SSC - PCI DSS](https://www.pcisecuritystandards.org/))
([出典: Adyen - Credit Card Security Guidelines](https://docs.adyen.com/industries/markets/japan/credit-card-security-guidelines-compliance-guide))

### Q3: 「カード情報の非保持化」とは具体的に何をすることか？非保持化すればPCI DSS準拠は不要か？

**A:** カード情報の非保持化とは、加盟店のサーバーやネットワーク上でカード番号・有効期限・セキュリティコード等のカード会員データを「保存・処理・通過」させないことを指す。具体的な実装方法としては、（1）決済代行業者（PSP）が提供するリダイレクト型決済画面を利用し、カード情報の入力をPSPのサーバー上で行う方式、（2）JavaScript型（トークン型）で、カード情報をブラウザからPSPに直接送信しトークンに変換する方式、がある。非保持化を達成すれば、加盟店自身がPCI DSSの全要件に準拠する必要はなくなる。ただし、非保持化は「PCI DSSが不要」という意味ではなく、カード情報を実際に処理するPSP側がPCI DSSに準拠している必要がある。また、非保持化した加盟店でも、セキュリティガイドラインに基づく3Dセキュア導入や不正検知システムの実装など、他のセキュリティ対策義務は引き続き適用される。
([出典: 経済産業省 - 割賦販売法改正](https://www.meti.go.jp/english/policy/economy/installment_sales/index.html))
([出典: payabl - Credit Card Security Guidelines 5.0](https://payabl.com/news/credit-card-security-guidelines-5-0-what-to-know-about-japan-s-new-mandate))

### Q4: 3Dセキュア2.0の「フリクションレス認証」はなぜ安全と言えるのか？認証していないのでは？

**A:** フリクションレス認証は「認証を省略している」のではなく、「目に見えない形で認証を行っている」のが正確な理解である。3Dセキュア2.0では、取引ごとに100以上のデータポイント（デバイス情報、IPアドレス、ブラウザ言語、タイムゾーン、過去の取引履歴、配送先住所、購買パターン等）がイシュアーのACS（Access Control Server）に送信され、リスクベース認証（RBA）エンジンがリアルタイムでリスクスコアを算出する。低リスクと判定された取引（全体の約85〜95%）はフリクションレスフローで処理され、カード保有者に追加の認証操作を求めない。高リスクと判定された取引のみ、チャレンジフロー（OTP入力、生体認証等）に進む。つまり、フリクションレス認証はAIと大量のコンテキストデータに基づく「見えない認証」であり、従来のパスワード入力よりもむしろ多くの情報を分析している。欧州のPSD2/SCA規制でもこのリスクベースアプローチは認められており、取引リスク分析（TRA）による免除として制度化されている。
([出典: 3dsecure2.com - Frictionless Flow](https://3dsecure2.com/frictionless-flow/))
([出典: chargebackgurus - Understanding 3D Secure 2.0](https://www.chargebackgurus.com/blog/understanding-frictionless-3d-secure-2.0-technology))

### Q5: デジタル円（CBDC）が実現したら、クレジットカードは不要になるのか？

**A:** デジタル円が実現しても、クレジットカードが不要になる可能性は低い。両者は根本的に異なる機能を持つためである。デジタル円は「即時決済」の手段であり、銀行口座の残高や事前チャージした金額の範囲内でしか利用できない。一方、クレジットカードは「信用供与（後払い）」の機能を持ち、分割払い・リボ払い・ポイント還元・付帯保険・海外利用など、単なる決済を超えた付加価値を提供する。日本銀行もCBDCは現金の代替であり、民間の決済サービスとの共存を前提としている。実際にJCBはIDEMIA・Soft Spaceと共同で「JCBDC」プロジェクトを推進し、既存のPOS端末でCBDC決済を受け付けるソリューションを開発している。これはクレジットカードインフラとCBDCの統合を目指すものであり、「置き換え」ではなく「共存」のモデルである。2024年時点で日本のキャッシュレス決済の83%をクレジットカードが占めており、この構造が短期間で変わることは考えにくい。
([出典: 日本銀行 - CBDC](https://www.boj.or.jp/en/paym/digital/index.htm))
([出典: JCB - JCBDC Phase 2](https://www.global.jcb/en/press/2023/202312131700_others.html))
([出典: FXC Intelligence - Japan's cross-border payments](https://www.fxcintel.com/research/analysis/japan-cross-border-payments-developments-2025))

### Q6: パスキー（FIDO）とクレジットカードの3Dセキュアはどう関係するのか？

**A:** パスキー（FIDO2/WebAuthn）と3Dセキュアは、現在急速に融合が進んでいる。FIDO Allianceは「FIDO Authentication and EMV 3-D Secure」というテクニカルノートを公開し、FIDOをEMV 3DSの認証手段として統合する方法を定義している。具体的には、3Dセキュア2.0のチャレンジフローにおいて、従来のSMS OTPやメールOTPの代わりにパスキー（デバイスの生体認証＋公開鍵暗号）を認証手段として使用できる。Visaは「Visa Payment Passkey」を発表し、FIDO標準に基づくデバイスベースの認証をオンライン決済に統合する取り組みを進めている。W3Cの「Secure Payment Confirmation（SPC）」仕様も、WebAuthnを決済認証に特化させたAPIとして標準化が進んでいる。パスキーはフィッシング耐性を持つため、SMS OTPの脆弱性（SIMスワップ攻撃等）を解消し、3Dセキュアの認証強度を大幅に向上させる。2026年4月には金融庁もフィッシング耐性MFAとしてパスキーを推奨するキャンペーンを開始した。
([出典: FIDO Alliance - FIDO and EMV 3-D Secure](https://fidoalliance.org/technical-note-fido-authentication-and-emv-3-d-secure-using-fido-for-payment-authentication/))
([出典: Visa - Payment Passkey](https://corporate.visa.com/en-us/products/visa-payment-passkey.html))
([出典: useideem - Passkeys and Payment Authentication](https://www.useideem.com/post/passkeys-payment-authentication-spc-3ds-fido-converge))

### Q7: 顔認証決済や手のひら認証は、生体情報が漏洩したらどうなるのか？パスワードのように変更できないのでは？

**A:** 生体情報そのもの（顔画像や静脈パターンの生データ）が漏洩した場合、パスワードのように変更できないという懸念は正当である。しかし、現代の生体認証システムでは複数の技術的対策が講じられている。第一に、「テンプレート保護（Biometric Template Protection）」技術により、生体情報は不可逆な数学的変換を経てテンプレート化され、元の生体データに復元できない形で保存される。第二に、「キャンセラブル生体認証（Cancelable Biometrics）」技術により、同じ生体情報から異なる変換パラメータを用いて複数の異なるテンプレートを生成できるため、漏洩時には新しいテンプレートに「再発行」が可能である。第三に、FIDO認証のように生体情報をデバイス内のセキュアエレメントに閉じ込め、サーバーには一切送信しない「マッチオンデバイス」方式が主流になりつつある。大阪万博の顔認証決済「MYAKU-PE!」でも、顔特徴データは暗号化されて管理されている。富士通の手のひら静脈認証は体内の血管パターンを利用するため、外部からの偽造が極めて困難という物理的な安全性も備えている。
([出典: mantratec - Cancelable Biometrics & Template Protection](https://blog.mantratec.com/Cancelable-Biometrics-Template-Protection))
([出典: Springer - Cancelable biometric schemes](https://link.springer.com/10.1186/s42400-023-00137-0))
([出典: Expo 2025 - Face Payment](https://www.expo2025.or.jp/en/expo-archive/myakupe/myakupe/facepay.html))

### Q8: なぜ日本の割賦販売法は経済産業省の管轄で、金融庁ではないのか？

**A:** これは日本の行政組織の歴史的経緯に起因する。割賦販売法は1961年に制定された法律で、その立法趣旨は「消費者の購買活動における分割払い取引の適正化」、すなわち商取引・流通の規制であった。当時の所管は通商産業省（現・経済産業省）であり、「商品の販売方法」を規制する産業政策の一環として位置づけられた。一方、金融庁（2000年設置）は銀行法・資金決済法・金融商品取引法など「金融サービス」を所管する。割賦販売法は「販売（商取引）」の側面からクレジットを規制し、金融庁所管の法律は「金融（資金移動・貸金）」の側面から規制するという棲み分けがある。ただし、実際にはクレジットカード取引は商取引と金融の両面を持つため、規制の重複・隙間が生じることがある。Lexologyの分析でも「資金決済法・銀行法は金融庁、割賦販売法は経済産業省が所管し、一部重複がある」と指摘されている。近年のフィンテック発展に伴い、省庁横断的な規制の整合性が課題となっている。
([出典: Lexology - Payments framework in Japan](https://www.lexology.com/library/detail.aspx?g=a4d30eb5-33d8-4781-b1f6-396f04e563cd))
([出典: 経済産業省 - Installment Sales Act](https://www.meti.go.jp/english/policy/economy/installment_sales/index.html))

### Q9: オープンバンキングが進むと、クレジットカード会社のビジネスモデルはどう変わるのか？

**A:** オープンバンキングの進展は、クレジットカード会社に「脅威」と「機会」の両面をもたらす。脅威の面では、銀行口座直結型の即時決済（A2A: Account-to-Account）が普及すると、Visa・Mastercardなどのカードネットワークを介さない決済が増加し、インターチェンジフィー（加盟店手数料）収入が減少する可能性がある。欧州ではPSD2によりオープンバンキングが義務化され、A2A決済の成長が加速している。一方、機会の面では、銀行口座データへのアクセスにより与信審査の精度が向上し、より適切な信用供与が可能になる。また、カード会社がアグリゲーションサービスやBaaS（Banking as a Service）プラットフォームを提供する新たな収益源も生まれる。日本では銀行のAPI公開は「努力義務」にとどまり、欧州ほど急速な変化は起きていないが、電子決済等代行業者の登録数は増加傾向にある。クレジットカード会社は「決済処理業者」から「総合金融プラットフォーム」への転換を迫られている。
([出典: ibsintelligence - Open Banking transforming financial world](https://ibsintelligence.com/blogs/how-open-banking-is-transforming-the-financial-world/))
([出典: cardrates - Credit Card Issuers on Notice](https://www.cardrates.com/news/visa-exits-open-banking-business-in-the-us/))
([出典: Medium/Tokyo Fintech - Open Banking in Japan](https://medium.com/tokyo-fintech/open-banking-open-apis-in-japan-fc65bd8b1e8e))

### Q10: EMV 3-D SecureのECI・transStatus・CAVVの内容が重複しているように見えるのはなぜか？

**A:** ECI・transStatus・CAVVは一見重複して見えるが、それぞれ異なる目的・受信者・利用タイミングを持つ。**transStatus**はACS（Access Control Server）が返す認証プロセスの結果コード（Y=認証成功、N=認証失敗、A=試行、C=チャレンジ要求、U=認証不可等）であり、3DSプロトコル内部でのリアルタイムな認証状態を示す。**ECI（Electronic Commerce Indicator）**はDirectory Serverが付与する2桁のコードで、認証結果を「オーソリゼーション（決済承認）メッセージ」に載せてカードネットワーク経由でイシュアーに伝達するためのものである。Visaでは05=完全認証、06=試行、07=未認証/失敗となる。**CAVV（Cardholder Authentication Verification Value）**は暗号学的な検証値であり、認証結果の改ざん防止を目的とする。イシュアーはCAVVを検証することで、認証結果が正当なACSから発行されたものであることを暗号的に確認できる。つまり、transStatusは「認証プロセスの状態」、ECIは「決済ネットワークへの認証結果の伝達」、CAVVは「認証結果の暗号学的な真正性証明」という異なるレイヤーの役割を担っている。
([出典: Adyen - transStatus](https://help.adyen.com/knowledge/3d-secure/understand-3ds/what-does-trans-status-on-the-3ds-section-of-the-payment-details-page-mean))
([出典: chargebacks911 - ECI Indicator](https://chargebacks911.com/eci-indicator/))
([出典: approvely - How to Interpret 3DS-Verified Transactions](https://docs.approvely.com/docs/how-to-interpret-3ds-verified-transactions))

### Q11: PCI DSS v4.0で何が大きく変わったのか？v3.2.1からの移行で最も注意すべき点は？

**A:** PCI DSS v4.0は2022年3月にリリースされ、2024年3月31日よりv3.2.1に代わって準拠必須となった。さらに「将来日付要件」は2025年3月31日に全て必須化された。最大の変更点は「カスタマイズドアプローチ」の導入で、従来の画一的な要件充足に加え、組織固有のリスク分析に基づく代替的なセキュリティ対策が認められるようになった。具体的な注意点としては、（1）多要素認証（MFA）がカード会員データ環境へのすべてのアクセスに拡大された、（2）パスワード要件が最低12文字に強化された、（3）ターゲットリスク分析（TRA）の文書化が必須となった、（4）Webアプリケーションのスキャン頻度が増加した、（5）暗号化要件が強化されTLS 1.2以上が必須となった、などがある。v4.0.1（2024年6月リリース）は明確化のための更新版であり、新たな要件の追加はない。移行で最も注意すべきは、将来日付要件の必須化に伴う対応漏れであり、特にMFA拡大とTRA文書化は多くの組織で追加作業が必要となる。
([出典: keepnetlabs - PCI DSS v4.0 Guide](https://keepnetlabs.com/blog/what-are-payment-card-data-security-standards-pci-dss))
([出典: PCI SSC](https://www.pcisecuritystandards.org/))

### Q12: 日本のキャッシュレス決済比率は今どのくらいか？クレジットカードの位置づけは？

**A:** 経済産業省の調査によると、日本のキャッシュレス決済比率は2024年に42.8%（約141兆円）に到達し、政府が掲げていた「2025年までに40%」の目標を1年前倒しで達成した。決済手段別の内訳では、クレジットカードがキャッシュレス決済額の約83%を占め、圧倒的な主要手段となっている。これにQRコード決済（約8.6%）、電子マネー（約5.1%）、デビットカード（約2.9%）が続く。2026年には総務省の家計調査で、2人以上世帯の支出におけるクレジットカード決済の割合（36.3%）が現金（35.3%）を初めて上回ったことも報告されている。政府は次の目標として80%のキャッシュレス比率を掲げているが、高齢者層の現金志向や中小店舗の端末導入コストなどの課題が残る。クレジットカードは当面、日本のキャッシュレス化の中核を担い続けると見られる。
([出典: japonity - Japan's Fintech Revolution](https://japonity.com/tech/japan-fintech-revolution-cashless/))
([出典: Wise - Cashless Payment in Japan](https://wise.com/en-jp/blog/cashless-payment-methods-in-japan))
([出典: Kyodo News - Japan cashless adoption](https://english.kyodonews.net/news/2024/09/7a980df7d594-aging-japan-struggling-with-slow-adoption-of-cashless-payments.html))

### Q13: 3Dセキュア1.0と2.0は何が違うのか？なぜ1.0は廃止されたのか？

**A:** 3Dセキュア1.0（2001年〜）は、すべてのオンライン取引でカード保有者にパスワード入力を求める「静的認証」方式であった。この方式には深刻な問題があった。（1）固定パスワードを忘れるユーザーが多く、カート離脱率が大幅に上昇した（一部の調査では離脱率が20〜30%増加）、（2）モバイルブラウザでの表示に対応しておらず、スマートフォン時代に適合しなかった、（3）フィッシングで固定パスワードが窃取されるリスクがあった。3Dセキュア2.0（EMV 3-D Secure、2016年仕様策定）は、これらの問題を根本的に解決した。リスクベース認証により低リスク取引はフリクションレスで処理し、100以上のデータポイントによるリアルタイムリスク分析、モバイルSDKによるアプリ内ネイティブ対応、生体認証やOTPなど多様な認証手段のサポートを実現した。Visa・Mastercardは2022年10月に3Dセキュア1.0のサポートを終了し、EMV 3DSへの完全移行を完了した。
([出典: gpayments - EMV 3DS 2.x vs 3DS 1.0](https://www.gpayments.com/blog/article/emv-3ds-2-x-vs-3ds-1-0-what-changed-and-why-it-matters/))
([出典: ravelin - Difference between 3D Secure 1, 2 and 2.3](https://www.ravelin.com/blog/whats-the-difference-between-3d-secure-1-and-2))

### Q14: トークナイゼーションとは何か？暗号化とは何が違うのか？

**A:** トークナイゼーションとは、クレジットカード番号（PAN）を、元の番号とは無関係なランダムな文字列（トークン）に置き換える技術である。暗号化との最大の違いは「可逆性」にある。暗号化は鍵があれば元のデータに復号できるが、トークンは数学的な関係を持たないため、トークンから元のカード番号を逆算することは原理的に不可能である。元のカード番号とトークンの対応関係は、トークンサービスプロバイダー（TSP）が管理する「トークンボルト」にのみ保存される。Apple Pay・Google Payなどのモバイル決済では、デバイスにカード番号ではなくトークンが保存されるため、デバイスが盗まれてもカード番号は漏洩しない。また、トークンは特定の加盟店・デバイス・取引種別に紐づけて発行できるため、仮にトークンが漏洩しても他の場所では使用できない。PCI DSSの観点では、トークン化されたデータはカード会員データに該当しないため、トークンのみを扱うシステムはPCI DSSのスコープ外となり、準拠負担が大幅に軽減される。
([出典: PCI SSC](https://www.pcisecuritystandards.org/))
([出典: EMVCo - EMV Payment Tokenisation](https://www.emvco.com/emv-technologies/payment-tokenisation/))

### Q15: 3Dセキュアの「免除（Exemption）」とは何か？すべての取引で認証が必要なのか？

**A:** EMV 3-D Secure 2.0では、すべての取引で追加認証（チャレンジ）が必要なわけではない。特定の条件を満たす取引は「免除（Exemption）」として、チャレンジなしで処理できる。欧州のPSD2/SCA規制では以下の免除カテゴリが明確に定義されている。（1）**低額取引免除（Low Value Exemption）**: 30ユーロ以下の取引（ただし累計150ユーロまたは連続5回まで）。（2）**取引リスク分析免除（TRA: Transaction Risk Analysis）**: アクワイアラーの不正率が一定基準以下の場合、金額に応じた閾値（100〜500ユーロ）まで免除可能。（3）**信頼された受取人（Trusted Beneficiary）**: カード保有者が特定の加盟店を「信頼リスト」に登録した場合。（4）**定期的な支払い（Recurring Transaction）**: 同一金額・同一加盟店への定期課金（初回は認証必要）。（5）**法人取引（Corporate Transaction）**: 法人カードによるB2B取引。日本では欧州のような法的な免除制度は明文化されていないが、3Dセキュア2.0のリスクベース認証により、低リスク取引はフリクションレスフロー（実質的な免除）で処理される。日本のセキュリティガイドライン6.0では、3Dセキュアの導入を原則義務化しつつも、リスクベース認証による柔軟な運用を認めている。
([出典: GPayments - PSD2 Strong Customer Authentication Guide](https://www.gpayments.com/blog/article/3d-secure-and-psd2-strong-customer-authentication-a-guide-for-european-and-uk-psps/))
([出典: PCI Proxy - Navigating Japan's EMV 3DS Mandate](https://www.pci-proxy.com/blog-posts/navigating-japans-emv-3dsecure-mandate-what-merchants-need-to-know))

### Q16: 日本の3Dセキュア義務化と欧州のPSD2/SCA義務化は何が違うのか？

**A:** 日本と欧州の3Dセキュア義務化は、目的は同じ（オンライン不正利用の削減）だが、法的枠組みと実施方法が大きく異なる。欧州のPSD2/SCA（Strong Customer Authentication）は、EU法（Payment Services Directive 2）に基づく法的義務であり、「知識」「所持」「生体」の3要素のうち2つ以上を使用した認証を義務付けている。違反した場合は規制当局による罰則の対象となる。免除カテゴリも法律で明確に定義されている。一方、日本の3Dセキュア義務化は、割賦販売法に基づく「セキュリティ対策義務」の実務指針であるクレジットカード・セキュリティガイドラインに基づいている。直接的な罰金規定はないが、日本クレジット協会（JCA）が実施状況を監督し、未対応の加盟店に対してはアクワイアラーが取引停止や契約解除を行う可能性がある。また、欧州ではSCA要件として3Dセキュア以外の認証手段も認められるが、日本ではEMV 3-D Secureが事実上の唯一の標準として位置づけられている。効果の面では、欧州ではPSD2/SCA導入後に不正利用が40〜60%減少した実績があり、日本でも同様の効果が期待されている。
([出典: Forter - New Guidance from JCA on EMV 3DS Mandate](https://www.forter.com/blog/new-guidance-from-japan-credit-associate-jca-on-emv-3ds-mandate/))
([出典: HiTRUST - Japan Mandates EMV 3-D Secure](https://www.hitrust.com/blog_Japan%20Mandates%20EMV%203-D%20Secure.html))

---

> **免責事項**: 本レポートは公開情報に基づく調査結果であり、法的助言を構成するものではありません。最新の規制動向については、経済産業省、金融庁、日本クレジット協会等の公式情報をご確認ください。
