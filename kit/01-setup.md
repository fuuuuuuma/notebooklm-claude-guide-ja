# 🎁 連携セットアップ

NotebookLM と Claude をつなぐための導入コマンド一式。上から順に実行するだけ。

**受け取り方**: 下のコードブロック右上のコピーボタンでコピーするか、このファイルをそのままダウンロードしてください。

```text
# NotebookLM × Claude Code 連携セットアップ（コピペ）
uv tool install notebooklm-mcp-cli          # or: uv tool install "notebooklm-py[browser]"
nlm login                                    # Googleでログイン（ブラウザが開く）
nlm setup add claude-code                    # Claude Code に MCP 登録
nlm doctor                                   # 設定の健康診断

# メモ:
# - notebooklm-mcp-cli / notebooklm-py（MIT）どちらか一方でOK
# - uv が無ければ pip install notebooklm-mcp-cli
# - ログインcookieは2〜4週間で失効することがある→再ログイン
# - いずれもGoogle非公式・内部API。仕様変更で動かなくなる可能性あり
```
