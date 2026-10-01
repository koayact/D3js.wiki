This work provides layered <a href="https://mermaid.ai/open-source/syntax/architecture.html">Mermaid - Architecture <i>(beta)</i></a> and <a href="https://mermaid.ai/open-source/syntax/sequenceDiagram.html">Sequence</a> diagrams-as-code of the <a href="https://bian.org/deliverables/service-landscape/">Banking Industry Architecture Network (BIAN) Service Landscape</a> and Business Scenarios.  This is a reference structure that categorizes and organizes BIAN Service Domains.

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
This business area includes the full range of product fulfillment activities for wholesale and retail banking, including shared operational capabilities and all front, middle and back office activities.
### Product Specific Fulfillment
A sub category of [Operations and Execution](#Operations-and-Execution) Business Area that includes all fulfillment and operational tasks associated with the bank's products and services. Product Specific Fulfillment covers the product specific activities associated with the main groups of banking products. 
### Cross Product Operations
A sub category of [Operations and Execution](#Operations-and-Execution) Business Area that brings together capabilities that tend to be shared across multiple products, often as a centralized operational capability. 
## Risk and Compliance
Covers the analysis and management of business risk, covering group treasury, asset and liability policies, product and market activities. It includes the handling of regulatory compliance and reporting obligations.
## Business Support
Spans a wide range of general business management and support activities that may be found in any commercial business and that are therefore not specific to Banking. This area of the Landscape is included for completeness as many banking specific business activities may need to make reference to these more general capabilities.

# Business Scenarios: Customer Onboarding and Verification

Refer to the [United Nations Security Council](https://scsanctions.un.org/consolidated/) to maintain or restore security and peace; and [Financial Action Task Force (FATF)](http://www.fatf-gafi.org/) to combat the financing of terrorism.  And among non-compliance offense categories, Anti-Money Laundering (AML) deficiencies at [Violation Tracker Global](https://violationtrackerglobal.goodjobsfirst.org/summary?all_offense%5B%5D=anti-money-laundering+deficiencies).

## Level 1
```mermaid
architecture-beta
    group referenceData(internet)[Reference Data]
    group salesAndService(internet)[Sales and Service]
    group operationsAndExecution(internet)[Operations and Execution]
    group riskAndCompliance(internet)[Risk and Compliance]
    group businessSupport(internet)[Business Support]

    group party(internet)[Party] in referenceData
    service legalEntityDirectory(database)[Legal Entity Directory] in party
    service externalAgency(internet)[External Agency] in referenceData
    group marketData(internet)[Market Data] in referenceData
    service infoProviderOperation(server)[Information Provider Operation] in marketData
    service locationDataMgt(database)[Location Data Mgt.] in marketData
    align column infoProviderOperation locationDataMgt
    service productMgt(internet)[Product Mgt.] in referenceData
    service channelSpecific(internet)[Channel Specific] in salesAndService
    group crossChannel(internet)[Cross Channel] in salesAndService
    service sessionDialogue(server)[Session Dialogue] in crossChannel
    service marketing(internet)[Marketing] in salesAndService
    group sales(internet)[Sales] in salesAndService
    service partyLifecycleMgt(server)[Party Lifecycle Mgt.] in sales
    service customerOffer(server)[Customer Offer] in sales
    service productMatching(server)[Product Matching] in sales
    service leadAndOpporunityMgt(server)[Lead and Opportunity Mgt.] in sales
    align column partyLifecycleMgt customerOffer productMatching leadAndOpporunityMgt
    group customerMgt(internet)[Customer Mgt.] in salesAndService
    service customerRelationshipMgt(server)[Customer Relationship Mgt.] in customerMgt
    service customerCreditRating(server)[Customer Credit Rating] in customerMgt
    service partyReferenceDataDirectory(database)[Party Reference Data Directory] in customerMgt
    service customerBehaviourInsights(database)[Customer Behaviour Insights] in customerMgt
    service customerEventHistory(database)[Customer Event History] in customerMgt
    service customerProductAndServiceDirectory(database)[Customer Product and Service Directory] in customerMgt
    service customerProductAndServiceEligibility(server)[Customer Product and Service Eligibility] in customerMgt
    align column customerRelationshipMgt customerCreditRating partyReferenceDataDirectory customerBehaviourInsights customerEventHistory customerProductAndServiceDirectory customerProductAndServiceEligibility
    service servicing(internet)[Servicing] in salesAndService
    align column channelSpecific marketing servicing
    group productSpecificFulfillment(internet)[Product Specific Fulfillment] in operationsAndExecution
    service depositsAndLoans(internet)[Deposits and Loans] in productSpecificFulfillment
    service cards(internet)[Cards] in productSpecificFulfillment
    service corporateFinanceAndAdvisoryServices(internet)[Corporate Finance and Advisory Services] in productSpecificFulfillment
    service investmentMgt(internet)[Investment Mgt.] in productSpecificFulfillment
    service wholesaleTrading(internet)[Wholesale Trading] in productSpecificFulfillment
    service consumerServices(internet)[Consumer Services] in productSpecificFulfillment
    service tradeBanking(internet)[Trade Banking] in productSpecificFulfillment
    service marketOperations(internet)[Market Operations] in productSpecificFulfillment
    align column depositsAndLoans cards corporateFinanceAndAdvisoryServices investmentMgt wholesaleTrading consumerServices tradeBanking marketOperations
    group crossProductOperations(internet)[Cross Product Operations] in operationsAndExecution
    service payments(internet)[Payments] in crossProductOperations
    service collateralAdm(internet)[Collateral Adm.] in crossProductOperations
    service accountMgt(internet)[Account Mgt.] in crossProductOperations
    service operationalServices(internet)[Operational Services] in crossProductOperations
    align column payments collateralAdm accountMgt operationalServices
    service bankPortfolioAndTreasury(internet)[Bank Portfolio and Treasury] in riskAndCompliance
    service models(internet)[Models] in riskAndCompliance
    service businessAnalysis(internet)[Business Analysis] in riskAndCompliance
    align column bankPortfolioAndTreasury models businessAnalysis
    group regulationsAndCompliance(internet)[Regulations and Compliance] in riskAndCompliance
    service guidelineCompliance(server)[Guideline Compliance] in regulationsAndCompliance
    service regulatoryCompliance(server)[Regulatory Compliance] in regulationsAndCompliance
    service regulatoryReporting(server)[Regulatory Reporting] in regulationsAndCompliance
    align column guidelineCompliance regulatoryCompliance regulatoryReporting
    service infoTechMgt(internet)[IT Mgt.] in businessSupport
    group nonInfoTechAndNonHREnterpriseServices(internet)[Non-IT and Non-HR Enterprise Services] in businessSupport
    service legalCompliance(server)[Legal Compliance] in nonInfoTechAndNonHREnterpriseServices
    service buildingsEquipmentAndFacilities(internet)[Buildings Equipment and Facilities] in businessSupport
    service businessCommandAndControl(internet)[Business Command and Control] in businessSupport
    service finance(internet)[Finance] in businessSupport
    service hrMgt(internet)[Human Resource Mgt.] in businessSupport
    service knowledgeAndIP(internet)[Knowledge and Intellectual Property] in businessSupport
    service corporateRelations(internet)[Corporate Relations] in businessSupport
    service businessDirection(internet)[Business Direction] in businessSupport
    group documentMgtArchive(internet)[Document Mgt. and Archive] in businessSupport
    service documentServices(server)[Document Services] in documentMgtArchive
    service correspondence(database)[Correspondence] in documentMgtArchive
    align column documentServices correspondence
    align column infoTechMgt buildingsEquipmentAndFacilities businessCommandAndControl finance hrMgt knowledgeAndIP corporateRelations businessDirection 
```

## Initiate Corporate Customer Onboarding for New Customer
```mermaid
sequenceDiagram
    autonumber
    participant Session Dialogue
    participant Party Lifecycle Mgt.
    participant Customer Credit Rating
    participant Legal Compliance
    participant Document Services
    participant Party Reference Data Directory
    participant Legal Entity Directory
    Session Dialogue->>Party Lifecycle Mgt.: Record Request to Register Party
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Analyse and Complete Onboarding Request
    Party Lifecycle Mgt.->>Document Services: Verify Validity of Submitted Documents
    Party Lifecycle Mgt.->>Party Reference Data Directory: Retrieve Corporate Customer Reference Data
    Party Lifecycle Mgt.->>Legal Entity Directory: Retrieve Corporate Customer Legal Structure
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Check Related Parties
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Perform Customer Due Diligence Assessment
    Party Lifecycle Mgt.->>Customer Credit Rating: Conduct Credit Process of Corporate Customer Onboarding
    Party Lifecycle Mgt.->>Legal Compliance: Conduct Legal Process of Corporate Customer Onboarding
```

## Perform Customer Due Diligence Assessment
```mermaid
sequenceDiagram
    autonumber
    participant Party Lifecycle Mgt.
    participant Guideline Compliance
    participant Party Reference Data Directory
    participant Legal Entity Directory
    participant Regulatory Compliance
 
    Party Lifecycle Mgt.->>Party Reference Data Directory: Retrieve Reference Data
    Party Lifecycle Mgt.->>Legal Entity Directory: Retrieve Legal Entity Structure
    Note right of Party Lifecycle Mgt.: If New Party
    alt New Party 
      Party Lifecycle Mgt.->>Party Reference Data Directory: Record Mandatory Data
      create actor party as Party
      Party Reference Data Directory->>party: New
      Party Lifecycle Mgt.->>Legal Entity Directory: Record Mandatory Legal Entity Data
      create actor legalEntity as Legal Entity
      Legal Entity Directory->>legalEntity: New
    end
    Party Lifecycle Mgt.->>Regulatory Compliance: Perform Regulatory KYC Analysis
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Perform 4-Eye Check
    Party Lifecycle Mgt.->>Guideline Compliance: Evaluate Customer Due Diligence Assessment
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Sign-off on Customer Due Diligence Assessment
    Party Lifecycle Mgt.->>Party Reference Data Directory: Update Regulatory KYC Data
    Party Reference Data Directory->>party: Update
    Party Lifecycle Mgt.->>Legal Entity Directory: Update Legal Entity Structure
    Legal Entity Directory->>legalEntity: Update
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Perform Other Regulatory Assessment
```
## Perform Other Regulatory Assessment
```mermaid
sequenceDiagram
    autonumber
    participant Party Lifecycle Mgt.
    participant Party Reference Data Directory
    participant Regulatory Compliance
    participant Correspondence
    participant Regulatory Reporting
%%    link Regulatory Compliance: MiFID @ https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A02014L0065-20220228
%%    link Regulatory Compliance: EMIR @ https://finance.ec.europa.eu/financial-markets/financial-markets-policy/post-trade-services/derivatives-emir_en
%%    link Regulatory Compliance: FATCA @ https://www.irs.gov/businesses/corporations/foreign-account-tax-compliance-act-fatca
%%    link Regulatory Compliance: CRS @ https://www.oecd.org/en/publications/consolidated-text-of-the-common-reporting-standard-2025_055664b1-en.html
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Determine other applicable Regulatory Assessments
    Note over Party Lifecycle Mgt.,Regulatory Compliance: MiFID
    Party Lifecycle Mgt.->>Regulatory Compliance: Conduct Market In Financial Instruments Directive  Classification
    alt Individuals or small entities lacking advanced financial market experience or specialized expertise
        Regulatory Compliance->>Party Lifecycle Mgt.: Retail Clients
    else Professional clients are those who possess the experience, knowledge, and expertise to make their own investment decisions and properly assess the risks involved
        Regulatory Compliance->>Party Lifecycle Mgt.: Professional Clients
    else Most sophisticated tier of market participants, including investment firms, credit institutions, insurance companies, and central banks when executing wholesale transactions or dealing on own account
        Regulatory Compliance->>Party Lifecycle Mgt.: Eligible Counterparties (ECPs)
    end
    Party Lifecycle Mgt.->>Correspondence: Obtain Information on Customer Knowledge
    Note over Party Lifecycle Mgt.,Regulatory Compliance: EMIR
    Party Lifecycle Mgt.->>Regulatory Compliance: Conduct European Market Infrastructure Regulation  Classification
    alt Financial Counterparties include entities such as investment firms, credit institutions (banks), insurance companies, alternative investment funds, and pension schemes
        Regulatory Compliance->>Party Lifecycle Mgt.: Financial Counterparties (FCs)
    else Non-Financial Counterparties are corporate firms and commercial undertakings that perform economic activities but are not financial institutions
        Regulatory Compliance->>Party Lifecycle Mgt.: Non-Financial Counterparties (NFCs)
    end
    Note over Party Lifecycle Mgt.,Regulatory Compliance: FATCA
    Party Lifecycle Mgt.->>Regulatory Compliance: Conduct Foreign Account Tax Compliance Act Classification
    alt Financial Institution (FI)
        Regulatory Compliance->>Party Lifecycle Mgt.: Financial Institution (FI)
    else Non-Financial Foreign Entity (NFFE)
        Regulatory Compliance->>Party Lifecycle Mgt.: Non-Financial Foreign Entity (NFFE)
    end
    Note over Party Lifecycle Mgt.,Regulatory Compliance: CRS
    Party Lifecycle Mgt.->>Regulatory Reporting: Get Common Reporting Standard Classification
    alt An entity is classified as a Reporting Financial Institution if it falls into one of four primary categories defined by the OECD: Depository Institution, Custodial Institution, Investment Entity, Specified Insurance Company
        Regulatory Compliance->>Party Lifecycle Mgt.: Financial Institutions (FIs)
    else NFEs are further subdivided for due diligence: Active NFE, Passive NFE
        Regulatory Compliance->>Party Lifecycle Mgt.: Non-Financial Entities (NFEs)
    end
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Perform 4-Eye Check
    Party Lifecycle Mgt.->>Party Reference Data Directory: Update Corporate Customer Details
```

## Perform Regulatory KYC Analysis
```mermaid
sequenceDiagram
    autonumber
    participant Party Lifecycle Mgt.
    participant Regulatory Compliance
    participant Legal Entity Directory
    participant Information Provider Operation
    participant Correspondence
    participant Customer Credit Rating
    participant Customer Behaviour Insights
    Party Lifecycle Mgt.->>Regulatory Compliance: Perform Regulatory KYC Analysis
    Regulatory Compliance->>Regulatory Compliance: Establish Customer Due Diligence Profile
    Regulatory Compliance->>Information Provider Operation: Get data for PEP, Sanction, and Adverse Information Checks
    Regulatory Compliance->>Correspondence: Obtain Missing Information
    Regulatory Compliance->>Regulatory Compliance: Determine Customer Credit Rating
    Regulatory Compliance->>Customer Credit Rating: Get Customer Credit Rating
    Regulatory Compliance->>Regulatory Compliance: Determine Political Exposure
    Regulatory Compliance->>Legal Entity Directory: Get Details Of Related Customers
    Regulatory Compliance->>Customer Behaviour Insights: Get Customer Behavioural Insights
    Regulatory Compliance->>Regulatory Compliance: Perform KYC Evaluation and Sign-off
```

## Perform Private Banking Customer Upgrade
```mermaid
sequenceDiagram
    autonumber
    participant Session Dialogue
    participant Customer Relationship Mgt.
    participant Party Lifecycle Mgt.
    participant Customer Behaviour Insights
    participant Customer Event History
    participant Party Reference Data Directory
    participant Customer Product and Service Directory
    participant Customer Product and Service Eligibility
    participant Information Provider Operation
    participant Product Matching
    participant Lead and Opportunity Mgt.
    Customer Relationship Mgt.->>Customer Relationship Mgt.: Conduct Periodical Customer Analysis
    Customer Relationship Mgt.->>Party Lifecycle Mgt.: Verify Private Banking Customer
    Note right of Party Lifecycle Mgt.: Refer to Verify Private Banking Customer scenario
    Customer Relationship Mgt.->>Customer Behaviour Insights: Retrieve Customer Qualification
    Customer Behaviour Insights->>Customer Event History: Retrieve Customer History
    Customer Behaviour Insights->>Party Reference Data Directory: Update Customer Data
    Customer Behaviour Insights->>Customer Product and Service Directory: Retrieve Details about Current Products of This Customer
    Customer Behaviour Insights->>Customer Product and Service Eligibility: Update Eligibility for Additional Products
    Customer Product and Service Eligibility->>Product Matching: Conduct Product Matching
    Customer Relationship Mgt.->>Party Reference Data Directory: Update KYC Standing
    Customer Relationship Mgt.->>Session Dialogue: Discuss Financial Profile and Goals with Customer
    Customer Relationship Mgt.->>Information Provider Operations: Get Applicable Products From Other Banks
    Customer Relationship Mgt.->>Customer Relationship Mgt.: Prepare Investment Advice
    Customer Relationship Mgt.->>Product Matching: Determine Next-Best Product To Sell
    Customer Relationship Mgt.->>Lead and Opportunity Mgt.: Create Opportunity
```

## Verify Retail Banking Customer
```mermaid
sequenceDiagram
    autonumber
    participant Customer Offer
    participant Party Lifecycle Mgt.
    participant Customer Credit Rating
    participant Location Data Mgt.
    participant Regulatory Compliance
    participant Party Reference Data Directory
    Customer Offer->>Party Lifecycle Mgt.: Verify Retail Customer
    Party Lifecycle Mgt.->>Party Reference Data Directory: Retrieve Retail Customer Details
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Determine Need For Assessment
    Note right of Party Lifecycle Mgt.: This could be based on completion date of previous assessment and current date and would probably be <br/> implemented as an internal operation, so no new instance of Party Lifecycle Management would be created.
    alt If New Customer
        Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Issue Customer Number
    end
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Assess Retail Customer
    Note right of Party Lifecycle Mgt.: Assuming a new instance of Party Lifecycle Management would be created, <br/> the linked Service Operation would be Initiate Party Lifecycle Processing.
    Party Lifecycle Mgt.->>Location Data Mgt.: Retrieve Location Data for Verification
    Party Lifecycle Mgt.->>Regulatory Compliance: Perform Regulatory KYC Analysis
    Note right of Regulatory Compliance: Refer to Perform Regulatory KYC Analysis scenario
    alt If Required
        Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Perform Retail Banking Customer Due Diligence Assessment
       Note right of Party Lifecycle Mgt.: Refer to Perform Customer Due Diligence Assessment scenario
    end
    Party Lifecycle Mgt.->>Customer Credit Rating: Retrieve Credit Rating Assessment
    Party Lifecycle Mgt.->>Party Reference Data Directory: Update Retail Customer Details
```

## Verify Private Banking Customer
```mermaid
sequenceDiagram
    autonumber
    participant Customer Offer
    participant Party Lifecycle Mgt.
    participant Customer Credit Rating
    participant Legal Compliance
    participant Party Reference Data Directory
    Customer Offer->>Party Lifecycle Mgt.: Verify Private Banking Customer
    Party Lifecycle Mgt.->>Party Reference Data Directory: Retrieve Private Banking Customer Details
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Determine Need For Assessment
    Note right of Party Lifecycle Mgt.: This could be based on completion date of previous assessment and current date and would probably be <br/> implemented as an internal operation, so no new instance of Party Lifecycle Management would be created.
    alt If New Customer
        Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Issue Customer Number
    end
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Assess Private Banking Customer
    Note right of Party Lifecycle Mgt.: Assuming a new instance of Party Lifecycle Management would be created, <br/> the linked Service Operation would be Initiate Party Lifecycle Processing.
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Perform Private Banking Customer Due Diligence Assessment
    Note right of Party Lifecycle Mgt.: Refer to Perform Customer Due Diligence Assessment scenario
    Party Lifecycle Mgt.->>Customer Credit Rating: Retrieve Credit Rating Assessment
    Party Lifecycle Mgt.->>Legal Compliance: Conduct Legal Process of Private Banking Customer Onboarding
    Party Lifecycle Mgt.->>Party Reference Data Directory: Update Private Banking Customer Details
```

## Verify Corporate Customer
```mermaid
sequenceDiagram
    autonumber
    participant Customer Offer
    participant Party Lifecycle Mgt.
    participant Customer Credit Rating
    participant Legal Compliance
    participant Party Reference Data Directory
    participant Legal Entity Directory
    Customer Offer->>Party Lifecycle Mgt.: Verify Corporate Customer
    Party Lifecycle Mgt.->>Party Reference Data Directory: Retrieve Corporate Customer Details
    alt If Legal Entity
        Party Lifecycle Mgt.->>Legal Entity Directory: Retrieve Corporate Customer Details
    end
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Determine Need For Assessment
    Note right of Party Lifecycle Mgt.: This could be based on completion date of previous assessment and current date and would probably be <br/> implemented as an internal operation, so no new instance of Party Lifecycle Management would be created.
    alt If New Customer
        Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Issue Customer Number
    end
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Assess Corporate Customer
    Note right of Party Lifecycle Mgt.: Assuming a new instance of Party Lifecycle Management would be created, <br/> the linked Service Operation would be Initiate Party Lifecycle Processing.
    Party Lifecycle Mgt.->>Party Lifecycle Mgt.: Perform Corporate Customer Due Diligence Assessment
    Note right of Party Lifecycle Mgt.: Refer to Perform Customer Due Diligence Assessment scenario
    Party Lifecycle Mgt.->>Customer Credit Rating: Conduct Credit Process of Corporate Customer Onboarding
    Party Lifecycle Mgt.->>Legal Compliance: Conduct Legal Process of Corporate Customer Onboarding
    Party Lifecycle Mgt.->>Party Reference Data Directory: Update Corporate Customer Details
    alt If Legal Entity
        Party Lifecycle Mgt.->>Legal Entity Directory: Update Corporate Customer Details
    end
```

# Business Scenarios: Remittance Credit Transfers

## Level 1
```mermaid
architecture-beta
    group referenceData(internet)[Reference Data]
    group salesAndService(internet)[Sales and Service]
    group operationsAndExecution(internet)[Operations and Execution]
    group riskAndCompliance(internet)[Risk and Compliance]
    group businessSupport(internet)[Business Support]

    service party(internet)[Party] in referenceData
    group externalAgency(internet)[External Agency] in referenceData
    service correspondentBankDirectory(database)[Correspondent Bank Directory] in externalAgency
    service correspondentBankOperations(server)[Correspondent Bank Operations] in externalAgency
    align column correspondentBankDirectory correspondentBankOperations
    group marketData(internet)[Market Data] in referenceData
    service marketDataSwitchOperation(server)[Market Data Switch Operation] in marketData
    service productMgt(internet)[Product Mgt.] in referenceData
    service channelSpecific(internet)[Channel Specific] in salesAndService
    group crossChannel(internet)[Cross Channel] in salesAndService
    service sessionDialogue(server)[Session Dialogue] in crossChannel
    service marketing(internet)[Marketing] in salesAndService
    service sales(internet)[Sales] in salesAndService
    service customerMgt(internet)[Customer Mgt.] in salesAndService
    group servicing(internet)[Servicing] in salesAndService
    service paymentOrderInitiation(server)[Payment Order Initiation] in servicing
    align column channelSpecific marketing sales customerMgt
    group productSpecificFulfillment(internet)[Product Specific Fulfillment] in operationsAndExecution
    group depositsAndLoans(internet)[Deposits and Loans] in productSpecificFulfillment
    service corporateCurrentAccount(database)[Corporate Current Account] in depositsAndLoans
    service currentAccount(database)[Current Account] in depositsAndLoans
    align column currentAccount corporateCurrentAccount
    service cards(internet)[Cards] in productSpecificFulfillment
    service corporateFinanceAndAdvisoryServices(internet)[Corporate Finance and Advisory Services] in productSpecificFulfillment
    service investmentMgt(internet)[Investment Mgt.] in productSpecificFulfillment
    service wholesaleTrading(internet)[Wholesale Trading] in productSpecificFulfillment
    service consumerServices(internet)[Consumer Services] in productSpecificFulfillment
    service tradeBanking(internet)[Trade Banking] in productSpecificFulfillment
    service marketOperations(internet)[Market Operations] in productSpecificFulfillment
    align column cards consumerServices corporateFinanceAndAdvisoryServices investmentMgt wholesaleTrading tradeBanking marketOperations 
    group crossProductOperations(internet)[Cross Product Operations] in operationsAndExecution
    group payments(internet)[Payments] in crossProductOperations
    service paymentOrder(server)[Payment Order] in payments
    service paymentExecution(server)[Payment Execution] in payments
    service financialGateway(server)[Financial Gateway] in payments
    align column paymentOrder paymentExecution financialGateway
    service collateralAdm(internet)[Collateral Adm.] in crossProductOperations
    group accountMgt(internet)[Account Mgt.] in crossProductOperations
    service positionKeeping(server)[Position Keeping] in accountMgt
    group operationalServices(internet)[Operational Services] in crossProductOperations
    service internalBankAccount(database)[Internal Bank Account] in operationalServices
    service bankPortfolioAndTreasury(internet)[Bank Portfolio and Treasury] in riskAndCompliance
    service models(internet)[Models] in riskAndCompliance
    service businessAnalysis(internet)[Business Analysis] in riskAndCompliance
    group regulationsAndCompliance(internet)[Regulations and Compliance] in riskAndCompliance
    service regulatoryCompliance(server)[Regulatory Compliance] in regulationsAndCompliance
    align column bankPortfolioAndTreasury models businessAnalysis 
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

## Outward Remittance
```mermaid
sequenceDiagram
    autonumber
    participant Session Dialogue
    participant Payment Order Initiation
    participant Corporate Current Account
    participant Market Data Switch Operation
    participant Payment Order
    participant Regulatory Compliance
    participant Correspondent Bank Directory
    participant Payment Execution
    participant Position Keeping
    participant Current Account
    participant Internal Bank Account
    participant Financial Gateway
    participant Correspondent Bank Operations
    Session Dialogue->>Payment Order Initiation: Request for Outgoing FCY Credit Transfer
    Payment Order Initiation->>Payment Order Initiation: Enrich Credit Transfer
    Payment Order Initiation->>Payment Order Initiation: Conduct Dedup Check
    Payment Order Initiation->>Market Data Switch Operation: Retrieve LCY:FCY Exchange Rate
    Payment Order Initiation->>Session Dialogue: Get Customer Confirmation
    Payment Order Initiation->>Payment Order: Initiate Outgoing Credit Transfer
    Payment Order->>Corporate Current Account: Retrieve Operational Details for Payment
    Payment Order->>Regulatory Compliance: Check Beneficiary
    Payment Order->>Correspondent Bank Directory: Retrieve details about Correspondent Bank Settlement Account
    Payment Order->>Market Data Switch Operation: Retrieve LCY:FCY Exchange Rate
    alt If Execution Is Today
        Payment Order->>Payment Execution: Execute Payment Transaction
        critical An Atomic Transaction
            Note over Payment Execution,Current Account: Part 1a: DR Customer's Own Account
            Payment Execution->>Position Keeping: Record LCY Debit (DR) Booking for Customer's Own Account
            Position Keeping->>Current Account: Authorize Debit (DR) Booking
            Note over Payment Execution,Internal Bank Account: Part 1b: CR Bank's Suspense General Ledger Account
            Payment Execution->>Position Keeping: Record Credit (CR) Booking for LCY Equivalent Account
            Position Keeping->>Internal Bank Account: Authorize Credit (CR) Booking
            Note over Payment Execution,Internal Bank Account: Part 2a: DR Bank's Suspense General Ledger Account
            Payment Execution->>Position Keeping: Record Debit (DR) Booking for FCY Position Account
            Position Keeping->>Internal Bank Account: Authorize Debit (DR) Booking
            Note over Position Keeping,Corporate Current Account: Part 2b: CR Other Bank's Vostro Account
            Payment Execution->>Position Keeping: Record FCY Credit (CR) Booking for Vostro Account
            Position Keeping->>Corporate Current Account: Authorize Credit (CR) Booking
        end
        Payment Execution->>Correspondent Bank Operations: Execute SWIFTnet Payment
        Correspondent Bank Operations->>Financial Gateway: Send Payment Message
    end
```

## Inward Remittance
```mermaid
sequenceDiagram
    autonumber
    participant Financial Gateway
    participant Correspondent Bank Operations
    participant Payment Order
    participant Current Account
    participant Market Data Switch Operation
    participant Regulatory Compliance
    participant Payment Execution
    participant Position Keeping
    participant Corporate Current Account
    participant Internal Bank Account
    Financial Gateway->>Correspondent Bank Operations: Handle Incoming Payment Message
    Correspondent Bank Operations->>Payment Order: Initiate Incoming FCY Credit Transfer
    Payment Order->>Current Account: Retrieve Operational Details For Payment
    Note right of Current Account: Customer's Beneficiary Account
    Payment Order->>Market Data Switch Operation: Retrieve FCY:LCY Exchange Rate
    Payment Order->>Regulatory Compliance: Conduct AML Check
    Payment Order->>Payment Execution: Execute Payment Transaction
    critical An Atomic Transaction
        Note over Payment Execution,Corporate Current Account: Part 1a: DR Other Bank's Vostro Account
        Payment Execution->>Position Keeping: Record FCY Debit (DR) Booking for Vostro Account
        Position Keeping->>Corporate Current Account: Authorize Debit (DR) Booking
        Note over Payment Execution,Internal Bank Account: Part 1b: CR Bank's Suspense General Ledger Account
        Payment Execution->>Position Keeping: Record Credit (CR) Booking for FCY Position Account
        Position Keeping->>Internal Bank Account: Authorize Credit (CR) Booking
        Note over Payment Execution,Internal Bank Account: Part 2a: DR Bank's Suspense General Ledger Account
        Payment Execution->>Position Keeping: Record Debit (DR) Booking for LCY Equivalent Account
        Position Keeping->>Internal Bank Account: Authorize Debit (DR) Booking
        Note over Position Keeping,Current Account: Part 2b: CR Customer's Beneficiary Account
        Payment Execution->>Position Keeping: Record Credit (CR) Booking for LCY Customer Account
        Position Keeping->>Current Account: Authorize Credit (CR) Booking
    end
```