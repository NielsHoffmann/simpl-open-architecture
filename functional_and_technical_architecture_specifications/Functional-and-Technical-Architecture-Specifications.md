**SC1_D1.3.3_Simpl-Open-Functional-and-Technical- Architecture-Specifications_V1.1**

**Table of Contents**

<!-- vscode-markdown-toc -->
* 1. [Scope of this document](#Scopeofthisdocument)
* 2. [Target Audience](#TargetAudience)
	* 2.1. [Changes with respect to the previous version](#Changeswithrespecttothepreviousversion)
		* 2.1.1. [D1.3.1 → D1.3.2](#D1.3.1D1.3.2)
		* 2.1.2. [D1.3.2 → D1.3.3](#D1.3.2D1.3.3)
* 3. [Simpl-Open Description](#Simpl-OpenDescription)
* 4. [Data Space Concepts](#DataSpaceConcepts)
	* 4.1. [Actors and Data Space Deployment](#ActorsandDataSpaceDeployment)
	* 4.2. [Data Space Participant: Tier I and Tier II](#DataSpaceParticipant:TierIandTierII)
	* 4.3. [Anatomy of a Simpl-Open service](#AnatomyofaSimpl-Openservice)
		* 4.3.1. [Built-in Services](#Built-inServices)
		* 4.3.2. [Access-through Services](#Access-throughServices)
		* 4.3.3. [Simpl-Open Service Template - The Echo Service](#Simpl-OpenServiceTemplate-TheEchoService)
	* 4.4. [Access Control & Trust](#AccessControlTrust)
	* 4.5. [Digital Identities integration with EU Digital Identity Framework - eIDAS](#DigitalIdentitiesintegrationwithEUDigitalIdentityFramework-eIDAS)
		* 4.5.1. [eIDAS - EUDI Framework](#eIDAS-EUDIFramework)
		* 4.5.2. [Digital Identities in Simpl](#DigitalIdentitiesinSimpl)
		* 4.5.3. [References](#References)
	* 4.6. [Connector](#Connector)
* 5. [High-Level Architecture](#High-LevelArchitecture)
	* 5.1. [Integration layer architecture](#Integrationlayerarchitecture)
	* 5.2. [Data layer architecture](#Datalayerarchitecture)
	* 5.3. [Infrastructure layer architecture](#Infrastructurelayerarchitecture)
	* 5.4. [Administration layer architecture](#Administrationlayerarchitecture)
	* 5.5. [Governance layer architecture](#Governancelayerarchitecture)
	* 5.6. [Scope covered by the Release 2.1](#ScopecoveredbytheRelease2.1)
* 6. [Architecture Framework](#ArchitectureFramework)
	* 6.1. [Architecture Approach](#ArchitectureApproach)
	* 6.2. [Architecture Principles](#ArchitecturePrinciples)
	* 6.3. [Architecture Patterns](#ArchitecturePatterns)
	* 6.4. [Assumptions and Architecture Decisions](#AssumptionsandArchitectureDecisions)
		* 6.4.1. [Assumptions](#Assumptions)
		* 6.4.2. [Architecture Decisions Record (ADR)](#ArchitectureDecisionsRecordADR)
* 7. [Actors](#Actors)
* 8. [Simpl-Open Functional Architecture](#Simpl-OpenFunctionalArchitecture)
	* 8.1. [ACV - Domain 1 - Onboarding & IAA](#ACV-Domain1-OnboardingIAA)
		* 8.1.1. [Onboarding](#Onboarding)
		* 8.1.2. [Identity Provider](#IdentityProvider)
		* 8.1.3. [Security Attributes Provider](#SecurityAttributesProvider)
		* 8.1.4. [User & Roles](#UserRoles)
		* 8.1.5. [Tier 1 Authentication Provider](#Tier1AuthenticationProvider)
		* 8.1.6. [Tier 2 Authentication Provider](#Tier2AuthenticationProvider)
		* 8.1.7. [Credentials Database/Vault](#CredentialsDatabaseVault)
		* 8.1.8. [Authorisation](#Authorisation)
		* 8.1.9. [Document Validation Service](#DocumentValidationService)
		* 8.1.10. [ACV Dynamic - BP 03A – Onboarding of a new data space Participant - Providers (data - application - infrastructure) & Consumers](#ACVDynamic-BP03AOnboardingofanewdataspaceParticipant-Providersdata-application-infrastructureConsumers)
		* 8.1.11. [ACV Dynamic - BP 03B – Onboarding of a new data space - Participant End-User](#ACVDynamic-BP03BOnboardingofanewdataspace-ParticipantEnd-User)
	* 8.2. [ACV - Domain 2 - Publish and consume resources](#ACV-Domain2-Publishandconsumeresources)
		* 8.2.1. [Schema Management](#SchemaManagement)
		* 8.2.2. [Schema Registry](#SchemaRegistry)
		* 8.2.3. [Catalogue](#Catalogue)
		* 8.2.4. [Query Mapper Adapter](#QueryMapperAdapter)
		* 8.2.5. [Policy Filter Service](#PolicyFilterService)
		* 8.2.6. [Message Broker](#MessageBroker)
		* 8.2.7. [SD Tooling](#SDTooling)
		* 8.2.8. [Validation BE](#ValidationBE)
		* 8.2.9. [Policy Template Datastore](#PolicyTemplateDatastore)
		* 8.2.10. [Contract Template Datastore](#ContractTemplateDatastore)
		* 8.2.11. [Signer Service](#SignerService)
		* 8.2.12. [Contract Consumption Adapter](#ContractConsumptionAdapter)
		* 8.2.13. [EDC Connector Adapter](#EDCConnectorAdapter)
		* 8.2.14. [Connector](#Connector-1)
		* 8.2.15. [Contract Manager (Orchestrator and Backend)](#ContractManagerOrchestratorandBackend)
		* 8.2.16. [Verifiable Credentials Issuer (VC Issuer)](#VerifiableCredentialsIssuerVCIssuer)
		* 8.2.17. [Wallet](#Wallet)
		* 8.2.18. [Triggering Module](#TriggeringModule)
		* 8.2.19. [Infrastructure Provisioner](#InfrastructureProvisioner)
		* 8.2.20. [Infrastructure Provider Storage](#InfrastructureProviderStorage)
		* 8.2.21. [ACV Dynamic - BP 05B - Provider manages resource descriptions](#ACVDynamic-BP05B-Providermanagesresourcedescriptions)
		* 8.2.22. [ACV Dynamic - BP 06 – Consumer searches resources in data space catalogues](#ACVDynamic-BP06Consumersearchesresourcesindataspacecatalogues)
		* 8.2.23. [ACV Dynamic - BP 07 - Consumer and Provider establish a usage contract for selected catalogue items](#ACVDynamic-BP07-ConsumerandProviderestablishausagecontractforselectedcatalogueitems)
		* 8.2.24. [ACV Dynamic - BP 08 - Consumer consumes an infrastructure resource from a Provider](#ACVDynamic-BP08-ConsumerconsumesaninfrastructureresourcefromaProvider)
		* 8.2.25. [ACV Dynamic - BP 09A - Consumer consumes a data resource from a Provider](#ACVDynamic-BP09A-ConsumerconsumesadataresourcefromaProvider)
		* 8.2.26. [ACV Dynamic - BP 09B - Consumer receives a data processing service on a data resource via an application](#ACVDynamic-BP09B-Consumerreceivesadataprocessingserviceonadataresourceviaanapplication)
	* 8.3. [ACV - Domain 3 - Management/Operation of Data Space](#ACV-Domain3-ManagementOperationofDataSpace)
		* 8.3.1. [Simpl-Open Application Component](#Simpl-OpenApplicationComponent)
		* 8.3.2. [Platform API](#PlatformAPI)
		* 8.3.3. [Monitoring Service](#MonitoringService)
		* 8.3.4. [Log Collection Agent](#LogCollectionAgent)
		* 8.3.5. [Log Ingestion Pipeline](#LogIngestionPipeline)
		* 8.3.6. [Infrastructure Metrics Collection Agent](#InfrastructureMetricsCollectionAgent)
		* 8.3.7. [Logs Repository](#LogsRepository)
		* 8.3.8. [Monitoring Space](#MonitoringSpace)
		* 8.3.9. [Logs Visualisation](#LogsVisualisation)
		* 8.3.10. [Reporting](#Reporting)
		* 8.3.11. [Alert Manager](#AlertManager)
		* 8.3.12. [Health Checks](#HealthChecks)
		* 8.3.13. [Application Tracing](#ApplicationTracing)
	* 8.4. [ACV Dynamic - WF 12B - Local Node Logging and Monitoring](#ACVDynamic-WF12B-LocalNodeLoggingandMonitoring)
* 9. [Interfaces](#Interfaces)
	* 9.1. [APIs](#APIs)
		* 9.1.1. [User Interfaces](#UserInterfaces)
* 10. [Traceability from the functional architecture](#Traceabilityfromthefunctionalarchitecture)
* 11. [Open-Source Components Data Model](#Open-SourceComponentsDataModel)
* 12. [Custom Components Data Model](#CustomComponentsDataModel)
	* 12.1. [Conceptual Data Model](#ConceptualDataModel)
		* 12.1.1. [CDM - Domain 1 - Onboarding & IAA](#CDM-Domain1-OnboardingIAA)
		* 12.1.2. [CDM - Domain 2 - Publish and consume resources](#CDM-Domain2-Publishandconsumeresources)
	* 12.2. [Logical Data Model](#LogicalDataModel)
		* 12.2.1. [LDM - Domain 1 - Onboarding & IAA](#LDM-Domain1-OnboardingIAA)
		* 12.2.2. [LDM - Domain 2 - Publish and consume resources](#LDM-Domain2-Publishandconsumeresources)
	* 12.3. [Physical Data Model](#PhysicalDataModel)
		* 12.3.1. [PDM - Domain 1 - Onboarding & IAA](#PDM-Domain1-OnboardingIAA)
		* 12.3.2. [PDM - Domain 2 - Publish and consume resources](#PDM-Domain2-Publishandconsumeresources)
* 13. [Technology Components Views](#TechnologyComponentsViews)
	* 13.1. [TCV - Domain 1 - Onboarding & IAA](#TCV-Domain1-OnboardingIAA)
		* 13.1.1. [TCV Dynamic - BP 03A - Onboarding of a new data space Participant - Providers (data - application - infrastructure) & Consumers](#TCVDynamic-BP03A-OnboardingofanewdataspaceParticipant-Providersdata-application-infrastructureConsumers)
		* 13.1.2. [TCV Dynamic - BP 03B - Onboarding of a new data space - Participant End- User](#TCVDynamic-BP03B-Onboardingofanewdataspace-ParticipantEnd-User)
	* 13.2. [TCV - Domain 2 - Publish and consume resources](#TCV-Domain2-Publishandconsumeresources)
		* 13.2.1. [TCV Dynamic - BP 05B - Provider manages resource descriptions](#TCVDynamic-BP05B-Providermanagesresourcedescriptions)
		* 13.2.2. [TCV Dynamic - BP 06 - Consumer searches resources in data space catalogues](#TCVDynamic-BP06-Consumersearchesresourcesindataspacecatalogues)
		* 13.2.3. [TCV Dynamic - BP 07 - Consumer and Provider establish a usage contract for selected catalogue items](#TCVDynamic-BP07-ConsumerandProviderestablishausagecontractforselectedcatalogueitems)
		* 13.2.4. [TCV Dynamic - BP 08 - Consumer consumes an infrastructure resource from a Provider](#TCVDynamic-BP08-ConsumerconsumesaninfrastructureresourcefromaProvider)
		* 13.2.5. [TCV Dynamic - BP 09A - Consumer consumes a data resource from a Provider](#TCVDynamic-BP09A-ConsumerconsumesadataresourcefromaProvider)
		* 13.2.6. [TCV Dynamic - BP 09B - Consumer receives a data processing service on a data resource via an application](#TCVDynamic-BP09B-Consumerreceivesadataprocessingserviceonadataresourceviaanapplication)
	* 13.3. [TCV - Domain 3 - Management/Operation of Data Space](#TCV-Domain3-ManagementOperationofDataSpace)
* 14. [Technology Deployment View](#TechnologyDeploymentView)
* 15. [Technology Open-Source Products](#TechnologyOpen-SourceProducts)
	* 15.1. [Simpl-Open Technology Roadmap](#Simpl-OpenTechnologyRoadmap)
	* 15.2. [Simpl-Open Technology Choices](#Simpl-OpenTechnologyChoices)
* 16. [Detailed Technical Specifications](#DetailedTechnicalSpecifications)
	* 16.1. [Identification, Authentication & Authorisation](#IdentificationAuthenticationAuthorisation)
		* 16.1.1. [Tier 1 IAA Components](#Tier1IAAComponents)
		* 16.1.2. [Tier 1 Credential](#Tier1Credential)
		* 16.1.3. [Tier 1 User Roles](#Tier1UserRoles)
		* 16.1.4. [Tier 2 IAA Components](#Tier2IAAComponents)
		* 16.1.5. [Tier 2 Credential](#Tier2Credential)
	* 16.2. [Self-Descriptions](#Self-Descriptions)
		* 16.2.1. [Quality Rules](#QualityRules)
		* 16.2.2. [Self-Description Tooling](#Self-DescriptionTooling)
	* 16.3. [Policies](#Policies)
	* 16.4. [Federated Catalogue](#FederatedCatalogue)
		* 16.4.1. [Authentication](#Authentication)
		* 16.4.2. [Graph database](#Graphdatabase)
		* 16.4.3. [File Store](#FileStore)
		* 16.4.4. [Metadata Store](#MetadataStore)
	* 16.5. [Contract](#Contract)
	* 16.6. [Infrastructure Provisioning](#InfrastructureProvisioning)
	* 16.7. [Data Sharing](#DataSharing)
		* 16.7.1. [Consumer pull <sup>151</sup>](#Consumerpullsup151sup)
		* 16.7.2. [Provider push <sup>152</sup>](#Providerpushsup152sup)
	* 16.8. [Logging, Monitoring & Reporting](#LoggingMonitoringReporting)
		* 16.8.1. [Types of logs - Reference model](#Typesoflogs-Referencemodel)
		* 16.8.2. [Use Cases and Types of Logs](#UseCasesandTypesofLogs)
		* 16.8.3. [Business Logging & Monitoring](#BusinessLoggingMonitoring)
		* 16.8.4. [Resource Consumption Logging & Monitoring](#ResourceConsumptionLoggingMonitoring)
		* 16.8.5. [Reporting](#Reporting-1)
* 17. [Introduction and Perimeter of Intervention](#IntroductionandPerimeterofIntervention)
* 18. [DevSecOps Security Architecture related aspects](#DevSecOpsSecurityArchitecturerelatedaspects)
* 19. [Simpl-Open (Product) Security Architecture](#Simpl-OpenProductSecurityArchitecture)
	* 19.1. [Functional Security](#FunctionalSecurity)
	* 19.2. [Technical Security](#TechnicalSecurity)
		* 19.2.1. [Deployment Consideration](#DeploymentConsideration)
		* 19.2.2. [Agent-to-Agent Communication - Details](#Agent-to-AgentCommunication-Details)
		* 19.2.3. [Principles of Operations Security: Technical Accounts for Administration](#PrinciplesofOperationsSecurity:TechnicalAccountsforAdministration)
* 20. [Overview](#Overview)
* 21. [Planning and Design of Clusters](#PlanningandDesignofClusters)
* 22. [Cluster Provisioning and Setup](#ClusterProvisioningandSetup)
	* 22.1. [Environment Onboarding Process](#EnvironmentOnboardingProcess)
* 23. [Security and Access Control](#SecurityandAccessControl)
	* 23.1. [Access Management](#AccessManagement)
	* 23.2. [Mapping of basic roles](#Mappingofbasicroles)
	* 23.3. [Security Checks](#SecurityChecks)
	* 23.4. [Kubernetes best practices](#Kubernetesbestpractices)
* 24. [Continuous Deployment and GitOps](#ContinuousDeploymentandGitOps)
	* 24.1. [Architecture](#Architecture)
	* 24.2. [GitFlow](#GitFlow)
	* 24.3. [CI/CD Pipeline](#CICDPipeline)
	* 24.4. [Release Management](#ReleaseManagement)
	* 24.5. [Helm Charts](#HelmCharts)
	* 24.6. [Argo CD](#ArgoCD)
* 25. [Testing](#Testing)
* 26. [Monitoring and Logging](#MonitoringandLogging)
* 27. [Backup and restore](#Backupandrestore)
* 28. [Deprovision of Environments](#DeprovisionofEnvironments)
	* 28.1. [Step 1: Application Deprovisioning](#Step1:ApplicationDeprovisioning)
	* 28.2. [Step 2: Infrastructure Deprovisioning](#Step2:InfrastructureDeprovisioning)
* 29. [Annex 1 - Architecture building blocks](#Annex1-Architecturebuildingblocks)
	* 29.1. [Integration layer architecture](#Integrationlayerarchitecture-1)
	* 29.2. [Data layer architecture](#Datalayerarchitecture-1)
	* 29.3. [Infrastructure layer architecture](#Infrastructurelayerarchitecture-1)
	* 29.4. [Administration layer architecture](#Administrationlayerarchitecture-1)
	* 29.5. [Governance layer architecture](#Governancelayerarchitecture-1)
* 30. [Annex 2 - Mapping between functional requirements and components](#Annex2-Mappingbetweenfunctionalrequirementsandcomponents)
* 31. [Annex 3 - Non-Functional Requirements](#Annex3-Non-FunctionalRequirements)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->

| ![](./media/image1.jpeg) | EUROPEAN COMMISSION<br/> DIRECTORATE-GENERAL FOR COMMUNICATIONS NETWORKS, CONTENT AND TECHNOLOGY<br/> Future Networks<br /> Cloud and Software<br/> |
|-----------------------   |----------------------|

**Document Control Information:**

| Settings | Value |
| --- | --- |
| Settings | Value |
| Document Title: | D1.3.3 Functional and Technical Architecture Specifications |
| Project Title: | SC1 |
| Document Author: | Sovereign-X |
| Doc. Version: | 1.1 |
| Sensitivity: | Limited |
| Date: | 20/08/2025 |

**Document history:**

Changes to this document are summarised in the following table in reverse chronological order (latest version first).

| Revision | Date | Created by | Short Description of Changes |
| --- | --- | --- | --- |
| Revision | Date | Created by | Short Description of Changes |
| 1.1 | 25 Aug 2025 | Sovereign-X | Updating formatting of API and User interfaces chapters - Re-Submitted for Acceptance |
| 1.0 | 20 Aug 2025 | Sovereign-X | Final version - Submitted for Acceptance |
| 0.1 | 27 Jun 2025 | Sovereign-X | SfR M18 first Iteration - Submitted for Review |

# Introduction

##  1. <a name='Scopeofthisdocument'></a>Scope of this document

The purpose of this document is to describe the functional and technical architecture of Simpl-Open, following the approach further described in the Architecture Approach section. It includes the following content (non-exhaustive list):

- A high-level overview of Simpl-Open architecture vision;

- A description of Architecture Principles, Assumptions and Decisions that drive the Simpl-Open architecture;

- A description of the Simpl-Open architecture from a business, application, data and technology perspective, each of them described using appropriate diagrams (BPMN, ArchiMate, UML);

- A description of the Simpl-Open security architecture.

##  2. <a name='TargetAudience'></a>Target Audience

The intended audience of this document comprises people involved in the architecture, design, integration, testing and maintenance of Simpl-Open.

It mainly targets architects, but can also be helpful for developers, testers and other stakeholders involved in Simpl-Open, as well as stakeholders involved in Simpl-Live or other data spaces interested in integration of Simpl-Open.

###  2.1. <a name='Changeswithrespecttothepreviousversion'></a>Changes with respect to the previous version

####  2.1.1. <a name='D1.3.1D1.3.2'></a>D1.3.1 → D1.3.2

- Add section *"User Interfaces"* into the "*Simpl-Open Application Architecture"*

- Add section *"Custom Components Data Model"* into the "Simpl-Open Data Architecture"

- *"Simpl-Open Security Architecture"* enhanced - *"UI/UX Style Guide"* referenced in the *UIs* section

- Added Health checks and Tracing for Monitoring component

####  2.1.2. <a name='D1.3.2D1.3.3'></a>D1.3.2 → D1.3.3

- Update section "*PDM - Domain 1 - Onboarding & IAA*"

- Update section "*LDM - Domain 1 - Onboarding & IAA*"

- Update section "*CDM - Domain 1 - Onboarding & IAA*"

- Update section "*ACV - Domain 1 - Onboarding & IAA*" to include Document Validation and Hashicorp Vault technology

- Update section "*TCV - Domain 1 - Onboarding & IAA*" to include Document Validation and Hashicorp Vault technology

- Update section "*TCV Dynamic - BP 03A - Onboarding of a participant - Tier II*"

- Update section "TCV Dynamic - BP 03B - Onboarding Tier 1 - Organisation Local IDP(Directory) Connection/Mapping" to include Document Validation and Hashicorp Vault technology

- Update section "*ACV Dynamic - BP 03A - Onboard a Participant*" to include ArchiMate Refactoring, traceability with BP03A and Document Validation Service

- Update section "*ACV Dynamic - BP 03B - Connect/map Organisation Local IDP (Directory)*" to include ArchiMate cleanup and traceability with BP03B

- Update section "*APIs*" to include IAA OpenAPI definition, AsyncAPI definition, API descriptions

- Update section "*Data Space Concepts*" to include a the new "Anatomy of a Simpl-Open service" section

- Update section: "*ACV - Domain 2 - Publish and consume resources*" with new components & APIs to include EDC Connector Adapter, Validation Service and Contract Consumption Adapter

- Update section: "*ACV Dynamic - BP 05 - Add or Update Resource (Publish) on Catalogue*"

- Update section: "*ACV Dynamic - BP 09A - Consumer consumes a data resource from the provider*"

- Update section: "*ACV Dynamic - BP 09B - Consumer receives data processing service over a dataset via an Application*"

- Update section: "*TCV - Domain 2 - Publish and consume resources*" with new components & APIs to include EDC Connector Adapter, Validation Service and Contract Consumption Adapter

- Update section: "*TCV Dynamic - BP 05 - Add or Update Resource (Publish) on Catalogue*"

- Update section: "*TCV Dynamic - BP 09A - Consumer consumes a data resource from the provider*"

- Update section: "*TCV Dynamic - BP 09B - Consumer receives data processing service over a dataset via an Application*"

- Update section: "*APIs*" to include EDC Connector Adapter, Validation Service and Contract Consumption Backend

- Update section: "*ACV Dynamic - BP 08 - Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider*"

- Update section: "*TCV Dynamic - BP 08 - Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider*"

- Update section: "*Technology Deployment View*"

- Add "*Architecture Patterns*" section into the "*Architecture Framework"* and remove "*Annex 4 - Architecture Patterns*"

- Remove section "*List of Business Processes*" and referred to the website instead

- Update section "*Self-Description Tooling*" to remove the Flow Diagram (duplication with ACV Dynamic)

- Update section "*Simpl-Open Application Architecture*"

- Update section: "*APIs*" to include post-configuration and decommissioning

- Update section: "*Simpl-Open Technology Choices*" to include Terraform related technologies

- Update section: "*User Interfaces*" with the Infrastructure Deployment Script Management UI

- Update section: "*Infrastructure Provisioning*"

- Updated section "*Annex 2 - Mapping between functional requirements and components*" with latest list of requirements

- Update section: "*Open-Source Components Data Model*" to include OpenTofu

- Add section "*Digital Identities integration with EU Digital Identity Framework - eIDAS*" in the "*Data Spaces Concepts*" section

- Update section: "*Simpl-Open Security Architecture*" with updated diagrams

- Update section: "*LDM - Domain 2 - Publish and consume resources*" with updated Infrastructure Provider fields

- Update section: "*PDM - Domain 2 - Publish and consume resources*" with updated Infrastructure Provider fields

- Update "*Architecture Decisions Record*" with latest decisions

- Updated ACV Dynamic - BP 05B - Publish and consume according to BP and renamed to ACV Dynamic - BP 05B - Manage resources

- Removed (and replaced by ACV Dynamic - BP 05B - Manage resources):

  - ACV Dynamic - BP 05B - Request sd

  - ACV Dynamic - BP 05B - Retrieve status

  - ACV Dynamic - BP 05B - Update SD status

# Simpl-Open High-Level Overview

##  3. <a name='Simpl-OpenDescription'></a>Simpl-Open Description

With the ongoing exponential growth of data, there is a pressing need within the European Union to provide access to resilient and competitive data storage and processing capacities for both the private and the public sector. In particular, the European Commission aims to address the need for more data sharing and decentralised data processing closer to the user (at the edge). It is also critical to deploy EU data services in the public and private sectors to grant Europe a leading status as a data-driven society and improve data usage within the European Union. The data services of various organisations within the same industry sector should be abstracted into sector-specific Data Spaces. This could bring several benefits, such as greater productivity, improvements in health and well-being, adaptation to environment and climate change, transparent governance and convenient public services.

To support the above-mentioned objectives, the European Commission is creating an Open-Source, multi- vendor, large-scale, modular and interoperable middleware called "Simpl-Open". Simpl-Open will be the basis for a European Cloud Federation enabling the operation and interconnection within and in between various European data spaces and the safe migration of the users to the cloud.

Simpl-Open will federate data, application and infrastructure across the European Union with secure, resilient, energy efficient and accessible cloud-to-edge capabilities. It will allow EU stakeholders to pool together resources to create more business value, increase resource usage efficiency and reduce costs and duplication of efforts.  Simpl-Open considers both the public sector as well as EU business as core stakeholders. Using the features provided by Simpl-Open, an open marketplace for EU resources will be created that enables energy-efficient reuse of efforts achieved by other EU participants.

The following figure displays how the architecture vision of Simpl-Open maps the five actor groups (see definition in Actors section) and different Data Spaces:

![](./media/image4.png)

At the core of Data Spaces lie the five types of actors that Simpl-Open considers. These actors are a symbolic representation of a distributed network of cooperating parties in an open ecosystem.  Simpl-Open, represented by the Simpl-Open Agent, spans across these actors, enabling asset sharing between them. It provides common services on which Data Spaces can be built. Simpl-Open stays agnostic to the specifics of a particular Data Space, allowing additional Data Space specific services to be added on top of Simpl-Open. This added layer can, for example, contain standards on data representation, enforce common quality certifications, or define peer review rules to assess data quality. The Data Space specific services tailor the ecosystem beyond simple sharing of assets; they make sure those assets become valuable to participants.

Simpl-Open does not only aim to be used to build Data Spaces but it also creates interoperability between Data Spaces. As multiple Data Spaces incorporate Simpl-Open, Data Spaces become more connected. This enables services to cross the boundaries of specific Data Spaces. Such services will initially be more limited, as Simpl-Open cannot capture the details of all different Data Spaces. It will be up to the user to deal with the specifics of each Data Space in interpreting the assets that it obtains. To make this illustrative view more tangible, the following figure presents an example of how a set of distributed actors might interconnect to form a Data Space. It is important to note that this figure displays one possible scenario of many possible ways different participants might interact. The number of participants in a Data Space or the number of stakeholders behind a single actor is only limited by its technical feasibility. This implies that large numbers of participants and stakeholders can interact simultaneously.  The Simpl-Open Agent in the figure serves as an abstract component that actors need to deploy to become part of the Data Space.

![](./media/image5.png)

It is important to note that each of these displayed actors are an abstraction to the internal systems of one or more stakeholders. The deployment of Simpl-Open in a Data Space can have various degrees of granularity. The stakeholder behind an actor can be an individual user that has the capabilities to deploy a Simpl-Open Agent or can be an entire data sharing initiative on its own. It is up to the Data Space governance authority to decide how Simpl-Open best provides value and what level of granularity of the deployment fits best.

##  4. <a name='DataSpaceConcepts'></a>Data Space Concepts

This section defines general concepts that are necessary for a good understanding of the Simpl-Open documentation and ecosystem in general.

###  4.1. <a name='ActorsandDataSpaceDeployment'></a>Actors and Data Space Deployment

As described above, a Data Space consists of **actors** (individuals or entities) who need to interact with each other. In Simpl-Open, it is assumed that individuals (called **end-users**) are always part of an entity (called **participant**). A participant can operate one or multiple **node**(s) which represent a distinct and/or isolated set of IT resources and can participate to different Data Spaces with various participant **roles** (including Data Provider, Application Provider, Consumer, Infrastructure Provider and - exactly one - Governance Authority). Nodes can also be spread across physical locations.

Example: a university (= **participant**) which embodies students, researchers or accountants (= **end-users**). The university has a dedicated network (with connected IT resources) for its sciences department (= the sciences **node**) hosted in Paris (= **physical location**) and a dedicated network for its economy department (= the economy **node**) hosted in Rome (= **physical location**). The sciences department might want to offer the results of its researches (= data provider **role**) to a science-related Data Space while the economy department might want to consume data (= consumer **role**) from an economy-related Data Space.

**Simpl-Open Agent** is a middleware, to be deployed on each node, acting as a local gateway for secure communication within a Data Space. The following diagram illustrates this deployment view:

![](./media/image6.png)

The following diagram translates the above deployment view into a data domain model to better understand the relationship and cardinality between the different entities.

![](./media/image7.png)

###  4.2. <a name='DataSpaceParticipant:TierIandTierII'></a>Data Space Participant: Tier I and Tier II

Only the HL concepts of Tier I and Tier II are presented here as it is required for a good understanding of the next sections. More details can be found in the Simpl-Open Application and Technology Architecture, especially related to Domain 1.

Identification, authentication and authorisation are of paramount importance within a Data Space.

The identification must be supported by the governance authority. This authority is in charge of reviewing the identity details of organisations that want to participate in the Data Space. If the authority approves the participation of and organisation in the Data Space, it provides a proof of identification that the organisation installs in its Simpl-Open Agent. With this proof, the participant authenticates itself to other Data Space participants and other participants define authorisation rules based on the verifiable identity.

The identification system plays an important role in two functionalities of Simpl-Open:

1. Establish secure communication channels;

2. Provide the information on which participants can base themselves to define access and usage policies.

To keep the identification system manageable in a large-scale environment, the identification is split into two tiers:

1. The **first tier** manages the identification, authentication and authorisation of the organisation's members (humans or machines) to use the Simpl-Open Agent of their organisation;

2. The **second tier** identifies and authenticates the organisation as a whole in the Simpl network.

The figure below depicts this two-tier approach:

![](./media/image8.png)

In the **first tier**, the Simpl-Open Agent connects to the preferred IAA system of the organisation: EU Login, eID, Microsoft AD, OpenID Connect, etc. This mechanism is already well established and not unique to Simpl.

The **second tier** involves the machine-to-machine authentication and identification of an organisation in the Simpl network. Each organisation holds an "Identity" file to support the identification, authentication and authorisation of the organisation in the Data Space. Recalling the two functionalities that the IAA supports, the necessary content of this Identity file becomes apparent:

- For the **establishment of a secure communication channel between participants (1)**, the Identity file should contain a proof of the organisation’s public key. Each Data Space participant will create a cryptographic public/private keypair that is used in the asynchronous authentication mechanisms needed to establish a communication channel. An example of how such a secure communication channel can be established is the well-known TLS/SSL protocol. The Identity file associates the public key of an organisation to its identity. Proving the identity of the organisation then becomes proving the possession of the private key that belongs to the respective public key. This way, the organisation can be authenticated in the network and a secure communication channel can be established.

- **Access control and authorisation by providers (2)** can be performed based on custom identity attributes of an organisation.  Examples of such attributes are the organisation name, geographical location, whether it is a private or public institution, etc. Based on these attributes, providers can define access and usage policies for their resources. For example, a provider can open a resource to all public institutions, or to all participants from a specific Member State. On the other hand, the access control policies can be more stringent and access is only allowed for a specific organisation. The Identity file proves the attributes of an organisation and, as such, ensures the trust on which a provider can rely to enforce their access control.

###  4.3. <a name='AnatomyofaSimpl-Openservice'></a>Anatomy of a Simpl-Open service

Simpl-Open is deployed within the participant organization's premises (e.g., data center) and is intended to be connected to the internet via a firewall. Only the Tier 2 Gateway is designed to be exposed through the firewall, enabling agent-to-agent communication.

The Tier 1 Gateway is intended to remain privately accessible within the organization's internal network.

Simpl-Open Agents consist of a tailored set of Simpl-Open services, depending on the participant's role (e.g., Consumer, Data Provider, Infrastructure Provider, Application Provider).

Each Simpl-Open service includes the following components:

- **Tier 1 Frontend**: Accessible by the organization's end users, this interface provides access to the agent’s functionalities.

- **Tier 1 Gateway**: Secures internal traffic and enforces Role-Based Access Control (RBAC) policies.

- **Local Tier 1 Backend**: Located behind the Tier 1 Gateway, it delivers local services to the agent and may also interact with remote Tier 2 Backends.

- **Tier 2 Gateway**: Secures inter-organizational communications and enforces Attribute-Based Access Control (ABAC) policies.

- **Remote Tier 2 Backend**: Accessed through the Tier 2 Gateway, it offers services to external agents.

- **Local Resource (Data/Infrastructure/Application)**: Resources owned by the organization but external to the Simpl-Open Agent, accessible through the Local Tier 1 Backend.

- **Remote Resource (Data/Infrastructure/Application)**: Resources owned by another organization and external to its Simpl-Open Agent, accessible through the Remote Tier 2 Backend.

![](./media/image9.png)

According to the Architecture Vision documents, services are categorized into two types: Built-in Services and Access-Through Services.

####  4.3.1. <a name='Built-inServices'></a>Built-in Services

Built-in services are services that Simpl-Open offers to end users and are completely implemented by the middleware.

##### Local Built-in Services

An example of a local Built-in Service is the User & Roles component.  This service enables agent administrators to manage users and roles locally within the scope of the agent.

![](./media/image10.png)

##### Cross-Agent Built-in Services

The Catalog is an example of a Cross-Agent Built-in Service. It allows the local Tier 1 Catalog Backend of a consumer to interact with the Remote Tier 2 Catalog service provided by the Governance Authority.

![](./media/image11.png)

####  4.3.2. <a name='Access-throughServices'></a>Access-through Services

This kind of service enables access to the Application/Data/Infrastructure resources that providers can offer through the Simpl-Open middleware.

##### Local Access Through

A Local Access-Through Service enables an external application (or frontend) to access to a participant's internal resource via the local Tier 1 component. Currently, none of the services within Simpl-Open operate in this manner.

![](./media/image12.png)

##### Remote Access Through

A Remote Access-Through Service enables access to a remote resource via the local Tier 1 component, which communicates with the remote Tier 2 component through Tier 2 communication.

![](./media/image13.jpeg)

####  4.3.3. <a name='Simpl-OpenServiceTemplate-TheEchoService'></a>Simpl-Open Service Template - The Echo Service

The echo service is an example of cross-agent built-in service that allows to check if the connection and the attribute exchange between participant is working. A boilerplate example of the Echo local and remote backend has been open sourced [here](https://code.europa.eu/simpl/simpl-open/development/iaa/echo-backend)<sup>2</sup>.

![](./media/image14.png)

###  4.4. <a name='AccessControlTrust'></a>Access Control & Trust

How IAA works at a high level:

1. **Roles** are used to enforce **RBAC** (role-based access control) to end users that access Simpl-Open functionalities in tier 1;

2. **Identity Attributes** are used to enforce **ABAC (**attributes-based access control) in the agent-to-agent (node-to-node) communication in tier 2;

3. **Assignable Identity Attributes** are used to be assigned to **Roles** enabling end users belonging to those roles to act on behalf of the Participant in a certain context.

**Second Tier IAA - X.509 certificates with dynamic attribute provisioning**

1. <https://code.europa.eu/simpl/simpl-open/development/iaa/echo-backend>

For clarification purposes, next an example is shown on how Tier II will work in practice:

1. **-** John **Doe** logs into the **Consumer** IAA Tier 1 System.

1. **-** IAA Tier 1 System retrieves user roles from Simpl-Open Agent **User roles** module and assign to **John Doe** the rights to access the Data Space functionality through **Consumer**'s Simpl-Open Agent, from now on all actions performed by **John Doe** are actually performed by the Simpl-Open Agent of **Consumer** which in turn interacts with the other Simpl-Open Agents (Provider and/or Data Space built-in capabilities).

1. **-John Doe** makes the infrastructure request to the **Provider** Simpl-Open Agent that validates it against the **Access Control and Trust** capability.

1. **- Provider** and **Consumer** authenticate each other using the mutual x509 TLS Authentication.

1. **- Provider** and **Consumer** verify validity of the x509 certificate through the Identity provider federation.

1. **- Provider** enforces access control policy based on embedded identity attributes and authorise **Consumer** Simpl-Open Agent.

1. **- Consumer** requests his own identity attributes ephemeral proof to **Identity provider federation**.

1. **- Identity provider federation** responds to **Consumer** ephemeral proof with identity attributes.

1. **- Consumer sends** ephemeral proof with identity attributes to **Provider**.

1. **- Provider** checks and validates the ephemeral proof, then enforces access control policy based on embedded identity attributes and authorises **Consumer** Simpl-Open Agent.

1. **-** Once verification against **Access Control and Trust** is successfully passed, the **Provider** uses his own **Infrastructure/User data services** module to fulfil received requests:

1. **- Provider** checks the policies querying **Contracts** module.

1. **- Provider** enforces retrieved contract policies.

1. **-** Activate the **Provisioning** module to fulfil the requested resource. **4 - Provider** returns an affirmative response to **Consumer** request. The process explained above is depicted below:

![](./media/image15.png)

###  4.5. <a name='DigitalIdentitiesintegrationwithEUDigitalIdentityFramework-eIDAS'></a>Digital Identities integration with EU Digital Identity Framework - eIDAS

In Simpl Open project, **Digital Identities** are the basis on which IAA core functionalities are built (Governance Authority relies on a x509 Certification Authority building block to issue and manage the digital identity to the Participants that onboard) and are used exclusively for tier 2 Authentication; furthermore, a full integration with the EUDI Framework (planned in the Simpl Open roadmap) will enable the middleware to be used in all possible scenarios, from the least to the most demanding in terms of trust and regulation compliance. On this page, it will be described how these digital identities are used and how the middleware is designed to integrate with the EUDI Framework.

####  4.5.1. <a name='eIDAS-EUDIFramework'></a>eIDAS - EUDI Framework

Consists of 2 main elements that represent the main functionalities offered and precisely:

##### Trust Services

*Create and validate electronic signatures, seals, time stamps, delivery services and certificates for website*

*authentication.*

###### eSignature

*Create and verify electronic signatures in line with European standards.*

This is the European Commission's digital building block that was created to enable applications to integrate with eIDAS Trust services

##### Electronic Identification

Electronically identify users from all across Europe.

###### eID

*Offers digital services capable of electronically identifying users from all across Europe.*

This is the European Commission's digital building block was created to enable applications to integrate with eIDAS Electronic Identification

The 2 elements will be joined in the EUDI Wallet that will be used for both Electronic Identification and Qualified Electronic Signatures

![](./media/image16.png)

####  4.5.2. <a name='DigitalIdentitiesinSimpl'></a>Digital Identities in Simpl

Digital identities in Simpl-Open are split into two kinds:

1. Issued by the Governance Authority and exclusively dedicated to IAA
    operations like intra-agent secure communication (mTLS),ABAC
    policies enforcement, etc.

2. Used for both electronic identification and electronic signatures,
    and Simpl- Open is designed to permit the selection of the
    electronic signature level that best fits the scenario to cover
    (e.g. a qualified electronic signature for

contracts, and advanced electronic signature for service offering self-descriptions)

![](./media/image17.png)

##### Electronic Identification Use Cases (applicable only on Tier 1)

###### Onboarding using Electronic Identification

Dataspace Governance Authority can decide to use the identification information provided by eID during the onboarding process to simplify and speed up the approval of the onboarding request.

###### Participants' end users (both Consumer/Providers organisations) login and access the Agent functionalities using Electronic Identification

Organisations, like for example universities, can decide to rely on the identification information provided by eID to identify and give roles/permissions to their end users.

##### Trust Services

###### Participants' end users eEIDAS electronic Signatures

In contexts where the Dataspace Governance Authority require that a certain participant end user (e.g. the legal representative of a Participant) sign Contracts, SLA, Terms and Conditions, Agreements, etc, using Qualified Electronic Signatures.

###### Participants decide when the eIDAS QES is required

In contexts where a Data Provider require that for a certain Service Offering additional Contracts, SLA, Terms, and

Conditions, Agreements, need to be signed by the Consumer using Qualified Electronic Signatures.

####  4.5.3. <a name='References'></a>References

eIDAS - EUDI Framework -
[https://eidas.ec.europa.eu/efda/home\#/screen/home](https://eidas.ec.europa.eu/efda/home%23/screen/home) eSignature -
<https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eSignature> eID -
<https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/eID>

###  4.6. <a name='Connector'></a>Connector

The [IDSA Reference Architecture Model](https://docs.internationaldataspaces.org/ids-knowledgebase/ids-ram-4/layers-of-the-reference-architecture-model/3-layers-of-the-reference-architecture-model/3-1-business-layer/3_1_1_roles_in_the_ids#basic-roles-in-the-international-data-space)<sup>3</sup> defines the connector as being the technical core component required for a participant to join a Data Space.

[DSSC](https://dssc.eu/space/bv15e/766062287/7%2BInteroperability)<sup>4</sup> defines the connector as a technical software component that is run by (or on behalf of) a participant and that provides connectivity with similar components run by (or on behalf of) other participants, to enable the secure and trusted sharing of data.

A connector can provide more functionality than what is strictly related to connectivity. The connector can offer technical modules that implement data interoperability functions, authentication interfacing with trust services and authorisation, resource description, contract negotiation, etc.

DSSC uses “participant agent services” as the broader term to define these services.

[DSSC](https://dssc.eu/space/BVE/357075035/Functional%2BOverview%2Bof%2BComponents)<sup>5</sup> also distinguishes the 2 major components that make up a connector:

- The **control plane** is responsible for deciding how data is
    managed, routed and processed. For example: the control plane
    handles the identification of users and the handling of access and
    usage policies.

- The **data plane** handles the actual exchange of data.

This implies that the control plane by its nature can be standardised to a high-level, while the data plane is likely to be different for each Data Space (as different types and sorts of data exchange take place in each Data Space).

The data plane needs to be integrated with the control plane to ensure that it can work with the necessary control mechanisms.

DSSC identifies the different categories of components within a Data Space, making a distinction between the (1) participant agent (= connector in DSSC vocabulary) and (2) shared services:

Within the control plane, several components can be identified:

- A Participant Wallet: providing participants with the ability to
    store and exchange identities and other attestations. For instance,
    in the form of Verifiable Credentials.

- A Data, Services & Offerings Catalogue: providing participants with
    the ability to share (on a technical level) the data, services and
    offerings which are provided through the data plane.

1. [https://docs.internationaldataspaces.org/ids-knowledgebase/ids-ram-4/layers-of-the-reference-architecture-model/3-layers-of-the-reference-architecture-model/3-1-business-layer/3\_1\_1\_roles\_in\_the\_ids\#basic-roles-in-the-international-data-space](<https://docs.internationaldataspaces.org/ids-knowledgebase/ids-ram-4/layers-of-the-reference-architecture-model/3-layers-of-the-reference-architecture-model/3-1-business-layer/3_1_1_roles_in_the_ids#basic-roles-in-the-international-data-space>)

2. [https://dssc.eu/space/bv15e/766062287/7+Interoperability](https://dssc.eu/space/bv15e/766062287/7%2BInteroperability)

3. [https://dssc.eu/space/BVE/357075035/Functional+Overview+of+Components](https://dssc.eu/space/BVE/357075035/Functional%2BOverview%2Bof%2BComponents)

- Components for Contract Negotiation: providing participants with the
    ability to share data access and usage policies with others in the
    Data Space and to enforce these on the data plane. For instance: to
    create an authorisation registry, which - based on policies - can
    determine who gets access to a certain data set or service.

On the data plane there is the actual transfer process. As indicated before, the data plane is likely to be highly application specific. It should however work in conjunction with the control plane, e.g. to ensure that no data sharing can start before certain conditions are met (identification, contract negotiation, etc.).

Note that components of the connector can have different granularities. They can be conceived as an integrated component, but they can also consist of multiple (packaged) components (e.g. with a separated, but linked, component for Participant Wallet).

Concretely for Simpl-Open, a connector is used to implement the 3 parts of the IDSA Data Space Protocol :

1. Publication and request of catalogue items - mapping to Data,
    Services & Offerings Catalogue component of the control plane ;

2. Contract negotiation - mapping to Contract Negotiation component of the control plane;

3. Data transfer process - mapping to the Data Plane.

The control plane of the connector is also used as orchestrator between the 3 parts.

The current implementations of connectors do not cover all the needs envisioned in Simpl-Open and therefore extension points are planned, for instance, to cover the infrastructure provisioning.

##  5. <a name='High-LevelArchitecture'></a>High-Level Architecture

This section elaborates on the High-Level Architecture of Simpl-Open.
It presents the capabilities of Simpl- Open and the building blocks that support these capabilities. It is important to remark that the high level architecture lays out the capabilities of Simpl-Open as a whole. How these capabilities are realised is then described in the following sections of the document.

Five architectural layers describe Simpl-Open: the integration layer, the data layer, the infrastructure layer, the administration layer and the governance layer.

1. <https://ec.europa.eu/newsroom/dae/redirection/document/86241>

<!-- -->

1. The **integration layer** contains the capabilities that enable
    participants to integrate with each other in a secured and trusted
    manner. This is required for the well-functioning of a Data Space
    integrating Simpl-Open. These capabilities regard security, access
    control and trust, resource discovery, federation management,
    network and IT application framework.

2. The **data layer** encompasses the capabilities to enable the
    exchange of data resources and applications. Simpl-Open offers data
    consumers the means to access different types of data from different
    providers, enabling interoperability between providers and
    consumers. The layer contains the capabilities to share as well as
    manage data and applications and perform basic analysis.

3. The **infrastructure layer** has similar responsibilities for
    managing infrastructure resources. This layer allows Simpl-Open to
    connect to third-party infrastructure resources, such that end users
    can, for example, execute applications on them. Simpl-Open does not
    provide infrastructure itself but allows infrastructure providers to
    open up internal infrastructure towards Data Space participants.
    Both elemental computing and storage resources (e.g. virtual
    machines, file system storage) as well as PaaS services (e.g.
    databases, AI hardware) can be provided. The infrastructure layer
    allows end users to utilise and manage infrastructure resources
    offered by infrastructure providers.

4. The **administration layer** vertically spans the data,
    infrastructure and integration layers. It provides supporting
    capabilities for the well-functioning of the other layers, as well
    as for the administration of Simpl-Open. The administration layer
    allows actors to operate their components in the Data Space.

5. Last, the **governance layer** addresses transversal capabilities
    that apply to all the aforementioned layers as it provides
    contingency measures against issues the participants might find
    while using Simpl-Open. The two main capabilities in this layer are
    composed of human task forces that either support the participants
    in finding solutions to technical problems or trigger a response
    action against security threats in the form of a Computer Security
    Incident Response Team (CSIRT).

Each of these five layers is further detailed in the following sub-sections.

Two types of capabilities are distinguished: user capabilities and supporting capabilities. The user capabilities represent the capabilities that are offered to the users of Simpl-Open. Not all users will need the provided capabilities of Simpl-Open. Organisations acting as a data provider will, for example, not require the user capabilities of the infrastructure layer. The supporting capabilities enable a correct functioning of the user capabilities. They do not add immediate value to Simpl-Open actors but run in the background to support the user capabilities. Simpl-Open actors also do not directly interact with the supporting capabilities.

![](./media/image19.jpeg)

The capabilities (depicted with light yellow boxes) group a set of building blocks (depicted with light orange or yellow boxes) that are required for Simpl-Open to provide that capability to users. This vocabulary is aligned to Togaf methodology.

It must be noted too that another distinction is made in each of the layers between building blocks that can be accessed through Simpl-Open and building blocks that are built into Simpl-Open. This is an important distinction, as building blocks that are accessed through Simpl-Open translate to software components that are compatible with existing solutions through their APIs. Building blocks that are built into Simpl-Open require the absorption of possible existing solutions into the software stack of the platform.

![](./media/image20.jpeg)

The architecture of Simpl-Open follows a loosely coupled self-contained architecture which groups components into building blocks, capability by capability. This approach permits the deployment Simpl-Open agent in different flavours depending on the type of participant, e.g. an Infrastructure Provider requires a different subset from the full Simpl-Open stack than a Data Provider. This modular architecture within a Data Space is presented on the following figure:

![](./media/image21.png)

The following sub-sections describe how the capabilities interact and offer functionalities to participants.

Details on the smallest scale building blocks are explained in Annex 1.

###  5.1. <a name='Integrationlayerarchitecture'></a>Integration layer architecture

The integration layer provides the capabilities for participants to securely and trustfully integrate with each other.

Consumers can find resources of a Data Space through the tooling provided by the **Resource**

**discovery** capability. First, providers make their resources (data, application or infrastructure) discoverable by submitting a well-structured metadata description of their resources – in a standardised format. Then consumers can query the catalogues to find suitable resources within the Data Space. These catalogues describe the content of the resources, how to consume them and the policies that apply on this usage.

In the widespread context of Simpl-Open, **Security** is crucial to protect EU resources. As it will be described in Annex 1, security capabilities are constantly active. The agreed level of security encryption and integrity on every data transmission or resource deployment must be granted for the consumer at any time. For this reason, any provision of a resource will be inevitably deployed along with the security block, providing strong end-to-end security guarantees of all data that is handled by Simpl-Open.

Related to the security capabilities, the functions gathered by **Access control & Trust** capability will be constantly required whenever any participant (consumer, provider or governance authority) accesses Simpl- Open. Mapping end user roles with participant attributes (Role-Based Access Control - RBAC & Attribute- Based Access Control - ABAC), as well as authorisations to proceed with an action are addressed here. In this sense, every relation of the user with a data layer building block or infrastructure provisioning is closely screened by the Access Control & Trust. Simpl-Open will provide identification, authentication and authorisation (IAA) building block for communication between Data Space participants and integrate existing IAA systems of participating organisations for IAA of users within the organisation. To ensure that all access and usage policies are effectively enforced within the Data Spaces, Simpl-Open provides a policy

enforcement capability. It also provides the necessary capabilities to submit/review/approve onboarding requests and deliver to the applicant the necessary security credentials to join a Data Space.

The **Network** capability contains building blocks for the establishment of secure network connections using technologies like virtual private networks. Additionally a firewall protects unwarranted access to Simpl-Open components and backend services. These network capabilities are relevant for connecting to infrastructure resources, as well as setting up the communication channels for data and application transfers.

The **Federation management** capability encompasses the general orchestration, as well as the supervision of the building blocks. It will oversee that the main principles of federation and interoperability are met by providing the means to connect resources.
The federation management will encompass the needed configuration parameters for a well-functioning of Simpl-Open components. Such parameters may include the servers to connect to, rules concerning the lifecycle of recorded data, network configuration and other parameters.

Finally, the **IT Application Framework** capability provides the necessary capabilities for the Data Spaces to deploy the building blocks in accordance with the proposed architecture (e.g. API Gateway, circuit breaker, service mesh, etc.).

Crucially, the Integration layer acts as an entry door towards the other layers. Below sections describe how the Data and Infrastructure layer are organised. The data layer provides blocks related to applications and data, whereas the infrastructure layer provisions computing, storage and other infrastructure resources.

When a consumer needs to access any of the building block belonging to the Data layer, the Access control & Trust capability is triggered to assure the right permissions are given. Additionally, authentication and authorisation mechanisms are a prerequisite for executing the Data layer building blocks, such as the Application or Data sharing capabilities.

Once the Integration layer confirms the identity and the role of the end user, the contract capability of the administration layer is activated in order to verify the terms agreed and the Service Level Agreements. After this process, data building blocks can be executed.
The explanation above concerning data building blocks is applicable to the Infrastructure layer building blocks in case the consumer is intending to access computing, storage, or other infrastructure resources. Nevertheless, it will be common to combine data and infrastructure resource usage by means of a distributed execution. It must be noted that beyond the usage of data and infrastructure resources in combination, independent use of infrastructure or data alone will be a possibility as well.

When considering the security and orchestration needs for the global usage of any of the Data and Infrastructure layers building blocks, the Integration Security and Federation management will be responsible of the correct encryption and verification deployments, assuring as well a correct allocation and interoperability of the resources. It must be noted however that both the Data and the Infrastructure layers will hold their own local orchestration blocks as explained in their respective sections.

###  5.2. <a name='Datalayerarchitecture'></a>Data layer architecture

Two prominent capabilities are the **Application sharing** and **Data sharing**. These contain the building blocks required for providers and consumers to exchange both data and applications. The capabilities create the connection between stakeholders to share data and application resources. The data sharing capability encompasses several functions including management of various types of data sharing, from transferring a single, few megabyte file, to transferring a terabyte-sized data dump. The Simpl-Open architecture foresees a simple data transfer mechanism and two special types of data transfer: bulk transfer and data streaming. A datastore connector handles the connection to the backend data store of the data provider, which can vary from a simple file storage to a relational database system.
Additionally, this layer addresses a number of scenarios where **Data processing** tools will be desirable to process data as near as possible to the source.

Among these tools, data anonymisation tools support data providers and consumers to protect the privacy

of data owners. On top, **Data governance** tools are offered by Simpl-Open for consumers and providers who can verify the integrity and quality of the required datasets.

**Sharing applications** is similar to sharing data. Indeed, at their core, applications are no more than a collection of data that is marked to be executable. However, specifics of application sharing come in terms of formats and the fact that usually multiple files need to be combined correctly to be able to run the application. It also adds additional considerations to handle the security of executable code and the trust that consumers have in the provided application.
Simpl-Open will define the procedures to use for sharing applications.
The application sharing capability considers three types of applications: full-fledged software packages, isolated algorithms and machine learning models. Each type of tool comes with different specifics and runtime environment requirements that Simpl-Open should adhere to.

Additional building blocks of the data layer orchestrate data resources across Simpl-Open actors. The **Data orchestration** and **Distributed execution** capabilities allow actors to pool together data from different sources and manage partial sets of data across infrastructure providers when executing distributed applications. The combination of these capabilities allows consumers to gather data from different providers and spread it over distributed infrastructure where data is fed into an application.

###  5.3. <a name='Infrastructurelayerarchitecture'></a>Infrastructure layer architecture

The capabilities provided by this layer enable the consumers to easily provision the necessary computing

and storage resources to execute their workloads in a secure and energy-efficient way.

The ***infrastructure orchestration*** automates the provisioning of the infrastructure resources to enable the various infrastructure providers to interconnect and get exposed via a standard interface.
The ***distributed execution*** allows the consumer to deploy applications and execute computations close to the data.

The ***cloud & edge computing*** capability provides the opportunity to provision various resources to execute computations or store data in the environment of their choice. The ***platform-as-a-service** building blocks* provide several database engines and other platform-level resources. Finally, the ***HPC*** capability permits the consumer to perform complex calculations at high speed by providing a cluster of high-performance computers.

The infrastructure building blocks can be easily combined with each other to create even more value for the consumer. For instance, after successfully analysing certain data with the help of the provisioned *PaaS* analytical resources or the *HPC* capability, the consumer may want to store the used datasets and/or the results of their calculations. In this case, the *PaaS* storage building block can easily fulfil the storage needs of the end user*.* In case a consumer would like to develop a stand-alone application, they may also use various *PaaS* resources at the same time. They can leverage the different storage options to store each sort of data in the most efficient manner (e.g. the transactional data in a transactional database, while the sensor data in a NoSQL database). Besides, they can use the *cloud & edge computing* capabilities to deploy and run their applications and the *distributed execution* capability even enables them to run the code close to the edge.

###  5.4. <a name='Administrationlayerarchitecture'></a>Administration layer architecture

The administration layer addresses the main capabilities that will assure the correct delivery of capabilities within Simpl-Open. Despite being depicted as isolated bubbles, capabilities and building blocks are strongly related and further discussed (see Annex 1). The function of this layer can be described as a set of supervision and management functions that will lead to a better control and interoperability of the rest of Simpl-Open building blocks. Along with the later described governance layer, it will play an executive role within Simpl-Open.

Whenever a consumer accesses a resource through Simpl-Open, the **Contracts** capability will determine if the licenses are correctly delivered. It will also register the billing terms and will manage the service level agreements as specified by the providers, as well as managing the permissions related to data sharing. The usage contracts will be accessible through this Administration layer every time a consumer requests a data or computing resource.

The **Logging**, **Monitoring** and **Reporting** capabilities are strongly interconnected. In the case of Logging, it is regarded as the real time information collection, while Monitoring is about screening the collected information and registering alerts and usage information concerning other layer´s building blocks, as well as energy and quality of service optimisation. On the other hand, the Reporting capability will handle the historical record of such information, as well as the general platform usage, allowing the relevant stakeholders to export and log the extraction of the information obtained. These two capabilities could be visualised as a supervision of the processes taking part at every layer level within Simpl-Open. Should additional action be taken, the Governance Authority will resolve the situation with the assistance of other Administration layer blocks such as Security or Contracts.

In order to analyse if the resources given by Simpl-Open are meeting contracts, access or security requirements, an auditing tool in the **Audit** capability will be capable of receiving information inputs from the logging, reporting and monitoring building blocks. By comparing what is expected from Simpl-Open resources and what is actually happening at a resource delivery level, the audit capability will interact with the Logging, Reporting and Monitoring capabilities.

The Administration layer will perform consistent and continuous analysis of the usage with the help of the Reporting and Monitoring capabilities. Along with the Auditing capability, the Administration capabilities will extract valuable information about the resources exchanged between the consumer and the data, application and infrastructure provider(s). This will include analysis of the usage kept in metrics logging and real-time monitoring, which will be transferred to the reporting capability for a wider history data recording. In this reporting function, performance of deployed resources, the level of efficiency or the usage of the platform and the sustainable utilisation will be supervised by the administration.

###  5.5. <a name='Governancelayerarchitecture'></a>Governance layer architecture

The capabilities provided in the governance layer enable the support and management of Simpl-Open. The governance layer can be divided in two categories of governance capabilities: Support and CSIRT (Computer Security Incident Response Team).

The **Support** capability is associated with the administration layer of the architecture and will assist Simpl- Open end users when issues arise during installation of Simpl-Open and during the use of other building blocks from Simpl-Open. Three building blocks are currently foreseen in the support category, the first building block is a Support webpage for Simpl-Open users. The second support building block is a Ticketing system where Simpl-Open end users will be able to log and keep track of issues regarding Simpl-Open and the third building block is a Helpdesk where Simpl-Open end users can connect to in case issues remain unsolved.

The **Computer Security Incident Response Team** capability is the second category of governance capabilities which includes the incident response and threat monitoring building blocks. The Incident response building block will have procedures to respond to security incidents to restore the compromised Simpl-Open functionality as soon as possible. The second building block, Threat monitoring, will proactively monitor and follow-up on possible malicious activities that could affect Simpl-Open to avoid potential security breaches.

###  5.6. <a name='ScopecoveredbytheRelease2.1'></a>Scope covered by the Release 2.1

Below figure depicts the capabilities that will be (partially) implemented as part of the Release 2.1 (June 2025):

![](./media/image22.jpeg)

##  6. <a name='ArchitectureFramework'></a>Architecture Framework

###  6.1. <a name='ArchitectureApproach'></a>Architecture Approach

The architecture of Simpl-Open is created using a layered approach, inspired by the TOGAF methodology, which is reflected in the structure of this document:

1. Business Architecture - describes how Simpl-Open should achieve its
    business goals and respond to the strategic drivers set out in the
    Architecture Vision. This layer was already defined in the
    preparatory study and this document only provides an update on the
    functional capabilities (which have evolved since then) and
    revisited concepts of business processes.

2. Application Architecture - develops the target application
    architecture of Simpl-Open that enables the business architecture
    and the architecture vision, in a way that addresses the
    requirements. It identifies architecture components through Solution
    Views (business process-based approach, both static and dynamic) and
    Deployment Views (agent type-based approach, static only).

3. Data Architecture - presents data entities and/or collections and
    how they are structured within the system.

4. Technology Architecture - develops the target technology
    architecture that enables the application architecture to be
    delivered through technology components and technology services.
    Each application building block is mapped to a technology
    implementing the capabilities. Just like for the application
    architecture, both Solution and Deployment Views are defined.

5. Security Architecture - covers the security aspects of the architecture.

The list of architecture principles and patterns to which Simpl-Open adheres is presented in the next section.

1. <https://www.archimatetool.com/>

2. <https://code.europa.eu/simpl/simpl-open/architecture>

3. <https://github.com/archimatetool/archi-modelrepository-plugin/wiki>

###  6.2. <a name='ArchitecturePrinciples'></a>Architecture Principles

Simpl-Open is designed upon ten architectural principles. Each of these principles is applied throughout Simpl-Open’s design. They are all equally important to the design. The following figure provides an overview of these principles:

![](./media/image23.png)

- **Federation**: Federated systems describe autonomous entities, tied
    together by a specified set of standards, frameworks, and legal
    rules. Simpl-Open should federate data, infrastructure and
    applications. This principle is key to enable interoperability and
    information sharing among the different entities that will be part
    of Simpl, while giving maximum autonomy to service owners.

- **Modularity**: The architecture of Simpl-Open needs to be defined
    in a modular way which allows the replacement or addition of
    components without affecting the rest of the system. This also
    provides the possibility to implement every component with a
    different open-source technology. Through modularity, Simpl-Open
    users are able to deploy a specific subset of components that are
    tailored for their purposes.

- **Loose coupling**: Components and services should have minimal
    dependencies on each other. Standardised, business-oriented APIs
    make sure consumers are not impacted by changes to services. This
    allows service owners to change implementation, switch out
    components, or modify data records behind the APIs without
    downstream impact to end users. This principle ties in with the
    *modularity* and *resilience* principle.

- **Resilience:** Components of the architecture must be fault
    tolerant, such that failures in one of them will have minimal impact
    on other components. Single points of failure need to be avoided to
    the maximum extent possible as the main objective is achieving a
    distributed architecture.

- **Openness & agnosticism**: The open specification allows insights
    into all parts of the architecture without any proprietary claims.
    It makes adding, updating or changing components easy for all users.
    Services should be provided irrespective of specific technologies
    and should be executable in all environments.

- **Composability & extensibility**: Simpl-Open's architecture should
    allow services to deliver value to the business in different
    contexts, providing the necessary tools to facilitate their
    composition together

with other services to form new aggregated services. Simpl-Open remains open to iterative growth allowing the addition of new services and capabilities that fit future use cases to the platform. An open development community should be promoted in order to enable the contribution of new features that extend Simpl-Open's functionalities by its members.

- **Interoperability**: Simpl-Open enables interoperability between
    its participants to share resources in a well-specified manner. The
    architecture should describe the technical means to achieve this and
    be agnostic to the specific implementation details of each
    participant.

- **Scalability & elasticity**: Simpl-Open provides the means to
    accommodate larger workloads and allow new entities and users on the
    platform without affecting the performance. Both vertical scaling –
    i.e. the practice of adding more resources to a single node – and
    horizontal scaling – i.e. the process of duplicating nodes – should
    be possible. Simpl-Open’s performance should be able to follow user
    demand without deteriorating.

- **Security, privacy & trust**: Users of Simpl-Open must be confident
    that when they interact with other entities they are doing so in a
    secure and trustworthy environment and in full compliance with
    relevant regulations. Data confidentiality, availability and
    integrity must be guaranteed. Privacy of data subjects, Simpl-Open
    users, or individuals must be assured.

- **Discoverability**: All services that are deployed in Simpl-Open
    will be ‘publicly’ exposed and discoverable in a service registry or
    catalogue. In this context, ‘public’ is seen as visible by all
    approved participants of a Data Space, not the public internet.
    Services will adhere to a service description, providing interested
    parties with a clear understanding of their business purpose and
    technical interface.

These architecture principles are completed with coding principles which can be found in the Development Handbook

###  6.3. <a name='ArchitecturePatterns'></a>Architecture Patterns

Simpl-Open is designed using a combination of the following architecture patterns:

| Pattern | Short Description |
| --- | --- |
| Pattern | Short Description |
| Microser | Breaks down applications into small, independently deployable services. Each service |
| vices | focuses on a specific business capability and communicates via APIs, enhancing flexibility |
| architect | and scalability. |
| ure |  |
| Event- | Components communicate by producing and reacting to events, promoting loose coupling |
| driven | and scalability. This pattern enhances responsiveness and supports real-time processing. |
| architect |  |
| ure |  |

| Pattern | Short Description |
| --- | --- |
| Pattern | Short Description |
| Asynchro unous communi cation | Allows components to interact without waiting for immediate responses. Improves system performance, decoupling, and scalability by enabling non-blocking interactions, typically using queues or background workers. |
| Statelessdesign | Ensures each request is independent and self-contained, avoiding reliance on stored session data. Improves scalability, simplifies fault tolerance, and supports load balancing. |
| Least privilege | Grants each user or service only the minimum level of access required to perform its tasks. This limits potential damage in the event of a breach and reduces the attack surface. |
| Defence in depth | Applies multiple layers of security controls throughout the system. If one layer is compromised, others still provide protection, improving the overall resilience of the system. |
| Zero trust | Assumes no implicit trust in users or systems, whether inside or outside the network. Continuously verifies identities and enforces strict access controls before granting access to resources. |
| Retries | Automatically re-attempts failed operations after a delay, particularly useful in cases of transient failures. Helps improve reliability without requiring manual intervention. |
| Circuit breakers | Monitors service calls and halts repeated failures by stopping requests to underperforming services. This prevents cascading failures and gives systems time to recover. |
| Graceful degradati on | Ensures that the system continues to provide limited or reduced functionality when some components fail. Improves user experience and system robustness under failure conditions. |

###  6.4. <a name='AssumptionsandArchitectureDecisions'></a>Assumptions and Architecture Decisions

####  6.4.1. <a name='Assumptions'></a>Assumptions

| I D | Topic | Assumptions |
| --- | --- | --- |
| I D | Topic | Assumptions |
| A S M-01 | Data Space data management (downloading data vs using it) | Infrastructure provider is a mandatory intermediary to enable security of data processing.It is the responsibility of the infrastructure provider to setup access control on the provisioned infrastructure tenant for the consumer.It is the responsibility of the data provider to setup policy enforcement measures (e.g. restricting download) on the infrastructure tenant for the consumer.In the case where data from the data provider is downloaded directly by the consumer (without an infrastructure provider involved), then the "technical enforcement" is replaced by a "legal enforcement". |
| A S M-02 | Possible data sharing scenarios | The following scenarios to share data exist:Simple Data Download:Data Provider is willing to offer the possibility of downloading the dataset tothe consumer.The contract will create some legally binding usage policies. → supported by Simpl-Open.The data/app provider offers one, or a bundle of infrastructure instances that host both the data, and the application that can process the data. The consumer still has the possibility of downloading the data, but the contract may prevent it or put limitations/usage policies on it. → currently not in scope (but could be implemented in the future).The data/app provider offers a bundle of infrastructure instances that host the data and the application that process the data separately. The access will be provided only to the application (or the infra instance that hosts the application). The consumer cannot access the data, and as part of the contract they shouldn't even try. → supported by Simpl-Open.Compute to Data or loading the data in confidential memory enclaves (such as Intel SGX). An advanced version of Scenario 3, with more technical complexities. → currently not in scope (but could be implemented in the future). |
| A S M-03 | Actors with multiple participant roles | One agent per participant role (i.e. multiple agents required if a participant plays multiple roles in the Data Space).One standard deployment script per type of participant will be provided. |

| I D | Topic | Assumptions |
| --- | --- | --- |
| I D | Topic | Assumptions |
| A S M-04 | Distinction between Certificate/ Credentials | There is a clear distinction between credentials for securing the Data Space (Tier 1 and 2 IAA) and the credentials for signing SDs and contracts (legally binding signature). |
| A S M-05 | Data sharing connector | A connector agnostic "Asset Manager" will be developed, which can access different storage types and handle the data transfer. Currently, existing plugins of the EDC connector are used (such as the S3 object storage extension, that can handle access management and data transfer, in case of contracting). The asset manager will be a module of the agents.The combination of the connector (any) and the asset manager will be a partof the agents, for example the consumer and the provider agent. |
| A S M-06 | Contract signature | Currently, only a simple signature is used (not a legally valid one). |
| A S M-07 | Usage of a Data Space connector | Any communication/transfer between agents will be done via Data Space connectors. They are responsible to implement the 3 aspects of the Data Space Protocol (DSP):registering and requesting service offerings in/from the catalogue;negotiation of a contract;enabling consumption of service offerings. |
| A S M-08 | Storage attached to VMs and containers | It is assumed that VMs and containers always have an attached storage. |
| A S M-09 | Type of storage supported | It is assumed that Simpl-Open only supports natively S3-compliant storage but is extensible to support other storages (offering an API). |

| I D | Topic | Assumptions |
| --- | --- | --- |
| I D | Topic | Assumptions |
| A S M-10 | Deployment and termination of built-in applications | It is assumed that the application is always deployed and terminated together with the infrastructure resource as part of deployment script. |
| A S M-11 | Type of built-in application deployment supported | It is assumed that Simpl-Open only supports natively applications deployed on Kubernetes but is extensible to support other platforms (offering an API). |
| A S M-12 | Supported infrastructure resources | It is assumed that Simpl-Open only supports natively:S3-compliant storageKubernetes containers platformVMWare virtual machinesbut is extensible to support other platforms (offering an API). |

####  6.4.2. <a name='ArchitectureDecisionsRecordADR'></a>Architecture Decisions Record (ADR)

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| A D R-01 | AP IGu ide lin es | One of the base principles of Simpl is interoperability, and in this respect, REST API guidelines should be established. | The decision is to use :the BelgIF API Guidelines10 but be pragmatic about it and only address the most important guidelines which have been documented in the APIs section of this document. | The guidelines should be implemented for each custom- built component in Simpl-Open. | 29Nov 2024 | DGCo nn ect |
|  |  |  | these guidelines are compliant with the European Interoperability Framework (EIF), which promotes Interoperability (one of the core Simpl- Open principles). |  |  |  |
|  |  |  | OWASP Security cheat sheet11 and the OWASP API Security project12 |  |  |  |
|  |  |  | these additional guidelines will promote Security (another of the core Simpl-Open principles). |  |  |  |
|  |  |  | OpenAPI definitions are stored in GitLab in yaml format. |  |  |  |

1. <https://www.belgif.be/specification/rest/api-guide/>

2. <https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html>

3. <https://owasp.org/www-project-api-security/>

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| A D R-02 | Po st gr eS QLDe pl oy m en t Mod el | The different patterns to persist data in the Simpl-Open microservices architecture are:a (database) cluster per servicea database per service (co-hosted on the same database cluster)a shared database (with schema or table per service)Option 3 has not be further analysed as it creates tight coupling between services and goes against the architecture principles of Simpl-Open. | The decision is to select option 2 (a database per service) as default option for the development of Simpl-Open.Note: this decision does not prevent the final data space user to change the deployment model that best fits its interests. | ProsFault tolerance at node level (loss of a pod is compensate d by its replicas);Logical data segregation between services;Less operational complexity;More optimal resource allocation;Less expensive;Provide loose coupling;Provide modularity;Allow horizontal scalability. | 23Jan 2025 | DGCo nn ect |
|  |  |  |  | Cons |  |  |
|  |  |  |  | No fault tolerance at cluster level (lost of the entire StatefulSet impacts all services); |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  |  |  | No physical data segregation between services. |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| A D R-03 | No tifi ca tio n se rvi ce | In certain cases, notifications need to be sent to end-users.E.g. when an onboarding request is created, a notary of the GA should be notified.It is important to distinguish notifications from asynchronous call- backs.For notifications, the Simpl-Open custom- built components need a way to generate events.Assumption: in data spaces the likelihood of asynchronous processing is high due to the federated nature.Following options have been considered:1. independent and synchronous notification microservice: In this option, a new independent microservice is built and is triggered synchronously over a REST API. | The decision is to select option 2 (independent and asynchronous notification microservice). | ProsFault tolerant by default (message- driven);Operational complexity: centralised configuratio n and credentials managemen t.Provide loose coupling;Provide modularity;Allow horizontal scalability.ConsOperational complexity: an additional microservice to maintain;Interoperabil ity: Kafka producer required to integrate (less standard). | 23Jan 2025 | DGCo nn ect |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | independent and asynchronous notification microservice: In this option, a new independent microservice is built and is reacting asynchronously on messages posted on Kafka.notification java library: In this option, a reusable java library so sends notifications which can be integrated into any application component that needs it. The library should encapsulate the logic for sending notifications and should be injectable as a dependency into other java applications (same model as the one built for the Log4J wrapper). |  |  |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| A D R-04 | Distributed tracing | Operating a complex, distributed system like Simpl-Open, with its federated, modular, and loosely coupled architecture, requires deep visibility into how requests travel across its many independent components providing engineers with clear optics into existing flows. This enhanced visibility is enabling teams to rapidly spot bottlenecks, pinpoint errors, and diagnose performance degradation much faster than would otherwise be possible by using a standard logs. Ultimately, effective tracing aims to provide a unified, 360-degree view of all interacting components, consolidated within a single dashboard, improving observability and troubleshooting efficiency across the entire system.A need for tracing comes from the real- engineering pain-point experienced by a team in Simpl-Open project. | The decision is to select option 3 (Integrate Open Telemetry with ELK though log collector). | Pros:Decoupling of components.Scalability.Ability to enrich logs on a collector level.Production ready.Minimal engineering effort if using instru mentation17.Cons:Increased system complexity.More resource consumptio n on the edge machine. | 17Apr 2025 | DGCo nn ect |

[17 https://opentelemetry.io/docs/languages/java/getting-started/\#instrumentation](https://opentelemetry.io/docs/languages/java/getting-started/#instrumentation)

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | Below are options that were considered for implementation of Tracing in Simpl-Open. All presented options take advantage of modular and resilient architecture of Simpl- Open ensuring Tracing scalability and interoperability:In-houseimplementation of Tracinglibrary: Implement a library that would provide all necessary elements to effectively collect telemetry data from agents and sent it to Kibana for visualization.IntegrateOpenTelemetry with Elastic though Elastic Distributions of OpenTelemetry (EDOT13)extension: Elastic integrates with OpenTelemetry, allowing to reuse your existing instrumentation to easily send observability data to the ElasticStack. |  |  |  |  |

1. <https://github.com/elastic/opentelemetry>

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | Integrate Open Telemetry with ELK though KafkaIntegrate Open Telemetry with ELK though log collector: Use the OpenTelemetry ag ent14 together with OpenTelemetry co llector15 on edge machines to send tracesto APM16 (an existing, free feature in Elastic stack). Traces will be displayed in preconfigured dashboard in Kibana. |  |  |  |  |

1. <https://opentelemetry.io/docs/collector/deployment/agent/>

2. <https://opentelemetry.io/docs/collector/>

3. <https://www.elastic.co/observability/application-performance-monitoring>

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| A D R-05 | Access control inside Simpl-Open Agent | Tier 1 communication with Simpl-Open microservices is protected by an API gateway that validates JWT tokens at the edge. The assumption has been that internal communication cannot be accessed by an attacker, so no internal service-to- service traffic security is in place.However, this model does not align with the Zero Trust approach, which assumes that threats may exist within the internal network. To follow this Zero Trust approach, Simpl-Open need to ensure that all service-to-service (east-west) communication is authenticated and authorized, preventing unauthorized accesseven within the internal network.Below are options that were considered:1. Microservices to validate OAuth2 JWT roles and scopes: Tier1 Gateway forwards the User JWT token to agent Microservices | The decision is to select option 5 (Microservices to validate OAuth2 JWT roles and scopes with optional Istio service mesh). | Pros:Provides Authorizatio n capabilities via Roles and Scopeswell- supported standard supported by web frameworksgranular authorizatio n via OAuth2 scopes and rolesuses existing Simpl Authenticati on provider (Keycloak)without Istio security meshcloud platf orm agno stic | 15May 2025 | DGCo nn ect |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | (user-facing APIs). Microservic es must implement Role- Based Access Control (RBAC), introducing an additional layer of verification beyond the existing Tier 1 RBACenforcement. Service-to-Service communication must be enforced as follows: each microservice needing to communicate internally will obtain an OAuth2 JWT Access token from Keycloak using Client Credentials Grant. This token contains a list of the scopes that indicate the resource and the action the microservice can perform within the agent. The token is transmitted to the target microservice to authenticate the request and enforce access control based on the token’s claims. Scopes |  | with Istio security meshInclu des chan nel encry ption (mTL S)Can enfor ce additi onal secur ity polici es and man age traffi c for open- sourc e com pone nts outsi de our direc t contr ol. |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | can follow a resource-action format(e.g., participa nt:create , ide ntityattributes:read ) to provide fine- grained Scope Based Access Control (SBAC).2. Service mesh (Istio): Every POD in the Kubernetes (K8s) namespace will be paired with a sidecar container and is part of mesh. Istio can be used to enforce mTLS for secure service-to- service communication. R ole and Scope based access control can be enforced using Istio. |  | Cons:Increased operational complexity due to OAuth2 token managemen t.Need for well-defined scope and role managemen t to prevent over- provisioning of access rights.requires implementat ion on both client and server side |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | InternalCommunication only through the Tier 1 gateway:User- Facing APIs: the Tier1 gateway m ust enforc e RBACpolicies and forward the request to the agent componen ts. No access control must be implement ed in the microservi ce.Service-to-Service Communic ation: Each microservi ce needing to communic ate internally will obtain an OAuth2 JWTAccess token from Keycloak using |  | without Istio security meshCann ot enfor ce secur ity polici es and man age traffi c for open- sourc e com pone nts outsi de our direc t contr ol (Opti on 2or 3 to be consi dere d) |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | Client Credential s Grant.This token contains a list ofthe scopes that indicate the resource and the action that the microservi ce is allowed to perform within the agent. The token is transmitte d to the gateway. The gateway validates the request and enforces access control based on the token’s claims. If the access control and token validity evaluation are successful, the |  | with Istio security meshnot techn ology agno stic, work s only on Kube rnete s,Incre ased techn ology portf olioReso urce overh ead |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | gateway forwards the request to the target microservi ce. No access control must be implement ed in the microservi ce.Mutual TLS (mTLS) for Service-to- Service Authentication: Every component will be provided with a private key and a certificate, enabling it to authenticate and encrypt communications using Mutual TLS (mTLS) for secure service-to-service interactions within the system.Microservices to validate OAuth2 JWT roles and scopes with optional Istio servicemesh: Tier1 Gateway forwards the User JWT token to agent Microservices (user-facing |  |  |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | APIs). Microservic es must implement Role- Based Access Control (RBAC), introducing an additional layer of verification beyond the existing Tier 1 RBACenforcement. Service-to-Service communication must be enforced as follows: each microservice needing to communicate internally will obtain an OAuth2 JWT Access token from Keycloak using Client Credentials Grant. This token contains a list of the scopes that indicate the resource and the action the microservice can perform within the agent. The token is transmitted to the target microservice to authenticate the request and enforce access control based on the token’s claims. Scopes can follow a |  |  |  |  |

| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
| --- | --- | --- | --- | --- | --- | --- |
| I D | Ti tle | Context | Decision | Consequence | Date | Dec isi on Mak er |
|  |  | resource-action format(e.g., participa nt:create , ide ntityattributes:read ) to provide fine- grained Scope Based Access Control.Optionally, every POD in the Kubernetes (K8s) namespace will be paired with a sidecar container and is partof mesh. Istio can be used to enforce mTLS for secure service-to-service communication. |  |  |  |  |

# Simpl-Open Business Architecture

##  7. <a name='Actors'></a>Actors

An actor refers to an entity or participant that interacts with the system. Actors can be users, applications, Simpl-agent, etc. They play specific roles and have distinct permissions within the Data Space ecosystem.

The following context diagram introduces the main actors that will interact with each other using Simpl-Open and their interactions.

![](./media/image26.png)

These actors are defined as follow:

| Application Provider | The application providers cover all the Data Space actors offering applications to the consumers or any other type of participant. The term “application” is used in a rather broad sense in this document and it covers any sort of executables including applications, as well as algorithms, such as a trained AI model that users can leverage to analyse their data. Application providers can also define the access control policies regarding their resources and bill the users for their usage. |
| --- | --- |
| Application Provider | The application providers cover all the Data Space actors offering applications to the consumers or any other type of participant. The term “application” is used in a rather broad sense in this document and it covers any sort of executables including applications, as well as algorithms, such as a trained AI model that users can leverage to analyse their data. Application providers can also define the access control policies regarding their resources and bill the users for their usage. |
| Data Provider | This category covers all the Data Space actors offering data to the consumers. They can share one or more data sets and regulate the access and usage over the data with the help of policies. In order to compensate the data usage, the data providers can also bill the Data Space consumers. An example of a data provider can be an energy network operator sharing data on the energy grid load towards energy production facilities (who act as consumers) for production optimisation application. |
| Infrastructure Provider | The infrastructure providers offer infrastructure resources and services to the consumers (or possibly to any other type of participant) to enable them to process the data provided by the data providers. They can, for example, launch virtual machines or containers and run applications, algorithms, or other executables on top of the underlying infrastructure. Similarly to the data providers, the infrastructure providers can define access control policies for the infrastructure resources and bill the middleware users for their usage. |
| Consumer | A consumer aims at using data, applications and infrastructure shared by providers. They can search for these and use them as allowed by the policies. For data, this means typically either using them online by utilising the infrastructure and applications provided by application and infrastructure providers, or if policy allows, download them for local usage. |
| Governance Authority | The Data Space participant that is accountable for creating, developing, operating, maintaining and enforcing the governance framework for a particular Data Space.1 |

1[https://dssc.eu/space/Glossary/176553985/DSSC+Glossary+%7C+Version+2.0+%7C+September+2023](https://dssc.eu/space/Glossary/176553985/DSSC%2BGlossary%2B%7C%2BVersion%2B2.0%2B%7C%2BSeptember%2B2023)

##  8. <a name='Simpl-OpenFunctionalArchitecture'></a>Simpl-Open Functional Architecture

The following diagram presents Simpl-Open functional architecture.

An agent per type of participant is represented and the functional components are represented as ArchiMate services.

![](./media/image27.jpeg)

Below are described all the functional components presented on the diagram, how they implement the building blocks from the high-level architecture, and how they interact between them. These interactions are highlighted with numbers on the diagram, which are linked to the below description through the purple numbers between brackets.

The **Onboarding** component implements the Onboarding building block: it provides the functionalities to submit, review and approve onboarding requests and deliver to the applicant the necessary security credentials to join a Data Space.

Both consumers and providers (data/application/infrastructure) can request to join a Data Space through the **Onboarding** component (**1**). This component allows the governance authority to control the required onboarding documents and approve/reject the onboarding request (**2**). If approved, the onboarding component sets up accesses and rights into the **IAA** component of the Governance authority (**3**) and delivers security credentials to the applicant (**4**).

The **IAA** component implements the Identity Provider Federation, Authorisation, Security Attribute Provider Federation and User Roles building blocks: it serves as a security intermediary for all communications between actors and components of Simpl-Open.

Once a participant has received security credentials from the **Onboarding** component, they install the credentials into their own **IAA** component (**5**). Once installed, the **IAA** component of all participants is federated, using the **IAA** component of the governance authority as trust anchor (**6**). In reality,

the **IAA** component is connected to any single component of Simpl-Open as any interaction with the agent

must be authorised and authenticated. For the sake of keeping the diagram readable, the relations between the **IAA** component and all the other components are not represented on the diagram.

The **Vocabulary Management** component implements part of the Metadata Description building block: it serves to harmonise the vocabularies in the Data Space, by providing the definition of metadata representation and, if required, the data representation standards.

The governance authority defines the vocabularies through the **Vocabulary Management** component (**7**).

The governance authority defines the schemas through the **Schema Management** component (**8**).

The **Schema Management** component implements another part of the Metadata Description building block: it provides the functionalities to define the ontologies and schema of the resource description (i.e.
what properties can/should be part of it, what are their types, constraints and vocabulary).

The **Resource Offering Editor** component implements the last part of the Metadata Description building block. It provides the functionalities to create and sign resource descriptions (in the form of Self- Descriptions). It remains up to date with current metadata description standards by fetching schemas and vocabularies from the **Schema Management** and **Vocabulary Management** components (**9**).

The **Federated Catalogue** component implements the Resource Catalogue building block and part of the Search Engine building block.
It provides the functionalities for providers to publish their resources and for consumer to discover these resources.

The **Search** component implements the remaining part of the Search Engine building block. It provides the functionalities for consumers to query and filter catalogue items to find the most suitable resources.

The **Data Space Connector** implements part of the Resource Catalogue, Usage Contract, Data Orchestration and Simple Data Transfer building blocks. It provides an implementation of the Data Space Protocol and acts as an orchestrator between its 3 parts:

1. Local Assets Catalogue in which the providers register the
    information, related to their own published resources, that is
    required for supporting the contract negotiation and transfer
    process;

2. Contract Negotiation provides the electronic contract negotiation
    required for consuming any type of resources;

3. Transfer Process supports the triggering of the data transfer or
    deployment of other types of resources.

Providers (data/application/infrastructure) create and sign resource description in the **Resource Offering Editor** component (**10**) and can then register it in the Local Assets Catalogue of their respective **Data Space Connector** component (**11**). The data registered in the Local Assets Catalogue of the **Data Space Connector** is the minimal subset of metadata required to enable the 2 next parts of the DSP: contract negotiation and transfer process.

Once registered locally, the Resource Offering Editor can publish the entire resource description (in the form of a Self-Description) to the **Federated Catalogue** component (**12**).

The **Federated Catalogue** validates the submitted resource descriptions against the schemas and ontologies provided by the **Schema Management** component (**13**) and against the vocabularies provided by the **Vocabulary Management** component (**14**).

Consumers can browse the resource offerings published in the **Federated Catalogue** through

the **Search** component (**15**). Instead of having a search functionality embedded in the **Federated Catalogue**, the **Search** component is represented as a distinct component of the consumer agent, connecting to the **Federated Catalogue** in the governance authority agent (**16**), to enable the 2 tiers approach for IAA (the consumer end-user connects to the Search component via tier 1 and the Search component connects to the Federated Catalogue via tier 2).

Once consumers have found a resource offering that they would like to consume, they can request the consumption in the **Search** component which initiates a contract negotiation with the provider through the **Data Space Connector** component (**17**). The **Search** component has obtained from the **Federated Catalogue** the address of the provider's **Data Space Connector** and the identifier to the resource offering, and provides these elements to the **Data Space Connector**.
Based on these 2 elements, the consumer's **Data Space Connector** initiates a contract negotiation with the provider's **Data Space Connector** (**18**).

Based on the received resource offering identifier, the provider's **Data Space Connector** can query its Local Assets Catalogue to obtain the necessary metadata to create a contract (**19**).

The provider's **Data Space Connector** provides the contract to the consumer's **Data Space Connector** for signature by the consumer (**20**).

As signing a contract is not explicitly part of the Data Space protocol, the signature process is not implemented within the Data Space Connector. Instead, it is externalised to the **Contract Management** component (**21**).

The **Contract Management** component implements the last part of the Usage Contract building block. It provides the functionalities to create, sign and persist usage contracts.

The consumer signs contracts through the **Contract Management** component (**22**).

Once signed by the consumer, its **Data Space Connector** provides the contract back to the provider's **Data Space Connector** for the provider to sign it (**23**). As for the consumer, the signature is delegated to the **Contract Management** component (**24**) through which the provider can counter-sign the contract (**25**). The **Contract Management** component persists the signed contract and provides a copy to the consumer via their **Data Space Connectors** (**26**).

The **Contract Management** component of the consumer persists the signed contract (**27**).

Once a usage contract agreement is established, the **Data Space Connector** of the provider can start data and/or infrastructure consumption.

For standalone infrastructure consumption (see BP 08), the **Data Space Connector** of the infrastructure provider triggers the deployment of the Infrastructure Resource through the **Infrastructure Management** component (**28**).

The **Infrastructure Management** component implements the Infrastructure Orchestration, VM Provisioning, Container Provisioning and Storage Provisioning building blocks. It provides the necessary features to deploy and configure (incl. policies) infrastructure resources. It also partly implements the Data Visualisation building block by providing the functionality to deploy a built-in data visualisation application on the infrastructure resources. The remaining part of the Data Visualisation building block is implemented by the built-in application itself.

The **Infrastructure Management** component deploys and configures the requested **Infrastructure Resource**

(**29**) and provides access details back to the consumer via the **Data Space Connector** (**30**).

The consumer gets access details from their **Data Space Connector** (**31**) and can access the **Infrastructure Resource** using these details (outside of Simpl-Open) (**32**).

For direct data download (see BP 09A), the **Data Space Connector** of the data provider accesses the **Data Resource** through the **Data Transfer** component (**33**).

The **Data Transfer** component provides the functionalities to access various types of data resources and transfer them between participants. It implements the Data Orchestration and Simple Data Transfer building blocks.

The **Data Transfer** component accesses the Data Resource (**34**) and transfers a copy of it to the consumer via the **Data Space Connector** (**35**). The consumer's **Data Space Connector** stores the copy of the **Data Resource** on the consumer side (**36**), which can be accessed by the consumer (**37**).

For access to data over an application deployed on an infrastructure, currently, both the data and application resources are already available in the infrastructure provider and are deployed together with the infrastructure resource. In a future release, a solution involving the **Data Space Connectors** of both infrastructure and data providers will be envisaged.

The **Observability** component implements the Logging building block and part of the Monitoring building block. It provides the functionalities to collect and monitor logs and metrics from the other components of the agent.

In reality, the **Observability** component is connected to any single component of Simpl-Open as all of them produce logs and are monitored.
For the sake of keeping the diagram readable, the relations between the **Observability** component and all the other components are not represented on the diagram.

From the above architecture, 3 functional domains can be distinguished:

1. **Onboarding & IAA** - This domain provides the means to join a Data
    Space and establish trust between participants.

2. **Publish and consume resources** - This domain is about the essence of a Data Space: allow to share

resources (datasets, infrastructure, applications) between the participants.

1. **Management/Operation of Data Space** - This domain provides the
    functionalities that are necessary to manage and operate a Data
    Space.

The table below summarises how the functional components implement the building blocks from the high- level architecture, and how they map to the functional domains.

| Functional architecture component | High-level architecture building block implemented | Functional domain |
| --- | --- | --- |
| Functional architecture component | High-level architecture building block implemented | Functional domain |
| Onboarding | Onboarding | Onboarding &amp; IAA |
| IAA | Identity Provider Federation AuthorisationSecurity Attribute Provider FederationAuthentication Provider User Roles | Onboarding &amp; IAA |
| Vocabulary Management | Metadata Description (partly) | Publish and consumer resources |
| Schema Management | Metadata Description (partly) | Publish and consumer resources |
| Resource Offering Editor | Metadata Description (partly) | Publish and consumer resources |

| Functional architecture component | High-level architecture building block implemented | Functional domain |
| --- | --- | --- |
| Functional architecture component | High-level architecture building block implemented | Functional domain |
| Federated Catalogue | Resource CatalogueSearch Engine building block (partly) | Publish and consumer resources |
| Search | Search Engine | Publish and consumer resources |
| Data Space Connector | Resource Catalogue (partly) Usage Contract (partly) Data Orchestration (partly)Simple Data Transfer (partly) | Publish and consumer resources |
| Contract Management | Usage Contract (partly) | Publish and consumer resources |
| Infrastructure Management | Infrastructure Orchestration VM ProvisioningContainer Provisioning Storage Provisioning | Publish and consumer resources |
| Data Transfer | Data Orchestration Simple Data Transfer | Publish and consumer resources |
| Observability | Logging Monitoring (partly) | Management/Operation of Data Space |

A mapping between the functional requirements level 2 and the functional components presented above is provided in annex.

[The business processes and the underlying functional requirements are available from the Simpl Programme website<sup>18</sup>.](https://simpl-programme.ec.europa.eu/book-page/simpl-requirements)

[18 https://simpl-programme.ec.europa.eu/book-page/simpl-requirements](https://simpl-programme.ec.europa.eu/book-page/simpl-requirements)

# Simpl-Open Application Architecture

Simpl-Open Application Architecture develops the target application architecture of Simpl-Open that enables the business architecture and the architecture vision, in a way that addresses the requirements.

It identifies architecture components through following views:

| View | Description |
| --- | --- |
| View | Description |
| Application Components Static View | Provide a view per business domain of the application "Solution", with all the main components and interactions. |
| Application Components Dynamic View | Provide a dynamic view per business process (or sub- process) on how application components are used to satisfy different workflows. |

Next to these architecture views, are provided:

- Interfaces - describes APIs and/or UIs for each relevant architecture component presented in above views.

An initial list of requirements stemming from the Simpl-Open tender specifications and which could drive elicitation of Simpl-Open non-functional requirements is provided in Annex 3. Once these non-functional requirements will be elicited, they will be published on the Simpl website.

The following figure presents an overview of the application architecture components, grouped by Functional

Domain of the business architecture:

![](./media/image28.jpeg)

Application Components Views ----------------------------

Application components views are presented per functional domain in following sub-sections. For each functional domain, are presented:

1. a static view of the entire domain which presents all the
    application components that are necessary to implement the
    functionalities of the domain and how they interact with each other;

2. a set of dynamic views that present how a subset of the application
    components is used to satisfy different (parts of) business
    processes.

###  8.1. <a name='ACV-Domain1-OnboardingIAA'></a>ACV - Domain 1 - Onboarding & IAA

The static view diagram illustrates the structural organisation of components involved in the domain, segmented into two types of agents (Governance Authority and a generic applicant/participant which can

represent Consumer, Data Provider or Infrastructure Provider), showcasing the roles each plays in the domain.

As per the legend, components highlighted in red are foreseen to be part of Simpl-Open but are not part of the current release, while components highlighted in grey are external to Simpl-Open.

The red numbers on the diagram help to correlate APIs with their definition which can be found in the Interfaces section, while the green letters represent the link with the User Interfaces which can be found in the same Interfaces section.

![](./media/image29.jpeg)

####  8.1.1. <a name='Onboarding'></a>Onboarding

The **Onboarding** component is deployed inside the Governance Authority Agent and it's the core for managing onboarding requests by applicants (applicants can be both providers and consumers). This is where the applicant requests new Tier 1 credentials and initialises its onboarding request. The Governance Authority Tier 2 authorisation operator can approve, reject, or require new documents to fulfil the request. After the request has been approved, the applicant must create its keypair to be associated with the credential and can submit the public key to the governance authority which triggers the creation of a Tier 2 credential by the Identity Provider component.

Refer to ACV Dynamic - BP 03A - Onboard a Participant for a full description of a Participant Onboarding.

####  8.1.2. <a name='IdentityProvider'></a>Identity Provider

This component is deployed inside the Governance Authority Agent. It generates the credentials for a newly onboarded participant and stores them along with the participant's information. This component also allows the applicant participant to download the generated security credentials that can then be installed in the Tier 2 Authentication provider of the participant agent.

####  8.1.3. <a name='SecurityAttributesProvider'></a>Security Attributes Provider

The Security Attributes Provider component is deployed in the Governance Authority Agent and registers the participant's security identity attributes. Upon approval of an onboarding request, the onboarding component calls the Security Attributes Provider to associate the security identity attributes to the participant.

####  8.1.4. <a name='UserRoles'></a>User & Roles

This component works as an interface in front of the tier 1 authentication provider. Its responsibilities are:

- reading and writing users and roles in the tier 1 authentication
    provider;

- map the Tier 1 Roles to assignable security identity attributes;

- create an applicant user along with temporary credentials in the
    tier 1 authentication provider at the beginning of the onboarding
    process.

####  8.1.5. <a name='Tier1AuthenticationProvider'></a>Tier 1 Authentication Provider

The Tier 1 authentication provider contains the participant users, roles and allows IdP Federation.

Refer to ACV Dynamic - BP 03B - Connect/map Organisation Local IDP (Directory) for a full description of IdP federation.

####  8.1.6. <a name='Tier2AuthenticationProvider'></a>Tier 2 Authentication Provider

The tier 2 authentication provider is the component that:

- manages the storage and update of the security credentials inside the Credentials Database/Vault component.

- inside a participant, is involved in 2 steps after the onboarding request has been approved:

  - when the applicant representative creates/uploads a keypair into a participant agent

  - when the applicant representative installs the security credentials previously generated by the governance authority

- in the communication between participants, helps the Authorisation Tier 2 components to validate Tier 2 credentials (Ephemeral Proof and Security Credentials).

####  8.1.7. <a name='CredentialsDatabaseVault'></a>Credentials Database/Vault

Component that handles the physical storage of the participant credentials

####  8.1.8. <a name='Authorisation'></a>Authorisation

The authorisation component processes all Tier 1 and Tier 2 inbound traffic originating from external sources and enforces RBAC and ABAC rules.

####  8.1.9. <a name='DocumentValidationService'></a>Document Validation Service

An external validation service where custom document validation logic can be implemented and exposed through a well-established API contract.

####  8.1.10. <a name='ACVDynamic-BP03AOnboardingofanewdataspaceParticipant-Providersdata-application-infrastructureConsumers'></a>ACV Dynamic - BP 03A – Onboarding of a new data space Participant - Providers (data - application - infrastructure) & Consumers

A new participant in a Data Space – whether a data provider, application provider, infrastructure provider, or consumer – begins by registering itself and obtaining a temporary Tier 1 credential.

Using the Tier 1 temporary credential, the new participant submits an onboarding request by completing the required information forms.

The onboarding request is then processed by the Governance Authority and either approved or rejected. During the review process, the Governance Authority can provide comments on the onboarding request and submit requests for additional documents to the applicant participant.

Assuming the onboarding request gets approved, the new participant creates a Tier 2 key pair and begins the process of obtaining a valid identity credential for its Simpl-Open Agent. This credential proves the ‘identity’ of the installed Simpl-Open Agent and enables secure communication with other Data Space participants.

Simpl-Open Agents will only permit communication with other network participants who hold a valid identity credential.

After the participant has successfully acquired a valid identity credential, they proceed to install this credential within their Simpl-Open Agent. This installation process involves integrating the credential into the agent’s system, ensuring that it is properly recognised and authenticated.

**Applicant Participant creates an onboarding request:** the applicant participant requests credentials in the Governance Authority providing information about the organisation and the participant's role in the Data Space (consumer or data/infrastructure/application provider).
Credentials are created in the Governance Authority Tier1 Authentication provider through the Users&Roles component. After the credentials have been created and stored in Tier1 User Database, the onboarding component creates an onboarding request with the status IN PROGRESS.

![](./media/image30.jpeg)**Applicant participant submits the onboarding request<sup>(1)</sup>**: the applicant participant logs in to the onboarding Frontend using the temporary credentials and fills the onboarding request. In addition to organisation data, the applicant must also upload any required documents, as specified by the onboarding procedure. A comment section is available to facilitate communication between the applicant and the Governance Authority. Once all mandatory documents have been provided, the applicant can submit the request for review to the Governance Authority representatives.

![](./media/image31.jpeg)**Governance Authority representative reviews the onboarding request<sup>(1)</sup>**: when the onboarding request has been submitted, the governance authority representative reviews it and decides:

1. to APPROVE the onboarding request and proceed to the credential's creations step.
1. to REQUEST A REVIEW to the participant applicant, possibly requiring additional documents ("temporary rejection")
1. to REJECT the onboarding request. In this case the onboarding process stops.

As soon as the onboarding request has been approved, the onboarding component creates the participant and saves the participant identity attributes in the Security Attributes Provider component.

![](./media/image32.jpeg)

**Applicant creates a keypair:** once the onboarding request has been created, the applicant representative can start the credentials creation process inside the participant agent. The applicant representatives generate a keypair and stores it in the participant agent.

![](./media/image33.jpeg)

**Applicant triggers credential creation:** the public key (whose keypair is safely stored inside the participant agent) in the form of a Certificate Signing Request (CSR) is sent by the applicant representative to the governance authority. Using the public key, the onboarding component triggers a credential creation through the identity provider component. After the creation, the applicant representative can download the credential.

![](./media/image34.jpeg)

**Applicant installs credentials<sup>(1)</sup>:** the participant applicant can install the generated credential inside the participant agent along with the previously generated keypair. The Tier 1 public key is sent to the governance authority via Tier 2 communication. The governance authority receives the tier1 public key and notifies that the onboarding request has completed.

![](./media/image35.jpeg)

**(1) The integration with the Simpl Open notification service has not yet been included in the latest release.**

####  8.1.11. <a name='ACVDynamic-BP03BOnboardingofanewdataspace-ParticipantEnd-User'></a>ACV Dynamic - BP 03B – Onboarding of a new data space - Participant End-User

The participant must federate the local identity provider to the Authentication provider module of the Simpl- Open Agent.

This step is crucial as it ensures that the Simpl-Open Agent can accurately verify and manage existing users' identities. The new participant is responsible for assigning users to their respective roles within the Simpl- Open Agent for their organisation. The federation can be configured immediately after the participant agent is installed, without waiting for the full participant onboarding process to complete. Configuring the local IdP beforehand allows the participant to define and manage its own roles, enabling their use as soon as the onboarding process lands in the participant agent for the keypar generation/upload (see BP 03A).

This assignment ensures that each user has the appropriate access and permissions to perform their tasks effectively.

![](./media/image36.jpeg)

1. **IdP Login and Federation Setup:** the participant representative
    with administrative roles logs in to the Simpl Identity Provider and
    uses the provided UIs to configure the federation with the Local
    IdP. The Local IdP serves as the identity provider with a
    pre-configured authentication mechanism, enabling organisation users
    to log in to the organisation's existing applications. In the
    federation setup the representative configures all the endpoints,
    credentials, configuration and mappers that are needed to connect to
    the Local IdP and federate it.

1. **Connect to identity provider:** the participant representative
    checks that the federation has been configured correctly.

1. **Remediate issues**: the participant representative fixes some configuration problems that may arise during the setup phase.

1. **Assign and Map User & Roles:** the user with administrative roles can now list the list of federated users (\*) and assign roles to users according to the role they have to play inside the participant agent.

###  8.2. <a name='ACV-Domain2-Publishandconsumeresources'></a>ACV - Domain 2 - Publish and consume resources

To share the provider of the data, application or infrastructure offering needs to make its offering available and findable for the interested consumers. To this end, the provider needs to describe its offering in the form of metadata (called Self-Description) and make it available in a central catalogue. This catalogue needs to provide appropriate functionality for the consumer to find his desired data, application or infrastructure offerings. For the consumption of the offerings are provided functionalities to negotiate a binding contract with validation of the access policy (control plane) as well as the technical consumption, e.g., the file transfer for data or the triggering of infrastructure deployment in the case of infrastructure.

The static view diagram illustrates the structural organisation of components involved in the domain, segmented into four types of agents (Governance Authority, Consumer, Data Provider and Infrastructure Provider), showcasing the roles each plays in the domain.

As per the legend, components highlighted in red are foreseen to be part of Simpl-Open but are not part of the current release, while components highlighted in grey are external to Simpl-Open.

The red numbers on the diagram help to correlate APIs with their definition which can be found in the Interfaces section, while the green letters make the link with the User Interfaces which can be found in the same Interfaces section.

To keep the diagram lighter, following components (and their relations) have only been represented within the Data Provider agent but are in reality also part of the typical deployment of an Infrastructure Provider agent:

- Connector

- Contract Manager Orchestrator

- Contract Manager Backend

- Signer Orchestrator

- Signer Async Adapter

- Signer Backed

- VC Issuer

- Wallet

- SD Tooling

- Catalogue Client Application

- Schema Registry

- Policy Template Datastore

- Contract Template Datastore

![](./media/image37.jpeg)

####  8.2.1. <a name='SchemaManagement'></a>Schema Management

- The **Schema Management** component represents the Metadata
    Description building block, enabling the Governance Authority to
    define the structure of self-descriptions. Using a UI or API, the
    Governance Authority can establish properties, data types,
    constraints and controlled vocabularies that apply across resources
    (datasets, applications, infrastructure). The resulting schema
    configurations are automatically transformed into semantic files and
    managed within the Schema Registry, ensuring the Provider Node has
    access to the most current schema standards for generating
    self-descriptions in compliance with governance protocols.

####  8.2.2. <a name='SchemaRegistry'></a>Schema Registry

- The **Schema Registry** functions as a central repository and
    management interface for schemas created by the Governance
    Authority. These schemas, represented as ontologies and structured
    schema definitions, are actively managed to provide consistent
    standards across resource descriptions. Serving as an application
    component rather than a simple data storage element, the Schema
    Registry facilitates regular synchronisation with the Provider Node,
    ensuring that providers always have access to the latest schema
    standards needed for creating compliant self-descriptions.

- The Schema Registry is used by the catalogue client application to
    enable semantic consistency by defining and validating the terms
    used in self-descriptions and search fields. The Search Client uses
    the schema to define the search fields for the advanced search. This
    automatic form generation helps prevent ambiguous searches and
    ensures users can only search for terms recognised within the Data
    Space.

####  8.2.3. <a name='Catalogue'></a>Catalogue

- Operating on the Governance Authority node, the **Catalogue**
    component functions as the central publication point for signed
    self-descriptions. It includes secure API functionalities for
    publishing, querying and managing self-descriptions. After
    publication, the self-description becomes accessible to potential
    consumers via the Catalogue’s API. The Catalogue also manages the
    status of self- descriptions and facilitates seamless access to
    information and metadata stored in the system's databases.

- When a search request is made via the Catalogue Client Application,
    the Catalogue’s Search Engine processes the request, taking into
    account the filters and parameters provided by the Policy Filter
    Service and Adapter Component. This ensures that the search results
    returned to users are both relevant and compliant with defined
    policies.

- The Catalogue component also works closely with the Schema Registry
    to ensure semantic consistency across searches.

- The Catalogue component contains:

  - **Catalogue Database** - The catalogue database is one or
        multiple databases that persist the published Self-Descriptions.

  - **Search Engine** - The search engine indexes the entries in the
        catalogue database and allow for a performant search.

  - **Vocabulary Datastore** - The vocabulary datastore contains the
        loaded ontologies and schemas of the catalogue used for the
        semantic validation.

  - **Management Service** - The management service allows to
        perform several operation on the self-description, for instance
        the revocation of a Self-Description.

  - **Syntax Validation Service** - The Syntax Validation Service
        checks the syntax of the Self- Description before publication.

  - **Semantic Validation Service** - The Semantic Validation
        Service checks the semantic of the Self-Description before
        publication. In detail it performs both a validation of SHACL
        Constraints and checks if the Self-Description complies with the
        ontologies in the catalogue.

  - **Quality Rule Validation Service** - The Quality Rule
        Validation Service checks the quality of the Self-Description
        before publication. It checks if all mandatory quality rules are
        fulfilled and uses the recommended quality rules to calculate
        the quality score for the Self-Description.

####  8.2.4. <a name='QueryMapperAdapter'></a>Query Mapper Adapter

- The **Query Mapper Adapter** component functions as an intermediary,
    translating user-defined search

parameters into a format compatible with the Catalogue’s database query language.

These translation capabilities allow users to perform complex searches without needing to know the technical specifics of the database’s query language, making it easier for users to interact with the Catalogue in a secure and user-friendly manner.

####  8.2.5. <a name='PolicyFilterService'></a>Policy Filter Service

- The **Policy Filter service** dynamically enforces access policies
    on search queries. It applies the access control rules defined
    within each self-description, filtering search results based on the
    user’s permissions.

- This service is integrated in the Query Mapper Adapter component to
    embed policy-based filters into search queries before they are sent
    to the Catalogue. This integration ensures that all queries reflect
    the necessary governance controls, restricting access to authorised
    users and ensuring that sensitive information remains protected. In
    this way, the Policy Filter Service works as an invisible layer of
    security that ensures compliance while providing authorised access
    to the appropriate search results.

####  8.2.6. <a name='MessageBroker'></a>Message Broker

- Certain processes (e.g. publishing to catalogue, provisioning the
    infrastructure resources) are designed to be asynchronous. The role
    of the **Message Broker** is to facilitate these asynchronous
    processes.

####  8.2.7. <a name='SDTooling'></a>SD Tooling

- Located on the Provider Node, the **SD Tooling** component enables
    providers to define self- descriptions for their resources by
    leveraging schemas from the Schema Registry. This ensures each
    self-description adheres to predefined properties and constraints.
    The SD Tooling Component supports both UI and API methods, providing
    flexibility to providers. It works in tandem with the Policy Creator
    and Contract Template components, allowing providers to incorporate
    policy and contract terms directly into self-descriptions.

- The SD Tooling component contains:

  - **SD Manager -** The SD Manager allows the user to manage his
        published Self-Description, for instance triggers the
        revocation.

  - **SD Creation Tool -** The SD Creation Tool supports the
        provider in the creation of the Self- Description of their
        resources, by providing a generated frontend from the schema
        with the correct property fields.

  - **Policy Creator -** The **Policy Creator** component enables
        the creation and management of Access and Usage Policies for
        resources. Access Policies determine the accessibility of a
        resource, while Usage Policies outline the permissible uses and
        monitor the extent of usage to support billing based on
        consumption. These policies are serialised into a standardised

  -

####  8.2.8. <a name='ValidationBE'></a>Validation BE

format to ensure consistent application and interpretation across components. Integrated into the Self-Description, they contribute to a governed, comprehensive resource description.

**Contract Template Editor -** The Contract Template Editor enables the creation and the customisation of contract templates linked to resources in self-descriptions. Theses templates, once created, are stored in the Contract Template Datastore.

The Validation BE performs syntax validation for the Self-Description on the provider side before they are published to the catalogue.
Furthermore, it validated the resource source address, which is used for registering service offerings in the Connector.

####  8.2.9. <a name='PolicyTemplateDatastore'></a>Policy Template Datastore

- The datastore contains templates of the policies that can be used as
    a blueprint to describe the access and usage policies for a
    resource.

####  8.2.10. <a name='ContractTemplateDatastore'></a>Contract Template Datastore

- The **Contract Template Datastore** stores Contract Templates to
    ensure consistent application of contract terms, which are later
    accessible to consumers during resource negotiation and access
    stages.

####  8.2.11. <a name='SignerService'></a>Signer Service

- The **Signer Service** component manages the digital signing of
    self-descriptions, ensuring their authenticity and integrity. Upon
    completion, the self-description is signed using the provider’s
    private key to verify identity and prevent tampering. Once signed,
    the self-description is ready for distribution and is published to
    the relevant Catalogue component for broader access. This service is
    crucial for establishing trust between providers and consumers.

- The **Signer Service** component provides cryptographic signing
    capabilities for contracts, ensuring non-repudiation and
    authenticity. This component validates the identity and integrity of
    each contract, instilling confidence in the security of agreements.

**Catalogue Client Application**

- The **Catalogue Client Application** is the primary interface
    through which users interact with the Catalogue. It presents search
    fields and options to users, which in case of advanced search are
    defined by the schema.

- The **Catalogue Client Application** then sends the policy-filtered
    queries to the Catalogue Component via the Adapter Component. After
    receiving results from the Catalogue, it presents them in a
    structured format, ensuring that users can easily navigate and
    interpret the returned self-descriptions and metadata.

- The **Catalogue Client Application** component contains:

  - **Catalogue Schema Backend -** This Component transforms the
        schema definition automatically to front end files that are used
        to generate a custom made frontend to define the
        Self-Description.

  - **Quick Search UI -** This UI allows the consumer/provider to
        perform a Quick Search on the respective Catalogue.

  - **Advanced UI -** This UI allows the consumer/provider to
        perform an Advanced Search on the respective Catalogue.

####  8.2.12. <a name='ContractConsumptionAdapter'></a>Contract Consumption Adapter

- The **Contract Negotiation Adapter** component is requesting an
    Offering from the Provider. This Offering is returned with the
    Offering ID and respective usage & access policies.

- Once the user accepts the conditions (usage & access policies) the
    **Contract Negotiation Adapter** builds the request to start the
    Contract Negotiation via the **EDC Connector Adapter** and retrieves
    the Status of the Contract Negotiation.

####  8.2.13. <a name='EDCConnectorAdapter'></a>EDC Connector Adapter

- The **EDC Connector Adapter** handles interaction with the EDC Connector. This includes
  - the registration of the resource offering together with the associated policies in the connector during the creation of the resource description
  - well as providing the Connector references of the asset for the resource descriptions during the request of a resource and the consumption

####  8.2.14. <a name='Connector-1'></a>Connector

- The **Connector** component registers each resource (dataset,
    application, or infrastructure) as an asset within the Data Space,
    associating policies and contracts with each asset. It also provides
    controlled endpoints for each resource, playing an intermediary role
    in the contract negotiation process by leveraging the policies and
    contract templates associated with the resource. This enables the
    management of contractual relationships between providers and
    consumers. The connector functions also as a gateway for secure data
    exchange and ensures that policies are enforced during data
    consumption. It is responsible for enforcing security protocols and
    managing policies that govern access to the data (simple dataset or
    bundle).

- The **Connector** component is implementing the Data Space protocol
    and contains the following sub- components:

  - **Control Plane -** The control plane of the connector acts as a
        state machine, overseeing the various states and transitions
        specified in the Contract Negotiation Protocol. It ensures that
        all agreements between the data provider and consumer are
        finalised before any data transactions take place. The Control
        Plane at the Provider side includes the Local Assets Catalogue
        component. An Asset is the primary building block for resource
        sharing, it represents any data or API endpoint that can be
        shared. Assets are descriptors that are loaded into EDC via its
        Management API during the registration phase performed before
        uploading a resource to the catalogue. In the case of a bundle,
        it is the URL that triggers the deployment script which will
        deploy the requested infrastructure and application.

The control plane to perform its functionalities interacts with the Management API, the Protocol API and the Policy Engine.

- **Data Plane -** The Data Plane enables the data exchange based on
    the transfer protocol which will only take place in case the
    contract negotiation protocol has successfully established a
    contract. This second part is controlled by the control plane and
    performed by the data plane. The data plane component, which
    consists of an extension of the connector, manages the actual data
    exchange, ensuring that data flows securely from the provider's
    source to the consumer's specified destination, aligning with the
    agreed-upon terms of the contract. In the scenario of a bundled
    infrastructure, data and application, the role of the data plane
    component is performed by the infrastructure orchestrator which is
    responsible for retrieving the deployment script ID from the Asset
    of the resource to be used and triggering the

execution of the script on the infrastructure provider. Once the provider completes the deployment, it will return the access details for the newly created environment. These details will then be forwarded to the user, who will use the provided information to access the infrastructure directly.

- **Management API -** The Management API is a RESTful interface for
    client applications to

interact with the control plane.

- **Dataspace protocol API** - The Dataspace protocol API is a RESTful
    API interface that is used for the contract negotiation protocol.

- **Policy Engine** - The Policy Engine is crucial in making decisions
    based on the policies tied to the requested resource. The policy
    engine is able to perform this operation because the policies are
    registered and linked to the registered assets (Assets component in
    the Control Plane). This allows the policies to be retrieved at this
    moment and the necessary checks to be carried out. This component
    evaluates whether all policy requirements are met and if they are
    not, they can halt the process to prevent unauthorised access.

- **Triggering Extension** - The triggering extension will send the
    DeploymentScriptID and the email address of the consumer, to the
    Infrastructure Triggering Module, at the time of finalising a
    contract agreement. This will result into provisioning of the
    infrastructure resources and deployment of the applications on that
    resource.

- **S3 Object Storage Extension** - Can transfer datasets from the S3
    Object Storage of the Data Provider to the S3 Object Storage of the
    Data Consumer, at the time of finalising a Data Transfer Contract.

####  8.2.15. <a name='ContractManagerOrchestratorandBackend'></a>Contract Manager (Orchestrator and Backend)

- The **Contract Manager** coordinates with the **Verifiable
    Credentials Issuer (VC Issuer)**

**Component**, **Signer Component** and **Wallet Component** to integrate contract validation, issuance and storage functionalities.
It also stores contracts for billing and record-keeping purposes, centralising key contract-related data.

- **Note**: Currently, interactions with the VC Issuer Component,
    Signer Component and Wallet Component are streamlined through a
    single stub interface. Additionally, contract storage and Wallet
    emulation are consolidated into a single database, simplifying the
    initial implementation.

####  8.2.16. <a name='VerifiableCredentialsIssuerVCIssuer'></a>Verifiable Credentials Issuer (VC Issuer)

- The **VC Issuer** component securely issues and manages verifiable credentials, providing transparent and reliable validation of usage contracts. It relies on the **Signer** component to apply cryptographic signatures to contracts, ensuring data integrity.

- Signed usage contracts are stored in the **Wallet** component for secure access, facilitating a robust and trustworthy credential management process.

####  8.2.17. <a name='Wallet'></a>Wallet

The **Wallet** component serves as a secure digital repository for storing, managing and presenting verifiable credentials (VCs). This "digital wallet" enables providers to securely manage and share their credentials, ensuring compliance with contractual requirements while facilitating efficient access to validated information.

####  8.2.18. <a name='TriggeringModule'></a>Triggering Module

- The **Triggering Module** component is responsible for adding, managing and executing the deployment scripts and finally sharing the access data. The triggering module is made of three submodules:

  - **Script Storage Management submodule (Accessible via the API and the Infrastructure Deployment Script Management UI)**: That is responsible for adding and managing the deployment scripts.  It contains the following functions:

    - **Add Script**: Enables users to add deployment scripts to the local repository and database, ensuring the scripts are accessible for future provisioning tasks. This function also performs security checks to prevent the uploading of malicious scripts and files.

    - **Remove/Invalidate Script**: Manages the removal or invalidation of outdated scripts from the repository and database.

  - **Script Execution submodule**: When an API call requests the triggering of the deployment script, this module initiates the execution process. Its functions are:

    - **Retrieve Deployment Script**: Retrieves deployment scripts from the repository, allowing the Infrastructure Provisioner to execute the necessary steps for the resource provisioning and software deployment.

    - **Validate Deployment Script**: Generates and compares a hash of the retrieved script from the repository to the hash that was stored in the database at the time of storing the script, to check for integrity and authenticity, confirming the script is secure and unaltered.

    - **Trigger Execution**: Communicates with the Infrastructure Provisioner via a message broker to initiate the provisioning process.

  - **Access Management submodule**: When the provisioning is done, it shares the access information such as endpoints and credentials with the consumer:

    - **Retrieve and Share Access Data**: Obtains access credentials and details from the Infrastructure Provisioner, making them available for distribution to the necessary stakeholders.

- The **Triggering Module** exposes its functionality via an API, enabling other Simpl-Open Agent modules to interact with it as needed. After triggering the execution of the deployment script, the triggering module listens for provisioning completion events from the Infrastructure Provisioner to confirm successful deployment and share the access data.

####  8.2.19. <a name='InfrastructureProvisioner'></a>Infrastructure Provisioner

- The **Infrastructure Provisioner** component is an asynchronous service that orchestrates the actual provisioning of infrastructure resources and potential deployment of the applications and datasets (in case they are a part of the deployment script). Upon receiving a deployment trigger from the Triggering Module, this component follows several steps to ensure resources are provisioned, configured and made accessible. This module contains two submodules for provisioning and decommissioning:

  - **Provisioning** sub-component: Provisions the infrastructure resources, creates/grants access to them and runs post-configuration processes to set policies and to deploy applications.

    - **Execute Deployment Script**: Runs the deployment script received from the Triggering Module, provisioning resources such as compute instances, storage, or other assets.

    - **Set Policies**: Defines infrastructure specific usage and access policies to govern resource usage, aligning with predefined rules on the deployment script to control who can access the provisioned infrastructure resource.

    - **Create Access Information**: Generates and provides access credentials and endpoints, allowing authorised users to interact with the infrastructure.

    - **Post Configuration**: Can deploy applications and load datasets on the provisioned infrastructure resource.

    - **Share Access Data**: Returns the generated access information back to the Triggering Module / Access Management, so the information can be shared with the consumer.

  - **Decommissioning** sub-component: It will decommission the infrastructure asset based on the criteria set by the business (e.g., the end date of the contract.) The two main functions are:

    - **Pre-decommissioning**: Initiates the pre-set decommissioning configurations such as notifying the consumer and making snapshots/backups.

    - **Access Revocation**: Revokes user access, if applicable and triggers the final termination process.

- This **infrastructure provisioner** is not directly exposed via the public API but through the processes of the triggering module.

####  8.2.20. <a name='InfrastructureProviderStorage'></a>Infrastructure Provider Storage

- The **Infrastructure Provider Storage** component houses both a **Database** and a **Repository** to store deployment scripts. The Storage component can support versioning, audit trails and controlled access, thus facilitating compliance and security in deployment operations.

The following sub-sections contain dynamic views that each present how a subset of above-described application components is used to satisfy different (parts of) business processes:

1. The first part is that the provider needs to describe his resource using a predefined schema that when tailored to the resource at hand becomes a self-description. Next the provider needs to make this self-description (SD) available for potential search. This process is described in detail in ACV Dynamic - BP 05 - Add or Update Resource (Publish) on Catalogue. In simple terms, this publication process consists of:

    - The provider describes his offering using the SD Tooling, how the description should look like is defined in the schema of the self-description.

    - The provider registers the SD as an asset in the connector. The asset is composed by a subset of the metadata present in the SD, only the one that will be necessary afterwards during the consumption.

    - The provider signs the Self-Description with his credentials to proof that he is the owner and to make the Self-Description tamper-proof.

    - Finally, the provider publishes the Self-Description to the central catalogue on the Governance Authority Node so the consumer can search for it. The Governance Authority checks automatically if the Self-Description is correct according to the syntax, semantics and quality.

2. To update a Self-Description consist of at first revoking the old version of the Self-Description and publishing a new version, for detail see ACV Dynamic - BP 05 - Add or Update Resource (Publish) on Catalogue.

3. The third process is that the consumer searches the catalogue for dataset, application or infrastructure offering. The consumer defines the search terms in the search client app and the catalogue on the governance authority agent executes the search in the catalogue. This is described in detail in ACV Dynamic - BP 06 - Search on Catalogue (Infrastructure, Data, Application). The process consists of:

    - The Consumer (or provider) uses the search client app to write his search terms. It is possible to use two different ways of searching, quick search or advanced search.

- The consumer calls a service in the Query Mapper Adapter on the Governance Authority. This service maps the search terms onto executable queries for the catalogue and also ensures that the consumer can only see the offerings that allow it by enforcing the policy.

- The query is executed by the catalogue itself and the results are returned to the consumer (provider).

1. The fourth part consists of the consumption which is declined in 3 different resource consumptions: data direct download, Infrastructure consumption and data consumption through an application (also sometimes referred to as "bundle"):

    - 4a. The first type of consumption is the direct consumption of Dataset ACV Dynamic - BP 09A - Consumer consumes a data resource from the provider. The consumer has found the offering that he wants from the central catalogue and next he wants to consume the data. this process in simple terms consists of three sub-processes:

        - The consumer uses the connector to establish a contract with the provider (described in detail in ACV Dynamic - BP 07A - Establish a usage contract agreement).

        - The control planes perform the contract negotiation between the connector of the consumer and provider (also includes the enforcement of the policies).

        - The data plane is used to transfer the data from provider to consumer.

    - 4b. The second consumption is the infrastructure consumption ACV Dynamic - BP 08 - Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider. The consumer finds the offering in the central catalogue and then performs the request for its consumption.

        - The consumer uses the connector to establish a contract with the provider (described in detail in ACV Dynamic - BP 07A - Establish a usage contract agreement).

        - The control planes perform the contract negotiation between the connectors of the consumer and the provider. The control plan also includes the enforcement of the policies.

        - The infrastructure provider retrieves, validates and triggers the deployment script of the infrastructure offering.

        - The infrastructure provider retrieves the access data for the infrastructural resource and

shares them with the consumer.

- 4c. Besides the direct consumption of a dataset, the data consumption is supported through a processing service over an application ACV Dynamic - BP 09B - Consumer receives data processing service over a dataset via an Application. The steps are a bit more complex due to the need for infrastructure to host the application and dataset:

  - The uses the connector to establish a contract with the provider (described in detail in ACV Dynamic - BP 07A - Establish a usage contract agreement).

  - The control plane is negotiated between the connector of the consumer and provider (also includes the enforcement of the policies).

  - An infrastructure is provisioned for the consumption (ACV Dynamic - BP 08 - Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider) and the dataset and application are installed on that infrastructure.

  - The consumer gets (restricted) access to this infrastructure.

####  8.2.21. <a name='ACVDynamic-BP05B-Providermanagesresourcedescriptions'></a>ACV Dynamic - BP 05B - Provider manages resource descriptions

##### Define and Publish Self-Description

This process outlines how a self-description can be defined and subsequently published in the Catalogue. Certain fields within the self-description link to other resources, which therefore need to be created beforehand. For instance, an infrastructure offering requires a deployment script to be added in advance so that it can be referenced within the self-description.

![](./media/image38.jpeg)

1. **Schema Synchronisation:** The SD Tooling component on the Provider side initiates a request for schema definitions from its local Schema Registry, which is kept in sync with the one on the Governance Authority node. This ensures consistent schema access and alignment across participants, supporting unified self-description formats in the Data Space. The retrieved schema definitions are stored in a local Schema Datastore on the Provider’s end, ensuring quick access and version control.

1. **Create Self-Description:** Providers can create a new self-description or modify an existing one through the User Interface. This interface allows them to fill in necessary fields or use a previously stored self-description template.

2. **Syntax Validation:** The Syntax Validation component within SD Tooling checks the initial structure of the self-description to confirm it meets the required format. While primarily focusing on the form of the self-description, this step also checks for basic schema compliance. If any issues are found, the provider is prompted to make corrections before proceeding.

3. **Registering Self-Description:** Following syntax validation, the self-description is directed to the Connector component, where it is registered as an asset. This registration is critical for linking the self-description to a specific connector instance, enabling controlled access for consumption by the consumer.

4. **Signing and Publication:** The Signing/Publication Service manages the integrity and authenticity of the self-description. It signs the document using the Provider’s private key to prevent tampering and then publishes the signed self-description to the Catalogue. A copy of the signed self-description is also stored locally in the Provider’s Wallet for record-keeping purposes. The Wallet maintains a history of signed copies, with any necessary purge or retention policies applied to manage storage effectively. These policies should specify when older records are archived or deleted to optimise space and meet governance standards.

5. **Semantic Validation:** After publication, the Catalogue on the governance node initiates Semantic Validation. This step checks that the self-description adheres to the Data Space’s vocabularies and ontology standards, ensuring semantic consistency.

6. **Quality Check:** The Catalogue also performs a Quality Rules check to verify that the self-description meets all mandatory quality standards. If any semantic issues are identified, the End User is notified to address specific violations. If the self-description passes all checks successfully, the End User receives a confirmation notification, indicating that the resource is now ready for publication within the Data Space.

7. **Database Storage:** Upon passing all validations, the self-description is stored in the Catalogue’s Database along with its associated metadata, making it discoverable and accessible to other participants in the Data Space.

##### Retrieve SD Metadata

This process illustrates how the metadata (such as status) of a self-description (SD) can be retrieved by a Provider. The different possible statuses for a self-description are outlined in the Gaia-X Federation Services documentation (40.3 Product Constraints) [here](https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05_FC_CCF/fc_ccf/)<sup>19</sup>.

[19 https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05\_FC\_CCF/fc\_ccf/](https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05_FC_CCF/fc_ccf/)

![](./media/image39.png)

1. **Initiate Metadata Request:** The Provider initiates a request to retrieve metadata associated with a specific self-description. This request includes the unique identifier of the desired self-description and is sent to the **Catalogue** on the **Governance Authority Node**.

2. **Query Metadata:** Upon receiving the request, the Governance Authority Node processes it by querying its **Metadata Database** to locate the requested metadata. This step ensures that the metadata aligns with the unique identifier provided.

3. **Return Metadata:** After locating the requested metadata, the **Catalogue** prepare a response containing the metadata details.  This ensures the requested information is available for consumption.

4. **Display to User:** The **SD Manager** receives the metadata and presents it to the Provider's end user, allowing them to view details like the status of the self-description.

##### Retrieve Full Self-Description

This sequence describes the steps taken by a provider to retrieve a complete Self-Description (SD) for a resource.

![](./media/image40.png)

1. **Initiate SD Request**: The process begins with the provider using the **SD Manager** to initiate a request for a specific self-description by sending its unique identifier (SD ID) to the **Management Service** hosted on the **Governance Authority Node**.

2. **Query Self-Descriptions**: After processing, the **Management Service** queries the **Self-Description Database** to retrieve the detailed self-description associated with the given SD ID.

3. **Respond with Self-Description**: Once the full self-description is retrieved, it is sent back to the provider through the **Response SD** component. This self-description includes all necessary metadata and resource information.

4. **Display to User**: The SD Manager on the provider node displays the retrieved self-description to the provider’s end-user through its User Interface.

1. **Optional Storage in Wallet**: Optionally, the retrieved self-description can be stored in the provider’s

**Wallet** for local record-keeping or offline access.

##### Revoke a Self-Description (SD)

This process outlines how a provider can revoke an SD in the system, with possible statuses detailed in the [Gaia-X documentation](https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05_FC_CCF/fc_ccf/)<sup>20</sup> (40.3 Product Constraints).

[20 https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05\_FC\_CCF/fc\_ccf/](https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05_FC_CCF/fc_ccf/)

![](./media/image41.jpeg)

1. **Initiate Status Change**: The provider, through the **SD Manager** on the Provider Node, initiates a request to revoke a specific SD by sending the SD ID to the **Catalogue** on the **Governance Authority Node**.

2. **Revoke SD**: The system then revokes the SD in the **Catalogue** database to reflect the new status for the Self-Description.

3. **Response and Display**: The **Management Service** confirms the status update by returning the new status to the **SD Manager**. If the user interface (UI) is used, the updated status is displayed to the provider end user.

####  8.2.22. <a name='ACVDynamic-BP06Consumersearchesresourcesindataspacecatalogues'></a>ACV Dynamic - BP 06 – Consumer searches resources in data space catalogues

The process describes the end user searching for a resource in the catalogue. The end user can either use the quick search or the advanced search. For the advanced search, it is a prerequisite that the local schema registry of the provider/consumer is synced manually with the central schema registry of the governance authority. The search request is sent to the catalogue. The query mapper translates the query input to the related database query language and adds the filters based on the access policies related to the user performing the request. The search engine executes the search queries and returns the results. The result is then displayed in the end User's search Client.

![](./media/image42.jpeg)

##### User Search Request Initiation

The user initiates a search request through the **Search Client**.
Here, the user enters the search criteria, which could include keywords, filters, or other parameters relevant to the desired resources (e.g., datasets or applications).

For the Advanced Search the form of the search is defined by the schema in the **Schema Registry**.

##### Policy Filter Service

The validated search request is forwarded to the **Policy Filter Service**. This service checks the user’s access rights based on the policies defined in the **Policy Creator Component**.

By applying the relevant filters, the Policy Filter Service modifies the search query to restrict results to only those resources the user is authorised to view.

##### Query Translation by Adapter Component

The **Query Mapper Adapter** Component receives the policy-filtered search request and translates it into a query language that aligns with the Catalogue’s database structure.

This step includes mapping the search parameters to the Catalogue’s internal query schema and
embedding any access restrictions set by the Policy Filter Service directly into the query.

##### Catalogue Component Query Execution

The **Catalogue** Component receives the translated and filtered query from the Adapter. Within the Catalogue, the **Search Engine** processes the query by scanning its database, which houses all signed self-descriptions, metadata and associated policies.

The Catalogue ensures that each self-description or metadata entry returned aligns with the access policies, ensuring compliance with data governance standards.

##### Result Return to Search Client

After processing the query, the **Catalogue Component** sends the authorised results back through the **Adapter Component**, which re-formats them for the Search Client’s display needs. The Search Client then presents these results to the user in a structured format, along with relevant metadata to provide a comprehensive view of each item.

####  8.2.23. <a name='ACVDynamic-BP07-ConsumerandProviderestablishausagecontractforselectedcatalogueitems'></a>ACV Dynamic - BP 07 - Consumer and Provider establish a usage contract for selected catalogue items

This dynamic view for the "**Establish Usage Contract Agreement**" process captures the flow of interactions between various components involved in initiating, negotiating, validating and finalising a contract agreement between a Consumer and Provider. The view is structured into four primary sections representing different roles: Consumer, Connector, Provider and Governance Authority.

**Preconditions:**

- **Consumer Discovery and Decision:** The Consumer must have discovered and selected the desired resource from the Dataspace's Catalogue, reviewed the associated terms and conditions within the Usage Contract template (Business Process - 06) and made the decision to consume the resource (Business Processes - 08, 09A and 09B)*.*

- **No Existing Contract:** There must not be an existing Usage Contract in place that covers the specific resource and terms of the current consumption request.

![](./media/image43.png)

1. **Initiating Contract Negotiation (Consumer to Connector)**: The Consumer initiates a contract negotiation through the Connector’s control plane by creating a "Contract Offer Request." This request is sent to the Provider’s Connector, initiating the contract establishment process.

2. **Contract Offer Creation and Validation (Provider)**: Upon receiving the Contract Offer Request, the Provider’s Connector generates a "Contract Offer" and sends it back to the Consumer Connector for validation. The Consumer then reviews and validates this offer to ensure it meets their requirements.

3. **Agreement Formation and Validation (Bidirectional Communication)**: If the Consumer accepts the offer, the Consumer Connector initiates the creation of a "Contract Agreement." This agreement is validated by both the Consumer and Provider’s Connectors to ensure mutual compliance. Once validated, both parties confirm the contract through Verifiable Credentials.

4. **Verification and Issue of Usage Contract VC**: The Provider invokes the VC Issuer to issue a Verifiable Credential (VC) for the Usage Contract Agreement. This credential is signed by a signer and service subsequently returned and stored securely within the VC storage of the Wallet for regulated access to usage terms. This is then repeated on the Consumer's side to issue, sign and securely store VC for the Usage Contract Agreement on the customer’s side.
5. **Persisting Agreement (Wallet & Storage)**: After the VC Usage Contract is signed and securely stored in the digital wallets of both the consumer and the provider, a copy of the contract (in a format to be determined, potentially a third VC or a traditional record) will be stored by the provider for future reference, such as billing and auditing purposes.

####  8.2.24. <a name='ACVDynamic-BP08-ConsumerconsumesaninfrastructureresourcefromaProvider'></a>ACV Dynamic - BP 08 - Consumer consumes an infrastructure resource from a Provider

The dynamic view diagram illustrates the orchestrated interactions required to provision infrastructure resources and to deploy applications on the provisioned infrastructure asset. This view focuses on the coordinated roles of the **Triggering Module**, **Broker**, **Storage** and **Infrastructure Provisioner.**

##### Preconditions

- Infrastructure of the Data Space governance authority had been set up (agent deployed);
- Infrastructure of the infrastructure provider had been set up (agent deployed);
- Infrastructure service offering(s) had been listed on the catalogue (and therefore registered as connector assets), as per BP 05;
- Infrastructure Consumer has been onboarded to the Data Space (as per BP 03A and BP 03B);
- Infrastructure Consumer is authenticated and has been authorised;
- Main Infrastructure instance of the infrastructure consumer had been set up (agent deployed).

##### Triggering and Infrastructure Provisioner Modules

This process outlines how the deployment script can be added, removed, invalidated and triggered, using the

Triggering and Infrastructure Provisioner Modules.

![](./media/image44.jpeg)

##### Triggering Module

The module is in charge of doing the management of the life cycle of the Deployment Scripts and Configuration Scripts. The building blocks are:

**API**: The request to the triggering module API would be received either from the "script management UI" when a deployment script is being added or is being modified, or from other components of Simpl such as connector extensions (at the time of contracting between two connectors, to send the Deployment Script ID and other relevant information such as the Consumer Email, and trigger the execution of deployment script, which provisions the infrastructure resources and deploys apps asynchronously).

The same applies to the decommissioning process that can be triggered from the "script management UI" or from a "Triggering Decommission"
client.

**Script Storage Management**: is the functionality of the backend, accessible via the API which also is available via the UI that relies on the API. Using this functionality, service providers (infrastructure, app or data) can store Deployment Scripts and receive a unique identifier (DeploymentScriptID) assigned to that specific script. At the time of adding the scripts, they are being validated to not contain malicious code. Script are added to a repository and a database at the same time, to have a mechanism to check their integrity in the future and at the time of retrieval.

- **Add Script:** Loads the deployment script

- **Generate Unique ID**: Assigns a unique identifier ( tracking purposes.) to each script for

- **Validate Script**: Ensures the script is free of malicious code.  Scripts failing this check are rejected.

- **Hash the Script**: Generates a hash value for the script, which is stored in the database to enable future integrity checks.

- **Store Script in DB**: Saves the script’s metadata and hash securely in the database, with protections against SQL injection attacks.

- **Store Script in Repo**: Stores the actual script file in a local repository for retrieval during execution.

**Script Configuration Management**: is the functionality of the backend, accessible via the API which also is available via the UI that relies on the API. Using this functionality, service providers (infrastructure, app or data) can store Configurations Scripts and assign them to specific Deployment Script. At the time of adding a Configuration, it's being validated. Configurations are added to a database at the same time and are bonded to a Deployment Script.

- **Add Configuration:** Loads the configuration script

- **Validate the Configuration**: Ensures the Configuration script is in the correct format. Scripts failing this check are rejected.

- **Store Script in DB**: Saves the Configuration script in the database, with protections against SQL injection attacks.

**Invalidate Script:** is the functionality of the backend for disabling a Deployment Script, accessible via the API which also is available via the UI that relies on the API. Using this functionality, service providers (infrastructure, app or data) can disable Deployment Scripts. At the time of disabling a Deployment Script, it's being checked.

- **Invalidate Script**: Changes the status of the Deployment Script

- **Validate Removal Criteria**: Enforces predefined rules before invalidating a script.

- **Flag as Invalid in DB**: Updates the script's validity status in the database to indicate it is no longer active.

- **Remove from Repo**: Deletes the script file from the repository, though its metadata remains in the database for audit or business purposes.

**Script Execution**: is responsible for handling deployment script retrieval, validation, and execution requests.

- **Retrieve Deployment Script**: When a request containing the is received, the module retrieves the script from the repository.

- **Validate Deployment Script**: Checks the integrity of the retrieved script by generating a new hash and comparing it with the hash stored in the database. Integrity failures trigger errors, preventing execution.

- **Recognise Post-Configuration Script**: If the Crossplane/Terraform configuration file contains a Cloud-init configuration section containing post provisioning configurations, it will be recognised, to be encoded to base64 (as described in the next steps, since it's required by Crossplane/Terraform), after proper modifications (e.g., adding a public key or password that's generated by the access management module, as described in the **Access Management**).

- **Hash/Encode**: Encodes the Cloud-init configuration (if exists) using Base 64. Hashes the randomly generated password by the **Access Management** (if exists) using SHA 256.

- **Modify Deployment Script**: Replaces the simple-text Cloud-init configuration with the base64 encoded version of it, which contains the added information such as the encrypted password or the public key.

- **Trigger Deployment Script Execution**: Sends the deployment script to the **Infrastructure** **Provisioner** via the **Message Broker**, ensuring asynchronous communication for scalability.

**Access Management:** is responsible for the creation of the access of the resource and to send it to the End User.

- **Generate Password**: When a request containing the module retrieves the script from the repository.  is received, the

- **Retrieve Access Data**: Checks the integrity of the retrieved
    script by generating a new hash and comparing it with the hash
    stored in the database. Integrity failures trigger errors,
    preventing execution.

- **Share Access Data**: Shares the endpoints, credentials and any
    information relevant to the provisioned instance (or deployed
    applications). Currently, it relies on the SMTP emailer and will be
    replaced by wallet solutions in a future release.

- **SMTP Emailer**: Shares the access information with the Consumer,
    using the email address which was received during the triggering process.

**Decommissioning:** is the functionality of decommissioning a resource that has been created through a , accessible via the API which also is available using the UI that relies on the API. Using this functionality, one can disable Deployment Scripts upon specific scenarios like for instance: end of a contract, violation of a policy, etc...

- **Invalidate Script**: Changes the status of the Deployment Script

- **Validate Removal Criteria**: Enforces predefined rules before invalidating a script.

- **Flag as Invalid in DB**: Updates the script's validity status in the database to indicate it is no longer active.

- **Remove from Repo**: Deletes the script file from the repository, though its metadata remains in the database for audit or business purposes.

**Message Broker:** The **Message Broker** facilitates communication between the **Script Execution Module** and the **Infrastructure Provisioner Module**.

##### Infrastructure Provisioner Module

The module is in charge of provisioning and decommissioning of the infrastructure resources and completing post-provisioning configuration tasks. The building blocks are::

**Provisioning:** is the responsible for the provisioning process on the Cloud Provider side.

- **Validate Deployment Script**: Checks the script for syntax correctness and interpretability to avoid execution errors.

- **Execute Deployment Script**: Provisions infrastructure resources based on the script’s
configuration.

- **Post Configuration**: Completes additional tasks, such as setting policies, deploying applications, mounting or attaching storages and loading datasets as specified on the post configuration (Cloud-init) section of the deployment script.

- **Share Access Data**: Shares access information (such as endpoints) to the **Access Management Module**, via the **Message Broker.**

**Decommissioning:** is the responsible for the decommissioning process on the Cloud Provider side.

- **Run pre-decommissioning tasks**: Such as making a snapshot of the resources, depending on the business requirements (yet to be clarified by Business).

- **Decommission**: Terminate/destroy the resources.

**Storage Solutions:** Consists of the **Database**, **Git-Based Repository** and **Wallet** ensuring secure storage and retrieval of deployment scripts and passwords.

- **Database**: Stores metadata and hashes for each script to facilitate integrity verification.

- **Repository**: Hosts the actual deployment scripts for retrieval during provisioning.

- **Wallet**: If a random password generation is necessary for the instance that is going to be provisioned, this password will be temporarily stored on the wallet (Hashicorp vault, in this case), until the provisioning is finalised and the password is going to be communicated to the consumer and to be deleted from the wallet.

**Cloud Provider:** Consists of the **Cloud Provider Infrastructure** where the resources are created.

####  8.2.25. <a name='ACVDynamic-BP09A-ConsumerconsumesadataresourcefromaProvider'></a>ACV Dynamic - BP 09A - Consumer consumes a data resource from a Provider

The Data Provider is open to offering straightforward access to the dataset for the consumer. This access can be facilitated through a direct download, making the process simple and efficient. To ensure proper governance, a formal contract will be established between both parties. Since the data is downloaded, Simpl no longer has control over its usage, and therefore this contract will define and enforce legally binding usage policies as well as access policies. These measures will provide clarity and security for both the Data Provider and the consumer, safeguarding proper usage of the data.

**Preconditions:**

- Data Provider has registered the resource at the Connector;

- Data Provider has created the SD for the resource (meta data
    description) and uploaded the SD to the data catalogue;

- Consumer has logged in through their agent;

- Consumer found the needed dataset using the searching capabilities
    on the Data Catalogue;

- If the contract doesn't exist, Consumer and Provider must establish
    a Contract on the requested resource (BP7 - see relative
    architecture for further details);

- Consumer has available and compatible storage.

**Assumptions for the current release:**

- The existence of the contract is not checked.

The view shows the dynamic application view of consuming a data resource by directly being given access to the dataset. It outlines the key functional components involved in the process of consuming a data resource.

The consumer initiates a request for the resource previously found in the catalogue, for which a contract has already been established. This request is sent to the provider through the connector. Upon receiving the request, the provider verifies the policies to ensure that the consumer has the necessary permissions to perform the requested action. The policies that are checked are only those that can technically be enforced. For all others, since the dataset is downloaded, the contract enforces the legally binding usage policies.
Once the policies are confirmed, the transaction takes place between the two data orchestrator

components, which, at the moment, are implemented as extensions of the EDC connector. These orchestrator components handle the interface between the connector and the actual source on the provider side and sink on the consumer side of the data.

![](./media/image45.jpeg)

##### Dataset Selection by the Consumer:

- the process begins in the *catalogue client application* on the consumer side, where the consumer selects a dataset of interest.  This action initiates a *"Request Consumption of Data Asset"* message, which is sent to the *Contract Negotiation Adapter*.
- This message signals the consumer’s intent to access the resource and moves the negotiation process forward.

##### Creation of Request Bundle:

- The *Contract Negotiation Adapter* takes the consumer’s request and compiles a *Request Bundle*.
- This bundle includes information about the selected dataset and any initial parameters needed to facilitate negotiation. It is forwarded to the consumer’s *Connector (Control Plane)* for further processing.

##### Requesting an Offering from the Provider:

- The consumer’s *Connector (Control Plane)* sends a *Request Offering* message to the provider’s *Connector (Control Plane)*.
- This step involves querying the provider’s system to locate the
    requested dataset and determine its availability.

##### Asset Validation by the Provider’s Connector:

- The provider’s *Connector (Control Plane)* checks the *Asset Catalogue* for the requested dataset:

- **If the dataset is not found**, the provider responds with a *Resource Not Found Message*. This message is propagated back through the consumer’s *Connector* and *Contract Negotiation Adapter* to notify the consumer, effectively halting the process.

- **If the dataset is found**, the workflow transitions into the contract negotiation phase.

##### Contract Negotiation Between Connectors:

- Once the dataset is validated, the consumer and provider’s
    *Connectors (Control Planes)* begin negotiating the terms of
    usage.

- This includes setting access conditions, pricing, compliance
    requirements, and obligations. The outcome of this step is a
    draft contract that must undergo further validation.

##### Policy Evaluation on the Provider’s Side:

- The draft contract is sent to the provider’s *Policy Engine* for
    evaluation against governance and compliance rules.

  - **If the policy check fails**, the *Policy Engine* sends a notification back to the consumer (via the *Connector Control Plane* and *Contract Negotiation Adapter*) explaining the violation. The process halts here unless the consumer modifies the request to comply.

  - **If the policy check succeeds**, the *Policy Engine* approves the contract, and the workflow proceeds to finalisation.

##### Notification of Policy Check Results:

- The results of the policy evaluation (either success or failure) are sent back to the consumer’s *Connector (Control Plane)*.

- **In case of failure**, the *Contract Negotiation Adapter* notifies the consumer, providing details about the violation.

- **If the policy check is successful**, the contract is finalised and marked as complete.

##### Finalisation of Contract Agreement:

- Once approved, the contract agreement is formalised within the
    *Control Plane* of both the consumer and provider connectors.

- At this point, both parties have a binding agreement that
    governs the terms for the upcoming data transfer.

##### Initiation of File Transfer Request:

- With the contract in place, the consumer’s *Data Plane Extension
    for S3* sends a *Request File Transfer* message to the
    provider’s *Data Plane Extension for S3*.

- This request includes the **contract agreement ID** as a
    reference, ensuring that the data transfer adheres to the agreed
    terms.

##### Processing the File Transfer:

- The provider’s *Data Plane Extension for S3* verifies the file
    transfer request using the contract ID and cross-checks it
    against the agreed terms.

- Once validated, the dataset is securely transferred to the
    consumer, completing the process.

####  8.2.26. <a name='ACVDynamic-BP09B-Consumerreceivesadataprocessingserviceonadataresourceviaanapplication'></a>ACV Dynamic - BP 09B - Consumer receives a data processing service on a data resource via an application

The consumer seeks to perform actions such as visualisation or processing on a dataset owned by a data provider but does not have direct access to the data itself. Instead, the consumer selects and enters into a contract for an offering from the data provider, which includes the provisioning of an infrastructure resource. An application is then deployed on this infrastructure, enabling the necessary processing of the dataset.

Access is provided exclusively through a direct link to the application, ensuring that the consumer cannot directly access the data. As part of the contractual agreement, the consumer is prohibited from attempting to access the data in any way.

**Preconditions:**

- Data Provider has registered the resource at the Connector;

- Data Provider has created the SD for the resource (metadata
    description) and uploaded the SD to the data catalogue;

- Consumer has logged in through their agent;

- Consumer found the needed resource using the searching capabilities
    on the Data Catalogue and selected the bundle of dataset,
    application and infrastructure associated with the dataset;

- If the contract doesn't exist, Consumer and Provider must establish
    a Contract on the requested resource (BP07) (see relative
    architecture for further details).

The view shows the dynamic application view of consuming a bundle resource (dataset, application and infrastructure bundled together) by being given access to the provisioned node where the bundle is deployed. It outlines the key functional components involved in the process of consuming the resource.

In this scenario, the goal is to ensure that the consumer gains access only to the application, without direct access to the dataset itself.
When the consumer selects and contracts a data processing service offering after the contracting is done, the infrastructure resource provisioning and the deployment of the application over the infrastructure instance will take place in the background and the Consumer will in the end receive the access data and credentials only to the deployed application. The access to the application is not depicted in this scenario.

The components coloured in grey are related to the BP07 (Contract Manager) as well as BP06 (Search) and

they are mainly referring to the preconditions.

The diagram represents the action performed to trigger the Bp which consists in using the endpoint, with the needed parameters, contained in the selected description, the user can initiate the contract negotiation process.

The diagram also shows the flow of how the consumer is requesting a bundled resource via a data provider to the infrastructure provider and receives the respective access. The consumer will request the offering via the Catalogue Client UI, based on a previously identified search result. The Contract Negotiation Adapter is handling the request from the consumer, filtering for the requested asset on the provider's catalogue and return the offering along with the respective usage and access policies. The user is then accepting those and at the same time start the contract negotiation. The contract negotiation adapter is building the request for the connector. After finalising the contract negotiation, the infra structure deployment is triggered.
Once this step is completed, the access information is passed to the user,

![](./media/image46.jpeg)

##### Resource Selection:

    - The **Catalogue Client Application** on the Consumer side
        initiates a request for consuming a bundled resource (dataset,
        application and infrastructure) by selecting it from a search
        result. This request is sent to the **Contract Negotiation
        Adapter** to begin the process.

##### Request Offering:

    - The **Contract Negotiation Adapter** processes the Consumer's
        request by forwarding it to the

**Connector (Control Plane)** on the Data Provider’s side.

- The **Connector** checks the requested resource against its **Asset
    Catalogue**:

  - If the asset is **not found**, a "Resource Not Found" message is
        sent back to the Consumer.

  - If the asset **is found**, the Connector retrieves the
        associated offering details, including usage and access policies
        and returns them to the Consumer for review.

##### Policy Agreement:

- The Consumer, using the **Catalogue Client Application**,
    reviews the retrieved offering details.

- Upon agreeing to the usage and access policies, the Consumer
    initiates a contract negotiation via the **Contract Negotiation
    Adapter**.

##### Contract Negotiation Request:

- The **Contract Negotiation Adapter** composes a contract
    negotiation request and sends it to the **Connector (Control
    Plane)** of the Data Provider.

- The **Policy Engine** evaluates the request based on predefined
    policy rules:

    - If the **policy check fails**, the Consumer is notified of
        the violation.

    - If the **policy check succeeds**, the contract is finalised
        and a confirmation is sent to the Consumer.

##### Infrastructure Deployment Trigger:

- Once the contract is finalised, the **Connector (Control
    Plane)** triggers the **Infrastructure Orchestrator** to begin
    the provisioning process for the infrastructure and application
    deployment.

##### Triggering Deployment:

- The **Infrastructure Orchestrator** sends a deployment command
    to the **Triggering Module** of the Infrastructure Provider,
    detailing the specifications for provisioning the required
    infrastructure and deploying the application.

##### Provisioning and Deployment:

- The **Triggering Module** provisions the infrastructure instance
    and deploys the application onto it as per the deployment
    command.

- Once the deployment is complete, the **Triggering Module**
    fetches the access credentials (e.g., application URL, API keys)
    and sends them back to the **Infrastructure Orchestrator**.

###### Returning Access Information:

- The **Infrastructure Orchestrator** relays the access
    information to the **Connector (Control Plane)** on the Data
    Provider’s side.

- The **Connector** forwards the access details to the **Contract
    Negotiation Adapter**, which delivers them to the Consumer,
    completing the workflow.

This scenario follows the one above. Once the login credentials are received, the user accesses the dedicated infrastructure through a direct link.

![](./media/image47.png)

###  8.3. <a name='ACV-Domain3-ManagementOperationofDataSpace'></a>ACV - Domain 3 - Management/Operation of Data Space

This section describes the architecture for Monitoring and Logging, within a single node (Simpl-Open agent) and does not (yet) consider inter-nodes setup.

The diagram presents a static application view of the domain.

![](./media/image48.jpeg)

####  8.3.1. <a name='Simpl-OpenApplicationComponent'></a>Simpl-Open Application Component

- This component represents an abstraction of any Simpl-Open
    application component which are being monitored. These components
    can produce:

- Technical logs generated by the application and the underlying platform - e.g. access logs, error logs, etc. ;

- Business events generated by the application upon specific triggers in the business workflow \- e.g. "Participant successfully onboarded";

- Infrastructure metrics - e.g. CPU utilisation, RAM utilisation, etc. ;

_ Health checks which are APIs implemented by the application components of the Simpl-Open agent to report on the status of the service - e.g.
HTTP 200 "OK".

- Tracing data to discover potential bottlenecks in the request processing.

####  8.3.2. <a name='PlatformAPI'></a>Platform API

- The platform API is an API provided by the platform on which
    Simp-Open application components are deployed, which allows to
    collect enriched logs and metrics.

####  8.3.3. <a name='MonitoringService'></a>Monitoring Service

- The **monitoring service** is modelled as a service which is offered
    to all the Simpl-Open Application Components. It is implemented
    through the set of components described below.

####  8.3.4. <a name='LogCollectionAgent'></a>Log Collection Agent

- The **log collection agent** collects Technical and business logs
    from each **Simpl-Open application component** and forwards them to
    the **log ingestion pipeline**.

####  8.3.5. <a name='LogIngestionPipeline'></a>Log Ingestion Pipeline

- The **log ingestion pipeline** receives the logs from the **log
    collection agent** and standardises their format before storing them
    in the **logs repository**.

####  8.3.6. <a name='InfrastructureMetricsCollectionAgent'></a>Infrastructure Metrics Collection Agent

- The **infrastructure metrics collection agent** collects
    infrastructure metrics from each **Simpl-Open application
    component** and stores them directly in the **log's repository**.

####  8.3.7. <a name='LogsRepository'></a>Logs Repository

- The **logs repository** serves as a central hub to store all types
    of logs and metrics. It then feeds the

**monitoring space**, the **logs visualisation** component and the **reporting** component.

####  8.3.8. <a name='MonitoringSpace'></a>Monitoring Space

- The **monitoring space** displays dashboards built on top of the
    different logs but can also directly query health endpoints to
    display their status.

####  8.3.9. <a name='LogsVisualisation'></a>Logs Visualisation

- The **logs visualisation** component allows to run queries on the
    logs and visualise them in a user interface. Logs visualisation and
    monitoring space share a common UI with distinct tab for each
    functionality.

####  8.3.10. <a name='Reporting'></a>Reporting

- The **reporting** component includes both a user interface from
    which exports can also be

performed and an API to query logs for other purposes such as monitoring federation or billing.

####  8.3.11. <a name='AlertManager'></a>Alert Manager

- The **monitoring space** is connected with an **alert manager** to
    trigger alerts based on predefined thresholds.

####  8.3.12. <a name='HealthChecks'></a>Health Checks

- An internal scheduler is querying for health statuses of Simpl-Open
    components and store it in Elastic for further visualizations.

####  8.3.13. <a name='ApplicationTracing'></a>Application Tracing

- Provides a mechanism to follow API requests '*journey*' though
    components of Simpl-Open agent.

###  8.4. <a name='ACVDynamic-WF12B-LocalNodeLoggingandMonitoring'></a>ACV Dynamic - WF 12B - Local Node Logging and Monitoring

Below diagram describes how the components presented above interact with each other to rend the functionalities.

![](./media/image49.jpeg)

The Simpl-Open Application Component generates various types of data, including technical logs, business events, infrastructure metrics and health check outputs. These data streams are exposed via APIs for collection.

1. **Log and Event Generation**: The Simpl-Open Application Component
    produces technical logs, business events, infrastructure metrics and
    health check data, exposing these via APIs.

2. **Logs Collection**: The Logs Collection Agent retrieves technical
    logs and business events, forwarding them to the Logs Ingestion
    Pipeline for processing.

3. **Metrics Collection**: The Infrastructure Metrics Collection Agent
    gathers infrastructure metrics and directly forwards them to the
    Logs Repository.

4. **Log Transformation**: The Logs Ingestion Pipeline processes and
    transforms the raw logs into a standardised format before storing
    them in the Logs Repository.

5. **Centralised Storage**: The Logs Repository stores technical logs, infrastructure metrics and business events in dedicated sections, ensuring they are accessible for subsequent steps.

1. **Log Visualisation**: The Logs Visualisation component retrieves
    and displays logs for analysis, allowing users to review technical,
    infrastructure and business-related events.

2. **Data Aggregation**: The Monitoring Space aggregates logs and
    metrics, enabling real-time analysis of system health and
    performance.

3. **Alert Generation**: The Alert Manager processes aggregated data,
    generating alerts for any anomalies or threshold breaches and
    notifying relevant stakeholders.

4. **Report Generation**: The Reporting Module queries logs and metrics
    from the Logs Repository to create detailed reports.

5. **Report Presentation**: These reports are displayed through a
    user-friendly interface, providing actionable insights for
    decision-making.

##  9. <a name='Interfaces'></a>Interfaces

###  9.1. <a name='APIs'></a>APIs

The table below presents the APIs of all the components depicted on the application deployment views. These APIs can be correlated to the Application Components Views static diagrams (per domain) through the numbering appearing on both the diagrams and the first column of this table.

Simpl-Open uses 2 types of APIs:

1. Synchronous JSON/HTTP APIs;

2. Asynchronous JSON/Kafka APIs.

Each API is described in a functional way and linked to the technical contract definition (e.g. OpenAPI definition for sync APIs) which is stored in GitLab.

The API guidelines of Simpl-Open can be found in the Simpl Contributions Code of Conduct & Guidelines.

The '***Monitoring Integration***' column indicted if an API endpoint emits business log to the centralised monitoring component. In the end state all API endpoints should emits business logs to ensure auditability and traceability of all flows.

| # | Component | Sync APIs | Async APIs | Monitoring Integration (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 1 | SD Tooling | SD Tooling APIPOST /sd/enrichAndValidate - Register SD Json and return it enriched and validatedPOST /sd/publish - Publishes a finalized (enriched, validated and signed) SD json into the provider catalogueGET /contract/identity/attributes- Retrieve available identity attributesGET /contracyt/access/actions - Get access policy actionsPOST /contract/access - Create Access PoliciesPOST /contract/usage - CreateUsage Policies | https:// code.europa. eu/simpl/ simpl-open/ development/data1/ sdtooling- api-be/-/ blob/ develop/ openapi/ openapi- v1.yaml? ref_type=hea ds | c: schema-changed |  | yes | yes |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | POST /contract/validate - Return JSON validatedGET /shape/fileContent - Returns the TTL shape file content for the specified ecosystem and nameGET /shape/files - Retrieve all available shapes/schemas |  |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 2 | EDC Connector Adapter | EDC Connector Adapter Application APIGET /transfer/status/{id}POST /transfer/startPOST /contract/offers/searchPOST /contract/negotiation/startGET /contract/negotiation/ status/{id}GET /configuration/participantPOST /registration/register | https:// code.europa. eu/simpl/ simpl-open/ development/data1/ edcconnecto radapter/-/ blob/ develop/ openapi/ openapi- v1.yaml? ref_type=hea ds |  |  | yes | yes |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 3 | Validation API | Validation APIPOST /resourceAddress/validate- Validate ResourceAddress against Json SchemaPOST /sd/validate - Validate Json-LD file against TTL schema | https:// code.europa. eu/simpl/ simpl-open/ development/data1/ sdtooling- validation- api-be/-/ blob/ develop/ openapi/ openapi- v1.yaml? ref_type=hea ds |  |  | yes | yes |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 5 | Signer Service | Signer Service/v1/sign - Sign self-description. | https:// gitlab.eclipse.org/eclipse/ xfsc/tsa/ signer/-/ blob/ocm- wstack/gen/ http/ openapi3.jso n |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 6 | Catalogue Client Application | Advanced Search APIPOST /search/quick - Quick searchPOST /search/advanced - Advanced searchGET /search - Returns self- descriptionGET /shape/files - Return all available shapes ttl file based on ecosystemGET /shape/file - Return the file shape ttl if present | https:// code.europa. eu/simpl/ simpl-open/ development/data1/xfsc- advsearch- be/-/blob/ develop/ openapi/ openapi- v1.yaml? ref_type=hea ds |  |  | yes | yes |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 7 | Schema Management | Schema Management APIPOST /schemas - Create a new resource description schemaPOST /schemas/{schemaId}/ versions - Create a new version of an existing resource description schemachangeSchemaConfiguration -Update the yaml configuration;uploadSchemaConfiguration -Add a new yaml configuration;revokeSchema - Delete the configuration and remove the schema from the catalogue;listAvailableSchema - List all theschemas currently loaded in the catalogue; | https:// code.europa. eu/simpl/ simpl-open/ development/gaia-x-edc/ simpl- schema- manager/-/ blob/ develop/ openapi/ schema_ope napi.yaml? ref_type=hea ds | p: schema-changed |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | transformSchema - Transform the yaml configuration to a semantic schema, publish to the catalogue, inform provider;syncSchema - Return all the events in topic schema-changed since offset. |  |  |  |  |  |
| 8 | Vocabulary Management | listVocabularies;removeVocabulary;UploadVocabulary. | TBD |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 9 | Catalogue | GAIA-X Federated CatalogueGET /schemas - Get a full list of all vocabularies and schemas stored in the catalogue;POST /schemas - Add a vocabulary or schema to the catalogue;GET /schemas/{schemaId} - Get a specific schema/vocabulary;DELETE /schemas/{schemaId} - Delete a schema/vocabulary;POST /self-descriptions/{self_description_hash}/revoke - Revoke a self-description;GET /self-descriptions/{self_description_hash} - Get the complete self-description; | https:// code.europa. eu/simpl/ simpl-open/ development/gaia-x-edc/ simpl-fc- service/-/ blob/ develop/ openapi/ fc_openapi.y aml? ref_type=hea ds |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | POST /self-descriptions - Publish a self-description to the catalogue;POST /query - Sends a cypher query to the Neo4J database for search (used for quick and advanced search);POST /verification - Validate a self description on Semantics, VPSignature and/or VCSignature depending on the options selected in the request. |  |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 12 | Query Mapper Adapter | Query Mapper Adapter APIGET /selfDescriptions - Quick searchPOST /selfDescriptions/ advancedSearch - Advanced search | https:// code.europa. eu/simpl/ simpl-open/ development/gaia-x-edc/ poc-gaia- edc/-/blob/ develop/ openapi/ adapter_ope napi.yaml |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 13 | Tier 1 Authentication Provider | Keycloak APIsOIDC - set of APIs for managing authentication;GET Realms - API for retrieving all the Realms configured;GET Realm by Realm Name - API for retrieving a Realm using its name;GET Users - API for retrieving the user list of a Realm;GET Roles - API for retrieving the role list of a Realm;GET Roles by User ID - API for retrieving the roles assigned to a user. | https:// <www.keycloa> k.org/docs- api/latest/ rest-api/ index.html |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 14 | Tier 2 Authentication Provider | Authentication Provider APIKeypairs - API for managing KeypairsGET /keypairs - Get installed Key PairHEAD /keypairs - Keypair ExistsPOST /keypairs - Import Key PairPOST /keypairs/generate - Generate Key Pair | V1https:// code.europa. eu/simpl/ simpl-open/ development/iaa/ authenticatio n_provider/-/ blob/ develop/ openapi/ authenticatio nprovider- v1.yaml? ref_type=hea ds |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | Certificate Sign Requests - API for managing Certificate Sign RequestsPOST /csr/generate - Generates the CSR for the applicant participantAgentsGET /agent/ping - Ping a participantGET /agent/ identityAttributes - Get identity attributes with ownership | Tier 1 - V2https:// code.europa. eu/simpl/ simpl-open/ development/iaa/ authenticatio n_provider/-/ blob/ develop/ openapi/ authenticatio nprovider- tier1- v2.yaml? ref_type=hea ds |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET /agent/ identityAttributes/{credentialId} - Get identity attributes with ownershipGET /agent/echo - Get echo informationGET /agent/ ephemeralProof - Request ephemeral proof from authorityPOST /agent/credentials/ validate - Validates a counterpart credentialCredentialsDELETE /credentials - Delete the credential |  |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET /credentials - Replaces hasCredential. Returns the participant's credentials' information.POST /credentials - Upload a credential fileGET /credentials/ download - Download the participant's credentialMtlsGET /mtls/ping - Ping the participantPOST /mtls/ ephemeralProof - Store Ephemeral Proof |  |  |  |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | SessionsPOST /sessions/ credentials - Validate Tier 1 sessionGET /sessions/ identityAttributes - Retrieve identity attributes of a participantIdentity AttributesGET /identityAttributes - Search identity attributes with ownership |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  |  |  | Authentication Provider Async APIConsumed EventsNoneProduced EventscredentialUpdatedEvent: The agent's credential has been updated or removedassignedIdentityAttribute sUpdatedEvent: The identity attributes assigned to the participant have changed. | https:// code.europa. eu/simpl/ simpl-open/ development/iaa/ common/-/ blob/ develop/ simpl-api- iaa/src/ main/ resources/ asyncapi/ authenticatio nprovider/ v1/ asyncapi.ya ml? ref_type=hea ds |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 15 | User &amp; Roles | User and Roles APIRoles - API for managing RolesGET /roles - Search rolesPOST /roles - Create a new roleDELETE /roles/{roleId} - Delete a role by idGET /roles/{roleId} - Find role by IDPUT /roles/{roleId} - Update an existing roleDELETE /roles/{roleId}/ identityAttributes - Delete an identity attribute from a role | https:// code.europa. eu/simpl/ simpl-open/ development/iaa/users- roles/-/blob/ develop/ openapi/ usersroles- v1.yaml? ref_type=hea ds |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | PUT /roles/{roleId}/ identityAttributes - Assign identity attributes to a rolePOST /roles/{roleId}/ identityAttributes/ duplicate - Duplicate identity attributes to another rolePOST /roles/import - Import the provided roles into the systemUsers - API for managing UsersGET /users - Search usersPOST /users - Creates a userDELETE /users/{userId} - Delete user |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET /users/{userId} - Get user by UUIDPUT /users/{userId} - Update userGET /users/{userId}/roles - Get user rolesPUT /users/{userId}/roles - Update user rolesPOST /users/import - Import the provided users into the system |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  |  |  | Users and Roles Async API | https:// code.europa. eu/simpl/ simpl-open/ development/iaa/ common/-/ blob/ develop/ simpl-api- iaa/src/ main/ resources/ asyncapi/ usersroles/ v1/ asyncapi.ya ml? ref_type=hea ds |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 16 | Security Attributes Provider | Security Attributes Provider APIIdentity Attributes - API for managing Identity AttributesPOST /participants/{participantId}/ identityAttributes/assign - Assign Identity AttributesPOST /participants/{participantId}/ identityAttributes/ unassign - Unassign Identity AttributesDELETE /identityAttributes/{id} - Delete Identity Attribute | V1https:// code.europa. eu/simpl/ simpl-open/ development/iaa/security- attributes- provider/-/ blob/ develop/ openapi/ securityattrib utesprovider- v1.yaml? ref_type=hea ds |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET /identityAttributes/{id} - Find Identity Attribute by IDPUT /identityAttributes/{id} - Update Identity AttributePUT /identityAttributes/ assignable/{value} - Update Assignable ParameterGET /identityAttributes - Search Identity AttributesPOST /identityAttributes - Create Identity Attribute | Tier 1 - V2 |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | POST /identityAttributes/ import - Imports the provided identity attributes into the systemMtls - API for managing MtlsGET /mtls/ identityAttributes - Get Identity Attributes with OwnershipGET /mtls/ identityAttributes/{credentialId} - Get Identity Attributes by Certificate ID | https:// code.europa. eu/simpl/ simpl-open/ development/iaa/security- attributes- provider/-/ blob/ develop/ openapi/ securityattrib utesprovider- tier1- v2.yaml? ref_type=hea ds |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  |  | Tier 2 - V2 |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  |  | https:// code.europa. eu/simpl/ simpl-open/ development/iaa/security- attributes- provider/-/ blob/ develop/ openapi/ securityattrib utesprovider- tier2- v2.yaml? ref_type=hea ds |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 17 | Identity Provider | Identity Provider APICredentials - API for managing Participant's credentialsDELETE /credentials/{id} - Revoke credentialGET /credentials/{id} - Retrieve information about the credential of the given participantPATCH /credentials/{id} - Change the status of a participant credentialPUT /credentials/{id} - Create credential | V1https:// code.europa. eu/simpl/ simpl-open/ development/iaa/identity- provider/-/ blob/ develop/ openapi/ identityprovi der-v1.yaml? ref_type=hea ds |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET /credentials/{id}/ download - Download credentialPOST /credentials/{id}/ renew - Renew the specified credentialParticipants - API for managing ParticipantsGET /participants - Search for participantsPOST /participants - Create a new participantGET /participants/{participantId} - Get participant by ID | Tier 1 - V2https:// code.europa. eu/simpl/ simpl-open/ development/iaa/identity- provider/-/ blob/ develop/ openapi/ identityprovi der-tier1- v2.yaml? ref_type=hea ds |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | Certificate Sign Requests - API for managing Certificate Sign RequestsPOST /participants/{participantId}/csr - Validate and store a CSR for a participantMtls - API for managing MtlsGET /mtls/whoami - Get participant informationPATCH /mtls/publicKey - Store tier-one public keyGET /mtls/echo - Get participant with identity attributes | Tier 2 - V2https:// code.europa. eu/simpl/ simpl-open/ development/iaa/identity- provider/-/ blob/ develop/ openapi/ identityprovi der-tier2- v2.yaml? ref_type=hea ds |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET /mtls/credentials - Get participant credentialsMtls Ephemeral Proofs - API for managing Mtls Ephemeral ProofsPOST /mtls/token - Generate ephemeral proof |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | EJBCA REST Interface APIGET /ejbca/publicweb/status/ ocsp - checks the status and availability of the OCSP (Online Certificate Status Protocol) service provided by EJBCA;GET /ejbca/publicweb/webdist/ certdist - distributes certificate- related files, such as Certificate Authority (CA) certificates and Certificate Revocation Lists (CRLs). | https:// docs.keyfact or.com/ ejbca/latest/ ejbca-rest- interface |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 18 | Onboarding | Onboarding APIOnboarding Validation Rules - API for managing Onboarding Validation RulesGET / onboardingProcedureTem plates/{onboardingProcedureTe mplateId}/ validationRules - Retrieve onboarding validation rules | https:// code.europa. eu/simpl/ simpl-open/ development/iaa/ onboarding/-/blob/ develop/ openapi/ onboarding- v1.yaml? ref_type=hea ds |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | POST / onboardingProcedureTem plates/{onboardingProcedureTe mplateId}/validationRules - Create an onboarding validation rulePUT / onboardingProcedureTem plates/{onboardingProcedureTe mplateId}/validationRules - Replaces the validation rules for the given onboardingprocedure template |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | DELETE /onboardingProcedureTem plates/{onboardingProcedureTe mplateId}/validationRules/{validationRuleId} - Delete an onboarding validation ruleGET / onboardingProcedureTem plates/{onboardingProcedureTe mplateId}/validationRules/{validationRuleId} - Retrieve an onboardingvalidation rule by id |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | PUT / onboardingProcedureTem plates/{onboardingProcedureTe mplateId}/validationRules/{validationRuleId} - Update an onboarding validation ruleOnboarding Templates - API for managing Onboarding TemplatesDELETE /onboardingProcedureTem plates/{onboardingProcedureTemplateId} - Delete Onboarding Template |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET / onboardingProcedureTem plates/{onboardingProcedureTe mplateId} - Get Onboarding Template by idPUT / onboardingProcedureTem plates/{onboardingProcedureTe mplateId} - UpdateOnboarding Template |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET / onboardingProcedureTem plates/{onboardingProcedureTe mplateId}/ identityAttributes - Retrieve identity attributes for an onboardingprocedure template |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | PUT / onboardingProcedureTem plates/{onboardingProcedureTe mplateId}/ identityAttributes - Update identity attributes for an onboarding procedure templateGET / onboardingProcedureTem plates - Get Onboarding TemplatesPOST / onboardingProcedureTem plates - Create Onboarding Template |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | Mime Types - API for managing Mime TypesDELETE /mimeTypes/{mimeTypeId} - Delete MIME type by IDGET /mimeTypes/{mimeTypeId} - Get MIME type by IDPUT /mimeTypes/{mimeTypeId} - Update MIME type by IDGET /mimeTypes - Get all MIME typesPOST /mimeTypes - Create a new MIME type |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET /mimeTypes/ supported - Get all supported MIME typesOnboarding Requests Management - API for managing Onboarding Requests ManagementGET / onboardingRequests - Search Onboarding RequestsPOST / onboardingRequests - Create Onboarding Request |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | POST / onboardingRequests/{onboardingRequestId}/ submit - Submits the onboarding requestPOST / onboardingRequests/{onboardingRequestId}/ requestRevision - Notary requires a revision of the onboarding request from the applicantPOST / onboardingRequests/{onboardingRequestId}/reject - Rejects the onboarding request |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | PATCH /onboardingRequests/{onboardingRequestId}/ documents - Set Document for Onboarding RequestPOST / onboardingRequests/{onboardingRequestId}/ documents - Add Document to Onboarding RequestPOST / onboardingRequests/{onboardingRequestId}/approve - Approve the onboarding request |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET / onboardingRequests/{onboardingRequestId}/ identityAttributes - Retrieve identity attributes for an onboarding requestPUT / onboardingRequests/{onboardingRequestId}/ identityAttributes - Update identity attributes for anonboarding request |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | PATCH /onboardingRequests/{onboardingRequestId}/ expirationTimeframe - Set Expiration Timeframe for Onboarding RequestPOST / onboardingRequests/{onboardingRequestId}/ comments - Add Comment to OnboardingRequest |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | POST / onboardingRequests/{onboardingRequestId}/ evaluateFaultRules - Evaluate rules in FAULT status of the onboarding requestGET / onboardingRequests/{onboardingRequestId} - Get Onboarding RequestDELETE /onboardingRequests/{onboardingRequestId}/ documents/{documentId} - Deletes adocument by id |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | GET / onboardingRequests/{onboardingRequestId}/ documents/{documentId} - Get Document from Onboarding RequestOnboarding Statuses - API for managing Onboarding StatusesPATCH /onboardingStatus/{onboardingStatusId} - Set Onboarding Status LabelGET /onboardingStatus - Get Onboarding Status |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | Participant Types - API for managing Participant TypesGET /participantTypes - Get all participant types |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  |  |  | Onboarding Async APIConsumed EventsNoneProduced EventsonboardingRequestDelet edEvent: An onboarding request has been deleted. | https:// code.europa. eu/simpl/ simpl-open/ development/iaa/ common/-/ blob/ develop/ simpl-api- iaa/src/ main/ resources/ asyncapi/ onboarding/ v1/ asyncapi.ya ml? ref_type=hea ds |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 20 | Connector Management API | management-apiConfiguring and managing Assets (Any kind of resources);Assign Policies;Assign Contract Templates. | https:// app.swagger hub.com/ apis/eclipse- edc-bot/ management-api/0.7.0 |  |  |  |  |
| 21 | Connector Control Plane | control-apiStart Contract negotiation | https:// app.swagger hub.com/ apis/eclipse- edc-bot/ control-api/ 0.7.0 |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 22 | Connector Data Plane | public-apiData Transfer, CRUD | https:// app.swagger hub.com/ apis/eclipse- edc-bot/ public-api/ 0.7.0 |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 23 | Triggering Module | Infrastructure Provisioning OpenApiScript Controller – API for managing deployment scripts and post-configurationGET /scripts – Returns alist of deployment scriptsPOST /scripts – Uploadsa new deployment scriptPOST /scripts/trigger – Triggers a deployment script | https:// code.europa. eu/simpl/ simpl-open/ development/ infrastructur e/ infrastructur e-be/-/blob/ develop/ openapi/ infrastructur e- provisioning- api.yaml |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | POST /scripts/{deploymentScriptId}/ configFiles – Uploads a new post-configuration file associated with a specific deployment scriptGET /scripts/{deploymentScriptId} – Returns a specific deployment scriptGET /scripts/triggerList – Returns a list of deployment scripts triggered |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | DELETE /scripts/{deploymentScriptId} – Removes a specific deployment scriptStatus Controller – API to get thestatus of the endpointGET /status – Retrievesthe current API statusProvider Controller – API to get alist of Cloud ProvidersGET /providers – Returnsa list of Cloud Providers |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  | Resources Controller – API tomanage provisioned resourcesDELETE /resources/ deactivation/{requestUniqueId} – Removes a specific provisioned resource |  |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 24 | Contract Manager Orchestrator | Contract ManagerPOST /credentials/agreements/{contractAgreementId}/ definitions/{contractDefinitionId}- Issue Verifiable credentialPOST /agreements/{contractAgreementId}/ definitions/{contractDefinitionId}/ status - Confirm signing of the Contract Agreement (setup status)GET /agreements/{contractAgreementId} - Get Contract AgreementGET /agreements/file/{contractAgreementId} - Get Contract Agreement File | code.europa. eu/simpl/ simpl-open/ development/contract- billing/ contract/-/ raw/develop/ openapi/ openapi3- v1.yaml? ref_type=hea ds21 | Issue Verifiable credential ResponseContractAgreementRespo nseEventp | src/main/ java/eu/ europa/ec/ simpl/ contracts/ kafka/events· main · Simpl / Simpl-Open / Development/ Contract- Billing / contract · GitLab22 |  |  |

1. <https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events>

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 25 | Contract Manager Backend |  |  | Issue Verifiable credential RequestContractAgreementReque stEventConfirm signing of the Contract AgreementStatusUpdateRequestEve nt | src/main/ java/eu/ europa/ec/ simpl/ contracts/ kafka/events· main · Simpl / Simpl-Open / Development/ Contract- Billing / contract · GitLab23 |  |  |

1. <https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events>

Simpl-Open Application Architecture – 171

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 27 | VC Issuer | Issue Verifiable Credential. |  C urr e n tl y u n d e r i n v e s ti g a ti o n |  |  |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
|  |  |  |  |  |  |  |  |
| 28 | Contract Consumption Service | Contract Consumption APIPOST /contract/offers/search - Request an offering from a providerPOST /contract/negotiation/start- Request contract negotiation for a specific assetGET /contract/negotiation/ status/{id} - Receive the Status of contract negotiationGET /transfer/status/{id} - Get the transfer process statusPOST /transfer/start - Initiate a new transfer process | https:// code.europa. eu/simpl/ simpl-open/ development/data1/ contract- consumption-be/-/blob/ develop/ openapi/ openapi- v1.yaml |  |  | yes | yes |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 29 | Notification Service |  |  | Notification Service APINotificationMessage | https:// code.europa. eu/simpl/ simpl-open/ development/contract- billing/ notification- service/-/ blob/ develop/ docs/ asyncApi/ asyncapi.ya ml? ref_type=hea ds |  |  |

| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
| --- | --- | --- | --- | --- | --- | --- | --- |
| # | Component | Sync APIs | Async APIs | Mon itori ng Inte grati on (yes/no) | APIGuid elin es Pha se 1 Com plia ncy |  |  |
|  |  | Name | Technical definition | Name | Technical definition |  |  |
| 30 | Tier 2 Gateway | NA/ - this is an API gateway and does not implement any API. |  | Tier 2 Gateway Async APIConsumed EventscredentialUpdatedEvent: The agent's credential has been updated or removedProduced EventsNone | https:// code.europa. eu/simpl/ simpl-open/ development/iaa/ common/-/ blob/ develop/ simpl-api- iaa/src/ main/ resources/ asyncapi/ tier2gateway/v1/ asyncapi.ya ml? ref_type=hea ds |  |  |

####  9.1.1. <a name='UserInterfaces'></a>User Interfaces

The Simpl-Open UX/UI Style Guide can be found in the Simpl Contributions Code of Conduct & Guidelines.

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
| A | User &amp; Roles | ACV -Domain 1 -Onboard ing &amp; IAA2425 | IAA frontend that allows to manage participant local users, assign roles to user and assign identity attributes to roles. | See the list of the users in the agent;List the roles defined for the agent (both Participant and Governance Authority);List the local copy of identity attributes of the Data Space. |
| B | Onboar ding | ACV -Domain 1 -Onboard ing &amp; IAA2627 | IAA frontend that allows Participant and Governance Authority representatives to manage the onboarding requests of new participants in the Governance Authority agent. | Governance Authority RepresentativeManage onboarding procedure templates along with document templates;Approve or reject an onboarding request;Request new documents on an open onboarding request;Add comments to an Onboarding Request.Participant RepresentativeCreating temporary credentials for a dataspace applicant;Open a new onboarding request;Add comments to an onboarding request;Upload documents along with an onboarding request;Submit an onboarding request for review; Upload a participant public key; Download participant credentials. |

1. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

2. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

3. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

4. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
| C | Security Attribut es Provide r | ACV -Domain 1 -Onboard ing &amp; IAA2829 | IAA frontend component that allows a Governance Authority representative to manage the security attributes of a data space. | Create identity attributes for the Data Space; Assign identity attributes to a participant type (Consumer or Producer);Unassign identity attributes to a participant type. |
| D | Identity Provide r | ACV -Domain 1 -Onboard ing &amp; IAA3031 | N/A - not part of the current release. |  |
| E | Particip ant Utility | ACV -Domain 1 -Onboard ing &amp; IAA3233 | IAA frontend that allows the management of credentials Participant Agent. It allows a Participant Representative to generate Keypairs and install credentials to complete the onboarding process. | Create a Keypair;Upload a locally generated Keypair;Upload the credential provided by the Governance Authority at the end of the onboarding process. |

1. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

2. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

3. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

4. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

5. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

6. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161>

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
| F | Catalog ue Client Applica tion | ACV -Domain 2 -Publish and consum e resource s3435 | The Catalogue Client Application is the primary interface through which users interact with the Catalogue. It presents searchfields and options to users, which in case of advanced search are defined by the schema. | Quick Search:put a number of search terms into the barclick on "Search" to receive the resultsAdvanced SearchSelect the Schema to search forFill out the properties that you want to search on |

1. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

2. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
|  |  |  |  | Click on "Search" to receive the resultsData ConsumptionSearch for a valid document (see above)Click on the "More details" button to enable the "Request resource" buttonClick on the "Request resource" buttonA contract offer will appear after a short loading period |

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
|  |  |  |  | Clicking "Decline" will close the modalClicking "Accept" will start the contract negotiation and will redirect to the contract negotiation status pageThe page refreshes every 3 seconds automatically to retrieve a new status until the status is "FINALIZED". It stops auto-refresh after that. You can also manually refresh the page to refresh the status.When the status is "FINALIZED" the "Start Transfer" button will appear.Clicking "Start transfer" will open a modal and it'll display the required data destination fields depending on resource type. For data offerings, this form will pop-up:Fill out the fields one-by-one, then scroll down to the bottom of the form and click the "Start Transfer" button:You'll be redirected to the transfer process status page: |

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
|  |  |  |  | The page refreshes every 3 seconds automatically until the "DEPROVISIONED" or "TERMINATED" state is reached. The page can also be manually refreshed. |

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
| G | SDTooling | ACV -Domain 2 -Publish and consum e resource s3637 | Frontend with the forms for the provider to create Self-Descriptions. Written in Angular and NodeJS. The result is a SD in the form of a JSON-LDdocument that can be uploaded to the catalogue. | Select Schema for the SD to createFill out the generated form with all mandatory propertiesPublish the SD to the catalogue on the Governance Authority |

1. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

2. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
| H | Schem a Manag ement UI | ACV -Domain 2 -Publish and consum e resource s3839 | N/A - not part of the current release. |  |
| I | Vocabu lary Manag ement UI | ACV -Domain 2 -Publish and consum e resource s4041 | N/A - not part of the current release. |  |

1. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

2. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

3. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

4. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
| J | Infrastr ucture Deploy ment Script Manag ement UI | ACV -Domain 2 -Publish and consum e resource s4243 | User Interface for adding and removing (invalidating) the Deployment Scripts, that can provision infrastructure resources and/or deploy applications. The UI also allows the addition of Post- Configuration script associated with a Deployment Script. | List Deployment Scripts, by accessing the "Deployment Scripts" menuAdd/Upload a Deployment Script, by clicking the "+ Add Script +" button |

1. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

2. [https://confluence.simplprogramme.eu/display/SIMPL/ACV+-+Domain+2+-+Publish+and+consume+resources](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources)

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
|  |  |  |  | Deployment Script details, by clicking the "Properties" iconDownload Script, by clicking the "Download" iconInactivate a Deployment Script, by clicking the "Trash" icon |

| # | Compo nent | StaticView | Description | Functionalities |
| --- | --- | --- | --- | --- |
| # | Compo nent | StaticView | Description | Functionalities |
|  |  |  |  | Adding a Post Configuration, by clicking on "Add Config File" buttonList of Decommissioned resources, by accessing the "Contracts" menuDecommissioning a cloud resource, by clicking the "Decommission" button |

##  10. <a name='Traceabilityfromthefunctionalarchitecture'></a>Traceability from the functional architecture

The following table presents a mapping between the components from the functional architecture and the ones from the application architecture.

| Functional Component | Application Component |
| --- | --- |
| Functional Component | Application Component |
| Onboarding | Onboarding |
| IAA | Authorisation |

| Functional Component | Application Component |
| --- | --- |
| Functional Component | Application Component |
|  | Tier 1 Authentication Provider |
|  | Tier 2 Authentication Provider |
|  | Identity Provider |
|  | Security Attributes Provider |
|  | User &amp; Roles |
|  | Credential Database/Vault |
| Vocabulary Management | Vocabulary Management |
| Schema Management | Schema Management |
|  | Schema Registry |
| Service Offering Editor | SD Tooling |
|  | Signer Service |
|  | Wallet |
|  | Policy Template Datastore |
| Federated Catalogue | Catalogue |
| Search | Catalogue Client Application |
| Data Space Connector | Connector |
| Contract Management | Contract Manager Orchestrator |
|  | Contract Manager Backend |

| Functional Component | Application Component |
| --- | --- |
| Functional Component | Application Component |
|  | Contract Template Datastore |
| Data Transfer | Connector |
| Infrastructure Management | Triggering Module |
|  | Infrastructure Provisioner |
| Observability | Monitoring Module |

# Simpl-Open Data Architecture

Simpl-Open Data Architecture presents data entities and/or collections and how they are structured within the system.

Given that Simpl-Open combines existing/reusable open-source components and custom-built components, the following approach is followed:

1. For open-source components, the dedicated sub-section provides a
    link to the available data model documentation of the component.

2. For custom components, the dedicated sub-section describes the data
    model per component (as per the microservices approach) through the
    following layers:

| Layer | Description |
| --- | --- |
| Layer | Description |
| Conceptual | The conceptual data model (CDM) operates at a high level, providing an overarching perspective on the application's data needs. It defines a broad and simplified view of the data to create a shared understanding of the application by capturing the essential concepts. These essential concepts are captured in an Entity Relationship Diagram (ERD) and the accompanying entity definitions. |
| Logical | The logical data model (LDM) contains representations that fully defines relationships in data, adding the details and structure of essential entities. The LDM remains data platform agnostic because it focuses on business needs, flexibility and portability.The LDM includes the specific attributes of each entity, the relationships between entities and the cardinality of those relationships. |
| Physical | The physical data model (PDM) is a data model that represents relational data objects. It describes the technology-specific and database-specific implementation of the data model and is the last step in transforming from the logical data model to a working database. The physical data model includes all the needed physical details to build the database. |

##  11. <a name='Open-SourceComponentsDataModel'></a>Open-Source Components Data Model

| OSS | Data Model |
| --- | --- |
| OSS | Data Model |
| XFSC Signer | The self-description is wrapped into a verifiable credentials and the proof section of the VC contain the signature. The data model is defined here: <https://www.w3.org/TR/vc-data-model/#proofs-> signatures |
| XFSC catalogue | XFSC catalogue stores the data in three different ways:File storage for the JSON-LD serialisation. Definition of the file format can be found <https://json-ld.org/>. The data model itself depends on the schema definition used (defined in Additional Technical Specifications about Capabilities section).Graph-DB (Neo4J) used as index to allow semantic queries. The data model of the database also depends on the schema.Metadata stored in a relational database (PostgreSQL). Data Model is described in <https://gaia-x.gitlab.io/data-infrastructure-> federation-services/cat/architecture-document/architecture/ catalogue-architecture.html#_metadata_store |
| HashiCorp Vault | Secrets data is stored in secrets engine https:// developer.hashicorp.com/vault/docs/secrets. The data model depends on the model used currently a Key-Value (KV) Store Data Model is used. |
| Keycloak | Keycloak use a "code first" approach to data modelling. There are no data model diagrams available in their documentation, but the data model is described in their code repository: <https://github.com/> keycloak/keycloak/tree/main/model |
| EJBCA | EJBCA data model diagram is located <https://doc.primekey.com/> ejbca/ejbca-introduction/ejbca-architecture/internal-architecture |
| Crossplane | Resource Definition:<https://docs.crossplane.io/latest/concepts/composite-resource-> definitions/ |
| OpenTofu | Resource Definition: <https://opentofu.org/docs/language/resources/> |

| OSS | Data Model |
| --- | --- |
| OSS | Data Model |
| Kubernetes | Kubernetes objects: <https://kubernetes.io/docs/concepts/overview/working-with-> objects/ |
| Ansible | Ansible Data Manipulation:<https://docs.ansible.com/ansible/latest/playbook_guide/> complex_data_manipulation.html |
| ArgoCD | RBAC Modelhttps://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/ #rbac-model-structure |

##  12. <a name='CustomComponentsDataModel'></a>Custom Components Data Model

###  12.1. <a name='ConceptualDataModel'></a>Conceptual Data Model

####  12.1.1. <a name='CDM-Domain1-OnboardingIAA'></a>CDM - Domain 1 - Onboarding & IAA

Conceptual data model of components from domain 1. Please refer to Domain 1 Logical Data Model for a complete description of entities and their fields.

##### CDM - Onboarding

Handles the onboarding of a new participant in the Data Space.

![](./media/image72.png)

| Entity | Description |
| --- | --- |
| Entity | Description |
| Participant Type | A type of participant in the dataspace. It can be a consumer, an application provider, a data provider, or an infrastructure provider. |
| Onboarding Applicant | An applicant representing an organisation that seeks to join a dataspace. |

| Entity | Description |
| --- | --- |
| Entity | Description |
| Onboarding Procedure Template | A template that defines, for each participant type, the data that must be provided by an applicant (see User Roles) to complete the onboarding process. |
| Document Template | A component of an onboarding procedure template. It defines the document that must be uploaded as part of an onboarding request. |
| MIME Type | The MIME type associated with a document template. |
| Onboarding Request | An instance of an onboarding procedure template, created by an applicant. The request can change status based on actions taken by the applicant (e.g. submission) or by governance authority representatives (e.g. rejection, approval, or request for review). |
| Document | An instance of a document linked to an onboarding request, uploaded by an applicant (see User Roles). |
| Comment | A comment that can be added to an onboarding request by either an applicant or a governance authority representative (e.g.Notary). |
| Identity Attribute | A Tier 2 identity attribute used within the dataspace. |
| Validation Rule | A definition containing the parameters required to validate a document uploaded by an applicant. Validation rules can be combined into hierarchical structures. |
| Validation Rule Execution | A record of the outcome of a validation performed on a document uploaded by an applicant. |

##### CDM - Users Roles

Microservice that helps to map tier 1 roles with tier 2 security attributes.

![](./media/image73.png)

| Entity | Description |
| --- | --- |
| Entity | Description |
| Identity Attribute | A Tier 2 identity attribute used within the dataspace. It can be assigned to one or more Tier 1 roles. |
| Role | A Tier 1 role assigned to a user within the SIMPL agent. It can have one or more Tier 2 identity attributes assigned. |

##### CDM - Security Attributes Provider

Microservice that provides Ephemeral Proofs to onboarded Data Space participants. It's the core of Dynamic Attribute Provisioning.
Deployed only by the Data Space Governance Authority.

![](./media/image74.png)

| Entity | Description |
| --- | --- |
| Entity | Description |
| Participant | An onboarded Data Space participant. |
| Identity Attribute | A Tier 2 identity attribute used within the dataspace. |

##### CDM - Identity Provider

Microservice that handles the credentials for each Data Space participant. Deployed only by the Data Space Governance Authority.

![](./media/image75.png)

| Entity | Description |
| --- | --- |
| Entity | Description |
| Participant | An onboarded Data Space participant. |
| Certificate Signing Request | An CSR provided by a participant requesting onboarding. It contains the public key of the participant (see authentication provider) |
| Credential | A credential (x509 Certificate) signed by the Governance Authority and later provided to the participant (see Credential in Authentication Provider component). |
| Tier 1 Public Key | A Tier 1 public key used to sign Tier 1 JWTs within the participant agent. |

##### CDM - Authentication Provider

![](./media/image76.png)

| Entity | Description |
| --- | --- |
| Entity | Description |
| KeyPair | A KeyPair (public and private) linked to the participant's credential. |
| Credential | A credential issued by the Governance Authority to the participant. The participant uses it to communicate with other participants. |

####  12.1.2. <a name='CDM-Domain2-Publishandconsumeresources'></a>CDM - Domain 2 - Publish and consume resources

##### CDM - Contract Manager

![](./media/image77.png)

| Entity | Description |
| --- | --- |
| Entity | Description |
| Infrastructure Provider | Represents the signed agreement between a provider and a consumer. |

##### CDM - Infrastructure Provider Storage

Handles the storage and management of deployment scripts by infrastructure providers for provisioning infrastructure instances and applications.

![](./media/image78.png)

**Entity Description**

| Entity | Description |
| --- | --- |
| Entity | Description |
| Infrastructure Provider | Represents the company that offers infrastructure deployment services. |
| Deployment Script | Represents the deployment script uploaded by the provider to enable provisioning of infrastructure instances and applications. |
| Script Trigger | Represents a provisioning request for a deployment script. |
| Script Identify | Represents metadata about deployment scripts, including their hash for integrity checks. |

###  12.2. <a name='LogicalDataModel'></a>Logical Data Model

####  12.2.1. <a name='LDM-Domain1-OnboardingIAA'></a>LDM - Domain 1 - Onboarding & IAA

##### LDM - Onboarding

Handles the onboarding of a new participant in the Data Space.

![](./media/image79.jpeg)

###### Entity Descriptions and Attributes MimeType

- **Description:** Represent the allowed MIME types for onboarding
    request documents.

- ######## Attributes

  - **id:** the identifier of the MIME type.

  - **description**: A human-readable text that describes the MIME
        type (e.g. "pdf", "zip").

  - **value**: The actual MIME type value following the RFC6838
        (e.g. "application/pdf", "application/ zip").

###### ParticipantType

- **Description:** The participant type is related to an onboarding
    procedure template.

- ######## Attributes

  - **id:** The identifier of the participant type.

  - **value**: The code of the participant type.

  - **label:** A human-readable name for the participant type.

###### OnboardingProcedureTemplate

- **Description**: The template of an onboarding procedure. Along with
    the document template, it defines the information that has to be
    filled out by the applicant.

- ######## Attributes

  - **id:** The template identifier

  - **description:** A brief description of the onboarding procedure
        template (e.g. "The role of this participant in the dataspace is
        ").

  - **participant\_type\_id:** The participant type the onboarding
        procedure template refers to. References to **ParticipanType**
        entity.

  - **expiration\_timeframe**: An expiration timeframe after which
        the onboarding request is considered rejected, expressed in
        seconds.

  - **expiration\_timeframe\_timeunit**: The time unit for the
        expiration timeframe (HOUR, DAY, YEAR).

  - **creation\_timestamp**: The creation timestamp.

  - **update\_timestamp**: The update timestamp.

###### OnboardingProcedureTemplateIdentityAttribute

- **Description:** The mapping between the onboarding procedure
    template and the dataspace identity attributes.

- ######## Attributes:

  - **onboarding\_procedure\_template\_id**: the identifier of the
        onboarding procedure template. References to
        **OnboardingProcedureTemplate** entity.

  - **identity\_attribute\_code**: the code of the identity
        attribute mapped to the onboarding procedure template.

###### DocumentTemplate

- **Description:** The information related to a document that has to
    be uploaded.

- ######## Attributes:

  - **id**: The template identifier.

  - **name:** The short name of the document template.

  - **description**: A brief description of the requested document
        (e.g. "Business License", "Proof of Identity").

  - **mandatory**: Specifies if the document template has to be
        provided or is optional. Defaults to true (mandatory).

  - **mime\_type\_id**: The document mime type. References the
        **MimeType** entity.

###### OnboardingApplicant

- **Description:** The information regarding the applicant who opens
    an onboarding request.

- ######## Attributes:

  - **id:** The identifier of the applicant

  - **username:** The username of the user (same as the one in
        Keycloak).

  - **firstname:** User's first name.

  - **lastname:** User's last name.

###### OnboardingRequest

- **Description:** Onboarding request represents an instance of an onboarding request created by an applicant.

- Attributes:

  - **id**: the identifier of the onboarding request

  - **onboarding\_procedure\_template\_id**: The onboarding
        procedure template that the onboarding request refers to.
        References the **OnboardingProcedureTemplate** entity.

  - **onboarding\_status\_id**: The status of the onboarding
        request. References the Onboarding request status.

  - **expiration\_timeframe:** An expiration timeframe after which the onboarding request is considered rejected.

- **expiration\_timeframe\_timeunit**: The time unit for the
    expiration timeframe (HOUR, DAY, YEAR)

- **participant\_type\_id**: The participant type, copied from the
    related onboarding procedure template. References the
    **ParticipantType** entity.

- **participant\_id**: The participant's identifier. Populated when the onboarding request is approved and the participant is created.

- **rejection\_cause**: The text explaining why the request is
    rejected.

- **onboarding\_applicant\_id:** The identifier of the applicant
    representative that created the onboarding request. References the
    **OnboardingApplicant** entity.

- **organization**: The name of the organisation that opened this
    onboarding request through the applicant representative.

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

###### OnboardingRequestIdentityAttribute

- **Description:** The mapping between the onboarding request and the
    dataspace identity attributes.

- Attributes:

##### Document

**onboarding\_request\_id**: The identifier of the onboarding request.  References the **OnboardingRequest** entity.

**identity\_attribute\_code**: The code of the identity attribute mapped to the onboarding procedure template.

- **Description:** The document uploaded by an applicant to complete the onboarding request.

- Attributes:

  - **id:** the identifier of the document.

  - **description**: A brief description of the requested document
        (e.g. "Business License", "Proof of Identity")

  - **document\_template\_id**: The document template in the
        onboarding procedure to which this document refers. References
        the **DocumentTemplate** entity. It can be null if the document
        is requested during the onboarding of the applicant participant.

  - **onboarding\_request\_id**: The identifier of the onboarding
        request. References the

**OnboardingRequest** entity.

- **mime\_type\_id**: The document type. References the **MimeType**
    entity.

**Comment**

- **content**: The actual content of the document uploaded by the
    applicant dataspace participant during the request creation or
    editing. If null, it means that the document has not been uploaded
    yet by the applicant dataspace participant.

- **fileSize**: The size of the uploaded file.

- **filename**: The name of the uploaded file.

  - **Description:** Comments inserted by the actors involved in the
        onboarding process.

  - Attributes:

    - **id:** The identifier of the comment.

    - **onboarding\_request\_id**: The identifier of the
            onboarding request to which the comment

belongs. References the **OnboardingRequest** entity.

- **author**: The author of the comment. It's the username stored in
    Keycloak.

- **content**: The comment written by the author.

**OnboardingStatus**

- **Description:** Supporting table containing the status values
    (APPROVED, IN PROGRESS, IN REVIEW, REJECTED, EVALUATING).

- Attributes:

**EventLog**

- **id:** The id of the status.

- **value**: The actual status of an onboarding request.

- **label**: A human-readable label for the status.

  - **Description:** Register Business Events related to an
        onboarding request (Comment Inserted, Onboarding Request Status
        Change).

  - Attributes:

**id**: The identifier of the event.

**onboarding\_request\_id**: The identifier of the related onboarding request. References the

**OnboardingRequest** entity.

**initiator\_user\_id**: The identifier of the user that caused the event.

**initiator\_service**: The identifier of the component or service that caused the event (e.g. background service monitoring stale onboarding request).

**event\_type**: Type of event (e.g. COMMENT\_INSERTED, STATUS\_CHANGED).

**event\_details**: Additional JSON metadata that contains details about the event (e.g. new state).

**entity\_id**: The id of the entity related to the event (e.g. the id of the comment if the event Type is COMMENT\_INSERTED.

**creation\_timestamp**: The creation timestamp of the event.

**ValidationRule**

- **Description:** Validation rule context used to validate documents uploaded by the applicants.

- **Attributes:**

  - **id**: The identifier of the validation rule.

  - **name**: The short name of the validation rule.

  - **description**: A detailed description of the validation rule.

  - **document\_template\_id:** The identifier of the document template to which the rule applies. References the **DocumentTemplate** entity.

  - **onboarding\_procedure\_template\_id**: The onboarding procedure template where the rule has been created. References the **OnboardingProcedureTemplate** entity.

  - **valid\_since**: The date from which the rule becomes valid and must be evaluated.

  - **valid\_to**: The date until which the rule remains valid and must be evaluated.

  - **active:** Boolean parameter indicating if the rule is active.  An inactive rule is not evaluated.

  - **type:** the validation rule type (CONTENT\_CHECK, PRESENCE, COMPOSITE).

  - **auto\_approval:** Flag indicating that if the rule passes, the related onboarding request is automatically approved.

  - **required:** Flag indicating that if the rule does not pass, the related onboarding request is automatically rejected.

  - **content\_validation\_rule:** When the type is CONTENT\_CHECK, it contains the URL to an external validation service.

  - **strategy**: The evaluation strategy for a composite rule. ALL indicates that all child rules must be valid. AT\_LEAST\_ONE indicates that only one rule needs to be valid.

  - **parent\_id**: The id of the parent COMPOSITE rule, if the rule is a child rule. Reference the **ValidationRule** entity.

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

**ValidationRuleExecution**

- **Description:** The rule execution outcome of a rule evaluated against an actual document uploaded by the applicant.

- **Attributes:**

  - **id:** The identifier of the execution.

  - **validation\_rule\_id:** The identifier of the validation rule used for this execution. Reference the **ValidationRule** entity.

- **document\_id:** The ID of the document on which the validation was performed. References the **Document** entity.

- **onboarding\_request\_id:** The onboarding request this execution is related to. References the **OnboardingRequest** entity.

- **execution\_start\_date**: The start date and time of the rule execution.

- **execution\_end\_date**: The end date and time of the rule execution.

- **status**: The outcome of the validation (SUCCESS, IN PROGRESS, ERROR, FAULT).

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

**ValidationRuleExecution**

- **Description:** A validation rule remark. Register the result of the external validation service when a content check rule fails.

- Attributes:

  - **id:** The identifier of the remark.

  - **execution\_id:** The identifier of the validation rule execution to which the remark refers. References the **ValidationRuleExecution** entity.

  - **jsonb:** An unstructured field containing the remark.

##### LDM - Users Roles

Microservice that helps to map tier 1 roles with tier 2 security attributes.

![](./media/image80.png)

Entity Descriptions and Attributes IdentityAttributeRole

- **Description:** The mapping between the tier 1 role and the
    assignable tier 2 identity attributes.

- Attributes:

  - **id**: The unique ID of the attribute → role association.

  - **ida\_code:** The unique identity attribute code.

  - **role\_name**: The role name mapped to the attribute. The role
        name references a role defined inside the tier1 authentication
        provider.

  - **enabled**: Flag indicating if the association between the
        identity attribute and the role is valid.

##### LDM - Security Attributes Provider

Microservice that provides Ephemeral Proofs to onboarded Dataspace Participants. It's the core of the Dynamic Attribute Provisioning approach. Deployed only by the Data Space Governance Authority.

![](./media/image81.png)

Entity Descriptions and Attributes IdentityAttribute

- **Description:** The complete list of all the identity attributes of the Data Space.

- Attributes:

  - **id**: The unique ID of the identity attribute.

  - **code**: The identity attribute unique code. This is the actual identifier that is used to enforce authorisation across participants.

  - **name**: The human-readable identity attribute name.

  - **description**: The description of the identity attribute.

  - **assignable\_to\_roles**: Flag indicating if the identity attribute can be assigned to a role.

  - **enabled**: True if the identity attribute is enabled for this participant.

  - **is\_right**: Flag indicating if the identity attribute is considered a legal right.

  - **creation\_timestamp**: The creation timestamp.

  - **update\_timestamp**: The update timestamp.

ParticipantIdentityAttribute

- **Description:** Maps a participant with their identity attribute.

- Attributes:

  - **identity\_attribute\_id**: The identifier of the identity
        attribute. References the **IdentityAttribute** entity.

- **participant\_id:** The identifier of the participant associated
    with the entity attribute.

##### LDM - Identity Provider

Microservice that handles the credentials for each dataspace participant. Deployed only by the Data Space Governance Authority.

![](./media/image82.png)

Entity Descriptions and Attributes Participant

- **Description:** Contains the information of the dataspace
    participants.

- Attributes:

**Csr**

- **id**: The unique ID of the participant.

- **participant\_type**: The type of the participant.

- **organization**: The organisation name of the participant.

- **credential\_id**: The SHA384 code of the participant's public key.

- **expiry\_date**: The participant certificate expiry date.

  - **Description:** Contains the Certificate Signing Request sent
        by the participant during the onboarding phase.

  - Attributes:

    - **id**: The id of the participant. References the
            **Participant** entity.

    - **content**: The content of the CSR created by the
            participant representative.

TierOnePublicKey

- **Description:** Contains the tier 1 public key (Keycloak public
    key) used by the participant Keycloak to sign user tier1 JWTs.

- ######## Attributes:

  - **id**: The id of the participant. References the
        **Participant** entity.

  - **content**: The participant tier 1 public key.

##### LDM - Authentication Provider

Microservice that manages the credentials and the tier2 authentication of a participant

![](./media/image83.png)

Entity Descriptions and Attributes KeyPair

- **Description:** The keypair created or uploaded by an applicant
    representative to initiate the credential creation after the
    approval of an onboarding request.

- Attributes:

Credential

**id**: The unique ID of the participant. **private\_key**: The participant private key. **public\_key**: The participant public key.

**creation\_timestamp**: The creation timestamp of the keypair.

- **Description:** The credential that allows tier2 communication of
    the participant in the dataspace. Can be empty if the configured
    credential storage is Hashicorp Vault.

- Attributes:

  - **id**: The unique ID of the credential.

  - **content**: The credential (x509 certificate or foreseen SSI
        Verifiable Credential).

  - **participant\_id**: The identifier of the participant.

Identity Attribute

- **Description:** When used inside a participant agent, it contains a
    local copy of the identity attributes of the data space, in sync
    with the identity attributes provided by the governance authority.

- Attributes:

  - **id**: The id of the identity attribute

  - **code**: The unique code identifying the identity attribute

  - **description**: The description of the identity attribute

  - **assignable\_to\_roles**: Boolean indicating if the identity
        attribute is assignable to roles

  - **enable**: Boolean indicating if the identity attribute is
        enabled or not

  - **assigned\_to\_participant**: Boolean indicating if the
        identity attribute is currently assigned to the participant.

  - **creation\_timestamp**: The creation timestamp

  - **update\_timestamp**: The update timestamp

####  12.2.2. <a name='LDM-Domain2-Publishandconsumeresources'></a>LDM - Domain 2 - Publish and consume resources

##### LDM - Contract Manager

Contract manager handles the integration between the connector and VC Issuer component, Signer component, and Wallet component.

In the current release, the Contract Manager stores contract agreement related data in a single table for two main purposes:

1. Establish the data persistence for billing purposes (future feature)

2. Demonstrate contract negotiation status

![](./media/image84.png)

contract\_agreements

- **contract\_agreement\_id:** UUID of contract agreement issued by
    the Connector

- **contract\_definition\_id** ID of the contact definition

- **consumer\_signature\_date:** Date and time of the consumer
    signature event

- **provider\_signature\_date:** Date and time of the provider
    signature event

- **status:** Status of contract negotiations

- **contract\_negotiation\_id:** ID of the contract negotiation

- **asset\_id:** ID of the asset

- **provider\_id:** ID of the provider

- **consumer\_id:** ID of the consumer

- **contract\_offer\_id:** ID of the contract offer

##### LDM - Infrastructure Provider Storage

Handles the logical representation of the infrastructure provider's deployment scripts and their relationships, ensuring efficient storage, retrieval, and management.

![](./media/image85.png)

Entity Descriptions and Attributes Infrastructure Provider

- **Description**: Represents a post-configuration that can be applied
    to a deployment script.

- Attributes:

    id: Unique identifier for the provider. name: The company name.

- Configuration

- **Description**: Represents the companies offering infrastructure deployment services.

    - Attributes:

    - id: Unique identifier for the configuration.

    - file\_name: Configuration name.

    - configuration: Instruction containing the configuration.

    - script\_id: The deployment script that is bonded to the
            configuration.

Deployment Script

- **Description**: Stores details about deployment scripts used for infrastructure provisioning.

- Attributes:
  - id: Unique identifier for the script.
  - title: Title of the script.
  - description: A short description of the script.
  - valid: Indicates if the script is valid.
  - creation_date: Date when the script was uploaded.
  - update_date: Last modification date.
  - cloud_provider_id: Links to the Infrastructure Provider table.
  - gitea_sha: Hash of the script in the repository.
  - location: Location in the repository.
  - content: Content of the deployment script.
  - file_name: Name of the file that was uploaded.
  - script_identify_id: Links to the Script Identify table.

Script Trigger

- **Description**: Represents provisioning requests for deployment scripts.

- Attributes:

  - **id**: Unique identifier for the provisioning request.

  - **status**: Status of the provisioning process (e.g., Received,
        Sent, Running).

  - **resource\_status**: Status of the provisioned resource (e.g.,
        Provisioning, Activated).

  - **decommissioned\_date\_time**: Decommissioning timestamp.

  - **key\_user**: Credential retrieval key part 1.

  - **key\_vault**: Credential retrieval key part 2. **requester\_email**: Email address of the requester. **provisioned\_date\_time**: Provisioned timestamp. **volume\_id**: Id of the Virtual Machine's storage.
   
  - **datacenter\_id**: Id of the Datacenter where the Virtual Machine is running. **error\_message**: Error message related to the provisioning/decommissioning process. **requester\_unique\_id**: Unique identifier for the resource request.
   
  - **script\_id** : Links to the Deployment Script table.

Script Identify

- **Description**: Stores metadata for deployment scripts, such as
    hashes for integrity verification.

- Attributes:

  - **id**: Unique identifier for the metadata entry.

  - **deployment\_script\_id**: Links to the Deployment Script
        table.

  - **hash**: Hash of the deployment script.

###  12.3. <a name='PhysicalDataModel'></a>Physical Data Model

Attributes labelled with "NN" are Not Null.

####  12.3.1. <a name='PDM-Domain1-OnboardingIAA'></a>PDM - Domain 1 - Onboarding & IAA

[Contains the export of the physical data model of IAA Microservice.
Please refer to the LDM - Domain 1 - Onboarding & IAA<sup>4445</sup> for a description of entities and fields.](https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148031)

##### PDM - Onboarding

Postgres physical data model of the Onboarding service. It handles the onboarding of a new participant in the Data Space.

1. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148031>

2. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148031>

![](./media/image86.jpeg)

mime\_type

- **id**: The identifier of the MIME type.

- **value**: A human-readable text that describes the MIME type (e.g.
    "pdf", "zip").

- **name**: The actual MIME type value following the RFC6838 (e.g.
    "application/pdf", "application/zip").

participant\_type

- **id**: The identifier of the participant type.

- **value**: The code of the participant type.

- **label**: A human-readable name for the participant type.

onboarding\_procedure\_template

- **id**: The template identifier.

- **description**: A brief description of the onboarding procedure
    template (e.g. "The role of this participant in the dataspace is ").

- **participant\_type\_id**: The participant type the onboarding
    procedure template refers to. Foreign key to the participant\_type
    table.

- **expiration\_timeframe**: An expiration timeframe after which the
    onboarding request is considered rejected, expressed in seconds.

- **expiration\_timeframe\_timeunit**: The time unit for the
    expiration timeframe (HOUR, DAY, YEAR).

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

onboarding\_procedure\_template\_identity\_attribute

- **onboarding\_procedure\_template\_id**: The identifier of the
    onboarding procedure template. Foreign key to the
    onboarding\_procedure\_template table.

- **identity\_attribute\_code**: The code of the identity attribute
    mapped to the onboarding procedure template.

document\_template

- **id**: The template identifier.

- **name**: The short name of the document template.

- **description**: A brief description of the requested document (e.g.
    "Business License", "Proof of Identity").

- **mandatory**: Specifies if the document template has to be provided
    or is optional. Defaults to true.

- **mime\_type\_id**: The document MIME type. Foreign key to the
    mime\_type table.

onboarding\_applicant

- **id**: The identifier of the applicant.

- **username**: The username of the user (same as the one in
    Keycloak).

- **firstname**: User's first name.

- **lastname**: User's last name.

onboarding\_request

- **id**: The identifier of the onboarding request.

- **onboarding\_procedure\_template\_id**: The onboarding procedure
    template that the onboarding request refers to. Foreign key to the
    onboarding\_procedure\_template table.

- **onboarding\_status\_id**: The status of the onboarding request.
    Foreign key to the onboarding request status.

- **expiration\_timeframe**: An expiration timeframe after which the
    onboarding request is considered rejected.

- **expiration\_timeframe\_timeunit**: The time unit for the
    expiration timeframe (HOUR, DAY, YEAR).

- **participant\_type\_id**: The participant type, copied from the
    related onboarding procedure template. Foreign key to the
    participant\_type entity.

- **participant\_id**: The participant's identifier. Populated when
    the onboarding request is approved and the participant is created.

- **rejection\_cause**: The text explaining why the request is
    rejected.

- **onboarding\_applicant\_id**: The identifier of the applicant
    representative that created the onboarding request. Foreign key to
    the onboarding\_applicant entity.

- **organization**: The name of the organisation that opened this
    onboarding request through the applicant representative.

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

onboarding\_request\_identity\_attribute

- **onboarding\_request\_id**: The identifier of the onboarding
    request. Foreign key with the onboarding\_request table.

- **identity\_attribute\_code**: The code of the identity attribute
    mapped to the onboarding procedure template.

document

- **id**: The identifier of the document.

- **description**: A brief description of the requested document (e.g.
    "Business License", "Proof of Identity").

- **document\_template\_id**: The document template in the onboarding
    procedure to which this document refers. Foreign key to the
    document\_template table. Can be null if the document is requested
    during onboarding of the applicant participant.

- **onboarding\_request\_id**: The identifier of the onboarding
    request. Foreign key to the onboarding\_request entity.

- **mime\_type\_id**: The document type. Foreign key to the mime\_type
    table.

- **content**: The actual content of the document uploaded by the
    applicant dataspace participant during the request creation or
    editing. Null if not uploaded yet.

- **fileSize**: The size of the uploaded file.

- **filename**: The name of the uploaded file.

comment

- **id**: The identifier of the comment.

- **onboarding\_request\_id**: The identifier of the onboarding
    request to which the comment belongs. Foreign key to the
    onboarding\_request table.

- **author**: The author of the comment. It’s the username stored in
    Keycloak.

- **content**: The comment written by the author.

onboarding\_status

- **id**: The id of the status.

- **value**: The actual status of an onboarding request.

- **label**: A human-readable label for the status.

event\_log

- **id**: The identifier of the event.

- **onboarding\_request\_id**: The identifier of the related
    onboarding request. Foreign key to the onboarding\_request table.

- **initiator\_user\_id**: The identifier of the user that caused the
    event.

- **initiator\_service**: The identifier of the component or service
    that caused the event (e.g. background service monitoring stale
    requests).

- **event\_type**: Type of event (e.g. COMMENT\_INSERTED,
    STATUS\_CHANGED).

- **event\_details**: Additional JSON metadata that contains details
    about the event (e.g. new state).

- **entity\_id**: The id of the entity related to the event (e.g. the
    id of the comment if event\_type is COMMENT\_INSERTED).

- **creation\_timestamp**: The creation timestamp of the event.

validation\_rule

- **id**: The identifier of the validation rule.

- **name**: The short name of the validation rule.

- **description**: A detailed description of the validation rule.

- **document\_template\_id**: The identifier of the document template
    to which the rule applies. Foreign key to the document\_template
    table.

- **onboarding\_procedure\_template\_id**: The onboarding procedure
    template where the rule has been created. Foreign key to the
    onboarding\_procedure\_template table.

- **valid\_since**: The date from which the rule becomes valid and
    must be evaluated.

- **valid\_to**: The date until which the rule remains valid and must
    be evaluated.

- **active**: Boolean parameter indicating if the rule is active. An
    inactive rule is not evaluated.

- **type**: The validation rule type (CONTENT\_CHECK, PRESENCE,
    COMPOSITE).

- **auto\_approval**: Flag indicating that if the rule passes, the
    related onboarding request is automatically approved.

- **required**: Flag indicating that if the rule does not pass, the
    related onboarding request is automatically rejected.

- **content\_validation\_rule**: When the type is CONTENT\_CHECK,
    contains the URL to an external validation service.

- **strategy**: The evaluation strategy for a composite rule. ALL
    means all child rules must be valid; AT\_LEAST\_ONE means only one
    rule must be valid.

- **parent\_id**: The id of the parent COMPOSITE rule if the rule is a
    child rule. Foreign key to the validation\_rule table.

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

validation\_rule\_execution

- **id**: The identifier of the execution.

- **validation\_rule\_id**: The identifier of the validation rule used
    for this execution. Foreign key to the validation\_rule table.

- **document\_id**: The ID of the document on which the validation was
    performed. Foreign key to the document table.

- **onboarding\_request\_id**: The onboarding request this execution
    is related to. Foreign key to the onboarding\_request table.

- **execution\_start\_date**: The start date and time of the rule
    execution.

- **execution\_end\_date**: The end date and time of the rule
    execution.

- **status**: The outcome of the validation (SUCCESS, IN PROGRESS,
    ERROR, FAULT).

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

validation\_rule\_execution\_remark

- **id**: The identifier of the remark.

- **execution\_id**: The identifier of the validation rule execution
    to which the remark refers. Foreign key to the
    validation\_rule\_execution table.

- **jsonb**: An unstructured field containing the remark in JSONB
    format.

##### PDM - Users Roles

Postgres physical data model of the User Roles Microservice. It helps to map tier 1 roles with tier 2 security attributes.

![](./media/image87.png)

identity\_attribute\_roles

- **id**: The unique ID of the attribute to role association.

- **ida\_code**: The unique identity attribute code.

- **role\_name**: The role name mapped to the attribute. The role name
    references a role defined inside the tier1 authentication provider.

- **enabled**: Flag indicating if the association between the identity
    attribute and the role is valid.

##### PDM - Security Attributes Provider

Postgres physical data model for the Security Attributes Microservice.
It contains the association between participants and identity attributes. Being the core of the Dynamic Attribute Provisioning approach, it is queried by the identity provider to build the Ephemeral Proofs to onboarded Dataspace Participants.

Deployed only by the Data Space Governance Authority.

![](./media/image88.jpeg)

identity\_attribute

- **id**: The unique ID of the identity attribute.

- **code**: The unique identity attribute code.

- **name**: The human-readable identity attribute name.

- **description**: Flag indicating if the association between the
    identity attribute and the role is valid.

- **assignable\_to\_role**: Flag indicating if the identity attribute
    can be assigned to a role.

- **enabled**: Flag indicating if the identity attribute is enabled
    for the dataspace.

- **is\_right**: Flag indicating if the identity attribute is
    considered a legal right (currently not used).

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

participant\_identity\_attribute

- **participant\_id**: The ID of the participant (owned by the
    identity provider component).

- **identity\_attribute\_id**: The ID of the participant associated
    with the entity attribute. Foreign key to identity\_attribute table.

##### PDM - Identity Provider

Postgres physical data model for the Identity Provider Microservice.
It contains the participant information, the participant's Certificate Signing Request(CSR) and the participant's tier1 public key. Deployed only by the Data Space Governance Authority.

![](./media/image89.jpeg)

participant

**id**: The unique ID of the participant.

**participant\_type**: A textual representation of the participant type.

**organization**: The organization name of the participant.

**credential\_id**: The credential ID of the participant. Corresponds to the sha384 of the participant's public key.

**expiry\_date**: The expiration date of the participant's credential.

**creation\_timestamp**: The creation timestamp.

csr

**id**: The unique ID of the participant. Foreign key to participant.

- **content**: The Certificate Signing Request content. Links to the
    public and private key of each participant (see authentication
    provider).

tier\_one\_public\_key

- **id**: The unique ID of the participant. Foreign key to
    participant.

- **csr**: The tier1 public key of the participant.

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

##### PDM - Authentication Provider

Postgres physical data model for the authentication provider microservice. It contains the keypair and the credentials that the participant uses to communicate with other participants. It also contains a local copy of the dataspace identity attributes.

![](./media/image90.png)

credential

**id**: The unique ID of the credential.

**content**: The certificate issued by the Governance Authority.

**participant\_id**: The ID of the participant.

keypair

**id**: The unique ID of the keypair.

**public\_key**: The public key of the participant.

**private\_key**: The private key of the participant.

**creation\_timestamp**: The creation timestamp of the keypair.

identity\_attribute

- **id**: The unique ID of the identity attribute.

- **code**: The unique identity attribute code.

- **name**: The human-readable identity attribute name.

- **description**: Flag indicating if the association between the
    identity attribute and the role is valid.

- **assignable\_to\_role**: Flag indicating if the identity attribute
    can be assigned to a role.

- **enabled**: Flag indicating if the identity attribute is enabled
    for the dataspace.

- **assigned\_to\_participant**: Flag indicating if the identity
    attribute is assigned to the current participant.

- **creation\_timestamp**: The creation timestamp.

- **update\_timestamp**: The update timestamp.

####  12.3.2. <a name='PDM-Domain2-Publishandconsumeresources'></a>PDM - Domain 2 - Publish and consume resources

##### PDM - Contract Manager

![](./media/image91.png)

| DBML |  |
| --- | --- |
| DBML |  |
| 12345678910 | Table contract_agreements { contract_agreement_id UUID [primary key]contract_definition_id uuid consumer_signature_date timestamptz provider_signature_date timestamptz status textcontract_negotiation_id text asset_id textprovider_id textconsumer_id text |

##### PDM - Infrastructure Provider Storage

![](./media/image92.jpeg)

```sql
**Table** script\_trigger { id **BIGINT** \[pk, increment\] decommissioned\_date\_time **TIMESTAMP** provisioned\_date\_time **TIMESTAMP** key\_user **VARCHAR**(255) key\_vault **VARCHAR**(255) requester\_email **VARCHAR**(255) requester\_unique\_id **VARCHAR**(255) resource\_status **VARCHAR**(255) status **VARCHAR**(255) script\_id **BIGINT** \[ref: &gt; deployment\_script.id\] volume\_id **VARCHAR**(255) datacenter\_id **VARCHAR**(255) error\_message TEXT }

**Table** script\_identify { id **BIGINT** \[pk\] deployment\_script\_id **VARCHAR**(50) \[**unique**\] hash **VARCHAR**(255) }

**Table** config\_file { id **BIGINT** \[pk, increment\] file\_name **VARCHAR**(255) file TEXT script\_id **BIGINT** \[ref: &gt; deployment\_script.id\] }
```

# Simpl-Open Technology Architecture

Simpl-Open Technology Architecture develops the target technology architecture that enables the application architecture to be delivered through technology components and technology services. Each application component is mapped to a technology implementing the capabilities.

It identifies technology components through the following views:

| View | Description |
| --- | --- |
| View | Description |
| Technology Components Static View | Provide, per business domain, an enriched view of the Application Components Static View by adding technology components that support the implementation of the application components. |
| Technology Components Dynamic View | Provide a dynamic view (sequence diagrams) per business process (or sub-process) on how technology components are used to satisfy different workflows. |
| Technology Deployment View | Provides an aggregated view of how the different technology components (cross BPs and domains) are deployed for all Simpl-Open agent types (Governance Authority, Data Provider, Infrastructure Provider, Application Provider, Consumer). |

Next to these architecture views, the following are provided:

- A table of OSS Technology - with reasons for selecting them and
    links to existing documentation such as data models and installation
    guides;

- Detailed technical specification that are particularly relevant for
    contributing to Simpl-Open and/or implementing it in a data space.

##  13. <a name='TechnologyComponentsViews'></a>Technology Components Views

Technology components views are presented per functional domain in following sub-sections. For each functional domain, are presented:

1. a static view of the entire domain which enriches the application
    components view with the technologies that are implementing the
    components;

2. a set of dynamic views (sequence diagrams) that present how a subset
    of the technology components are used to satisfy different (parts
    of) business processes.

###  13.1. <a name='TCV-Domain1-OnboardingIAA'></a>TCV - Domain 1 - Onboarding & IAA

This perspective illustrates the correlation between the architectural elements and the technologies, components, and interfaces intended for use in implementing the application components.

![](./media/image93.jpeg)

Onboarding

- The **Onboarding Manager** component is implemented as a Java
    backend application.

- The **Onboarding UI** component is implemented as an Angular
    frontend application.

- The **Onboarding Database** component is implemented in PostgreSQL.

Identity Provider

- The **Credential Management** service is implemented as a Java
    backend application.

- The **Credential Verification** service is implemented as a Java
    backend application.

- The **Identity Provider UI** component is implemented as an Angular
    frontend application.

- The **Credential Factory** component is implemented with Enterprise
    JavaBeans Certificate Authority (EJBCA).

- The **Identity Database** is implemented in PostgreSQL.

Security Attributes Provider

- The **Attributes Management** component is implemented as a Java
    backend application.

- The **Security Attributes Provider UI** component is implemented as
    an Angular frontend application.

- The **Attributes Database** is implemented in PostgreSQL.

User & Roles

- The **User & Roles Management** component is implemented as a Java
    backend application.

- The **User & Roles UI** component is implemented as an Angular
    frontend application.

- The **User & Roles Database** is implemented in PostgreSQL.

Tier 1 Authentication Provider

- The **Users Management** component, providing the Agent Users
    Management and Local IDP Federation services, is implemented with
    Keycloak.

- The **Tier 1 Authentication Provider UI** component is implemented
    as an Angular frontend application.

- The **User Database** is implemented in PostgreSQL.

Tier 2 Authentication Provider

- The **Credential Management** component is implemented as a Java
    backend application.

- The **Tier 2 Authentication Provider UI** component is implemented
    as an Angular frontend application.

Credentials Database/Vault

- The **Credentials Database/Vault** is implemented with Postgres and
    Hashicorp. An application configuration allows selecting which one
    to use.

Authorisation

- The **Authorisation Tier 1 RBAC** component is implemented with
    Spring Cloud Gateway.

- The **Authorisation Tier 2 ABAC** component is implemented with
    Spring Cloud Gateway.

Document Validation

- The **Document Validation Service** is provided by the governance
    authority and can be implemented in any language. The implemented
    API must be exposed through a well-established OpenAPI contract
    (Document Validation API).

####  13.1.1. <a name='TCVDynamic-BP03A-OnboardingofanewdataspaceParticipant-Providersdata-application-infrastructureConsumers'></a>TCV Dynamic - BP 03A - Onboarding of a new data space Participant - Providers (data - application - infrastructure) & Consumers

This perspective illustrates the interactions and the flows between all the technological components.

##### Applicant Onboarding Request Submission

![](./media/image94.png)

```mermaid
sequenceDiagram
actor applicant as Applicant
participant obui as Onboarding UI
participant t1 as Tier 1 Gateway
participant ob as Onboarding
participant sap as Security Attributes Provider
participant uar as Users & Roles
participant idp as Identity Provider
participant kc as Keycloak
applicant ->> obui: create onboarding request
activate obui
obui ->> t1: create onboarding request
t1 ->> ob: request
ob ->> sap: fetch identity attributes
sap -->> ob: identity attributes
ob ->> ob: save onboarding request
ob ->> uar: create user
uar -> kc: create user with credentials
kc -->> uar: user details
uar -->> ob: user details
ob -->> t1: onboarding request
t1 --> obui: request
obui -->> applicant: ok
deactivate obui
applicant ->> obui: login
activate obui
obui ->> kc: login using temporary credentials
kc -->> obui: login status
obui -->> applicant: ok
deactivate obui
applicant ->> obui: submit
activate obui
obui ->> t1: Submit Onboarding Request
t1 ->> ob: Request
ob -->> t1: Ok, submitted
t1 --> obui: submitted
obui -->> applicant: ok
deactivate obui
box Governance Authority
participant obui
participant t1
participant ob
participant sap
participant uar
participant idp
participant kc
end
```

##### Governance Authority Onboarding Review

![](./media/image95.png)

```mermaid
sequenceDiagram
actor gar as GA Representative
participant obui as Onboarding UI
participant t1 as Tier 1 Gateway
participant ob as Onboarding
participant sap as Security Attributes Provider
participant uar as Users & Roles
participant idp as Identity Provider
participant kc as Keycloak
gar ->> obui: login
activate obui
obui ->> kc: login using temporary credentials
kc -->> t1: login status
t1 --> obui: status
obui -->> gar: ok
deactivate obui
gar ->> obui: Approve/Reject
activate obui
alt Reject
obui ->> t1: reject
t1 ->> ob: reject
ob -->> t1: Ok, rejection completed
t1 --> obui: completed
end
alt Request revision
obui ->> t1: request revision
t1 ->> ob: revision
ob -->> t1: Ok, revision requested
t1 --> obui: requested
end
alt Approve
obui ->> t1: Approve
t1 ->> ob: Approve
ob ->> idp: create participant
idp -->> ob: participantId
ob ->> sap: assign identity attributes
sap -->> ob: attribute assigned
ob -->> t1: Ok, approved
t1 --> obui: approved
end
obui -->> gar: review completed
deactivate obui
box Governance Authority
participant obui
participant t1
participant ob
participant sap
participant uar
participant idp
participant kc
end
```

##### Applicant installs credentials

![](./media/image96.png)

```mermaid
sequenceDiagram
participant kcp as Keycloak
participant uarp as Users & Roles
participant hc as Hashicorp Vault
participant authp as Authentication Provider
participant t1p as Tier 1 Gateway
participant pui as Participant Utility UI
actor applicant as Applicant
participant obui as Onboarding UI
participant t1 as Tier 1 Gateway
participant t2 as Tier 2 Gateway
participant sap as Security Attributes Provider
participant uar as Users & Roles
participant idp as Identity Provider
participant kc as Keycloak
participant EJBCA as EJBCA
applicant ->> pui: login
activate pui
pui ->> kcp: login using temporary credentials
kcp -->> pui: login status
pui -->> applicant: ok
deactivate pui
applicant ->> pui: generate keypair
activate pui
pui ->> t1p: generate keypair
t1p ->> authp: generate keypair
authp ->> authp: generate keypair
authp ->> hc: store private key
hc ->> authp: ok
authp -->> t1p: ack keypair generated
t1p -->> pui: ack keypair generated
pui -->> applicant: ack keypair generated
deactivate pui
applicant ->> pui: generate CSR
activate pui
pui ->> t1p: generate CSR
t1p ->> authp: generate CSR
authp ->> authp: generate CSR
authp -->> t1p: CSR
t1p -->> pui: CSR
pui -->> applicant: CSR
deactivate pui
applicant ->> obui: login
activate obui
obui ->> kc: login using temporary credentials
kc -->> obui: login status
obui -->> applicant: ok
deactivate obui
applicant ->> obui: upload CSR
activate obui
obui ->> t1: upload CSR
t1 ->> idp: CSR
idp ->> EJBCA: generateCredential
EJBCA -->> idp: credential
idp -->> t1: credential
t1 --> obui: credential
obui --> applicant: credential
deactivate obui
applicant ->> pui: upload credential
activate pui
pui ->> t1p: upload credential
t1p ->> authp: upload credential
authp ->> hc: store credential
hc -->> authp: ok, credential stored
authp -->> t1p: ok, credential stored
t1p -->> pui: ok, credential stored
pui -->> applicant: ok, credential stored
deactivate pui
authp -->> uarp: credential installed (EVENT)
activate uarp
uarp -> kcp: get Tier 1 public key
kcp -->> uarp: Tier 1 public key
uarp ->> t2: upload Tier 1 public key
t2 ->> idp: upload Tier 1 public key
idp --> t2: ok, public key stored
t2 --> uarp: ok, public key stored
deactivate uarp
box Governance Authority
participant obui
participant t1
participant t2
participant sap
participant uar
participant idp
participant kc
participant EJBCA
end
box Participant
participant t1p
participant pui
participant hc
participant authp
participant uarp
participant kcp
end
```

####  13.1.2. <a name='TCVDynamic-BP03B-Onboardingofanewdataspace-ParticipantEnd-User'></a>TCV Dynamic - BP 03B - Onboarding of a new data space - Participant End- User

This perspective illustrates the interactions and the flows between all the technological components.

![](./media/image97.png)

![](./media/image98.png)

```mermaid
sequenceDiagram
actor u as User
participant t1 as Tier 1 Authorization provider<br><br>(Keycloak)
participant idp as Organization IdP
u ->> t1: login
activate t1
t1 -->> u: login status
deactivate t1
u ->> t1: configure IdP connection
activate t1
t1 ->> idp: IdP federation
idp -->> t1: federation set up completed
t1 -->> u: ok, federation completed
deactivate t1
alt Assign user to role
u ->> t1: fetch users list
t1 ->> idp: fetch user (if not synced)
idp -->> t1: user list
t1 -->> u: user list
u ->> u: select user
u ->> t1: assign role to user
t1 --> u: ok, role assigned
end
alt Assign role to user
u ->> t1: fetch roles list
t1 -->> u: role list
u ->> u: select role
u ->> t1: assign user to role
t1 --> u: ok, role assigned
end
```

###  13.2. <a name='TCV-Domain2-Publishandconsumeresources'></a>TCV - Domain 2 - Publish and consume resources

This perspective illustrates the correlation between the architectural elements and the technologies, components, and interfaces intended for use in implementing the application components.

![](./media/image99.jpeg)

Triggering Module

- The **Script Storage Management Module** component is implemented as
    a Java backend application.

- The **Script Execution Module** component is implemented as a Java
    backend application.

- The **Access Management Module** component is implemented as a Java
    backend application.

- The **Triggering Module UI** component is implemented as an Angular
    frontend application.

- The **API** interface is implemented as a Kafka consumer Json/Kafka.

Message Broker

- The **Message Broker** component is implemented as a Kafka.

Infrastructure Provisioner

- The **Infrastructure Provisioner** component is implemented in
    ArgoCD.

- The **Infrastructure Provisioner** component is implemented in
    Crossplane.

- The **API** interface is implemented as a Kafka consumer Json/Kafka.

Infrastructure Provider Storage

- The **Database** is implemented in PostgreSQL.

- The **Repository** is implemented in Git-based.

Contract Manager Backend

- The **Contract Manager Backend** component is implemented as a Java
    backend application.

- The **API** interface is implemented as a Kafka consumer Json/Kafka.

Contract Manager Orchestrator

- The **Contract Manager Orchestrator** component is implemented as a
    Java backend application.

- The **API** interface is implemented as a Kafka consumer Json/Kafka.

Connector

- The **Connector** component is implemented as an Eclipse Dataspace
    Connector.

- The **Control plane** component is implemented as a Java backend
    application.

- The **Data plane** component is implemented as a Java backend
    application.

- The **Infrastructure orchestrator** is implemented as a Java backend
    application.

- The **Policy engine** component is implemented as a Java backend
    application.

Catalogue Client Application

- The **Catalogue Client Application** component is implemented as a
    Java backend application.

- The **Catalogue Client Application UI** component is implemented as
    an Angular frontend application.

Catalogue Schema Backend

- The **Catalogue Schema Backend** component is implemented as a Java
    backend application.

Contract Negotiation Adapter

- The **Contract Negotiation Adapter** component is implemented as a
    Java backend application.

SD Tooling

- The **SD Manager** component is implemented as a Java backend
    application.

- The **Validation BE** component is implemented as a Java backend
    application.

- The **SD Creation Tool** component is implemented with XFSC
    Organisation Credential Manager.

- The **SD Tooling UI** component is implemented as an Angular
    frontend application.

Signer Service

- The **Signer service** component is implemented with XFSC Organisation Credential Manager.

Wallet

- The **Wallet** component is implemented with XFSC Organisation Credential Manager.

Policy Template Datastore

- The **Policy template datastore** component is implemented with XFSC Organisation Credential Manager.

Query Mapper Adapter

- The **Query mapper adapter** component is implemented with Spring
    Cloud Gateway.

Schema Registry

- The **Schema registry** component is implemented as a File System.

Policy Template Datastore

- The **Policy Template Datastore** component is implemented as a File
    System.

Contract Template Datastore

- The **Contract Template Datastore** component is implemented as a
    File System.

Vocabulary Management

- The **Vocabulary management** component is implemented as a File
    System.

- The **Vocabulary management UI** component is implemented as an
    Angular frontend application.

Catalogue

- The **Search Engine** component is implemented with XFSC .

- The **Catalogue Database** component is implemented in PostgreSQL with Neo4J.

- The **Vocabulary Datastore** component is implemented as a File system.

- The **Management Service** is implemented with XFSC.

- The **Sematic Validation** service is implemented with RDFLib pySHACL.

- The **Quality rule validation** service is implemented with RDFLib pySHACL.

- The **Syntax Validation** service is implemented with RDFLib pySHACL.

####  13.2.1. <a name='TCVDynamic-BP05B-Providermanagesresourcedescriptions'></a>TCV Dynamic - BP 05B - Provider manages resource descriptions

This perspective illustrates the interactions and the flows between all the technological components.

![](./media/image100.png)

####  13.2.2. <a name='TCVDynamic-BP06-Consumersearchesresourcesindataspacecatalogues'></a>TCV Dynamic - BP 06 - Consumer searches resources in data space catalogues

This perspective illustrates the interactions and the flows between all the technologies.

![](./media/image101.png)

The search stack is split into a consumer/provider part and a centralised one.

The first one includes a client that offers a UI to the end user. The frontend application, for the advanced search, checks the parameters of the search with a local instance of the schema cache system previously synced with the instance present on the Governance Authority side. This allows us to perform a check on the parameters inserted in the Advanced search UI and send to the Query Mapper Adapter queries that are consistent with the schemas of the resources present in the Data Space. Furthermore, on both sides is present an instance of the Spring Cloud API Gateway which takes care of securing the connection towards the other agent.

In the Governance Authority instance, apart from the already mentioned components, there is the Query Mapper & Filter Adapter which is in charge of translating the incoming query to the required query language and applying the filtering based on access policies. Then this last component redirects the resulting query to the API of the catalogue. The XFSC catalogue includes an internal search engine that will be used to perform the query on the Self-description present underneath Neo4J DB. The catalogue has behind also a Postgres DB for managing metadata and ensuring efficient file identification and data consistency.

####  13.2.3. <a name='TCVDynamic-BP07-ConsumerandProviderestablishausagecontractforselectedcatalogueitems'></a>TCV Dynamic - BP 07 - Consumer and Provider establish a usage contract for selected catalogue items

This perspective illustrates the interactions and the flows between all the technological components.

![](./media/image102.png)

####  13.2.4. <a name='TCVDynamic-BP08-ConsumerconsumesaninfrastructureresourcefromaProvider'></a>TCV Dynamic - BP 08 - Consumer consumes an infrastructure resource from a Provider

This perspective illustrates the interactions and the flows between all the technological components.

![](./media/image103.png)

####  13.2.5. <a name='TCVDynamic-BP09A-ConsumerconsumesadataresourcefromaProvider'></a>TCV Dynamic - BP 09A - Consumer consumes a data resource from a Provider

This perspective illustrates the interactions and the flows between all the technologies.

![](./media/image104.png)

![](./media/image105.png)

The data consumption BP9A is mainly addressed by the EDC connector Java backend.

The EDC connector is in charge of various steps of the Dataspace protocol. In particular, the core of the backend is the control plane that is in charge of the contract negotiation and the selection of the correct data plane depending on the type of resource requested while the actual data transfer is performed by the selected EDC connecter Java extension which will connect to the real data source.

In the consumption process policies should be checked and this action is performed by the Policy Module present in the EDC connector Java backend.

####  13.2.6. <a name='TCVDynamic-BP09B-Consumerreceivesadataprocessingserviceonadataresourceviaanapplication'></a>TCV Dynamic - BP 09B - Consumer receives a data processing service on a data resource via an application

This perspective illustrates the interactions and the flows between all the technologies.

![](./media/image106.png)

![](./media/image107.png)

The data consumption BP which encompasses also the infrastructure provider is addressed by the infrastructure-related components (see BP8 for the details about this part).

The request from the user is directed to the Data provider EDC connector Java backend which forwards the request to the custom EDC extension connector that is capable of interacting with infrastructure Provider APIs.

###  13.3. <a name='TCV-Domain3-ManagementOperationofDataSpace'></a>TCV - Domain 3 - Management/Operation of Data Space

This section describes the architecture for Monitoring and Logging, within a single node (Simpl-Open agent) and does not (yet) consider inter-nodes setup.

This perspective illustrates the correlation between the architectural elements and the technologies, components, and interfaces intended for use in implementing the application components.

![](./media/image108.jpeg)

The monitoring service is based primarily on the Elastic stack.

Filebeat and Metricbeat are used to collect respectively technical logs and infrastructure metrics.

As Simpl-Open application services are deployed as containers in Kubernetes, both technical logs and infrastructure metrics are collected via the kube-api.

Technical logs are then forwarded to Logstash for processing and potential transformation. Business logs are directly sent by the application services to Logstash.

Metricbeat, Heartbeat and Logstash forward respectively infrastructure metrics and logs (technical and business) to Elasticsearch which acts as a central logs repository.

Kibana is used as a user interface to provide reporting, log visualisation, monitoring space and alerting capabilities. Kibana also queries the health endpoints of the services, exposed as REST/JSON APIs, to display their health in a dashboard.

A custom reporting application exposes a REST/JSON API to query logs for other purposes such as monitoring federation (i.e. forwarding some logs to the Governance Authority) or billing.

Health check component query and collects health data from components across Simpl-Open agent and store it for further health visualizations.

Tracing captures detailed information about requests flow across Simpl-Open components to help to discover potential bottlenecks.

##  14. <a name='TechnologyDeploymentView'></a>Technology Deployment View

The following Technology Deployment View describes how the different technology components are deployed for all Simpl-Open agent types (Governance Authority, Data Provider, Infrastructure Provider, Application Provider, Consumer):

![](./media/image109.jpeg)

Simpl-Open is designed to be a container-native application and is provided with all the required deployment artefacts to be deployed on a pre-existing **Kubernetes Cluster**.

Each agent is deployed inside its own **Kubernetes Namespace**. Three types of workloads are used:

1. **Deployment** - used for managing a stateless application workload,
    where any Pod in the Deployment is interchangeable and can be
    replaced if needed.

2. **StatefulSet** - used to run one or more related Pods that do track
    state somehow (for example, if the workload records data
    persistently). StatefulSet can match Pods with PersistentVolumes.

3. **DaemonSet** - used for Pods that provide facilities that are local
    to nodes. Every time a node is added to the cluster, and it matches
    the specification in a DaemonSet, the control plane schedules a Pod
    for that DaemonSet onto the new node. Each pod in a DaemonSet
    performs a job similar to a system daemon on a classic Unix / POSIX
    server.

**Kubernetes Services** are used to expose certain components, running as one or more pods, behind a single outward-facing endpoint, even when the workload is split across multiple nodes.

##  15. <a name='TechnologyOpen-SourceProducts'></a>Technology Open-Source Products

The present section is divided into 2 parts:

Roadmap of 3 Years with draft consideration about Open-Source Software product selection; Open-Source Product Decision, as architecture is further analysed, and components / interface are confirmed.

The Roadmap OSS selection is assumed to be valid until the respective capabilities are confirmed or amended by the Decisions that will happen in Agile fashion quarter by quarter.

###  15.1. <a name='Simpl-OpenTechnologyRoadmap'></a>Simpl-Open Technology Roadmap

The following illustration presents the Draft 3 Years Roadmap of the Open-Source Software product selection to implement the functional capabilities required by Simpl-Open.

Also below is presented the table with the rationale for selection, available today.

As a general process, quarter by quarter, release by release, the Architecture team will further analyse capability by capability and confirm or amend selection based on detailed requirement and detailed architecture, including interaction with other technologies/components.

![](./media/image110.png)

The draft table below provide a first rationale of selection identified as preliminary stages.

| Tools | Description | Rationale |
| --- | --- | --- |
| Eviden Open-Source | Partitum is a Proven solution component of the Eviden Clearing house as a service. This solution is currently running at Athumi (Belgium – Flanders). A Data Space intermediate, that is responsible for securely exchanging data between the different actors in a Data Space community and monetisation.The product provides the necessary tools to remove financial burden for the actors by:Onboard the different actors in your eco-system and taking care of the contractual and financial agreements necessary to exchange data;Clearing of transactions based upon contractual agreements between the actors and their risk profile;Settlement of executedtransactions between different actors;Automatically invoicing throughbilling or self-billing. | No integrated toolset available in the market matching client requirements. |
| DAPS | Issue dynamic identity attributes based on scoped request. | It fits the second authentication mechanism described in Annex III of the “Architecture Vision Document” where identity attributes are dynamically by the Identity Attributes along with an ephemeral proof. |
| EJBCA | Public key infrastructure certificate authority software.<https://www.ejbca.org/> | It is needed in all the envisioned authentication mechanisms between Participants as they require the issuance of a x.509 certificate. |
| Keycloak | Identity and Access Management software.<https://www.keycloak.org/> | This component will manage the authentication and authorisation of the End Users. It can be easily federated with existing Participants’ identity providers and extended to implement several types of authentication mechanisms (2FA, Digital Wallet, etc.). |
| ELK Stack | <https://www.elastic.co/elastic-stack/> | As suggested by Tenders Specifications and based on Market Standard. |
| Prometheus | <https://prometheus.io/> | As suggested by Tenders Specifications and based on Market Standard. |
| Grafana | <https://grafana.com/> | As suggested by Tenders Specifications and based on Market Standard. |
| MTLS | Mutual TLS (mTLS) is a security practice that provides encrypted communications between every workload and application in your infrastructure, regardless of location. | Recognised protocols by several Open- Source products. |
| Crossplane | Crossplane enables cloud-agnostic infrastructure provisioning and management.<https://www.crossplane.io/> | To abstract away cloud-specific APIs, enabling consistent control of resources across various cloud providers. It empowers DevOps teams to define infrastructure as code (IaC) and easily manage multi-cloud environments, enhancing agility and reducing vendor lock-in. |
| Terraform | Terraform automates infrastructure as code, simplifying provisioning and scaling.<https://www.terraform.io/> | For its declarative IaC approach, enabling infrastructure automation through code. Terraform's extensive provider ecosystem ensures broad cloud support and efficient orchestration, facilitating rapid scaling and reducing operational overhead. |
| Ansible | Ansible orchestrates application deployment and configuration with minimal complexity.<https://www.ansible.com/> | Agentless automation for simplified application provisioning and configuration management. Ansible's idempotent playbooks, robust modules, and YAML-based syntax simplify complex tasks, ensuring consistency and efficient operations across infrastructure. |
| Kubernetes | Kubernetes is a container orchestration platform, simplifying application deployment and scaling.<https://kubernetes.io/> | For containerised workload management and orchestration. Its advanced features, including auto- scaling, rolling updates, and service discovery, simplify application lifecycle management and enhance resource utilisation, making it a top choice for container-based applications. |
| UFW | Uncomplicated Firewall (UFW) simplifies firewall management for Linux systems. | Straightforward firewall rule management on Linux. Its user-friendly interface and uncomplicated syntax make it a powerful tool to secure systems against unwanted network traffic while simplifying the configuration of firewall policies. |
| WireGuard | WireGuard offers secure, efficient VPN solutions for network privacy and protection.<https://www.wireguard.com/> | To secure network communications with state-of-the-art cryptography. lightweight design, minimal attack surface, and dynamic routing capabilities to provide robust VPN security, ensuring high- speed, low-latency connections for infrastructure. |
| nftables | nftables is a versatile packet filtering framework for fine-grained network control. | For advanced network filtering and routing. Its expressive syntax and performance optimisations help network administrators to efficiently manage packet filtering, firewall rules, and network address translation (NAT). |
| ModSecurity | ModSecurity provides web application firewall (WAF) protection against online threats. | To secure web applications with robust WAF capabilities. Its comprehensive rule sets and real-time threat detection safeguard applications from web-based attacks, ensuring data integrity and user trust. |
| Ceph | Ceph is a distributed storage system for scalable, reliable data storage.<https://ceph.io/en/> | For cost-effective, highly available storage solutions. Its distributed architecture, erasure coding, and RADOS (Reliable Autonomic Distributed Object Store) technology deliver scalable, fault- tolerant storage, making it ideal for cloud and data-intensive workloads. |
| OKD (OpenShift) | OKD, the open-source version of OpenShift, offers container orchestration and management.<https://www.okd.io/> | To deploy, manage, and scale containerised applications with Kubernetes simplicity. OKD's developer- friendly features, integrated CI/CD, and extensive ecosystem enhance DevOps workflows and application delivery, without worrying about the infrastructure. |
| OpenStack | OpenStack is an open-source cloud computing platform for building private and public clouds.<https://www.openstack.org/> | To create customisable, private cloud environments. The modular architecture provides flexibility and control over cloud resources, enabling tailored cloud solutions, reducing costs, and avoiding vendor lock-in. |
| Kubeless | Kubeless is a serverless framework for Kubernetes, enabling function-as-a- service (FaaS). | Serverless application development over Kubernetes. Simplifies event-driven, microservices-based architectures, providing rapid scaling and efficient resource utilisation, perfect for modern application workloads. Suitable for providers who are already running Kubernetes. |
| OpenHPC | OpenHPC provides a comprehensive high-performance computing (HPC) stack for clusters. | To build and manage high-performance computing clusters. OpenHPC simplifies the integration of HPC software components, ensuring optimised performance for scientific and computational workloads. |
| OpenWhisk | OpenWhisk is an open-source serverless platform with support for multiple programming languages.<https://openwhisk.apache.org/> | Serverless capabilities for flexible, event- driven application development.OpenWhisk's language-agnostic approach simplifies serverless computing, facilitating faster development and deployment of cloud- native functions. |
| eDelivery | eDelivery helps public administrations to exchange electronic data and documents with other public administrations, businesses and citizens at the national level and across borders, in an interoperable, secure and reliable way. | Part of Digital Building Blocks from European Commission. |
| eSignature | The DIGITAL eSignature Building Block allows public administrations, businesses, and citizens to electronically sign any document, anywhere in Europe, at any time, in line with the eIDAS Regulation for e- signatures, e-seals and related services offered by Trust Service Providers. | Part of Digital Building Blocks from European Commission. |
| eInvoicing | The eInvoicing Building Block aims to promote the successful uptake of electronic invoicing in Europe, respecting the European standard on electronic invoicing and Directive 2014/55/EU on electronic invoicing in public procurement. | Part of Digital Building Blocks from European Commission. |
| eID | The eID Building Block allows public administrations and private service providers to easily extend the use of their online services to citizens from other Member States, in line with the eIDAS Regulation. In the digital age, public administrations and businesses need to carry out fast, secure electronic transactions and validate the identities of those involved with the same legal validity as traditional paper processes. Electronic identification (eID) makes this possible. | Part of Digital Building Blocks from European Commission. |
| Eclipse EDC | The EDC connector is a software installed by the participating company or a platform thereby providing technical access to the ecosystem. A connector can consist of monolithic or self-contained software.<https://github.com/eclipse-edc/> Connector | As an open source project hosted by the Eclipse Foundation, the EDC provides a growing list of modules for many widely- deployed cloud environments (AWS, Azure, GCP, OTC, etc.) "out-of-the-box" and can easily be extended for more customised environments, while avoiding any intellectual property rights (IPR) headaches. |
| XFSC Federated Catalogue | The “Federated Catalogue” service includes a catalogue where Gaia-X resources, asset items, and participants can be found by potential consumers and end users. Resources, asset items and participants are provided at Gaia-X using self- descriptions.<https://gitlab.eclipse.org/eclipse/> xfsc/cat | The reference implementation of organisational Federated Catalogue supporting SD according to the Gaia-X Trustmodel. |
| piveau | piveau is a data management ecosystem for the public sector.<https://www.piveau.de/en/> | It provides components and tools to support the entire data processing chain from harvesting, aggregation, provision, and use. It is highly extensible, focuses on open standards and is designed for use in the cloud and reacts reliably and quickly to unforeseen access peaks. |
| XFSC OCM | The “Organisation Credential Manager” service establishes trust between the different participants within the decentralised Gaia-X ecosystem. It includes all trust-related functions required to manage and offer Gaia-X self-descriptions in the W3C Verifiable Credential Format.<https://gitlab.eclipse.org/eclipse/> xfsc/ocm | The reference implementation of organisational Credential Manager due to Gaia-X Trustmodel. |
| XFSC PCM | The “Credential Manager” service enables Gaia-X users to manage their credentials themselves. To do this, the user needs secure storage (user wallet) and presentation capabilities in the authentication and authorisation processes.<https://gitlab.eclipse.org/eclipse/> xfsc/pcm | The reference implementation of personal Credential Manager due to Gaia-X Trustmodel. |
| Apache Spark | Apache Spark is a multi-language engine for executing data engineering, data science, and machine learning on single-node machines or clusters.<https://spark.apache.org/> | Apache Spark is highly adopted by thousands of companies. It also integrates with all important frameworks on Data Science and Machine Learning, SQL Analytics and BL and Storage and Infrastructure. |
| Great Expectations | A powerful platform to uphold data quality.<https://greatexpectations.io/> | Great Expectations offer broad flexibility and control when creating data quality tests. It also provides auto-updating documentation to ease reports of test suites and results in collaborative environments. |
| Marquez, OpenLineage | OpenLineage is an open platform for collection and analysis of data lineage. It tracks metadata about datasets, jobs, and runs, giving users the information required to identify the root cause of complex issues and understand the impact of changes.<https://openlineage.io/> | OpenLineage contains an open standard for lineage data collection, a metadata repository reference implementation (Marquez), libraries for common languages, and integrations with data pipeline tools. |
| MLflow | MLflow is an open-source platform to manage the ML lifecycle, including experimentation, reproducibility, deployment, and a central model registry.<https://mlflow.org/> | MLflow offers several key components to access, evaluate, process and deploy Large Language Models (LLM). |
| Apache Jupyter | JupyterLab is a web-based interactive development environment for notebooks, code, and data.<https://jupyter.org/> | Its flexible interface allows users to configure and arrange workflows in data science, scientific computing, computational journalism, and machine learning. A modular design invites extensions to expand and enrich functionality. This tool is highly adopted in the data science community |
| Superset | Apache Superset is an open-source modern data exploration and visualisation platform.<https://superset.apache.org/> | Superset is fast, lightweight, intuitive, and loaded with options that make it easy for users of all skill sets to explore and visualise their data, from simple line charts to highly detailed geospatial charts. It supports a wide range of data bases. |
| UVdesk | <https://www.uvdesk.com/en/> | open-source ITSM tool selected as the tool best matching the tender requirements. |
| TheHive | <https://thehive-project.org/> | Same toolset as the one used for cert.eu and other governments institutions. |
| MISP | <https://www.misp-project.org/> | Same toolset as the one used for cert.eu and other governments institutions. |
| Spring Cloud Gateway | software components that act as an API Gateway.<https://spring.io/projects/spring-> cloud-gateway | This component will manage the routing of API Requests to the several services that compose the SMP middleware. It is easily extendible and configurable in order to implement specific cross cutting concerns as security and the control of Access &amp; Usage policies. |
| Spring Cloud Circuit Breaker | Library implementing the Circuit Breaker pattern and other HA patterns.<https://spring.io/projects/spring-> cloud-circuitbreaker | Mitigates high response times and network errors, enhancing system reliability. It implements the Circuit Breaker, Retry and Bulkhead patterns. It is useful for communication inside and outside the SMP Agent perimeter. |
| Webpack Module Federation | Technology enabling the creation of micro-frontends. | A common Application Shell will be implemented, that dynamically loads the several autonomous Front End modules. Each module can be mapped to a specific micro-service and developed independently by the same Team that is in charge of it, increasing the speed of development of distributed and scalable applications. |
| Aruba Consent Management | Consent management service. | It manages consent given by Data Providers to the Consumers. It binds consents to specific versions of a legal text. Data Providers can revoke their consent at any time. Specific events are raised for every notable change in the system, that can be easily reviewed and audited. |
| Spring Cloud Config | <https://spring.io/projects/spring-> cloud-config |  |
| Swagger | <https://swagger.io/> | The de facto standard of documentation for REST APIs. |
| Data Mashup Editor (Eng opensource) | The mission of the Data Mashup Editor is to develop a powerful and intuitive graphical tool that simplifies the process of harmonising data from diverse sources, leveraging cutting- edge technologies and intelligent data integration techniques. The Data Mashup Editor is dedicated to ensuring data accessibility, usability, and accuracy, enabling informed decision-making across industries and domains and unlocking the true value of data assets. | The Data Mashup Editor was chosen as one of the tools for data processing building block and data sharing building block due to its ability to seamlessly handle both real-time and batch data streams, while redirecting the output to various entities adopting different technologies and protocols simultaneously. Its internal architecture makes it highly suitable for cloud deployment, ensuring optimal performance and distributed executions. Additionally, it offers an intuitive user experience through its graphical interface, making it easy for users to utilise the tool effectively. |
| Rule Manager (Eng opensource) | The Digital Enabler Rule Manager is a powerful tool designed for managing trigger rules and automated responses based on specific data values within your platform. This tool offers a user-friendly guided wizard for defining and implementing rules for data processing within the platform. | The Rule Manager was chosen as one of the tools for ata processing building block and data sharing building block due to its capability to create rules of varying complexity based on the data within the system and this gives the possibility of adding a monitoring layer in the processing steps. It integrates seamlessly with the Data Mashup Editor, providing a comprehensive solution for data manipulation. Its internal architecture is well-suited for cloud deployment, ensuring excellent performance and distributed executions. Furthermore, its graphical interface provides users with an intuitive experience, simplifying the process of effectively utilising the tool. |
| Airflow | Apache Airflow is an open-source platform for developing, scheduling, and monitoring batch-oriented workflows.<https://airflow.apache.org/> | Airflow was chosen as the data orchestration component, in the supporting data services building block, due to its exceptional flexibility, allowing the installation of plugins as needed.Moreover, it seamlessly integrates with cloud architectures, providing excellent support for distributed execution in a microservices environment. |

###  15.2. <a name='Simpl-OpenTechnologyChoices'></a>Simpl-Open Technology Choices

The table below presents the list of Open-Source Software currently used by Simpl-Open.

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Discovery | Metadata | SD (GX-Trustframe work) | Metadata of Participants and service offerings (App, Data, Infra) described as GAIA-X Self-Description using an ontology. The SD uses a linked data format and allows the definition of constraints and quality rules. | <https://gaia-> x.gitlab.io/ policy-rules- committee/ trust- framework/ | Licence: CreativeCommons46Community Support:Gaia-XDocumentation Available: here47Extensibility: yesAdoption by Business:Gaia-x48Lighthouse, all Data Space initiatives claiming to be GAIA-X compliant. | Ontology49 highly adopted in Data Space initiatives. Best choice to convince participant s to provide self- description s in this way. It can be easily enhanced with sectoral specific parameters. |

1. <https://creativecommons.org/licenses/by-nc-nd/4.0/>

2. <https://gaia-x.gitlab.io/policy-rules-committee/trust-framework/>

3. <https://gaia-x.eu/who-we-are/lighthouse-projects/>

4. <https://gaia-x.gitlab.io/gaia-x-community/gaia-x-self-descriptions/core/core.html>

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Discovery | Meta data | XFS C SDTool ing | Tooling to create self-descriptions describe the service offerings (Data, App, Infrastructure). | https:// gitlab.eclipse.or g/eclipse/xfsc/ self-description- tooling | Licence: Apache 2.050Community Support:XFSC51Documentation Available: yes52Extensibility: yesAdoption by Business: TrustedCloud53 (Spec54) | No other FOSS tool available to create customised SD.Schemas can be created via LinkML Generator Tool55Fully customisab le SD definitions possible. |

1. <https://projects.eclipse.org/license/Apache-2.0>

2. <https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling>

3. <https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-frontend>

4. <https://www.trusted-cloud.de/>

5. <https://www.trusted-cloud.de/sites/default/files/trusted_cloud_kriterienkatalog_v2_0_en_final_1.pdf>

6. <https://linkml.io/linkml/generators/index.html>

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Discovery | Catalogue at Governance Authority | XFSC Federated Catalogue | Federated Catalogue providing Discovery capability to look up on Self Descriptions of service offerings (Data, App, Infrastructure). | https:// gitlab.eclipse.or g/eclipse/xfsc/ cat | Licence: Apache 2.056Community Support:XFSC57Documentation Available: Web58, PDF59Extensibility: yesAdoption byBusiness:Gaia-x Lighthouse60 | The only implement ation of a FOSSfederated catalogue supporting SD. i.e.validation of SD when published and searching for SD providing an internal search engine. It also already support semantic validation. In addition the search engine is based on NoSQLwhich provides the base for knowledge search needed for M2M use cases.  CKAN is using PostgresS QL as database. Hence it is not well prepared for ontology searches. There are plugins available to enable limited Ontology search capabilities like SparQL extensions. However, they do not scale and will fail on complex knowledge graph search as needed for MLalgorithms. Either a PropertyGr aph Database like Neo4J or an RDF- Triple Storage like Apache Fuseki Jena, Virtuoso etc. is needed. |
| Discovery | Credential Manager at Provider | XFSC OCM | The credential manager to store the Self Descriptions on organisational side. It also covers signing of Self Descriptions created by a provider, revoking a credential, verification and retrieval of credentials as microservices. | https:// gitlab.eclipse.or g/eclipse/xfsc/ organisational- credential- manager-w- stack | Licence: Apache 2.061Community Support:XFSC62Documentation Available: Web63Extensibility: yesAdoption byBusiness: | This is created as part of XFSCmatching the needs best for SD. Can be easily replaced with any other wallet solution providing the same protocols in exchanging credentials (OIDC4VP64andOIDC4VC65). |

1. <https://projects.eclipse.org/license/Apache-2.0>

2. <https://gitlab.eclipse.org/eclipse/xfsc/cat>

3. <https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html>

4. [https://gitlab.com/gaia-x/data-infrastructure-federation-services/cat/architecture-document/-/jobs/artifacts/main/raw/build/pdf/architecture/catalogue-architecture.pdf?job=generate\_pdf](<https://gitlab.com/gaia-x/data-infrastructure-federation-services/cat/architecture-document/-/jobs/artifacts/main/raw/build/pdf/architecture/catalogue-architecture.pdf?job=generate_pdf>)

5. <https://gaia-x.eu/who-we-are/lighthouse-projects/>

1. <https://projects.eclipse.org/license/Apache-2.0>

2. <https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack>

3. <https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack/architecture-documentation>

4. <https://openid.net/specs/openid-4-verifiable-presentations-1_0.html>

5. <https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html>

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Access control &amp; trust | Authentication Provider | Keycloak | Open-Source Identity and Access ManagementAdd authentication to applications and secure services with minimum effort.No need to deal with storing users or authenticating users.Keycloak provides user federation, strong authentication, user management, fine- grained authorisation, and more. | https:// <www.keycloak.o> rg/ | License: Apache 2.066Community Support:Huge community based upon years of being active(21K stars on girthub)https:// <www.keycloak.org/> communityDocumentation Available: Documentation is wide and focus on every aspects of the tool https:// <www.keycloak.org/> documentationExtensibility: yes natively and through REST API(https:// <www.keycloak.org/> docs/latest/ server_development/index.html)Adoption by Business: Spread adoption around the world | An on- premise solution that is a de facto standard and offers a wide- range set of features and a native(java) extensible interface. |

1. <https://projects.eclipse.org/license/Apache-2.0>

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Provisioning | VM/Container/Storage provisioning| Crossplane | Crossplane is an open-source Kubernetes add-on that allows to define and automate the infrastructure using Kubernetes-style configuration files. It extends the Kubernetes API to allow to provision and manage cloud resources and services from various providers, such as AWS, GCP, Azure and more, in a unified manner. | https:// <www.crossplan> e.io/ | License: Apache 2.067Community Support:Huge community based upon years of being active(9.6K stars on github)https:// <www.crossplane.io/> communityDocumentation Available: https:// docs.crossplane.io/Extensibility: Yes, highly extensible with support for custom resource definitions (CRDs) and integration with various cloud providers and on- premises environments.Adoption by Business: Increasingly adopted by organisations seeking Kubernetes- native solutions for infrastructure automation and application management. | Multi-cloud environmen toperation. Crossplane simplifies infrastructu re manageme nt by bringing the benefits of the Kubernetes declarative model to cloud provisioning. By using Crossplane, teams can leverage the familiar Kubernetes tools and workflows to manage infrastructu re alongside their application s, leading to a more consistent, scalable, and efficient infrastructu re manageme nt process. | Crossplane is favored over Terraform (https:// blog.crossp lane.io/ crossplane- vs- terraform/), also because of more permissive license. |

1. [https://github.com/crossplane/crossplane?tab=Apache-2.0-1-ov-file\#readme](https://github.com/crossplane/crossplane?tab=Apache-2.0-1-ov-file&readme)

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Provisioning | VM/Container/Storage provisioning| OpenTofu | OpenTofu is an open-source Infrastructure as Code (IaC) tool and community-driven fork of Terraform. It allows the definition, provisioning, and management of infrastructure using declarative configuration files. OpenTofu supports a wide range of cloud providers like AWS, Azure, and GCP, as well as on- premise systems. It enables infrastructure automation, version control, and consistency across deployments, while ensuring long-term openness and flexibility free from proprietary constraints. | https:// opentofu.org/ | License: Fully open- source under the MPL 2.068 (Mozilla Public License), maintained by the Linux Foundation under the OpenTofu projectCommunity Support: Rapidly growing, community-led project with strong momentum and contributions from the broader Terraform ecosystemDocumentation Available: https:// opentofu.org/docs/Extensibility: Yes, fully extensible with compatibility for existing Terraform providers, modules, and plugins, supporting a wide range of cloud and on-premise environmentsAdoption by Business: Increasingly adopted by organizations seeking a vendor- neutral, open-source alternative for infrastructure automation without commercial licensing restrictions | Multi-cloud environmen toperation. OpenTofu simplifies infrastructu re manageme nt by using a declarative configurati on model to provision and manage cloud and on-premise resources. As a community-driven fork of Terraform, OpenTofu enables teams to define infrastructu re as code using a consistent language and workflow, ensuring predictable, repeatable, and scalable infrastructu re provisioning. This open and transparent approach supports automation,collaborati on, and better alignment between developme |

1. <https://opensource.org/license/mpl-2-0>

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Provisioning | VM/Container/Storage provisioning| Argo CD | ArgoCD is a declarative, GitOps continuous delivery tool for Kubernetes. It is designed to simplify the process of deploying and managing applications on Kubernetes clusters. ArgoCD uses a GitOps approach, which means it uses Git repositories as the source of truth for application configurations. | <https://argo-> cd.readthedocs. io/en/stable/ | License: Apache 2.0Community Support: Large and active community with many contributors and usersDocumentation Available: Extensive documentation available, including user guides, API references, and tutorialsExtensibility: Highly extensible with support for custom plugins and integrationsAdoption by Business: Widely adopted by businesses and organisations, including many Fortune 500 companies | ArgoCD is selected for its ability to simplify and automate the deployment and manageme nt of Kubernetes applications. Its declarative, GitOps approach ensures consistenc y and reproducibi lity across environmen ts, while features like automated rollouts and rollbacks enhance application availability and resilience. By leveraging ArgoCD, it's possible to set up continuous delivery pipeline and reduce the complexity associated with manual configurati on and deployment |
| Provisioning | Workflow Orchestration | Argo Workflows | Argo Workflows is an open-source container-native workflow engine for orchestrating parallel jobs on Kubernetes. It allows defining complex workflows as YAML files and executing multi-step pipelines directly on Kubernetes, ideal for CI/CD, ML pipelines, and data processing. | <https://argo-> workflows.readt hedocs.io/ | License: Apache 2.0Community Support: Active and large community with contributors from major enterprises and open-source advocatesDocumentation Available: Yes – comprehensive user and developer guidesExtensibility: Highly extensible with support for custom templates, DAG execution, artifact passing, and event triggersAdoption by Business: Widely adopted by organizations for CI/ CD pipelines, ML model training, and infrastructure automation | Argo Workflows is chosen for its Kubernetes-native support and flexibility in defining scalable, complex workflows. It allows seamless integration with GitOps, supports step-based and DAG- based workflows, and handles parallel execution effectively. Ideal for task orchestrati on in cloud- native environmen ts. |
| Provisioning| Event-Driven Automation | Argo Events | Argo Events is an open-source event- driven workflow automation framework for Kubernetes. It allows users to trigger workflows (e.g., Argo Workflows) based on events from various sources such as webhooks, Kafka, S3, schedules, and more. | https:// argoproj.github.i o/argo-events/ | License: Apache 2.0Community Support: Large and growing community under the Argo Project umbrella Documentation Available: Yes – detailed documentation with examples and use casesExtensibility: Yes – supports sensors, triggers, and integration with external systemsAdoption by Business: Used by teams implementing event-driven GitOps or infrastructure automation workflows | Argo Events complements Argo Workflows by enabling fine- grained, declarative automation based on real-time system and external events. It helps build responsive, scalable pipelines triggered by real- world conditions or scheduled timers in Kubernetes-native environmen ts. |
| Provisioning | Post Configuration / Application Deployment | Cloud-init | Cloud-init is a popular tool for automating the initialisation and configuration of cloud instances. It is designed to simplify the process of deploying and configuring cloud instances, and is widely used in cloud computing environments. | <https://cloud-> init.io/ | License: Apache 2.0Community Support: Moderate community support with many users and contributorsDocumentation Available: Extensive documentation available, including user guides, configuration examples, and troubleshooting guidesExtensibility: Highly extensible with support for custom scripts and pluginsAdoption by Business: Widely adopted by businesses and organisations, particularly in the cloud computing and DevOps spaces | Cloud-init is selected for its ability to automate the initialisatio n and configurati on of cloud instances, as well as run post- provisionin g tasks such as deploying or installing application s, automated network configurati on, storage setup, and security hardening. Its modular and customisab le approach ensures that instances are properly configured and secured, reducing the risk of errors and improving overall reliability. |
| Provisioning | Storage (Repo sitory) | Gitea | Gitea is a lightweight, open- source, and highly extensible repository management tool that provides a simple and intuitive way to manage code repositories. It offers a web-based interface for creating, managing, and organising code repositories, and provides features such as collaboration, version control, and issue tracking. | https:// about.gitea.com/ | License: MIT License Community Support: Large and active community with many contributors and users Documentation Available: Extensive documentation available, including user guides, API references, and tutorialsExtensibility: Highly extensible with support for custom plugins and integrationsAdoption by Business: Widely adopted by businesses and organisations, particularly in the open- source and developer communities | Gitea is chosen for its ability to provide a lightweight, flexible, and highly extensible repository manageme nt solution. Its ease of use, scalability, and customisab ility make it an ideal tool for managing code repositorie s. |
| Data Exchange | Data Exchange Service | EDC | The data exchange service implementing the negotiation protocol (Data Space protocol). | https:// projects.eclipse. org/projects/ technology.edc | Licence: Apache 2.069CommunitySupport: Tractus-Xand EDC70.Documentation Available: Tractus-X71 and EDC72Extensibility: wellstructured interfaces to customise componentAdoption byBusiness:Catena-X,73 Eona- X74, several other data initiatives using forks75 of it. Known Friends76 of EDC. | Can be replaced with any other IDS connector implementi ng the IDSA Dataspace Protocol77 and using ODRL78expressions forpolicy . The EDCconnector is chosen because it has a good documenta tion, provides good interfaces and can be easily customised. Second there are two joined active communiti es to drive the developme nt: Tractus- X79 and EDC80.In addition, the first IDS connector passing81 the IDSA certificatio n was the TSIconnector based on EDC.Also EDC is the only available IDSconnector which has already implement ed the dataspace protocol. Other initiatives will follow. |

1. <https://projects.eclipse.org/license/Apache-2.0>

2. <https://github.com/eclipse-edc/Connector>

3. <https://github.com/eclipse-tractusx/tractusx-edc/tree/main/docs>

4. <https://github.com/eclipse-edc/Connector/tree/main/docs/developer>

5. <https://catena-x.net/>

6. <https://eona-x.eu/>

7. <https://internationaldataspaces.org/data-connector-report/>

8. [https://eclipse-edc.github.io/docs/\#/documentation/KNOWN\_FRIENDS](https://eclipse-edc.github.io/docs/%23/documentation/KNOWN_FRIENDS)

9. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol>

10. <https://www.w3.org/TR/odrl-model/>

1. <https://github.com/eclipse-tractusx/tractusx-edc>

2. <https://github.com/eclipse-edc/Connector>

3. [https://internationaldataspaces.org/t-systems-and-idsa-achieve-milestone-for-data-spaces-first-certification-of-a-connector-promotes- standardization-and-interoperability/](<https://internationaldataspaces.org/t-systems-and-idsa-achieve-milestone-for-data-spaces-first-certification-of-a-connector-promotes-standardization-and-interoperability/>)

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Monitoring,Logging,Reporting,Audit | Monitoring and Logging | ELK(Ela stic, Log stas h, Kiba na) | Reliably and securely take data from any source, in any format, then search, analyse, and visualise. | https:// <www.elastic.co/> | License: ELv2 / SSPLCommunity Support: Largest community in the industry https:// <www.elastic.co/fr/> communityDocumentation Available: Yes https:// <www.elastic.co/> docsExtensibility: yesAdoption by Business: Most adopted open sources logging/ monitoring/ reporting/auditing stack in the worldCapability rich allowing to configure features removing a need to custom build solution. This includes but it's not limited to: ingestion pipeline, visualizations, health check support, tracing. | The ELK stack is an industry standard for log manageme nt and data analysis due to its scalability and powerful features.Elasticsear ch handles large volumes of data with real-time search and analytics, Logstash processes and ingests data from various sources, and Kibana provides intuitive visualizatio ns and reporting. Being open- source, it benefits from a large community, continuous improveme nts, and extensive plugins. Security features like TLS encryption, role-based access control, and audit logging ensure data protection, making ELK areliable and versatile solution for diverse use cases. |
| Access control &amp; trust | Commons | HashiCorpVault | Used by Keycloak, EJBCA, Spring Cloud Gateway, and when access to stored credentials is needed by a Java Backend. | https:// <www.vaultproje> ct.io/ | License: Business Source License (BSL) for Open Source82Community Support:High, with active forums and GitHub discussions. https:// discuss.hashicorp.c om/c/vault/ (see page 8)Documentation Available: Yes, extensive documentation covering all aspects of setup, usage, and integration. https:// developer.hashicorp. com/vault/docs (see page 8)Extensibility: Yes, supports plugins and integrations with major cloud platforms and authentication systems.Adoption by Business: Widely adopted globally, especially in industries with strict compliance and security requirements. | HashiCorp Vault is a secrets manageme nt and encryption platform that securely stores, manages, and encrypts sensitive data such as passwords, API keys, and certificates. It provides secure access, auditing, and revocation of secrets across distributed infrastructu re, application s, and services, enabling secure developme nt, deployment, and operation of modern systems. |

1. <https://github.com/hashicorp/vault/blob/main/LICENSE>

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Access control &amp; trust | Commons | MinIO | MinIO is a high-performance, S3 compatible object store. It is built for large scale AI/ML, data lake and database workloads. It is software-defined and runs on any cloud or on- premises infrastructure. | <https://min.io/> | License: GNU AGPL v3Community Support: High, with active GitHub issues, a strong community forum, and Slack channels. https:// slack.min.io/ (seepage 8)Documentation Available: Yes, comprehensive and detailed documentation covering deployment, configuration, and API usage. https:// min.io/docs/ (see page 8)Extensibility: Yes, supports integrations with multiple cloud platforms, Kubernetes, and third-party tools for storage and analytics.Adoption by Business: Growing adoption worldwide, particularly in data- driven industries leveraging object storage for modern workloads like AI/ ML, big data, and cloud-native applications. | Min.io83 is an open- source, Amazon S3-compatible, distributed object storage server for cloud- native and edge computing applications. It provides a highly available, scalable, and performant storage solution with features like erasure coding, bitrot protection, and encryption, making it suitable for a wide range of use cases, from dev to production. |

1. [http://Min.io](http://Min.io/)

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Access control &amp; trust | Commons | PostgreS QL | used by Keycloak, EJBCA, Spring Cloud Gateway, and when a DB is needed by a Java Backend | https:// <www.postgresql.org/> | License: PostgreSQL License84Community Support:Very high https:// <www.postgresql.org/community/Documentation> Available: Yes, documentation is wide and focuses on every aspect of the Database https:// <www.postgresql.org/docs/Extensibility>: yesAdoption by Business: Spread adoption around the world | The World's Most Advanced Open- Source Relational Database |
| Access control &amp; trust | CommonIdentity provider | EJB CA | One of the world's most popular PKIs, EJBCA gives you time-proven flexibility and robustness. Unlike other open-source certificate authority and PKI solutions, EJBCA is platform- independent and can be scaled up and down to match your needs. | https:// <www.ejbca.org/> | License: LGPL-2.185Community Support: Huge community based on the mailing list, github, forums, and slack channelDocumentation Available: Documentation is wide and helps understand how to use and interact with the tool https:// docs.keyfactor.com/ ejbca/latest/Extensibility: yes using REST APIAdoption byBusiness: | The most mature (23 years), used, and rich in features, java-based PKIsolution in the open- source panorama. |

1. <https://opensource.org/license/postgresql>

2. <https://github.com/Keyfactor/ejbca-ce?tab=LGPL-2.1-1-ov-file>

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Access control &amp; trust | CommonsAuthorisati on | Spring Cloud Gateway | It is a spring project that provides libraries for building an API Gateway on top of Spring WebFlux or Spring WebMVC. Spring Cloud Gateway aims to provide a simple, yet effective way to route to APIs and provide cross cutting concerns to them such as: security, monitoring/ metrics, and resiliency. | https:// spring.io/ projects/spring- cloud-gateway | License: Apache 2.086Community Support:Huge community based upon the spring framework community https:// spring.io/communityDocumentation Available: Documentation is wide and focuses on every aspect of the frameworkhttps:// docs.spring.io/ spring-cloud- gateway/reference/Extensibility: yes very highAdoption by Business: Spread adoption around the world | Based upon the best java- based backed framework in the world(sprin g) it also offers a reactive implement ation that ensures the maximum level of resiliency and extensibilit y. |

1. <https://projects.eclipse.org/license/Apache-2.0>

| Capability | Sub-Capability | Tool | Description | URL | Rationale | Additional Considerations |
| --- | --- | --- | --- | --- | --- | --- |
| Message Broker | Commons | Apache Kafka | Apache Kafka is an open-source distributed event streaming platform designed for building real-time data pipelines and streaming applications. It serves as a high- throughput, fault- tolerant, and horizontally scalable platform that can handle large volumes of data and stream events in real-time. Kafka uses a publish- subscribe model and durable storage for storing and processing streams of records.Message Brokerage: In addition to its streaming capabilities, Kafka can effectively serve as a message broker, facilitating communication between different components of a system through the asynchronous exchange of messages. It provides features like message queueing, topic partitioning, and consumer group management, making it suitable for implementing a decoupled, event- driven architecture. | https:// kafka.apache.or g/ | License: Apache 2.0Community Support: Huge community (29K stars on girthub) https:// kafka.apache.org/ projectDocumentation Available: yes - https:// kafka.apache.org/ documentation/Extensibility: yesAdoption by Business: Spread adoption around the world | Apache Kafka's role as a message broker offers several advantages for handling asynchrono us events and message- based communic ation within distributed systems: Scalability: Kafka's distributed architectur e allows for horizontal scaling, enabling high throughput and low latency message processing even under heavy loads.Durability: Messages are stored durably in Kafka, providing fault tolerance and preventing data loss in case of system failures.Reliability: Kafka ensures reliable delivery of messages to consumers through features like message retention and configurabl e acknowled gment settings.Decoupling: By decoupling producers and consumers through topics, Kafka enables loosely coupled communic ation between system component s, improving flexibility and resilience. Real-time Processing: Kafka's ability to process and react to events in real-time makes it suitable for use cases requiring low-latency messaging, stream processing, and complex event- driven architectur es. |
| Cache | Commons | Redis | Redis Cache is an in- memory data structure store widely used as a caching solution to enhance the performance of applications. By storing frequently accessed data in memory, Redis enables faster data retrieval compared to disk-based databases. It supports a variety of data types such as strings, lists, sets, and hashes, making it versatile for different caching needs. Redis is known for its high throughput, low latency, and scalability, often used for caching web pages, session management, real- time analytics, and message brokering. It also supports persistence, replication, and automatic failover for reliability. | <https://redis.io/87> | License: Redis Source Available License 2.0 (RSALv2)Community Support: highDocumentation Available: highExtensibility: yesAdoption by Business: Spread adoption around the world | Redis Cache offers several advantages for improving application performanc e and scalability:Performanc e: As an in- memory data store, Redis delivers extremely low-latency and high- throughput data retrieval, significantl y boosting application speed. Scalability: Redis supports horizontal scaling through clustering and partitioning, allowing it to handle large datasets and heavy traffic efficiently.Flexibility: With support for various data structures such as strings, lists, sets, and hashes, Redis can handle diverse caching and real- time data processing use cases. Persistence and Reliability: Redis offers optional persistence mechanism s like snapshots andappend- only files, ensuring durability, while replication and automatic failover provide high availability and fault tolerance. Integration: Redis integrates easily with various programmi ng languages and framework s, making it a popular choice for developers seeking an efficient, easy-to- deploy caching solution. |

1. <https://redis.io/docs/latest/operate/oss_and_stack/>

The following table links the OSS components to their architecture documentation and installation guide:

| OSS | Architecture Documentation | Installation Guide |
| --- | --- | --- |
| XFSC Signer | <https://gitlab.eclipse.org/eclipse/> xfsc/tsa/signer | <https://gitlab.eclipse.org/eclipse/> xfsc/tsa/signer/-/blob/main/ deployment/helm/README.md |
| XFSC Federated Catalogue | <https://gaia-x.gitlab.io/data-> infrastructure-federation-services/ cat/architecture-document/ architecture/catalogue- architecture.html | <https://gitlab.eclipse.org/eclipse/> xfsc/cat/fc-service/-/wikis/ Installation%20&amp;%20Configuration%20Guide |
| HashiCorp Vault | <https://developer.hashicorp.com/> vault/docs/internals/architecture | <https://developer.hashicorp.com/> vault/docs/install |
| Keycloak | <https://www.keycloak.org/docs/> latest/authorization_services/ index.html#_overview_architecture | <https://www.keycloak.org/guides> |
| EJBCA | <https://doc.primekey.com/ejbca/> ejbca-introduction/ejbca-architecture/ internal-architecture | <https://docs.keyfactor.com/ejbca/> latest/ejbca-installation |
| Crossplane | <https://docs.google.com/document/> d/ 1whncqdUeU2cATGEJhHvzXWC9xdK 29Er45NJeoemxebo/ edit#heading=h.annq8ww6da48 | <https://docs.crossplane.io/latest/> software/install/ |
| OpenTofu | <https://github.com/opentofu/> opentofu/blob/main/docs/ architecture.md | <https://opentofu.org/docs/intro/> install/ |
| ArgoCD | <https://argo-cd.readthedocs.io/en/> stable/operator-manual/architecture/ | <https://argo-cd.readthedocs.io/en/> stable/operator-manual/ installation/ |
| Argo Workflows | <https://argo-> workflows.readthedocs.io/en/stable/ architecture/ | <https://argo-> workflows.readthedocs.io/en/ stable/quick-start-guide/ |
| Argo Events | <https://argoproj.github.io/argo-> events/concepts/ | <https://argoproj.github.io/argo-> events/installation/ |
| Cloud-init | <https://cloudinit.readthedocs.io/en/> latest/ | <https://cloudinit.readthedocs.io/> en/latest/index.html |
| Gitea | <https://docs.gitea.com/category/> installation | <https://docs.gitea.com/> |
| Apache Kafka | <https://kafka.apache.org/> documentation/ | <https://kafka.apache.org/> quickstart |
| Redis | <https://redis.io/learn/howtos/quick-> start | <https://redis.io/docs/latest/> operate/oss_and_stack/install/ install-redis/ |
| SD (GX-Trust Framework) | N/A | <https://code.europa.eu/simpl/> simpl-open/development/data1/ sdtooling-validation-api- be#installation |
| XFSC SD Tooling | <https://gitlab.eclipse.org/eclipse/> xfsc/self-description-tooling | <https://gitlab.eclipse.org/eclipse/> xfsc/self-description-tooling/sd- creation-wizard-api |
| XFSC OCM | <https://gitlab.eclipse.org/eclipse/> xfsc/organisational-credential- manager-w-stack/architecture- documentation | <https://gitlab.eclipse.org/eclipse/> xfsc/organisational-credential- manager-w-stack/deployment |
| EDC | <https://eclipse-edc.github.io/> documentation/ | <https://eclipse-edc.github.io/> documentation/for-adopters/ distributions-deployment- operations/ |
| ELK (Elastic, Logstash, Kibana) | <https://www.elastic.co/docs> | <https://www.elastic.co/guide/en/> elasticsearch/reference/current/ getting-started.html |
| MinIO | <https://min.io/docs/minio/container/> operations/concepts/ architecture.html | <https://min.io/docs/minio/> container/operations/ installation.html |
| PostgreSQL | <https://www.postgresql.org/docs/> current/tutorial-arch.html | <https://www.postgresql.org/docs/> current/install-binaries.html |
| Spring Cloud Gateway | <https://cloud.spring.io/spring-cloud-> gateway/reference/html/#gateway- how-it-works | <https://cloud.spring.io/spring-> cloud-gateway/reference/html/ |

##  16. <a name='DetailedTechnicalSpecifications'></a>Detailed Technical Specifications

This section presents technical implementation details that are particularly relevant for contributing to Simpl- Open and/or implementing it in a Data Space.

###  16.1. <a name='IdentificationAuthenticationAuthorisation'></a>Identification, Authentication & Authorisation

The IAA 2-Tier approach in Simpl-Open is already described in the **Data Spaces Concepts section of the Simpl-Open High-Level Overview.**

Because of the 2-Tier approach, the components are grouped into Tier 1 and Tier 2.

####  16.1.1. <a name='Tier1IAAComponents'></a>Tier 1 IAA Components

Tier 1 is meant to be under the control of the governance of the organisation that became a Participant of a Dataspace, its components are local to the participant agent and are dedicated to enabling and controlling the access of the organisation's end users to the resources/functionalities offered by the Simpl-Open agent and are:

##### Identification and Authentication

The component responsible for identification and authentication is the **Tier 1 Authentication Provider** realised using an extended version of Keycloak (OpenID Connect Identity Provider) integrated with the **User & Roles** component.

##### User & Roles

The User and Roles component is used to define roles used by the **Authorisation Tier 1**, manage roles assignment of **Tier 1 Authentication Provider** end users and assign identity attributes to roles (described in Identity Attributes and *User Roles* sections below)

##### Authorisation Tier 1

This component manages permissions, determining what actions each end user is authorised to perform on a specific Agent resource. It plays a critical role in maintaining system security by ensuring that only the necessary users have limited access to specific functions, realised through an **API Gateway,** more specifically **Spring Cloud Gateway** and relies on **Tier1 Authentication Provider** to retrieve roles of authenticated end users to enforce **RBAC (Role Based Access Control) policies** to authorise or deny the access to the requested agent resource.

**RBAC** policies will be applied to check if the end user has the authorisation to access the requested agent resource/functionality based upon its assigned roles.

####  16.1.2. <a name='Tier1Credential'></a>Tier 1 Credential

The tier 1 credential consists of an OpenID Connect (OAuth 2.0) [AccessToken](https://oauth.net/2/access-tokens/)<sup>88</sup> issued by the **Tier 1 Authentication Provider**, in the form of a JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519)<sup>89</sup>) that contains standard [claims](https://openid.net/specs/openid-connect-core-1_0.html#Claims)<sup>90</sup> extended with the following four custom claims:

1. <https://oauth.net/2/access-tokens/>

2. <https://datatracker.ietf.org/doc/html/rfc7519>

3. <https://openid.net/specs/openid-connect-core-1_0.html#Claims>

##### Client Roles

The client roles is an array containing the list of roles assigned to the end user through the functionalities of the **User & Roles** component:

: \[ "NOTARY", "ONBOARDER\_M"\]

this will also be included in every tier 1 access token with the claim name "**client-roles**" of the JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519)<sup>91</sup>)

##### Participant ID

The participant ID is the unique and immutable ID used to identify the participant in the tier 2 IAA process. It is represented by a **GUID** formatted as shown in the following example:

participant_id : "02309243-2f77-456a-a1db-d8e8bb006f74"

this will also be included in every tier 1 access token with the claim name "**participant\_id**" of the JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519)<sup>92</sup>)

> Note that the participant ID will never change in time.

##### Credential ID

The credential ID is the unique ID used to identify the current credential participant in the tier 2 IAA process. It is represented by the **Base58BTC** ([https://digitalbazaar.github.io/base58-spec](https://digitalbazaar.github.io/base58-spec/)<sup>93</sup>) of the **HASH** (sha384) of the **Participant x509 Certificate** used to communicate in the data space as shown in the following example:

credential_id : "z8A3E8X4NkhgnFrczqy54SZjrnoiz6At3rqLosWN75WCkKQEgxmkA3yqpCPtPqHSnS9"

this will also be included in every tier 1 access token with the claim name "**credential\_id**" of the JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519)<sup>94</sup>)

> Note that the credential ID will change in time: e.g. when a credential is compromised a new issuance of credentials must occur.

##### Identity Attributes

Participant identity attributes are used to enable the specification of access to a subset of functionalities for a participant. In the context of Tier 2 communication, the presence of Identity Attributes ensures ABAC compliance. Specifically, services provided by dataspace participants to other participants can be protected by one or more Attributes.

A subset of those attributes can be assigned to Tier 1 roles (see Tier 1 User Roles) meaning that every end

user belonging to this role owns it and is represented as in the following example;

1. <https://datatracker.ietf.org/doc/html/rfc7519>

2. <https://datatracker.ietf.org/doc/html/rfc7519>

3. <https://digitalbazaar.github.io/base58-spec/>

4. <https://datatracker.ietf.org/doc/html/rfc7519>

![](./media/image111.png)identity\_attributes : \[ "DATA\_CONSUMER", "DATA\_ACCESS\_LEVL1"\]

this will also be included in every tier 1 access token with the claim name "**identity\_attributes**" of the JWT <span id="_bookmark91"
class="anchor"></span>([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519)<sup>95</sup>)

####  16.1.3. <a name='Tier1UserRoles'></a>Tier 1 User Roles

Tier 1 roles are the core elements on which the RBAC policies are enforced and are also used by the participant governance to assign a subset of Participant Identity Attributes (see Identity Attributes) to its end users.

Here is the updated list of Roles that are used inside Simpl-Open:

| Human Readable Role Name | Role Value | Description | Pre defi ned | Participa nt | Assigned Identity Attributes | Id Compo nent |
| --- | --- | --- | --- | --- | --- | --- |
| Tier 2 authorisation manager | T2IAA_M | In the Dataspace Governance Authority is the one who is in charge of defining and changing the onboarding procedure itself, like setting up the mandatory documents and the rules that will be followed by the onboarding process. | true | Governan ce Authority |  | IAA-ONB-FEIAA-ONB-BE |
| Tier 2 authorisation operator | NOTARY | tier 2 authorisation operator, the one who is in charge of taking care of onboarding requests and follow their process. It will ask for further documents, it will comment on the onboarding requests and reject/approve the requests | true | Governan ce Authority |  | IAA-ONB-FEIAA-ONB-BE |
| Tier 2 setup administration role | ONBO ARDER_M | tier 2 setup administrator role, the one who is in charge of finalising the tier 2 setup of an agent installation. | true | All Participan t |  | IAA- U&amp;R-FEIAA- U&amp;R-BE |

1. <https://datatracker.ietf.org/doc/html/rfc7519>

| Human Readable Role Name | Role Value | Description | Pre defi ned | Participa nt | Assigned Identity Attributes | Id Compo nent |
| --- | --- | --- | --- | --- | --- | --- |
| Tier 2 identity attributes manager | IATTR_M | This role is present only in the Dataspace Governance Authority and its duties are to cover the whole lifecycle of Identity Attributes, from the creation and management to the assignment to participants | true | Governan ce Authority |  | IAA- SAP-FEIAA- SAP-BE |
| Tier 1 user and role manager | T1UAR_M | Tier 1 user and roles manager. In the Dataspace Governance Authority, this role will manage local roles and dataspace identity attributes (defining them and assigning them to participant types + defining their assignability). In any dataspace participant, this role will manage local roles and identity attributes assignment to local roles | true | All Participant |  | IAA- U&amp;R-FEIAA- U&amp;R-BE |
| Applicant Representative | APPLICANT | end user responsible for onboarding an applicant dataspace participant who sign up the public dataspace onboarding site to manage the onboarding request. Applicant's primary scope is to create an onboarding request and react on the Tier 2 authorisation operator (NOTARY) interaction to get the onboarding request approved | true | Governance Authority |  | IAA-ONB-FEIAA-ONB-BE |
|  | Ro-MU-CA | Role defined in XFSC Federated Catalogue: Catalogue Administrator | true | Governance Authority |  |  |
|  | Ro-MU-A | Role defined in XFSC Federated Catalogue: Participant Administrator | true | Providers | DATA_PROVIDER_PUBLISHER APP_PROVIDER_PUBLISHER INFRA_PROVIDER_PUBLISHER |  |
|  | Ro-SD-A | Role defined in XFSC Federated Catalogue: Self- Description Administrator | true | Governance Authority |  |  |
|  | Ro-Pa-A | Role defined in XFSC Federated Catalogue: Participant User Administrator | true | Providers | DATA_PROVIDER_PUBLISHER APP_PROVIDER_PUBLISHER INFRA_PROVIDER_PUBLISHER |  |
| Researcher | RESEARCHER | Researcher who is able to access research only datasets | false | Consumer | DATA_SEARCHER |  |
| SD Publisher | SD_P UBLIS HER | Role defined for the user who is responsible for creating and publishing the self-description on the catalogue | true | Providers | DATA_PROVIDER_PUBLISHER DATA_SEARCHER |  |
| SD Consumer | SD_CONSUMER | Tier-1 Role for Consumer | true | Consumer | CONSUMER |  |
| Schema Manager Admin | GA_SCHEMA_ADMIN | Tier-1 Role for Schema Admin | true | Governance Authority |  |  |
| Schema Manager Viewer | GA_S CHEM A_VIE WER | Tier-1 Role for Schema Viewer | true | Governan ce Authority |  |  |
| Kibana Business User | KIBANA_BUSINESS_USER | Role for accessing Kibana as a business user (binded to local Kibana user) | true | All Participan t |  |  |
| Kibana Admin | KIBANA_ADMIN | Role for accessing Kibana as an admin (binded to local Kibana user) | true | All Participan t |  |  |

####  16.1.4. <a name='Tier2IAAComponents'></a>Tier 2 IAA Components

Tier 2 is meant to be under the control of the Dataspace Governance Authority and is used by all participant agents to ensure secured and encrypted communications (see *Encryption* and *Guaranteed Authenticity/ Integrity* sections below), its components are both centralised (in the Authority Agent) and decentralised (local to all agents)

##### Centralised

###### Identity Provider Federation

This component includes functionalities about identity information and Tier 2 credential creation, validation and management.

Starting from the onboarding process, the Identity Provider will be used for:

- Create the credential: when an applicant participant is onboarded by
    approving its onboarding request, a Tier 2 credential is created by
    the identity provider. The participant installs the credential
    within its own agent.

- Validate the credential: the identity provider verifies the received
    identity Tier 2 credentials.

- Management: during the lifecycle of a credential, it can be either
    renewed or revoked by the Dataspace Governance Authority.

###### Security Attribute Provider Federation

To implement ABAC policies, which are used in agent-to-agent communications, a set of valid and known Identity Attributes are needed and will be assigned to each dataspace participant by the Governance Authority.

The Security Attribute Provider component implements several functionalities:

Identity Attributes management (create, delete and modify identity attributes)

Identity Attributes Participant assignment (both during the Onboarding and after)

Temporary attestation of the participant's identity attributes in the form of a *signed ephemeral proof*

##### Decentralised

###### Tier 2 Authentication Provider

This component is responsible for keeping the Tier 2 Credential received during the onboarding process and implements all Tier 2 Identification and Authentication functionalities such as:

Keep safely store the participant agent Tier 2 Credential and its keypair

Check and Validate any Tier 2 credentials coming from other participant agents during the mTLS Authentication against the **Identity Provider Federation**.

Check and Validate the ephemeral proof received from other participant agents after the successful mTLS Authentication process.

Check and validate the Tier 1 credential forwarded by other participant agents against the ephemeral proof (that contains also the caller **Tier 1 Authentication Provider** public key)

Request ephemeral proof to the **Security Attribute Provider Federation** to be used in secured communications with other participant agents

###### Authorisation Tier 2

This component is realised through an **API Gateway,** more specifically **Spring Cloud Gateway** and relies on the **Tier 2 Authentication Provider** to check Tier 2 credentials and ephemeral proof received during the mTLS Authentication process to enforce **ABAC (Attribute Based Access Control) policies** to authorise or deny access to the requested agent resource.

ABAC policies will be enforced in any agent-to-agent communication, by verifying whether the requestor's attributes are permitted to access the requested resource and if needed the enforcement of ABAC policies can be done also in both Tier 1 and Tier 2 credentials (to check if the identity attribute is also present in the Tier 1 credential used by the end user of the caller participant agent)

####  16.1.5. <a name='Tier2Credential'></a>Tier 2 Credential

The Tier 2 credential has the form of an X509 Certificate and is issued by a Certificate Authority embedded in the **Identity Provider Federation**.

##### Identity Attributes

Identity attributes are the most powerful and versatile tool at the disposal of the Dataspace Governance Authority to "design" the governance and the rules in the interactions between Dataspace participants. Some attributes are **built in** Simpl-Open (**Built-in = true**) and cannot be modified/removed.

Two important properties can be used in the definition of Identity attributes:

**Assignable**: if **true** means that any governance of a Participant that receives this identity attribute can assign it to any Tier 1 roles to then give it to its end users

**IsRight**: if **true** means that the identity attribute should be considered as a special centralised right. Here is the updated list of Identity Attributes that are used inside Simpl-Open:

| Human Readable Attribute Name | Identity Attribute Value | Descripti on | Built- in | Assig nable | IsRi ght | Id Compo nent | Compone nt &amp; Endpoint | Location of configurati on |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Human Readable Attribute Name | Identity Attribute Value | Descripti on | Built- in | Assig nable | IsRi ght | Id Compo nent | Compone nt &amp; Endpoint | Location of configurati on |
| Consume r | CONSUME R | Identity attribute used for tagging an end user able to act as a user of a data consume r participa nt (can start contract and transfer process) | true | true | fals e |  | Should be put intier2-gateway configurati on within GA agentas ABAC configurati on | tier1- gateway→ spring- configmap.y aml |
| Data Provider | DATA_PRO VIDER | Identity attribute used to tag the data provider | true | false | fals e |  | Should be put intier2-gateway configurati on within GA agentas ABAC configurati on | tier1- gateway→ spring- configmap.y aml |
| Applicati on Provider | APP_PROVI DER | Identity attribute used to tag the applicatio n provider | true | false | fals e |  | Should be put intier2-gateway configurati on within GA agentas ABAC configurati on | tier1- gateway→ spring- configmap.y aml |
| Infrastruc ture Provider | INFRA_PRO VIDER | Identity attribute used to tag the infrastruc ture provider | true | false | fals e |  | Should be put intier2-gateway configurati on within GA agentas ABAC configurati on | tier1- gateway→ spring- configmap.y aml |
| Data Provider Publisher | DATA_PRO VIDER_PUB LISHER | Identity attribute needed for publishin g Data Catalogu e | true | true | true |  | Should be put intier2-gateway configurati on within GA agentas ABAC configurati on | tier1- gateway→ spring- configmap.y aml |
| Applicati on Provider Publisher | APP_PROVI DER_PUBLI SHER | Identity attribute needed for publishin g Applicati on Catalogu e | true | true | true |  | Should be put intier2-gateway configurati on within GA agentas ABAC configurati on | tier1- gateway→ spring- configmap.y aml |
| Infrastruc ture Provider Publisher | INFRA_PRO VIDER_PUB LISHER | Identity attribute needed for publishin g Infrastruc ture | true | true | true |  | Should be put intier2-gateway configurati on within GA agentas ABAC configurati on | tier1- gateway→ spring- configmap.y aml |
| Data searcher | DATA_SEA RCHER | Identity Attribute s used for tagging an end user able to act only as a searcher in the catalogu e, but he can't start a contract negotiati on or transfer process | true | true | true |  | Should be put intier2-gateway configurati on within GA agentas ABAC configurati on | tier1- gateway→ spring- configmap.y aml |

Built-in identity attributes will be available by default in every Simpl-Open dataspace and cannot be modified by the Governance Authority. The Governance Authority can add custom (not built-in) identity attributes based on specific needs. For **example**, if a Governance Authority needs to define access levels to resources, they could introduce three new identity attributes such as:

| Human Readable Attribute Name | Identity Attribute Value | Description | Built-in | Assignable | IsRight |
| --- | --- | --- | --- | --- | --- |
| Human Readable Attribute Name | Identity Attribute Value | Description | Built-in | Assignable | IsRight |
| Basic Access Level | ACCESS_LEVEL_BAS IC | Basic Access Level | false | true | true |
| Medium Access Level | ACCESS_LEVEL_ME DIUM | Medium AccessLevel | false | true | true |
| Full Access Level | ACCESS_LEVEL_FUL L | Full Access Level | false | true | true |

##### Encryption

In mTLS (mutual Transport Layer Security) communication, **encryption of in-transit data** ensures that the information exchanged between a client and a server is protected from interception or tampering. This encryption is achieved through the following process:

1. **TLS Handshake**: Both the client and server initiate a TLS
    handshake, during which they exchange public keys and agree on
    encryption algorithms.

2. **Mutual Authentication**: Unlike regular TLS, in mTLS both the
    client and server authenticate each other by exchanging digital
    certificates, confirming the identity of both parties.

3. **Symmetric Encryption**: After authentication, a symmetric
    encryption key is established and used to encrypt all subsequent
    data transmitted between the client and server.

Through this process, **data in transit is securely encrypted**, preventing unauthorised access or modification, while ensuring that both the client and server are trusted entities.

##### Guaranteed Authenticity / Integrity

Supports the measures in place to ensure end-to-end data integrity, such that Simpl-Open agents can validate the authenticity of the delivered information.

This capability is achieved by implementing mTLS communication between agents, ensuring that communication can be established only between trusted and known participants from the Authority. The Governance Authority during the onboarding processes creates unique Identity Credentials for each participant of the Dataspace. Then the participant uses the credential during the mTLS communication.

##### Components

This section is dedicated to listing all components divided by Frontend FE and Backend BE

| Id Component | Component | Endpoints published on tier1-gateway | Endpoints published on tier2-gateway |
| --- | --- | --- | --- |
| Id Component | Component | Endpoints published on tier1-gateway | Endpoints published on tier2-gateway |
| IAA-IDPRO-FE | Identity provider FE | YES | NO |
| IAA-IDPRO-BE | Identity provider BE | YES | YES |
| IAA-SAP-FE | Security Attribute Provider FE | YES | NO |
| IAA-SAP-BE | Security Attribute Provider BE | YES | YES |
| IAA-ONB-FE | Onboarding FE | YES | NO |
| IAA-ONB-BE | Onboarding BE | YES | NO |
| IAA-U&amp;R-FE | User &amp; Roles FE | YES | NO |
| IAA-U&amp;R-BE | User &amp; Roles BE | YES | NO |
|  | xsfc-advsearch-be | YES | NO |
|  | simpl-edc | NO | YES |
|  | sd-creator-backend | YES | NO |
|  | xsfc-catalogue | NO | YES |
|  | catalogue-query-mapper | NO | YES |
|  | Infra. Deployment Script Management FE | YES | NO |

| Id Component | Component | Endpoints published on tier1-gateway | Endpoints published on tier2-gateway |
| --- | --- | --- | --- |
| Id Component | Component | Endpoints published on tier1-gateway | Endpoints published on tier2-gateway |
|  | Infra. Deployment Script Management BE | YES | NO |
|  |  |  |  |

###  16.2. <a name='Self-Descriptions'></a>Self-Descriptions

The metadata will be described as self-descriptions. These are described in this section.

In the sub-section Self-Description Tooling the tools to create self-descriptions are introduced and the flow of the different steps to be considered are visualised. The SD Schema Creator enables customised schemas for each Data Space. In Schema Definition Properties the proposed attributes any Simpl Data Space should utilise are enlisted. The Validation of Syntax and schema can be looked up in SD Tooling Syntax Validation & Schema Validation.

The structure of Self-Descriptions should be based on the [GAIA-X Trustframework](https://gaia-x.gitlab.io/policy-rules-committee/trust-framework/trust_anchors/)<sup>96</sup>.
There are already Gaia- X powered Data Spaces providing such an SD.
This way the created SD can be easily reused and be enhanced by the special requirements of each sectoral Data Space.

**<span class="underline">Base Entities and their relationship due to Gaia-X Trustframework</span>**

Data Offering:

1. <https://gaia-x.gitlab.io/policy-rules-committee/trust-framework/trust_anchors/>

| Simpl Attribute | Entity | Attribute | Cardinality | Mandatory / Recommended | Data Type | Constraint | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Unique identifier | service-offering | id | 1 | Mandatory | xsd:string |  | The id of the ServiceOffering. usually refering to a DID. Set automatically. |
| Name | service-offering | name | 1 | Mandatory | xsd:string | sh:maxLength 255 | A human readable name of the service offering |
| Description | service-offering | description | 1 | Mandatory | xsd:string | sh:maxLength 1000 | a short description of the service offering |
| Location of the dataset (e.g. URL, handle) | service-offering | serviceAccessPoint | 1 | Mandatory | xsd:anyURI | sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}([-a-zA-Z0-9@:%_\+.~#?&//=]*)" | a list of Service Access Point which can be an endpoint as a mean to access and interact with the resource |
| Keywords | service-offering | keywords | 0..16 | Recommended | xsd:string | sh:maxLength 50 | list of keywords |
| Language (of the metadata, like the title, description) | service-offering | inLanguage | 1 | Mandatory | xsd:string | sh:languageIn ("bg" "hr" "cs" "da" "nl" "en" "et" "fi" "fr" "de" "el" "hu" "ga" "it" "lv" "lt" "mt" "pl" "pt" "ro" "sk"  "sl" "es" "sv") | The language of the content or performance or used in an action. Please use one of the language codes from the IETF BCP 47 standard. See also availableLanguage. |
| Version |  |  |  |  | xsd:string |  | The version of the self-description. Technical property, set automatically. |
| Creation date |  |  |  |  | xsd:dateTimeStamp |  | The first onboarding date. Technical property, set automatically. |
| Last update date |  |  |  |  | xsd:dateTimeStamp |  | The last update date. Technical property, set automatically. |
| SD Schema |  |  |  |  | xsd:string |  | Reference to the used Schema ID (and version). Technical property, set automatically. |
| Data Provider | provider-information | providedBy | 1 | Mandatory | xsd:string | sh:maxLength 255 | Reference to Participant SD. To be Set automatically. |
| Contact point (who to contact in case of questions/issues) | provider-information | contact | 1 | Mandatory | xsd:string | sh:pattern "^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$" | email adress of the contact point |
| License | offering-price | license | 1..n | Mandatory | xsd:anyURI | sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}([-a-zA-Z0-9@:%_\+.~#?&//=]*)" sh:maxLength 255 | A list of SPDX identifiers or URL to document |
| Price Type |  | priceType |  | Recommended | xsd:string | sh:in("free" "commercial") | Link to price in the future. |
| Price (free, under cost) | offering-price | price | 1 | Mandatory | xsd:decimal | sh:minInclusive 0 |  |
| Currency |  | currency |  | Mandatory | xsd:string | sh:in("BGN" "EUR" "CZK" "DKK" "HUF" "PLN" "RON" "SEK" ) |  |
| Access policy (to define who can access the dataset) | service-policy | access-policy | 0..n | Recommended | xsd:string | sh:pattern ":,{\}[\]|(".*?")|('.*?')|[-\w.]+" | a list of policy expressed using a DSL (e.g., Rego or ODRL) (access control, throttling, usage, retention, …) |
| Usage policy (to define how a dataset can be used) | service-policy | usage-policy | 0..n | Recommended | xsd:string | sh:pattern ":,{\}[\]|(".*?")|('.*?')|[-\w.]+" | a list of policy expressed using a DSL (e.g., Rego or ODRL) (access control, throttling, usage, retention, …) |
| Compliance: Indicates compliance with relevant data protection regulations and standards. | service-policy | dataProtectionRegime | 0..n | Recommended | xsd:string | sh:pattern ":,{\}[\]|(".*?")|('.*?')|[-\w.]+" |  |
| Provenance | dataset-properties | producedBy | 1 | Recommended | xsd:anyURI | sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}([-a-zA-Z0-9@:%_\+.~#?&//=]*)" | a resolvable link to the participant self-description legally enabling the data usage |
| Format under which the data is distributed (e.g. csv, xml, …) | dataset-properties | format | 1 | Mandatory | xsd:string |  |  |
| Schema of the dataset, depends on the type of data for JSON it would be JSON Schema Description that states what fields the data has and the types. | dataset-properties | openAPI | 0..n | Recommended | xsd:anyURI | sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}([-a-zA-Z0-9@:%_\+.~#?&//=]*)" | URL of the OpenAPI documentation |
| Additional Information about the dataset |  | additionalInfo |  |  | xsd:anyURI | sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}([-a-zA-Z0-9@:%_\+.~#?&//=]*)" |  |
| Related datasets | dataset-properties | relatedDatasets | 0..n | Recommended | xsd:string |  |  |
| Target users | dataset-properties | targetUsers | 0..n | Recommended | xsd:string |  |  |
| Data Quality (to include metrics such as completeness, accuracy, timeliness and other) | dataset-properties | dataQuality | 0..n | Recommended | xsd:string |  |  |
| Encryption: Describes the encryption algorithms and keys used to secure the data. | dataset-properties | encryption | 0..1 | Recommended | xsd:string |  |  |
| Anonymisation/pseudonymisation: Indicates whether sensitive information has been anonymised or pseudonymised to protect privacy. | dataset-properties | anonymization | 0..1 | Recommended | xsd:string |  |  |
| Contract template | contract-template | contractTemplate | 1..n |  | xsd:string | sh:in ( "Contract Template 1" "Contract Template 2" "Contract Template 3" ) | Refering to an SD of a Contract Template |

1. <https://en.wikipedia.org/wiki/Service_Access_Point>

1. <http://tools.ietf.org/html/bcp47>

2. <https://schema.org/availableLanguage>

1. <https://github.com/spdx/license-list-data/tree/master/jsonld>

1. <https://github.com/OAI/OpenAPI-Specification/blob/3.1.0/versions/3.1.0.md>

**Infrastructure Offering:**
| Simpl Attribute | Entity | Attribute | Cardinality | Mandatory / Recommended | Data Type | Constraint | Comment |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Resource Type | infrastructure-properties |  | 1 | Mandatory | xsd:string | sh:in("vm" "container" "block_storage" "object_storage" "relational_db" "document_db") |  |
| Region and availability zone | infrastructure-properties |  | 1..n | Mandatory | xsd:string | sh:in("eu-west-1" "eu-west-2" "eu-west-3" "eu-central-1" "eu-north-1" "eu-south-1" "eu-south-2") |  |
| Size and capacity | infrastructure-properties |  | 0..1 | Recommended | xsd:string | sh:pattern "\d+(\.\d+)?\s?(B|KB|MB|GB|TB|PB|EB|ZB|YB)" |  |
| Operating system and image | infrastructure-properties |  | 0..1 | Mandatory | xsd:string |  |  |
| Network configuration | infrastructure-properties |  | 0..1 | Recommended | xsd:string |  |  |
| Security settings (access control, security groups/firewalls, encryption) | infrastructure-properties |  | 0..1 | Mandatory | xsd:string |  |  |
| Instance type | infrastructure-properties |  | 0.1 | Mandatory | xsd:string |  |  |
| Storage type | infrastructure-properties |  | 0.1 | Mandatory | xsd:string |  |  |
| Backup and redundancy | infrastructure-properties |  | 0..1 | Recommended | xsd:string | sh:in("full-backup" "incremental-backup" "differential-backup") |  |
| Scalability options | infrastructure-properties |  | 0..1 | Recommended | xsd:string | sh:in("dynamic-scaling" "scheduled-scaling", "sharding") |  |
| Monitoring and logging | infrastructure-properties |  | 0..1 | Recommended | xsd:string |  |  |
| Tags and metadata | infrastructure-properties | keywords | 0..16 | Recommended | xsd:string | sh:maxLength 50 |  |
| External Url | infrastructure-properties |  | 1 | Mandatory | xsd:string | sh:maxLength 255 |  |
| Deployment script ID  | infrastructure-properties |  | 0.1 | Mandatory | xsd:string |  |  |

**termsAndCondition structure (defined by Gaia-X Trustframework)**

| Attribute | Cardinality | DataType | Comment |
| --- | --- | --- | --- |
| Attribute | Cardinality | DataType | Comment |
| URL | 1 | xsd:string | a resolvable link to document |
| hash | 1 | xsd:string | SHA256 of the above document |

**dataAccountExport structure (defined by Gaia-X Trustframework)**

The purpose is to enable the participant ordering the service to assess the feasibility to export its personal and non-personal data out of the service.

This export shall cover account data e.g., account holder’s billing information, information on the PII held - but also data provided previously to the service by the user.

| Attribute | Cardinality | DataType | Comment |
| --- | --- | --- | --- |
| Attribute | Cardinality | DataType | Comment |
| requestType | 1 | xsd:string | the mean to request dataretrieval: API , email , webform , unregisteredLetter , registe redLetter , supportCenter |
| accessType | 1 | xsd:string | type of data support: digital , ph ysical |
| formatType | 1 | xsd:string | type of Media Types (formerly known as MIME types) as defined bythe IANA102. |

####  16.2.1. <a name='QualityRules'></a>Quality Rules

Currently, only *mandatory quality rules* are supported. A Quality Score can only be calculated for recommended quality rules thus this will also not be supported.

*Mandatory quality rules are always* enforced during the creation of a Self-Description (SD) for an offering, to ensure the data quality of the SD. A resource provider is not able to publish an SD that is not complying with the mandatory quality rules.

##### Quality Rule Formalisation

Quality rules are defined in the schema of the self-description (which are semantic RDF Graphs) and allow to express data types, constraints and conditions on those RDF Graphs. Thus, SHACL (Shape Constraint Language) Constraints are intended to be used as the formal notation to express quality rules.

The quality rules that can be defined for an SD property can be based on the data type and/or on a SHACL constraint. Example of Constraints:

- Minimum or maximum length of a string value

- Value Ranges for Numbers

- Non-Negative Numbers

- Regular Expressions (Patterns)

- List of allowed values

- Constraints based on other properties

1. <https://www.iana.org/assignments/media-types/media-types.xhtml>

**<span class="underline">Data Model (initial)</span>**

To define the quality rules, there are three basic entities:

- Quality Rule: The (mandatory) quality rule. It is uniquely defined
    by an id and contains a textual description of the rule in clear
    text;

- Rule Template: The template for the formal definition of the rule.
    It contains besides the ID a field with SHACL template that is
    parameterised. The number of parameters and their type is defined in
    a parameter\_schema, i.e., JSON Blob with the parameter and data
    types;

- Quality Dimension: The quality dimension used to group the quality
    rule for instance FAIR as an example.

Each Quality Rule has exactly one Dimension and one Rule Template associated. The template\_assoc also contains the concrete parameterisation for the rule template.

![](./media/image126.png)

**<span class="underline">Score Calculation</span>**

The score is calculated by dimension.

![](./media/image127.jpeg)

The kronecker-delta is 1 if the quality rule r is fulfilled for the self-description s, else 0.

The score for a self-description s and quality dimension d is calculated by the sum over all the Quality rules r for the Dimension d (R\_d) multiplied by their weight w. This is then normalised by the sum of all weights for the dimension. Because a value between 0-100 is desired instead of between 0-1, it is multiplied by 100.

A self-description is valid exactly if, for all quality dimension the score is greater than the specified threshold

(min\_score).

**<span class="underline">Calculation Process</span>**

The calculation of the score (and the validation of the rules) is done during the publication of the self- description **s** in the query mapper. First, all the active quality rules are retrieved from the database (with the associated SHACL template). All the rules are looped over and validated against the self-description **s.** The results are added to the quality report for **s**. After all the rules are processed, all the quality dimensions **d** are iterated over. For each dimension the score is calculated.

Next, it is checked whether all the mandatory rules are fulfilled and if the score for each dimension is above the defined threshold. If this is not the case, the publication is aborted, and the quality report is returned to the provider. Else, the publication continues, and the quality report is returned to the provider.

![](./media/image128.png)

####  16.2.2. <a name='Self-DescriptionTooling'></a>Self-Description Tooling

The self-description tooling consists of four different components that are all in their respective repositories:

1. **SD Schema Creator:** [<span class="underline">SD Schemas</span>](<https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas>)<sup>103</sup>

This component creates the schemas that describe the form and content of the self-description. It is used by the Governance Authority to set the standard for the Self-Description. Technically it is done by a set of configuration files in the form of YAML-Documents. Those files are verified and transformed into an ontology and SHACL Constraints that are used by the other components to create the wizards. The component is written in Python, and at least the YAML configuration needs to be adjusted for Simpl-Open.

1. **SD Creation Wizard API:** [SD Creation Wizard API](<https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-api>)<sup>104</sup>

The main API project. Transform the SHACL-shapes from the SD Schema Creator into JSON forms

that are used by the frontend to allow the provider to write new Self-Descriptions.

1. **SD Creation Wizard Frontend:** [SD Creation Wizard Frontend](<https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-frontend>)<sup>105</sup>

Frontend with the forms for the provider to create Self-Descriptions.
Written in Angular and NodeJS. The result is an SD in the form of a JSON-LD document that can be uploaded to the catalogue.

1. <https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas>

2. <https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-api>

3. <https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-frontend>

<!-- -->

1. **SD Validation API:** [SD Validation API](<https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-validation-api>)<sup>106</sup>

Validation of the Self-Description against SHACL files. Might be used for the Quality Rule Validation. Written in Java.

![](./media/image129.jpeg)

##### SD Schema Creator

**<span class="underline">Background</span>**

Self-Description in the context of DATA/APP are documents that describe the service offering (either Data, Application, or Infrastructure). The Schema of the Self-Description defines the format of the Self-Description,

i.e. it is a description about what are the fields for the self-description, their data types and if they are mandatory or not.

Component Self-Description Schema Creator:

The Schema-Framework is a component that is able to generate the self-description schemas from configuration files. The idea is that from a simple configuration the schemas are generated and later used by the provider to write the self-description.

It should include validation of the schema files (syntax and semantic).

The basis of the implementation is the repository from Gaia-X Context [sd-schemas](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas/-/tree/main?ref_type=heads)<sup>107</sup>

1. <https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-validation-api>

2. <https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas/-/tree/main?ref_type=heads>

**<span class="underline">Context View</span>**

The main actor in the SD Schema Creator is the Data Governance Authority. They can configure the schema by changing the yaml files that define how the schemas for the different services should look like.

![](./media/image130.png)

**<span class="underline">Component View</span>**

The input of the system is the SD Schema Configuration, the file uses the LinkML data model and is serialised as a YAML document. After the configuration is changed the process is triggered that first checks the syntax and the semantic. After the validation the configuration files are transformed into two different files that describe the semantic. One is an ontology, i.e. a formal representation of the knowledge which is used as a vocabulary for the SD Tool. The other are constraints in the form of SHACL-Shapes that are used as a template to build the forms in the SD Tool. Both semantic files are serialised as Turtle-files.

![](./media/image131.png)

***Syntax Validation***

For YAML files there exist currently no standard for schema validation. To this end, the SD Schema Description is transformed into a JSON Serialisation and a JSON-Schema Description is used for the syntax validation. This JSON-Schema is written by the Data Governance Authority.

![](./media/image132.png)

***Semantic Validation***

The Semantic Validation uses a Python script which reads some configuration and guidelines (for instance which fields are mandatory in the schema).

![](./media/image133.png)

**<span class="underline">Runtime View</span>**

For the current release, the system is simply deployed as a GitLab repository. A GitLab CI Pipeline starts if the configuration is changed by the data governance authority and generates new files. If the Data Provider starts the SD Tool, the SD-Tool pulls from the repository the current SHACL Constraints and Ontology.

![](./media/image134.png)

##### SD Tooling Syntax Validation & Schema Validation

**<span class="underline">Vocabulary, Schema and Self-Descriptions</span>**

![](./media/image135.png)

The vocabulary is a formal description of an ontology, representing knowledge and relationships between the terminologies, containing inference and integrity rules for reasoning.

A schema is describing a data object with constraints on the content, structure and meaning of a graph. These conditions may constrain the number of values that a property may have, the type of values, numeric ranges, string matching patterns or logical combinations of constraints.

The Self-Description is an instance of a schema object, meaning that values are assigned to the properties.

**<span class="underline">Syntax Validation</span>**

**Syntax Validation** during the process of creating the SD comprises the following:

- Formatting: Check if the file is malformed (e.g. missing brackets
    etc.);

- Data Types: Check for the correctly applied values according to data
    types. Allowed data Types according to
    [dataTypeAbbreviation.yaml](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas/-/blob/main/single-point-of-truth/yaml/validation/trusted-cloud/dataTypeAbbreviation.yaml?ref_type=heads)<sup>108</sup>.

The syntax validation for data types in the SD Frontend is based on the schema definition, which is the single point of truth.

1. [https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas/-/blob/main/single-point-of-truth/yaml/validation/trusted-cloud/dataTypeAbbreviation.yaml?ref\_type=heads](<https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas/-/blob/main/single-point-of-truth/yaml/validation/trusted-cloud/dataTypeAbbreviation.yaml?ref_type=heads>)

The Syntax validation on the provider node is based on the schemas that are imposed by Simpl and are intended to guide the user to provide an error free Self-Description.

The Syntax validation on the Governance Authority Node ensures that only valid Self-Descriptions will be published to the catalogue.

**<span class="underline">Allowed Data Types</span>**

```xsd
xsd:string: 'http://www.w3.org/2001/XMLSchema#string'
xsd:boolean: 'http://www.w3.org/2001/XMLSchema#boolean'
xsd:decimal: 'http://www.w3.org/2001/XMLSchema#decimal'
xsd:float: 'http://www.w3.org/2001/XMLSchema#float'
xsd:double: 'http://www.w3.org/2001/XMLSchema#double'
xsd:duration: 'http://www.w3.org/2001/XMLSchema#duration'
xsd:dateTime: 'http://www.w3.org/2001/XMLSchema#dateTime'
xsd:time: 'http://www.w3.org/2001/XMLSchema#time'
xsd:date: 'http://www.w3.org/2001/XMLSchema#date'
xsd:gYearMonth: 'http://www.w3.org/2001/XMLSchema#gYearMonth'
xsd:Day: 'http://www.w3.org/2001/XMLSchema#Day'
xsd:hexBinary: 'http://www.w3.org/2001/XMLSchema#hexBinary'
xsd:base64Binary: 'http://www.w3.org/2001/XMLSchema#base64Binary'
xsd:anyURI: 'http://www.w3.org/2001/XMLSchema#anyURI'
xsd:QName: 'http://www.w3.org/2001/XMLSchema#QName'
xsd:NOTATION: 'http://www.w3.org/2001/XMLSchema#NOTATION'
xsd:dateTimeStamp: 'http://www.w3.org/2001/XMLSchema#dateTimeStamp'
xsd:enum: 'http://www.w3.org/2001/XMLSchema#enum'
xsd:integer: 'http://www.w3.org/2001/XMLSchema#integer'
xsd:address: 'http://www.w3.org/2001/XMLSchema#address'
xsd:nonNegativeNumber: 'http://www.w3.org/2001/XMLSchema#nonNegativeNumber'
did:example: 'https://www.w3.org/TR/did-core/#example'
dct:location: 'http://dublincore.org/usage/terms/history/#Location-001'
trusted-cloud:meaningfulString: 'class-placeholder-fromdataTypeAbbreviation.yaml'
```

**<span class="underline">Semantic Validation</span>**

**Semantic Validation** during the process of creating the SD comprises:

- the verification of property patterns;

- data ranges;

- other constraints;

- the cardinality of the properties;

- the ontology/vocabulary compliance.

Examples:

- Value Ranges;

- Length;

- Pattern;

- Value Comparison;

- Memberships;

- Logical.

<span id="Policies" class="anchor"></span>Constraints can be defined according to [Shapes Constraint Language](https://www.w3.org/TR/shacl/#property-shapes)<sup>109</sup>

###  16.3. <a name='Policies'></a>Policies

For this context, both access and usage policies for resources (Data, Application, or Infrastructure) are defined.

The below definition of the Data Space Support Center is followed:

- *Access Rules/Policy: define whether access to a resource is allowed
    or not.*

- *Usage Rules/Policy: define how a resource might or may not be
    used.*

*Access control policies control the authorisation to access specific data while the data rights owner retains direct control over the data.
Usage policies, including consent, regulate the permissible actions and behaviours related to the utilisation of the accessed data, which means keeping control of data even after the items have left the trust boundaries of the data owner.* Policies can only be enforced when technically feasible, otherwise only legal enforcement is possible

[https://dssc.eu/space/BVE/357075567/Access+%26+Usage+Policies+Enforcement\#Data-Space-Registry](https://dssc.eu/space/BVE/357075567/Access%2B%26%2BUsage%2BPolicies%2BEnforcement#Data-Space-Registry)

Following this definition the access policies are checked before the provider gives (at least partial) control over to the consumer. The usage policies describe the behaviour after the consumer has access to the resource (Data, Application or Infrastructure).

**<span class="underline">Policy Language</span>**

A formal and machine-readable way to express and enforce the policies is needed. Open Digital Rights [Language (ODRL) is intended to be used to write both access and usage policies. https://www.w3.org/TR/ odrl-model/](https://www.w3.org/TR/odrl-model/)

The key components of ODRL are:

Here are the key components of an ODRL usage policy:

1. **Asset**: The digital content or service to which the policy applies;

2. **Permissions**: Actions that are allowed with respect to the asset (e.g., read, download);

3. **Prohibitions**: Actions that are explicitly forbidden;

4. **Constraints**: Conditions or limitations that must be met for the permissions to apply (e.g., time restrictions);

5. **Duties**: Obligations that must be fulfilled by the user in order to exercise a permission (e.g., attribution, payment).

Different ways exist to serialise the ODRL expressions, and JSON-LD is intended to be used for this part.

```json
{
  "@context": "http://www.w3.org/ns/odrl.jsonld",
  "@type": "Policy",
  "uid": "http://example.com/policy/123",
  "profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",
  "permission": [
    {
      "target": "http://example.com/asset/image123",
      "action": "http://www.w3.org/ns/odrl/2/distribute",
      "constraint": [
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/purpose",
          "operator": "http://www.w3.org/ns/odrl/2/eq",
          "rightOperand": "http://www.example.com/vocab#nonCommercial"
        },
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/payAmount",
          "operator": "http://www.w3.org/ns/odrl/2/eq",
          "rightOperand": "0"
        }
      ],
      "duty": [
        {
          "action": "http://www.w3.org/ns/odrl/2/attribution"
        }
      ]
    }
  ],
  "prohibition": [
    {
      "target": "http://example.com/asset/image123",
      "action": "http://www.w3.org/ns/odrl/2/modify"
    }
  ]
}
```

1. <https://www.w3.org/TR/shacl/#property-shapes>

**<span class="underline">Access Policy</span>**

Here is an example of an access policy for a dataset provided by a data provider. The policy will specify who can access the data, under which conditions, and for how long.

Scenario:

- The dataset contains research data that can be accessed by different
    roles:

  - Researchers: Full access to the data for analysis;

  - Students: Limited access to anonymised data for study purposes;

  - External partners: Access to aggregated data for collaboration
        purposes.

- The access is granted for a specific period;

- The access is granted only for the geographic location of the EU.

Different datasets for the full data, anonymised data and aggregated data are used.

```json
{
  "@context": "http://www.w3.org/ns/odrl.jsonld",
  "@type": "Policy",
  "uid": "http://example.com/policy/123",
  "profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",
  "target": "http://example.com/dataset/research123",
  "assigner": {
    "uid": "http://example.com/provider/dataProvider001",
    "role": "http://www.w3.org/ns/odrl/2/assigner"
  },
  "permission": [
    {
      "assignee": {
        "uid": "SECURITY_ATTRIBUTE",
        "role": "http://www.w3.org/ns/odrl/2/assignee"
      },
      "action": [
        { "name": "http://www.w3.org/ns/odrl/2/read" }
      ],
      "target": "http://example.com/dataset/research123/aggregated",
      "constraint": [
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/dateTime",
          "operator": "http://www.w3.org/ns/odrl/2/leq",
          "rightOperand": "2024-12-31T23:59:59"
        },
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/dateTime",
          "operator": "http://www.w3.org/ns/odrl/2/geq",
          "rightOperand": "2024-01-01T00:00:00"
        },
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/spatial",
          "operator": "http://www.w3.org/ns/odrl/2/eq",
          "rightOperand": "http://www.geonames.org/external-partner-location"
        }
      ]
    }
  ]
}
```

**<span class="underline">Minimal Access Policy</span>**

For the the current release, access policies with limited expressive power are planned to be supported. It is possible to define two different actions

- <http://www.w3.org/ns/odrl/2/>**read**: the attribute holder is able
    to search for the dataset/application/ infrastructure;

- <http://www.w3.org/ns/odrl/2/>**use**: The attribute holder can
    consume the dataset/application/

infrastructure.

while **use** implies **read**.

Date time constraints are planned to be supported for specifying when the policy should be valid.

{RESSOURCE_URI}, {POLICY_URI}, {PROVIDER_URI} are later automatically replaced with the correct URI.

{SECURITY_ATTRIBUTE_URI} need to be specified but documentation with the available URI is provided, as well as the action (read for searching and use for consumption, which implies read)

```json
{
  "@context": "http://www.w3.org/ns/odrl.jsonld",
  "@type": "Policy",
  "uid": "{POLICY_URI}",
  "profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",
  "target": "{RESSOURCE_URI}",
  "assigner": {
    "uid": "{PROVIDER_URI}",
    "role": "http://www.w3.org/ns/odrl/2/assigner"
  },
  "permission": [
    {
      "assignee": {
        "uid": "{SECURITY_ATTRIBUTE_URI}",
        "role": "http://www.w3.org/ns/odrl/2/assignee"
      },
      "action": [
        { "name": "http://www.w3.org/ns/odrl/2/{read/use}" }
      ],
      "target": "{RESSOURCE_URI}",
      "constraint": [
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/dateTime",
          "operator": "http://www.w3.org/ns/odrl/2/leq",
          "rightOperand": "2024-12-31T23:59:59"
        },
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/dateTime",
          "operator": "http://www.w3.org/ns/odrl/2/geq",
          "rightOperand": "2024-01-01T00:00:00"
        }
      ]
    }
  ]
}
```

1. API to get all available attributes with description about the
    semantic. When will this be available, and can static get list so
    the development can start.

    1. Prioritises before the MTLS;

    2. Availability not clear;

    3. Provide a static list.

2. API to get the attributes of the searching consumer. For the use of
    filtering the results of the catalogue search:

    1. over the public key;

    2. from the JWT, attributes are in the payload.

3. How to get Provider ID? While you use self-description? Is it
    somehow possible to get the ID of the provider from an API to add
    this information to the Self-description:

    1. unique id of the agent is the public key, from the vault
        (HashiCorp/OCM) or the public endpoint;

    2. self-description in long run of the participants.

4. Map Policy to ABAC (who is doing it?):

    1. ABAC only for first layer;

    2. Second Layer with policy evaluation in EDC.

![](./media/image136.png)

**<span class="underline">Usage Policy</span>**

[The IDS Usage Control Language is based on ODRL: https://international-data-spaces-association.github.io/ DataspaceConnector/Documentation/v5/UsageControl](https://international-data-spaces-association.github.io/DataspaceConnector/Documentation/v5/UsageControl)

The Usage Policy is part of the usage contract, as well as the Self-Description. It contains permissions, prohibitions and obligations.

Usage Policy Examples:

***Allow the Usage of the Data***

```json
{
  "@context": "http://www.w3.org/ns/odrl.jsonld",
  "@type": "Policy",
  "uid": "http://example.com/policy/usage/UsagePolicy001",
  "profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",
  "target": "http://example.com/dataset/TestData001",
  "action": "http://www.w3.org/ns/odrl/2/use",
  "assigner": {
    "uid": "http://example.com/provider/dataProvider001",
    "role": "http://www.w3.org/ns/odrl/2/assigner"
  },
  "permission": [
    {
      "assignee": {
        "uid": "http://example.com/roles/dataConsumer001",
        "role": "http://www.w3.org/ns/odrl/2/assignee"
      }
    }
  ]
}
```

***Use Data and Delete it After***

```json
{
  "@context": "http://www.w3.org/ns/odrl.jsonld",
  "@type": "Policy",
  "uid": "http://example.com/policy/usage/UsagePolicy001",
  "profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",
  "target": "http://example.com/dataset/TestData001",
  "action": "http://www.w3.org/ns/odrl/2/use",
  "assigner": {
    "uid": "http://example.com/provider/dataProvider001",
    "role": "http://www.w3.org/ns/odrl/2/assigner"
  },
  "permission": [
    {
      "assignee": {
        "uid": "http://example.com/roles/consumer001",
        "role": "http://www.w3.org/ns/odrl/2/assignee"
      }
    }
  ],
"constraint": [
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/deletion",
          "operator": "http://www.w3.org/ns/odrl/2/eq",
          "rightOperand": "after_use"
        }
    ]
}
```

***Restricted Number of Usages***

```json
{
  "@context": "http://www.w3.org/ns/odrl.jsonld",
  "@type": "Policy",
  "uid": "http://example.com/policy/usage/UsagePolicy001",
  "profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",
  "target": "http://example.com/dataset/TestData001",
  "action": "http://www.w3.org/ns/odrl/2/use",
  "assigner": {
    "uid": "http://example.com/provider/dataProvider001",
    "role": "http://www.w3.org/ns/odrl/2/assigner"
  },
  "permission": [
    {
      "assignee": {
        "uid": "http://example.com/roles/consumer001",
        "role": "http://www.w3.org/ns/odrl/2/assignee"
      }
    }
  ],
"constraint": [
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/count",
          "operator": "http://www.w3.org/ns/odrl/2/lteq",
          "rightOperand": "10"
        }
    ]
 }
```

***Duration-restricted Data Usage***

```json
{
  "@context": "http://www.w3.org/ns/odrl.jsonld",
  "@type": "Policy",
  "uid": "http://example.com/policy/usage/UsagePolicy001",
  "profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",
  "target": "http://example.com/dataset/TestData001",
  "action": "http://www.w3.org/ns/odrl/2/use",
  "assigner": {
    "uid": "http://example.com/provider/dataProvider001",
    "role": "http://www.w3.org/ns/odrl/2/assigner"
  },
  "permission": [
    {
      "assignee": {
        "uid": "http://example.com/roles/consumer001",
        "role": "http://www.w3.org/ns/odrl/2/assignee"
      }
    }
  ],
"constraint": [
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/dateTime",
          "operator": "http://www.w3.org/ns/odrl/2/leq",
          "rightOperand": "2024-12-31T23:59:59"
        },
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/dateTime",
          "operator": "http://www.w3.org/ns/odrl/2/geq",
          "rightOperand": "2024-01-01T00:00:00"
        }
      ]
}
```

***Extended Scenario***

```json
{
  "@context": "http://www.w3.org/ns/odrl.jsonld",
  "@type": "Policy",
  "uid": "http://example.com/policy/usage/001",
  "profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",
  "target": "http://example.com/dataset/health_research123",
  "assigner": {
    "uid": "http://example.com/provider/dataProvider001",
    "role": "http://www.w3.org/ns/odrl/2/assigner"
  },
  "permission": [
    {
      "assignee": {
        "uid": "http://example.com/roles/researcher",
        "role": "http://www.w3.org/ns/odrl/2/assignee"
      },
      "action": [
        { "name": "http://www.w3.org/ns/odrl/2/use" }
      ],
      "constraint": [
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/purpose",
          "operator": "http://www.w3.org/ns/odrl/2/eq",
          "rightOperand": "http://example.com/purpose/academic_research"
        },
        {
          "leftOperand": "http://www.w3.org/ns/odrl/2/deletion",
          "operator": "http://www.w3.org/ns/odrl/2/eq",
          "rightOperand": "after_use"
        }
      ]
    }
  ]
}
```

Another example of an extended usage policy for a dataset provided by a data provider. The policy will specify how a resource can be used once the access has been granted.

A dataset contains sensitive health research data. The data provider wants to ensure that this data is used responsibly and in compliance with specific guidelines. The usage policy specifies the following:

1. The data can only be used for academic research purposes;

2. The data cannot be shared with third parties;

3. The data must be deleted after the research project is completed;

4. The data usage is monitored, and any breach of the policy will result in revocation of access.

**<span class="underline">Policy Enforcement</span>**

![](./media/image137.png)

###  16.4. <a name='FederatedCatalogue'></a>Federated Catalogue

Simpl is using the [XFSC Federated Catalogue](https://gitlab.eclipse.org/eclipse/xfsc/cat)<sup>110</sup> as a Catalogue for Data, Apps and Infrastructure (see [architecture document of XFSC Federated Catalogue](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html)<sup>111</sup>).

The Federated Catalogue is not a monolithic application. It consists of multiple components, to reuse existing technology and to allow scaling. Those components can be deployed individually (see section Deployment View).

![](./media/05_catalogue_components_high_level.png)

The components are:

| Name | Responsibility |
| --- | --- |
| Catalogue | Main component, implementing the core catalogue functionality. |
| Authentication | External component implementing the authentication flow and user management. |
| Graph-DB | Graph database, holding all claims contained in active Self- Descriptions. The Graph database is responsible for executing semantic search queries. |
| File Store | The File store is a blob storage. It holds the Self-Description files and the files for the Schemas. This includes historical versions of the Self-Descriptions and Schemas. |
| Metadata Store | Store for metadata on the Self-Descriptions and Schemas stored in the File Store. |

The architecture of the core component is described in the next sections.

####  16.4.1. <a name='Authentication'></a>Authentication

The authentication component is responsible for authenticating users.
This is not a central component of the catalogue, as it will be implemented by Lot 1 "Authentication & Authorisation" of the GXFS-DE project. For the catalogue implementation, a mock integration is shown, using common, off the shelf software that implements the OpenID Connect standard\[[14](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_14)112\].

The responsibilities of the authentication components are:

1. <https://gitlab.eclipse.org/eclipse/xfsc/cat>

2. <https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html>

3. [https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html\#\_footnotedef\_14](<https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_14>)

- Storage of Users;

- Storage of user roles for a Participant.

A user belongs to only one Participant, on whose behalf he or she acts (see specification section 2.4 for more details).

For the implementation, Keycloak will be used. It is widely used and also part of the implementation of other lots. Therefore, this integration of different lots is simplified. The user will get a JSON Web Token (JWT\[[15](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_15)113\]) with user claims and authorities, which is used to authenticate requests to the catalogue REST API.

An alternative implementation would be Lissi\[[16](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_16)114\].
It is not further considered, as it is not as mature as Keycloak.

####  16.4.2. <a name='Graphdatabase'></a>Graph database

The graph database holds the claims of verified, active Self-Descriptions. Claims of Self-Descriptions that fail the verification are not added to the graph database. Claims of Deprecated, Expired or Revoked Self- Descriptions will be deleted from the Graph database.

The Graph Database can be considered as a kind of search index. The single source of truth is the active Self-Descriptions, stored in the File Store. This means at any point in time the Graph database can be rebuilt from scratch by reimporting the claims of the Self-Descriptions. This allows the following:

1. **Backup**: An explicit backup of the Graph database is not needed.
    Backing up the Self-Description files (located in the File Storage)
    and the metadata (located in the Metadata Store) is sufficient to
    allow the rebuild of the Graph Database;

2. **Scalability**: Querying the Graph database might be the most
    critical part regarding performance. Therefore, the Graph Database
    can be replicated in the future by multiple, independent instances.
    Since there are no strict consistency requirements, changes in the
    Graph can be applied independently. In the control flow, all write
    operations on Self-Descriptions pass the Metadata Store. Therefore,
    the consistency can be enforced by that database.

Generically returning the Self-Description files containing claims that influence query response is not possible. To get the relevant Self-Description files, the query to the Graph Database can be formulated to return the Gaia-X entity that is the *credentialSubject* of a Verifiable Credential. Then this can be used as a filter for the Self-Description endpoint, to download the Self-Description file.

Neo4j is used as implementation of the Graph database.

1. [https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html\#\_footnotedef\_15](<https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_15>)

2. [https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html\#\_footnotedef\_16](<https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_16>)

3. [https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html\#\_footnotedef\_17](<https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_17>)

####  16.4.3. <a name='FileStore'></a>File Store

The File Store is responsible to persist all file-based content submitted to the catalogue. These are Self- Descriptions and Schemas.

For the sake of simplicity, a folder in the file system is used as a file store. For future scalability the file store can be simply realised using an Object Storage or Database.

####  16.4.4. <a name='MetadataStore'></a>Metadata Store

In the Metadata Store persists the metadata for the elements (Self-Descriptions, Schemas and Trust Anchors). It allows to efficiently identify the relevant files in the file storage, to process the incoming requests.

It is realised as relational database (e.g., PostgreSQL or MariaDB).
Since all write requests are handled by the database, the transactional functionality guarantees the consistency of the data.

Todo: include the sections in our Wiki

- [Federated Catalogue - Verification of self-description
    \[WiP\]](https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=18547488)<sup>117118</sup>

- [Architecture
    Decisions](https://confluence.simplprogramme.eu/display/SIMPL/Architecture%2BDecisions)<sup>119120</sup>

###  16.5. <a name='Contract'></a>Contract

The state machine for a Contract Negotiation is visualised in the figure below:

![](./media/contract_negotiation_state_machine.png)

Transitions marked with "C" indicate a message sent by the [Consumer](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#consumer)<sup>121</sup>, transitions marked with "P" indicate a [Provider](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#provider)<sup>122</sup> message. Terminal states are final; the state machine may not transition to another state. A new CN may be initiated if, for instance, the CN entered the state due to a network issue. The associated message types to switch into the mentioned states are denoted in the bottom part of each status box. For further information refer to the specification section [contract negotiation protocol](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol)<sup>123</sup>.

After successful contract negotiation the Transfer Process can be invoked via the data plane. The state machine for the transfer process is shown in the diagram below:

![](./media/image140.png)

1. [https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html\#\_footnotedef\_18](<https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_18>)

2. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=18547488>

3. <https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=18547488>

4. [https://confluence.simplprogramme.eu/display/SIMPL/Architecture+Decisions](https://confluence.simplprogramme.eu/display/SIMPL/Architecture%2BDecisions)

5. [https://confluence.simplprogramme.eu/display/SIMPL/Architecture+Decisions](https://confluence.simplprogramme.eu/display/SIMPL/Architecture%2BDecisions)

6. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#consumer>

7. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#provider>

Any implementation of Eclipse Dataspace Protocol must implement the state machines shown above where respective contract messages respectively Transfer messages induces switching of states.

In the EDC connector the IDS Dataspace protocol is implemented. Via State Transition Functions any specific [actions can be triggered like invoking consent or contract managers. This is described in Contract Negotiation Architecture<sup>124</sup>.](https://github.com/eclipse-edc/Connector/blob/main/docs/developer/ids-dataspace-protocol/contract-negotiation-architecture.md)

**<span class="underline">Steps to be done for Contract Negotiations:</span>**

Pre-requisites a provider has to do to publish a service offered at a connector (using a provider connector):

1. Create an Asset on the provider side;

2. Create a Policy on the provider side;

3. Create a Contract definition on the provider side.

<!-- -->

1. [https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol](<https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol>)

2. <https://github.com/eclipse-edc/Connector/blob/main/docs/developer/ids-dataspace-protocol/contract-negotiation-architecture.md>

Steps to be done on the consumer side to request a service offer from a connector (using a consumer connector):

1. How to fetch catalogue on the consumer side;

2. Negotiate a contract on the consumer side;

3. Getting the contract agreement id.

These steps are described in [Transfer-01-negotation](https://github.com/eclipse-edc/Samples/tree/main/transfer/transfer-01-negotiation)<sup>125</sup>.

After successful negotiation process the transfer process can be started.

###  16.6. <a name='InfrastructureProvisioning'></a>Infrastructure Provisioning

In the first step, the Infrastructure Provider (or APP/Data Providers, upon their need) can use the Deployment

Script Management UI (and/or API) to add their deployment scripts.

These scripts are either Crossplane or Terraform configuration files, that at the time of execution, will:

1. Provision the infrastructure resources (VM, Container or Storage);

2. Deploy Applications over the infrastructure resources (using Cloud-init, and if needed);

3. Load data sets or images on the infrastructure resource (using Cloud-init, and if needed).

After adding the deployment script (via the available UI or the API), the DeploymentScriptID, which is a unique

ID for that deployment script will be returned to the provider.

In the second step, at the time of creating infrastructure offerings (or bundles of app/data + infrastructure, as it would be required for use cases explained in BP 09A and BP 09B), the DeploymentScriptID is being added to the Self-Description (SD).

In the third step, when the offer has been selected and successfully contracted, the Infrastructure Provisioner API (the same API that handles the addition/removal and modifications of the Deployment Scripts in step 1) is being called (currently via the Data Space Connector Extension), and the DeploymentScriptID will be passed to that API for execution.

Therefore, that DeploymentScriptID is being validated, and if the validation is successful, the deployment script will be fetched from the storage and executed. The infrastructure Provisioner Module will (as explained above):

1. Provision the infrastructure resources (VM, Container or Storage).;

2. Deploy Applications over the infrastructure resources (using Cloud-init, at the time of first boot of the instance);

3. Load data sets or images on the infrastructure resource (using Cloud-init, at the time of first boot of the instance).

And will share back the access data with the consumer. Currently and at the time of writing this document, the access information and credentials are being shared in form of an email, but in the future wallet solutions are planned to be used.

The communication between the triggering module and the infrastructure provisioner is done via a message broker, to keep the process asynchronous.

1. <https://github.com/eclipse-edc/Samples/tree/main/transfer/transfer-01-negotiation>

###  16.7. <a name='DataSharing'></a>Data Sharing

[The data sharing between two participant agents is done via two connectors based on Eclipse Dataspace Protocol<sup>126</sup> relying on the](https://projects.eclipse.org/proposals/eclipse-dataspace-protocol) [IDSA Dataspace Protocol](https://github.com/International-Data-Spaces-Association/ids-specification)[<sup>127</sup>).
Dataspace protocol is divided into two parts: First](https://projects.eclipse.org/proposals/eclipse-dataspace-protocol) Contract Negotiation has to be invoked and after successful negotiation the Transfer process can be invoked. Contract Negotiation is done via [contract negotiation protocol](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol) <sup>128</sup>for the data exchange service based on the trust protocol defined by Gaia-x.

The proposed data transaction model scope is compliant with the EDC Dataspace Protocol.

![](./media/image141.jpeg)

The Information model of the dataspace model is described [here](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/model)<sup>129</sup>.

![](./media/im_participant_entities.png)

The figure sketches two implementations of a participant agent:

- A [Catalog Service](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#catalog-service)<sup>130</sup> is a [Participant Agent](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant-agent)<sup>131</sup> that makes a [DCAT Catalog](https://www.w3.org/TR/vocab-dcat-3/#Class%3ACatalog)<sup>132</sup> available to other [Participants](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant)<sup>133</sup> offering Data services and assets published by providers.

- [A Connector<sup>134</sup> is a Participant Agent<sup>135</sup> (consumer) that performs Contract](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation) [Negotiation<sup>136</sup> and](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation) [Transfer Process](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#transfer-process)[<sup>137</sup> operations with another](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation) [Connector](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#connector--data-service-)<sup>138</sup> aka participant agent of a Provider. An outcome of a [Contract Negotiation](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation)<sup>139</sup> may be the production of an [Agreement](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#agreement)<sup>140</sup>, which is an [ODRL Agreement](https://www.w3.org/TR/odrl-model/#policy-agreement)<sup>141</sup> defining the [Usage Policy](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#policy)<sup>142</sup> agreed to for a [Dataset](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#dataset)<sup>143</sup>.


1. <https://projects.eclipse.org/proposals/eclipse-dataspace-protocol>

2. <https://github.com/International-Data-Spaces-Association/ids-specification>

3. [https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol](<https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol>)

4. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/model>

For further information refer to the specification section [model](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/model)<sup>144</sup>.

[EDC connector](https://eclipse-edc.github.io/docs/%23/submodule/Connector/)<sup>145</sup> has implemented the above-mentioned dataspace protocol as well as the depicted [data](https://app.swaggerhub.com/apis/eclipse-edc-bot/public-api/0.7.0)<sup>146</sup> and [control](https://app.swaggerhub.com/apis/eclipse-edc-bot/control-api/0.7.0)<sup>147</sup> planes and an additional [Management API](https://app.swaggerhub.com/apis/eclipse-edc-bot/management-api/0.7.0)<sup>148</sup>.
This management API is described in detail [here](https://github.com/eclipse-tractusx/tractusx-edc/blob/main/docs/usage/management-api-walkthrough/README.md)<sup>149</sup>.

The Transfer process is described in the [Transfer Process Architecture](https://github.com/eclipse-edc/Connector/blob/main/docs/developer/ids-dataspace-protocol/transfer-process-architecture.md)<sup>150</sup> and is implemented by providing a special extension to back-end systems.

In the current release data orchestration refers to the data plane component responsible for the actual data transfer that takes place after a contract is established between the parties through the connector's control plane. This orchestration of data flow is a crucial step, as it translates contractual agreements into real actions for exchanging data between a source and a destination.

This component will be implemented as an extension of the EDC connector, it has been depicted as an external entity in various diagrams and system architectures. This approach underscores the goal of creating an external and independent solution that is agnostic of the specific connector used. Such independence is achievable as long as the connector supports the IDSA Dataspace Protocol, which is a key requirement to ensure interoperability within distributed ecosystems like sovereign data spaces or shared data infrastructures.

The primary role of this orchestrator is to serve as a bridge between the actual data source, located outside of the Simpl system, and the designated destination where the data is intended to flow. It ensures seamless connectivity between these two points, handling the complexities of transferring data across systems that may differ in protocols and technology. Additionally, the orchestrator is designed as a specific component tailored to each type of data source. This specialisation allows to externalise the technical management of heterogeneous data sources that will be handled in the Simpl scenario, reducing complexity and promoting flexibility in the integration of various data ecosystems.

130. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#catalog-service>

2. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant-agent>

3. [https://www.w3.org/TR/vocab-dcat-3/\#Class:Catalog](https://www.w3.org/TR/vocab-dcat-3/#Class%3ACatalog)

4. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant>

5. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#connector--data-service->

6. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant-agent>

7. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation>

8. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#transfer-process>

9. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#connector--data-service->

10. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation>

11. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#agreement>

12. <https://www.w3.org/TR/odrl-model/#policy-agreement>

13. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#policy>

14. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#dataset>

15. <https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/model>

16. [https://eclipse-edc.github.io/docs/\#/submodule/Connector/](https://eclipse-edc.github.io/docs/%23/submodule/Connector/)

17. <https://app.swaggerhub.com/apis/eclipse-edc-bot/public-api/0.7.0>

18. <https://app.swaggerhub.com/apis/eclipse-edc-bot/control-api/0.7.0>

19. <https://app.swaggerhub.com/apis/eclipse-edc-bot/management-api/0.7.0>

20. <https://github.com/eclipse-tractusx/tractusx-edc/blob/main/docs/usage/management-api-walkthrough/README.md>

21. <https://github.com/eclipse-edc/Connector/blob/main/docs/developer/ids-dataspace-protocol/transfer-process-architecture.md>

**<span class="underline">Steps to be done for transfer process:</span>**

Either pull or push pattern can be used for transfer process:

1. Consumer pull

2. Provider push

Description according to SAMPLES from EDC: <https://github.com/eclipse-edc/Samples/tree/main/transfer>

####  16.7.1. <a name='Consumerpullsup151sup'></a>Consumer pull <sup>151</sup>

Following diagram presents the state machine for this case:

![](./media/transfer-process-consumer-states.png)

Following diagram presents the sequence diagram for this case:

![](./media/transfer-data-plane-consumer-pull.png)

1. Provider and consumer agree to a contract (not displayed in the diagram);

2. Consumer initiates the transfer process by sending a type

3. Provider Data Plane Selector is queried to find a suitable instance; with destination

1. Provider Control Plane build a which type , whose:

- endpoint corresponds to the public API of the selected Data Plane;

- auth key is

- auth code is a signed token generated by the Control Plane with claims;

- dad containing the encrypted DataAddress of the actual data source (provider ecosystem);

- cid claim containing the contract id.

1. This is sent to the consumer Control Plane through the DSP protocol;

2. Consumer Control Plane converts the DataAddress into an
    EndpointDataReference object and dispatches it through the
    EndpointDataReferenceReceiverRegistry.

Once this process is completed, the consumer backend applications can use the received in order to query data from the provider Data Plane, by simply providing the provided token in the request header.

***NOTE:** For a Data Plane instance to be eligible for the Consumer Pull transfer, it must:*

- contains in the HttpProxy in the allowedDestTypes;

- contain a property which key publicApiUrl , which contains the actual URL of the Data Plane public API.

1. [https://eclipse-edc.github.io/docs/\#/submodule/Connector/docs/developer/transfer-process?id=consumer-pull](https://eclipse-edc.github.io/docs/%23/submodule/Connector/docs/developer/transfer-process?id=consumer-pull)

####  16.7.2. <a name='Providerpushsup152sup'></a>Provider push <sup>152</sup>

Following diagram presents the state machine for this case:

![](./media/transfer-process-provider-states.png)

Following diagram presents the sequence diagram for this case:

![](./media/transfer-data-plane-provider-push.png)

1. Provider and consumer agree to a contract (not displayed in the diagram);

2. Consumer initiates the transfer process, i.e. sends than with any destination type other

1. Provider Control Plane retrieves the DataAddress of the actual data source and creates a based on the received DataRequest and this data address;

1. Provider Control Plane asks the selector which Data Plane instance can be used for this data transfer;

2. Selector returns an eligible Data Plane instance (if any);

3. Provider Control Plane sends the DataFlowRequest to the selected Data Plane instance through its control API (see DataPlaneControlApi);

4. Provider Data Plane validates the incoming request;

5. If request is valid, Provider Data Plane returns acknowledgement;

6. of the Provider Data Plane processes the request: it creates a / on the source/destination data addresses;

7. Provider Data Plane fetches data from the actual data source (see DataSource);

8. Provider Data Plane pushes data to the consumer services (see DataSink).

   1. ### Data Visualisation

[For visualisation the component Apache Superset<sup>153</sup> is chosen. Superset is a modern data exploration and data visualization platform<sup>154</sup>. It integrates well with a variety of data sources, and it is Open-Source under](https://superset.apache.org/docs/intro) the [Apache License](https://apache.org/licenses/LICENSE-2.0)<sup>155</sup>. It comes out of the box with features to create a [dashboard](https://superset.apache.org/docs/using-superset/creating-your-first-dashboard)<sup>156</sup> or how to [explore](https://superset.apache.org/docs/using-superset/exploring-data) [data](https://superset.apache.org/docs/using-superset/exploring-data)<sup>157</sup>.  It also provides [Security Configurations](https://superset.apache.org/docs/security/)<sup>158</sup>. A REST API for user & role management can be enabled and even permissions can be customised. Superset's public **REST API** follows the [OpenAPI](https://swagger.io/specification/) <sup>159</sup>specification and is documented [here](https://superset.apache.org/docs/api)<sup>160</sup>.

The community also provides [automatic builds](https://superset.apache.org/docs/installation/docker-builds)<sup>161</sup> for multi platforms and even prebuild docker builds from <span id="Logging,_Monitoring_&_Reporting" class="anchor"></span>a [Superset Docker Hub repository](https://hub.docker.com/r/apache/superset)<sup>162</sup>.

152. [https://eclipse-edc.github.io/docs/\#/submodule/Connector/docs/developer/transfer-process?id=provider-push](https://eclipse-edc.github.io/docs/%23/submodule/Connector/docs/developer/transfer-process?id=provider-push)

2. <https://superset.apache.org/>

3. <https://superset.apache.org/docs/intro>

4. <https://apache.org/licenses/LICENSE-2.0>

5. <https://superset.apache.org/docs/using-superset/creating-your-first-dashboard>

1. <https://superset.apache.org/docs/using-superset/exploring-data>

2. <https://superset.apache.org/docs/security/>

3. <https://swagger.io/specification/>

4. <https://superset.apache.org/docs/api>

5. <https://superset.apache.org/docs/installation/docker-builds>

6. <https://hub.docker.com/r/apache/superset>


###  16.8. <a name='LoggingMonitoringReporting'></a>Logging, Monitoring & Reporting

####  16.8.1. <a name='Typesoflogs-Referencemodel'></a>Types of logs - Reference model

The following table identifies the different types of logs that can be generated by an IT system together with their definition/description:

| Grouping | Type of logs | Description |
| --- | --- | --- |
| Business logs | Business logs | Record significant events or actions (related to steps within a business process or other functional use cases) that occur within a system, typically used for security, audit and troubleshooting purposes. |
| Technical logs | Application logs | Record events and activities generated by an application during its runtime, typically used for troubleshooting, monitoring performance and auditing activities within the application. |
|  | Database logs | Record events and activities generated by a database (queries, transactions, schema changes), typically used for troubleshooting, ensuring data integrity (e.g., monitoring transaction rollbacks, deadlocks, or schema violations) and auditing access. |
|  | System logs | Record events and activities generated by the operating system (OS) and system- level processes. These logs provide valuable information for monitoring system health, diagnosing issues and ensuring security. System logs can include: low-level system events (kernel event, hardware error), system-level events (service startups/shutdowns/failure), authentication and authorisation events (login attempts, privilege escalation). |
|  | Network logs | Record events and activities related to network traffic, devices and communications within a network. These logs are essential for monitoring network health, diagnosing issues and ensuring security. Network logs can include: firewall logs (allowed/denied connections, intrusion detection alerts, security policy violations), router and switch logs (device startups, interface status changes, routing protocol updates), DNS logs (queries/responses, cache activity, DNS server configuration changes and errors), proxy logs (user access, URL requests, content filtering, bandwidth usage) and network traffic logs (packet-level data, including source and destination IP addresses, port numbers, protocols, packet payloads). |
|  | Security logs | Security logs are not a distinct type of log, they are a subset of all the other logs listed above, which allow to detect and respond to security incidents effectively. Ex: Intrusion detection alerts, security policy violations, anti-virus scans. |
| Infrastructure metrics | Infrastructure metrics | A metric is a piece of data that has a name, optional labels and a value. It is not a log per-se, as they need to be retrieved by periodically scrapping an endpoint of the host system (pull instead of push paradigm). Once retrieved, the information is then persisted as a log. |
| Health check | Health check | A health check is a procedure that helps to determine if a component is functioning correctly or not. Just like infrastructure metrics, health checks are not logs per-se, it is an API exposed by each component to return a simple status on the health of the component, which is queried periodically. |

Submission of a contract offer by a provider to a consumer.

For the sake of simplicity, application, database, system, network and security logs are grouped under the more generic term of **Technical Logs**.

####  16.8.2. <a name='UseCasesandTypesofLogs'></a>Use Cases and Types of Logs

| Use case | Type of logs required | Type of metrics required | Description |
| --- | --- | --- | --- |
| Log and monitor business actions, mostly for audit purposes. | Business logs |  | A business log in this case represents a specific step in a business process that is relevant/ meaningful to be tracked. E.g. Submission of an onboarding request. |
| Log and monitor consumption of a resource (infra/data/ app) for various reasons (billing, audit, policy enforcement, regulations compliance ...). |  | Infrastruct ure metrics | Depending on the type of data or infrastructure resource that is being consumed, different metrics can be relevant: CPU, RAM, I/O, transfer speed, ... |
|  | Technical logs |  | For application usage and for some data usage cases, application and database logs will give information on what is being done with the data/ application. |
| Log and monitor the usage of a Simpl- Open agent (of its components) for the purposes of audit and troubleshooting. | Technical logs |  | All types of technical logs are relevant for troubleshooting purposes and some may also be relevant for audit. |
|  | Business logs |  | A business log is generated for each incoming and outgoing operation at the boundaries of the agent (communication towards Tier 1 or Tier 2 users). |
|  |  | Infrastruct ure metrics | Infrastructure metrics generated by the deployed components of the agent (CPU, RAM, Disk, ...). |
| Monitor the health of the Simpl-Open agent. |  | Health check | Health is not logged but only monitored (the monitoring queries each technical component in real time to get its health status). |

####  16.8.3. <a name='BusinessLoggingMonitoring'></a>Business Logging & Monitoring

Business logs are generated for each type of operation on the Simpl-Open agent:

1. For synchronous operations:

    1. Request;

    2. Response.

2. For asynchronous operations:

    1. Request;

    2. ACK of the request;

    3. Callback;

    4. ACK of the callback.

Business logs are generated in 2 places (in 2 different Elastic indexes):

1. The Tier 1 API Gateway for Human to Machine interactions;

2. The tier 2 API Gateway for M2M interactions.

Business logs contain the following fields:

1. **Timestamp** - Date and time at which the log was created;

2. **Origin** - Reference to the end-user (Tier I) or Simpl-Open agent
    (Tier II) that initiates the HTTP call;

3. **Destination** - Reference to the end-user (Tier I) or Simpl-Open
    agent (Tier II) which is targeted by the HTTP call;

4. **Business Operations** - Reference to the operation that is triggered (List to be defined);

5. **Message type** - For both sync and async transactions, 4 types:
    request, request ACK, response, response ACK;

6. **Correlation ID** - ID automatically generated by the first request
    in a transaction and is reused by the response and ACKs to correlate
    between messages that are part of the same transaction.

Business operations reference list:

| Business Proc ess | Step in BP | Business Operation | Agent - tier1/ tier2 gateway | Do cu m en te d | Int eg rat ed | Technical API call/response |
| --- | --- | --- | --- | --- | --- | --- |
| BP 03A | BP03A.0 1 | Submission of an onboarding request by a provider or consumer. | Governan ce Authority - tier1- gateway | DONE | DONE | POST /onboardingApi/ v1/onboardingRequests |
|  | BP03A.02 -Approved | Approval of a onboarding request by the Governance Authority. | Governan ce Authority - tier1- gateway | DONE | DONE | POST /onboardingApi/ v1/onboardingRequests/{onboardingRequestId}/ approve |
|  | BP03A.0 2 -Rejected | Rejection of an onboarding request by the Governance Authority. | Governan ce Authority - tier1- gateway | DONE | DONE | POST /onboardingApi/ v1/onboardingRequests/{onboardingRequestId}/ reject |
|  | BP03A.0 9 | Confirmation of successful onboarding of a provider or consumer. | Governan ce Authority - tier1- gateway | DONE | DONE | POST /onboardingApi/ v1/onboardingRequests/{onboardingRequestId}/ approve |
|  | BP03A.1 1 | Confirmation of failed onboarding of a provider or consumer. | Governan ce Authority - tier1- gateway | DONE | DONE | POST /onboardingApi/ v1/onboardingRequests/{onboardingRequestId}/ reject |
| BP 05B | BP05B.07 | Submission of a resource description to the catalogue by a provider. | Governan ce Authority - tier2- gateway |  |  | POST /self-descriptions |
| BP 06 | BP06.01 | Search in the catalogue. |  |  |  | POST /search/quick POST /search/advanced |
| BP 07 | BP07.01 | Submission of a contract request by a consumer to a provider. |  |  |  | POST /contract/v1/ credentials/agreements/{contractAgreementId}/ definitions/{contractDefinitionId} |
|  | BP07.06 BP07.09 | Confirm signing of the Contract Agreement |  |  |  | POST /agreements/{contractAgreementId}/ definitions/{contractDefinitionId}/status |
| BP 08 | BP08.01 | Submission of an infrastructure resource request by a consumer. |  |  |  | POST /transfer/start |
|  | BP08.02 | Completion of an infrastructure resource deployment by a provider. |  |  |  | POST /scripts/trigger |
| BP 09A | BP09A.0 1 | Submission of a request to transfer a data resource. |  |  |  | POST /transfer/start |
|  | BP09A.0 2 | Completion of a data resource transfer by a provider. |  |  |  | POST /transfer/status/{id} |
| BP 09B | BP09B.01 | Submission of a request to load data/application on a provider infrastructure by a consumer. |  |  |  | POST /transfer/start |
|  | BP09B.04 | Confirmation of a data/ application resource deployment. |  |  |  | POST /transfer/status/{id} |

Next to this predefined list of business operations, Simpl logs all incoming and outgoing requests between agents.

**<span class="underline">Technical implementation</span>**

Routes and ABAC/RBAC rules are loaded in the API Gateways through YAML files.

A separate configuration YAML file that maps routes and specific parameters (e.g. HTTP 200 response code) will be created. Currently, only a static configuration is supported. In a future release, it is aimed to support hot config changes.

####  16.8.4. <a name='ResourceConsumptionLoggingMonitoring'></a>Resource Consumption Logging & Monitoring

Consumption of a resource (infrastructure/data/application) is logged and monitored for 2 main use cases :

- Policy enforcement;

- Billing.

The following (sub-)processes are considered:

1. Data Consumption

    1. Direct access to the dataset (BP 09A);

    2. Data is accessible from an infrastructure tenant (BP TBD - possibly extension of 09A);

    3. Data is accessible through a built-in application deployed on the infrastructure tenant (BP 09B);

2. Infrastructure Consumption (BP 08).

For each of these scenarios, below Data Usage and Infrastructure Usage sections depict the applicable types of usage policy (which also drives billing) and how consumption can be monitored for each of them.

##### Data Usage

###### Direct access to the dataset

In this scenario, the data is shared directly between the provider and the consumer (outside of Simpl-Open) and as such no usage policy can be enforced (only "legal enforcement" possible). It corresponds to the "allow usage of data" and "use data and delete afterwards" policies.

This also implies that billing always happens as a one-time payment, upfront of the consumption (possible extension to BP 07).

There is thus nothing that the Simpl-Open agent can log or monitor during consumption.

###### Data is accessible from an infrastructure tenant

In this scenario, the data provider shared the data on an infrastructure tenant provisioned by an infrastructure provider.

2 types of usage policies are considered, which can be technically enforced and billed:

1. Based on the number of usages (e.g. access the data 3 times)

2. Based on the duration (e.g. access the data for 7 days)

In both cases, policy enforcement and billing can be performed based on the logs from the storage.

[The logs (e.g. storage, bandwidth) are collected over HTTP through the S3 logging API (Object Storage: Standardising on the S3 API -
Architecting IT<sup>163</sup>).](https://www.architecting.it/blog/object-storage-standardising-on-the-s3-api/)

###### Data is accessible through a built-in application deployed on the infrastructure tenant

In this scenario, the data provider gives the consumer access to an application that offers restricted viewing (such as read only) or processing capabilities over the data resource. Only Scenario 1 is considered (a stand- alone application will be deployed on a dedicated infrastructure resource per consumer).

1 type of usage policy is considered, which can be technically enforced and billed:

1. Based on duration (e.g. access the data for 7 days)

In this case, monitoring the status of the underlying infrastructure resource is sufficient. To do so, the following 2 options exist:

1. Collecting log files from the infra resource;

2. Collecting logs from the infrastructure provider API.

The first option could be more restrictive as it requires access to the infrastructure resource itself.

Simpl-Open therefore implements option 2 and collects logs through the kube-api exposed by the infrastructure provider.

##### Infrastructure Usage

2 types of usage policies are considered, which can be technically enforced and billed:

1. <https://www.architecting.it/blog/object-storage-standardising-on-the-s3-api/>

<!-- -->

1. Based on duration (e.g. access to a VM for 7 days);

2. Based on resource utilisation (e.g. CPU, RAM, storage, bandwidth).

In the first case, monitoring the status of the infrastructure resource is sufficient and in the second case, it requires access to infrastructure metrics of the resource.

Both the status of the resource and infrastructure metrics can be collected through the infrastructure provider APIs:

- S3 API for storage;

- kube-api for containers;

- VMWare API for VMs.

####  16.8.5. <a name='Reporting-1'></a>Reporting

* Simpl-Open Security Architecture

##  17. <a name='IntroductionandPerimeterofIntervention'></a>Introduction and Perimeter of Intervention

The scope of Simpl-Open's security is limited to its role as an agent that facilitates communication between participants (nodes).

An example of a typical end-to-end (E2E) flow is outlined below:

1. A Consumer decides to access a dataset managed by a Data Provider.

    - The Data Provider ensures the security of its dataset and compliance with the applicable regulations, at the time of its creation.

    - Only a portion of the dataset may be made available for sharing.

    - Simpl-Open does not oversee the control of datasets, which remain entirely under the ownership and management of the Data Provider.

2. A Consumer reserves an infrastructure tenant from an Infrastructure Provider.

    - This tenant is a Platform-as-a-Service (PaaS) environment derived from Infrastructure-as-a- Service (IaaS) and PaaS services provided by the Infrastructure Provider.

    - Both the Data Provider and the Consumer can access this dedicated tenant.

3. Data is transferred from a Data Provider to a Provider's infrastructure (dedicated tenant) using the Simpl-Open Agent, which manages:

<!-- -->

1. Contract Establishment between consumer and provider's organisations.

2. Secure Communication: Ensuring safe data transfer from the provider
    (source) organisation to the consumer (target) organisation.

3. Access Control: Granting tenant access to authorised personnel only.

This typical end-to-end flow is presented on the following figure.

![](./media/image142.png)

Simpl-Open functions as middleware, managing Agent-to-Agent communication flows without storing any datasets. As the primary decision-makers in data processing, legal and security responsibilities regarding the data rest solely with the participants (Data Controllers). This includes their obligations to comply with legal and regulatory requirements for both data usage and provision.

As Simpl-Open is a distributed System, the classical end-to-end responsibilities (such as security, operations etc.) are segmented as follows:

- **Network** responsibility: facilitates the pure exchange of information through a network of Simpl-Open agents (i.e. deployment of Simpl-Open).

- **Local Node** responsibility: each participant (node) is accountable for managing its datasets, applications, infrastructure, and workstation in compliance with its local regulations.

This segmentation of responsibilities is depicted on the following figure.

![](./media/image143.png)

The overall security of a Data Space is the result of contributions from multiple actors, with their respective responsibilities, structured as follows:

1. **Governance Authority**: orchestrates the security framework across all participants.

2. **Every Participant**: Each participant is required to have local IT security plans and implement measures for their personnel, IT systems, and local deployment of the Simpl-Open agent.

3. **Deployment of Simpl-Open network**: provides security capabilities to ensure a robust protection for the node-to-node communication.

4. **Simpl-Open agent**: Each agent includes features to comply with the Simpl-Open IT Security Plan, ensuring alignment with the product’s security requirements.

1. **Simpl-Open development**: The development process adheres to stringent security measures, ensuring the product is resilient against potential threats.

This section focuses exclusively on the architecture of Simpl-Open as a product.

Separate architecture documents will be created for each deployment of Simpl-Open, including IT security plans tailored to specific Data Spaces and detailing the responsibilities assigned to each participant.

##  18. <a name='DevSecOpsSecurityArchitecturerelatedaspects'></a>DevSecOps Security Architecture related aspects

Several aspects of Security have been implemented specifically into the DevSecOps Approach section of the Architecture document, on those areas:

| Domain | Confluence Reference |
| --- | --- |
| Domain | Confluence Reference |
| User Management | Audit process (WIP) |
| OVH audit trails | OVH Log Data Platform166 service is used for K8s audit logs management. |
| Security testing (SAST, SCA, DAST) | SAST, DAST and SCA are implemented as part of the DevSecOps pipelines, as described in the DevSecOps Approach section. |
| Backup and restore | Cluster backups are made using Velero167. |

These part covers the aspect related to the "Production of Simpl-Open"
as SW product.

1. <https://www.ovhcloud.com/en/logs-data-platform/>

2. <https://velero.io/>

##  19. <a name='Simpl-OpenProductSecurityArchitecture'></a>Simpl-Open (Product) Security Architecture

The following tables present the features that have already been introduced as part of the security architecture of Simpl-Open.

These features were identified consequently to other business features described in SC1 Annex 1 or were implemented based on standard best practices in application architecture.

###  19.1. <a name='FunctionalSecurity'></a>Functional Security

The following table presents the features that have been analysed and designed to address the security aspects listed below.

| ID | Domain | Node | Feature | Section of document |
| --- | --- | --- | --- | --- |
| 1 | Tier 1 AccessControl | All | RBAC (Role Based Access Control) | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Identification, Authentication &amp; Authorisation |
| 2 | Tier 2 AccessControl | Governance Authority(Manageme nt) | ABAC(Attribute Based Access Control) | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Identification, Authentication &amp; Authorisation |
| 3 | Local Directory System | All | Tier 1 Authentication Provider (OpenID Connect)User &amp; Roles | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Identification, Authentication &amp; Authorisation |
| 4 | Tier 1Authorisation | All | Authorisation Tier 1 | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Identification, Authentication &amp; Authorisation |
| 5 | Tier 2 Authorisation | Governance Authority | Authorisation Tier 2 | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Identification, Authentication &amp; Authorisation |
| 6 | Tier 1 Authentication | All | Tier 1 Authentication Provider (OpenID Connect) | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Identification, Authentication &amp; Authorisation |
| 7 | Tier 2 Authentication | Governance Authority | Identity Provider FederationSecurity Attribute Provider | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Identification, Authentication &amp; Authorisation |
| 8 | Tier 2 Authentication | All | Tier 2 Authentication Provider | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Identification, Authentication &amp; Authorisation |
| 9 | Communication | All | Encryption Integrity Authentication | Simpl-Open High Level Overview &gt; Data Space Concepts (see "Data Space Participant: Tier I and Tier II") |
| 10 | Logging | All | Logging Monitoring Reporting | Simpl-Open Technology Architecture &gt; Detailed Technical Specifications &gt; Logging, Monitoring &amp; Reporting |

###  19.2. <a name='TechnicalSecurity'></a>Technical Security

Technical security includes deployment aspects of the open-source technology components, which are outlined below. These have been implemented based on general secure development guidelines and standard security architecture patterns.

| ID | Domain | Node | Components | Section of document |
| --- | --- | --- | --- | --- |
| 1 | Local Directory System | All | Keycloak federated with any Local IDPUser &amp; Roles microservice | Simpl-Open Technology Architecture &gt; Technology Components Views &gt; TCV - Domain 1 - Onboarding &amp; IAA |
| 2 | Tier 1Authorisation | All | Spring Cloud Gateway | Simpl-Open Technology Architecture &gt; Technology Components Views &gt; TCV - Domain 1 - Onboarding &amp; IAA |
| 3 | Tier 2Authorisation | Governance Authority | Spring Cloud Gateway | Simpl-Open Technology Architecture &gt; Technology Components Views &gt; TCV - Domain 1 - Onboarding &amp; IAA |
| 4 | Tier 1 Authentication | All | Keycloak | Simpl-Open Technology Architecture &gt; Technology Components Views &gt; TCV - Domain 1 - Onboarding &amp; IAA |
| 5 | Tier 2 Authenticatio n | Governance Authority | EJBCASecurity Attribute Provider microservice | Simpl-Open Technology Architecture &gt; Technology Components Views &gt; TCV - Domain 1 - Onboarding &amp; IAA |
| 6 | Tier 2 Authentication | All | Tier 2 AuthenticationProvider microservice | Simpl-Open Technology Architecture &gt; Technology Components Views &gt; TCV - Domain 1 - Onboarding &amp; IAA |
| 7 | Logging | All | Monitoring Service (ELK) | Simpl-Open Technology Architecture &gt; Technology Components Views &gt; TCV - Domain 3 - Management/ Operation of Data Space |

####  19.2.1. <a name='DeploymentConsideration'></a>Deployment Consideration

Next to the above features implemented as part of the Simpl-Open product, every participant should consider the following typical infrastructure deployment practices (outside of Simpl-Open scope), including technical security / hardening features, such as:

- DMZ protected access and Network Security of the DMZ (DDoS or any other attack), IDS, FW, VPN

- 2-3 tiers deployment view (Via Container Security or VMs/Network Security)

  - API Gateway / Front End Layer

  - Backend Services

  - Secure Interface towards each Node Applications/Data Sources

These recommended measures are depicted on the following figure:

![](./media/image146.png)

####  19.2.2. <a name='Agent-to-AgentCommunication-Details'></a>Agent-to-Agent Communication - Details

This section describes the handshake process to establish a secured mTLS connection with another agent.

##### Initial version (current release)

The initial version of the handshake process is designed to assume that, the called endpoint belongs to another Simpl-Open agent (is secured by its Tier 2 Authorisation Gateway) and for this reason is triggered in any HTTP call performed by the **mTLS HTTP Client** (the only option for the current release) to try to establish a [mTLS](https://en.wikipedia.org/wiki/Mutual_authentication#mTLS) <sup>168</sup>connection. However, if the target endpoint does not belong to a Simpl-Open agent, the communication fallback to standard HTTPS(TLS)

Handshake process steps:

<!-- -->

1. The caller mTLS client uses the Tier 2 Authentication Provider to retrieve a valid Ephemeral Proof

    1. if it already exists, from the agent cache.

    2. if not present in the cache, a new proof is then requested from the Authority and stored in the cache for subsequent calls until it expires.

2. The caller agent performs an mTLS authentication

    1. the caller agent performs always a credential check (OCSP request) to the Authority Identity Provider.

    2. the called agent Tier 2 Authentication Gateway performs a credential check (OCSP request) to the Authority Identity Provider only if no validated proof associated with the credential's public key is found in his cache.

3. The caller agent always sends the ephemeral proof to be validated

    1. the called agent checks the cache to see if the proof was already validated (if true step 3.b is not performed).

    2. the proof is validated and stored in the cache with a TTL (Time To Live) calculated according to its expiration time.

4. Call the endpoint

    1. after that ABAC policies are enforced and passed, and the request is processed.

![](./media/image147.png)

168. <https://en.wikipedia.org/wiki/Mutual_authentication#mTLS>

##### Enhanced version

The enhanced version of the handshake process is designed to discover if the called endpoint belongs to another Simpl-Open agent (is secured by its Tier 2 Authorisation Gateway) and only in this case an attempt to

establish a [mTLS](https://en.wikipedia.org/wiki/Mutual_authentication#mTLS) <sup>169</sup>connection is done. Anyway, if the target endpoint does not belong to a Simpl-Open Agent the communication fallback to standard HTTPS (TLS), the main optimisations done are:

- No mTLS authentication is done for non-Simpl-Open endpoints

- Only one credential check per called agent per proof is performed

- No multiple exchanges of the proof that are already exchanged

- Extended Ephemeral Proof Validation(issuance and expiration time are checked to be valid by all agents)

Handshake process steps:

1. The caller agent mTLS client (client/transparent proxy/any other implementation) uses the Tier 2 Authentication Provider to retrieve a valid Ephemeral Proof and its HASH

    1. if it already exists, from the agent cache

    2. if not present in the cache a new proof is then requested from the Authority and stored in the cache for subsequent calls until it expires.

2. The caller agent performs a preflight call (HTTP OPTION) to the Called T2 preflight endpoint using the proof HASH as query string param, to notify which proof will be used:

    1. If the called agent retrieves the proof return a **200 - OK HTTP** status code otherwise a **204 - No Content** that means that the proof needs to be validated (all other statuses means that the called endpoint doesn't belong to another agent and the handshake is stopped)

3. The caller agent performs an mTLS authentication

    1. the caller agent tries to retrieve the credential check response associated with the received credential's public key from the cache

    2. if no credential check response is found in the cache, the caller agent performs a credential check request (OCSP) to the Authority Identity Provider and stores it in the cache with a specified TTL

    3. the called agent Tier 2 Authentication Gateway tries to retrieve the credential check response associated with the received credential's public key from the cache

    4. if no credential check response is found in the cache, the called agent Tier 2 Authentication Gateway performs a credential check request (OCSP) to the Authority Identity Provider and
   
        stores it in the cache with a specified TTL

4. only if a **204 - No Content** status code was received in step 2 then the caller agent sends the ephemeral proof to be validated:

    1. the proof is validated and stored in the cache with a TTL calculated according to its expiration time(and not greater than a specified MaxTTL parameter)

5. Call the endpoint

    1. after that ABAC policies are enforced and passed, and the request is processed

<!-- -->

1. <https://en.wikipedia.org/wiki/Mutual_authentication#mTLS>

![](./media/image148.png)

####  19.2.3. <a name='PrinciplesofOperationsSecurity:TechnicalAccountsforAdministration'></a>Principles of Operations Security: Technical Accounts for Administration

The administration of the Simpl-Open agent requires technical accounts that are allowed to:

- Perform the first configuration of the agent

- Create the accounts for managing the operations of the agent components. A standard structure for these accounts will be proposed but this structure should be tailored to the business and technical organisation of each participant, where rights are assigned to roles, and roles are assigned to people.

# DevSecOps Approach

This section gives an overview of the architecture for the DevSecOps tools and environments for Simpl-Open. The following diagram is taken over from Specific Contract 1 - Terms of reference, which provides an overall view of the required DevSecOps approach completed with the relevant choices of tools/technologies in our implementation.

![](./media/image149.png)

##  20. <a name='Overview'></a>Overview

This architecture diagram below shows the main components of the DevSecOps toolchain used to comply with the above-mentioned approach for the development of Simpl-Open.

The central CI/CD pipeline to build and test the applications and components, as well as the code repositories, are on a GitLab instance on code.europe.eu.

OVH is used for the different Kubernetes clusters:

- Dedicated cluster with various namespaces for development;

- Dedicated cluster with various namespaces for integration;

- Dedicated cluster with various namespaces for end-to-end testing;

- Dedicated clusters for Keycloak identity management, GitLab Runners, DevSecOps tools and DevSecOps tool testing (staging env for DevSecOps tools).

Tickets, test cases and test reports are found in Jira, which is set up along with Xray for test management. The diagram reflects the current status of the toolchain, with planned elements shown shaded.

![](./media/image150.png)

##  21. <a name='PlanningandDesignofClusters'></a>Planning and Design of Clusters

The DevSecOps team provides the infrastructure resources to the development teams. It is responsible for the setup of the Kubernetes clusters on OVH and the management of those.

The cluster "Dev-components" is set up as the development environment. Each team gets isolated name space(s) to run their services.

To avoid vendor-lock-in, it is proposed to avoid using managed services on OVH like managed databases. This guarantees that the designed solution will also work on other cloud platforms without modifications needed.

The DevSecOps team manages the clusters via Rancher and provides access to the projects and namespaces only to the team members of the product streams.

The expected workload for each of the environments is estimated based on the input from the different development teams and used for initial cluster sizing.

The table below shows the different stages and what they are used for.

| Stage | Purpose | Data | Operations Level Agreement | Target User Group (responsible for deployment) | Release Management | Deployment Strategy (when releases are applied) |
| --- | --- | --- | --- | --- | --- | --- |
| Dev | The development stage is where new features and enhancements are developed and tested;Isolated Simpl product teams dev environments (opt: connected to feature branches);No involvement in commercial applications. | Synthetic, manually created data per dev test to conduct functional testing of the individual product. (For further details see Test Plan). | n/a | Devel opers of conso rtia mem bersQA engin eers for testin g | dev ver sio ns, e.g.0.0.4-sna psh ot | Daily and continuou s builds from develop branch and/or feature branch |
| Int | The int stage is dedicated to comprehensive testing of features and fixes before they are promoted to release branch;Used for functional testing of API endpoints and correct interaction between different components. | Synthetic, manually created data per dev test to conduct functional testing of individual product;May use sanitised production data. The sanitisation process will ensure no sensitive information will be used. | n/a | QA engin eers for testin g | rele ase can did ate ver sio ns | Manual sync for release candidate s |
| Pre- Prod | The pre-prod stage serves as a pre-production environment where the validation of the system's end-to- end workflows (End-to end testing) are taking place from user scenario point of view;Also, this stage is responsible for all non-functional testing (load/ stress testing, security testing by DAST). | Subset of production data or representati ve data to simulate the production environmen t accurately;Data will be sanitised or anonymise d to protect sensitive information while preserving the integrity of the dataset. | n/a | E2Etestin g team | sta ble rele ase ver sio ns | manual sync for released versionsAimed to automate as much as feasible as maturity grows |

##  22. <a name='ClusterProvisioningandSetup'></a>Cluster Provisioning and Setup

###  22.1. <a name='EnvironmentOnboardingProcess'></a>Environment Onboarding Process

If a Dev-Team needs a new environment for any stage, they need to create an issue in the following GitLab repo: Simpl/Operations/Environment-onboarding.

The DevSecOps team will create the environment with the default tool stack and grant access to it afterwards.

Process Description:

1. Create project in Rancher in the desired cluster (dev, int, …);

2. Deploy default toolstack (ingress etc.);

3. Create project in Argo CD;

4. Grant access to Rancher project and Argo CD project.

##  23. <a name='SecurityandAccessControl'></a>Security and Access Control

The following best practices are used to secure the environments.

###  23.1. <a name='AccessManagement'></a>Access Management

Access is granted / revoked based on the process described below.

![](./media/image151.png)

**Definition of Basic roles (as tracked in PMO master list)**

| User role name | Description |
| --- | --- |
| ADMIN | Role for the operation of the DevSecOps toolchain |
| PSO/ EC | Members of PSO accessing the DevSecOps toolchain for quality assurance purposes |
| DEVELOPER | Developers who will use the DevOps pipeline for development activities |
| LEAD DEVELOPER | Developer with code ownership and elevated security privileges |
| DEVELOPER OPS | Developers with elevated infrastructure privileges |
| LEAD DEVELOPER OPS | Developers with code ownership and elevated security + infrastructure privileges |
| TESTER | Testers who will take part in the testing of developed code |

###  23.2. <a name='Mappingofbasicroles'></a>Mapping of basic roles

This table shows the mapping between the basic roles and the internal roles within each tool.

| Tool (with internal Roles)Basic Role | code.europe.eu | Argo CD (ADMIN, DEV, READ-ONLY) | Rancher (ADMIN,Project Member, Read-Only) | Vault (ADMIN, DEV, DENY-ALL) | Fortify (Security Lead (Admin),Developer, Lead Developer, Tester) | Sonar Qube (ADMIN, DEV) | Prometheus | Grafana | Loki | Aero kube Moon |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| everyon e on PMOmaster list (non- need for any specificDevSec Ops role) | DEVEL OPERon Simpl group level(subject to self- registra tion) | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a | n/a |
| ADMIN | MAINTANER is set manuall y for DevSec Ops team | ADMINfor Argo CD | ADMIN | ADM IN | Security Lead (Admin) | ADMIN | ADMIN | ADM IN | ADM IN | ADMI N |
| PSO | DEVEL OPERon Simpl group level(subject to self- registra tion) | READ- ONLY | READ- ONLY | DEN Y- ALL | n/a | Dev | n/a | VIE WER | n/a | n/a |
| DEVELO PER | DEVEL OPERon Simpl group level(subject to self- registra tion) | Project Memb er(per project) | n/a | n/a | Develop er(per applicati on) | Dev | n/a | VIE WER | n/a | n/a |
| LEAD DEVELO PER | DEVEL OPERon Simpl group levelCODEO WNERin reposit ory(subject to self- registra tion) | Project Memb er(per project) | n/a | n/a | Lead Develop er (includin g Develop er rights)(per applicati on) | Dev | n/a | VIE WER | n/a | n/a |
| DEVELO PER OPS | DEVEL OPERon Simpl group level(subject to self- registra tion) | Project Memb er(per project) | Project Memb er(per project) | DEV(per proje ct) | Develop er(per applicati on) | Dev | n/a | VIE WER | n/a | n/a |
| TESTER | DEVEL OPERon Simpl group level(subject to self- registra tion) | READ- ONLY | n/a | n/a | Tester | Dev | n/a | VIE WER | n/a | TEST ER |

Keycloak is used as a central instance for user management and providing the login mechanisms for the different tools:

![](./media/image152.png)

###  23.3. <a name='SecurityChecks'></a>Security Checks

Application security scans will be done by Fortify on Demand (FoD). The scope is the following:

- Static Application Security Test (SAST);

- Static Component Analysis (SCA);

- Container Scanning;

- Dynamic Application Security Test (DAST).

**SAST** (Static Application Security Testing) is a method of testing the source code of an application for security vulnerabilities without executing the application. It's a type of white-box testing that analyses the application's internal structures and logic on the code level for flaws that might lead to security risks and vulnerabilities.
Main advantages of using SAST:

- Enables detection and remediation of vulnerabilities early in the Software Development Lifecycle (SDLC), reducing costs and risks;

- Can analyse the entire codebase, providing a comprehensive security assessment;

- Helps the project to comply with security standards like OWASP, PCI DSS and others

**WHEN:** SAST *is performed on every commit/merge*

**WHAT:** *the source code is scanned*

**WHERE:** *during the development lifecycle*

**WHO:** *the pipeline is starting the analysis automatically*

Fortify is integrated with the central component development pipeline which triggers a Static Application Security Test (SAST) when new code is merged in the repository by the development or the integration teams. For the feature branch a scan can be requested manually. The result of the scan is shown on the dashboard of Fortify. Developers can review the results of their components and handle identified vulnerabilities in the next version of the code. A quality gate set in Fortify must be met for the pipeline to merge the code to the main branch.

**SCA** (Software Composition Analysis) is a process used to identify and manage risks associated with the use of third-party and Open-Source software components in an application. It is a critical aspect of modern software development, as applications increasingly rely on external libraries and frameworks. Main advantages of using SCA:

- Protects the Simpl agent by identifying and addressing vulnerabilities in external components;

- Mitigates legal risks from improper use of Open-Source licenses;

- Automates tracking and reporting of third-party components.

**WHEN:** *SCA is performed on every commit/merge*

**WHAT:** *third-party libraries are scanned*

**WHERE:** *during the development lifecycle*

**WHO:** *the pipeline is starting the analysis automatically*

SCA is integrated with the same approach as SAST using the debricked service of the Fortify online platform.

**Container scanning** refers to the process of analysing and inspecting container images for security vulnerabilities, compliance issues, malware and other potential risks before they are deployed in a production environment. Here’s a brief overview:

- Purpose: The primary goal is to ensure that containers are free from known security vulnerabilities and adhere to organisational security policies. This helps in maintaining the integrity, confidentiality and availability of applications running inside these containers.

- Components Scanned:

  - Base Images: Checking if the base images from which containers are built have any known vulnerabilities.

  - Dependencies: Examining all the software libraries and dependencies included within the image for vulnerabilities or outdated versions.

  - Configuration: Assessing the container's configuration files for potential security misconfigurations.

**WHEN:** *container scanning is performed in the development lifecycle at every branch and i every commit/ merge*

**WHAT:** *the containers and images used are scanned*

**WHERE:** *during the development lifecycle*

**WHO:** *the pipeline is starting the analysis automatically*

**DAST** (Dynamic Application Security Testing) is a method used to identify security vulnerabilities in an application by analysing it during runtime. It simulates attacks on a running application, typically from an external perspective, to uncover vulnerabilities that can be exploited in real-world scenarios. Main advantages of using DAST:

- Identifies vulnerabilities of the Simpl software as an attacker would exploit them

- Finds issues related to application logic, runtime behaviour and server configuration.

**WHEN:** *at the end of the development lifecycle, after e2e testing.*

**WHAT:** *DAST is performed on the Agents.*

**WHERE:** *DAST is performed in the pre-prod environment*

**WHO:** *the end2end team is responsible for configuring and running the scans*

DAST is implemented using the WebInspect service of the Fortify online platform.

While SAST, SCA and Container Scanning are integrated into the component pipeline and used on the component level, DAST will be triggered manually after deployment of the integrated Simpl agent in the pre- prod environment and the completion of preparational steps.
This testing type may require a runtime of up to 2-3 days by Fortify.
Once the testing is complete the Fortify dashboard will provide an overview of the results. Similarly to SAST and SCA developers can review the identified issues and act on them as necessary.

###  23.4. <a name='Kubernetesbestpractices'></a>Kubernetes best practices

In order to set up a flexible and scalable environment for managing our containerised applications, Kubernetes has been identified as the best fit technology. The primary reasons for the choice are:

- vendor neutral platform;

- support of microservices infrastructure;

- autoscaling capabilities to handle growing and fluctuating
    workloads;

- support for DevSecOps;

- support of multi-tenant environments;

- high availability.

Main features of Kubernetes:

- **Network Policies**: Defined network policies [network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/)<sup>170</sup> to control traffic within the cluster; OVH provides a default set of policies. Inside the Kubernetes cluster ingress and egress isolation for pod level according to the specific needs of the cluster are used.

- **Secret Management**: Usage of Kubernetes Secrets and/or Vault to store sensitive data securely. Secrets used in the pipeline are stored in an external tool like Vault;

- **Role-Based Access Control (RBAC)**: Implemented RBAC to manage access to cluster resources based on user roles; Keycloak groups are mapped to Rancher projects to ensure proper isolation of namespaces.  User roles are mapped to Keycloak groups/roles.

- **Service Accounts**: Usage of Service Accounts to authenticate and authorise pods;

- **Image Scanning**: The integrity and security of container images are verified before deployment in the pipeline; This is done by using Trivy/Fortify triggered by the pipeline.

- **Regular Updates and Patching**: To keep the Kubernetes distribution and components up-to-date with the latest security patches regular updates are done. Since Kubernetes is a managed service, updates are made available by OVH. Admins regularly check update options and decide to stay with the current version or update.

##  24. <a name='ContinuousDeploymentandGitOps'></a>Continuous Deployment and GitOps

This section outlines the implementation of continuous deployment (CD) and GitOps in Simpl-Open using GitLab CI/CD, Helm Charts, Argo CD and multiple environments.

The goal is to automate the release management process, ensuring consistent and reliable deployments across various environments.

###  24.1. <a name='Architecture'></a>Architecture

The architecture consists of:

1. **GitLab**: The source code is managed on the GitLab instance at [code.europa.eu](https://code.europa.eu/)<sup>171</sup>. There also the CI/ CD pipeline is used;

2. **Helm Charts**: Package managers for Kubernetes applications;

3. **Argo CD**: A continuous deployment tool for automating the application release process for the development, integration and pre-prod environments

<!-- -->

1. <https://kubernetes.io/docs/concepts/services-networking/network-policies/>

2. [https://code.europa.eu](https://code.europa.eu/)

<!-- -->

1. **Fleet Management**: A K8 concept and tool to centrally manage DevSecOps tools, agents, components on every cluster in the landscape.

2. **Multiple Environments**: The deployment is done in multiple environments.

###  24.2. <a name='GitFlow'></a>GitFlow

The project uses GitFlow, as a branching strategy for Git repositories designed to streamline collaboration and manage releases in software projects. GitFlow has become widely adopted in software development workflows, especially for projects with regular release cycles.

The advantages of the GitFlow approach:

- Clearly defines branches for development, features, releases and hotfixes;

- Makes it easier for teams to work on different features or issues simultaneously;

- Facilitates managing multiple releases and hotfixes.

Artefacts should be versioned according to the Semantic Versioning Concept. The GitFlow approach in Simpl is depicted in the following diagram:

![](./media/image153.png)

Explanation for the branches:

1. **main**: The main branch, which represents the production-ready code;

2. **develop**: The development branch, where new features are developed and tested;

3. **feature/**\*: Feature branches for specific tasks or fixes;

4. **release**: Release branch for release candidates;

5. **hotfix**: Forked from tags of the main branch used for urgent fixes.

In GitLab (code.europa.eu) the main and develop branches are set up as protected. Merge to main can be initiated from develop, release and hotfix. Developers remove release and hotfix following the merge of the updated code to main. Develop is only allowed to merge code from feature/\* (for instance feature/

SIMPL-1234). Developers remove the feature branch after merging to develop.

###  24.3. <a name='CICDPipeline'></a>CI/CD Pipeline

The pipeline is implemented using GitLab CI/CD. The are multiple steps included to ensure proper testing and security before the deployment:

![](./media/image154.png)

Pipeline features:

- **Building the Code**: Compile the source code into executable binaries or artifacts;

- **Perform Unit Testing**: Execute automated tests to verify individual components of the codebase for correctness;

- **Create package for distribution**: Bundle the application into distributable formats like jar and publish to the GitLab artifacts;

- **Perform Quality Testing with Sonar**: Perform static code analysis to identify code quality issues and technical debt;

- **Build and Push Docker Image**: Create a Docker image from the application and push it to the GitLab Container registry;

- **Perform Image Scan and produce SBOM**: Scan the Docker image for vulnerabilities and compliance issues using Trivy, list all dependencies created with Trivy and Fortify;

- **Perform SAST (Static Application Security Testing)/SCA (Software Composition Analysis)** : Analyse the source code for security vulnerabilities without executing the code using Fortify;

- **SCA (Software Composition Analysis)**: Identify and analyse Open-Source components (dependencies scanning) for known vulnerabilities using Trivy for image scanning and Fortify for dependencies;

- **Release reports, Java package and Helm Chart**: Update the version, package and release a Helm chart for Kubernetes deployments in the GitLab Package Registry;

Pipeline runs can be tracked on the UI of GitLab. Issues are indicated by the progress diagrams on the UI, details are provided by GitLab based on the logs of the failing jobs.

###  24.4. <a name='ReleaseManagement'></a>Release Management

The release management process will be carried out on two distinct levels (App of Apps concept):

- Unitary Component development
- Agent Components (integration and pre-prod)

![](./media/image155.jpeg)The following diagram shows the overall process:

As shown in the diagram there are multiple stages with different environments:

1. **Development Environment**: The development environment is where new features and enhancements

are developed and tested on component level;

1. **Integration Environment**: The integration environment is dedicated to integration activities and integration testing before they are promoted to pre-prod;

2. **Pre-Prod Environment**: The pre-prod environment serves as an environment where features are integrated and tested together as a cohesive unit, end to end. This is where load testing is taking place.

A Production environment is not planned for Simpl-Open, just for Simpl-Labs and Simple-Live.

As an overall concept, the release management process is automated using GitLab CI/CD and Argo CD:

1. **Prepare a Release**: A new release version is created following the GitFlow approach on GitLab;

2. **Build and Test**: The extended pipeline stages run to validate the release quality, including E2E testing and extensive security scanning;

3. **Deploy**: Argo CD deploys the release to the target environment;

4. **Verify**: Verify the deployment by running tests and monitoring application logs.

###  24.5. <a name='HelmCharts'></a>Helm Charts

Helm Charts are used to manage components and Kubernetes applications.  Similarly, Helm Charts define the application on Agent level.

1. **Chart Management**: Helm Charts are managed using GitLab CI/CD, allowing for automated updates and versioning;

2. **Deployment**: Helm Charts are deployed to the target environment using Argo CD.

Component development teams release their component by a Helm Chart. By the application of the App of Apps concept, on the Agent level (App) the individual components (Apps) are defined and managed. This is ensured by the configuration of Helm Charts in a hierarchical manner (Agent level configuration overwrites component level configuration).

Benefits of the App of Apps Concept

- **Scalability**: Simplifies managing a large number of components in
    complex agents;

- **Centralised Management**: Enables a single point of control for
    all components;

- **Flexibility**: Supports managing components across multiple
    environments or clusters;

- **Modularity**: Each component remains independently manageable,
    facilitating updates and troubleshooting;

- **GitOps Alignment**: Integrates seamlessly with GitOps workflows
    for declarative management.

###  24.6. <a name='ArgoCD'></a>Argo CD

Argo CD is used to automate the deployment process. It is deployed in each environment to support the release process.

1. **Application Definition**: Define applications in Argo CD's configuration file (application.yaml);

2. **Source Code Management**: Argo CD manage automatic deployments. Deployments happen based on the following triggers: by repo source code change, package registry change and manually. Dev team have the freedom to configure this for their components.

3. **Deployment Strategies**: Choose deployment strategies for each application, such as rolling updates or blue-green deployments.

##  25. <a name='Testing'></a>Testing

The testing process is separated into different phases which are shown in the diagram below. The full test process is described in the testing document.

![](./media/image156.png)

##  26. <a name='MonitoringandLogging'></a>Monitoring and Logging

Monitoring and logging tools are used to track application performance and detect issues:

1. **Prometheus**: A monitoring tool that collects metrics from the environments/ tools and stores them in a timeseries database; Deployed as an agent on all clusters.

2. **Grafana**: A visualisation tool that displays dashboards based on Prometheus data. Centrally deployed on the DevSecOps-tools cluster as a central instance.

3. **Promtail**: will be deployed on the clusters as the agent to discover and gather logs.

4. **Loki**: will be deployed to centrally aggregate and manage collected logs.

Prometheus agents will be deployed to all Kubernetes clusters and connected to the central Prometheus instance (on the DevSecOps tool server) to consolidate metrics. Grafana, deployed on the DevSecOps cluster will use the data available for the Grafana central instance to visualise data.

Metrics data is retained for 1 month.

Currently, email based alerting mechanism is set up in Grafana to notify the operators for events configured in the tool.

Further extension of the infrastructure will be done with the deployment of Promtail and Loki.

##  27. <a name='Backupandrestore'></a>Backup and restore

On the Kubernetes clusters Velero is used for backing up and restoring persistent volumes. The tool is deployed on the following clusters:

| Cluster | Backup policy |
| --- | --- |
| dev-components | WEEKY, DAILY |
| devint-agents | WEEKY, DAILY |
| devsecops-keycloak | NONE |
| devsecops-runners | WEEKLY |
| devsecops-tools | WEEKY, DAILY |
| devsecops-toolstest | NONE |
| preprod-agents | WEEKY, DAILY |

Backup is done for the specific Namespaces configured for the process.
Data restoration is carried out with the same tool.

##  28. <a name='DeprovisionofEnvironments'></a>Deprovision of Environments

Deprovisioning refers to the process of removing or deleting resources that were initially provisioned. In this context, it involves removing the application from the Kubernetes clusters across different environments and deleting the infrastructure managed by Terraform.

For Simpl there are two steps for the deprovisioning: One for the application and the second for the overall infrastructure to shut down Simpl completely.

###  28.1. <a name='Step1:ApplicationDeprovisioning'></a>Step 1: Application Deprovisioning

The application deployed via ArgoCD can be removed by deleting the relevant application resource. This can be achieved using the ArgoCD CLI or the ArgoCD API.

Please note that this process has to be repeated for every instance of the application running on different Kubernetes clusters within each environment.

###  28.2. <a name='Step2:InfrastructureDeprovisioning'></a>Step 2: Infrastructure Deprovisioning

Terraform maintains an up-to-date state file that reflects the current state of the infrastructure. To deprovision the infrastructure, it needs to be destroyed using Terraform.

Terraform offers the \`destroy\` command to delete the infrastructure which was deployed by Terraform. The command compares the state file to the current infrastructure and removes everything that exists.

The command has to be executed for each of the environments separately. This can be done exclusively by the admins of the DevSecOps team for each environment.

If the infrastructure including the DevSecOps-Tools-Cluster is destroyed, also the managed applications like Keycloak, Vault etc. are deleted. Any necessary data must be backed up before this process is started.

# Annexes

##  29. <a name='Annex1-Architecturebuildingblocks'></a>Annex 1 - Architecture building blocks

This Annex provides detailed descriptions of each of the building blocks that form Simpl-Open High Level Architecture.

###  29.1. <a name='Integrationlayerarchitecture-1'></a>Integration layer architecture

| | | |
| --- | --- | --- |
| Resource discovery | Metadata description | Resources (data, application and infrastructure) need a metadata description to be discoverable by consumers. This metadata description informs consumers about the content of the resource, as well as its location, author, usage policy, etc. |
|  | Resource Catalogue | The resource catalogue contains the list of all the available resources (data, application and infrastructure) for the consumers. It ensures that the providers can publish metadata description of their resources and consumers can discover the existing resources in an easy way. |
|  | Search engine | The resource catalogue mentioned above implements query algorithms to facilitate filtering to make it possible to find the best resources based on query parameters and matching metadata descriptions. |
| Access control &amp; trust | Identity provider federation | Provides an identity federation for the participants of Simpl-Open. This block includes the identity information validation, creation and management. |
|  | Authentication provider federation | Federates existing or Data Space specific authentication mechanisms. Participants will access with a specific token whenever consumption or data search is needed, avoiding unapproved access to data. Additionally, it addresses Infrastructure authentication mechanisms. |
|  | User roles | The roles needed to grant permissions and access to determined building blocks within Simpl-Open are assigned at this stage of the Access Control &amp; Trust. Common roles across Simpl-Open enabled Data Spaces will provide interoperability. |
|  | Authorisation | This building block is responsible for handling the permissions of the different users so that it can be defined, what users what actions are allowed to perform on a specific resource. This building block is of crucial importance, as giving a limited access to the necessary users is one of the ways to keep a system secure. |
|  | Security attribute provider federation | For each type of resource, different policies will apply. Often, the providers will define the access policies by assigned security attributes to users. In general, security attribute providers can be third parties. This building block federates the attribute providers. |
|  | Policy Enforcement | This building block ensures that all usage policies are effectively enforced within the Data Spaces. |
|  | Onboarding | Provides the necessary features to submit/ review/approve onboarding requests and deliver to the applicant the necessary security credentials to join a Data Space. |
| Security | Encryption | Supports the creation and management of encryption and decryption, as well as key management in secure vaults. |
|  | Guaranteed authenticity and integrity | Supports the measures in place to ensure end- to-end data integrity, such that actors can validate the authenticity of the delivered information. This building block links to the key management services. |
| Network | VPN | Virtual private networks may be created in order to protect the data traffic of Simpl-Open from external threats. The VPNs are also to be used to transfer data or applications within and across Data Spaces over the public internet. |
|  | Firewall | This building block allows the creation of firewall rules in order to restrict the inbound and outbound traffic of the private networks. It provides an additional protection layer on top of identity and access management. |
| Federation management | Federation orchestration | Provides the means to connect resources in a service network. Manages the operation of networks including processes for monitoring, runtime issues, evaluation, etc. to meet the main principles of interoperability and federation. It also configures the system components of Simpl-Open network to smoothly collaborate in a Data Space. |
| IT Application Framework | Configuration service | This building block provides the necessary feature to configure all the other building blocks of Simpl-Open. |
|  | Circuit breaker | Handle faults that might take some time to recover from, when connecting to a remote service or resource. This can improve the stability and resiliency of a distributed application. |
|  | Microfrontend framework | Micro frontends allow to break down a frontend application into smaller, independent pieces that can each be developed, deployed and scaled separately. |
|  | Policy engine | This building blocks provides technical enabler capability for the Policy Enforcement building block. |
|  | Service mesh | The service mesh building block provides a dedicated infrastructure layer for facilitating service-to-service communications between services or microservices using a proxy. It provides various benefits such as providing observability into communications, providing secure connections and automating retries for failed requests. |

###  29.2. <a name='Datalayerarchitecture-1'></a>Data layer architecture

| | | |
| --- | --- | --- |
| Data sharing | Simple data transfer | Simple data transfer building block is used for the exchange of small to medium sized sets of data between participants. The size of the data is typically less than a few MB’s to 100 MB’s. Simple data transfers can happen synchronously using a single network connection between participants. |
|  | Bulk data transfer | Bulk transfer building block is used for the exchange of large chunks of data between participants. The size of the data is in the range of 100 MB’s and above. Bulk transfer building block typically proceeds as asynchronous processes where data is transmitted in digestible chunks and recombined at the receiver side. Bulk data transfer can be sped up by using multiple network connections. |
|  | Data streaming | Data streaming concerns a specific use case where the data exchange is not a singular occurrence, but should happen periodically. Small chunks of data are continuously being transmitted from provider to consumer.Possible sources for data streaming can be sensors or server logs. The use of data streaming typically coincides with real-time and near real-time data processing. |
|  | Data store connector | The data store connector foresees the integration with the internal data federation of a data provider. This connector foresees integrations with multiple popular data management solutions, such as NTFS file systems, MySQL or PostgreSQL relational databases, MongoDB key-value databases, … |
| Application sharing | Calculation algorithms | Simpl-Open will provide the means to share basic data science algorithms (e.g., linear regression, logistic regression, Random Forest, K-means, …). The participant can download these tools in the infrastructure of their choosing. |
|  | Machine learning models | Simpl-Open provides access to an ecosystem to share machine learning models. This is possible if the providers make these models discoverable and apply the correct access control policies such that consumers are authorised to access these machine learning models. |
|  | Software &amp; apps | In general, Simpl-Open could provide access to any type of software application. An example is a 3D rendering engine that can process the data from Destination Earth. This is possible if the providers make these apps discoverable and apply the correct access control policies such that consumers are authorised to access these machine learning models. |
| Data processing | Data visualisation | Simpl-Open provides access to Open-Source data visualisations tools like d3.js or leaflet. |
|  | Data analytics tools | Simpl-Open provides access to basic data processing tools like Hadoop Ecosystem, Spark and Jupyter notebook to create scripts for processing data and execute these scripts on shared data. |
|  | Anonymisation | To ensure the privacy of data subject, data possibly has to be anonymised before it can be shared to certain data consumers. This anonymisation typically involves aggregating data from multiple data subjects such that individual records cannot be recovered. |
| Data governance | Data lineage | To monitor and ensure data integrity, tracking errors during data processing, it must be possible to show the complete flow of the data, from start to finish. Data lineage provides a complete overview of the actions that have been taken on the data by all participants. |
|  | Data profiling | Data profiling is essentially the execution of the data governance strategy. It involves collecting descriptive statistics on the data, collecting data types, tagging data with keywords and other steps. It helps in analysing data, implementing a data governance strategy and determining data quality. |
|  | Data quality rules | The consumers can assess the data quality of the offered data. The data quality will be described in the data catalogue according to certain data quality rules. These rules can contain attributes like data accuracy, whether data is complete, up to date, or available. |
| Distributed execution | Data distribution management | As Simpl-Open connects data, applications and infrastructure, it should enable a distributed execution of algorithms. This building block manages the distribution of the data assets in such process. |
| Data orchestration | Data orchestration | The main building block for taking siloed data from multiple data storage locations, combining them and making them available to data consumer applications. |

###  29.3. <a name='Infrastructurelayerarchitecture-1'></a>Infrastructure layer architecture

||||
| --- | --- | --- |
| Cloud computing &amp; Edge computing | VM provisioning | Simpl-Open provides an abstraction layer to provision Virtual Machines on the underlying infrastructure. The consumers may select the virtual machine(s) which are the most tailored for their needs regarding a set of parameters (e.g. operation system, memory size, network bandwidth, etc.). |
|  | Container provisioning | Allows the provisioning &amp; deployment of container (images) in order to launch and stop the execution of container-based algorithms, generic applications or custom code. The containers may be preferred over the VMs for the consumers in case the application portability is the most important aspect for them. |
|  | Serverless provisioning | Serverless computing abstracts away most of the OS configuration, maintenance tasks and notion of the underlying instances that software runs on. Simpl-Open offers serverless computing services provided by the infrastructure. |
|  | Block storage | Simpl-Open provides an abstraction layer to provision various kinds of storage on the underlying infrastructure. Block storage provides low level storage capabilities to consumers to store any type of binary data in ordered blocks. |
|  | File system provisioning | Simpl-Open provides an abstraction layer to provision various kinds of storage on the underlying infrastructure. File systems are provided to consumers to store files in structured directories. |
| PaaS services | SQL databases | Standard relational databases. These are the most suitable option for storing primarily structured, transaction-oriented data, in case the structure does not change frequently and when the data integrity is important. The database options provided by Simpl-Open can be Open-Source or commercially licensed. A relevant tool example includes MySQL as the most prominent Open-Source solution in the current market. |
|  | NoSQL databases | NoSQL databases are the best option in case the user needs more flexible schemas and/or horizontal scaling. They also enable faster queries due to the data model. Simpl-Open may offer cloud-native or Open-Source non-relational databases for the users. Among others, tools like Apache Cassandra or MongoDB provide this type of database management |
|| Time series databases | Databases designed specifically for the storage and retrieval of data associated with a timestamp (time series data). These databases are typically the most suitable for storing sensor data, as they can compress, manage and summarise the time series data and handle time-aware queries. As this type of data is useful for monitoring and reporting capabilities, tools like Prometheus and Graphana combined become a powerful stack for this purpose. |
|| Graph databases | Graph databases are built to allow an easy/ performant way to query relationships. Graph databases use nodes to store data entities and edges to store relationships. The best examples are (social) networks or supply chains. |
|| AI provisioning | Simpl-Open may provide abstractions to allow for a simple deployment and execution of AI models. The consumers may select from the AI services provided through Simpl-Open and use them to gain insights from their own data set(s). Many solutions can be found in the LF &amp; AI landscape founded by Linux, for instance TensorFlow. |
|| Blockchain | Simpl-Open will provide blockchain services to enable building applications where a decentralised, shared system of records is needed. Its most important advantages are data integrity, reliability, the speed of the storage, immutability and transparency, therefore, it is ideal for, for example, recording logs for audit and regulatory compliance or documenting payments. |
|| Messaging busses | The messaging busses mediate the message exchange between different systems via a shared set of interfaces (message bus). The sender may publish messages on a queue, which will be transferred to the subscribing receiver(s). Apache Kafka is a relevant solution that specifically implements a messaging system as described. |
|  | Analytics provisioning | This building block enables the consumers of Simpl-Open to access high-level data analytics services without the need to provision the tooling manually (e.g., ETL services, Apache Spark). |
| HPC | HPC | In a later phase, Simpl-Open will provide high performance computing power to enable parallel data processing and the conduction of complex, resource-intensive calculations. |
| Distributed execution | Infrastructure management | The infrastructure management runs and clusters the underlying networked computers from different providers to create the impression that a single and reliable machine is processing the computations. It allows computations to be executed close to where the data is located. |
| Infrastructure orchestration | Infrastructure orchestration | This building block is responsible for automating the provisioning of the infrastructure resources needed for the computations conducted on Simpl-Open. It allows the various infrastructure providers to interconnect and exposes them via a standard interface. |

###  29.4. <a name='Administrationlayerarchitecture-1'></a>Administration layer architecture
||||
| --- | --- | --- |
| Contracts | Licenseasset management | Administrates any topic related to recommended licenses by both Simpl-Open and the Members States, compatibility and harmonisation between the different Data Spaces. |
|  | SLA management | Hosts the mechanism that defines and shares the Service Level Agreements between contractors. Administration capabilities will handle SLA-related issues as well as SLA sharing when required. |
|  | Usage contracts | It administrates the types of resources that will be provided to the consumers by the resource's providers and the conditions which consumers must adhere to. |
|  | Billing | The administration of any topic related to the contract billing, such as conditions or specifications are included in this building block. Specifications may include procedures, due times, quantities, periods of payments, etc. |
| Monitoring | Data usage | Supervision of the amount and type of data flowing through Simpl-Open; and what it is being used for. |
|  | Application usage | Supervision of what are the apps being used by any of the consumers; and how they are being used. |
|  | Infrastructure usage | Supervision of the particular infrastructure resources that are being used. |
|  | Usage policies | Integration of usage control capabilities regarding the policies that can be defined in the environment.These policies will describe the terms and conditions under which apps, data or infra can be used on the consumer side. |
|  | Energy metrics and alerts | Monitoring supervision will be reflected in a functionality that gathers metrics and gives alerts regarding the general state of Simpl-Open in terms of data, app and infra usage in order to optimise energy usage and meet sustainability goals. |
|  | QoS metrics and alerts | Monitoring supervision will be reflected in a functionality that gathers metrics and gives alerts regarding the general state of Simpl-Open in terms of data, app and infra usage, providing information about the quality of service that is being given. |
|  | Performance monitoring &amp; enactment | As a previous stage to the performance reporting building block, usage and resource availability performance is monitored in a real-time basis to feed the information sets needed by the reporting block. |
| Reporting | Performance | Allows the analysis of the performance of each of the functionalities to serve as a source for the general report building block. Along with the monitoring block, provides past performance and history records of the metrics gathered at the monitoring stage. |
|  | Platform usage | Creates reports and supervises the use of the global Simpl-Open platform in both the infrastructure and data layer by the consumers and providers. |
|  | Energy efficiency &amp; sustainability | To support the objective of the Green Deal, this component will provide insights into the energy efficiency and environmental performance of Simpl-Open’s building blocks to ensure that the resources operate in a low power mode. |
|  | Log info extraction | Provides the information needed obtained from sources such as the audit logging helping to generate a comprehensive report of the functionalities. |
|  | Exporting | Exporting building block allows information gathered by the reporting processes to be external and available outside of Simpl-Open environment. |
| Logging | Logging | Record and manage events related to the state of the Simpl-Open agent, the usage of a resource and business events. |
| Audit | Audit | The administrator can investigate the activities taking part in each of the layers of Simpl-Open to further develop a reporting about issues or non-compliant conditions of the resource at data or infrastructure stages. This building block gathers the information of auditing actions performed in Simpl-Open context, allowing to undertake organisational or legal measures that ensure the compliant functioning of Simpl-Open. |

###  29.5. <a name='Governancelayerarchitecture-1'></a>Governance layer architecture

||||
| --- | --- | --- |
| Support | Support page | Consumers will have access to a support webpage with collected and useful documentation regarding Simpl-Open with a FAQ format. |
|  | Ticketin g system | Users will have availability of a ticketing system that logs the issues regarding Simpl- Open to be reported to the administration. |
|  | Helpdesk | Third party contractors can connect with the consumers and providers in case the issues remain unsolved. The governance board will coordinate these three sub-blocks. |
| CSIRT | Incident response | Coordination at the administration layer will give a response to security incidents with proper procedures to restore full Simpl-Open functionality as soon as possible. |
|  | Threat monitori ng | Proactive threat monitoring and follow-up of possible malicious activities affecting Simpl-Open to avoid potential security breaches before they happen. |

##  30. <a name='Annex2-Mappingbetweenfunctionalrequirementsandcomponents'></a>Annex 2 - Mapping between functional requirements and components

While L2 requirements are mapped to functional requirements through the use of components in Jira, the table below provides an extract from this mapping.

![](./media/image157.png)

##  31. <a name='Annex3-Non-FunctionalRequirements'></a>Annex 3 - Non-Functional Requirements

This section provides an initial list of requirements stemming from the Simpl-Open tender specifications and which could drive elicitation of Simpl-Open non-functional requirements.

|  |  |
| --- | --- |
| Req ID | CFN.001 |
| Short Title | Interoperability with existing solutions |
| Description | Simpl shall provide the mechanisms to interoperate with existing solutions, such as the EOSC middleware functionalities, CEF BBs, specific Data Space solutions, and other artefacts. |
| Priority | M |
| Related architectural component(s) | Multiple |
| Source | Preparatory Study "Final Business Requirements" Framework Contract |
| Baseline technologies | API |
| Baseline component | New |

|  |  |
| --- | --- |
| Req ID | CFN.006 |
| Short Title | Business continuity and disaster recovery |
| Description | Simpl shall offer the appropriate mechanisms to ensure its business continuity. Based on the monitored values of the status of the services where it is deployed, as well as the health of its components at all times, Simpl shall take the appropriate actions to provide (semi-automatic) self- healing mechanisms. In the event that automatic self-healing mechanisms cannot be launched, an alarm shall be raised. |
| Priority | M |
| Related architectural component(s) | Orchestration |
| Source | Preparatory Study "Final Business Requirements" |
| Baseline technologies | AI techniques to detect anomalies and concept drifts. Decision Support Systems for the decision-making on the self-healing mechanisms are to be applied. |
| Baseline component | Orchestrator (Kubernetes, OpenNebula or similar) |

|  |  |
| --- | --- |
| Req ID | CFN.009 |
| Short Title | Infrastructure agnostic |
| Short Title | Infrastructure agnostic |
| Description | Simpl shall be deployable on multiple types of deployment models (public, private, hybrid) and providers (e.g., OVH, hyperscalers, other providers). |
| Priority | M |
| Related architectural component(s) | Distributed execution – Infrastructure management |
| Source | Preparatory Study "Final Business Requirements" Framework Contract |
| Baseline technologies | IaC (e.g., Ansible, Terraform) |
| Baseline component | - |

|  |  |
| --- | --- |
| Req ID | CFN.020 |
| Short Title | Encryption mechanisms |
| Description | Simpl shall encrypt data at rest and data in motion following state of the art encryption protocols. |
| Priority | M |
| Related architectural component(s) | Security – Encryption |
| Source | Preparatory study, "Final Business Requirements" |
| Baseline technologies | - |
| Baseline component | - |
