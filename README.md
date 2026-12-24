# RemotionMV

Remotion 4、React 18、TypeScript で MV、縦型ショート動画、配信用テロップ、字幕などを制作するプロジェクトです。Remotion では、プレビューや書き出しの単位を「コンポジション」と呼びます。

## セットアップ

Node.js と npm を用意してください。Ubuntu 上の Node.js 24.22.3、npm 10.8.3 で動作を確認しています。初回の依存パッケージや Chrome Headless Shell のダウンロード、Google Fonts の読み込みにはネットワーク接続が必要です。

```sh
git clone https://github.com/noriyang2026/RemotionMV.git
cd RemotionMV
npm ci --legacy-peer-deps
npm run dev
```

ターミナルに表示された URL をブラウザで開き、Remotion Studio のサイドバーから **HelloWorld** を選びます。追加素材なしで 5 秒間のアニメーションを確認できます。Studio は Ctrl+C で停止できます。

### インストール時の依存関係

現在の [package.json](package.json) は `zod@3.22.3` を指定していますが、`@remotion/zod-types@4.0.438` は `zod@4.3.6` を要求します。通常の `npm ci` は `ERESOLVE` で失敗するため、上記では `--legacy-peer-deps` で peer 依存関係のチェックを省いています。インストール後も Remotion CLI は Zod と `@remotion/eslint-config-flat` のバージョン差を警告します。

## 動画の書き出し

リポジトリのルートで、次のコマンドを実行します。Studio を起動中の場合は別のターミナルを使えます。

```sh
# コンポジションの ID、fps、解像度、長さを一覧表示
npx remotion compositions src/index.ts

# HelloWorld を 1920×1080、30 fps の MP4 として出力
npx remotion render src/index.ts HelloWorld out/hello-world.mp4 --concurrency=2
```

別の作品を書き出すには、`HelloWorld` を一覧にある ID に、`out/hello-world.mp4` を出力先に変更します。`--concurrency=2` は並列処理数を指定する任意のオプションです。[CLI 設定](remotion.config.ts) で上書きが有効なため、既存の動画を残す場合は別のファイル名を指定してください。

## 作品ごとの素材

動画・音声・画像の多くは [.gitignore](.gitignore) の対象で、クローンには含まれません。[src/Root.tsx](src/Root.tsx) で ID に対応するコンポーネントを探し、`staticFile()` が参照するパスに合わせて `public/` 以下に素材を配置してください。必要なサブディレクトリは作成します。

| コンポジション ID | 実装 | 用意するファイル |
| --- | --- | --- |
| `EnergyMV` | [EnergyTelop.tsx](src/EnergyTelop.tsx) | `public/videos/エネルギー.mp4` |
| `Podcast2-1` | [Podcast2_1.tsx](src/Podcast2_1.tsx) | `public/music/podcast2_1.mp3`、`public/podcast2_img_v2.png` |

## npm スクリプト

| コマンド | 動作 |
| --- | --- |
| `npm run dev` | `remotion studio` でプレビュー用の開発サーバーを起動 |
| `npm start` | `remotion preview` で同じ Studio を起動 |
| `npm run build` | `remotion bundle` でレンダリング用のバンドルを `build/` に生成。MP4 の出力には上記の `render` を使用 |
| `npm run lint` | `eslint src` を実行し、成功した場合に `tsc` で型チェック |
| `npm run upgrade` | `remotion upgrade` で Remotion 関連パッケージを更新 |

## 主なディレクトリとファイル

| パス | 役割 |
| --- | --- |
| [src/index.ts](src/index.ts) | `registerRoot()` でルートコンポーネントを登録するエントリーポイント |
| [src/Root.tsx](src/Root.tsx) | 各コンポジションの ID、コンポーネント、解像度、fps、フレーム数、初期プロパティを定義 |
| [src/](src/) | 作品別の TSX、映像エフェクト、スタイル。サンプルは `HelloWorld/`、影絵のシーンは `Kagee_Short/` |
| [src/components/](src/components/) | テロップ、オーバーレイ、ビジュアライザーなどの表示部品 |
| [src/data/](src/data/) | 字幕、歌詞、タイミング、設定データとデータ変換用の Python スクリプト |
| [public/](public/) | 実行時に読み込む静的ファイル。同期用 JSON や `subtitles/` の SRT、ローカルで用意する素材 |
| [Kagee_Short/](Kagee_Short/) | 影絵ショートの制作記録 |
| [remotion.config.ts](remotion.config.ts) | CLI の中間フレーム形式（JPEG）、出力の上書き、Tailwind CSS v4 の設定 |
| `out/` | 上記の書き出し例で使う出力先（Git 管理外） |

## 参考資料とライセンス

基本操作は [Remotion の公式ガイド](https://www.remotion.dev/docs/the-fundamentals) を参照してください。プロジェクトの `package.json` では `private: true`、`license: UNLICENSED` を指定しています。Remotion の利用には組織によって企業向けライセンスが必要です。[Remotion のライセンス条項](https://github.com/remotion-dev/remotion/blob/main/LICENSE.md)
