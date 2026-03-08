---
theme: seriph
background: https://cover.sli.dev
title: ClaudeCodeで非エンジニアがプロジェクトを完成させる
class: text-center
transition: slide-left
duration: 10min
---

# ClaudeCodeで<br>非エンジニアが<br>プロジェクトを完成させる

<div class="mt-6 opacity-70">この中でClaude Code使ったことある方？</div>

<div class="abs-br m-6 text-xl opacity-60">
  もっしー｜@ai_moshimur
</div>

<style>
h1 { color: #333 !important; -webkit-text-fill-color: #333 !important; }
p, div { color: #444; }
</style>

---
layout: center
---

# 自己紹介

<div class="text-center mt-8">

## もっしー

**@ai_moshimur**

<div class="mt-6 text-left inline-block">

- 新規事業の立ち上げ・運営に携わる
- オペレーションのフロー設計・自動化担当
- **非エンジニアです**

</div>

<div class="mt-8 text-xl font-bold">

今日お見せするものは、全て私が作りました。

</div>
</div>

---
layout: center
class: text-center
---

# 作りたいのに、作れない

<div class="mt-10 text-2xl font-bold">

アイデアはある。でも手段がない。

</div>

<div class="mt-8 text-lg opacity-80">

プログラミング学習の壁は高い。<br>
エンジニアへの依頼は時間がかかる。

</div>

<div class="mt-8 text-base opacity-60">

「これ自動化できたら楽なのに」<br>
「このツール、もう少しこうだったら」<br><br>

この**もどかしさ**、覚えありませんか？

</div>

---
layout: two-cols
---

# Claude Codeとは？

ターミナルで動くAIコーディングアシスタント。

- 自然言語で指示するだけ
- コードを書いて、実行して、直してくれる
- ファイルも読み書きする

::right::

<div class="mt-6 ml-8 p-6 border rounded-lg">

<div class="text-sm font-bold mb-3 opacity-60">実際の操作例</div>

<div class="bg-gray-100 rounded p-3 text-left text-sm font-mono">
<span class="opacity-50">$</span> claude<br>
<span class="opacity-70 mt-2 block">「このCSVを読み込んで<br>月別の売上グラフを作って」</span>
</div>

<div class="mt-4 text-center text-2xl">↓</div>

<div class="mt-4 text-sm text-center opacity-70">
コードが生成され、<br>グラフが完成する
</div>

</div>

---
layout: center
class: text-center
---

# 実は、このスライド自体が<br>Claude Codeで作りました

<div class="mt-10 text-lg opacity-80">

ターミナルを開いて、日本語で指示しただけ。

</div>

<div class="mt-8 p-6 border rounded-lg inline-block text-left">

<div class="text-sm font-bold mb-3 opacity-60">実際に入力した指示</div>

<div class="text-base font-mono">
「AIと人間の協働というテーマで<br>
LT5分の登壇資料を作って」
</div>

</div>

<div class="mt-8 text-base opacity-60">

プログラミングの知識は使っていない。

</div>

---
layout: center
class: text-center
---

# 最初はこうだった

<div class="mt-8 text-xl font-bold opacity-70">失敗談</div>

<div class="mt-6 grid grid-cols-2 gap-8 text-left">

<div class="p-4 border rounded-lg border-red-200">
<div class="text-sm font-bold mb-2 text-red-500">❌ 悪い指示</div>
<div class="text-sm font-mono opacity-80">「いい感じのスライドを作って」</div>
<div class="mt-3 text-xs opacity-60">→ 何を作ればいいかわからず、的外れな結果</div>
</div>

<div class="p-4 border rounded-lg border-green-200">
<div class="text-sm font-bold mb-2 text-green-600">✅ 良い指示</div>
<div class="text-sm font-mono opacity-80">「Cursor Meetup Fukuokaで10分<br>登壇するスライドを作って。<br>テーマは○○、対象は△△」</div>
<div class="mt-3 text-xs opacity-60">→ 期待通りの結果が出た</div>
</div>

</div>

<div class="mt-8 text-base opacity-70">

文脈を渡せば、AIは答えてくれる。

</div>

---
layout: center
---

# うまく使うコツ

<div class="mt-8 text-left inline-block">

**① CLAUDE.md でプロジェクトの文脈を共有する**
<div class="ml-8 opacity-70 text-sm mb-6">
プロジェクトの説明書を書いておく。<br>
「このプロジェクトは○○のためのもので、ルールは△△」<br>
→ 毎回説明しなくても文脈を引き継いでくれる
</div>

**② 小さく指示して、確認しながら進める**
<div class="ml-8 opacity-70 text-sm mb-6">
一気にやらせず、1ステップずつ対話的に。<br>
「まずタイトルスライドだけ作って」→確認→「次は自己紹介」<br>
→ 修正が少なく、意図通りに仕上がる
</div>

</div>

---
layout: center
class: text-center
---

# 数字で見る成果

<div class="mt-10 grid grid-cols-3 gap-6">

<div class="p-6 border rounded-lg">
<div class="text-4xl font-bold text-pink-600">0</div>
<div class="mt-2 text-sm opacity-70">プログラミング<br>経験（年）</div>
</div>

<div class="p-6 border rounded-lg">
<div class="text-4xl font-bold text-pink-600">2h</div>
<div class="mt-2 text-sm opacity-70">スライド8枚の<br>完成まで</div>
</div>

<div class="p-6 border rounded-lg">
<div class="text-4xl font-bold text-pink-600">30s</div>
<div class="mt-2 text-sm opacity-70">修正指示から<br>反映まで</div>
</div>

</div>

<div class="mt-10 text-base opacity-60">

作れないと思っていたものが、作れた。

</div>

---
layout: center
class: text-center
---

# あなたにもできる

<div class="mt-8 text-xl opacity-80">

もちろん万能ではないし、確認は大事。<br>
でも——

</div>

<div class="mt-8 text-2xl font-bold">

エンジニアとの協業の形が変わる。<br>
非エンジニアが動かせる範囲が広がる。

</div>

<div class="mt-10 p-6 border rounded-lg inline-block">

<div class="text-base font-bold mb-2">今日の帰り道に</div>
<div class="text-sm opacity-80">
作りたいものを3行でメモしてみてください。<br>
それが <strong>CLAUDE.md の第一歩</strong> です。
</div>

</div>

---
layout: center
class: text-center
---

# ありがとうございました

<div class="mt-10 text-2xl">

もっしー

</div>

<div class="mt-4 text-xl opacity-70">

𝕏 @ai_moshimur

</div>

<div class="mt-10 text-base opacity-50">

Cursor Meetup Fukuoka #2

</div>
