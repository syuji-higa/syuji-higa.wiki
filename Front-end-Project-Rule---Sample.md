- [使用技術](#使用技術)
- [コマンド一覧](#コマンド一覧)
- [主要ディレクトリ構成](#主要ディレクトリ構成)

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
-- dist # ビルド時の出力フォルダ
|- public # 静的ファイルのフォルダ
|- src -- pages # ページコンポーネント
       |- component -- common # ユニークなコンポーネント（ヘッダーやメニューなど）
                    |- modules # 共有コンポーネント
                    |- pages # ページ固有のコンポーネント
```