---
title: 制限付き認証のドメインの適用
description: Adobe Admin Consoleでのドメインの適用について説明します。 組織のメールドメインをID プロバイダーに制限し、Adobe IDの個人用の作成を防ぎます。
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T09:42:51.241Z'
TQID: 'https://experienceleague.adobe.com/KJXHYkAi-FAPea2M5Qdq-ketR53WBAnzT5--tbvzupE'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 7a975ad758a9385977470ea96d2ff3079e94cc16
workflow-type: tm+mt
source-wordcount: '380'
ht-degree: 0%
---

# 制限付き認証のドメインの適用

ドメインの適用により、組織のメールアドレスは、組織がAdobe Admin Consoleで管理するID システムに制限されます。 ドメインの適用機能を利用すれば、管理者は業務用メールによるAdobe IDの個人アカウントの作成を停止でき、これにより組織の管理と可視性が強化され、セキュリティリスクを軽減できます。

## ドメイン制限の利点

ドメインの適用には、次のような利点があります。

- **新しいAdobe ID アカウントの作成をブロック：**&#x200B;会社の電子メールを使用する個人アカウントを制限します。
- **一貫したサインインワークフローを作成する：**&#x200B;組織のID プロバイダーを通じてすべてのサインインを送信します。
- **ユーザーアカウントとプロファイルの制限：** シャドウと重複アカウントを削除します。
- **エンドユーザー間のコラボレーションを改善：** アセットの共有を管理環境内で維持します。
- **個人用ソフトウェアの購入をブロック：**&#x200B;会社の電子メールで行われた不正購入を停止します。

## ドメインの適用の管理

新しく作成されたエンタープライズディレクトリとフェデレーションディレクトリでは、デフォルトでドメインの適用がオンになっています。 管理者は、ドメインの適用を使用して、次のことを行うことができます。

- 組織所有ドメインでのAdobe ID アカウントの作成を制限します。
- 既存のAdobe ID ユーザーをEnterprise IDまたはFederated ID アカウントに移行します。ライセンスとストレージへのアクセスに安全なログインが必要です。
- 強制ドメインにAdobe ID アカウントを持つユーザーのレポートを生成します。
- 既存のAdobe ID アカウントに個人用メールアドレスへの変更を求める。

## ドメインの適用のベストプラクティス

組織の認証およびセキュリティ要件に合わせて、ドメインとディレクトリを設定します。

**ドメインをディレクトリにリンク：** ドメイン上のユーザーがアカウントを作成したり、個人目的で組織の電子メールを使用したりするのを停止するには、[&#x200B; ドメインの適用が有効になっているディレクトリにドメインをリンクします](https://helpx.adobe.com/jp/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html)。

**ドメインを別のディレクトリに転送：** 1つ以上のドメインで組織の電子メールを個人的に使用できるようにするには、[&#x200B; ドメインを1つのターゲットディレクトリ &#x200B;](https://helpx.adobe.com/jp/business/enterprise/directories-domains-access/directories-and-domains/move-domains-across-directories.html)に転送し、そのディレクトリのドメインの適用をオフにします。

**アカウントの自動作成を許可：** ユーザーが電子メールアドレスのみでFederated IDを作成できるようにするには、ドメインの適用と[&#x200B; アカウントの自動作成](https://helpx.adobe.com/jp/business/enterprise/directories-domains-access/directories-and-domains/enable-automatic-account-creation.html)の両方を有効にします。
