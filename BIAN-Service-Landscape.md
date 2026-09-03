This work provides layered <a href="https://mermaid.ai/open-source/syntax/architecture.html">Mermaid - Architecture <i>(beta)</i></a> diagrams-as-code of the <a href="https://bian.org/deliverables/service-landscape/">Banking Industry Architecture Network (BIAN) Service Landscape</a>.  This is a reference structure that categorizes and organizes BIAN Service Domains.

# Level 0
```mermaid
architecture-beta
    service referenceData(internet)[Reference Data]
    service salesAndService(internet)[Sales and Service]
    service operationsAndExecution(internet)[Operations and Execution]
    service riskAndCompliance(internet)[Risk and Compliance]
    service businessSupport(internet)[Business Support]
    align row referenceData salesAndService operationsAndExecution riskAndCompliance businessSupport
```
## Reference Data
Contains all categories of managed business reference information, covering subjects including customer details, business partner details and product details. In the case of products it includes aspects of product design, development and quality assurance. It also covers market data feeds for general research and analysis and the range of more specialized trading support market information feeds. This reference information is widely accessed across other activities of the landscape.
## Sales and Service
Covers all marketing, business development, customer management and sales and servicing activities. It excludes the fulfillment activities associated with in-force product delivery but includes all customer agreement related activities.
## Operations and Execution
This business area includes the full range of product fulfillment activities for wholesale and retail banking, including shared operational capabilities and all front, middle and back office activities.  This is probably excessive in scope and so needs to be divided into several new areas.  There are currently 4 'sub areas' as working places to group the current range of domains in - Retail Products, Wholesale Products Front/Middle Office, Wholesale Products Back Office, Central Operations.
## Risk and Compliance
Covers the analysis and management of business risk, covering group treasury, asset and liability policies, product and market activities. It includes the handling of regulatory compliance and reporting obligations.
## Business Support
Spans a wide range of general business management and support activities that may be found in any commercial business and that are therefore not specific to Banking. This area of the Landscape is included for completeness as many banking specific business activities may need to make reference to these more general capabilities.

# Level 1
```mermaid
architecture-beta
    group referenceData(internet)[Reference Data]
    group salesAndService(internet)[Sales and Service]
    group operationsAndExecution(internet)[Operations and Execution]
    group riskAndCompliance(internet)[Risk and Compliance]
    group businessSupport(internet)[Business Support]

    service party(internet)[Party] in referenceData
    service externalAgency(internet)[External Agency] in referenceData
    service marketData(internet)[Market Data] in referenceData
    service productMgt(internet)[Product Mgt.] in referenceData
    align column party externalAgency marketData productMgt
    service channelSpecific(internet)[Channel Specific] in salesAndService
    service crossChannel(internet)[Cross Channel] in salesAndService
    service marketing(internet)[Marketing] in salesAndService
    service sales(internet)[Sales] in salesAndService
    service customerMgt(internet)[Customer Mgt.] in salesAndService
    align column channelSpecific crossChannel
    align column marketing sales customerMgt
    group productSpecificFulfillment(internet)[Product Specific Fulfillment] in operationsAndExecution
    service depositsAndLoans(internet)[Deposits and Loans] in productSpecificFulfillment
    service cards(internet)[Cards] in productSpecificFulfillment
    service investmentMgt(internet)[Investment Mgt.] in productSpecificFulfillment
    service wholesaleTrading(internet)[Wholesale Trading] in productSpecificFulfillment
    service consumerServices(internet)[Consumer Services] in productSpecificFulfillment
    service tradeBanking(internet)[Trade Banking] in productSpecificFulfillment
    service marketOperations(internet)[Market Operations] in productSpecificFulfillment
    align column depositsAndLoans cards
    align column investmentMgt wholesaleTrading consumerServices
    align column tradeBanking marketOperations
    group crossProductOperations(internet)[Cross Product Operations] in operationsAndExecution
    service payments(internet)[Payments] in crossProductOperations
    service collateralAdm(internet)[Collateral Adm.] in crossProductOperations
    service accountMgt(internet)[Account Mgt.] in crossProductOperations
    service operationalServices(internet)[Operational Services] in crossProductOperations
    align column payments collateralAdm
    align row accountMgt operationalServices
    service bankPortfolioAndTreasury(internet)[Bank Portfolio and Treasury] in riskAndCompliance
    service models(internet)[Models] in riskAndCompliance
    service businessAnalysis(internet)[Business Analysis] in riskAndCompliance
    service regulationsAndCompliance(internet)[Regulations and Compliance] in riskAndCompliance
    align column bankPortfolioAndTreasury models businessAnalysis regulationsAndCompliance
    service infoTechMgt(internet)[IT Mgt.] in businessSupport
    service nonInfoTechAndNonHREnterpriseServices(internet)[Non-IT and Non-HR Enterprise Services] in businessSupport
    service buildingsEquipmentAndFacilities(internet)[Buildings Equipment and Facilities] in businessSupport
    service businessCommandAndControl(internet)[Business Command and Control] in businessSupport
    service finance(internet)[Finance] in businessSupport
    service hrMgt(internet)[Human Resource Mgt.] in businessSupport
    service knowledgeAndIP(internet)[Knowledge and Intellectual Property] in businessSupport
    service corporateRelations(internet)[Corporate Relations] in businessSupport
    service businessDirection(internet)[Business Direction] in businessSupport
    service documentMgtArchive(internet)[Document Mgt. and Archive] in businessSupport
    align column infoTechMgt nonInfoTechAndNonHREnterpriseServices buildingsEquipmentAndFacilities businessCommandAndControl
    align column finance hrMgt knowledgeAndIP corporateRelations businessDirection documentMgtArchive
```