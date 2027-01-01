# ExcelでPC管理台帳

社内のパソコンを一括管理します。メモリ、空きディスク容量、インストールされているアプリ等々の情報を一括で吸い上げ、エクセルに転記します。

<p align="center">
<a href="docs/img/cover.png"><img src="docs/img/cover.png" alt="PC管理台帳の表紙。PC の一覧が並んだ Excel の画面" width="100%"></a>
</p>

## 画面

<table>
<tr>
<td width="50%" valign="top">
<a href="docs/img/list.png"><img src="docs/img/list.png" alt="PC一覧シート。IPアドレス、ユーザー名、コンピュータ名などが1台1行で並ぶ" width="100%"></a><br>
<b>PC一覧</b><br>IP アドレス、ユーザー名、コンピュータ名、Windows のバージョンなどを1台1行で並べます。
</td>
<td width="50%" valign="top">
<a href="docs/img/update.png"><img src="docs/img/update.png" alt="最新の状態に更新シート。フォルダの指定欄と、PC一覧更新、IP順に並び替えのボタン" width="100%"></a><br>
<b>最新の状態に更新</b><br>CSV があるフォルダを指定し、「PC一覧更新」を押して取り込みます。「IP順に並び替え」もできます。
</td>
</tr>
</table>

## しくみ

各 PC で [PCView](#要るもの) を実行して CSV を1つのフォルダに集め、この台帳に取り込みます。使い方は、同じフォルダの「使用方法について.doc」と、CodeZine の Web ページをご覧ください。

https://codezine.jp/article/detail/9366

## 要るもの

- Microsoft Excel（マクロを有効にします）
- PCView（各 PC の情報を CSV に出力する、他の作者のソフト）。必要ですが、2027-01-01 の時点で配布サイトを開けません。

<sub>画面の画像は、使用方法の説明書にある見本データの画面です。画像を押すと大きく見られます。</sub>
