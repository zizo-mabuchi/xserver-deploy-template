# xserver-deploy-template

Xserver の指定サブディレクトリへ Vite/React 等の SPA を自動デプロイする GitHub Actions ワークフローのテンプレート。

## 何ができるか

- `main` ブランチへの push をトリガーに自動ビルド & FTPS アップロード
- Xserver 内の特定サブディレクトリ（例：`/kochi/`）にだけ書き込む安全運用
- WordPress などサーバー側で温存したいディレクトリは `exclude` で保護
- 1 つの Xserver 契約に複数プロジェクトを並べて運用可能

## 構成イメージ

```
[GitHub: project-A repo]   ──push─→  GitHub Actions  ──FTPS─→  /xs742091.xsrv.jp/public_html/project-a/
[GitHub: project-B repo]   ──push─→  GitHub Actions  ──FTPS─→  /xs742091.xsrv.jp/public_html/project-b/
[GitHub: project-C repo]   ──push─→  GitHub Actions  ──FTPS─→  /xs742091.xsrv.jp/public_html/project-c/
```

各プロジェクトは独立したサブFTPアカウントで自分のディレクトリのみ書き込み権限。事故時の被害を局所化。

## 使い方

### 1. プロジェクト側に workflow をコピー

このリポジトリの `.github/workflows/deploy.yml` を、自分のプロジェクトリポジトリの **`.github/workflows/deploy-xserver.yml`** としてコピー。

```bash
mkdir -p .github/workflows
curl -o .github/workflows/deploy-xserver.yml \
  https://raw.githubusercontent.com/zizo-mabuchi/xserver-deploy-template/main/.github/workflows/deploy.yml
```

### 2. プロジェクト固有の値を 4 箇所カスタマイズ

`deploy-xserver.yml` 内の **★** マーク 4 箇所を確認：

| マーク箇所 | 内容 | 例 |
|------|------|-----|
| `env.VITE_WP_API_URL` | ビルド時に必要な環境変数（プロジェクトに応じて増減） | `https://xs742091.xsrv.jp/kochi/wp/wp-json` |
| `local-dir` | アップロード対象のローカルパス | `./dist/` |
| `server-dir` | サーバー側の配置先（サブFTPの制限内） | `./` |
| `exclude` | サーバー側で温存したいディレクトリ | `wp/**`, `wp/` |

### 3. Xserver サブFTP アカウントを作成（プロジェクトごと）

セキュリティのためプロジェクトごとに専用サブFTPを作成する。

#### 手順

1. Xserver サーバーパネル → 「FTP → サブFTPアカウント設定」
2. ドメインを選択して「サブFTPアカウントの追加」タブ
3. 以下で入力：
   - **FTPユーザーID**：プロジェクト名 + `-deploy` 推奨（例：`kochi-deploy`）
   - **パスワード**：自動生成または16文字以上のランダム文字列
   - **接続先ディレクトリ**：プロジェクトの配置先を **必ず指定**（例：`xs742091.xsrv.jp/public_html/kochi`）
   - **メモ**：`GitHub Actions auto deploy for ○○ project`
4. 完了画面のパスワードを安全な場所に控える（このパスワードは後で参照不可）

⚠️ **接続先ディレクトリを空欄にしないこと**。空欄だとサーバー全体に書き込み可能になり、他プロジェクトを破壊するリスクが発生。

### 4. GitHub Secrets に認証情報を登録

プロジェクトリポジトリの「Settings → Secrets and variables → Actions」で以下 4 つを登録：

| Secret 名 | 値の例 | 説明 |
|-----------|--------|------|
| `FTP_SERVER` | `sv17044.xserver.jp` | サブFTP作成時に表示された FTPサーバー名 |
| `FTP_USERNAME` | `kochi-deploy@xs742091.xsrv.jp` | 完全形のユーザー名（@以降を含む） |
| `FTP_PASSWORD` | （手で控えたパスワード） | サブFTP作成時のパスワード |
| `VITE_WP_API_URL` | `https://xs742091.xsrv.jp/kochi/wp/wp-json` | ビルド時に埋め込む API URL |

⚠️ Secret 値はワンウェイ。登録後は表示も編集もできず、変更したい場合は削除して再登録。

### 5. 動作テスト

```bash
# プロジェクトに何か小さな変更をコミット & push
git add .
git commit -m "Test xserver-deploy"
git push origin main
```

GitHub の「Actions」タブでワークフローの実行状況を確認。緑の ✅ なら成功。

公開先 URL（例：`https://xs742091.xsrv.jp/kochi/`）でビルド成果物が更新されているか確認。

## カスタマイズ例

### Vite 以外（Next.js static export）

```yaml
- name: Build
  run: |
    npm run build
    npm run export
- name: Deploy
  with:
    local-dir: ./out/  # Next.js の export 先
```

### 環境変数を追加

```yaml
env:
  VITE_WP_API_URL: ${{ secrets.VITE_WP_API_URL }}
  VITE_GA_ID: ${{ secrets.VITE_GA_ID }}
  VITE_API_KEY: ${{ secrets.VITE_API_KEY }}
```

### WordPress を使わないプロジェクト（exclude を緩める）

```yaml
exclude: |
  **/.git*
  **/.git*/**
  **/node_modules/**
  **/.DS_Store
```

## トラブルシューティング

| 症状 | 原因と対処 |
|------|-----------|
| `ECONNREFUSED` | FTP_SERVER が間違っている。Xserver の FTP情報メールで再確認 |
| `530 Login incorrect` | FTP_USERNAME か FTP_PASSWORD が間違っている。@以降の付け忘れに注意 |
| デプロイ後 404 | local-dir と server-dir のパス指定を再確認 |
| WordPress が消えた | `exclude` で `wp/**` `wp/` を保護していなかった可能性。`dangerous-clean-slate: false` も確認 |
| ビルドエラー | Secrets の VITE_* が未登録 or 空。Actions ログで「undefined」になっていないかチェック |
| `protocol: ftps` で動かない | プランによっては `ftp` (平文) しか使えない。最終手段で protocol を `ftp` に変更 |

## ライセンス

MIT
