---
name: lovart
description: "Lovart AIで画像・動画・音楽を生成するスキル。「画像を作って」「イラストを生成」「動画を作成」「lovart」「/lovart」などの指示でトリガー。環境変数LOVART_ACCESS_KEY/LOVART_SECRET_KEYで認証。"
user-invocable: true
---

# Lovart AI 画像・動画生成スキル

Lovart AIエージェントを使って、自然言語の指示から画像・動画・音楽を生成する。

## 基本原則

あなたはメッセンジャーであり、クリエイターではない。バックエンドのAIエージェントがプロンプト解釈・モデル選択・生成を行う。

1. **中継**: ユーザーの指示をそのまま `chat` コマンドに渡す（プロンプトを書き換えない）
2. **待機**: 生成完了までポーリング
3. **配信**: 結果ファイルをユーザーに見せる

## コマンド

スクリプトパス（Claude Code の場合）: `~/.claude/skills/lovart/agent_skill.py`

python3 ~/.claude/skills/lovart/agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" <command> [options]

### 画像・動画生成

# 基本
python3 ~/.claude/skills/lovart/agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "ユーザーの指示をそのまま" --json --download

# スレッド継続
python3 ~/.claude/skills/lovart/agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "修正指示" --thread-id THREAD_ID --json --download

# モデル指定
python3 ~/.claude/skills/lovart/agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "プロンプト" --prefer-models '{"IMAGE":["generate_image_midjourney"]}' --json --download

### 初回利用時の手順（必須）

1. config --json → ローカル状態を確認
2. active_projectがなければ → create-project でプロジェクト作成
3. threads --json → 既存スレッドを確認
4. chat で生成開始

### ファイルアップロード（参考画像を渡す場合）

python3 ~/.claude/skills/lovart/agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" upload --file /path/to/image.png

### モード切替

# 高速モード（クレジット消費）
python3 ~/.claude/skills/lovart/agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" set-mode --fast

# 無制限モード（無料、キューあり）
python3 ~/.claude/skills/lovart/agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" set-mode --unlimited

## 利用可能なモデル

画像: generate_image_midjourney, generate_image_seedream_3_0, generate_image_gpt_image, generate_image_flux_pro, generate_image_nano_banana, generate_image_nano_banana_pro, generate_image_nano_banana_2
動画: generate_video_kling_3_0, generate_video_wan_2_6, generate_video_sora_v2_pro, generate_video_veo3

## 結果の扱い

- --download フラグで自動ダウンロード
- 生成後はプロジェクトリンクも提示: https://www.lovart.ai/canvas?projectId={project_id}

## 注意事項

- プロンプトは書き換えず、ユーザーの指示をそのまま渡す
- アップスケール要求時は必ず --include-tools upscale_image を使う
