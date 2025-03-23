# Project Rules

## Branch Rules

### 削除タイミング
- margeしたら

### Branch命名規則

#### 中央リポジトリ
- main

#### 開発用リポジトリ
- ブランチ名
  - プレフィックス/#issueID
- プレフィックス
  - feature: 機能追加
  - bugfix: 修正全般
  - hotfix: 優先しないといけない不具合修正
  - refactor: リファクタリング
  - documentation: ドキュメントの改善または追加
  - other: その他

## Commit Rules

### Commit Message

#### Prefix

- feat: 新しい機能
- fix: バグの修正
- docs: ドキュメントのみの変更
- style: 空白、フォーマット、セミコロン追加など
- refactor: 仕様に影響がないコード改善(リファクタ)
- perf: パフォーマンス向上関連
- test: テスト関連
- chore: ビルド、補助ツール、ライブラリ関連

## Label Rules

### 0 系
Issue の優先度です

- 0.優先度 (高)
- 0.優先度 (中)
- 0.優先度 (低)

### 1 系
Issue の種別です

- 1.feature
- 1.bugfix
- 1.hotfix
- 1.refactor
- 1.documentation
- 1.other

## Version Rules

セマンティックバージョニングを採用する

### 形式
```:txt
Major.Minor.Patch
```

### VerUpの条件

- Major
  - 互換性のない変更の場合
- Minor
  - 後方互換性があり機能性を追加した場合
- Patch
  - 後方互換性を伴うバグ修正をした場合

