# まるっと予算ナビ＠福岡市（非公式）

福岡市の令和8年度一般会計当初予算（1兆1,318.1億円）が、どこから入り何に使われるかを図で見られる静的サイトです。近隣5市・ほかの政令指定都市5市・福岡県内29市との決算比較、市民税の計算、基金と財政指標の推移も見られます。

> [!NOTE]
> 福岡市の公式サイトではありません。原著作者や特定政党の公認プロジェクトでもありません。数字は当初予算（年度はじめの計画）で、年度途中の補正予算や決算とは異なります。

運営：バクモン

## 出典

- 福岡市「[令和8年度当初予算案](https://www.city.fukuoka.lg.jp/zaisei/zaisei/shisei/8Ntoushoyosanan_2.html)」の「一般会計及び特別会計予算案説明書（その一）」
- 福岡市「[福岡市推計人口](https://www.city.fukuoka.lg.jp/soki/tokeichosa/shisei/toukei/jinkou/jinnkousokuhou.html)」（令和8年12月1日現在：1,672,340人）
- 福岡市「[個人市民税 所得割の税率、税額控除額](https://www.city.fukuoka.lg.jp/zaisei/zeisei/life/kojinshiminkenminzei/004.html)」「[森林環境税と均等割](https://www.city.fukuoka.lg.jp/zaisei/zeisei/life/kojinshiminkenminzei/R6sinnrinn.html)」
- 総務省「[市町村別決算状況調](https://www.soumu.go.jp/iken/kessan_jokyo_2.html)」「[類似団体別市町村財政指数表](https://www.soumu.go.jp/iken/ruiji/ruijiR06.html)」「[住民基本台帳に基づく人口、人口動態及び世帯数](https://www.soumu.go.jp/menu_news/s-news/01gyosei02_02000389.html)」

## 数字の作り方

予算案説明書の PDF から「目」ごとの本年度額・前年度額・財源内訳を取り出し、項・款・総額の合計が本年度・前年度とも一致することを確かめています。財源4区分（国県支出金・市債・その他・一般財源）も、歳入側と歳出側で一致しています。

## データの更新

```bash
python3 tools/import_local_gov.py <予算ビュー形式の当初予算 JSON>   # 歳入・歳出・目の一覧
python3 tools/build_compare.py                                      # 決算の比較（要 openpyxl）
python3 tools/build_choki.py                                        # 財政指標の推移
python3 tools/build_site.py
python3 tools/check.py
python3 tools/check.py --release
```

手元で見るときは `python3 -m http.server 8000` を実行し、http://localhost:8000 を開きます。

## ライセンス・クレジット

- [local-budget-navi](https://github.com/bakumon-mirai/local-budget-navi) をもとにしています。これは [thunder-19900512/komoro-budget](https://github.com/thunder-19900512/komoro-budget)（Copyright (c) 2026 Yuji Yamada・MIT License）を汎用化したテンプレートです。
- コードのライセンスは [LICENSE](LICENSE) と [NOTICE](NOTICE) を参照してください。`data/` は福岡市・総務省の公開資料から作成したもので、MIT License の対象外です。
