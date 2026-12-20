# AWS & Infrastructure Study Notes / AWS・インフラ学習ログ

Learning log documenting my transition from CAD/CAM engineering to Cloud / Infrastructure Engineering, focusing on AWS (SAA) and networking fundamentals.  
CAD/CAMエンジニアからクラウド・インフラエンジニアへの移行に向け、AWS（SAA）やネットワーク基礎を学習している記録です。

## 1. AWS Fundamentals & Account Security / AWS基礎・アカウントセキュリティ
- Activated AWS Free Tier and secured the Root account with MFA  
  AWS無料枠を有効化し、RootアカウントにMFAを設定してセキュリティを強化
- Created a dedicated IAM admin user for daily hands-on labs (applying the principle of least privilege)  
  日常のハンズオン用にIAM管理者ユーザーを別途作成し、Rootアカウントと分離
- Verified IAM permission boundaries using isolated multi-session browser environments  
  複数ブラウザ（マルチセッション）を使い分け、権限やセッションの挙動を確認

## 2. Networking Foundations / ネットワーク基礎（学習中）
- IPv4 addressing, CIDR notation, and subnetting calculations *(detailed notes to be added in a separate file)*  
  IPv4アドレス、CIDR表記、サブネット計算（※詳細ノートは別ファイルで整理予定）

## 3. Next Hands-on Labs / 今後の学習・ハンズオン予定
- Launch an EC2 instance and verify basic connectivity (SSH / Security Groups)  
  EC2インスタンスの起動と疎通確認（SSH・セキュリティグループ設定）
- Build and understand basic VPC networking (Public/Private Subnets, Route Tables, Internet Gateway)  
  VPCの基本構成（サブネット、ルートテーブル、インターネットゲートウェイ）の構築
