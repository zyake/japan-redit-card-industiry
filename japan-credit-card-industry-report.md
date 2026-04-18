# 日本のクレジットカード業界 総合レポート

> 本レポートは5つの専門調査を統合した包括的な資料です。  
> 各トピックの詳細は個別レポートファイルを参照してください。

---

## レポート構成

| # | トピック | ファイル | 概要 |
|---|---------|---------|------|
| 1 | 日本のクレジットカード業界の歴史 | [research-history.md](./research-history.md) | 1950年代のダイナースクラブ上陸〜JCB設立〜バブル期〜キャッシュレス推進・PayPay台頭まで。割賦販売法の変遷、リボ払い・分割払い文化も収録 |
| 2 | EMV規格の技術詳細 | [research-emv.md](./research-emv.md) | EMV誕生背景、バージョン変遷（1.0〜4.4）、EMVCo組織構造、Book 1〜4詳細、カーネル、3-D Secure、トークナイゼーション、各国移行状況、脆弱性研究、JCB J/Smart・J/Secure |
| 3 | 磁気ストライプカード技術 | [research-magnetic-stripe.md](./research-magnetic-stripe.md) | Forrest Parryの発明経緯、IBM IRDでの開発、Track 1/2/3の物理構造、ISO規格、Lo-Co/Hi-Co、データフォーマット、POS端末発展史、スキミング、Mastercardの廃止計画 |
| 4 | ICカード（スマートカード）技術 | [research-ic-card.md](./research-ic-card.md) | 発明の歴史（Gröttrup/Dethloff/Moreno）、Carte Bancaire B0M4、チップ物理構造、ISO/IEC 7816・14443、SDA/DDA/CDA、Java Card/MULTOS、FeliCa/Suica/おサイフケータイ、製造プロセス |
| 5 | 決済セキュリティ規制と将来展望 | [research-security-future.md](./research-security-future.md) | 割賦販売法改正、PCI DSS v4.0、不正利用被害統計、3Dセキュア義務化、FIDO/パスキー、CBDC デジタル円、生体認証決済、オープンバンキング |

---

## エグゼクティブサマリー

### 日本のクレジットカード業界の全体像


#### 歴史の流れ

```
1890年代  チャージコイン（金属トークン）
    ↓
1928年    チャージプレート（Charga-Plate）
    ↓
1950年    米国Diners Club誕生 → 1960年 日本ダイナースクラブ設立
    ↓
1960年    Forrest Parry（IBM）が磁気ストライプを発明
    ↓
1961年    JCB設立 — 日本初のクレジットカード発行
    ↓
1970年代  銀行系カード会社の設立ラッシュ（住友カード、UCカード、DCカード等）
    ↓
1980年代  流通系カード台頭（セゾン、イオン）、バブル期の急成長
    ↓
1986年    フランスでCarte Bancaire B0M4 — 世界初のスマート決済カード
    ↓
1990年代  バブル崩壊、カード会社再編、EMV規格策定開始（1994年〜）
    ↓
2001年    JCBがICチップ搭載カード「J/Smart」発行開始
    ↓
2005年    マレーシアが世界初のEMV完全移行達成
    ↓
2009年    JCBがEMVCoに加入
    ↓
2015年    米国でEMVライアビリティシフト
    ↓
2018年    日本で改正割賦販売法施行 → IC対応端末の設置義務化
    ↓
2020年    IC対応完全移行期限
    ↓
2024年    日本のキャッシュレス比率42.8%（141兆円）達成
    ↓
2025年    EMV 3-Dセキュア完全義務化、PIN入力が標準化
    ↓
2027年    ICチップベース本人確認の完全義務化目標
    ↓
2033年    Mastercardが磁気ストライプを完全廃止予定
```

#### 決済カード技術の進化

| 世代 | 技術 | 時代 | セキュリティ | 詳細 |
|------|------|------|------------|------|
| 第0世代 | 台帳・チャージコイン・チャージプレート | 1800年代〜1960年代 | なし | [research-magnetic-stripe.md §1](./research-magnetic-stripe.md) |
| 第1世代 | エンボスカード＋インプリンター | 1950年代〜1980年代 | 署名のみ | [research-magnetic-stripe.md §8](./research-magnetic-stripe.md) |
| 第2世代 | 磁気ストライプカード | 1970年代〜2020年代 | 静的データ（スキミングに脆弱） | [research-magnetic-stripe.md §2-7](./research-magnetic-stripe.md) |
| 第3世代 | ICカード（EMV） | 1990年代〜現在 | 動的暗号生成（SDA/DDA/CDA） | [research-ic-card.md](./research-ic-card.md), [research-emv.md](./research-emv.md) |
| 第4世代 | 非接触・モバイル・トークン化 | 2010年代〜現在 | トークナイゼーション＋生体認証 | [research-emv.md §7-8](./research-emv.md) |
| 第5世代 | FIDO/パスキー・CBDC・生体認証 | 2025年〜 | フィッシング耐性MFA | [research-security-future.md §8-10](./research-security-future.md) |

#### 日本の不正利用被害と対策の推移

| 年 | 被害総額 | うちカード番号盗用 | うち偽造カード | 主な対策 |
|----|---------|-----------------|--------------|---------|
| 2019 | 274億円 | 223億円 | — | IC端末普及推進 |
| 2020 | 253億円 | 224億円 | — | 改正割賦販売法完全施行 |
| 2021 | 330億円 | 312億円 | — | 3Dセキュア導入推進 |
| 2022 | 437億円 | 411億円 | — | セキュリティGL 4.0 |
| 2023 | 541億円 | 505億円 | ≒0 | セキュリティGL 5.0（3DS義務化方針） |
| 2024 | **555億円** | **513億円** | ≒0 | 3DS完全義務化（2025年4月〜） |

> ICカード普及により偽造カード被害はほぼゼロに。一方、オンライン不正（カード番号盗用）が被害の92.5%を占め、増加が続いている。

詳細: [research-security-future.md §4](./research-security-future.md)

#### EMVとは — 一言で

EMV（Europay, Mastercard, Visa）は、ICチップ搭載決済カードのグローバル技術標準。6社（Visa, Mastercard, JCB, American Express, China UnionPay, Discover）が均等所有するEMVCoが管理。取引ごとに一意の暗号を生成し、磁気ストライプの静的データ問題を解決した。

詳細: [research-emv.md](./research-emv.md)

#### 磁気カード vs ICカード — 一言で

| | 磁気ストライプ | ICカード（EMV） |
|---|---|---|
| データ | 静的（毎回同じ） | 動的（毎回異なる暗号生成） |
| 偽造 | 容易（スキミング） | 極めて困難 |
| 認証 | 署名 | PIN / 生体認証 |
| 廃止予定 | 2033年（Mastercard） | 現行標準 |

詳細: [research-magnetic-stripe.md](./research-magnetic-stripe.md), [research-ic-card.md](./research-ic-card.md)

---

## 今後の注目ポイント

| 時期 | イベント | 詳細ファイル |
|------|---------|------------|
| 2025年4月〜 | EMV 3-Dセキュア完全義務化 | [research-security-future.md §6](./research-security-future.md) |
| 2025年3月 | PCI DSS v4.0.1 全要件必須化 | [research-security-future.md §3](./research-security-future.md) |
| 2026年 | 金融庁フィッシング耐性MFA推進、デジタル円越境決済パイロット | [research-security-future.md §8-9](./research-security-future.md) |
| 2027年 | ICチップベース本人確認（PIN）完全義務化 | [research-security-future.md §7](./research-security-future.md) |
| 2029年 | Mastercard新規カードから磁気ストライプ廃止 | [research-magnetic-stripe.md §10](./research-magnetic-stripe.md) |
| 2033年 | Mastercard全カードから磁気ストライプ完全消滅 | [research-magnetic-stripe.md §10](./research-magnetic-stripe.md) |

---

> 各個別レポートには詳細な技術解説、比較表、図解、出典リンクが含まれています。
> Content was rephrased for compliance with licensing restrictions.
