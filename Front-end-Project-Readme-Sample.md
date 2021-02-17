サンプルサイトのプロジェクト

- [環境一覧](#環境一覧)
- [使用技術](#使用技術)
- [コマンド一覧](#コマンド一覧)
- [主要ディレクトリ構成](#主要ディレクトリ構成)
- [設計および実装の方針](#設計および実装の方針)
- [コーディングルール](#コーディングルール)
  - [アノテーションコメント](#アノテーションコメント)
  - [テスト](#テスト)
  - [コンポーネントカタログ](#コンポーネントカタログ)

# 環境一覧
- 本番環境：https://example.com/
- ステージング環境：https://staging.example.com/
- 開発環境：https://develop.example.com/

# 使用技術
- フレームワーク: [Next.js](https://nextjs.org/) ([React](https://ja.reactjs.org/))
- 静的型付け: [TypeScript](https://www.typescriptlang.org/)
- PWA: [next-pwa](https://github.com/shadowwalker/next-pwa)
- スタイリング: [CSS Modules](https://github.com/css-modules/css-modules) + [SASS](https://sass-lang.com/)
- 状態管理: [Recoil](https://recoiljs.org/)
- Lint＆フォーマッター: [EditorConfig](https://editorconfig.org/) + [ESLint](https://eslint.org/) + [Prettier](https://prettier.io/)
- テスト: [Jest](https://jestjs.io/ja/) + [React Testing Library](https://testing-library.com/) + [Cypress](https://www.cypress.io/)
- コンポーネントカタログ: [Stroybook](https://storybook.js.org/) ([StoryShots](https://github.com/storybookjs/storybook/tree/master/addons/storyshots) を含む)
- フックスプリクト: [lint-staged](https://github.com/okonet/lint-staged) + [husky](https://typicode.github.io/husky/#/)

# コマンド一覧
```sh
# インストール
npm ci

# 開発サーバの起動
npm run dev

# ビルド
npm run build
```

# 主要ディレクトリ構成
```sh
|- dist  # ビルド時の出力
|- public  # 静的ファイル
|- src |- pages  # ページコンポーネント
       |- component |- common  # ユニークなコンポーネント（ヘッダーやメニューなど）
                    |- modules  # 共有コンポーネント
                    |- pages  # ページ固有のコンポーネント
```

# 設計および実装の方針
- 分かりやすくする
  - 基本はフレームワークやライブラリ等の公式ドキュメントの記載にならう
  - ルールに沿わないことや複雑な箇所はコメントを追加する
  - 処理を追えるようにする
- 無駄な思考を使わせない
  - 記述を揃える
  - 不要な記述を残さない
  - エラーやワーニングをほっとかない
- 汎用性よりも変更容易性を優先する
  - ひとつのものに責務を負わせ過ぎない
  - コンポーネントやメソッドを大きくしすぎない

# コーディングルール
記載の無いものは各フレームワークおよびモジュール、または、一般的なルールに準ずる  
※揺れが起きる場合は随時相談及び追記していく

- 同一内容の複数形の命名は `list` サフィックスにする
  > 例）`itemList`
- アセットファイル名はケバブケースにする
  > 例）`/assets/images/main-visual.jpg`
- モバイルファーストにスタイリングする

## JavaScript
- 早期リターンはワンライナーにしない
  > 例）
  > ```ts
  > if(flag) {
  >   return
  > }
  > ```

## アノテーションコメント
- TODO: 次期リリースまでに対応すべき箇所
- FIXME: 既知の不具合があり修正すべき箇所
- OPTIMIZE: 最適化が必要な箇所
- HACK: リファクタリングが必要な箇所
- XXX: 正しくないが動作している箇所
- NOTE: 伝えるべき内容がある箇所

※コメントのスコープはできるだけ小さくすること

### TODO アノテーションについて
TODO が残っている場合はリリースできません。  
次期リリース以降で対応しなければいけない機能はチケット化するなどの必要があるため、TODO ではなくてチケットや issue の追加をします。

### NOTE アノテーションについて
基本的には変数名や関数名をわかりやすく命名したり、関数スコープを小さく疎結合にすることによってわかりやすく実装すべきです。ただ、複数の処理がまとまってわかりづらくなったり、他の箇所に影響があったりするなど、読み取りずらい内容になる場合に NOTE アノテーションコメントを追加します。

## テスト
- 表示に関わる箇所はビジュアルリグレッションテストをする
- 単独で動作する共通ユーティリティ関数などはユニットテストをする
- ログインなどの重要かつ通信をともなう箇所は E2E テストをする

## コンポーネントカタログ
- 複数箇所で使う共通コンポーネントに関してストーリファイルを用意する
- デフォルトの状態が複数ある場合は一覧で表示する