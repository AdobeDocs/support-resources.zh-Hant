---
title: 同盟來賓存取
description: 瞭解Adobe Admin Console中的同盟訪客存取。 將外部合作夥伴作為同盟使用者加入，與員工具有相同的SSO和安全控制。
feature-set: Experience Cloud Services
solution: Admin Console
feature: Admin Console
autotag-review: '2026-12-11T10:23:02.129Z'
TQID: 'https://experienceleague.adobe.com/IXPVSfoTTk-cBljyMDP0bkMvr9xWejDa7Id-Ixd92Lc'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: dab36b01-8bfa-48f3-8392-626455a058e6
    internal-label: Experience Cloud services
subfeature_v2:
  - id: d27b1945-f442-4607-91bd-537a0b16e687
    internal-label: Assets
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
source-git-commit: bd060635b1d1a3614baaac3b34f3aac019048872
workflow-type: tm+mt
source-wordcount: '1995'
ht-degree: 1%
---

# 同盟來賓存取

同盟訪客存取可讓企業管理員在Adobe Admin Console中載入外部機構、供應商和顧問人員，並使用適用於內部員工的相同SSO和安全性標準。

>[ !I重要]
>
>同盟訪客存取僅適用於直接從Adobe購買企業計畫且至少擁有一個Active Federated目錄的組織。 如果組織符合這些條件，但Admin Console中缺少該功能，請聯絡[Adobe支援](https://adminconsole.adobe.com/support)。

## 概覽

建立Federated ID使用者先前需要擁有電子郵件網域。 該要求阻止了使用者在外部網域上線，包括無法宣告的個人電子郵件網域和其他組織宣告的網域。

透過同盟訪客存取，管理員可將任何電子郵件地址的使用者新增為組織的同盟使用者。 然後，內部員工和外部合作夥伴會以相同的方式執行SSO。 此功能支援有限的產品集。 請參閱[支援的產品](#supported-products)。

## 支援的產品

同盟來賓只能指派下列產品：

- AEM Assets as a Cloud Service
- AEM Sites
- Adobe Express
- GenStudio
- Workfront

將任何其他產品指派給同盟來賓[失敗，未使用授權](https://helpx.adobe.com/tw/business/enterprise/products-entitlements/manage-products/assign-products.html)。 若要給予外部合作夥伴其他產品，請使用提供適當授權權利的[替代上線方法](https://helpx.adobe.com/tw/business/enterprise/users/users-and-groups/manage-users-individually.html)。

## 同盟訪客存取的優點

同盟訪客存取提供下列優點：

- **緊密合作。** 外部合作夥伴可順利存取Adobe工具。
- **統一安全性。** 管理員會對所有使用者強制執行一致的SSO和驗證原則。
- **營運效率。** 我們不再需要使用讓廠商入門的因應措施。
- **控制的存取。** 同盟來賓帳戶與內部帳戶保持隔離，因此權益和資產保持獨立。

## 業務案例和使用案例

同盟訪客存取適合依賴外部專業知識的組織，例如與代理商合作的行銷團隊、僱用顧問的IT部門，以及跨組織合作的公司。

考慮來自vendor.com的承包商，他加入公司進行短期專案。 以前，公司只能透過承包商僱主控制的現有同盟帳戶來吸引承包商。 透過同盟來賓存取，公司會將約聘人員新增為自己目錄中的同盟來賓。 承包商透過公司SSO登入，以使用Workfront或AEM Assets等應用程式，而不需要公司網域的電子郵件地址。

訪客帳戶獨立於僱主帳戶，擁有個別的權益和資產。 承包商可以使用帳戶切換器，在兩個帳戶之間切換。 每個交換器都需要登出並使用其他帳戶的登入方法重新驗證。 兩個組織都無法檢視對方的帳戶，且僱主不需要進行任何變更。

## 同盟來賓帳戶

同盟來賓是Federated ID帳戶型別的變體，可支援企業未擁有或宣告的電子郵件網域。 管理員可以將外部合作夥伴載入同盟目錄，並透過組織身分提供者(IdP)驗證他們。

每個同盟來賓帳戶的範圍限定於建立該帳戶的組織，並具有其自己的權益、資產和同盟。 與其他組織內使用相同電子郵件地址的任何其他帳戶不同。

## 網域管理

管理員會在[Admin Console](https://adminconsole.adobe.com/)的&#x200B;**[!UICONTROL 訪客網域]**&#x200B;索引標籤上新增外部網域。 訪客網域不需要擁有權證明，而且可新增可宣告和不可宣告網域。 申請網域的擁有者可控制其他組織是否可以使用其網域作為訪客網域。

依預設，所有宣告的網域都允許使用訪客網域。 當網域擁有者封鎖使用時，其他組織無法將網域新增為訪客網域，也無法用它建立新的同盟訪客。 除非擁有者允許再次使用，否則該網域上的現有同盟來賓無法登入。

### 新增來賓網域

將來賓網域新增到同盟目錄，以便該網域上的使用者可以載入為同盟來賓。

1. 登入[Admin Console](https://adminconsole.adobe.com/)並移至&#x200B;**[!UICONTROL 設定]**。
1. 從&#x200B;**[!UICONTROL 目錄]**&#x200B;清單中，開啟要新增客體網域的目錄。
1. 開啟&#x200B;**[!UICONTROL 訪客網域]**&#x200B;索引標籤並新增網域。

### 檢閱訪客網域使用情形

網域擁有者可檢視哪些組織使用其宣告的網域作為訪客網域。 訪客網域使用不會影響網域擁有權或擁有者的使用者。

若要檢視哪些組織使用您宣告的網域作為訪客網域：

1. 登入[Admin Console](https://adminconsole.adobe.com/)並移至&#x200B;**[!UICONTROL 設定]** > **[!UICONTROL 身分設定]**。
1. 開啟&#x200B;**[!UICONTROL 網域]**&#x200B;索引標籤。
1. Select **[!UICONTROL 更多選項(...)]**，然後選取&#x200B;**[!UICONTROL 下載Federated Guest Access報告]**。

### 封鎖或允許來賓網域使用

若要封鎖或允許所有組織使用宣告的網域做為客體網域，請連絡[Adobe支援](https://adminconsole.adobe.com/support)。 Adobe會針對每個網域套用變更。

封鎖後，沒有任何組織可以將該網域新增為訪客網域。 已新增網域的組織將無法存取該網域，而且該網域上的現有同盟來賓無法登入。

## 安全性與防護措施

IdP仍會是真相的來源。 外部合作夥伴必須先在組織IdP中擁有帳戶，然後才能作為同盟來賓上線，這反映了如何將員工上線為Federated ID使用者。

首次登入前，每個同盟來賓會完成一次性驗證。 Adobe會傳送驗證代碼給訪客電子郵件地址，而訪客會稽核並同意加入邀請組織。 系統會在初次登入時，提示尚未完成流程的來賓完成此流程。

## 管理體驗

加入同盟來賓映象加入一般同盟使用者：

- **設定網域：**&#x200B;管理員[在Admin Console中設定訪客網域](https://helpx.adobe.com/tw/business/enterprise/directories-domains-access/directories-and-domains/add-domains-to-directories.html)。
- **加入使用者：**&#x200B;加入同盟來賓的方式與加入一般同盟使用者的方式相同。
- **指派產品：**&#x200B;產品是以相同方式[指派](https://helpx.adobe.com/tw/business/enterprise/products-entitlements/manage-products/assign-products.html)，但只能指派[支援的產品](#supported-products)。 不受支援的產品（例如Photoshop）會在不消費授權的情況下失敗。
- **傳送共同作業邀請：**&#x200B;邀請電子郵件包含擁有資產或執行個體的組織名稱，這可在使用者切換設定檔或帳戶時減少混淆。

若要簡化同盟來賓的登入體驗，請考慮提供目錄特定的登入連結。 您可以在Admin Console中找到登入連結：

1. 登入[Admin Console](https://adminconsole.adobe.com/)並移至&#x200B;**[!UICONTROL 設定]** > **[!UICONTROL 身分設定]**。
1. 開啟&#x200B;**[!UICONTROL 訪客網域]**&#x200B;索引標籤。
1. 複製登入連結以與同盟來賓共用。

目錄中的任何使用者都可以使用這些登入連結，無論使用者是否為同盟來賓。

## 一般使用者體驗

首次登入時，同盟來賓會驗證其電子郵件地址並同意加入邀請組織。 之後，他們會透過邀請公司（例如員工）的IdP登入，包括透過IdP啟動的登入。

在標準Adobe登入頁面上輸入電子郵件地址不會開啟同盟來賓帳戶。 請改用[IdP起始的登入](https://helpx.adobe.com/tw/business/enterprise/identity-sso/set-up-identity/idp-initiated-sso-login.html)或管理員的登入連結。

當一個電子郵件地址連結到多個Adobe帳戶時，帳戶切換器會在登入後列出所有帳戶。 與設定檔切換不同，切換帳戶需要重新驗證，因為每個帳戶都有自己的同盟或驗證方法。

## Global Admin Console階層

只有啟用同盟來賓存取的組織才能新增來賓網域。 父級組織新增的訪客網域對階層中的所有子級組織都可見。 擁有的組織可以和階層中的其他組織建立信任關係，以像其他宣告的網域一樣使用網域。

階層中只有一個目錄可以新增指定的訪客網域。 階層以外的組織無法看見或使用這些訪客網域，即使具有信任關係亦然，且其使用者會新增為由Adobe或網域擁有者管理的企業ID。 在多個組織中註冊相同的電子郵件地址時，會建立個別同盟來賓帳戶，因此使用者必須在帳戶之間切換。

## 常見問題

**為什麼我看不到訪客網域索引標籤？**

如果您沒有看到&#x200B;**[!UICONTROL 訪客網域]**&#x200B;標籤，表示您的組織可能沒有資格進行同盟訪客存取。 若要符合資格，您必須直接從Adobe購買企業計畫以及至少一個使用中的同盟目錄。 如果您符合這些條件但仍看不到標籤，請聯絡[Adobe支援](https://adminconsole.adobe.com/support)以要求啟用。

**我可以看到[訪客網域]索引標籤，但無法新增我想要的網域。 發生錯誤嗎？**

您嘗試新增的外部網域在訪客網域新增過程中可能會失敗，原因包括：

* 網域擁有者已封鎖該網域的訪客存取。
* 網域已新增為您組織內目錄中的客體網域。
* 您的網域已由Global Admin Console階層中的其他組織新增為訪客網域。
* 網域無效或不完整。

**如果我已經新增外部合作夥伴到我的組織呢？**

如果您已將外部合作夥伴加入組織，請更新這些帳戶，而不是建立新的同盟來賓帳戶。 這樣可以避免資產或資料遺失。

如果您使用外部合作夥伴的原始電子郵件地址新增外部合作夥伴，則必須更新其驗證帳戶。 請參閱[變更使用者的身分型別](https://helpx.adobe.com/tw/business/enterprise/manage-users/switch-user-identity.html)。

如果您將外部合作夥伴新增為Federated ID，其電子郵件地址與您宣告的網域不同，您必須更新其電子郵件地址。 如需詳細資訊，請參閱[編輯使用者詳細資料](https://helpx.adobe.com/tw/business/enterprise/manage-users/user-management-strategies/bulk-upload-users.html)。

**為什麼我的同盟來賓的產品指派失敗？**

只有[支援的產品](#supported-products)可以指派給同盟來賓。 任何其他產品指派會導致同盟來賓具有&#x200B;**[!UICONTROL 無法存取]**&#x200B;布建狀態。

若要檢閱使用者的完整布建狀態，請下載授權狀態報告：

1. 登入[Adobe Admin Console](https://adminconsole.adobe.com/)並移至&#x200B;**[!UICONTROL 使用者]**。
1. Select **[!UICONTROL 更多選項(...)]**，然後選取&#x200B;**[!UICONTROL 授權狀態報告]**。

**我的訪客網域已遭網域擁有者撤銷存取權。 將會發生什麼事？**

* 當網域擁有者封鎖其宣告網域的訪客網域存取時，您將無法再使用該訪客網域進行同盟訪客存取。
* 您無法新增任何具有此來賓網域的新同盟來賓。
* 您現有的同盟來賓與該來賓網域處於&#x200B;*已撤銷同盟來賓*&#x200B;狀態。 在此狀態下，已撤銷的同盟來賓將無法登入其帳戶。 先前指派給他們的任何權益都會置於&#x200B;**[!UICONTROL 無存取權]**&#x200B;布建狀態。
* 當網域擁有者還原來賓網域存取權時，先前撤銷的同盟來賓將會重新啟用。 每個同盟來賓可以再次登入，軟體權利檔案布建狀態會更新為&#x200B;**[!UICONTROL 已完成]**，允許繼續使用指派的產品。

**我可以使用UMAPI來管理同盟來賓嗎？**

是的，所有現有的使用者管理功能都適用於同盟來賓。 若要檢視使用者是否為同盟來賓，請新增`federatedGuestInfo=true`至您的請求，並選擇加入以擷取此額外詳細資料。

**我是同盟來賓但無法登入我的同盟來賓帳戶。**

您必須先完成一次性驗證流程，才能登入同盟來賓帳戶。

您無法直接在標準Adobe登入頁面上輸入電子郵件來存取同盟來賓帳戶。 請改用下列其中一種方法：

* 透過組織的IdP入口網站或內部網路（若由您的管理員設定）
* 使用您的管理員提供的登入連結
* 登入連結至您電子郵件的不同帳戶（企業/個人），然後使用帳戶切換器登入您的同盟來賓帳戶

**我是網域擁有者，我不想讓其他人使用我宣告的網域做為來賓網域。**

連絡[Adobe支援](https://adminconsole.adobe.com/support)。 Adobe會代表您更新設定，而變更會依每個網域套用。
