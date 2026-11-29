# 変更履歴

`lg_toolkit` のテンプレート、共通部品、サンプルと、その利用方法に関する主要な変更を新しい順に記録します。現行の使い方は [README.md](README.md) を参照してください。

既存のタグ・GitHub Releasesに対応する版がない履歴は、`main` への取り込み日（日本時間）で記録します。今後も主要な変更を取り込む際に、利用者への影響と参照先をこの文書に追記します。

## 2026-11-27

- 自作成果物にMITライセンスを付与し、適用範囲をREADMEに明記しました。`reference/` は権利確認が済むまでMITの対象外です。 [PR #4](https://github.com/YanTKYS/lg_toolkit/pull/4)・[Issue #3](https://github.com/YanTKYS/lg_toolkit/issues/3)
- Web・PowerShellのテンプレート各ファイルにMITライセンス全文を同梱しました。コピー・配布時は全文コメントを保持し、省略する場合は `LICENSE` 全文を同梱します。 [PR #4](https://github.com/YanTKYS/lg_toolkit/pull/4)

## 2026-05-07

- 共通部品を追加する際の命名を `lgtoolkit.js`、`lgtoolkit.css`、`lgtoolkit.psm1` に統一しました。個別テンプレートでは `script.js`、`style.css`、`main.ps1` などの名前を引き続き使えます。 [PR #2](https://github.com/YanTKYS/lg_toolkit/pull/2)

## 2026-05-05

- 外部依存なしで使える静的Webテンプレートと、`-DryRun`、ログ出力、例外処理、終了コードの基本を備えたPowerShellテンプレートを追加しました。テンプレートをコピーして、コピー先でツール固有の処理を実装する利用方法をREADMEに記載しました。 [PR #1](https://github.com/YanTKYS/lg_toolkit/pull/1)
- C#のコンソール／WinFormsと利用例のディレクトリを、READMEのみのプレースホルダとして追加しました。 [PR #1](https://github.com/YanTKYS/lg_toolkit/pull/1)
