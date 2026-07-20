# youtube-transcript-mcp

YouTube動画の字幕・文字起こしを取得する [MCP](https://modelcontextprotocol.io/) サーバーです。動画のURLまたは動画IDを渡すだけで、字幕テキストを取得できます。

## 特徴

- YouTube動画URL(`youtube.com/watch`, `youtu.be`, `shorts`, `embed`, `live`)または11文字の動画IDに対応
- 手動作成された字幕を優先し、なければ自動生成字幕にフォールバック
- 言語を指定して字幕を取得可能
- タイムスタンプ付き出力にも対応
- 動画で利用可能な字幕言語の一覧取得
- ブラウザセッションなしで動作(InnerTube APIを優先し、失敗時は視聴ページの解析にフォールバック)

## セットアップ

```bash
npm install
npm run build
```

## Claude Desktop / Claude Code での利用

`claude_desktop_config.json` (または Claude Code の MCP 設定) に以下を追加します。

```json
{
  "mcpServers": {
    "youtube-transcript": {
      "command": "node",
      "args": ["/path/to/youtube-transcript-mcp/dist/index.js"]
    }
  }
}
```

## 提供ツール

### `get_youtube_transcript`

指定したYouTube動画の字幕テキストを取得します。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `url_or_id` | string | ✓ | YouTube動画のURL、または11文字の動画ID |
| `lang` | string |  | 優先する字幕の言語コード(例: `en`, `ja`)。省略時は手動作成字幕を優先し、なければ自動生成字幕を使用 |
| `include_timestamps` | boolean |  | `true`の場合、各行の先頭に開始タイムスタンプを付与(デフォルト: `false`) |

### `list_youtube_transcript_languages`

指定したYouTube動画で利用可能な字幕言語の一覧を取得します。

| パラメータ | 型 | 必須 | 説明 |
| --- | --- | --- | --- |
| `url_or_id` | string | ✓ | YouTube動画のURL、または11文字の動画ID |

## 開発

```bash
npm run build   # TypeScriptをdist/にコンパイル
npm start        # ビルド済みサーバーを起動
```

## 動作環境

- Node.js 22以降
- TypeScript 5.7

## 技術スタック

- [`@modelcontextprotocol/sdk`](https://www.npmjs.com/package/@modelcontextprotocol/sdk)
- [`zod`](https://www.npmjs.com/package/zod)

## 関連ドキュメント

- [構造図(クラス図・関数リファレンス・シーケンス図)](https://claude.ai/code/artifact/b2542e21-53f4-41ea-9e85-c341eb3734e9)
