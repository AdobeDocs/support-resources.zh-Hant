---
title: 受限驗證的網域強制執行
description: 瞭解Adobe Admin Console中的網域執行。 限制將組織電子郵件網域傳送給您的身分提供者，並防止建立個人Adobe ID。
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

# 受限驗證的網域強制執行

網域執行將組織電子郵件地址限製為組織在Adobe Admin Console中管理的身分系統。 透過網域強制執行，管理員可以阻止使用者使用工作電子郵件建立個人Adobe ID帳戶，這可以讓組織擁有更多控制和可見度，並降低安全性風險。

## 限制網域的好處

網域強制提供幾個優點：

- **封鎖建立新的Adobe ID帳戶：**&#x200B;限制使用公司電子郵件的個人帳戶。
- **建立一致的登入工作流程：**&#x200B;透過組織的身分提供者傳送所有登入。
- **限制使用者帳戶和設定檔：**&#x200B;移除陰影和重複的帳戶。
- **改善使用者間的共同作業：**&#x200B;在受管理的環境中保留資產共用。
- **封鎖購買供個人使用的軟體：**&#x200B;停止使用公司電子郵件進行未經授權的購買。

## 管理網域執行

新建立的Enterprise和Federated目錄預設會開啟網域強制功能。 管理員可以使用網域強制來：

- 限制在組織擁有的網域上建立Adobe ID帳戶。
- 將現有的Adobe ID使用者移至Enterprise ID或Federated ID帳戶，這些帳戶需要安全登入才能存取授權和儲存空間。
- 產生在強制網域上擁有Adobe ID帳戶的使用者報表。
- 需要現有的Adobe ID帳戶才能變更為個人電子郵件地址。

## 網域執行最佳實務

設定網域和目錄，以符合組織的驗證和安全要求。

**將網域連結到目錄：**&#x200B;若要阻止網域上的使用者建立帳戶或使用組織電子郵件做為個人用途，[將網域連結到已啟用網域強制的目錄](https://helpx.adobe.com/tw/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html)。

**將網域傳輸至其他目錄：**&#x200B;若要允許個人在一或多個網域上使用組織電子郵件，請[將網域傳輸至一個目標目錄](https://helpx.adobe.com/tw/business/enterprise/directories-domains-access/directories-and-domains/move-domains-across-directories.html)，然後關閉該目錄的網域強制執行。

**允許自動建立帳戶：**&#x200B;若要讓使用者建立只有電子郵件地址的Federated ID，請同時啟用網域強制和[自動建立帳戶](https://helpx.adobe.com/tw/business/enterprise/directories-domains-access/directories-and-domains/enable-automatic-account-creation.html)。
