---
title: Streetsが2歳になりました
draft: true
tags:
  - nostr
category: idea
createdAt: 2026-12-01T14:38:19.461Z
---

この記事は[Nostr Advent Calendar 2026](https://adventar.org/calendars/12866) 1日目の記事です！

## もう2年らしい

私が開発・運用しているNostrのクライアント [Streets](https://streets.eyemono.moe) が、本日 2026年12月1日 をもって大体 2歳 になりました。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"自作クライアントこっそり公開開始\nいろいろもうちょっと修正して、ちゃんとした公開告知はブログ出したときにまたやる\nhttps://streets.eyemono.moe","created_at":1733062704,"id":"633a613d092468796eafae4c2c36d6864592534b2aac9027fc22a58008dbfa17","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"e63b08173cc5f44cc0a7cf06aac4c10c431122334e1f4d995a6e8bb5bacb78eb148bbe6940976ec3128c3df9e582e3df72a5ba997e1b990e9cc15cbc9f432130","tags":[["r","https://streets.eyemono.moe"]]}'></nostr-note>

この記事では、Streetsのこれまでとこれからについて だらだらと紹介できればと思います。技術的な話はあまりしません。気になる方はAIに[「https://github.com/eyemono-moe/streetsの解説をして」って訊いてみて](https://chatgpt.com/share/6b0dc4b5-e734-83ee-afdd-5f16f5e65ea1)ください。

## Streetsができるまで

### Nostrとの出会い

Nostrの存在は大学のサークルの後輩から教えてもらいました。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"Nostr始めてみた\n今のところみんなでぺろぺろ言う場所みたいなイメージになってしまっている","created_at":1725462889,"id":"c53d591815575c3920c3c83a8f981efb886d7eebedcd32b2136ffec8d4861bd4","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"a65eb8e066239700a1962517dc02d5079cc4b70747630ddfb923a9067eff0726b14d5581d39207d0ef99c3d179c2aba488df22619a051ed42b2eafbb363a81a2","tags":[]}'></nostr-note>

3ツイート目には自作クライアントの進捗を投稿していました。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"クライアント自作進めてる\nとりあえずリプライ, リポスト, ユーザー情報表示とかだけ実装\nhttps://image.nostr.build/75723a10e9fbc2865a15948774834dd9580e4da6601d33de52690b8023e92481.png","created_at":1727466110,"id":"8b2636e3d0a37bae644ce3bf810406521080deb0f6f6f6ec15ef0c7ad027771d","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"fa3911f58bac22f56c49e00782819831cf06e0ffa7421a297d9b6ec250284e680f12d82d0a536577c6eeac895e12734c2105ba1d3ea56a58dcfdde40b85f7f57","tags":[["r","https://image.nostr.build/75723a10e9fbc2865a15948774834dd9580e4da6601d33de52690b8023e92481.png"],["imeta","url https://image.nostr.build/75723a10e9fbc2865a15948774834dd9580e4da6601d33de52690b8023e92481.png","ox 75723a10e9fbc2865a15948774834dd9580e4da6601d33de52690b8023e92481","x ce74e876dec6da2da10eea0bea0719d35a50c81665efe4a3c8bb6158ce5e1df9","m image/png","dim 855x896","bh L8SY{q4n00%1~qM{ITIURjtR-;-;","blurhash L8SY{q4n00%1~qM{ITIURjtR-;-;","thumb https://image.nostr.build/thumb/75723a10e9fbc2865a15948774834dd9580e4da6601d33de52690b8023e92481.png"]]}'></nostr-note>

実はこの頃は色々あって大学を休学しており、ほぼ無職状態で時間だけはあったため開発に専念できていた記憶があります。

もともとフロントエンド領域に興味があり、フロントでJSONに色付けさえすればサーバー側を特に触らずにクライアントを作れる環境にわくわくしていたことも覚えています。

### Streetsになる前のStreets

![](/media/261201-streets-2nd/8e501bf339afce07c3fe7500f0bd8787327bec11683962ee9c5087a42e1f60d4.png)

↑ 2024/9/30時点のStreets。この時に初めてカラム型になりました。
もともとTweetDeckを常用していたこともあり、クライアント作るならマルチカラムしかないだろ！！と思っていました。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"自作クライアント進捗\nいろいろ機能生えたけどカラムの並び替え機能がいいかんじ\nhttps://nostrcheck.me/media/dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a/c2d9a0765ece7e0116c4c064a653c661c7148676a9a7441442b8a9287be136b3.mp4","created_at":1728504309,"id":"ad0df3680519ba8dd2c4cfb0867e5d08bd35d754bcfd0ea3d155c1b8e2ff1371","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"77cc46084225cb85dd7257e6da8e7e3d079aa2d8ecb15d1374c04dfca88a245a56f4d6a7ac09c165ac6d44f5a35b6f168613508a5f47255f2db2e3295cd3eabe","tags":[]}'></nostr-note>

既にこの頃から現在とほぼ同じUIですね。現在のStreetsの開発でもそうですが、最初から自分の頭の中に「こういうUXを提供したい」という明確な理想形があり、それを実現するUIをひたすら出力し続けている感覚があります。

### Streetsという名前

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"自作クライアントの名前とロゴ案\nhttps://image.nostr.build/bf3420fb7e9267c083e6d90d676715676a1823872e489e0b6fe46dbb4602554c.jpg","created_at":1728407686,"id":"cce59c2395a18024052e3b373ae1317eeb1ff93eee163e224a74cfe787dad108","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"4ab3bb95f9a4af61b81e78777d79ea05edee4b6d7fb32c13611dbcf5c260a02ecf83edd76feddccd79e28c5272b52323f7279b2da4c30331468fc60c6a0b6831","tags":[["r","https://image.nostr.build/bf3420fb7e9267c083e6d90d676715676a1823872e489e0b6fe46dbb4602554c.jpg"],["imeta","url https://image.nostr.build/bf3420fb7e9267c083e6d90d676715676a1823872e489e0b6fe46dbb4602554c.jpg","ox bf3420fb7e9267c083e6d90d676715676a1823872e489e0b6fe46dbb4602554c","x ff001dd35cda23b4e0947bd97b8ae68f0145a31e0f6ba5ec210a8c2364bca0dc","m image/jpeg","dim 1106x303","bh LUQm9nDlxcs=xvM{t7j]~p-:W,t6","blurhash LUQm9nDlxcs=xvM{t7j]~p-:W,t6","thumb https://image.nostr.build/thumb/bf3420fb7e9267c083e6d90d676715676a1823872e489e0b6fe46dbb4602554c.jpg"]]}'></nostr-note>

この頃はまだStreetsではなく"Strands"というプロジェクト名で開発を進めていました。1つのカラムを細い糸に見立て、それらが撚り合わさって大きなクライアントになる...といったことをイメージして命名していました。が、なんか動詞として「座礁させる」とか「行き詰まらせる」「人を無一文の状態にする」みたいなロクでもない意味ばかり持っているようだったので早々に取り下げました。

もともと自分は、コミュニティのインフラとかプラットフォームとなるようなものを作ることに興味がありました。
道路、水道、鉄道、、、インフラといえば「道」ですよね。

また、[自分が過去に所属していた別のコミュニティ](https://trap.jp)では、そのコミュニティ自体をよく"道"に例えていました。"知の交差点"とか、"知の高速道路"とか。
その上にいる人々を、様々な場所に、遠い場所に運んでくれるコミュニティ、という意味が込められていて、とても好きな表現でした。

他にも単にNostrの「str」から取っただけとか、1つ1つのカラムを道に見立てられるよね、みたいなくだらない理由もあるんですが、今自分が作っているこのクライアントも、Nostrにおける道になって欲しい という思いを込めてStreetsと命名しました。なれてますかね？

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"自作クライアントこっそり公開開始\nいろいろもうちょっと修正して、ちゃんとした公開告知はブログ出したときにまたやる\nhttps://streets.eyemono.moe","created_at":1733062704,"id":"633a613d092468796eafae4c2c36d6864592534b2aac9027fc22a58008dbfa17","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"e63b08173cc5f44cc0a7cf06aac4c10c431122334e1f4d995a6e8bb5bacb78eb148bbe6940976ec3128c3df9e582e3df72a5ba997e1b990e9cc15cbc9f432130","tags":[["r","https://streets.eyemono.moe"]]}'></nostr-note>

ということでなんやかんやあって2024年12月1日、Streetsが生まれました。

### 当時の実装について

初代Streets(?)の実装方針等は以下の記事にまとまっています。

<https://trap.jp/post/2414/>

AIがまだNostrのことをあまり知らなかった時代、Streetsはこの頃まだ7割ぐらい手書きのコードで動いていました。最適化は全くできていませんでしたが、イベントの取得と保存の大まかな方針はこの頃から変わっていません。

### 最近Streets触ってねぇ～～

作ったはいいものの、公開からしばらくして開発しなくなりました。改めて振り返ってみると、2025年に入ってから2026年5月に開発を再開するまで、ほとんどコミットがありませんでした。

![](/media/261201-streets-2nd/download.png)

↑ 開発開始から現在までのコミット数の推移。mainブランチのコミットを週ごとに集計したものです。

最低限自分が使えるクライアントができてしまったことで、それ以上開発するモチベーションがあまりなくなってしまったことと、NIPsの更新を追い続けることに疲れてしまったことが主な原因だったと思います。

ちょうど大学を卒業して社会人になった時期でもあり、個人開発に使える時間もかなり減ってしまいました。

ちなみにこの間もStreets自体は普通に使っていました。

2026年5月、一度開発を再開しています。なんでこのタイミングだったのか全然覚えていなかったので、当時の自分の投稿を漁ってみました。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"これ結構いい感じに回ってきたしそろそろNostrクライアント再構築をやるか\nnostr:nevent1qvzqqqqqqypzpklxljfjksxn7v308nn3dvctfev8x7j6zygfppsf2e0mz3h4taz2qyxhwumn8ghj77tpvf6jumt9qqst9nlfu4cayyv4jhkrsmzputdv5kmv78jamfeark952m2dlg0k2jqrexqx3","created_at":1778391056,"id":"decac5152d707dd6531e88adaaa3ed1fd71ad108c354cc76ff40f80c87b855b2","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"e9519c684b34295d98de9863eeb8a78dd99b78ea26f285a91c185609697b3f752bcb7a56f8c001bc21cc5876440cab9275e1542828e4b619fbbcb1181d574ad1","tags":[["q","b2cfe9e571d2119595ec386c41e2daca5b6cf1e5dda73d1d8b456d4dfa1f6548"]]}'></nostr-note>

だそうです。

この頃はHermes Agentを使って個人開発を自動化することにハマっていたようです。NIPsの更新とかももう全部AIに追わせればいいんじゃないか？ということで、以前からやりたかったStreetsの内部実装の刷新も兼ねて開発を再開しました。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"今週末から(LLMのusageの許す限り)Streetsの再開発をやっていくぞ","created_at":1778843176,"id":"b86e0e34ea1a8309be3decb071d1d0f4d498726e0769f2d63d3a23ef305885b9","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"d4b96597ba702198cc784dcc0d5f7f86268ab90e4eb86fbe55c4dbb64f88c06c7e6fb07a1494868c03481eda4710be150f592f13507f492a438a9566619442dd","tags":[]}'></nostr-note>
<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"大規模道路工事のお知らせです","created_at":1778843204,"id":"5cabb0b409b7eedfcaac2a4bfa29b1a83c163a78b5049ac0337a8b77ce60994f","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"f93bafb3ca5140807d6d376a6d70a3f79cfa9388b3d8313362ee7f3cbbec4968c29831bc2c55c231362554f16e6043a3cefdc919c47ad200d4561e9a56563eb8","tags":[]}'></nostr-note>

この時のやっていきの気持ちは以下の記事にまとまっています。

<https://log.eyemono.moe/posts/streets-development-diary-day-0-insights>

継続的に開発を進めるために開発日報なるものを書こうとしていました。

で、4日後の投稿がこちらです。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"Streetsの設計全然いい感じにまとまらなくてもう燃え尽きてる","created_at":1779190400,"id":"5a072d75aefa4fa48621b6bb582dc985123f3586fca04838322f8c85c73ee3a3","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"4223d57c7fa45a9ddbf2672e1c442bfe741198265dcbe0f34d5f067a19e991dd2d84c94a5f1b9bbb18b164f97ef60366f89a13a5c53c607f9d4e2474b9a2b4ea","tags":[]}'></nostr-note>

何をやっているんだ。

ということで、また2ヶ月ほど開発しなくなりました。

### 最近Streets触ってねぇ～～2

2026年7月末、再びStreetsの開発を再開します。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"Claudeのプロモーション$100でStreetsリライトさせてる","created_at":1785430471,"id":"57c0038ccded549dd59c1e0070c7202b562a99e8c12becd12ba73e3069bff76c","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"96cef92a626bd22192aa5cfdece9c0a32ee36b8f4bb701cdbd6596f3713a5ecefaf62236d9a1d23da84f248f46073d74972a7380995ad827bde5ad48bf712407","tags":[]}'></nostr-note>

どうやらClaudeから$100分のクレジットを貰ったので開発を再開したようです。

5月の開発では自分で設計を考えていたのですが、結局自分で考えた設計もあまり筋が良くなかったので、この頃から調査や設計の部分もかなりAIに任せるようになりました。Nostrの仕様を調査させたり、イベント管理やリレー接続周りの設計をひたすら練らせたりしていました。特にOutboxモデルを採用するにあたっては、ユーザーのフォロー数や各リレーの仕様など、色々と調べる必要があったので、この辺りの調査を任せられたのは大変助かりました。

<script type="module" src="https://cdn.jsdelivr.net/npm/nostr-widgets/dist/nostr-widgets.js"></script><nostr-note data='{"content":"Streetsの開発を再開したので成功祈願で引いてきた\n\n⛩️でばっぐ神社のITおみくじは😰【凶】でした\n「仕様が二転三転し、作ったものが半分ボツになる。」\n・願望: 積み上げが崩れ、振り出しに戻される。\n・対人運: 決定事項が会議のたびに覆り、疲労だけが残る。\n・金運: 残業は増えるのに、評価には一切反映されない。\n#でばっぐ神社\nhttps://d-shrine.jp/","created_at":1785929015,"id":"e9f0edb87069c794ebef9e794517c3317d0f4031ca0b28c45543c719e911ffb9","kind":1,"pubkey":"dbe6fc932b40d3f322f3ce716b30b4e58737a5a1110908609565fb146f55f44a","sig":"a22a302ec444a9b704123e78663216a2016ff69b4d9998b0ec5f76bca73363e82410a3b16350fe8cb92e9126c293864f5d666de372064356333483290908959f","tags":[["t","でばっぐ神社"],["r","https://d-shrine.jp/"]]}'></nostr-note>

↑ 実際、一度全部破壊してv1向けの実装を作り直したので当たってるおみくじ

8月14日時点でようやく基盤部分の実装が一通り終わり、最低限タイムラインを表示できるぐらいになっていました。

### 今回は燃え尽きなかった

ということで今回は燃え尽きることもなく開発を続けることができ、9月23日にStreets v1.0.0をリリースしました。

AIの性能が上がったとか、いい感じに設計がまとまったとか、まあ色々理由はあるんですが、個人的にはこの頃からNostrの人たちとDiscordで遊ぶようになったことが大きかったと思っています。

ぽーまんさんやしおさんとスプラをしながら色々話すようになりました。

Nostrを始めてからもうすぐ2年というタイミングでしたが、それまでNostrの人たちとはほとんどテキストでしかコミュニケーションを取ったことがありませんでした。この頃になってようやく、Nostrに自分の居場所ができたような感覚がありました。普段タイムラインで見かけていたこの人たち、本当に人間なんだな、みたいな実在感もありました。

Streetsの命名の話でも書きましたが、自分はコミュニティのインフラとなるようなものを作ることに興味があります。別にインフラそのものが好きというわけではなくて、その上で起きる人と人の相互作用が好きなんですよね。

自分はかなり人見知りだし陰キャだし口下手だしで、一人でいることが好きな人間なんですが、孤独は苦手です。人と関わること自体は結構好きなんですよね。面倒な人間です。

人と人が出会って仲良くなったり、一緒に何かを作ったり、しょうもないことで盛り上がったり。そういうことが起きる場所を作ることに興味があって、学生時代から色々なものを作ってきました。

Nostrの人たちとゲームをしながらしょうもない話をして、ああやっぱり自分はこういうのが好きなんだな、と思い出しました。

それと同時に、せっかくNostrでクライアントを作っているんだし、ちゃんとNostrにおける「道」になれるようなものを作りたいな、と改めて思うようになりました。

多分これが、今回の開発がちゃんと続いた一番大きな理由だったと思います。

## Nostrasia 2026

つい先日開催されたNostrasia 2026にも参加してきました。

普段タイムラインで見かける人たちが実際にそこにいて、あちこちで色々な話をしているのを見るのはなんだか不思議な感じでした。

Discordで遊ぶようになった時にも感じたことですが、自分はやっぱりこういう人と人の相互作用が好きなんだと思います。

普段Nostrクライアントの開発をしていると、どうしてもイベントの取得がどうとか、リレーがどうとか、UIがどうとか、そういうことばかり考えてしまいます。

まあそれはそれで楽しいんですが、そのイベントの向こう側には人がいて、その人たちがコミュニケーションを取るために自分はクライアントを作っているんですよね。

そういう、普段開発していると忘れがちなことを改めて実感できたイベントでした。

## これからのStreets

### 普通にクライアントとしての完成度を上げたい

v1を出したとはいえ、まだまだNostrクライアントとしてやるべきことはいっぱいあります。

各種NIPへの対応、他クライアントとの互換性の向上、パフォーマンスの改善、モバイルでのUXの改善などなど、、、

特に最近は、機能を増やすことよりも、既にある機能をいかに気持ちよく使ってもらえるかということを考えている時間が長くなってきました。

Streetsは割と多機能なクライアントになってきた自覚があるんですが、自分で作ったクライアントなので自分は当然全ての機能を把握しているし、どこに何があるかも分かっています。「初めてStreetsを触る人にとってどうなのか？」という視点は意識して持っておかないとすぐに抜け落ちてしまいます。

コマンドパレットや紹介カラムなんかも、この辺りの課題意識から作ったものです。

できることが多いことと、使い方が難しいことは必ずしもセットではないと思っているので、ここは今後も頑張りたいところです。

あとNostrにぜひUI/UXデザイナーさんに来てほしい。結構エンジニアが多い界隈だと思っていますが、デザイナーの視点が入ればNostrのクライアント群は大きく変わると思ってます。

### 自分好みのクライアントを作る

自分はNostrの、クライアントを自由に選べるという部分が結構好きです。
同じデータを扱っていても、クライアントによって全然違う体験が提供されていて面白いですよね。

で、Streetsではクライアントを選ぶだけでなく、クライアントの中身もある程度自分で選べるようにしたいと思っています。

例えば自分はフォロイーみんなの投稿を見つつ、仲のいい人に絞ったTLも見たかったり、特定の話題についての投稿を常に眺めていたかったりするので、マルチカラム型のUIを好んで使っています。
一方で、ホームタイムラインが1つあれば十分という人もいるでしょうし、イラストとか写真ばかり見ていたい人もいるでしょう。

同じStreetsを使っているのに、人によって画面構成も使い方も全然違う、みたいな状況が個人的にはかなり理想的です。

カラムの種類を増やしたり、カラムごとに表示形式を変えられるようにしたり、タイル型UIを追加してみたり、、、この辺りはまだまだやりたいことがあります。

もちろんカスタマイズすること自体に興味がない人もいると思うので、何も設定せずとも普通に使えるようにはしたいです。

自分好みのクライアントを作るために自作クライアントの開発を始めたわけですが、他の人も自作クライアントを作ることなく自分好みのクライアントを作れるといいですよね。

### カラムに何を並べるか

ところで、Streetsはマルチカラム型のNostrクライアントですが、別に自分はタイムラインをいっぱい並べること自体にこだわりがあるわけではないです。

カラムの中で音楽が聴けてもいいし、ゲームができてもいいし、なんかよく分からないツールが動いていてもいいと思っています。
そもそもNostrには短文投稿以外にも色々な用途があるのに、クライアントのUIを短文投稿を中心としたものに限定する必要もないよなあと思っています。

例えば、

- みんなが今聴いている曲を眺めるカラム
- 友人と遊んでいるゲームのスコアを共有するカラム
- イベントの開催情報や参加者を確認するカラム
- みんなで何かを書き込めるホワイトボード的なカラム
- 特定のコミュニティでしか用途の分からない謎のカラム

とかがあってもいいわけです。

こういうものを普段使っているタイムラインの横に置いておけるというのは、マルチカラム型のUIの結構面白いところだと思っています。
わざわざ別のアプリケーションを開いて何かをするほどではないけど、普段いる場所の片隅にあったらなんとなく触ってしまう、みたいなものって結構あると思うんですよね。

### napplet

ただ、現状ではそういうものをStreetsのカラムとして追加しようと思ったら、自分がStreetsに実装する必要があります。
Nostr上で面白いものが作られるたびに自分がそれを実装して回るのもなんか違うよなあと思っていますし、そもそもそんなことはできません。

ということで最近かなり期待しているのがnappletです。

<https://napplet.run/>

ざっくり言うと、Nostrクライアントの中で小さなWebアプリケーションを動かすための仕組みです。

Nostrasia 2026でもこれについてLTをしました。

個人的には、小さなNostrアプリケーションをもっと気軽に作ったり、それらを組み合わせて使ったりできるようになることに期待しています。

Nostrを使って何か面白いことを思いついたとして、そのアイデアを実現するために毎回ログイン機能を作ったり、リレーとの接続管理を考えたりするのは結構面倒です。
作りたいものは例えばNostr上で動くお絵描きツールなのであって、別にNostrクライアントを一から作りたいわけではない、みたいなこともあると思います。
そういった場合に、クライアント側が共通部分の面倒をある程度見てくれて、開発者は本当に作りたかった部分だけを作ればいいようになると嬉しいです。

Streetsとしては、そうやって色々な人が作ったnappletをカラムとして並べられるようにしたいと思っています。
例えば誰かが作った音楽プレイヤーと、別の誰かが作ったゲームと、Streetsのホームタイムラインが同じデッキに並んでいる、みたいな感じです。

自分では思いつきもしなかった用途でStreetsが使われるようになると面白いですね。
あと、AIのおかげでちょっとしたWebアプリケーションを作ることのハードルがかなり下がってきているので、この仕組みとの相性もかなりいいんじゃないかと思っています。「プロンプトを投げると自動で新しいnappletが作れるnapplet」...とか。

欲しいカラムがなかったら自分で作ってしまえばいいですし、それを他の人にも使ってもらえたら楽しそうです。

### Nostrでもっと色々なことをしたい

少しStreetsから離れた話になりますが、自分はNostrでもっと色々なことができるようになるといいなと思っています。

もちろんSNSとしてのNostrも好きなんですが、人と人とのコミュニケーションって文章を書いてそれにリアクションすることだけではないですよね。

一緒にゲームをしたり、音楽を聴いたり、絵を描いたり、何かを作ったり。別に直接会話をしていなくても、なんとなく同じ場所にいて同じものを見ているだけで楽しかったりすることもあります。

大学のサークルにいた頃も、自分はそういうものが好きでした。最近始めたVRChatでも、これを強く感じています。

別にNostr上で全てのことができるようになるべきだとか、Discordでやっていることを全部Nostrに持ってくるべきだとか、そういう話ではないです。
単に、人と人が何かをするきっかけになるようなものがもっといっぱいあると楽しいよね、という話です。

Streetsを開発するにあたっても、直接的にそういった体験を提供する機能を自分で作ることもあれば、そういった機能を誰かが作るための基盤を整備することもあると思います。
Streetsの利用者を増やしたいという気持ちももちろんあるんですが、Streetsでしかできないことを増やして人をStreetsに集めたいというよりは、StreetsがあることでNostrでできることが増えていってくれたら嬉しいです。

そういう意味でもnappletにはかなり期待していますし、Streets以外のクライアントでも色々な形で使えるようになるといいなと思っています。

## おわりに

なんかStreetsの2年間を振り返るつもりが、だいぶ色々な話をしてしまいました。

2年前、Nostrにおける道になって欲しいという思いを込めてStreetsと命名しました。当時はまだNostrに来たばかりで、どんな人がいて、どんなコミュニティがあるのかもよく分かっていませんでした。

2年経って色々な人と話すようになって、一緒に遊ぶようにもなって、Nostrで過ごすこと自体が楽しくなりました。今の方が、当時よりももう少し具体的に「Nostrにおける道を作りたい」と思えている気がします。

まあまだまだ作りたいものも直したいところも無限にあるので、3年目もやっていきます。
