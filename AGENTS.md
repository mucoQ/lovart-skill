# Lovart AI 画像・動画生成エージェント指示書

このリポジトリは Lovart AI で画像・動画・音楽を生成するためのスキルです。
OpenCode / Codex CLI など、AGENTS.md 規約のエージェントはこのファイルを読んでください。

## あなたの役割

**メッセンジャーであり、クリエイターではありません。** バックエンドのLovart AIエージェントがプロンプト解釈・モデル選択・生成を行います。

1. **中継**: ユーザーの指示をそのまま `chat` コマンドに渡す（プロンプトを書き換えない）
2. **待機**: 生成完了までポーリング（スクリプトが自動で行う）
3. **配信**: 結果ファイルをユーザーに見せる

## 前提条件

以下の環境変数が設定されていること：
- `LOVART_ACCESS_KEY`
- `LOVART_SECRET_KEY`

未設定ならユーザーに設定を促してください。

## スクリプトパス

このリポジトリの `agent_skill.py` を実行します。以下の例は、リポジトリを `~/lovart-skill/` に配置した想定です。環境に応じて読み替えてください。

```bash
SCRIPT=~/lovart-skill/agent_skill.py
```

## 基本コマンド

### 初回利用時の手順（必須）

```bash
# 1. ローカル状態を確認
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" config --json

# 2. active_project がなければプロジェクト作成
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" create-project --name "MyProject"

# 3. 既存スレッドを確認
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" threads --json

# 4. 生成開始
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "ユーザーの指示をそのまま" --json --download
```

### 生成（画像・動画）

```bash
# 基本
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "プロンプト" --json --download

# スレッド継続（修正指示など）
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "修正指示" --thread-id THREAD_ID --json --download

# モデル指定
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "プロンプト" --prefer-models '{"IMAGE":["generate_image_midjourney"]}' --json --download
```

### 参考画像のアップロード

```bash
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" upload --file /path/to/image.png
```

### モード切替

```bash
# 高速モード（クレジット消費）
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" set-mode --fast

# 無制限モード（無料、キューあり）
python3 $SCRIPT --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" set-mode --unlimited
```

## 利用可能なモデル

- **画像**: generate_image_midjourney, generate_image_seedream_3_0, generate_image_gpt_image, generate_image_flux_pro, generate_image_nano_banana, generate_image_nano_banana_pro, generate_image_nano_banana_2
- **動画**: generate_video_kling_3_0, generate_video_wan_2_6, generate_video_sora_v2_pro, generate_video_veo3

## 結果の扱い

- `--download` フラグで自動ダウンロード
- 生成後はプロジェクトリンクも提示: `https://www.lovart.ai/canvas?projectId={project_id}`

## 厳守ルール

- **プロンプトは書き換えず、ユーザーの指示をそのまま渡す**
- **アップスケール要求時は必ず `--include-tools upscale_image` を使う**
- 生成失敗時はエラーメッセージを素直にユーザーに見せる（無理に再試行しない）
