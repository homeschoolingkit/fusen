# ふせん手帳・おでかけびより

家で学ぶ子が、自分で楽しく続けるためのアプリです。

- **ふせん手帳**：やることをふせんにして、できたらはがす手帳
- **おでかけびより**：町へ出かけて学べる場所（ふせん手帳の窓からも開けます）

記録は、使っている端末のブラウザに保存されます。大事な記録は、設定の「控えを保存」で残してください。

## 推奨環境（目安）

- **iPhone / iPad**：iOS / iPadOS 16.2 以降
- **Android**：新しい版の Chrome、Edge、Firefox
- **パソコン・Chromebook**：新しい版の Chrome、Edge、Safari、Firefox

使っている機能から出した目安で、すべての端末で確かめたものではありません。
古い端末では、おでかけの町が表示されないなど、うまく動かないことがあります。

## 著作権

© 2026 homeschoolingkit

このリポジトリのプログラム・絵・文章の、無断転載・改変・再配布は禁止です。
ライセンス（使用許諾）は付けていません。
ただし、下の「ほかの方が作ったもの」には、それぞれのライセンスが適用されます。

## ほかの方が作ったもの

- **漢字の筆順データ**（`odekake/kanji/data/strokes*.js`）：[animCJK](https://github.com/parsimonhi/animCJK)（© FM&SH）／[Make Me a Hanzi](https://github.com/skishore/makemeahanzi)、Arphic PL フォントがもとになっています。Arphic Public License・LGPL です。このアプリで使う字を抜き出し、座標の上下を反転して、読み込み用の形に変換しています（2026年）。ライセンス文は `odekake/kanji/ARPHICPL.TXT` などにあります。
- **漢字の読みと言葉の例**（`odekake/kanji/data/meta.js`）：[KANJIDIC2](https://www.edrdg.org/wiki/index.php/KANJIDIC_Project)・[JMdict](https://www.edrdg.org/jmdict/j_jmdict.html)（© [Electronic Dictionary Research and Development Group](https://www.edrdg.org/edrdg/licence.html)）がもとです。[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/deed.ja) です。このアプリで使う字と項目を抜き出して変換しています（2026年）。
- **Firebase JavaScript SDK**（`odekake/firebase.js`）：おでかけの「合言葉で みんなと会う」機能で、ほかの端末と通信するための Google の部品です。© Google LLC、[Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0)
- **フォント**：Google Fonts（Zen Maru Gothic、Dancing Script）を読み込んでいます。
- **じゅくで紹介している動画**：権利は、それぞれの制作者にあります。当アプリは、制作者や配信サイトが運営・公認しているものではありません。
