# 観測所のウェブサイトの棚卸し

観測所のウェブサイト（https://www.nro.nao.ac.jp/）にあるページを一覧にしたものです。ページごとに、読み手、日英の版、最終更新日、更新の頻度の見込み、正本を文脈基盤に移した場合の移り先（案）、担当の記録をまとめました。[0015](../decisions/0015-ウェブサイトの事実の正本を文脈基盤に移す方針を定める.md) の材料です。

- **確認日：** 2026-12-16。担い手は AI（Claude）。所長の依頼で作成した。
- **集め方：** サイトの WordPress の公開 API（`/wp-json/wp/v2/` と `/en/wp-json/wp/v2/`）から、固定ページと投稿の一覧、最終更新日、本文を取得した。全ページの HTTP の応答も確かめた。管理画面には入っていない。下書きと非公開のページは含まない。
- **数：** 日本語のサイトは固定ページ 78 件と投稿 48 件、英語のサイト（`/en/`）は固定ページ 24 件と投稿 2 件。
- **最終更新日の読み方：** 2026-06-23〜07-02 に、ほぼすべてのページの更新日が集まっている。新しいサイトへの移行の日付とみられる（2026-06-30 のお知らせ「新ウェブサイト更新中」。推測）。この期間の日付は「移行時」と書き、それより後の日付だけを書いた。
- **更新の頻度の見込み：** ページの中身から AI が見立てた（仮説）。実際の更新の記録はない。
- **移り先（案）：** [0015](../decisions/0015-ウェブサイトの事実の正本を文脈基盤に移す方針を定める.md) の案。まだ決まっていない。いまはすべてのページで、WordPress が正本になっている。
- **担当の記録：** 文脈基盤（業務一覧 [nro-work](https://github.com/nobeyama-radio-observatory/nro-work)）に、そのページの更新の業務が載っているか。個人の名前は書かない。

## 全体で分かったこと

1. **ページの更新の担当は、ほとんど記録がない。** 業務一覧にウェブに関する業務は 3 件しかない。「Web サーバの基盤の運用」（計算機）、「野辺山天文台展」と「電波天文学が学べる大学」の Web の更新（広報）。研究者向けのページ（公募、装置、障害情報、手順）を誰が更新するかは、記録がない。
2. **研究者向けのページの多くは、移行のあと更新されていない。** `/projects/` の下の固定ページ 53 件のうち、移行時（2026-06-23〜07-02）より後に更新されたのは 5 件だけ。プロポーザル募集（11-24）、障害情報（11-13）、45m 望遠鏡（11-12）と、7BEE の新しい 2 件（10-13、10-27）。
3. **英語の同じ本文が、日本語と英語のサイトの二か所にある。** 研究者向けのページの本文は、日本語のサイトでもほとんど英語で書かれている。そのうち 10 件は、英語のサイトにもほぼ同じ本文がある（本文の一致の度合いが 0.99 以上）。プロポーザル募集、料金、装置情報、能率、軍事研究の除外、観測準備、採択、観測実習、立案方法、Time Estimator。片方だけを直すと食い違う。
4. **旧サイトの資料に頼っていて、その大半がこの端末から開けない。** 31 のページ（日本語のサイト 24、英語のサイト 7）が、旧サイト（`www.nro.nao.ac.jp/~nro45mrt/`、`www2.nro.nao.ac.jp/~nro45mrt/` など）のリンクと画像を、合わせて 231 件使っている。`www` の 40 件のうち 39 件は 403。`www2` の 190 件は、SSL の証明書が切れていて HTTPS で開けない。使っているのは、Time Estimator の計算のページ、OTF のパラメータの計算、ヘルプデスクのフォーム、受信機の図、採択の一覧（2005 年から）、公開データ（FITS）、論文の図、NEWSTAR のマニュアル、天候の警報の画像など。所内のネットワークからなら開けるのか、閉じられたのかは記録がない（要確認）。
5. **開けないページが 2 件ある。** 「テストページ」と「トラブルシューティング」は公開の状態で API から読めるが、開くと 404。トラブルシューティングは [users/](../users/README.md) の「一次資料の食い違いと欠け」の 8 と同じ。
6. **中身のない入口のページがある。** 「イベント」「ギャラリー」「調べる」「対象別おすすめコンテンツ」は本文がない。「研究者向け」は本文が 11 字で、研究者向けのページへの入口として働いていない。
7. **古くなった記述がある。** プロポーザル募集（2026-11-24 に更新）に「受信機の詳細は9月中旬に公開する」が残る。障害情報には「準備中」の記述がある。7BEE のページは本文が 28 字で準備中。
8. **一般向けの記事の更新は続いている。** ツアーのお知らせは毎月ある。更新履歴（カテゴリ「ウェブ更新履歴」）は 2 件で、2026-07-26 から止まっている。

## 研究者向け：公募と規程

| ページ | 読み手 | 日英 | 最終更新 | 更新の見込み | 移り先（案） | 担当の記録 | 気づいた点 |
|---|---|---|---|---|---|---|---|
| [プロポーザル募集](https://www.nro.nao.ac.jp/projects/45m/proposals/calls/) | 研究者 | 日英（同じ英語の本文） | 2026-11-24 | 期ごと（年3回程度） | `nro-45m-proposals/seasons/` | 記録なし | 「9月中旬に公開」が残る。占有期間がほかの資料と違う（users/ の 2） |
| [プロポーザル](https://www.nro.nao.ac.jp/projects/45m/proposals/) | 研究者 | 日英（本文は別） | 移行時 | 年1回 | `nro-web` の雛形（入口のページ） | 記録なし | 準備中の記述がある |
| [採択されたプロポーザル](https://www.nro.nao.ac.jp/projects/45m/proposals/accepteds/) | 研究者 | 日英（同じ） | 移行時 | 期ごと | `nro-45m-proposals/seasons/` | 記録なし | 本文は 580 字で、一覧は旧サイトを指す |
| [友達紹介制度](https://www.nro.nao.ac.jp/projects/45m/proposals/refer-a-friend/) | 研究者 | 日英（本文は別） | 移行時 | 年1回 | `nro-45m-proposals/rules/` | 記録なし | |
| [CSV 観測貢献プログラム](https://www.nro.nao.ac.jp/projects/45m/proposals/csv-contributors/) | 研究者 | 日英（本文は別） | 移行時 | 年1回 | `nro-45m-proposals/rules/` | 記録なし | 旧サイトのフォームが 403（users/ の 4） |
| [観測実習](https://www.nro.nao.ac.jp/projects/45m/proposals/hands-on-tutorials/) | 研究者、学生 | 日英（同じ） | 移行時 | 年1回 | `nro-45m-proposals/rules/` | 記録なし | 準備中の記述がある |
| [観測計画の立案方法](https://www.nro.nao.ac.jp/projects/45m/proposals/how2plan/) | 研究者 | 日英（同じ） | 移行時 | 年1回 | `docs/user/`（担当の運用リポジトリ） | 記録なし | 画像が旧サイト |
| [Time Estimator の使い方](https://www.nro.nao.ac.jp/projects/45m/proposals/time-estimator/) | 研究者 | 日英（同じ） | 移行時 | 装置が変わったとき | `nro-user-tools` の `docs/user/` | 記録なし | 計算のページと Status は旧サイトで 403 |
| [料金](https://www.nro.nao.ac.jp/projects/45m/charge-for-the-nobeyama-45-m-telescope-time/) | 研究者 | 日英（同じ） | 移行時 | 年1回 | `nro-45m-proposals/fees.yaml` | 記録なし | `nro-metrics` の料金の系列の出典 |
| [利用要領](https://www.nro.nao.ac.jp/projects/45m/term-of-use/) | 研究者 | 日（英は `/en/term-of-use/` で別の場所） | 移行時 | 改正のとき | `nro-45m-proposals/rules/`（公開版。決裁の文書が正本の可能性、未決） | 記録なし | 日英で URL の階層が違う |
| [免責同意](https://www.nro.nao.ac.jp/projects/45m/liability-waiver/) | 研究者 | 日のみ（本文は英語） | 移行時 | 改正のとき | `nro-45m-proposals/rules/` | 記録なし | |
| [軍事研究の除外](https://www.nro.nao.ac.jp/projects/45m/millitary_research/) | 研究者 | 日英（同じ） | 移行時 | 改正のとき | `nro-45m-proposals/rules/` | 記録なし | URL の綴りが military でない |
| [開発プログラム](https://www.nro.nao.ac.jp/projects/developments/) | 研究者、開発者 | 日英（一部が同じ） | 移行時 | 年1回 | `nro-45m-proposals/rules/` | 記録なし | 準備中の記述がある |

## 研究者向け：装置の状態と性能

| ページ | 読み手 | 日英 | 最終更新 | 更新の見込み | 移り先（案） | 担当の記録 | 気づいた点 |
|---|---|---|---|---|---|---|---|
| [45m 望遠鏡](https://www.nro.nao.ac.jp/projects/45m/) | 両方 | 日英（本文は別） | 2026-11-12 | 年数回 | `nro-web` の雛形（入口） | 記録なし | |
| [装置情報（Status Report）](https://www.nro.nao.ac.jp/projects/45m/datasheets/) | 研究者 | 日英（同じ） | 移行時 | 期ごと、状態が変わったとき | 台帳の `status`、`offered`、`performance` | 記録なし | 台帳の `sources` の出典。HINOTORI-TZ と 7BEE のリンクがない（users/ の 6）。能率の図（2021 年）とモニターのページが旧サイト |
| [NRO45m 障害情報](https://www.nro.nao.ac.jp/projects/45m/projects-45m-trouble/) | 研究者 | 日英（本文は日本語と英語で別） | 2026-11-13 | 障害のつど | 各運用リポジトリの `troubles.yaml` | 記録なし | Trouble ID 2026-1〜7 は日英で一致。`trouble-count` の出典 |
| [アンテナ](https://www.nro.nao.ac.jp/projects/45m/datasheets/antenna/) | 研究者 | 日英（ほぼ同じ） | 移行時 | 年1回 | `nro-45m-antenna` の台帳の `performance` | 記録なし | |
| [能率（2025-2026）](https://www.nro.nao.ac.jp/projects/45m/datasheets/antenna/efficiency/) | 研究者 | 日英（同じ） | 移行時 | 年1回（シーズンごと） | `nro-45m-antenna` の台帳の `performance` | 記録なし | 題名にシーズンが入り、毎年ページを足す形 |
| [H22](https://www.nro.nao.ac.jp/projects/h22/)、[H40](https://www.nro.nao.ac.jp/projects/h40/)、[Z45](https://www.nro.nao.ac.jp/projects/z45/)、[FOREST](https://www.nro.nao.ac.jp/projects/forest/) | 研究者 | 日のみ（本文は英語） | 移行時 | 年1回 | `nro-45m-receivers` の台帳の `performance`、`modes` | 記録なし | H22、H40、Z45 は本文が 300 字に満たない。図は旧サイトの画像。FOREST のフォームが 403 |
| [H22 と H40 の同時観測](https://www.nro.nao.ac.jp/projects/h22-h40-simultaneously/)、[H22 と Z45 の同時観測](https://www.nro.nao.ac.jp/projects/h22-z45-simultaneously/) | 研究者 | 日のみ（英語） | 移行時 | 年1回 | 台帳の `simultaneous_with` | 記録なし | 本文が 150 字に満たない |
| [SAM45](https://www.nro.nao.ac.jp/projects/sam45/) | 研究者 | 日のみ（英語） | 移行時 | 年1回、アレイが壊れたとき | `nro-45m-spectrometer` の台帳の `performance`、`known_issues` | 記録なし | 使えないアレイは公募のページに書かれている |
| [Continuum BE](https://www.nro.nao.ac.jp/projects/continuum-be/) | 研究者 | 日のみ（英語） | 移行時 | 年1回 | `nro-45m-continuum` の台帳 | 記録なし | |
| [7BEE](https://www.nro.nao.ac.jp/projects/7bee/) | 研究者 | 日のみ | 移行時 | 立ち上げのあいだは随時 | `nro-45m-receivers` の台帳 | 記録なし | 本文 28 字、準備中 |
| [7BEE の立ち上げ測定：能率編](https://www.nro.nao.ac.jp/projects/7bee/7beecsv-effic/) | 研究者 | 日のみ（日英混在） | 2026-10-13 | 測定のつど | `nro-45m-receivers` の `docs/user/` | 記録なし | |

## 研究者向け：観測の準備と観測

| ページ | 読み手 | 日英 | 最終更新 | 更新の見込み | 移り先（案） | 担当の記録 | 気づいた点 |
|---|---|---|---|---|---|---|---|
| [観測準備](https://www.nro.nao.ac.jp/projects/45m/observations/) | 研究者 | 日英（同じ） | 移行時 | 年1回 | `nro-45m-control` の `docs/user/`、窓口はハブの `users/` | 記録なし | 計算機チームの宛先がない（users/ の 1） |
| [望遠鏡運用のルール](https://www.nro.nao.ac.jp/projects/45m/observations/regulations/) | 研究者 | 日のみ（英語） | 移行時 | 改正のとき | `nro-45m-proposals/rules/` | 記録なし | 警報の画像と天候のログが旧サイト |
| [遠隔観測のビューア](https://www.nro.nao.ac.jp/projects/45m/observations/windows/) | 研究者 | 日のみ（英語） | 移行時 | 画面が変わったとき | `nro-45m-control` の `docs/user/` | 記録なし | 編集用のメモが残る。旧サイトへのリンク 3 件 |
| [受信機チューニング](https://www.nro.nao.ac.jp/projects/45m/observations/tunings/) | 研究者 | 日のみ（英語） | 移行時 | 受信機が変わったとき | `nro-45m-receivers` の `docs/user/` | 記録なし | 古い（users/ の 3）。編集用のメモが残る |
| [強度較正](https://www.nro.nao.ac.jp/projects/45m/observations/calibrations/) | 研究者 | 日のみ（英語） | 移行時 | 年1回 | `nro-45m-receivers` の `docs/user/` | 記録なし | 資料（PDF）が旧サイト |
| [観測ログ](https://www.nro.nao.ac.jp/projects/45m/observations/logs/) | 研究者 | 日のみ（英語） | 移行時 | まれ | `nro-data` の `docs/user/` | 記録なし | 編集用のメモが残る |
| [便利ツール](https://www.nro.nao.ac.jp/projects/45m/observations/manuals-2/) | 研究者 | 日のみ（英語） | 2026-06-24 | まれ | `nro-user-tools` の `docs/user/` | 記録なし | 編集用のメモが残る。URL が中身と合わない（manuals-2） |
| [nobs](https://www.nro.nao.ac.jp/projects/45m/observations/nobs/) と各タブの 5 ページ | 研究者 | 日のみ（英語） | 移行時 | ソフトが変わったとき | `nro-user-tools` の `docs/user/` | 記録なし | 編集用のメモが残る |
| [OTF マニュアル](https://www.nro.nao.ac.jp/projects/45m/observations/otf-manuals/) | 研究者 | 日のみ（英語） | 移行時 | まれ | `nro-user-tools` の `docs/user/` | 記録なし | パラメータの計算のページが旧サイトで 403 |
| トラブルシューティング（`/projects/45m/observations/トラブルシューティング/`） | 研究者 | 日のみ（英語） | 移行時 | 障害の型が増えたとき | 各運用リポジトリの `docs/user/` | 記録なし | 404（users/ の 8）。編集用のメモが残る |
| [7BEE による観測指示書の作り方](https://www.nro.nao.ac.jp/projects/7bee/7bee-obsfile/) | 研究者 | 日のみ | 2026-10-27 | 立ち上げのあいだは随時 | `nro-45m-receivers` の `docs/user/` | 記録なし | 参照先にリンクがない（users/ の 6） |

## 研究者向け：データと成果

| ページ | 読み手 | 日英 | 最終更新 | 更新の見込み | 移り先（案） | 担当の記録 | 気づいた点 |
|---|---|---|---|---|---|---|---|
| [観測データ](https://www.nro.nao.ac.jp/projects/45m/data/) | 研究者 | 日のみ | 移行時 | 年1回 | `nro-data` の `docs/user/` | 記録なし | 占有期間がほかの資料と違う（users/ の 2） |
| [PSW データリダクション](https://www.nro.nao.ac.jp/projects/45m/data/psw/) | 研究者 | 日のみ（英語） | 移行時 | まれ | `nro-user-tools` の `docs/user/` | 記録なし | 旧サイトへのリンク 6 件。編集用のメモが残る |
| [OTF データリダクション](https://www.nro.nao.ac.jp/projects/45m/data/otf/) | 研究者 | 日のみ（日英混在） | 移行時 | ソフトが変わったとき | `nro-user-tools` の `docs/user/` | 記録なし | 編集用のメモが残る |
| [Data releases](https://www.nro.nao.ac.jp/projects/45m/data/releases/)、[レガシープロジェクト](https://www.nro.nao.ac.jp/projects/45m/data/legacies/) | 研究者 | 日のみ（英語） | 移行時 | 公開のつど | `nro-data` | 記録なし | データ（FITS）が旧サイト |
| [出版物](https://www.nro.nao.ac.jp/projects/45m/publications/)、[出版論文](https://www.nro.nao.ac.jp/projects/45m/publications/papers/)、[学位論文](https://www.nro.nao.ac.jp/projects/45m/publications/theses/) | 研究者 | 日のみ（英語） | 移行時 | 年1回以上 | `nro-metrics` の論文の一覧 | 記録なし | 移行のあと論文が足されていない。`nro-metrics` の数値の出典 |

## 一般向け

| ページ | 読み手 | 日英 | 最終更新 | 更新の見込み | 移り先（案） | 担当の記録 | 気づいた点 |
|---|---|---|---|---|---|---|---|
| [トップページ](https://www.nro.nao.ac.jp/) | 両方 | 日英（別） | 2026-11-18（英：移行時） | 随時 | `nro-web` | 記録なし | 研究者向けの入口は画像のリンク一つ。英語のトップは準備中の記述がある |
| [見学](https://www.nro.nao.ac.jp/visit/)、[撮影について](https://www.nro.nao.ac.jp/visit/photographing/) | 一般 | 日英（本文は別） | 2026-10-30（撮影：移行時） | 季節ごと | `nro-web/content/` | 記録なし | ツアーは外部の事業者のサイトへリンク |
| [寄付のお願い](https://www.nro.nao.ac.jp/kifu/)、[観測アイデア実現基金](https://www.nro.nao.ac.jp/kifu-idea/) | 一般 | 日のみ | 2026-12-11、2026-07-29 | 年1回、募集のとき | `nro-web/content/`（申し込みは外部のサービス） | 記録なし | |
| [フェンス広告募集](https://www.nro.nao.ac.jp/ad/) | 一般、企業 | 日のみ | 2026-11-18 | 募集のとき | `nro-web/content/` | 記録なし | |
| [イベント](https://www.nro.nao.ac.jp/event/) | 一般 | 日のみ | 移行時 | — | `nro-web` の雛形 | 記録なし | 本文なし |
| [特別公開日](https://www.nro.nao.ac.jp/event/openday/) と年度ごとの 5 ページ | 一般 | 日のみ | 2026-08-28 まで | 年1回 | `nro-web/content/` | 運営は「#広報/特別公開」。Web の更新は記録なし | 年度ごとにページを足す形 |
| [野辺山天文台展](https://www.nro.nao.ac.jp/event/nobeyama-exhibition/) | 一般 | 日のみ | 2026-09-04 | 2〜3か月に1件 | `nro-web/content/` | 「#広報/天文台展」（Web の開催一覧の更新を含む） | 準備中の記述がある |
| [電波天文が学べる大学](https://www.nro.nao.ac.jp/event/study-radio-astronomy/)、[ポスター提供のお願い](https://www.nro.nao.ac.jp/event/study-radio-astronomy/call-for-posters/) | 学生 | 日のみ | 2026-07-13 | 年数回 | `nro-web/content/` | 「#広報/電波天文学が学べる大学」（Web 公開を含む） | 入口の本文が 25 字 |
| [ギャラリー](https://www.nro.nao.ac.jp/gallery/)、[動画・配信](https://www.nro.nao.ac.jp/gallery/videos/) | 一般 | 日のみ | 2026-07-26 | 随時 | `nro-web/media/`（写真ごとの利用許諾） | 記録なし | ギャラリーは本文なし |
| [調べる](https://www.nro.nao.ac.jp/learn/)、[歴代所長](https://www.nro.nao.ac.jp/learn/directors/) | 一般 | 日のみ | 2026-10-01 | 所長の交代のとき | `nro-web/content/`（年表はハブの `history/`） | 記録なし | 「調べる」は本文なし |
| [対象別おすすめ](https://www.nro.nao.ac.jp/recommend/)、[研究者向け](https://www.nro.nao.ac.jp/recommend/researcher/) | 両方 | 日のみ | 移行時 | — | `nro-web` の雛形 | 記録なし | 本文なし、または 11 字 |
| [プロジェクト](https://www.nro.nao.ac.jp/projects/) | 両方 | 日英 | 移行時 | — | `nro-web` の雛形 | 記録なし | |
| [サイトマップ](https://www.nro.nao.ac.jp/sitemap/) | 両方 | 日英（別） | 移行時 | ページが増えたとき | 自動で作る | 記録なし | |
| [個人情報の取り扱い](https://www.nro.nao.ac.jp/privacy-policy/) | 両方 | 日英（別） | 移行時（英：2026-11-04） | 改正のとき | `nro-web/content/`（国立天文台の規程に従う） | 記録なし | |
| テストページ（`/テストページ/`） | — | 日のみ | 2026-11-03 | — | 消す | 記録なし | 公開の状態で、開くと 404 |

## 投稿（お知らせ、ニュース、プレスリリース）

カテゴリごとにまとめた。投稿は日付のある記事で、正本を移しても `nro-web/content/` に記事として書く（[0015](../decisions/0015-ウェブサイトの事実の正本を文脈基盤に移す方針を定める.md) の案）。

| カテゴリ | 件数 | 期間（投稿日） | 頻度（実績） | 読み手 | 担当の記録 | 気づいた点 |
|---|---|---|---|---|---|---|
| ツアーのお知らせ（昼、夜） | 12 | 2026-06〜12 | 毎月 | 一般 | 記録なし | 予約は外部の事業者のサイト |
| プレスリリース | 16 | 2022-03〜2026-10 | 年に数件 | 両方 | 記録なし | 2025 年の分がない。英語は 2 件だけ |
| ニュース | 11 | 2022-02〜2026-10 | 不定期 | 一般 | 記録なし | 2022〜2024 年の記事は移行のときに移した分とみられる（推測） |
| 観測アイデア実現基金 | 5 | 2026-06 | 年1回 | 一般 | 記録なし | |
| 研究会、研究者向け、観測所のイベント | 3 | 2026-07〜10 | 不定期 | 研究者、一般 | 記録なし | |
| ウェブ更新履歴 | 2 | 2026-07-26 | 止まっている | 両方 | 記録なし | 新しいページ（7BEE など）が載っていない |
| お知らせ、未分類 | 2 | 2026-06、2026-11 | — | 一般 | 記録なし | 「冬季のツアー休止」に未分類のカテゴリが付いている |

## 移り先ごとのまとめ（案）

| 移り先（案） | ページの数 | 主なページ |
|---|---|---|
| 台帳（`status`、`offered`、`performance`、`known_issues`、`troubles.yaml`） | 13 | 装置情報、障害情報、アンテナ、能率、受信機と分光計の各ページ |
| `nro-45m-proposals`（新設） | 11 | 募集、採択、料金、規程、運用のルール、無料の枠 |
| 運用リポジトリと `nro-user-tools`、`nro-data` の `docs/user/` | 23 | 観測準備、nobs、マニュアル、リダクション、較正、データ |
| `nro-metrics` | 3 | 出版物、論文、学位論文 |
| `nro-web`（新設） | 27 と投稿 | 見学、寄付、イベント、ギャラリー、入口のページ |

数は日本語のサイトの固定ページで数えた（テストページを除く 77 件）。英語のサイトの 24 件は、日本語のサイトの同じページと同じ移り先になる。
