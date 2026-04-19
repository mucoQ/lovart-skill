# Lovart Universal Skill

Lovart AI で画像・動画・音楽を生成するスキル。**Claude Code / OpenCode / Codex CLI / Google Antigravity** など主要なAIコーディング環境で共通して使えます。

## 📦 同梱ファイル

| ファイル | 対応AI |
|---|---|
| `agent_skill.py` | **全AI共通**のPythonスクリプト（本体） |
| `SKILL.md` | Claude Code（スキル形式、frontmatter付き） |
| `AGENTS.md` | OpenCode / Codex CLI（AGENTS.md 規約） |
| `.antigravity/instructions.md` | Google Antigravity |

## 🔑 事前準備（共通）

[lovart.ai](https://www.lovart.ai) でAPIキーを取得し、環境変数に設定：

```bash
# ~/.zshrc など
export LOVART_ACCESS_KEY="your_access_key"
export LOVART_SECRET_KEY="your_secret_key"
```

Python 3 が必要です。

## 🛠 各AIへのインストール

### Claude Code

```bash
mkdir -p ~/.claude/skills/lovart
cp agent_skill.py SKILL.md ~/.claude/skills/lovart/
```

Claude Code を再起動。以降「画像を作って」などでトリガーされます。

環境変数はシェルに入れるか、`~/.claude/settings.json` の `env` セクションに記述：

```json
{
  "env": {
    "LOVART_ACCESS_KEY": "...",
    "LOVART_SECRET_KEY": "..."
  }
}
```

### OpenCode

プロジェクトルートに `AGENTS.md` を配置、または：

```bash
cp AGENTS.md ~/.config/opencode/AGENTS.md
cp agent_skill.py ~/.config/opencode/
```

### Codex CLI

プロジェクトの `AGENTS.md` に本リポジトリの `AGENTS.md` 内容を追記するか、`~/.codex/AGENTS.md` に配置。

```bash
cp agent_skill.py ~/.codex/
```

### Google Antigravity

Antigravity のワークスペース内にこのリポジトリを配置。エージェントが `.antigravity/instructions.md` を読み込みます。

## 🚀 使い方

各AIに自然言語で指示するだけ：

- 「猫のイラストを描いて」
- 「夕焼けの富士山の動画を作って」
- 「さっきの画像を夜のバージョンに」（スレッド継続）

AIがバックグラウンドで `agent_skill.py` を呼び出し、Lovartで生成・ダウンロードします。

## 🎨 利用可能なモデル

**画像**: Midjourney / Seedream 3.0 / GPT Image / Flux Pro / Nano Banana (+Pro, 2)

**動画**: Kling 3.0 / Wan 2.6 / Sora v2 Pro / Veo 3

## ⚙️ モード切替

```bash
# 高速モード（クレジット消費）
python3 agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" set-mode --fast

# 無制限モード（無料、キューあり）
python3 agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" set-mode --unlimited
```

## 📂 生成物

`--download` フラグで自動的にローカル保存されます。プロジェクトは以下で閲覧可：

```
https://www.lovart.ai/canvas?projectId={project_id}
```

## 📜 ライセンス

`agent_skill.py` の出自は Lovart 公式サンプル。本リポジトリはマルチAI配布のためのラッパーです。
