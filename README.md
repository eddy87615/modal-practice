# learning-corporate-contact
## About
- ありがちなモーダルレイアウト + ありがちだけどちょっとテクいレイアウトの実装

## 課題要件
- [課題チケット（テンプレ）](https://bitadev.backlog.jp/view/TD-906)

## 開発関連
- 依存関係の解決
```shell
$ yarn
```

- 開発用サーバの立上げ
```shell
$ yarn dev
```

### ブランチ運用
1. `main` ブランチから `task/hoge/main` ブランチを切る
2. `task/hoge/main` ブランチから `task/hoge/feature` ブランチを切る
    - ブランチを細分化する場合は `task/hoge/feature1`, `task/hoge/feature2` ... 等も可
        - 作業者が管理できれば何でも
3. レビューを出す際は `task/hoge/feature` into `task/hoge/main` の形式で PULL REQUEST を作成して、メンターへレビューを依頼する

\* ブランチ名の `hoge` は作業者の bitA メールアドレスの `@` より前を指定する

ex) 作業者が `shogo_akimoto@bita.jp` の場合、作成するブランチは以下の2つとなる
- `task/shogo_akimoto/main` ( merge 先 )
- `task/shogo_akimoto/feature` ( 作業ブランチ )

#### コミットメッセージルール
- [Semantic Commit Messages](https://gist.github.com/joshbuchea/6f47e86d2510bce28f8e7f42ae84c716) を用いてください

### コードチェック・テスト
| script 名 | description |
| --- | --- |
| check-code | lint, spell-check を並列で実行する |
| lint | eslint, stylelint を並列で実行する |
| fix | eslint, prettier, stylelint 等で可能な限り自動で修正する |
| spell-check | タイポチェック |

## 補足
- [bitA コーポレートサイトの問い合わせフォーム](https://bita.jp/contact/) を **ベース** に課題向けに調整しています
    - オリジナル画面にはない項目がある
    - デザインや、レスポンシブ等見た目に関する仕様が異なる
    - 必須項目が異なる
- eslint のルールはかなり厳しく設定しているので、エラーが解消できない場合はメンターやリーダー等に相談して解消しましょう
# modal-practice
# modal-practice
