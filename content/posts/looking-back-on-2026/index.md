---
title: "2026年を振り返る"
tags:
  - "振り返り"
  - "OSS"
  - "blog"

description: ""
date: 2026-12-29T20:17:22+09:00
author: "kyu08"
authorTwitter: "kyu08_"
draft: false
showFullContent: false
readingTime: true
hideComments: false
color: ""
cover: "cover.png"
---

年の瀬なので今年の振り返りを書く。

## OSS
### PR
2026/12/26時点でマージされたPRの数は以下の通り。

| | 2023年 | 2024年 | 2025年 | 2026年 |
| --- | --- | --- | --- | --- |
| [flexphere/fude.nvim](https://github.com/flexphere/fude.nvim)と[flexphere/gaze](https://github.com/flexphere/gaze)へのPR※ | - | - | - | [130件](https://github.com/pulls?q=is%3Apr+archived%3Afalse+is%3Amerged+author%3Akyu08+is%3Apublic+user%3Aflexphere+created%3A2026-01-01..2026-12-31) |
| それ以外のOSSへのPR | 20件 | 43件 | 49件 | [27件](https://github.com/pulls?q=is%3Apr+archived%3Afalse+is%3Amerged+author%3Akyu08+is%3Apublic+-user%3Akyu08+-repo%3Aflexphere%2Ffude.nvim+-repo%3Aflexphere%2Fgaze+created%3A2026-01-01..2026-12-31) |
| 合計[^merged-in-2026] | 20件 | 43件 | 49件 | [157件](https://github.com/pulls?q=is%3Apr+archived%3Afalse+is%3Amerged+author%3Akyu08+is%3Apublic+-user%3Akyu08+created%3A2026-01-01..2026-12-31) |

※[flexphere/fude.nvim](https://github.com/flexphere/fude.nvim)(Neovim plugin)と[flexphere/gaze](https://github.com/flexphere/gaze)(Go製の画像viewer CLI)は、[flexphere](https://github.com/flexphere)さんをはじめとする数名の同僚と一緒に開発している。push権限をいただいて継続的に(かつ比較的自由に🙏)開発させていただいており、外部のOSSにPRを送るのとは関わり方が若干違うので分けて集計した。

7月にKubeConに参加し、Kubernetesへの貢献に興味を持っていくつかPRを送った結果、6つのPRをマージしてもらうことができた。直近は忙しくて全然できていないがまた時間を見つけて貢献していきたい。

また、今年は仕事や読書に時間を使うことが多かったので例年に比べて外部のOSSへの貢献は少なめだった。(AIによってOSSとの関わり方が変わったのも理由の一つかもしれない。[^ai-oss])

内訳は以下。

#### 機能追加
- [nabekou29/pair-lens.nvim - feat: add Protocol Buffers support](https://github.com/nabekou29/pair-lens.nvim/pull/3)
- [YuitoSato/gocapsule - Treat `New()` functions as constructors](https://github.com/YuitoSato/gocapsule/pull/8)
- [k1LoW/mo - feat(frontend): show active file name in header](https://github.com/k1LoW/mo/pull/224)
- [k1LoW/mo - feat: make `<code>` element brighter in dark mode](https://github.com/k1LoW/mo/pull/182)
- [k1LoW/mo - feat: fix the position of file menu](https://github.com/k1LoW/mo/pull/176)
- [lugen4ro/tmux-claude-picker - feat: respect `CLAUDE_CONFIG_DIR` env var when get the claude dir](https://github.com/lugen4ro/tmux-claude-picker/pull/1)

#### ドキュメント関連
- [kubernetes/website - \[ja\] Fix broken url which shows example of `translator` field in content/ja/docs/contribute/localization.md](https://github.com/kubernetes/website/pull/56875)
- [kubernetes/website - Fix readability of deprecation warning banner of archived docs site (v1.32)](https://github.com/kubernetes/website/pull/56839)
- [kubernetes/website - Fix readability of deprecation warning banner of archived docs site (v1.33)](https://github.com/kubernetes/website/pull/56838)
- [kubernetes/website - Fix readability of deprecation warning banner of archived docs site (v1.34)](https://github.com/kubernetes/website/pull/56837)
- [kubernetes/website - Fix readability of deprecation warning banner of archived docs site (v1.35)](https://github.com/kubernetes/website/pull/56836)
- [cloudspannerecosystem/wrench - Add missing description for `instance` sub command](https://github.com/cloudspannerecosystem/wrench/pull/159)
- [yuki-yano/tmux-fuzzy-motion - Add how to fix 127 error to README](https://github.com/yuki-yano/tmux-fuzzy-motion/pull/1)
- [mdn/translated-content - fix: タイポを修正(`ウェhブページ` -> `ウェブページ`)](https://github.com/mdn/translated-content/pull/33424)

#### バグ修正
- [k1LoW/mo - fix(frontend): increase z-index of `GroupDropdown` not to be concealed by active file label](https://github.com/k1LoW/mo/pull/239)

#### 翻訳
- [kubernetes/website - \[ja\] Translate content/en/docs/reference/glossary/condition.md into Japanese](https://github.com/kubernetes/website/pull/56876)

#### 自作ツールのbrew release関連
- [Homebrew/homebrew-core - fzf-make: enable autobump](https://github.com/Homebrew/homebrew-core/pull/325528)
    - もともとはfzf-makeのCDからhomebrew-coreに直接PRを送ることで最速でbrew側にリリースが反映されるようにしていた。
    - そのためにPATを発行する必要があったが、セキュリティリスクを少しでも減らすためにCDからPRを送るのはやめ、homebrew-core側のautobumpの仕組みに乗らせてもらうことにした。
- [Homebrew/homebrew-core - fzf-make 0.76.0](https://github.com/Homebrew/homebrew-core/pull/320355)
- [Homebrew/homebrew-core - fzf-make 0.75.0](https://github.com/Homebrew/homebrew-core/pull/312820)
- [Homebrew/homebrew-core - fzf-make 0.74.0](https://github.com/Homebrew/homebrew-core/pull/312586)
- [Homebrew/homebrew-core - fzf-make 0.73.0](https://github.com/Homebrew/homebrew-core/pull/295326)
- [Homebrew/homebrew-core - fzf-make 0.72.0](https://github.com/Homebrew/homebrew-core/pull/295121)
- [Homebrew/homebrew-core - fzf-make 0.70.0](https://github.com/Homebrew/homebrew-core/pull/294344)
- [Homebrew/homebrew-core - fzf-make 0.69.0](https://github.com/Homebrew/homebrew-core/pull/283234)
- [Homebrew/homebrew-core - fzf-make 0.68.0](https://github.com/Homebrew/homebrew-core/pull/276132)
- [Homebrew/homebrew-core - fzf-make: update description](https://github.com/Homebrew/homebrew-core/pull/264524)
- [Homebrew/homebrew-core - fzf-make 0.67.0](https://github.com/Homebrew/homebrew-core/pull/263992)

### 寄付
去年に引き続き、[Neovim](https://github.com/sponsors/neovim)と[ratatui](https://github.com/sponsors/ratatui)に5$/monthずつ寄付し続けている。

https://blog.kyu08.com/posts/renew-oss-sponsoring/

## 個人開発
### fzf-make
引き続き、タスクランナー側で定義したコマンドをfuzzy finder形式で選択できるCLIツールを趣味でRustで開発している。(make, npm, pnpm, yarn, just, taskに対応)

![fzf-make-demo.gif](fzf-make-demo.gif)

https://github.com/kyu08/fzf-make

#### スター数
2026/12/26時点で312スターになった。去年の記事を書いた時点(2025/12/23)では245スターだったので、1年で70くらい増えた模様。

#### 今年の変更点
| | 2025年 | 2026年 |
| --- | --- | --- |
| マージされたPR | 99件 | [53件](https://github.com/pulls?q=is%3Apr+archived%3Afalse+is%3Apublic+repo%3Akyu08%2Ffzf-make+created%3A2026-01-01..2026-12-31+is%3Amerged) |
| 筆者が作成したPR | 74件 | [42件](https://github.com/pulls?q=is%3Apr+archived%3Afalse+author%3Akyu08+is%3Apublic+repo%3Akyu08%2Ffzf-make+created%3A2026-01-01..2026-12-31+is%3Amerged+) |
| リリース | 12バージョン | 10バージョン(v0.67.0〜v0.76.0) |
| 貢献者(bot含む) | 5人 | 5人 |

主な変更は以下。

- npmをサポート
- Linux向けにビルド済みバイナリを配布するようにした
- 特定のケースでMakefileのpreviewが異常に重くなる問題の修正

去年よりはゆっくり目のペースで活動していた。やる気がでたらVRTとかも入れたい。

また、今年の5月ごろに外部からのPR受付をやめることにした。

https://github.com/kyu08/fzf-make/pull/598

幸いなことにこれまでfzf-makeに悪意のあるPRが送られてきたことはないが、AIでそうしたPRを作るハードルが下がったことで「このPRの変更はマージしても利用者に危害が及ばないか？」という観点でレビューする時間が増え、趣味開発の延長でやっていたプロジェクトの負担が増えてしまった。

そういった精査に時間と労力を割くことは本望ではないので寂しい気持ちはありつつ、外部からのPR受付を停止した。

`CONTRIBUTING.md`にも書いた通り、issueやdiscussionでの機能提案や議論、バグ報告は引き続き大歓迎しています。

### seatmate
`/seatmate メール送信機能の処理の流れを教えて`のように質問をするとこんな感じでNeovimを操作したり、画面に注釈を出したりして解説してくれるClaude Skillを作った。

{{<video src="seatmate-demo.mp4">}}

https://github.com/kyu08/seatmate/

(Geminiに作ってもらったアイキャッチが地味に気に入っている。)

## ブログ
| | 2023年 | 2024年 | 2025年 | 2026年 |
| --- | --- | --- | --- | --- |
| 書いた記事数 | 18 | 16 | 14 | 10 |

今年このブログに書いた記事の数は10件だった。例年に比べると少なめだった。

### 書いた記事

https://blog.kyu08.com/posts/cqrs-documents-by-greg-young/

ドメイン層をシンプルに保つ方法としてCQRSに興味があったので、原典に近そうなドキュメントを読んだ。

CQRSの理解が深まったのと部ドメインイベントの取り扱い方も書かれていて勉強になった。(たまたま業務の役にも立った。)

CQRSにしろESにしろ、結局一定のオーバーヘッドがある手法ではあるのと、チームの規模や体制といった組織の状況によっても効果が変わりそうなので、そのあたりも考慮して検討できるとよさそう。

https://blog.kyu08.com/posts/kaizodo-wo-ageru/

社のスタッフエンジニアの方に紹介いただいて読んだ。

「解像度の高さ」を複数の軸で説明していたのが印象に残っている。起業家向けの記述が多いが、いちソフトウェアエンジニアとしても非常に参考になった。

https://blog.kyu08.com/posts/development-environment-2026/

年始に流行っていた開発環境紹介に乗っかって、Neovimやtmuxなど普段使っているツールをまとめた。

https://blog.kyu08.com/posts/go-con-mini-in-sendai-2026/

2月に仙台で参加してきた。ソロ参加だったが、セッションの合間や懇親会で熱量の高い人とたくさん話せて良かった。

https://blog.kyu08.com/posts/how-networks-work/

ブラウザにURLを入力してからページが表示されるまでを順に追う本。CS学習の一環として読んだ。CとGoで簡単なHTTP Clientも書いてみた。

https://blog.kyu08.com/posts/k_and_r/

OSTEP(Operating Systems: Three Easy Pieces)に取り組む準備として、いわゆるK&Rを読んでC言語の基礎を復習した。2027年はOSTEPを完走したい。

https://blog.kyu08.com/posts/git-worktree-remove/

lazygitとgitのソースコードを読んで挙動を追った。git本体のコードは意外と読みやすかった。

https://blog.kyu08.com/posts/lazygit-configurable-side-panels/

Lazygitの新機能と自分の設定例を紹介した。

https://blog.kyu08.com/posts/time-management-for-system-administrators/

タスクごとに完了予定時刻を決めるやり方が一番の発見だった。書籍に書かれていた方法をnvim-orgmodeを使って自分のワークフローに落とし込んでいる例を紹介した。

https://blog.kyu08.com/posts/kubecon-2026/

開催に気付いたのが2日目の夜だったので最終日だけ参加した。

熱量の高い国際カンファレンスの雰囲気を味わえたのに加えて、新しい貢献者を歓迎するコミュニティの雰囲気も特徴的だった。

日本人の貢献者二人のKubernetesドキュメント翻訳への貢献の経験を伝えるセッションに影響されて、KubernetesのドキュメントにいくつかPRを送った。

(Go Conference 2026の参加記も公開せねば...。)

### ブログの変更
今年はブログに以下の変更を加えた。

- [スライドの埋め込みに対応した](https://github.com/kyu08/blog/pull/307)(Google Slides、Speaker Deck、Docswell)
- [トップページの記事一覧を年ごとに区切った](https://github.com/kyu08/blog/pull/304)
- [画像にキャプションを表示できるようにした](https://github.com/kyu08/blog/pull/333)
- [タグ一覧ページを追加した](https://github.com/kyu08/blog/pull/336)

そろそろブログのデザイン全体を一新したい気持ちがあるので時間を見つけてどこかでやるかもしれない。

## 作業環境
作業環境がGhostty + tmuxから[herdr app](https://herdr.dev)に変わった。(Neovimはコードビュワー & 差分レビューツールとして使っている)

herdr appのmodでClaude CodeのチャットUIやnvim-orgmodeのリッチなUIなどを自作し、やはり表現力の高いUIはいいなぁ〜の気持ちになった。

Paseoも試したが、結局自分のカスタマイズの仕方だとherdr appの方がうまく動くことが多かったので、

- macで作業するときはherdr app
- iOSから作業するときはPaseo

という使い分けになった。(PaseoはpluginをiOSにも反映できたり、チャットUIがリッチだったりするのでiOSから作業するときは便利なため)

## 読書など
読んだ:
- [CQRS Documents by Greg Young](https://cqrs.wordpress.com/wp-content/uploads/2010/11/cqrs_documents.pdf)
- [解像度を上げる](https://eijipress.co.jp/products/2318)
- [ネットワークはなぜつながるのか](https://bookplus.nikkei.com/atcl/catalog/07/P83110/)
- [プログラミング言語C 第2版](https://www.kyoritsu-pub.co.jp/book/b10011596.html)
- [エンジニアのための時間管理術](https://www.oreilly.co.jp/books/9784873113074/)
- [［試して理解］Linuxのしくみ―実験と図解で学ぶOS、仮想マシン、コンテナの基礎知識](https://gihyo.jp/book/2022/978-4-297-13148-7)
- [Kubernetes in Action, Second Edition](https://www.manning.com/books/kubernetes-in-action-second-edition)
- [ドメイン駆動トランスフォーメーション](https://www.oreilly.co.jp/books/9784814401727/)

読んでいる:
- [Operating Systems: Three Easy Pieces](https://pages.cs.wisc.edu/~remzi/OSTEP/)
- [考える技術・書く技術 問題解決力を伸ばすピラミッド原則](https://www.diamond.co.jp/book/9784478490273.html)
- [エンジニアのための英語](https://gihyo.jp/book/2026/978-4-297-15503-2)

積んでいる:
- [並行プログラミング入門―Rust、C、アセンブリによる実装からのアプローチ](https://www.oreilly.co.jp/books/9784873119595/)
- [データ指向アプリケーションデザイン 第2版](https://www.oreilly.co.jp/books/9784814401802/)
- [The Art of Doing Science and Engineering: Learning to Learn](https://stripe.press/book/the-art-of-doing-science-and-engineering)
- [イベント駆動マイクロサービス 第2版](https://www.oreilly.co.jp/books/9784814401826/)
- [実践入門 Kubernetesカスタムコントローラーへの道 (技術の泉シリーズ（NextPublishing）)](https://nextpublishing.jp/book/11389.html)

## 勉強会
- Go Conference mini in Sendai 2026
- KubeCon + CloudNativeCon Japan 2026
- Go Conference 2026

に参加した。

https://blog.kyu08.com/posts/go-con-mini-in-sendai-2026/

https://blog.kyu08.com/posts/kubecon-2026/

## 生活
### 運動
2026年後半は仕事が忙しくなりあまりジムにいけなくなった代わりに軽めの自重トレと長めの散歩を習慣化できた。(だいたい12,000歩/日くらい)

筋力、体力があると行動できる量が増えるのを実感したので来年も引き続き運動習慣はキープしていきたい。

## 仕事
2月からプロダクトのテックリード(バックエンド)を任せていただいている。

これまでよりもアプリケーションのアーキテクチャ(とビジネスとロードマップ)に向き合う時間が長く、濃い1年だった。

至らない点も多かったが、周りの方々に支えていただいたおかげで多くのことを学べた。この経験を来年に活かしたい。(引き続き楽しくやっています)

## 2026年の抱負の振り返り
[去年の振り返り記事](https://blog.kyu08.com/posts/looking-back-on-2025/#2026%E5%B9%B4%E3%81%AE%E6%8A%B1%E8%B2%A0)にはこう書いていた。

> - 事業成長により貢献する
> - GoとComputer Scienceの理解を深める

### Goの理解を深める
> 来年はGoの勉強会にも参加してみようと思う。

達成した。2月に[Go Conference mini in Sendai 2026](https://blog.kyu08.com/posts/go-con-mini-in-sendai-2026/)に参加し、その後Go Conference 2026にも参加した。

仙台では静的解析やMutation Testing、typed nilの話などを聞けた。たくさんの強いエンジニアを見て、自分が目指す技術力の基準が上がった感覚もあった。

が、Go自体の勉強はあまりできていない。来年はCSの勉強をしつつGoのディープ目な部分も掘っていきたい。(goroutine周りとかpprof周りとか)

### Computer Scienceの理解を深める
> Computer Scienceに関してはネットワークと並行プログラミング周りを深掘ろうと思っている。

ネットワークは[『ネットワークはなぜつながるのか』](https://blog.kyu08.com/posts/how-networks-work/)を読んでこれまでよりは解像度を上げられた。「ブラウザにURLを打ち込んでエンターキーを押すと何が起こるか」という質問に、暗記ではなく理解をもとに答えられるようになった。(はず)

ネットワークの次はOSをやろうと思い、4月に[『プログラミング言語C 第2版』](https://blog.kyu08.com/posts/k_and_r/)を読んで[OSTEP](https://pages.cs.wisc.edu/~remzi/OSTEP/)に取り組む準備をした。

並行プログラミングについては、何もできていない。先にOSの理解を深めたいのでOSTEPに取り組んでいる。(まだ50ページくらい。来年春くらいには完走できると嬉しい...。)

### fzf-makeのnpm対応
> 来年こそはnpm対応を入れたい。

これは達成した。[@Lemorz56](https://github.com/Lemorz56)さんが送ってくれた[PR](https://github.com/kyu08/fzf-make/pull/581)を1/22にマージし、同日の[`v0.67.0`](https://github.com/kyu08/fzf-make/releases/tag/v0.67.0)でリリースした。2024年の振り返りから言い続けていたのでやっと対応できた。

## おわりに
2027年もやっていきます。よろしくお願いします。

過去の振り返り記事はこちら。

https://blog.kyu08.com/posts/looking-back-on-2025/

https://blog.kyu08.com/posts/looking-back-on-2024/

https://blog.kyu08.com/posts/looking-back-on-2023/

https://blog.kyu08.com/posts/20201231-review-of-2020/

[^merged-in-2026]: Ownerが自分以外のPublic Repositoryを対象に、マージ済みのPRを集計。
[^ai-oss]: 一例ではあるが、そもそも小さいツールであればAIに書かせて自分好みにカスタマイズすることが多かったことや、何度かcommitしていたLazygitが[PRを受け付けなくなったり](https://github.com/jesseduffield/lazygit/commit/aef4feb501d12c670bb9bbed92d9ff102509cd84)したことなど。

