# 引き継ぎ（tsuriai_legal）

次のセッション（別の機械・別の AI も）が、ここだけ読めば続けられるように書く。作業の区切りごとに書き直し、古い記述は消す（履歴は git にある）。

## 今の様子

<!-- 業務ボタンのホームがこの 5 行を読む。形を変えない。段階は 企画・開発中・テスト・審査中・公開中・止めている のどれか。誰待ちは T・AI・なし のどれか -->
- 段階: 公開中
- 誰待ち: T
- 今: つりあいモビールのサポート・プライバシーポリシー・app-ads.txt を GitHub Pages に出した。独自ドメイン tsuriai.ailattice.jp は、Cloudflare の CNAME を T が足すまで開かない
- 次: T が Cloudflare の ailattice.jp に CNAME `tsuriai` → `ailattice.github.io`（DNS のみ）を足す → 開けたら HTTPS を有効にする。ゲームの名前が決まったら（つりあいモビールは仮）、2 つのページの名前を替える
- 更新: 2026-12-07

## 今どこか

- 2026-12-07 に作った（T「公開してよい」＝サポートとプライバシーのページを、お題ソリティアと同じ形で公開してよいですか？、への答え）。形は `odai_legal`（お題ソリティア）・`hodoki_legal`（いとパズル）と同じ: 公開リポジトリ `ailattice/tsuriai_legal` を GitHub Pages（`main` の一番上）で出し、Cloudflare の ailattice.jp に CNAME `tsuriai` → `ailattice.github.io`（DNS のみ）を 1 行置く
- 中身の元は、ゲームのリポジトリ `tsuriai_mobile` の `docs/store/privacy.md`（下書き）と `docs/store/forms.md`。アプリが集める物（AdMob と Unity In-App Purchasing）が変わったら、両方を直す
- アプリの中の URL は `tsuriai_mobile` の `BuildConfig.PrivacyPolicyUrl`・`SupportUrl`
- ゲームの名前「つりあいモビール」は仮（`tsuriai_mobile` の `docs/QUESTIONS.md` の 4）
