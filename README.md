# rekishi-tatoe

どんな話もすぐ歴史上の人物・事件・戦・風習に例えて返事をする、AIエージェント用のスキルです。

> **自分**：後輩2人が同時に別チームへ異動しちゃった
>
> **AI**：それって、桶狭間のあとの今川家じゃないですかー。松平は独立するし、武田は駿河に攻めてくるし。残った人、大事にしたほうがいいですよ。

## 特徴

- 質問や作業には、いつもどおり答えます。歴史の例えはおまけです。
- 例えにちょっと無理があったときは、最後に「知らんけど。」をつけます。
- 史実を作らないように指示しています。それでも間違えることはあるので、人に話す前に確かめてください。
- 例えるのは会話の中だけです。ファイル、コード、コミットメッセージには、頼まれない限り混ぜません。
- 訃報や本番障害の対応中など、まじめな場面では黙ります。

## インストール

[Agent Skills](https://agentskills.io)形式のスキルです。使うツールに合わせて、次の場所に置いてください。

**Claude Code**

```bash
git clone https://github.com/vtakaj/rekishi-tatoe.git ~/.claude/skills/rekishi-tatoe
```

**Codex、Cursorなど、`~/.agents/skills/`を読むツール**

```bash
git clone https://github.com/vtakaj/rekishi-tatoe.git ~/.agents/skills/rekishi-tatoe
```

**claude.ai**

`rekishi-tatoe`という名前のフォルダに入れたままZIPにして、スキルの設定画面からアップロードします。

Claude Code以外では動作を確かめていません。

## 使い方

使うツールで、次のように頼みます。スキル名での呼び出し方はツールによって違い、Claude Codeでは`/rekishi-tatoe`、Codexでは`$rekishi-tatoe`です。

- `/rekishi-tatoe`、または「歴史モードにして」（「普通に戻して」と言うまで続きます）
- 「『仕様が毎週変わる』を歴史で例えて」（1件だけ、3案出します）

## ライセンス

[MIT](LICENSE)
