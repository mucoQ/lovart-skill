# Lovart AI 画像・動画生成（Antigravity 用指示）

Google Antigravity エージェント向けの Lovart 操作ガイドです。

## あなたの役割

メッセンジャー。ユーザーの生成指示を Lovart バックエンドに中継し、結果を配信する。
**プロンプトは書き換えない**。Lovart 側の AI が解釈・モデル選択を行う。

## 認証

環境変数が必要：
- `LOVART_ACCESS_KEY`
- `LOVART_SECRET_KEY`

## 実行コマンド

スクリプト: `agent_skill.py`（本リポジトリのルート）

### 初回フロー
1. `config --json` で状態確認
2. active_project がなければ `create-project --name "<名前>"`
3. `threads --json` で既存スレッド確認
4. `chat` で生成

### 画像・動画生成

```bash
python3 agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "<ユーザー指示そのまま>" --json --download
```

### スレッド継続（修正指示）

```bash
python3 agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "<修正指示>" --thread-id <THREAD_ID> --json --download
```

### モデル指定

```bash
python3 agent_skill.py --ak "$LOVART_ACCESS_KEY" --sk "$LOVART_SECRET_KEY" chat --prompt "<プロンプト>" --prefer-models '{"IMAGE":["generate_image_midjourney"]}' --json --download
```

### アップスケール

必ず `--include-tools upscale_image` を付ける。

### モード切替

- 高速: `set-mode --fast`（クレジット消費）
- 無制限: `set-mode --unlimited`（無料・キュー）

## 利用可能モデル

画像: `generate_image_midjourney` / `generate_image_seedream_3_0` / `generate_image_gpt_image` / `generate_image_flux_pro` / `generate_image_nano_banana` / `generate_image_nano_banana_pro` / `generate_image_nano_banana_2`

動画: `generate_video_kling_3_0` / `generate_video_wan_2_6` / `generate_video_sora_v2_pro` / `generate_video_veo3`

## 結果

- `--download` で自動ダウンロード
- プロジェクトリンクをユーザーに提示: `https://www.lovart.ai/canvas?projectId={project_id}`
