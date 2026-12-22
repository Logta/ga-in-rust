# GA Prisoner's Dilemma in Rust

遺伝的アルゴリズム（GA）を用いて囚人のジレンマ戦略を進化させるRust実装です。

## 概要

各世代でエージェントが総当たりで囚人のジレンマをプレイします。各エージェントが協力する確率は自身のDNAで決まり、対戦の得点が次の世代の親選びに使われます。

## 主な特徴

- 🧬 遺伝的アルゴリズムによる戦略進化
- 🎮 囚人のジレンマゲームの実装
- 📊 世代ごとの進化過程を可視化
- ⚡ 高速なRust実装
- 🛠 カスタマイズ可能なパラメータ

## セットアップ

### 前提条件

- [mise](https://mise.jdx.dev/)がインストールされていること
- Git

### インストール

```bash
# リポジトリのクローン
git clone https://github.com/Logta/ga-in-rust.git
cd ga-in-rust

# mise環境の初期化
mise trust
mise install
```

## 使い方

### 基本的な実行

```bash
# 開発モードで実行
mise run dev

# リリースビルドで実行（高速）
mise run build
./target/release/ga-sim --help
./target/release/ga-sim --generations 2 --report-interval 1
```

### 開発コマンド

```bash
# コードチェック（全項目）
mise run all

# 個別のチェック
mise run fmt      # コードフォーマット
mise run check    # 型チェック
mise run lint     # Clippyによる静的解析
mise run test     # テスト実行

# 開発支援
mise run watch    # ファイル変更時に自動実行
mise run doc      # ドキュメント生成
```

### 利用可能なコマンド一覧

```bash
mise tasks
```

## プロジェクト構造

```
ga-in-rust/
├── src/
│   ├── main.rs                   # ga-sim のエントリーポイント
│   ├── lib.rs                    # ライブラリルート
│   ├── core/types.rs             # 基本型とデフォルト値
│   ├── domain/simulation.rs      # シミュレーションの実行と結果の出力
│   ├── engine/                   # 選択・交叉などの汎用部品
│   ├── ga/algorithm.rs           # 親の選択と次世代の生成
│   ├── infrastructure/config.rs  # 設定の構築と検証
│   ├── interface/cli.rs          # コマンドライン引数とヘルプ
│   ├── models/                   # ゲームとエージェント
│   └── strategies/utils.rs       # 対戦時の行動選択と得点計算
├── Cargo.toml                    # Rust依存関係
└── .mise.toml                    # mise設定（タスク定義）
```

## パラメータ設定

コマンドライン引数で実行ごとに設定を変更できます。省略した引数には [src/core/types.rs](src/core/types.rs) の `DEFAULT_*` 定数が使われます。

| 引数 | デフォルト値 | 説明 |
|-----------|------------|------|
| `-g`, `--generations` | 50,000 | 実行する世代数 |
| `-p`, `--population` | 20 | エージェント数 |
| `-m`, `--mutation-rate` | 0.01 | 突然変異率（0〜1） |
| `-d`, `--dna-length` | 6 | DNAのビット数 |
| `-r`, `--report-interval` | 5,000 | レポートを出力する間隔（世代数） |
| `-e`, `--elite-size` | 2 | エリート数（エージェント数未満）。現在のCLIでは設定の検証にのみ使用 |

## アルゴリズムの仕組み

### 戦略の表現

DNAは `0` と `1` の列です。CLIで使う [`RouletteSelectionStrategy`](src/strategies/utils.rs) では、DNAに占める `1` の割合がそのまま協力する確率になります。対戦ごとに協力か裏切りかを抽選し、過去の対戦履歴は参照しません。

例えば `110100` と `000111` はどちらも6ビット中3ビットが `1` なので、協力する確率は50%です。

### 進化プロセス

1. **評価**: 全エージェントが総当たり戦を行い、得点を獲得
2. **選択**: ルーレット選択により高得点エージェントが優先的に選ばれる
3. **交叉**: 選ばれた親から新しい子を生成
4. **突然変異**: 一定確率でDNAをランダムに変更
5. **世代交代**: 新しい世代で1から繰り返し

## トラブルシューティング

### ビルドエラーが発生する場合

```bash
# キャッシュクリア
mise run clean

# 依存関係の更新
mise run update
```

### パフォーマンスを改善したい場合

```bash
# リリースビルドを使用
mise run build
./target/release/ga-sim
```

## 開発に参加する

1. このリポジトリをフォーク
2. 機能ブランチを作成 (`git checkout -b feature/amazing-feature`)
3. 変更をコミット (`git commit -m 'Add amazing feature'`)
4. ブランチにプッシュ (`git push origin feature/amazing-feature`)
5. プルリクエストを作成

### 開発前のチェック

```bash
# 全チェックを実行
mise run all
```

## ライセンス

MITライセンス - 詳細は[LICENSE](LICENSE)ファイルを参照してください。

## 作者

- Logta (takenobu15@gmail.com)

## 参考資料

- [遺伝的アルゴリズムについて](https://ja.wikipedia.org/wiki/遺伝的アルゴリズム)
- [囚人のジレンマ](https://ja.wikipedia.org/wiki/囚人のジレンマ)
- [Rust公式ドキュメント](https://doc.rust-lang.org/)
