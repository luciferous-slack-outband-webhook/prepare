# AWS GitHub Actions Terraform Prepare Template

このCloudFormationテンプレートは、GitHub ActionsからAWSアカウントへのセキュアな継続的デプロイメントに必要な基本的なAWSインフラストラクチャを構築します。

再利用性を重視して設計されており、GitHubのテンプレートリポジトリ機能を使用して複数のプロジェクトに簡単にデプロイできます。

開始するには、Makefile内でCloudFormationスタック名とGitHub組織名を設定してください。


## デプロイ方法

### リソースの作成

#### 前提条件

- AWS CLIのインストール
- SAM CLIのインストール
- 適切な権限を付与されたAWSへのアクセス権（IAM UserやIAM Roleなど）

#### 手順

1. **Makefileの設定**
   
   `Makefile`を編集し、以下の変数を更新してください：
   ```makefile
   stack_name:="<Stack Name>"
   github_organization_name:="<Github Organization Name>"
   ```

2. **スタックのデプロイ**
   
   デプロイコマンドを実行してください：
   ```bash
   make deploy
   ```

### リソースの情報を取得

デプロイした後で必要な値を確認したいときには、以下のコマンドでGitHub Actionsの設定に必要な情報を取得できます：

```bash
make describe
```

実行結果の例：

```json
[
    {
        "OutputKey": "BucketNameTerraformStates",
        "OutputValue": "your-stack-name-bucketterraformstates-xxxxxxxxx"
    },
    {
        "OutputKey": "RoleArnGithubActionsAdministrator",
        "OutputValue": "arn:aws:iam::123456789012:role/your-stack-name-RoleGithubActionsAdministrator-xxxxxxxxx"
    }
]
```

- `BucketNameTerraformStates`: Terraformステートファイルの保存先S3バケット名
- `RoleArnGithubActionsAdministrator`: GitHub Actionsが使用するIAMロールのARN

これらの値をGitHub Actionsワークフローで環境変数やシークレットとして設定してください。

## CloudFormation Template詳細

### Parameters

このテンプレートは以下のパラメータを使用します：

- **`PrefixGitHubRepository`** (String)
  - GitHub Actionsからのアクセスを許可するGitHubリポジトリのプレフィックス
  - 通常は `organization-name/*` または `user-name/*` の形式で指定
  - このパラメータはMakefileの `github_organization_name` 変数から自動的に `/*` が付加されて渡されます

### Resources

このテンプレートは以下のAWSリソースを作成します：

- **`OidcProviderGitHub`** (AWS::IAM::OIDCProvider)
  - GitHub ActionsにおいてOIDCでAssume Roleするためのリソース

- **`RoleGithubActionsAdministrator`** (AWS::IAM::Role)
  - GitHub Actions内でOIDCを使ってAssume Roleする対象となるIAM Roleです

- **`BucketTerraformStates`** (AWS::S3::Bucket)
  - TerraformのS3 Backend用に使用するS3 Bucket

