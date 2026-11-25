# SharePoint・GHA接続設定

1. Entraのアプリ登録にMicrosoft Graphのアプリケーション権限 `Sites.Selected` を追加し、管理者同意を付与。
2. 対象SharePointサイトへのアプリの `write` 許可を管理者に依頼。
3. アプリのフェデレーション資格情報に、GitHubリポジトリのデフォルトブランチを登録。GitHub Environmentを使う場合はそのEnvironmentを登録。
4. GitHubの **Settings → Secrets and variables → Actions** に以下を設定。

| 登録先 | 名前 |
| --- | --- |
| Secrets | `SAKURA_MAIL_HOST`、`SAKURA_MAIL_USERNAME`、`SAKURA_MAIL_PASSWORD` |
| Secrets | `GEMINI_API_KEY`、`TEAMS_WEBHOOK_URL` |
| Secrets | `AZURE_CLIENT_ID`、`AZURE_TENANT_ID` |
| Variables | `SHAREPOINT_DRIVE_ID`、`SHAREPOINT_FOLDER_ID` |

5. `SHAREPOINT_FOLDER_ID` が指す親フォルダの下に `sales-analyze/` を作成し、UTF-8の `engineers.md`・`priority_rules.md` を配置。
6. `sales-analyze/reports/` にレポート閲覧者の閲覧権限を設定。一時データの `sales-analyze/temporary-runs/` は運用担当者に閲覧を限定。
7. **SharePoint保存・Teams通知テスト** を実行し、Teamsのリンクからレポートを確認。

クライアントシークレット・AzureサブスクリプションIDは不要。GHAでは `.env` を作成しません。

## 保存先と既存データの移行

GHAの `SHAREPOINT_FOLDER_ID` とローカルの `FOLDER_ID` は、`sales-analyze/` の親フォルダのIDを指定します。各処理はその下の `sales-analyze/` を共通の保存先として使い、フォルダがなければ作成します。

```text
指定した親フォルダ/
└─ sales-analyze/
   ├─ engineers.md
   ├─ priority_rules.md
   ├─ 対象者スキルシート/
   ├─ reports/
   ├─ temporary-runs/
   └─ run-state/
```

既存環境ではワークフローの実行を止め、上記のファイル・フォルダを親フォルダ直下から `sales-analyze/` へ移動してから再開してください。フォルダIDの設定変更は不要です。自動移行は行いません。`temporary-runs/` と `run-state/` も移すことで、保存済み実行の再開・前回実行時間・共有キャッシュを引き継ぎます。移動後は閲覧権限と既存のTeams通知リンクを確認してください。

## ダウンロード先で401になる場合

Graphのファイル取得が別ホストへ転送された後に401になる場合、Graphの `contentStream` による直接取得へ自動的に切り替えます。転送先URLに認証情報が含まれない環境での回避策です。Graph自体の401やアップロードには適用しません。

この回避策は [Microsoft Graph beta API](https://learn.microsoft.com/en-us/graph/api/driveitem-get-contentstream?view=graph-rest-beta) に依存します。beta APIは変更される可能性があり、Microsoftは本番利用をサポートしていません。
