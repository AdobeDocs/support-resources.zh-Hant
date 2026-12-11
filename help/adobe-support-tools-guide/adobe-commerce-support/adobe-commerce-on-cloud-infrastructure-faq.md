---
title: 雲端基礎結構上的Adobe Commerce常見問題集
description: 尋找有關Adobe Commerce雲端基礎建設的常見問題解答，包括服務升級、維護、備份、擴充和支援。
feature: Support, Roles/Permissions, Tools and External Services, Admin Workspace, Iaas, Marketing Tools
feature-set: Commerce
solution: Commerce
TQID: 'https://experienceleague.adobe.com/VIaRuZRC8RszH4aBY7aa9zuS6JfdP-NwG859kUOcEGM'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
feature_v2:
  - id: 1e0ea71a-a210-5748-9b0f-c02c2ef6a746
    internal-label: Workflows
  - id: 498495a2-cf39-51d9-b3fa-0013e205931b
    internal-label: Marketing
  - id: 68e23950-998e-54c9-b633-64f802aa0fea
    internal-label: Migration
  - id: c9e8aacc-3520-5f37-83f1-3025bd0e798b
    internal-label: Database
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: b75843fa-0a67-4a44-a6b1-cc627b0481dc
    internal-label: Support
  - id: f1299f18-ec4b-4531-b2a2-df3b94ff9a68
    internal-label: User management
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: dd7253dcf6809b75380f20a86c8ef5a279f77944
workflow-type: tm+mt
source-wordcount: '4507'
ht-degree: 0%
---

## 雲端基礎結構上的Adobe Commerce常見問題集

尋找雲端基礎結構上Adobe Commerce服務升級、維護、容量和連線能力的常見問題解答。 需求和可能的停機時間會因專案、環境和要求的變更而有所不同。 進行變更前，請先透過Adobe Commerce支援確認任何必要的維護時段和後續步驟。

### &#x200B;1. 請求和排程變更

#### 如何請求服務安裝或升級？

針對Pro測試與生產，透過以下方式提交Adobe Commerce支援票證：

- 您的專案和環境。
- 要更改的服務，例如MariaDB、Redis/Valkey、OpenSearch或RabbitMQ，以及請求的版本。
- 更新的專案組態檔。
- 對於生產，您偏好的維護時段為UTC。

Adobe處理基礎架構端的變更。 您的團隊必須視需要更新`.magento/services.yaml`和`.magento.app.yaml`，然後部署專案組態，讓變更生效。

請參閱[設定服務](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/configure/service/services-yaml)。

#### 我可以預先排程Pro測試服務變更嗎？

沒有。 Pro Staging變更是依需求處理，不會像「生產」一樣提前排程。

#### Pro Production服務升級需要多少通知？

至少提前48個營業時間通知Adobe基礎結構。

- 請以UTC格式請求您偏好的維護時段。
- 在考量已排程的變更之前，請等待Adobe支援的最終確認。
- Adobe建議在變更期間使用維護模式。

請參閱[更新服務最佳實務](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/implementation-playbook/best-practices/maintenance/update-services)。

### &#x200B;2. 服務升級和應用程式責任

#### Adobe會升級哪些專案，我的團隊會升級哪些專案？

Adobe會升級Pro測試和生產環境的基礎結構服務，例如MariaDB、Valkey/Redis、OpenSearch和RabbitMQ。 若要進行服務版本升級，請以目標版本更新`.magento/services.yaml`。 在Pro Staging and Production上，僅變更此檔案不會套用服務版本變更。 請參閱[.magento/services.yaml範例](https://github.com/magento/magento-cloud/blob/master/.magento/services.yaml)。 您的團隊透過`.magento.app.yaml`和Composer相依性透過`composer.json`和`composer.lock`管理PHP版本，包括相依性更新。 您的團隊也負責升級Commerce應用程式和擴充功能，以及部署必要的應用程式和專案組態變更。

在生產環境中升級服務之前，請在非生產環境中測試升級，例如Pro Staging。

#### 一次可以升級多項服務嗎？

有。 MariaDB、Redis/Valkey、OpenSearch和RabbitMQ等多項服務可在同一生產維護視窗中升級。

- 順序取決於版本相容性。
- 某些資料庫升級必須先升級作業系統。
- 在Pro Staging中測試合併變更，然後透過Adobe支援確認生產計畫與維護視窗。

請參閱[升級Commerce版本](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version)。

#### 我可以自行升級Pro Integration中的服務嗎？

有。 Pro Integration中的服務升級為自助式。

1. 更新`.magento/services.yaml`中的服務版本。
1. 對`.magento.app.yaml`進行任何必要的變更。
1. 提交並部署對該整合環境的變更。

請使用與您的Adobe Commerce版本相容的服務版本。

#### RabbitMQ升級是否會保留佇列的訊息？

沒有。 RabbitMQ升級後無法保證保留待處理的訊息，且可能需要重新建立佇列本身。 在升級之前，讓消費者完成處理，讓佇列為空，然後啟用維護模式並停止cron，因此不會新增訊息。 升級後，重新部署環境以重新建立佇列，然後確認您的消費者正在執行並再次處理訊息。

#### OpenSearch升級是否會保留搜尋資料？

您的產品和目錄資料儲存在Commerce資料庫中，而不是OpenSearch中，因此是安全的。 但是，搜尋索引無法可靠地傳遞，必須在升級後以完整重新索引重建。 在重新索引完成之前，搜尋和類別結果中可能會遺漏產品，因此請將升級和重新索引排程在非尖峰時段。 重新索引時間取決於目錄大小，從小型目錄的分鐘數到大型目錄的數小時。

請參閱[設定OpenSearch服務](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/configure/service/opensearch)。

#### 從Redis移至Valkey時，是否會保留我的工作階段和快取？

沒有。 將交換器視為建立新的快取。 我們不保證會保留現有的快取和工作階段資料，而且使用者會在移轉後登出。 針對低流量視窗計畫變更。

請參閱[設定Valkey服務](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/configure/service/valkey)。

### &#x200B;3. 停機與升級準備

#### 能保證零停機時間嗎？

沒有。 Adobe不保證服務升級的零停機時間。 規劃維護時段，以便有時間進行變更、部署、任何必要的重新索引和驗證。

#### 生產升級期間必須提供哪些服務？

來自您團隊或實作合作夥伴的工程師必須在排程的生產升級視窗中保持連線，並且可供使用，以協調Adobe支援、啟用維護模式並視需要部署，以及驗證關鍵應用程式和業務工作流程。 在低流量期間進行排程或啟用維護模式不會取代此要求。

檢視升級期間的[客戶可用性](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version#customer-availability-during-upgrades)。

#### 店面和管理員是否仍可繼續使用？

針對計畫的服務變更，在工作開始前啟用維護模式，與Adobe支援協調。 啟用維護模式後，客戶將無法存取店面。 服務重新啟動或部署也可能會影響管理員存取權。 透過Adobe支援確認預期的影響。 變更後，在停用維護模式之前驗證店面、管理員和關鍵工作流程。

#### 服務升級需要多久的時間？

不保證升級持續時間。 下列預估值可協助您進行規劃：

- **資料庫備份：**&#x200B;大約30分鐘到1.5小時，視資料庫大小而定。
- **一個生產服務升級，例如MariaDB：**&#x200B;在維護模式中大約1到1.5小時。
- **在一個維護期間，涉及MariaDB、Redis/Valkey、OpenSearch和RabbitMQ：**&#x200B;的合併服務變更可能需要幾個小時。 您的團隊會管理任何PHP版本變更、Composer相依性更新、Commerce應用程式和擴充功能升級，以及必要的專案組態變更，以協調部署與服務變更。
- **作業系統升級（如有需要）：**&#x200B;每個節點約1小時。 維護模式可能需要提前2到3小時開始。

這些是估計值，而非保證。 利用您的測試升級時機，協助規劃生產。 生產服務升級需要提前通知；請參閱上述[排程需求](#how-much-notice-is-needed-for-a-pro-production-service-upgrade)。

#### 服務升級後該怎麼辦？

請確定`.magento/services.yaml`反映升級的服務版本，且`.magento.app.yaml`包含任何必要的關聯性或應用程式組態變更。 如果您已針對升級請求更新這些檔案，請驗證它們是否符合完成的變更。

在Adobe完成服務變更後部署環境，即使Commerce應用程式版本未變更。 針對OpenSearch，計畫完整重新索引。 對於RabbitMQ，請重新部署以重新初始化訊息佇列。 然後在考慮升級完成之前，讓您的團隊測試店面、管理員和關鍵應用程式工作流程。

請參閱[升級Commerce版本](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/upgrade/commerce-version)。

### &#x200B;4. 作業系統維護

本節說明標準雲端基礎結構作業系統維護程式。 AMS客戶遵循不同的流程，自2026年5月起生效。 有些Ultimate專案可能會依循例外狀況的AMS程式；這是專案專屬且不應假設。 透過Adobe Commerce支援確認專案的適用程式、排程和通知時間表。

#### 如何處理作業系統升級？

在標準流程中，Adobe會執行例行作業系統、作業系統相關套件、次要服務和安全性更新。 時機和提前通知取決於適用的流程和環境；Adobe支援會確認您專案的維護視窗。

- 測試和生產升級會分別排程。
- 升級持續時間視適用的程式、專案設定和叢集大小而定；Adobe支援將確認您專案的估計值。
- 總持續時間取決於叢集的大小。

#### 作業系統升級時我會收到通知嗎？

雲端帳戶擁有者會收到進階電子郵件通知。 適用的通知前置時間取決於產品和環境；確認與Adobe支援的預期通知和完成通訊。

#### 我可以略過或重新排程作業系統升級嗎？

需要例行維護。 如果建議的日期發生衝突，請聯絡Adobe支援以討論是否有其他排程可用；選項取決於適用的流程，並且無法保證。

#### 哪些套件已更新？

基於安全理由，Adobe不會共用特定封裝詳細資訊。 所有更新都會根據Adobe Commerce系統需求進行驗證。

請參閱[系統需求](https://experienceleague.adobe.com/zh-hant/docs/commerce-operations/installation-guide/system-requirements)。

### &#x200B;5. 備份與復原

#### 服務升級可以依需求復原嗎？

降級或回覆並非標準做法，且為最後手段。 在評估風險和復原計畫後，Adobe會審查其是否技術上可行和適當；提交支援票證以討論選項。 降級資料庫服務一開始是空的，因此您的團隊必須從客戶建立的資料庫備份或傾印還原資料。 在升級之前，請建立和驗證您的資料庫和程式碼備份，並啟用與Adobe支援協調的維護模式。

請參閱雲端上的[備份（快照）：常見問題集](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/faq/backup-snapshot-on-cloud-faq#preparing-for-an-upgrade)。

#### 如何建立手動備份？

若為Starter and Pro整合，請從Cloud Console建立手動備份，或從Cloud CLI建立快照。 您必須擁有環境的[管理員角色](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/project/user-access)。 手動備份可在7天內回覆。

對於Pro Staging和Production，當您需要單獨的手動資料庫備份時，請建立資料庫傾印。 您的團隊負責建立和還原資料庫傾印；Adobe/Platform不會執行這些客戶管理的傾印/還原操作。 請參閱[備份資料庫](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/storage/database-dump)。

您也可以直接在Pro Staging和生產叢集上備份程式碼。 下列命令會從列出的應用程式和專案路徑在`var/support`下建立壓縮封存，同時排除`pub/media`。 它不會備份資料庫；必要時會建立個別的資料庫傾印。 依賴封存之前，請先檢閱專案中包含的路徑和排除專案。 在終端機中執行命令，針對您要包含或排除的資料夾或路徑進行調整：

```bash
mkdir -p var/support
/usr/bin/nice -n 15 /bin/tar -czhf var/support/code-$(date +"%Y%m%d%H%M%p").tar.gz app bin composer.* dev lib pub/*.php pub/errors setup vendor --exclude='pub/media'
```

請參閱[備份管理](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/storage/snapshots)。

#### 如何請求從自動備份還原？

在Pro Staging或生產環境提供災難回覆備份時，請開啟Adobe Commerce支援案例以請求回覆。 包含您的專案ID、環境、UTC格式的請求備份日期和時間，以及復原的原因。 Adobe支援將審閱請求、確認可用的備份詳細資料並協調擷取。 這些災難回覆備份無法取代您自己驗證的升級前備份。

#### 資料庫備份或還原需要多久的時間？

資料庫傾印所需的時間取決於資料庫大小和環境。 將生產傾印排程在非尖峰時段，並留出足夠的完成時間。 在傾印期間，應用程式會置於維護模式，佇列消費者會停止，而cron工作會停用。 計畫暫停這些函式，直到傾印完成。

對於合格的手動快照還原，Experience League提供從大約1小時（60 GB資料庫）到五個小時（超過200 GB資料庫）的範例。 這些是還原預估，而非保證，而且手動快照還原不適用於Pro Staging或生產環境。

請參閱[備份資料庫](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/storage/database-dump)。

### &#x200B;6. 容量、儲存和自動擴充

#### 我的整合環境很慢。 我可以增加其容量嗎？

如果您使用標準大小的Pro Integration環境，可以透過Adobe Commerce支援請求升級至Enhanced Integration。

增強型整合可提供更多資源，但可能無法解決所有效能問題。 權益取決於應用程式的資源需求。 如需整合環境效能實務，請參閱[整合環境指引](https://experienceleague.adobe.com/zh-hant/docs/commerce-cloud-service/user-guide/architecture/starter-architecture?lang=en#integration-environment)。

請參閱[整合環境增強功能要求](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-27242)。

#### 什麼是Pro Staging and Production的大尺寸？

此處說明的放大程式適用於Pro Staging和生產叢集容量。 若為Pro Integration，請使用上述的增強整合請求。 擴充大小會增加現有叢集的vCPU和大小；但不會新增節點。 大型檔案需要額外的核准才能進行Adobe變更，這可能會增加時間，因此請儘早提交請求。

#### 如何請求暫時增加vCPU？

透過以下方式提交支援票證：

- 環境。
- 目標大小（如果已知）。
- UTC格式的開始和結束日期和時間。

Adobe會將增加和回傳都排程至原始大小，並要求您確認。

#### 我該如何為假期或季節性流量尖峰做好準備？

請在事件之前要求額外的容量。 以vCPU或叢集大小、環境以及以UTC格式要求的開始和結束日期和時間提交具有要求目標容量的支援票證。 包含您的預期流量和事件詳細資訊，以協助Adobe評估請求。 Adobe會協調並套用暫時的增加，然後將回訪排程至原始容量。 增加量會使用您的授權超額容量。

計畫的容量增加會作為P2請求處理，而不是P1。 如果您需要延長增加時間，請在達到現有結束日期之前請求較晚的結束日期。

#### 如何啟用自動縮放？

可用性取決於您的架構：

- **水準自動縮放**&#x200B;新增或移除Web節點。 它需要可擴充的架構，適用於Pro 48或更新版本的叢集。
- **垂直自動縮放**&#x200B;會調整現有節點的大小。 它適用於標準Pro和Scaled Architecture。

若要要求啟用，請提交具有連絡原因&#x200B;**基礎結構變更要求**&#x200B;的支援票證。 Adobe會先在測試環境中啟用自動縮放功能，以進行負載測試，然後在商定的日期和時間在生產中啟用。

啟用自動縮放後，傳出流量會來自服務節點IP。 據此更新協力廠商允許清單。 在規劃的高流量事件之前繼續請求容量。

請參閱[縮放架構](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/architecture/scaled-architecture)和[自動縮放](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/architecture/autoscaling)。

#### 水準自動縮放啟用需要多久時間，以及哪些會觸發縮放？

水準自動縮放需要可縮放的架構，適用於Pro 48或以上群集。 透過Adobe Commerce支援請求啟用。

啟用通常需要1至2個工作日。 Adobe會先在測試中啟用它以進行負載測試，然後與您協調生產啟用。

啟用後：

- **新增的節點：所有使用中Web節點的**&#x200B;個CPU/核心在1分鐘內都達到75%的容量，流量在連續5分鐘內增加20%。
- 已移除&#x200B;**個節點：所有使用中Web節點上的**&#x200B;個CPU/核心以60%載入20分鐘。 節點會依照其新增順序移除。

縮放事件觸發後，新節點就無法立即使用。 針對規劃的流量尖峰，在事件之前請求容量，而不是依賴自動縮放來做出反應。

#### 如何增加磁碟或資料庫儲存空間？

要求程式取決於環境：

- **Pro Staging and Production：**&#x200B;提交支援票證，其中包含環境、服務（例如MySQL）以及所需的額外儲存空間。
- **整合及入門者：**&#x200B;磁碟配置是在您的專案組態中管理的。

請先檢查您簽約的儲存空間：

- **在您的合約配置內：**&#x200B;不需要進一步核准。
- **超出您的合約配置：**&#x200B;需支付額外費用，您的帳戶團隊必須協助核准增加。

後續的磁碟增加可能會受到AWS冷卻期間的限制。 在請求再次增加服務之前，請先與Adobe支援確認時間。

請參閱[管理磁碟空間](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/storage/manage-disk-space)。

### &#x200B;7. 網域和憑證

#### 如何新增網域？

提交支援票證並附上您的網域名稱和環境。 對於生產，請同意日期、時間和時區，並指定舊網域是否應保持啟用狀態以進行復原。

Adobe新增網域後，使用每個主機名稱所需的記錄型別來設定DNS。 對於相同的主機名稱，您不需要兩種記錄型別：

- **子網域（例如`www.example.com`：**）使用指向`prod.magentocloud.map.fastly.net`的CNAME記錄。
- **Apex或根網域（例如`example.com`：**）使用指向`151.101.1.124`、`151.101.65.124`、`151.101.129.124`和`151.101.193.124`的A記錄。

如果您同時設定Apex網域和子網域，請為每個設定適當的記錄。 如果您的DNS區域具有限制性的CAA原則，它必須允許Let&#39;s Encrypt簽發憑證。

請參閱[啟動檢查清單](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/launch/checklist)。

#### SSL憑證布建需要多久時間？

Adobe為Pro測試、Pro生產和入門生產環境提供網域驗證Let』s Encrypt憑證。 網域驗證和憑證布建最多可能需要在達到所需DNS記錄後12小時的時間。 Adobe建議在啟動前幾天完成DNS更新。

對於尚未上線的生產網域，請向Adobe支援請求ACME挑戰CNAME記錄，並提前將其新增到DNS。 這可讓Adobe驗證網域所有權，並在您將即時流量路由傳送到生產網域之前準備憑證。 與支援部門協調最終DNS變更和啟動時間，並在導向生產流量之前確認憑證整備。

如果憑證驗證失敗，請檢查DNS記錄是否符合Adobe提供的值。 如果您的DNS區域具有限制性的CAA原則，請確認它允許Let&#39;s Encrypt。

請參閱[SSL (TLS)憑證常見問題集](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/how-to/ssl-tls-certificates-for-magento-commerce-cloud-faq)。

#### 我可以使用自己的SSL憑證嗎？

有。 使用您網域的CSR從您的SSL供應商取得憑證。

透過SFTP將憑證檔案上傳到無法網頁存取的伺服器資料夾（例如`var/ssl`），並在支援票證中提供檔案路徑。

請勿將憑證檔案附加至票證。 附加到票證的檔案會視為已洩漏。

- **安裝：**&#x200B;通常大約在一個工作天內，沒有計畫的停機時間。
- **續約：**&#x200B;在到期前30天以上續約。 否則，Adobe的自動化會將自訂憑證取代為Let&#39;s Encrypt憑證。
- **萬用字元憑證：**&#x200B;僅支援為自訂憑證。

請參閱[自訂SSL憑證到期資訊](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/custom-ssl-certificate-expiration-information)。

### &#x200B;8. 存取與連線能力

#### 我可以取得唯讀資料庫使用者嗎？

是，適用於Pro Staging與Production。 提交支援票證並附上環境和預期用途。

#### 在哪裡可以找到第三方允許清單的傳出IP位址？

這取決於環境。 若要整合，請使用[地區IP位址](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/project/regional-ip-addresses)上已發佈的地區IP位址。 對於Pro Staging and Production，視專案架構而定，輸出流量可能會使用節點位址或透過核心或服務節點的NAT型輸出。 在更新協力廠商允許清單之前，請要求Adobe支援確認適用於您環境的傳出IP位址。 如果已啟用自動縮放，請確認是否還需要服務節點IP。 如果您需要協助，請開啟支援案例。

#### 為什麼我的管理員中有403個錯誤？

403禁止回應表示瞭解要求但存取遭拒。 狀態無法識別拒絕請求的階層；可能的來源包括應用程式、驗證或授權控制項、CDN/WAF規則或其他平台階層。 請勿將此狀態單獨視為Fastly ACL問題的證據。 如果原因不明，請向支援案例提交環境、受影響的URL、請求時間，以及任何請求或相互關聯ID。

#### 如何設定AWS PrivateLink？

提交支援票證並附上您的專案ID、AWS帳戶ID、端點服務名稱以及您需要的連線埠（例如MySQL為3306）。 Adobe和您的團隊會各自完成連線的一側，然後您接受擱置的連線。 設定通常需要幾個工作日。 如需必要條件和設定詳細資料，請參閱[PrivateLink服務](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/privatelink-service)。

#### 如何取得New Relic存取權？

您專案的New Relic帳戶擁有者會授予存取權。 新增至雲端專案不會自動提供New Relic存取權。

要求帳戶擁有者將您新增至New Relic中的&#x200B;**管理** > **使用者管理**&#x200B;下。

- **多個帳戶：**&#x200B;使用帳戶切換器選取正確的帳戶。 檢視登入[&#128279;](https://knowledge.newrelic.com/s/article/Multiple-Accounts-Found-when-logging-in)時找到多個帳戶。
- **找不到Nerdlet：**&#x200B;應用程式可能未啟用，或您的使用者可能只有「基本」存取權。
- **未設定專案，或帳戶擁有者無法存取專案：**&#x200B;請連絡您的Adobe客戶技術顧問(CTA)，或提交支援票證以取得設定協助。

請參閱[無法在Adobe Commerce Cloud專案上存取New Relic](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/cannot-access-new-relic-for-adobe-commerce-cloud-account)。

#### 我可以取得sudo或root存取權，或伺服器密碼嗎？

沒有。 雲端環境是受管理的基礎架構，存取權僅限於您的專案使用者許可權。 如果任務似乎需要提升存取權，請提交支援票證進行說明，Adobe將提供有關支援方法的建議。

#### 沒有專案使用者的第三方能否取得SSH存取權？

沒有。 SSH存取需要具備環境角色的專案使用者。 如果廠商只需要傳輸檔案，請使用sFTP。

請參閱[安全連線](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/develop/secure-connections)。

#### 為何無法透過SSH連線？

檢查是否將使用者新增到在該環境中具有角色的專案，以及是否已設定多重驗證。 如果您剛剛新增SSH金鑰或使用者，請重新部署環境。

請參閱新增使用者或SSH金鑰後遭拒[SSH存取](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-34043)。

### &#x200B;9. 電子郵件(SendGrid)

#### 如何設定網域的電子郵件傳送？

使用傳送網域和「寄件者」地址提交支援票證。 對於Pro測試和生產，Adobe提供要新增的DNS記錄（DKIM和SPF）。 每個環境都需要自己的記錄。

#### 電子郵件未送達。 我應檢查哪些專案？

若要進行整合與入門測試，請使用Cloud Console的&#x200B;**啟用傳出電子郵件**&#x200B;設定：開啟您的專案，移至&#x200B;**環境**，選取環境，開啟&#x200B;**設定環境**，然後檢查切換按鈕。 此設定無法控制Pro Staging或Production （預設為啟用外寄電子郵件）；Cloud Console可能無法反映其實際狀態。 如果您需要Pro狀態確認，請聯絡Adobe Commerce支援。 請參閱[設定傳出電子郵件](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/project/outgoing-emails)。 確認寄件者地址使用您擁有的網域，且寄件者網域的DNS記錄已正確設定。 對於Pro Staging和Production，請確認支援提供的任何SendGrid驗證記錄都發佈在DNS中。

從環境中，傳送一封受控測試郵件至您可檢查的地址，然後檢閱收件匣和垃圾郵件資料夾：

```bash
php -r 'mail("your-address@example.com", "Test message", "This is a test email.", "From: noreply@your-domain.com");'
```

在Pro環境中，檢查`/var/log/mail.log`是否有傳遞錯誤，包括明確指出已超過SendGrid點數上限的訊息。 從應用程式成功傳送本身不會確認收件匣傳送。

如果問題持續發生，請使用環境、受影響的收件者地址、訊息主旨和大概的傳送時間提交支援票證。 支援人員可檢閱最近30天的SendGrid活動記錄。

請參閱[SendGrid電子郵件服務](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/project/sendgrid)和[設定傳出電子郵件](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/project/outgoing-emails)。

#### 我是否可取得過去30天的電子郵件記錄檔？

有。 提交具有環境和日期範圍的支援票證。 Adobe支援會擷取郵件記錄檔並與您共用。

#### 可以重設或增加我的SendGrid點數嗎？

**整合與暫存**

發佈的每月臨界值為12,000封電子郵件，用於整合和測試分支。 每個月的第一天會自動更新積分。 無法增加臨時銷退折讓。

**生產**

生產沒有硬性的每月上限，而傳送者信譽仍維持在95%或更高。 預設的每日配置為12,000封電子郵件，並可能會根據最近的傳送量而增加。 如果因為超出信用額度而拒絕生產電子郵件，請提交附有來自`/var/log/mail.log`之錯誤的支援票證並要求增加。 核准取決於寄件者信譽和解決信用超額的原因。

**郵件大小：**&#x200B;郵件總計限製為30 MB。 將附件保持在10 MB以下。

檢視[超過SendGrid信用額度時未傳送的電子郵件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-25701)、[SendGrid檔案限制](https://experienceleague.adobe.com/zh-hant/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/sendgrid-file-limitation)和[傳送給垃圾郵件的電子郵件](https://experienceleague.adobe.com/zh-hant/docs/experience-cloud-kcs/kbarticles/ka-27596)。

### &#x200B;10. 認證和部署

#### 如何輪換資料庫密碼或Fastly API權杖？

**計畫的輪換**

請至少提前48小時要求變更，並提供UTC格式的偏好時間。 在議定的時間，您的團隊會為維護準備環境，並確認案例的整備程度。 Adobe輪換認證後，完成所需的部署和Fastly管理員設定更新。

**疑似危害**

立即通知Adobe支援並將案例標籤為緊急。 Adobe將儘快輪換認證，無需另行安排48小時的通知。

#### 我的部署卡住或網站處於維護模式。 我應該怎麼做？

仍在執行的部署可能會封鎖新的部署，而且您可能會看到「等候其他活動完成」。 在Cloud Console中檢查部署記錄檔和目前的活動。 如果無法透過Cloud Console取消活動，請提交支援票證以及活動ID和相關錯誤詳細資料。 如果部署持續停滯或環境報告計畫維護，請聯絡支援以尋求指導。 有幾個問題可能會導致部署停止，因此請使用部署記錄和活動詳細資料來指導診斷，而不是假設使用特定模組或維護狀態。

#### 我該如何停用cron工作？

在維護工作（例如重新索引）之前執行以下命令：

```bash
vendor/bin/ece-tools cron:disable
```

完成後，請執行：

```bash
vendor/bin/ece-tools cron:enable
```

請參閱[Crons屬性](https://experienceleague.adobe.com/zh-hant/docs/commerce-on-cloud/user-guide/configure/app/properties/crons-property)。

### &#x200B;11. 取得支援

#### 如何重新開啟已關閉的案例？

在關閉後14天內，回覆本案。

#### 何時可以結束個案？

如果您未在通知的截止日期前回應，支援部門可能會在您嘗試後續追蹤後關閉案例。 時機取決於案例背景以及您同意的後續步驟。 這與自動結案程式不同；時間軸取決於適用的結案程式，因此請勿採用通用的三個營業日結案計時器。

#### 如何取得有關計畫內維護的通知？

在[status.adobe.com](https://status.adobe.com/zh-tw/help/proactivesubscriptions)訂閱主動通知，然後選取「Adobe Commerce」。
