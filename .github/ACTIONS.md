# GitHub Actions の依存関係

Actions のコミットは `.github/workflows/actions.lock` で管理します。
ワークフローにはバージョンタグを記載し、SHA とバージョンコメントの手動同期は行いません。

## 追加・変更時

リポジトリのルートで、公式の GitHub CLI 拡張を実行します。

```sh
gh extension install github/gh-actions-lock
gh actions-lock
gh actions-lock --verify
```

ワークフローと生成された `actions.lock` を同じ PR に含めてください。
ロックファイルは手で編集せず、コミット SHA とリポジトリ ID の差分を確認します。
通常のバージョン更新は Dependabot がワークフローとロックファイルをまとめて更新します。
PR では `Verify actions.lock` が依存関係の網羅性と参照先を検証します。

再利用ワークフローの呼び出し（`jobs.<job_id>.uses`）はロック対象外のため、
追加する場合は完全なコミット SHA で固定してください。
移動したタグなどの更新が必要な場合は、上流の変更を確認してから
`gh actions-lock --relock` を実行します。

詳細は [GitHub のロックファイル運用手順](https://docs.github.com/ja/enterprise-cloud@latest/actions/how-tos/secure-your-work/lock-workflow-dependencies) を参照してください。
