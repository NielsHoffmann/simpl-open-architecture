<table>
<tbody>
<tr class="odd">
<td>
  <img src="./media/image1.jpeg" style="width:7.16667in;height:2.60903in" />
</td>
<td><p>EUROPEAN COMMISSION</p>
<p>DIRECTORATE-GENERAL FOR COMMUNICATIONS NETWORKS, CONTENT AND TECHNOLOGY</p>
<p>Future Networks<br />
Cloud and Software</p>
<p> </p></td>
</tr>
</tbody>
</table>

**Document Control Information**

<table>
<thead>
<tr class="header">
<th>
<p><strong>Settings</strong></p>
</th>
<th>
<p><strong>Value</strong></p>
</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p><strong>Document Title:</strong></p>
</td>
<td>
<p>D1.3.2 Functional and Technical Architecture Specifications</p>
</tr>
<tr class="even">
<td>
<p><strong>Project Title:</strong></p>
</td>
<td>
<p>SC1</p>
</td>
</tr>
<tr class="odd">
<td>
<p><strong>Document Author:</strong></p>
</td>
<td>
<p>Sovereign-X</p>
</td>
</tr>
<tr class="even">
<td>
<p><strong>Doc. Version:</strong></p>
</td>
<td>
<p>1.2</p>
</td>
</tr>
<tr class="odd">
<td>
<p><strong>Sensitivity:</strong></p>
</td>
<td>
<p>Limited</p>
</td>
</tr>
<tr class="even">
<td>
<p><strong>Date:</strong></p>
</td>
<td>
<p>13/05/2025</p>
</td>
</tr>
</tbody>
</table>

**Document history:**
The Document Author is authorised to make the following types of changes to the document without requiring that the document be re-approved:
- Editorial, formatting, and spelling
- Clarification

To request a change to this document, contact the Document Author or
Owner.

Changes to this document are summarised in the following table in reverse chronological order (latest version first).
<table>
<thead>
<tr class="header">
<th>
<p><strong>Revision</strong></p>
</th>
<th>
<p><strong>Date</strong></p>
</th>
<th>
<p><strong>Created by</strong></p>
</th>
<th>
<p><strong>Short Description of Changes</strong></p>
</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p>1.2</p>
</td>
<td>
<p>13 May 2025</p>
</td>
<td>
<p>Sovereign-X</p>
</td>
<td>
<p>Final version - Re-submitted for Acceptance</p>
</td>
</tr>
<tr class="even">
<td>
<p>1.1</p>
</td>
<td>
<p>12 May 2025</p>
</td>
<td>
<p>Sovereign-X</p>
</td>
<td>
<p>Final version - Re-submitted for Acceptance</p>
</td>
</tr>
<tr class="odd">
<td>
<p>1.0</p>
</td>
<td>
<p>18 Apr 2025</p>
</td>
<td>
<p>Sovereign-X</p>
</td>
<td>
<p>Final version - Submitted for Acceptance</p>
</td>
</tr>
<tr class="even">
<td>
<p>0.1</p>
</td>
<td>
<p>31 Dec 2024</p>
</td>
<td>
<p>Sovereign-X</p>
</td>
<td>
<p>SfR M12 first Iteration - Submitted for Review</p>
</td>
</tr>
</tbody>
</table>

**Configuration Management: Document Location**

> The latest version of this controlled document is stored in [D1.3.2 > Functional and Technical Architecture Specifications](#_bookmark0).
>
> **DISCLAIMER**
>
> As communicated and agreed with DG Connect, this deliverable is prepared with a new approach (still under definition and development with PSO) based on Confluence and Jira tools, using currently the temporary Sovereign-X Confluence and Jira with its limitations. The exports format, process, templates and the associated review process must still be defined on the future PSO Confluence and Jira tools, and hence Sovereign-X recommends that all comments related to template, format, navigation, etc. issues are postponed for later implementation of the final PSO Confluence/Jira.

Table of Contents
-----------------

[TOC]

# Introduction

## Scope of this document

The purpose of this document is to describe the functional and technical architecture of Simpl-Open, following the approach further described in the Architecture Approach section. It includes the following content (non-exhaustive list):
- A high-level overview of Simpl-Open architecture vision.
- A description of Architecture Principles, Assumptions and Decisions that drive the Simpl-Open architecture.
- A description of the Simpl-Open architecture from a business, application, data and technology perspective, each of them described using appropriate diagrams (BPMN, ArchiMate, UML).
- A description of the Simpl-Open security architecture.

## Target Audience

The intended audience of this document comprises people involved in the architecture, design, integration, testing and maintenance of Simpl-Open.

It mainly targets architects, but can also be helpful for developers, testers and other stakeholders involved in Simpl-Open, as well as stakeholders involved in Simpl-Live or other data spaces interested in integration of Simpl-Open.

## Changes with respect to the previous version

- User Interfaces section added into the Simpl-Open Application Architecture
- Custom Components Data Model section added into the Simpl-Open Data Architecture
- Simpl-Open Security Architecture enhanced
- UI/UX Style Guide referenced in the UIs section The included page could not be found.

## Simpl-Open Description

With the ongoing exponential growth of data, there is a pressing need within the European Union to provide access to resilient and competitive data storage and processing capacities for both the private and the public sector. In particular, the European Commission aims to address the need for more data sharing and decentralised data processing closer to the user (at the edge). It is also critical to deploy EU data services in the public and private sectors to grant Europe a leading status as a data-driven society and improve data usage within the European Union. The data services of various organisations within the same industry sector should be abstracted into sector-specific Data Spaces. This could bring several benefits, such as greater productivity, improvements in health and well-being, adaptation to environment and climate change, transparent governance and convenient public services.

To support the above-mentioned objectives, the European Commission is creating an Open-Source, multi-vendor, large-scale, modular and interoperable middleware called "Simpl-Open". Simpl-Open will be the basis for a European Cloud Federation enabling the operation and interconnection within and in between various European data spaces and the safe migration of the users to the cloud.

Simpl-Open will federate data, application and infrastructure across the European Union with secure, resilient, energy efficient and accessible cloud-to- edge capabilities. It will allow EU stakeholders to pool together resources to create more business value, increase resource usage efficiency and reduce costs and duplication of efforts.  Simpl-Open considers both the public sector as well as EU business as core stakeholders. Using the features provided by Simpl-Open, an open marketplace for EU resources will be created that enables energy-efficient reuse of efforts achieved by other EU participants.

The following figure displays how the architecture vision of Simpl-Open maps the five actor groups (see definition in Actors section) and different Data Spaces:

<img src="./media/image6.png" />

At the core of Data Spaces lie the five types of actors that Simpl-Open considers. These actors are a symbolic representation of a distributed network of cooperating parties in an open ecosystem.  Simpl-Open, represented by the Simpl-Open Agent, spans across these actors, enabling asset sharing between them. It provides common services on which Data Spaces can be built. Simpl-Open stays agnostic to the specifics of a particular Data Space, allowing additional Data Space specific services to be added on top of Simpl-Open. This added layer can, for example, contain standards on data representation, enforce common quality certifications, or define peer review rules to assess data quality. The Data Space specific services tailor the ecosystem beyond simple sharing of assets; they make sure those assets become valuable to participants.

Simpl-Open does not only aim to be used to build Data Spaces, it also creates interoperability between Data Spaces. As multiple Data Spaces incorporate Simpl-Open, Data Spaces become more connected. This enables services to cross the boundaries of specific Data Spaces. Such services will initially be more limited, as Simpl-Open cannot capture the details of all different Data Spaces. It will be up to the user to deal with the specifics of each Data Space in interpreting the assets that it obtains. To make this illustrative view more tangible, the following figure presents an example of how a set of distributed actors might interconnect to form a Data Space. It is important to note that this figure displays one possible scenario of many possible ways different participants might interact. The number of participants in a Data Space or the number of stakeholders behind a single actor is only limited by its technical feasibility. This implies that large numbers of participants and stakeholders can interact simultaneously.  The Simpl-Open Agent in the figure serves as an abstract component that actors need to deploy to become part of the Data Space.

<img src="./media/image7.png" />

It is important to note that each of these displayed actors are an abstraction to the internal systems of one or more stakeholders. The deployment of Simpl- Open in a Data Space can have various degrees of granularity. The stakeholder behind an actor can be an individual user that has the capabilities to deploy a Simpl-Open Agent or can be an entire data sharing initiative on its own. It is up to the Data Space governance authority to decide how Simpl- Open best provides value and what level of granularity of the deployment fits best.

## Data Space Concepts

This section defines general concepts that are necessary for a good understanding of the Simpl-Open documentation and ecosystem in general.

### Actors and Data Space Deployment

As described above, a Data Space consists of **actors** (individuals or entities) who need to interact with each other. In Simpl-Open, it is assumed that individuals (called **end-users**) are always part of an entity (called **participant**). A participant can operate one or multiple **node**(s) which represent a distinct and/or isolated set of IT resources and can participate to different Data Spaces with various participant **roles** (including Data Provider, Application Provider, Consumer, Infrastructure Provider and - exactly one - Governance Authority). Nodes can also be spread across physical locations.

Example: a university (= **participant**) which embodies students, researchers or accountants (= **end-users**). The university has a dedicated network (with connected IT resources) for its sciences department (= the sciences **node**) hosted in Paris (= **physical location**) and a dedicated network for its economy department (= the economy **node**) hosted in Rome (= **physical location**). The sciences department might want to offer the results of its researches (= data provider **role**) to a science-related Data Space while the economy department might want to consume data (= consumer **role**) from an economy- related Data Space.

**Simpl-Open Agent** is a middleware, to be deployed on each node, acting as a local gateway for secure communication within a Data Space.

The following diagram illustrates this deployment view:

<img src="./media/image8.png" />

The following diagram translates the above deployment view into a data domain model to better understand the relationship and cardinality between the different entities.

<img src="./media/image9.png" />

### Data Space Participant: Tier I and Tier II

Only the HL concepts of Tier I and Tier II are presented here as it is required for a good understanding of the next sections. More details can be found in the Simpl-Open Application and Technology Architecture, especially related to Domain 1.  Identification, authentication and authorisation are of paramount importance within a Data Space.  The identification must be supported by the governance authority. This authority is in charge of reviewing the identity details of organisations that want to participate in the Data Space. If the authority approves the participation of and organisation in the Data Space, it provides a proof of identification that the organisation installs in its Simpl-Open Agent. With this proof, the participant authenticates itself to other Data Space participants and other participants define authorisation rules based on the verifiable identity.

The identification system plays an important role in two functionalities of Simpl-Open:

1. Establish secure communication channels;

1. Provide the information on which participants can base themselves to define access and usage policies.

To keep the identification system manageable in a large-scale  environment, the identification is split into two tiers:

1. The **first tier** manages the identification, authentication and  authorisation of the organisation's members (humans or machines)  to use the Simpl- Open Agent of their organisation;

1. The **second tier** identifies and authenticates the organisation as a whole in the Simpl network.

The figure below depicts this two-tier approach:

<img src="./media/image10.jpeg" style="width:7.00386in;height:1.96219in" />

In the **first tier**, the Simpl-Open Agent connects to the preferred IAA system of the organisation: EU Login, eID, Microsoft AD, OpenID Connect, etc. This mechanism is already well established and not unique to Simpl.

The **second tier** involves the machine-to-machine authentication and identification of an organisation in the Simpl network. Each organisation holds an "Identity" file to support the identification, authentication and authorisation of the organisation in the Data Space. Recalling the two functionalities that the IAA supports, the necessary content of this Identity file becomes apparent:

<img src="./media/image11.png" /> For the **establishment of a secure communication channel between participants (1)**, the Identity file should contain a proof of the organisation’s public key. Each Data Space participant will create a cryptographic public/private keypair that is used in the asynchronous authentication mechanisms needed to establish a communication channel. An example of how such a secure communication channel can be established is the well-known TLS/SSL protocol. The Identity file associates the public key of an organisation to its identity. Proving the identity of the organisation then becomes proving the possession of the private key that belongs to the respective public key. This way, the organisation can be authenticated in the network and a secure communication channel can be established.

<img src="./media/image2.png" /> **Access control and authorisation by providers (2)** can be performed based on custom identity attributes of an organisation. Examples of such attributes are the organisation name, geographical location, whether it is a private or public institution, etc. Based on these attributes, providers can define access and usage policies for their resources. For example, a provider can open a resource to all public institutions, or to all participants from a specific Member State. On the other hand, the access control policies can be more stringent and access is only allowed for a specific organisation. The Identity file proves the attributes of an organisation and, as such, ensures the trust on which a provider can rely to enforce their access control.

### Access Control & Trust

How IAA works at a high level:

1. **Roles** are used to enforce **RBAC** (role-based access control) to end users that access Simpl-Open functionalities in tier 1;

1. **Identity Attributes** are used to enforce **ABAC** (attributes-based access control) in the agent-to-agent (node-to-node) communication in tier 2;

1. **Assignable Identity Attributes** are used to be assigned to **Roles** enabling end users belonging to those roles to act on behalf of the Participant in a certain context.

**Second Tier IAA - X.509 certificates with dynamic attribute provisioning**

For clarification purposes, next an example is shown on how Tier II
will work in practice:

**1.1 -** John Doe logs into the **Consumer** IAA Tier 1 System.

**1.2 -** IAA Tier 1 System retrieves user roles from Simpl-Open Agent **User roles** module and assign to **John Doe** the rights to access the Data Space functionality through **Consumer**'s Simpl-Open Agent, from now on all actions performed by **John Doe** are actually performed by the Simpl-Open Agent of **Consumer** which in turn interacts with the other Simpl-Open Agents (Provider and/or Data Space built-in capabilities).

**2.1 -** John Doe makes the infrastructure request to the **Provider** Simpl-Open Agent that validates it against the **Access Control and Trust** capability.

**2.2 -** **Provider** and **Consumer** authenticate each other using the mutual x509 TLS Authentication.

**2.3 -** **Provider** and **Consumer** verify validity of the x509 certificate through the **Identity provider federation.**

**2.4 -** **Provider** enforces access control policy based on embedded identity attributes and authorise **Consumer** Simpl-Open Agent.

**2.5 -** **Consumer** requests his own identity attributes ephemeral proof to **Identity provider federation**.

**2.6 -** Identity provider federation** responds to **Consumer** ephemeral proof with identity attributes.

**2.7 -** **Consumer sends** ephemeral proof with identity attributes to **Provider**.

**2.8 -** **Provider** checks and validates the ephemeral proof, then enforces access control policy based on embedded identity attributes and authorises **Consu mer** Simpl-Open Agent.

**3.1 -** Once verification against **Access Control and Trust** is successfully passed, the **Provider** uses his own **Infrastructure/User data services** module to fulfil received requests:

**3.2 -** **Provider** checks the policies querying **Contracts** module.

**3.3 -** **Provider** enforces retrieved contract policies.

**3.4 -** Activate the **Provisioning** module to fulfil the requested resource.

**4 -** **Provider** returns an affirmative response to **Consumer** request.

The process explained above is depicted below :

<img src="./media/image12.png" /> 

### Connector

The [IDSA Reference Architecture Model](https://docs.internationaldataspaces.org/ids-knowledgebase/ids-ram-4/layers-of-the-reference-architecture-model/3-layers-of-the-reference-architecture-model/3-1-business-layer/3_1_1_roles_in_the_ids#basic-roles-in-the-international-data-space) defines the connector as being the technical core component required for a participant to join a Data Space.

[DSSC](https://dssc.eu/space/bv15e/766062287/7%2BInteroperability) defines the connector as a technical software component that is run by (or on behalf of) a participant and that provides connectivity with similar components run by (or on behalf of) other participants, to enable the secure and trusted sharing of data.

<span id="_bookmark7" class="anchor"></span>A connector can provide more functionality than what is strictly related to connectivity. The connector can offer technical modules that implement data interoperability functions, authentication interfacing with trust services and authorisation, resource description, contract negotiation, etc.

DSSC uses “participant agent services” as the broader term to define these services.

[DSSC](https://dssc.eu/space/BVE/357075035/Functional%2BOverview%2Bof%2BComponents) also distinguishes the 2 major components that make up a connector:

- The **control plane** is responsible for deciding how data is managed, routed and processed. For example: the control plane handles the identification of users and the handling of access and usage policies.

- The **data plane** handles the actual exchange of data.

This implies that the control plane by its nature can be standardised to a high-level, while the data plane is likely to be different for each Data Space (as different types and sorts of data exchange take place in each Data Space).

The data plane needs to be integrated with the control plane to ensure that it can work with the necessary control mechanisms.

DSSC identifies the different categories of components within a Data Space, making a distinction between the (1) participant agent (= connector in DSSC vocabulary) and (2) shared services:

<img src="./media/image13.png" />

Within the control plane, several components can be identified:

- A Participant Wallet: providing participants with the ability to store and exchange identities and other attestations. For instance in the form of Verifiable Credentials.

- A Data, Services & Offerings Catalogue: providing participants with the ability to share (on a technical level) the data, services and offerings which are provided through the data plane.

- Components for Contract Negotiation: providing participants with the ability to share data access and usage policies with others in the Data Space and to enforce these on the data plane. For instance: to create an authorisation registry, which - based on policies - can determine who gets access to a certain data set or service.

On the data plane there is the actual transfer process. As indicated before, the data plane is likely to be highly application specific. It should however work in conjunction with the control plane, e.g. to ensure that no data sharing can start before certain conditions are met (identification, contract negotiation, etc.).

> Note that components of the connector can have different granularities. They can be conceived as an integrated component, but they can also consist of multiple (packaged) components (e.g. with a separated, but linked, component for Participant Wallet).

Concretely for Simpl-Open, a connector is used to implement the 3 parts of the IDSA Data Space Protocol :

1. Publication and request of catalogue items - mapping to Data, Services & Offerings Catalogue component of the control plane ;

1. Contract negotiation - mapping to Contract Negotiation component of the control plane;

1. Data transfer process - mapping to the Data Plane.

The control plane of the connector is also used as orchestrator between the 3 parts.

The current implementations of connectors do not cover all the needs envisioned in Simpl-Open and therefore extension points are planned, for instance, to cover the infrastructure provisioning.

## Architecture Framework

### Architecture Approach

The architecture of Simpl-Open is created using a layered approach, inspired by the TOGAF methodology, which is reflected in the structure of this document:

1. Business Architecture - describes how Simpl-Open should achieve its business goals and respond to the strategic drivers set out in the Architecture Vision. This layer was already defined in the preparatory study and this document only provides an update on the functional capabilities (which have evolved since then) and revisited concepts of business processes.

1. Application Architecture - develops the target application architecture of Simpl-Open that enables the business architecture and the architecture vision, in a way that addresses the requirements. It identifies architecture components through Solution Views (business process-based approach, both static and dynamic) and Deployment Views (agent type-based approach, static only).

1. Data Architecture - presents data entities and/or collections and how they are structured within the system.

1. Technology Architecture - develops the target technology architecture that enables the application architecture to be delivered through technology components and technology services. Each application building block is mapped to a technology implementing the capabilities. Just like for the application architecture, both Solution and Deployment Views are defined.

1. Security Architecture - covers the security aspects of the architecture.

The list of architecture principles to which Simpl-Open adheres is presented in the next section. Some of the architecture patterns used are also described in Annex 3 - Architecture Patterns.

> <img src="./media/image14.png"/> The source of the ArchiMate diagrams presented in this document are available as an [Archi](https://www.archimatetool.com/) model, versioned in the Simpl-Open repository.  More information on how the model can be accessed is available [here](https://github.com/archimatetool/archi-modelrepository-plugin/wiki).

### Architecture Principles

Simpl-Open is designed upon ten architectural principles. Each of these principles is applied throughout Simpl-Open’s design. They are all equally important to the design. The following figure provides an overview of these principles:

<img src="./media/image15.jpeg" style="width:5.13244in;height:2.36156in" />

- **Federation**: Federated systems describe autonomous entities, tied together by a specified set of standards, frameworks, and legal rules. Simpl- Open should federate data, infrastructure and applications. This principle is key to enable interoperability and information sharing among the different entities that will be part of Simpl, while giving maximum autonomy to service owners.

- **Modularity**: The architecture of Simpl-Open needs to be defined in a modular way which allows the replacement or addition of components without affecting the rest of the system. This also provides the possibility to implement every component with a different open-source technology. Through modularity, Simpl-Open users are able to deploy a specific subset of components that are tailored for their purposes.

- **Loose coupling**: Components and services should have minimal dependencies on each other. Standardised, business-oriented APIs make sure consumers are not impacted by changes to services. This allows service owners to change implementation, switch out components, or modify data records behind the APIs without downstream impact to end users. This principle ties in with the *modularity* and *resilience* principle.

- **Resilience:** Components of the architecture must be fault tolerant, such that failures in one of them will have minimal impact on other components. Single points of failure need to be avoided to the maximum extent possible as the main objective is achieving a distributed architecture.

- **Openness & agnosticism**: The open specification allows insights into all parts of the architecture without any proprietary claims. It makes adding, updating or changing components easy for all users. Services should be provided irrespective of specific technologies and should be executable in all environments.

- **Composability & extensibility**: Simpl-Open's architecture should allow services to deliver value to the business in different contexts, providing the necessary tools to facilitate their composition together with other services to form new aggregated services. Simpl-Open remains open to iterative growth allowing the addition of new services and capabilities that fit future use cases to the platform. An open development community should be promoted in order to enable the contribution of new features that extend Simpl-Open's functionalities by its members.

- **Interoperability**: Simpl-Open enables interoperability between its participants to share resources in a well-specified manner. The architecture should describe the technical means to achieve this and be agnostic to the specific implementation details of each participant.

- **Scalability & elasticity**: Simpl-Open provides the means to accommodate larger workloads and allow new entities and users on the platform without affecting the performance. Both vertical scaling – i.e. the practice of adding more resources to a single node – and horizontal scaling – i.e. the process of duplicating nodes – should be possible. Simpl-Open’s performance should be able to follow user demand without deteriorating.

- **Security, privacy & trust**: Users of Simpl-Open must be confident that when they interact with other entities they are doing so in a secure and trustworthy environment and in full compliance with relevant regulations. Data confidentiality, availability and integrity must be guaranteed.
Privacy of data subjects, Simpl-Open users, or individuals must be assured.

- **Discoverability**: All services that are deployed in Simpl-Open will be ‘publicly’ exposed and discoverable in a service registry or catalogue. In this context, ‘public’ is seen as visible by all approved participants of a Data Space, not the public internet. Services will adhere to a service description, providing interested parties with a clear understanding of their business purpose and technical interface.

These architecture principles are completed with coding principles which can be found in the Development Handbook

### Assumptions and Architecture Decisions

> <img src="./media/image14.png" /> This information is based on currently available information tailored for MVP (December 2024 release) only.

**Assumptions**

<table>
<thead>
<tr class="header">
<th>
<p><strong>ID</strong></p>
</th>
<th>
<p><strong>Topic</strong></p>
</th>
<th>
<p><strong>Assumptions</strong></p>
</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p>AS M- 01</p>
</td>
<td>
<p>Data Space data management (downloading data vs using it)</p>
</td>
<td><ol type="1">
<li>
<p>Infrastructure provider is a mandatory intermediary to enable security of data processing.</p>
</li>
<li>
<p>It is the responsibility of the infrastructure provider to setup access control on the provisioned infrastructure tenant for the consumer.</p>
</li>
<li>
<p>It is the responsibility of the data provider to setup policy enforcement measures (e.g. restricting download) on the infrastructure tenant for the consumer.</p>
</li>
<li>
<p>In the case where data from the data provider is downloaded directly by the consumer (without an infrastructure provider involved), then the "technical enforcement" is replaced by a "legal enforcement".</p>
</li>
</ol></td>
</tr>
<tr class="even">
<td>
<p>AS M- 02</p>
</td>
<td>
<p>Possible data sharing scenarios</p>
</td>
<td>
<p>The following scenarios to share data exist:</p>

<ol type="1">
<li>
<p>Simple Data Download:</p>
</li>
</ol>

<p>Data Provider is willing to offer the possibility of downloading the dataset to the consumer. The contract will create some legally binding usage policies. in scope for the MVP.</p>

<ol start="2" type="1">
<li>
<p>The data/app provider offers one, or a bundle of infrastructure instances that host both the data, and the application that can process the data. The consumer still has the possibility of downloading the data, but the contract may prevent it or put limitations/usage policies on it. not in scope for the MVP (but could be implemented in the future).</p>
</li>
<li>
<p>The data/app provider offers a bundle of infrastructure instances that host the data and the application that process the data separately. The access will be provided only to the application (or the infra instance that hosts the application). The consumer cannot access the data, and as part of the contract they shouldn't even try. in scope for the MVP.</p>
</li>
<li>
<p>Compute to Data or loading the data in confidential memory enclaves (such as Intel SGX). An advanced version of Scenario 3, with more technical complexities. not in scope for the MVP (but could be implemented in the future).</p>
</li>
</ol></td>
</tr>
<tr class="odd">
<td>
<p>AS M- 03</p>
</td>
<td>
<p>Actors with multiple participant roles</p>
</td>
<td><ol type="1">
<li>
<p>One agent per participant role (i.e. multiple agents required if a participant plays multiple roles in the Data Space).</p>
</li>
<li>
<p>One standard deployment script per type of participant will be provided.</p>
</li>
</ol></td>
</tr>
<tr class="even">
<td>
<p>AS M- 04</p>
</td>
<td>
<p>Distinction between Certificate</p>
<p>/Credentials</p>
</td>
<td>
<p>There is a clear distinction between credentials for securing the Data Space (Tier 1 and 2 IAA) and the credentials for signing SDs and contracts (legally binding signature).</p>
</td>
</tr>
<tr class="odd">
<td>
<p>AS M- 05</p>
</td>
<td>
<p>Data sharing connector</p>
</td>
<td><ol type="1">
<li>
<p>A connector agnostic "Asset Manager" will be developed, which can access different storage types and handle the data transfer. For the MVP, existing plugins of the EDC connector will be used (such as the S3 object storage extension, that can handle access management and data transfer, in case of contracting). The asset manager will be a module of the agents.</p>
</li>
<li>
<p>The combination of the connector (any) and the asset manager will be a part of the agents, for example the consumer and the provider agent.</p>
</li>
</ol></td>
</tr>
<tr class="even">
<td>
<p>AS M-06</p>
</td>
<td>
<p>Contract signature</p>
</td>
<td>
<p>For the MVP, only a dummy signature will be used (not a legally valid one).</p>
</td>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p>AS M- 07</p>
</td>
<td>
<p>Usage of a Data Space connector</p>
</td>
<td>
<p>Any communication/transfer between agents will be done via Data Space connectors. They are responsible to implement the 3 aspects of the Data Space Protocol (DSP):</p>
<ol type="1">
<li>
<p>registering and requesting service offerings in/from the catalogue;</p>
</li>
<li>
<p>negotiation of a contract;</p>
</li>
<li>
<p>enabling consumption of service offerings.</p>
</li>
</ol></td>
</tr>
<tr class="even">
<td>
<p>AS M- 08</p>
</td>
<td>
<p>Storage attached to VMs and containers</p>
</td>
<td>
<p>It is assumed that VMs and containers always have an attached storage.</p>
</td>
</tr>
<tr class="odd">
<td>
<p>AS M- 09</p>
</td>
<td>
<p>Type of storage supported</p>
</td>
<td>
<p>It is assumed that Simpl-Open only supports natively S3-compliant storage but is extensible to support other storages (offering an API).</p>
</td>
</tr>
<tr class="even">
<td>
<p>AS M- 10</p>
</td>
<td>
<p>Deployment and termination of built-in applications</p>
</td>
<td>
<p>It is assumed that the application is always deployed and terminated together with the infrastructure resource as part of deployment script.</p>
</td>
</tr>
<tr class="odd">
<td>
<p>AS M- 11</p>
</td>
<td>
<p>Type of built-in application deployment supported</p>
</td>
<td>
<p>It is assumed that Simpl-Open only supports natively applications deployed on Kubernetes but is extensible to support other platforms (offering an API).</p>
</td>
</tr>
<tr class="even">
<td>
<p>AS M- 12</p>
</td>
<td>
<p>Supported infrastructure resources</p>
</td>
<td>
<p>It is assumed that Simpl-Open only supports natively: S3-compliant storage</p>
<p>Kubernetes containers platform VMWare virtual machines</p>
<p>but is extensible to support other platforms (offering an API).</p>
</td>
</tr>
</tbody>
</table>

**Architecture Decisions Record (ADR)**

<table>
<thead>
<tr class="header">
<th>
<p><strong>ID</strong></p>
</th>
<th>
<p><strong>Title</strong></p>
</th>
<th>
<p><strong>Context</strong></p>
</th>
<th>
<p><strong>Decision</strong></p>
</th>
<th>
<p><strong>Consequence</strong></p>
</th>
<th>
<p><strong>Date</strong></p>
</th>
<th>
<p><strong>Decision Maker</strong></p>
</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p>ADR- 01</p>
</td>
<td>
<p>API</p>
<p>Guidelin es</p>
</td>
<td>
<p>One of the base principles of Simpl is interoperability, and in this respect, REST API guidelines should be established.</p>
</td>
<td>
<p>The decision is to use :</p>
<p>- the <a href="https://www.belgif.be/specification/rest/api-guide/">BelgIF API Guidelines</a> but be pragmatic about it and only address the most important guidelines which have been documented in the APIs section of this document.</p>
<p>- these guidelines are compliant with the European Interoperability Framework (EIF), which promotes Interoperability (one of the core Simpl-Open principles).</p>
<p>- <a href="https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html">OWASP Security cheat sheet</a> and the <a href="https://owasp.org/www-project-api-security/">OWASP API Security project</a></p>
<p>- these additional guidelines will promote Security (another of the core Simpl-Open principles).</p>
<p>- OpenAPI definitions are stored in GitLab in yaml format.</p>
</td>
<td>
<p>The guidelines should be implemented for each custom-built component in Simpl- Open.</p>
</td>
<td>
<p>29 Nov</p>
<p>2024</p>
</td>
<td>
<p>DG Connect</p>
</td>
</tr>
<tr class="even">
<td>
<p>ADR- 02</p>
</td>
<td>
<p>PostgreS QL</p>
<p>Deployment Model</p>
</td>
<td>
<p>The different patterns to persist data in the Simpl-Open microservices architecture are:</p>

<ol type="1">
<li>
<p>a (database) cluster per service</p>
</li>
<li>
<p>a database per service (co-hosted on the same database cluster)</p>
</li>
<li>
<p>a shared database (with schema or table per service)</p>
</li>
</ol>

<p>Option 3 has not be further analysed as it creates tight coupling between services and goes against the architecture principles of Simpl-Open.</p>
</td>
<td>
<p>The decision is to select option 2 (a database per service) as default option for the development of Simpl-Open.</p>
<p>Note: this decision does not prevent the final data space user to change the deployment model that best fits its interests.</p>
</td>
<td>
<p><strong>Pros</strong></p>
<p>Fault tolerance at node level (loss of a pod is compensated by its replicas); Logical data segregation between services;</p>
<p>Less operational complexity; More optimal resource allocation;</p>
<p>Less expensive; Provide loose coupling; Provide modularity; Allow horizontal scalability.</p>
<p><strong>Cons</strong></p>
<p>No fault tolerance at cluster level (lost of the entire</p>
<p>StatefulSet impacts all services);</p>
<p>No physical data segregation between services.</p>
</td>
<td>
<p>23 Jan</p>
<p>2025</p>
</td>
<td>
<p>DG Connect</p>
</td>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p>ADR- 03</p>
</td>
<td>
<p>Notificati on service</p>
</td>
<td>
<p>In certain cases, notifications need to be sent to end-users. E.g. when an onboarding request is created, a notary of the GA should be notified.</p>
<p>It is important to distinguish notifications from asynchronous call-backs.</p>
<p>For notifications, the Simpl-Open custom-built components need a way to generate events.</p>
<p>Assumption: in data spaces the likelihood of asynchronous processing is high due to the federated nature.</p>
<p>Following options have been considered:</p>

<ol type="1">
<li>
<p><strong>independent and synchronous notification microservice</strong>: In this option, a new independent microservice is built and is triggered synchronously over a REST API.</p>
</li>
<li>
<p><strong>independent and asynchronous notification microservice</strong>: In this option, a new independent microservice is built and is reacting asynchronously on messages posted on Kafka.</p>
</li>
<li>
<p><strong>notification java library</strong>: In this option, a reusable java library so sends notifications which can be integrated into any application component that needs it. The library should encapsulate the logic for sending notifications and should be injectable as a dependency into other java applications (same model as the one built for the Log4J wrapper).</p>
</li>
</ol></td>
<td>
<p>The decision is to select option 2 (independent and asynchronous notification microservice).</p>
</td>
<td>
<p><strong>Pros</strong></p>
<p>Fault tolerant by default (message- driven); Operational complexity: centralised</p>
<p>configuration and credentials management.</p>
<p>Provide loose coupling; Provide modularity; Allow horizontal scalability.</p>
<p><strong>Cons</strong></p>
<p>Operational complexity: an additional microservice to maintain; Interoperability: Kafka producer required to integrate (less standard).</p>
</td>
<td>
<p>23 Jan</p>
<p>2025</p>
</td>
<td>
<p>DG Connect</p>
</td>
</tr>
</tbody>
</table>

# Simpl-Open Business Architecture

## Actors

An actor refers to an entity or participant that interacts with the system. Actors can be users, applications, Simpl-agent, etc. They play specific roles and have distinct permissions within the Data Space ecosystem.

The following context diagram introduces the main actors that will interact with each other using Simpl-Open and their interactions.

<img src="./media/image18.jpeg" />

These actors are defined as follow:

| Actor                | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Application Provider | The application providers cover all the Data Space actors offering applications to the consumers or any other type of participant. The term “application” is used in a rather broad sense in this document and it covers any sort of executables including applications, as well as algorithms, such as a trained AI model that users can leverage to analyse their data. Application providers can also define the access control policies regarding their resources and bill the users for their usage. |
| Data Provider        | This category covers all the Data Space actors offering data to the consumers. They can share one or more data sets and regulate the access and usage over the data with the help of policies. In order to compensate the data usage, the data providers can also bill the Data Space consumers. An example of a data provider can be an energy network operator sharing data on the energy grid load towards energy production facilities (who act as consumers) for production optimisation application.              |
| Infrastructure Provider | The infrastructure providers offer infrastructure resources and services to the consumers (or possibly to any other type of participant) to enable them to process the data provided by the data providers. They can, for example, launch virtual machines or containers and run applications, algorithms, or other executables on top of the underlying infrastructure. Similarly to the data providers, the infrastructure providers can define access control policies for the infrastructure resources and bill the middleware users for their usage. |
| Consumer             | A consumer aims at using data, applications and infrastructure shared by providers. They can search for these and use them as allowed by the policies. For data, this means typically either using them online by utilising the infrastructure and applications provided by application and infrastructure providers, or if policy allows, download them for local usage.                                                                                                                                                                                                 |
| Governance Authority | The Data Space participant that is accountable for creating, developing, operating, maintaining and enforcing the governance framework for a particular Data Space.                                                                                                                                                                                                                                                                                                                                                                                                                                                               |

> 1[https://dssc.eu/space/Glossary/176553985/DSSC+Glossary+%7C+Version+2.0+%7C+September+2023](https://dssc.eu/space/Glossary/176553985/DSSC%2BGlossary%2B%7C%2BVersion%2B2.0%2B%7C%2BSeptember%2B2023)

## Simpl-Open Functional Architecture

The following diagram presents Simpl-Open functional architecture.

An agent per type of participant is represented and the functional components are represented as ArchiMate services.

<img src="./media/image19.jpeg" />

Below are described all the functional components presented on the diagram, how they implement the building blocks from the high-level architecture, and how they interact between them. These interactions are highlighted with numbers on the diagram, which are linked to the below description through the purple numbers between brackets.

The **Onboarding** component implements the Onboarding building block: it provides the functionalities to submit, review and approve onboarding requests and deliver to the applicant the necessary security credentials to join a Data Space.

Both consumers and providers (data/application/infrastructure) can request to join a Data Space through the **Onboarding** component (**1**). This component allows the governance authority to control the required onboarding documents and approve/reject the onboarding request (**2**). If approved, the onboarding component sets up accesses and rights into the **IAA** component of the Governance authority (**3**) and delivers security credentials to the applicant (**4**).

The **IAA** component implements the Identity Provider Federation, Authorisation, Security Attribute Provider Federation and User Roles building blocks: it serves as a security intermediary for all communications between actors and components of Simpl-Open.

Once a participant has received security credentials from the **Onboarding** component, they install the credentials into their own **IAA** component (**5**). Once installed, the **IAA** component of all participants is federated, using the **IAA** component of the governance authority as trust anchor (**6**). In reality, the **IAA** co mponent is connected to any single component of Simpl-Open as any interaction with the agent must be authorised and authenticated. For the sake of keeping the diagram readable, the relations between the **IAA** component and all the other components are not represented on the diagram.

The **Vocabulary Management** component implements part of the Metadata Description building block: it serves to harmonise the vocabularies in the Data Space, by providing the definition of metadata representation and, if required, the data representation standards.

The governance authority defines the vocabularies through the **Vocabulary Management** component (**7**).

The governance authority defines the schemas through the **Schema Management** component (**8**).

The **Schema Management** component implements another part of the Metadata Description building block: it provides the functionalities to define the ontologies and schema of the resource description (i.e.  what properties can/should be part of it, what are their types, constraints and vocabulary).

The **Resource Offering Editor** component implements the last part of the Metadata Description building block. It provides the functionalities to create and sign resource descriptions (in the form of Self-Descriptions). It remains up to date with current metadata description standards by fetching schemas and vocabularies from the **Schema Management** and **Vocabulary Management** components (**9**).

The **Federated Catalogue** component implements the Resource Catalogue building block and part of the Search Engine building block.  It provides the functionalities for providers to publish their resources and for consumer to discover these resources.

The **Search** component implements the remaining part of the Search Engine building block. It provides the functionalities for consumers to query and filter catalogue items to find the most suitable resources.

The **Data Space Connector** implements part of the Resource Catalogue, Usage Contract, Data Orchestration and Simple Data Transfer building blocks. It provides an implementation of the Data Space Protocol and acts as an orchestrator between its 3 parts:

1. Local Assets Catalogue in which the providers register the information, related to their own published resources, that is required for supporting the contract negotiation and transfer process;

1. Contract Negotiation provides the electronic contract negotiation required for consuming any type of resources;

1. Transfer Process supports the triggering of the data transfer or deployment of other types of resources.

Providers (data/application/infrastructure) create and sign resource description in the **Resource Offering Editor** component (**10**) and can then register it in the Local Assets Catalogue of their respective **Data Space Connector** component (**11**). The data registered in the Local Assets Catalogue of the **Data Space Connector** is the minimal subset of metadata required to enable the 2 next parts of the DSP: contract negotiation and transfer process.

Once registered locally, the Resource Offering Editor can publish the entire resource description (in the form of a Self-Description) to the **Federated Catalo gue** component (**12**).

The **Federated Catalogue** validates the submitted resource descriptions against the schemas and ontologies provided by the **Schema Management** component (**13**) and against the vocabularies provided by the **Vocabulary Management** component (**14**).

Consumers can browse the resource offerings published in the **Federated Catalogue** through the **Search** component (**15**).  Instead of having a search functionality embedded in the **Federated Catalogue**, the **Search** component is represented as a distinct component of the consumer agent, connecting to the **Federated Catalogue** in the governance authority agent (**16**), to enable the 2 tiers approach for IAA (the consumer end-user connects to the Search component via tier 1 and the Search component connects to the Federated Catalogue via tier 2).

Once consumers have found a resource offering that they would like to consume, they can request the consumption in the **Search** component which initiates a contract negotiation with the provider through the **Data Space Connector** component (**17**). The **Search** component has obtained from the **Feder ated Catalogue** the address of the provider's **Data Space Connector** and the identifier to the resource offering, and provides these elements to the **Data Space Connector**.  Based on these 2 elements, the consumer's **Data Space Connector** initiates a contract negotiation with the provider's **Data Space Connector** (**18**).

Based on the received resource offering identifier, the provider's **Data Space Connector** can query its Local Assets Catalogue to obtain the necessary metadata to create a contract (**19**).

The provider's **Data Space Connector** provides the contract to the consumer's **Data Space Connector** for signature by the consumer (**20**).

As signing a contract is not explicitly part of the Data Space protocol, the signature process is not implemented within the Data Space Connector. Instead, it is externalised to the **Contract Management** component (**21**).

The **Contract Management** component implements the last part of the Usage Contract building block. It provides the functionalities to create, sign and persist usage contracts.

The consumer signs contracts through the **Contract Management** component (**22**).

Once signed by the consumer, its **Data Space Connector** provides the contract back to the provider's **Data Space Connector** for the provider to sign it (**23**

). As for the consumer, the signature is delegated to the **Contract Management** component (**24**) through which the provider can counter-sign the contract (

**25**). The **Contract Management** component persists the signed contract and provides a copy to the consumer via their **Data Space Connectors** (**26**).

The **Contract Management** component of the consumer persists the signed contract (**27**).

Once a usage contract agreement is established, the **Data Space Connector** of the provider can start data and/or infrastructure consumption.

For standalone infrastructure consumption (see BP 08), the **Data Space Connector** of the infrastructure provider triggers the deployment of the Infrastructure Resource through the **Infrastructure Management** component (**28**).

The **Infrastructure Management** component implements the Infrastructure Orchestration, VM Provisioning, Container Provisioning and Storage Provisioning building blocks. It provides the necessary features to deploy and configure (incl. policies) infrastructure resources. It also partly implements the Data Visualisation building block by providing the functionality to deploy a built-in data visualisation application on the infrastructure resources. The remaining part of the Data Visualisation building block is implemented by the built-in application itself.

The **Infrastructure Management** component deploys and configures the requested **Infrastructure Resource** (**29**) and provides access details back to the consumer via the **Data Space Connector** (**30**).

The consumer gets access details from their **Data Space Connector** (**31**) and can access the **Infrastructure Resource** using these details (outside of Simpl-Open) (**32**).

For direct data download (see BP 09A), the **Data Space Connector** of the data provider accesses the **Data Resource** through the **Data Transfer** compon ent (**33**).

The **Data Transfer** component provides the functionalities to access various types of data resources and transfer them between participants. It implements the Data Orchestration and Simple Data Transfer building blocks.

The **Data Transfer** component accesses the Data Resource (**34**) and transfers a copy of it to the consumer via the **Data Space Connector** (**35**). The consumer's **Data Space Connector** stores the copy of the **Data Resource** on the consumer side (**36**), which can be accessed by the consumer (**37**).

For access to data over an application deployed on an infrastructure, for the MVP, both the data and application resources are already available in the infrastructure provider and are deployed together with the infrastructure resource. After the MVP, a solution involving the **Data Space Connectors** of both infrastructure and data
providers will be envisaged.

<span id="_bookmark11" class="anchor"></span>The **Observability** component implements the Logging building block and part of the Monitoring building block. It provides the functionalities to collect and monitor logs and metrics from the other components of the agent.

In reality, the **Observability** component is connected to any single component of Simpl-Open as all of them produce logs and are monitored.  For the sake of keeping the diagram readable, the relations between the **Observability** component and all the other components are not represented on the diagram.

From the above architecture, 3 functional domains can be distinguished:

1. **Onboarding & IAA** - This domain provides the means to join a Data Space and establish trust between participants.

1. **Publish and consume resources** - This domain is about the essence of a Data Space: allow to share resources (datasets, infrastructure, applications) between the participants.

1. **Management/Operation of Data Space** - This domain provides the functionalities that are necessary to manage and operate a Data Space.

The table below summarises how the functional components implement the building blocks from the high-level architecture, and how they map to the functional domains.

| **Functional architecture component** | **High-level architecture building block implemented** | **Functional domain** |
|--------------------------------------|--------------------------------------------------------|------------------------|
| Onboarding                           | Onboarding                                             | Onboarding & IAA       |
| IAA                                  | Identity Provider Federation Authorisation<br>Security Attribute Provider Federation Authentication Provider<br>User Roles | Onboarding & IAA       |
| Vocabulary Management                | Metadata Description (partly)                          | Publish and consumer resources |
| Schema Management                    | Metadata Description (partly)                          | Publish and consumer resources |
| Resource Offering Editor             | Metadata Description (partly)                          | Publish and consumer resources |
| Federated Catalogue                  | Resource Catalogue<br>Search Engine building block (partly) | Publish and consumer resources |
| Search                               | Search Engine                                          | Publish and consumer resources |
| Data Space Connector                 | Resource Catalogue (partly)<br>Usage Contract (partly)<br>Data Orchestration (partly)<br>Simple Data Transfer (partly) | Publish and consumer resources |
| Contract Management                  | Usage Contract (partly)                                | Publish and consumer resources |
| Infrastructure Management           | Infrastructure Orchestration<br>VM Provisioning<br>Container Provisioning<br>Storage Provisioning | Publish and consumer resources |
| Data Transfer                        | Data Orchestration<br>Simple Data Transfer             | Publish and consumer resources |
| Observability                        | Logging<br>Monitoring (partly)                         | Management/Operation of Data Space |

A mapping between the functional requirements level 2 and the functional components presented above is provided in annex. The business processes and the underlying functional requirements are available from the [Simpl Programme website](https://simpl-programme.ec.europa.eu/book-page/simpl-requirements).

The included page could not be found.

# Simpl-Open Application Architecture

Simpl-Open Application Architecture develops the target application architecture of Simpl-Open that enables the business architecture and the architecture vision, in a way that addresses the requirements.

It identifies architecture components through following views:

| **View**                             | **Description**                                                                                                      |
|-------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Application Components Static View  | Provide a view per business domain of the application "Solution", with all the main components and interactions.     |
| Application Components Dynamic View | Provide a dynamic view per business process (or sub-process) on how application components are used to satisfy different workflows. |

Next to these architecture views, are provided:

- Interfaces - describes APIs and/or UIs for each relevant architecture component presented in above views.

An initial list of requirements stemming from the Simpl-Open tender specifications and which could drive elicitation of Simpl-Open non-functional requirements is provided in Annex 4. Once these non-functional requirements will be elicited, they will be published on the Simpl website.

The following figure presents an overview of the application architecture components, grouped by Functional Domain of the business architecture:

<img src="./media/image20.jpeg" />

## Application Components Views

Application components views are presented per functional domain in following sub-sections. For each functional domain, are presented:

1.  a static view of the entire domain which presents all the application components that are necessary to implement the functionalities of the domain and how they interact with each other;

1.  a set of dynamic views that present how a subset of the application components is used to satisfy different (parts of) business processes.

### ACV - Domain 1 - Onboarding & IAA

The static view diagram illustrates the structural organisation of components involved in the domain, segmented into two types of agents (Governance Authority and a generic applicant/participant which can represent Consumer, Data Provider or Infrastructure Provider), showcasing the roles each plays in the domain.

As per the legend, components highlighted in red are foreseen to be part of Simpl-Open but are not part of the MVP, while components highlighted in grey are external to Simpl-Open.

The red numbers on the diagram help to correlate APIs with their definition which can be found in the Interfaces section, while the green letters represent the link with the User Interfaces which can be found in the same Interfaces section.

<img src="./media/image21.jpeg" />

<img src="./media/image22.jpeg" />

#### Onboarding

The **Onboarding** component is deployed inside the Governance Authority Agent and it's the core for managing onboarding requests by applicants (applica nts can be both providers and consumers). This is where the applicant requests new Tier 1 credentials and initialises its onboarding request. The Governance Authority Tier 2 authorisation operator can approve, reject, or require new documents to fulfil the request. After the request has been approved, the applicant must create its keypair to be associated with the credential and can submit the public key to the governance authority which triggers the creation of a Tier 2 credential by the Identity Provider component.

Refer to ACV Dynamic - BP 03A - Onboard a Participant for a full description of a Participant Onboarding.

#### Identity Provider

This component is deployed inside the Governance Authority Agent. It generates the credentials for a newly onboarded participant and stores them along with the participant's information. This component also allows the applicant participant to download the generated security credentials that can then be installed in the Tier 2 Authentication provider of the participant agent.

#### Security Attributes Provider

The Security Attributes Provider component is deployed in the Governance Authority Agent and registers the participant's security identity attributes. Upon approval of an onboarding request, the onboarding component calls the Security Attributes Provider to associate the security identity attributes to the participant.

#### User & Roles

This component works as an interface in front of the tier 1 authentication provider. Its responsibilities are:

- reading and writing users and roles in the tier 1 authentication provider;
- map the Tier 1 Roles to assignable security identity attributes;
- create an applicant user along with temporary credentials in the tier 1 authentication provider at the beginning of the onboarding process.

#### Tier 1 Authentication Provider

The Tier 1 authentication provider contains the participant users, roles and allows IdP Federation.

Refer to ACV Dynamic - BP 03B - Connect/map Organisation Local IDP (Directory) for a full description of IdP federation.

#### Tier 2 Authentication Provider

The tier 2 authentication provider is the component that:

- manages the storage and update of the security credentials inside the Credentials Database/Vault component.
-  inside a participant, is involved in 2 steps after the onboarding request has been approved:
    - when the applicant representative creates/uploads a keypair into a participant agent
    - when the applicant representative installs the security credentials previously generated by the governance authority
- in the communication between participants, helps the Authorisation Tier 2 components to validate Tier 2 credentials (Ephemeral Proof and Security Credentials).

#### Credentials Database/Vault

Component that handles the physical storage of the participant credentials

#### Authorisation

The authorisation component processes all Tier 1 and Tier 2 inbound traffic originating from external sources and enforces RBAC and ABAC rules.

#### ACV Dynamic - BP 03A - Onboard a Participant

A new participant in a Data Space – whether a data provider, application provider, infrastructure provider, or consumer – begins by registering itself and obtaining a temporary Tier 1 credential.

Using the Tier 1 temporary credential, the new participant submits an onboarding request by completing the required information forms.

The onboarding request is then processed by the Governance Authority and either approved or rejected. During the review process, the Governance Authority can provide comments on the onboarding request and submit requests for additional documents to the applicant participant.

Assuming the onboarding request gets approved, the new participant creates a Tier 2 key pair and begins the process of obtaining a valid identity credential for its Simpl-Open Agent. This credential proves the ‘identity’ of the installed Simpl-Open Agent and enables secure communication with other Data Space participants. Simpl-Open Agents will only permit communication with other network participants who hold a valid identity credential.

After the participant has successfully acquired a valid identity credential, they proceed to install this credential within their Simpl-Open Agent. This installation process involves integrating the credential into the agent’s system, ensuring that it is properly recognised and authenticated.

<img src="./media/image24.jpeg" />

<img src="./media/image25.jpeg" />

1. **Applicant Participant creates an onboarding request:** the applicant participant requests credentials in the Governance Authority providing information about the organisation and the participant's role in the Data Space (consumer or data/infrastructure/application provider). Credentials are created in the Governance Authority Tier1 Authentication provider through the Users&Roles component. After the credentials have been created and stored in Tier1 User Database, the onboarding component creates an onboarding request with the status IN PROGRESS.

1. **Applicant participant completes the onboarding request(1)**: the applicant participant logs in to the onboarding Frontend using the temporary credentials and fills the onboarding request providing the required documents and adding comments, if needed. Once all the required documents have been uploaded, the applicant can submit the request for review to the Governance Authority representatives.

1. **Governance Authority representative reviews the onboarding request(1)**: when the onboarding request has been submitted, the governance authority representative reviews it and decides:

    1.  to APPROVE the onboarding request and proceed to the credential's creations step.

    1.  to REQUEST A REVIEW to the participant applicant, possibly requiring additional documents (step 2)

    1.  to REJECT the onboarding request. In this case the onboarding process stops.

1.  **Security Attributes Registration**: as soon as the onboarding request has been approved, the onboarding component saves the participant identity attributes in the Security Attributes Provider component.

1.  **Keypair creation:** once the onboarding request has been created, the applicant representative can start the credentials creation process inside the participant agent. The applicant representatives generate a keypair and stores it in the participant agent.

1.  **Credential creation:** the public key (whose keypair is safely stored inside the participant agent) is sent by the applicant representative to the governance authority. Using the public key, the onboarding component triggers a credential creation through the identity provider component. After the creation, the applicant representative can download the credential.

1.  **Credential installation:** the participant applicant can install the generated credential inside the participant agent along with the previously generated keypair (step 5).

<!-- -->

> (1)  Note that implementing a notification system is necessary to inform relevant users when comments are added or the status of an onboarding request changes, prompting them to take appropriate action. However, the development of such a notification system, including the specification of notification channels (e.g., Email, Frontend Notifications, SMS, etc.), is beyond the scope of the MVP.**

#### ACV Dynamic - BP 03B - Connect/map Organisation Local IDP (Directory)

The participant must federate the local identity provider to the Authentication provider module of the Simpl-Open Agent.

This step is crucial as it ensures that the Simpl-Open Agent can accurately verify and manage existing users' identities. The new participant is responsible for assigning users to their respective roles within the Simpl-Open Agent for their organisation. The federation can be configured immediately after the participant agent is installed, without waiting for the full participant onboarding process to complete. Configuring the local IdP beforehand allows the participant to define and manage its own roles, enabling their use as soon as the onboarding process lands in the participant agent for the keypar generation/upload (see BP 03A).

This assignment ensures that each user has the appropriate access and permissions to perform their tasks effectively.

<img src="./media/image26.jpeg" />

1.  **IdP Login and Federation Setup:** the participant representative with administrative roles logs in to the Simpl Identity Provider and uses the provided UIs to configure the federation with the Local IdP. The Local IdP serves as the identity provider with a pre-configured authentication mechanism, enabling organisation users to log in to the organisation's existing applications. In the federation setup the representative configures all the endpoints, credentials, configuration and mappers that are needed to connect to the Local IdP and federate it.

2.  **Connect to identity provider:** the participant representative checks that the federation has been configured correctly.

3.  **Remediate issues**: the participant representative fixes some configuration problems that may arise during the setup phase.

4.  **Assign and Map User & Roles:** the user with administrative roles can now list the list of federated users (\*) and assign roles to users according to the role they have to play inside the participant agent.

### ACV - Domain 2 - Publish and consume resources

To share the provider of the data, application or infrastructure offering needs to make its offering available and findable for the interested consumers. To this end, the provider needs to describe its offering in the form of metadata (called Self-Description) and make it available in a central catalogue. This catalogue needs to provide appropriate functionality for the consumer to find his desired data, application or infrastructure offerings. For the consumption of the offerings are provided functionalities to negotiate a binding contract with validation of the access policy (control plane) as well as the technical consumption, e.g., the file transfer for data or the triggering of infrastructure deployment in the case of infrastructure.

The static view diagram illustrates the structural organisation of components involved in the domain, segmented into four types of agents (Governance Authority, Consumer, Data Provider and Infrastructure Provider), showcasing the roles each plays in the domain.

As per the legend, components highlighted in red are foreseen to be part of Simpl-Open but are not part of the MVP, while components highlighted in grey are external to Simpl-Open.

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
<img src="./media/image27.jpeg" style="width:6.93888in;height:3.95469in" />

#### Schema Management

- The **Schema Management** component represents the Metadata Description building block, enabling the Governance Authority to define the structure of self-descriptions.  Using a UI or API, the Governance Authority can establish properties, data types, constraints and controlled vocabularies that apply across resources (datasets, applications, infrastructure). The resulting schema configurations are automatically transformed into semantic files and managed within the Schema Registry, ensuring the Provider Node has access to the most current schema standards for generating self-descriptions in compliance with governance protocols.

#### Schema Registry

- The **Schema Registry** functions as a central repository and management interface for schemas created by the Governance Authority. These schemas, represented as ontologies and structured schema definitions, are actively managed to provide consistent standards across resource descriptions. Serving as an application component rather than a simple data storage element, the Schema Registry facilitates regular synchronisation with the Provider Node, ensuring that providers always have access to the latest schema standards needed for creating compliant self-descriptions.

- The Schema Registry is used by the catalogue client application to enable semantic consistency by defining and validating the terms used in self- descriptions and search fields. The Search Client uses the schema to define the search fields for the advanced search. This automatic form generation helps prevent ambiguous searches and ensures users can only search for terms recognised within the Data Space.

#### Catalogue

- Operating on the Governance Authority node, the **Catalogue** component functions as the central publication point for signed self-descriptions. It includes secure API functionalities for publishing, querying and managing self-descriptions. After publication, the self-description becomes accessible to potential consumers via the Catalogue’s API. The Catalogue also manages the status of self-descriptions and facilitates seamless access to information and metadata stored in the system's databases.

- When a search request is made via the Catalogue Client Application, the Catalogue’s Search Engine processes the request, taking into account the filters and parameters provided by the Policy Filter Service and Adapter Component. This ensures that the search results returned to users are both relevant and compliant with defined policies.

- The Catalogue component also works closely with the Schema Registry to ensure semantic consistency across searches. 
 
- The Catalogue component contains:

  - **Catalogue Database** - The catalogue database is one or multiple databases that persist the published Self-Descriptions.
  
  - **Search Engine** - The search engine indexes the entries in the catalogue database and allow for a performant search.
  
  - **Vocabulary Datastore** - The vocabulary datastore contains the loaded ontologies and schemas of the catalogue used for the semantic validation.
  
  - **Management Service** - The management service allows to perform several operation on the self-description, for instance the revocation of a Self-Description.
  
  - **Syntax Validation Service** - The Syntax Validation Service checks the syntax of the Self-Description before publication.
  
  - **Semantic Validation Service** - The Semantic Validation Service checks the semantic of the Self-Description before publication. In detail it performs both a validation of SHACL Constraints and checks if the Self-Description complies with the ontologies in the catalogue.
  
  - **Quality Rule Validation Service** - The Quality Rule Validation Service checks the quality of the Self-Description before publication. It checks if all mandatory quality rules are fulfilled and uses the recommended quality rules to calculate the quality score for the Self- Description.

> <img src="./media/image14.png" /> In the current architecture view the catalogue is depicted as a single component, but yet a different schema is used for each type of resource (data, application and infrastructure). The catalogue might thus be deployed multiple times (e.g.) for testing purposes. The way this is deployed is subject to change. In the future the catalogues (data, infrastructure and application) may be kept in a single component deployment and can be separated by the different schemas.
>
> According to Data Space Protocol (DSP) specification each implementation of a connector has to provide a local assets catalogue instance providing all registered service offerings (asset) and usage contract offerings of this provider. Hence as a prerequisite to adding/updating a resource this service offerings (assets) have first to be registered at the connector. There, the contract negotiation id to start the contract negotiation will be created. This id is crucial for self-description to provide any customer the link to start contract negotiation.

#### Query Mapper Adapter

- The **Query Mapper Adapter** component functions as an intermediary, translating user-defined search parameters into a format compatible with the Catalogue’s database query language. These translation capabilities allow users to perform complex searches without needing to know the technical specifics of the database’s query language, making it easier for users to interact with the Catalogue in a secure and user-friendly manner.

#### Policy Filter Service

- The **Policy Filter service** dynamically enforces access policies on search queries. It applies the access control rules defined within each self- description, filtering search results based on the user’s permissions.

- This service is integrated in the Query Mapper Adapter component to embed policy-based filters into search queries before they are sent to the Catalogue. This integration ensures that all queries reflect the necessary governance controls, restricting access to authorised users and ensuring that sensitive information remains protected. In this way, the Policy Filter Service works as an invisible layer of security that ensures compliance while providing authorised access to the appropriate search results.

#### Message Broker

- Certain processes (e.g. publishing to catalogue, provisioning the infrastructure resources) are designed to be asynchronous. The role of the **Mess age Broker** is to facilitate these asynchronous processes.

#### SD Tooling

- Located on the Provider Node, the **SD Tooling** component enables providers to define self-descriptions for their resources by leveraging schemas from the Schema Registry.  This ensures each self-description adheres to predefined properties and constraints. The SD Tooling Component supports both UI and API methods, providing flexibility to providers. It works in tandem with the Policy Creator and Contract Template components, allowing providers to incorporate policy and contract terms directly into self-descriptions.
  - The SD Tooling component contains:

    - **SD Manager -** The SD Manager allows the user to manage his published Self-Description, for instance triggers the revocation.

     - **SD Creation Tool -** The SD Creation Tool supports the provider in the creation of the Self-Description of their resources, by providing a generated frontend from the schema with the correct property fields.

     - **Policy Creator -** The **Policy Creator** component enables the creation and management of Access and Usage Policies for resources. Access Policies determine the accessibility of a resource, while Usage Policies outline the permissible uses and monitor the extent of usage to support billing based on consumption. These policies are serialised into a standardised format to ensure consistent application and interpretation across components. Integrated into the Self-Description, they contribute to a governed, comprehensive resource description.

    - **Contract Template Editor -** The Contract Template Editor enables the creation and the customisation of contract templates linked to resources in self-descriptions. Theses templates, once created, are stored in the Contract Template Datastore.

     - **Validation BE -** The Validation BE performs syntax validation for the Self-Description on the provider side before they are published to the catalogue

#### Policy Template Datastore

- The datastore contains templates of the policies that can be used as a blueprint to describe the access and usage policies for a resource.

#### Contract Template Datastore

- The **Contract Template Datastore** stores Contract Templates to ensure consistent application of contract terms, which are later accessible to consumers during resource negotiation and access stages.

#### Signer Service

- The **Signer Service** component manages the digital signing of self-descriptions, ensuring their authenticity and integrity. Upon completion, the self-description is signed using the provider’s private key to verify identity and prevent tampering. Once signed, the self-description is ready for distribution and is published to the relevant Catalogue component for broader access. This service is crucial for establishing trust between providers and consumers.

- The **Signer Service** component provides cryptographic signing capabilities for contracts, ensuring non-repudiation and authenticity. This component validates the identity and integrity of each contract, instilling confidence in the security of agreements.

**Catalogue Client Application**

- The **Catalogue Client Application** is the primary interface through which users interact with the Catalogue. It presents search fields and options to users, which in case of advanced search are defined by the schema.

-  The **Catalogue Client Application** then sends the policy-filtered queries to the Catalogue Component via the Adapter Component. After receiving results from the Catalogue, it presents them in a structured format, ensuring that users can easily navigate and interpret the returned self-descriptions and metadata.
    - The **Catalogue Client Application** component contains:
    - **Catalogue Schema Backend -** This Component transforms the schema definition automatically to front end files that are used to generate a custom made frontend to define the Self-Description.
    - **Quick Search UI -** This UI allows the consumer/provider to perform a Quick Search on the respective Catalogue.
    - **Advanced UI -** This UI allows the consumer/provider to perform an Advanced Search on the respective Catalogue.

#### Contract Negotiation Adapter

- The **Contract Negotiation Adapter** component is requesting an Offering from the Provider. This Offering is returned with the Offering ID and respective usage & access policies.

- Once the user accepts the conditions (usage & access policies) the **Contract Negotiation Adapter** builds the request to start the Contract Negotiation on the **Connector** and retrieves the Status of the Contract Negotiation.

#### Connector

- The **Connector** component
registers each resource (dataset, application, or infrastructure) as an asset within the Data Space, associating policies and contracts with each asset. It also provides controlled endpoints for each resource, playing an intermediary role in the contract negotiation process by leveraging the policies and contract templates associated with the resource. This enables the management of contractual relationships between providers and consumers. The connector functions also as a gateway for secure data exchange and ensures that policies are enforced during data consumption. It is responsible for enforcing security protocols and managing policies that govern access to the data (simple dataset or bundle).

- The **Connector** component is
implementing the Data Space protocol and contains the following
sub-components:

  - **Control Plane -** The control plane of the connector acts as a state machine, overseeing the various states and transitions specified in the Contract Negotiation Protocol.  It ensures that all agreements between the data provider and consumer are finalised before any data transactions take place. The Control Plane at the Provider side includes the Local Assets Catalogue component. An Asset is the primary building block for resource sharing, it represents any data or API endpoint that can be shared.  Assets are descriptors that are loaded into EDC via its Management API during the registration phase performed before uploading a resource to the catalogue. In the case of a bundle, it is the URL that triggers the deployment script which will deploy the requested infrastructure and application. The control plane to perform its functionalities interacts with the Management API, the Protocol API and the Policy Engine.

  - **Data Plane -** The Data Plane enables the data exchange based on the transfer protocol which will only take place in case the contract negotiation protocol has successfully established a contract. This second part is controlled by the control plane and performed by the data plane. The data plane component, which consists of an extension of the connector, manages the actual data exchange, ensuring that data flows securely from the provider's source to the consumer's specified destination, aligning with the agreed-upon terms of the contract. In the scenario of a bundled infrastructure, data and application, the role of the data plane component is performed by the infrastructure orchestrator which is responsible for retrieving the deployment script ID from the Asset of the resource to be used and triggering the execution of the script on the infrastructure provider. Once the provider completes the deployment, it will return the access details for the newly created environment. These details will then be forwarded to the user, who will use the provided information to access the infrastructure directly.

  - **Management API -** The Management API is a RESTful interface for client applications to interact with the control plane.

  - **Dataspace protocol API** - The Dataspace protocol API is a RESTful API interface that is used for the contract negotiation protocol.

  - **Policy Engine** - The Policy Engine is crucial in making decisions based on the policies tied to the requested resource. The policy engine is able to perform this operation because the policies are registered and linked to the registered assets (Assets component in the Control Plane). This allows the policies to be retrieved at this moment and the necessary checks to be carried out. This component evaluates whether all policy requirements are met and if they are not, they can halt the process to prevent unauthorised access.

  - **Triggering Extension** - The triggering extension will send the DeploymentScriptID and the email address of the consumer, to the Infrastructure Triggering Module, at the time of finalising a contract agreement. This will result into provisioning of the infrastructure resources and deployment of the applications on that resource.

  - **S3 Object Storage Extension** - Can transfer datasets from the S3 Object Storage of the Data Provider to the S3 Object Storage of the Data Consumer, at the time of finalising a Data Transfer Contract.

#### Contract Manager (Orchestrator and Backend)

- The **Contract Manager** coordinates with the **Verifiable Credentials Issuer (VC Issuer) Component**, **Signer Component** and **Wallet Component** to integrate contract validation, issuance and storage functionalities. It also stores contracts for billing and record-keeping purposes, centralising key contract-related data.

- **MVP Note**: For the Minimum Viable Product (MVP), interactions with the VC Issuer Component, Signer Component and Wallet Component are streamlined through a single stub interface. Additionally, contract storage and Wallet emulation are consolidated into a single database, simplifying the initial implementation.

#### Verifiable Credentials Issuer (VC Issuer)

- The **VC Issuer** component securely issues and manages verifiable credentials, providing transparent and reliable validation of usage contracts. It relies on the **Signer** component to apply cryptographic signatures to contracts, ensuring data integrity.

- Signed usage contracts are stored in the **Wallet** component for secure access, facilitating a robust and trustworthy credential management process.

#### Wallet

- The **Wallet** component serves as a secure digital repository for storing, managing and presenting verifiable credentials (VCs). This "digital wallet" enables providers to securely manage and share their credentials, ensuring compliance with contractual requirements while facilitating efficient access to validated information.

#### Triggering Module

- The **Triggering Module** component is responsible for adding, managing and executing the deployment scripts and finally sharing the access data. The triggering module is made of three submodules:

  - **Script Storage Management submodule (Accessible via the API and the Infrastructure Deployment Script Management UI)**: That is responsible for adding and managing the deployment scripts. It contains the following functions:
  
    - **Add Script**: Enables users to add deployment scripts to the local repository and database, ensuring the scripts are accessible for future provisioning tasks. This function also performs security checks to prevent the uploading of malicious scripts and files.
  
    - **Remove/Invalidate Script**: Manages the removal or invalidation of outdated scripts from the repository and database.
  
  - **Script Execution submodule**: When an API call requests the triggering of the deployment script, this module initiates the execution process. Its functions are:
  
    - **Retrieve Deployment Script**: Retrieves deployment scripts from the repository, allowing the Infrastructure Provisioner to execute the necessary steps for the resource provisioning and software deployment.
  
    - **Validate Deployment Script**: Generates and compares a hash of the retrieved script from the repository to the hash that was stored in the database at the time of storing the script, to check for integrity and authenticity, confirming the script is secure and unaltered.
  
    - **Trigger Execution**: Communicates with the Infrastructure Provisioner via a message broker to initiate the provisioning process.
  
  - **Access Management submodule**: When the provisioning is done, it shares the access information such as endpoints and credentials with the consumer:
  
    - **Retrieve and Share Access Data**: Obtains access credentials and details from the Infrastructure Provisioner, making them available for distribution to the necessary stakeholders.

- The **Triggering Module** exposes its functionality via an API, enabling other Simpl-Open Agent modules to interact with it as needed. After triggering the execution of the deployment script, the triggering module listens for provisioning completion events from the Infrastructure Provisioner to confirm successful deployment and share the access data.

#### Infrastructure Provisioner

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

#### Infrastructure Provider Storage

- The **Infrastructure Provider Storage** component houses both a **Database** and a **Repository** to store deployment scripts. The Storage component can support versioning, audit trails and controlled access, thus facilitating compliance and security in deployment operations.

The following sub-sections contain dynamic views that each present how a subset of above-described application components is used to satisfy different (parts of) business processes:

1. The first part is that the provider needs to describe his resource using a predefined schema that when tailored to the resource at hand becomes a self-description. Next the provider needs to make this self-description (SD) available for potential search. This process is described in detail in ACV Dynamic - BP 05 - Add or Update Resource (Publish) on Catalogue. In simple terms, this publication process consists of:
    - The provider describes his offering using the SD Tooling, how the description should look like is defined in the schema of the self- description.
    - The provider registers the SD as an asset in the connector. The asset is composed by a subset of the metadata present in the SD, only the one that will be necessary afterwards during the consumption.
    - The provider signs the Self-Description with his credentials to proof that he is the owner and to make the Self-Description tamper-proof.
    - Finally, the provider publishes the Self-Description to the central catalogue on the Governance Authority Node so the consumer can search for it. The Governance Authority checks automatically if the Self-Description is correct according to the syntax, semantics and quality.
1.  To update a Self-Description consist of at first revoking the old version of the Self-Description and publishing a new version, for detail see ACV Dynamic - BP 05 - Add or Update Resource (Publish) on Catalogue.
1. The third process is that the consumer searches the catalogue for dataset, application or infrastructure offering. The consumer defines the search terms in the search client app and the catalogue on the governance authority agent executes the search in the catalogue. This is described in detail in ACV Dynamic - BP 06 - Search on Catalogue (Infrastructure, Data, Application). The process consists of:
    - The Consumer (or provider) uses the search client app to write his search terms. It is possible to use two different ways of searching, quick search or advanced search.
    - The consumer calls a service in the Query Mapper Adapter on the Governance Authority. This service maps the search terms onto executable queries for the catalogue and also ensures that the consumer can only see the offerings that allow it by enforcing the policy.
    - The query is executed by the catalogue itself and the results are returned to the consumer (provider).
1.  The fourth part consists of the consumption which is declined in 3 different resource consumptions: data direct download, Infrastructure consumption and data consumption through an application (also called bundle for the MVP scope):
    - 4a. The first type of consumption is the direct consumption of Dataset ACV Dynamic - BP 09A - Consumer consumes a data resource from the provider. The consumer has found the offering that he wants from the central catalogue and next he wants to consume the data. this process in simple terms consists of three sub-processes:
        - The consumer uses the connector to establish a contract with the provider (described in detail in ACV Dynamic - BP 07A - Establish a usage contract agreement).
        - The control planes perform the contract negotiation between the connector of the consumer and provider (also includes the enforcement of the policies).
        - The data plane is used to transfer the data from provider to consumer.
    - 4b. The second consumption is the infrastructure consumption ACV Dynamic - BP 08 - Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider. The consumer finds the offering in the central catalogue and then performs the request for its consumption.
        - The consumer uses the connector to establish a contract with the provider (described in detail in ACV Dynamic - BP 07A - Establish a usage contract agreement).
        - The control planes perform the contract negotiation between the connectors of the consumer and the provider. The control plan also includes the enforcement of the policies.
        - The infrastructure provider retrieves, validates and triggers the deployment script of the infrastructure offering.
        - The infrastructure provider retrieves the access data for the infrastructural resource and shares them with the consumer.
    - 4c. Besides the direct consumption of a dataset, the data consumption is supported through a processing service over an application ACV Dynamic - BP 09B - Consumer receives data processing service over a dataset via an Application. The steps are a bit more complex due to the need for infrastructure to host the application and dataset:
        - The uses the connector to establish a contract with the provider (described in detail in ACV Dynamic - BP 07A - Establish a usage contract agreement).
        - The control plane is negotiated between the connector of the consumer and provider (also includes the enforcement of the policies).
        - An infrastructure is provisioned for the consumption (ACV Dynamic - BP 08 The Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider) and the dataset and application are installed on that infrastructure.
        - The consumer gets (restricted) access to this infrastructure.

### ACV Dynamic - BP 05 - Add or Update Resource (Publish) on Catalogue

#### Define and Publish Self-Description

This process outlines how a self-description can be defined and subsequently published in the Catalogue. Certain fields within the self-description link to other resources, which therefore need to be created beforehand. For instance, an infrastructure offering requires a deployment script to be added in advance so that it can be referenced within the self-description.

<img src="./media/image41.jpeg" />

<img src="./media/image42.jpeg" />

1. **Schema Synchronisation:** The SD Tooling component on the Provider side initiates a request for schema definitions from its local Schema Registry, which is kept in sync with the one on the Governance Authority node. This ensures consistent schema access and alignment across participants, supporting unified self-description formats in the Data Space. The retrieved schema definitions are stored in a local Schema Datastore on the Provider’s end, ensuring quick access and version control.

1. **Create Self-Description:** Providers can create a new self-description or modify an existing one through the User Interface. This interface allows them to fill in necessary fields or use a previously stored self-description template.

1. **Syntax Validation:** The Syntax Validation component within SD Tooling checks the initial structure of the self-description to confirm it meets the required format. While primarily focusing on the form of the self-description, this step also checks for basic schema compliance. If any issues are found, the provider is prompted to make corrections before proceeding.

1. **Registering Self-Description:** Following syntax validation, the self-description is directed to the Connector component, where it is registered as an asset. This registration is critical for linking the self-description to a specific connector instance, enabling controlled access for consumption by the consumer.

1. **Signing and Publication:** The Signing/Publication Service manages the integrity and authenticity of the self-description. It signs the document using the Provider’s private key to prevent tampering and then publishes the signed self-description to the Catalogue. A copy of the signed self- description is also stored locally in the Provider’s Wallet for record-keeping purposes. The Wallet maintains a history of signed copies, with any necessary purge or retention policies applied to manage storage effectively. These policies should specify when older records are archived or deleted to optimise space and meet governance standards.

1. **Semantic Validation:** After publication, the Catalogue on the governance node initiates Semantic Validation. This step checks that the self- description adheres to the Data Space’s vocabularies and ontology standards, ensuring semantic consistency.

1. **Quality Check:** The Catalogue also performs a Quality Rules check to verify that the self-description meets all mandatory quality standards. If any semantic issues are identified, the End User is notified to address specific violations. If the self-description passes all checks successfully, the End User receives a confirmation notification, indicating that the resource is now ready for publication within the Data Space.

1. **Database Storage:** Upon passing all validations, the self-description is stored in the Catalogue’s Database along with its associated metadata, making it discoverable and accessible to other participants in the Data Space.

#### Retrieve SD Metadata

This process illustrates how the metadata (such as status) of a self-description (SD) can be retrieved by a Provider. The different possible statuses for a self-description are outlined in the Gaia-X Federation Services documentation (40.3 Product Constraints) [here](https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05_FC_CCF/fc_ccf/).

<img src="./media/image43.jpeg" />

1.  **Initiate Metadata Request:** The Provider initiates a request to retrieve metadata associated with a specific self-description.  This request includes the unique identifier of the desired self-description and is sent to the **Catalogue** on the **Governance Authority Node**.

1.  **Query Metadata:** Upon receiving the request, the Governance Authority Node processes it by querying its **Metadata Database** to locate the requested metadata. This step ensures that the metadata aligns with the unique identifier provided.

1.  **Return Metadata:** After locating the requested metadata, the **Catalogue** prepare a response containing the metadata details.  This ensures the requested information is available for consumption.

1.  **Display to User:** The **SD Manager** receives the metadata and presents it to the Provider's end user, allowing them to view details like the status of the self-description.

#### Retrieve Full Self-Description

This sequence describes the steps taken by a provider to retrieve a complete Self-Description (SD) for a resource.

<img src="./media/image44.jpeg" style="width:6.99438in;height:3.78583in" />

1.  **Initiate SD Request**: The process begins with the provider using the **SD Manager** to initiate a request for a specific self-description by sending its unique identifier (SD ID) to the **Management Service** hosted on the **Governance Authority Node**.

1.  **Query Self-Descriptions**: After processing, the **Management Service** queries the **Self-Description Database** to retrieve the detailed self- description associated with the given SD ID.

1.  **Respond with Self-Description**: Once the full self-description is retrieved, it is sent back to the provider through the **Response SD** component. This self-description includes all necessary metadata and resource information.

1.  **Display to User**: The SD Manager on the provider node displays the retrieved self-description to the provider’s end-user through its User Interface.

1.  **Optional Storage in Wallet**: Optionally, the retrieved self-description can be stored in the provider’s **Wallet** for local record-keeping or offline access.

#### Revoke a Self-Description (SD)

This process outlines how a provider can revoke an SD in the system, with possible statuses detailed in the [Gaia-X documentation](https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05_FC_CCF/fc_ccf/) (40.3 Product Constraints).

<img src="./media/image45.jpeg" style="width:6.84698in;height:3.29167in" />

1.  **Initiate Status Change**: The provider, through the **SD Manager** on the Provider Node, initiates a request to revoke a specific SD by sending the SD ID to the **Catalogue** on the **Governance Authority Node**.

1.  **Revoke SD**: The system then revokes the SD in the **Catalogue** database to reflect the new status for the Self-Description.

1.  **Response and Display**: The **Management Service** confirms the status update by returning the new status to the **SD Manager**. If the user interface (UI) is used, the updated status is displayed to the provider end user.

### ACV Dynamic - BP 06 - Search on Catalogue (Infrastructure, Data, Application)

The process describes the end user searching for a resource in the catalogue. The end user can either use the quick search or the advanced search. For the advanced search, it is a prerequisite that the local schema registry of the provider/consumer is synced manually with the central schema registry of the governance authority. The search request is sent to the catalogue. The query mapper translates the query input to the related database query language and adds the filters based on the access policies related to the user performing the request. The search engine executes the search queries and returns the results. The result is then displayed in the end User's search Client.

<img src="./media/image46.jpeg" style="width:6.92063in;height:7.7in" />

1. User Search Request Initiation
The user initiates a search request through the **Search Client**.  Here, the user enters the search criteria, which could include keywords, filters, or other parameters relevant to the desired resources (e.g., datasets or applications).
For the Advanced Search the form of the search is defined by the schema in the **Schema Registry**.

1. Policy Filter Service
The validated search request is forwarded to the **Policy Filter Service**. This service checks the user’s access rights based on the policies defined in the **Policy Creator Component**.
By applying the relevant filters, the Policy Filter Service modifies the search query to restrict results to only those resources the user is authorised to view.

1. Query Translation by Adapter Component
The **Query Mapper Adapter** Component receives the policy-filtered search request and translates it into a query language that aligns with the Catalogue’s database structure.
This step includes mapping the search parameters to the Catalogue’s internal query schema and embedding any access restrictions set by the Policy Filter Service directly into the query.

1. Catalogue Component Query Execution
The **Catalogue** Component receives the translated and filtered query from the Adapter. Within the Catalogue, the **Search Engine** processes the query by scanning its database, which houses all signed self-descriptions, metadata and associated policies.
The Catalogue ensures that each self-description or metadata entry returned aligns with the access policies, ensuring compliance with data governance standards.

1. Result Return to Search Client
After processing the query, the **Catalogue Component** sends the authorised results back through the **Adapter Component**, which re-formats them for the Search Client’s display needs. The Search Client then presents these results to the user in a structured format, along with relevant metadata to provide a comprehensive view of each item.

### ACV Dynamic - BP 07 - Establish a usage contract agreement

This dynamic view for the "**Establish Usage Contract Agreement**"
process captures the flow of interactions between various components
involved in initiating, negotiating, validating and finalising a
contract agreement between a Consumer and Provider. The view is
structured into four primary sections re presenting different roles:
Consumer, Connector, Provider and Governance Authority.

**Preconditions:**

**Consumer Discovery and Decision:** The Consumer must have discovered
and selected the desired resource from the Dataspace's Catalogue,
reviewed the associated terms and conditions within the Usage Contract
template (Business Process - 06) and made the decision to consume the
resource (Business Processes - 08, 09A and 09B)*.*

**No Existing Contract:** There must not be an existing Usage Contract
in place that covers the specific resource and terms of the current
consumption request.

<img src="./media/image47.png" style="width:6.84325in;height:3.68333in" />

1. **Initiating Contract Negotiation (Consumer to Connector)**: The Consumer initiates a contract negotiation through the Connector’s control plane by creating a "Contract Offer Request." This request is sent to the Provider’s Connector, initiating the contract establishment process.

1. **Contract Offer Creation and Validation (Provider)**: Upon receiving the Contract Offer Request, the Provider’s Connector generates a "Contract Offer" and sends it back to the Consumer Connector for validation. The Consumer then reviews and validates this offer to ensure it meets their requirements.

1. **Agreement Formation and Validation (Bidirectional Communication)**: If the Consumer accepts the offer, the Consumer Connector initiates the creation of a "Contract Agreement." This agreement is validated by both the Consumer and Provider’s Connectors to ensure mutual compliance. Once validated, both parties confirm the contract through Verifiable Credentials.

1. **Verification and Issue of Usage Contract VC**: The Provider invokes the VC Issuer to issue a Verifiable Credential (VC) for the Usage Contract Agreement. This credential is signed by a signer and service subsequently returned and stored securely within the VC storage of the Wallet for regulated access to usage terms. This is then repeated on the Consumer's side to issue, sign and securely store VC for the Usage Contract Agreement on the customer’s side.

1. **Persisting Agreement (Wallet & Storage)**: After the VC Usage Contract is signed and securely stored in the digital wallets of both the consumer and the provider, a copy of the contract (in a format to be determined, potentially a third VC or a traditional record) will be stored by the provider for future reference, such as billing and auditing purposes.

### ACV Dynamic - BP 08 - Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider

The dynamic view diagram illustrates the orchestrated interactions required to provision infrastructure resources and to deploy applications on the provisioned infrastructure asset. This view focuses on the coordinated roles of the **Triggering Module**, **Broker**, **Storage** and **Infrastructure Provisioner.**

#### Preconditions:

- Infrastructure of the Data Space governance authority had been set up (agent deployed);
- Infrastructure of the infrastructure provider had been set up (agent deployed);
- Infrastructure service offering(s) had been listed on the catalogue (and therefore registered as connector assets), as per BP 05; 
- Infrastructure Consumer has been onboarded to the Data Space (as per BP 03A and BP 03B); \
- Infrastructure Consumer is authenticated and has been authorised;
- Main Infrastructure instance of the infrastructure consumer had been set up (agent deployed).

##### Triggering and Infrastructure Provisioner Modules

This process outlines how the deployment script can be added, removed,
invalidated and triggered, using the Triggering and Infrastructure
Provisioner Modules.

<img src="./media/image48.jpeg" style="width:6.90668in;height:6.66in" />

#### Triggering Module

1.  **API**: The request to the triggering module API would be received either from the "script management UI" when a deployment script is being added or is being modified, or from other components of Simpl such as connector extensions (at the time of contracting between two connectors, to send the Deployment Script ID and other relevant information such as the Consumer Email, and trigger the execution of deployment script, which provisions the infrastructure resources and deploys apps asynchronously).
1.  **Script Storage Management Module**: is the functionality of the backend, accessible via the API which also is available via the UI that relies on the API. Using this functionality, service providers (infrastructure, app or data) can store Deployment Scripts and receive a unique identifier (DeploymentScriptID) assigned to that specific script. At the time of adding the scripts, they are being validated to not contain malicious code.  Script are added to a repository and a database at the same time, to have a mechanism to check their integrity in the future and at the time of retrieval.
    - Add Script:
        - **Generate Unique ID**: Assigns a unique identifier (DeploymentScriptID) to each script for tracking purposes.
        - **Validate Script**: Ensures the script is free of malicious code. Scripts failing this check are rejected.
        - **Hash the Script**: Generates a hash value for the script, which is stored in the database to enable future integrity checks.
        - **Store Script in DB**: Saves the script’s metadata and hash securely in the database, with protections against SQL injection attacks.
        - **Store Script in Repo**: Stores the actual script file in a local repository for retrieval during execution.
    - Remove Script:
        - **Validate Removal Criteria**: Enforces predefined business rules, such as backup creation, before invalidating a script.
        - **Flag as Invalid in DB**: Updates the script's validity status in the database to indicate it is no longer active.
        - **Remove from Repo**: Deletes the script file from the repository, though its metadata remains in the database for audit or business purposes.
1.  **Script Execution Module**: The module is responsible for handling deployment script retrieval, validation, and execution requests.
    - **Retrieve Deployment Script**: When a request containing the DeploymentScriptID is received, the module retrieves the script from the repository.
    - **Validate Deployment Script**: Checks the integrity of the retrieved script by generating a new hash and comparing it with the hash stored in the database. Integrity failures trigger errors, preventing execution.
    - **Recognise Post-Configuration Script**: If the Crossplane configuration file contains a Cloud-init configuration section containing post provisioning configurations, it will be recognised, to be encoded to base64 (as described in the next steps, since it's required by Crossplane), after proper modifications (e.g., adding a public key or password that's generated by the access management module, as described in step 4. Access Management Module).
    - **Hash / Encode**: Encodes the Cloud-init configuration (if exists) using Base 64. Hashes the randomly generated password by the Access Management Module (if exists) using SHA 256.
    - **Modify Deployment Script**: Replaces the simple-text Cloud-init configuration with the base64 encoded version of it, which contains the added information such as the encrypted password or the public key.
    - **Trigger Deployment Script** Execution**: Sends the deployment script to the **Infrastructure Provisioner Module** via the **Message Broker**, ensuring asynchronous communication for scalability.
1. Access Management Module:
    - **Generate Password**: When a request containing the DeploymentScriptID is received, the module retrieves the script from the repository.
    - **Retrieve Access Data**: Checks the integrity of the retrieved script by generating a new hash and comparing it with the hash stored in the database. Integrity failures trigger errors, preventing execution.
    - **Share Access Data**: Shares the endpoints, credentials and any information relevant to the provisioned instance (or deployed applications). For the MVP it relies on the SMTP emailer and will be replaced by wallet solutions after the MVP.
    - **SMTP Emailer**: Shares the access information with the Consumer, using the email address which was received during the triggering process.

**Message Broker:** The **Message Broker** facilitates communication between the **Script Execution Module** and the **Infrastructure Provisioner Module**.

**Infrastructure Provisioner Module:** The module is in charge of provisioning and decommissioning of the infrastructure resources and completing post- provisioning configuration tasks. Key steps include:
- **Provisioning:**
    - **Validate Deployment Script**: Checks the script for syntax correctness and interpretability to avoid execution errors.
    - **Execute Deployment Script**: Provisions infrastructure resources based on the script’s configuration.
    - **Post Configuration**: Completes additional tasks, such as setting policies, deploying applications, mounting or attaching storages and loading datasets as specified on the post configuration (Cloud-init) section of the deployment script.
    - **Share Access Data**: Shares access information (such as endpoints) to the **Access Management Module**, via the **Message Broker.**
- **Decommissioning:**
    - **Run pre-decommissioning tasks**: Such as making a snapshot of the resources, depending on the business requirements (yet to be clarified by Business).
    - **Decommission**: Terminate/destroy the resources.

**Storage Solutions:** Consists of the **Database**, **Git-Based Repository** and - **Wallet** ensuring secure storage and retrieval of deployment scripts and passwords.
- **Database**: Stores metadata and hashes for each script to facilitate integrity verification.
- **Repository**: Hosts the actual deployment scripts for retrieval during provisioning.
- **Wallet**: If a random password generation is necessary for the instance that is going to be provisioned, this password will be temporarily stored on the wallet (Hashicorp vault, in this case), until the provisioning is finalised and the password is going to be communicated to the consumer and to be deleted from the wallet.

### ACV Dynamic - BP 09A - Consumer consumes a data resource from the provider

> <img src="./media/image14.png" /> This section is only describing the capabilities falling behind the scope of the MVP (December 2024) and will be enhanced at a later
time. In particular it includes only the direct data download capability for data sharing.

The Data Provider is open to offering straightforward access to the dataset for the consumer. This access can be facilitated through a direct download, making the process simple and efficient. To ensure proper governance, a formal contract will be established between both parties. Since the data is downloaded, Simpl no longer has control over its usage, and therefore this contract will define and enforce legally binding usage policies as well as access policies. These measures will provide clarity and security for both the Data Provider and the consumer, safeguarding proper usage of the data.

**Preconditions:**

- Data Provider has registered the resource at the Connector;
- Data Provider has created the SD for the resource (meta data description) and uploaded the SD to the data catalogue; Consumer has logged in through their agent;
- Consumer found the needed dataset using the searching capabilities on the Data Catalogue;
- If the contract doesn't exist, Consumer and Provider must establish a Contract on the requested resource (BP7 - see relative architecture for further details);
- Consumer has available and compatible storage.

**Assumptions for the MVP:**

The existence of the contract is not checked.

The view shows the dynamic application view of consuming a data resource by directly being given access to the dataset. It outlines the key functional components involved in the process of consuming a data resource.

The consumer initiates a request for the resource previously found in the catalogue, for which a contract has already been established. This request is sent to the provider through the connector. Upon receiving the request, the provider verifies the policies to ensure that the consumer has the necessary permissions to perform the requested action. The policies that are checked are only those that can technically be enforced. For all others, since the dataset is downloaded, the contract enforces the legally binding usage policies.  Once the policies are confirmed, the transaction takes place between the two data orchestrator components, which, for the MVP, will be implemented as extensions of the EDC connector. These orchestrator components handle the interface between the connector and the actual source on the provider side and sink on the consumer side of the data.

<img src="./media/image55.jpeg" />

1. Dataset Selection by the Consumer:
    - The process begins in the *Catalogue Client Application* on the consumer side, where the consumer selects a dataset of interest. This action initiates a *"Request Consumption of Data Asset"* message, which is sent to the *Contract Negotiation Adapter*.
    - This message signals the consumer’s intent to access the resource and moves the negotiation process forward.
1. Creation of Request Bundle:
    - The *Contract Negotiation Adapter* takes the consumer’s request and compiles a *Request Bundle*.
    - This bundle includes information about the selected dataset and any initial parameters needed to facilitate negotiation. It is forwarded to the consumer’s *Connector (Control Plane)* for further processing.
1. Requesting an Offering from the Provider:
    - The consumer’s *Connector (Control Plane)* sends a *Request Offering* message to the provider’s *Connector (Control Plane)*.
    - This step involves querying the provider’s system to locate the requested dataset and determine its availability.
1. Asset Validation by the Provider’s Connector:
    - The provider’s *Connector (Control Plane)* checks the *Asset Catalogue* for the requested dataset:
        - **If the dataset is not found**, the provider responds with a *Resource Not Found Message*. This message is propagated back through the consumer’s *Connector* and *Contract Negotiation Adapter* to notify the consumer, effectively halting the process.
        - **If the dataset is found**, the workflow transitions into the contract negotiation phase.
1. Contract Negotiation Between Connectors:
    - Once the dataset is validated, the consumer and provider’s *Connectors (Control Planes)* begin negotiating the terms of usage.
    - This includes setting access conditions, pricing, compliance requirements, and obligations. The outcome of this step is a draft contract that must undergo further validation.
1. Policy Evaluation on the Provider’s Side:
    - The draft contract is sent to the provider’s *Policy Engine* for evaluation against governance and compliance rules.
        - **If the policy check fails**, the *Policy Engine* sends a notification back to the consumer (via the *Connector Control Plane* and *Contract Negotiation Adapter*) explaining the violation. The process halts here unless the consumer modifies the request to comply.
        - **If the policy check succeeds**, the *Policy Engine* approves the contract, and the workflow proceeds to finalisation.
1. Notification of Policy Check Results:
    - The results of the policy evaluation (either success or failure) are sent back to the consumer’s *Connector (Control Plane)*.
    - **In case of failure**, the *Contract Negotiation Adapter* notifies the consumer, providing details about the violation.
    - **If the policy check is successful**, the contract is finalised and marked as complete.
1. Finalisation of Contract Agreement:
    - Once approved, the contract agreement is formalised within the *Control Plane* of both the consumer and provider connectors.
    - At this point, both parties have a binding agreement that governs the terms for the upcoming data transfer.
1. Initiation of File Transfer Request:
    - With the contract in place, the consumer’s *Data Plane Extension for S3* sends a *Request File Transfer* message to the provider’s *Data Plane Extension for S3*.
    - This request includes the **contract agreement ID** as a reference, ensuring that the data transfer adheres to the agreed terms.
1. Processing the File Transfer:
    - The provider’s *Data Plane Extension for S3* verifies the file transfer request using the contract ID and cross-checks it against the agreed terms.
    - Once validated, the dataset is securely transferred to the consumer, completing the process.

### ACV Dynamic - BP 09B - Consumer receives data processing service over a dataset via an Application

The consumer seeks to perform actions such as visualisation or processing on a dataset owned by a data provider but does not have direct access to the data itself. Instead, the consumer selects and enters into a contract for an offering from the data provider, which includes the provisioning of an infrastructure resource. An application is then deployed on this infrastructure, enabling the necessary processing of the dataset. Access is provided exclusively through a direct link to the application, ensuring that the consumer cannot directly access the data. As part of the contractual agreement, the consumer is prohibited from attempting to access the data in any way.

**Preconditions:**
- Data Provider has registered the resource at the Connector;
- Data Provider has created the SD for the resource (metadata description) and uploaded the SD to the data catalogue;
- Consumer has logged in through their agent;
- Consumer found the needed resource using the searching capabilities on the Data Catalogue and selected the bundle of dataset, application and infrastructure associated with the dataset.
- If the contract doesn't exist, Consumer and Provider must establish a Contract on the requested resource (BP07) (see relative architecture for further details).

The view shows the dynamic application view of consuming a bundle resource (dataset, application and infrastructure bundled together) by being given access to the provisioned node where the bundle is deployed. It outlines the key functional components involved in the process of consuming the resource.

In this scenario, the goal is to ensure that the consumer gains access only to the application, without direct access to the dataset itself. When the consumer selects and contracts a data processing service offering after the contracting is done, the infrastructure resource provisioning and the deployment of the application over the infrastructure instance will take place in the background and the Consumer will in the end receive the access data and credentials only to the deployed application. The access to the application is not depicted in this scenario.

The components coloured in grey are related to the BP07 (Contract Manager) as well as BP06 (Search) and they are mainly referring to the preconditions.

The diagram represents the action performed to trigger the BP which consists in using the endpoint, with the needed parameters, contained in the selected description, the user can initiate the contract negotiation process.

The diagram also shows the flow of how the consumer is requesting a bundled resource via a data provider to the infrastructure provider and receives the respective access. The consumer will request the offering via the Catalogue Client UI, based on a previously identified search result. The Contract Negotiation Adapter is handling the request from the consumer, filtering for the requested asset on the provider's catalogue and return the offering along with the respective usage and access policies. The user is then accepting those and at the same time start the contract negotiation. The contract negotiation adapter is building the request for the connector. After finalising the contract negotiation, the infrastructure deployment is triggered. Once this step is completed, the access information is passed to the user.

<img src="./media/image56.png" />

1. **Resource Selection**  
    - The **Catalogue Client Application** on the Consumer side initiates a request for consuming a bundled resource (dataset, application and infrastructure) by selecting it from a search result. This request is sent to the **Contract Negotiation Adapter** to begin the process.
1. **Request Offering**  
    - The **Contract Negotiation Adapter** processes the Consumer's request by forwarding it to the **Connector (Control Plane)** on the Data Provider’s side.  
    - The **Connector** checks the requested resource against its **Asset Catalogue**:  
    - If the asset is **not found**, a "Resource Not Found" message is sent back to the Consumer.  
    - If the asset **is found**, the Connector retrieves the associated offering details, including usage and access policies and returns them to the Consumer for review.
1. **Policy Agreement**  
    - The Consumer, using the **Catalogue Client Application**, reviews the retrieved offering details.  
    - Upon agreeing to the usage and access policies, the Consumer initiates a contract negotiation via the **Contract Negotiation Adapter**.
1. **Contract Negotiation Request**  
    - The **Contract Negotiation Adapter** composes a contract negotiation request and sends it to the **Connector (Control Plane)** of the Data Provider.  
    - The **Policy Engine** evaluates the request based on predefined policy rules:  
        - If the **policy check fails**, the Consumer is notified of the violation.  
        - If the **policy check succeeds**, the contract is finalised and a confirmation is sent to the Consumer.
1. **Infrastructure Deployment Trigger**  
    - Once the contract is finalised, the **Connector (Control Plane)** triggers the **Infrastructure Orchestrator** to begin the provisioning process for the infrastructure and application deployment.
1. **Triggering Deployment**  
    - The **Infrastructure Orchestrator** sends a deployment command to the **Triggering Module** of the Infrastructure Provider, detailing the specifications for provisioning the required infrastructure and deploying the application.
1. **Provisioning and Deployment**  
    - The **Triggering Module** provisions the infrastructure instance and deploys the application onto it as per the deployment command.  
    - Once the deployment is complete, the **Triggering Module** fetches the access credentials (e.g., application URL, API keys) and sends them back to the **Infrastructure Orchestrator**.
1. **Returning Access Information**  
    - The **Infrastructure Orchestrator** relays the access information to the **Connector (Control Plane)** on the Data Provider’s side.  
    - The **Connector** forwards the access details to the **Contract Negotiation Adapter**, which delivers them to the Consumer, completing the workflow.  

This scenario follows the one above. Once the login credentials are received, the user accesses the dedicated infrastructure through a direct link.

<img src="./media/image58.png" style="width:7.08724in;height:4.7325in" />

### ACV - Domain 3 - Management/Operation of Data Space

This section describes the architecture for Monitoring and Logging, within a single node (Simpl-Open agent) and does not (yet) consider inter-nodes setup. The diagram presents a static application view of the domain.

<img src="./media/image59.jpeg" />

Simpl-Open Application Component

- This component represents an abstraction of any Simpl-Open application component which are being monitored. These components can produce:
    - Technical logs generated by the application and the underlying platform - e.g. access logs, error logs, etc. ;
    - Business events generated by the application upon specific triggers in the business workflow - e.g. "Participant successfully onboarded";
    - Infrastructure metrics - e.g. CPU utilisation, RAM utilisation, etc. ;
    - Health checks which are APIs implemented by the application components of the Simpl-Open agent to report on the status of the service \- e.g. HTTP 200 "OK".

Platform API
- The platform API is an API provided by the platform on which Simp-Open application components are deployed, which allows to collect enriched logs and metrics.

Monitoring Service
- The **monitoring service** is modelled as a service which is offered to all the Simpl-Open Application Components. It is implemented through the set of components described below.

Log Collection Agent
- The **log collection agent** collects Technical and business logs from each **Simpl-Open application component** and forwards them to the **log ingestion pipeline**.

Log Ingestion Pipeline
- The **log ingestion pipeline** receives the logs from the **log collection agent** and standardises their format before storing them in the **logs repository**.

Infrastructure Metrics Collection Agent
- The **infrastructure metrics collection agent** collects infrastructure metrics from each **Simpl-Open application component** and stores them directly in the **log's repository**.

Logs Repository
- The **logs repository** serves as a central hub to store all types of logs and metrics. It then feeds the **monitoring space**, the **logs visualisation** component and the **reporting** component.

 Monitoring Space
- The **monitoring space** displays dashboards built on top of the different logs but can also directly query health endpoints to display their status.

Logs Visualisation
The **logs visualisation** component allows to run queries on the logs and visualise them in a user interface. Logs visualisation and monitoring space share a common UI with distinct tab for each functionality.

Reporting
- The **reporting** component includes both a user interface from which exports can also be performed and an API to query logs for other purposes such as monitoring federation or billing.

Alert Manager
- The **monitoring space** is connected with an **alert manager** to trigger alerts based on predefined thresholds.

### ACV Dynamic - WF 12B - Local Node Logging and Monitoring

Below diagram describes how the components presented above interact with each other to rend the functionalities.

<img src="./media/image60.jpeg" />

The Simpl-Open Application Component generates various types of data, including technical logs, business events, infrastructure metrics and health check outputs. These data streams are exposed via APIs for collection.

1. **Log and Event Generation**: The Simpl-Open Application Component produces technical logs, business events, infrastructure metrics and health check data, exposing these via APIs.

1. **Logs Collection**: The Logs Collection Agent retrieves technical logs and business events, forwarding them to the Logs Ingestion Pipeline for processing.

1. **Metrics Collection**: The Infrastructure Metrics Collection Agent gathers infrastructure metrics and directly forwards them to the Logs Repository.

1. **Log Transformation**: The Logs Ingestion Pipeline processes and transforms the raw logs into a standardised format before storing them in the Logs Repository.

1. **Centralised Storage**: The Logs Repository stores technical logs, infrastructure metrics and business events in dedicated sections, ensuring they are accessible for subsequent steps.

1. **Log Visualisation**: The Logs Visualisation component retrieves and displays logs for analysis, allowing users to review technical, infrastructure and business-related events.

1. **Data Aggregation**: The Monitoring Space aggregates logs and metrics, enabling real-time analysis of system health and performance.

8. **Alert Generation**: The Alert Manager processes aggregated data, generating alerts for any anomalies or threshold breaches and notifying relevant stakeholders.

1. **Report Generation**: The Reporting Module queries logs and metrics from the Logs Repository to create detailed reports.

1. **Report Presentation**: These reports are displayed through a user-friendly interface, providing actionable insights for decision-making.

## Interfaces

### APIs

The table below presents the APIs of all the components depicted on the application deployment views. These APIs can be correlated to the Application Components Views static diagrams (per domain) through the numbering appearing on both the diagrams and the first column of this table.

Simpl-Open uses 2 types of APIs:

1.  Synchronous JSON/HTTP APIs;
1.  Asynchronous JSON/Kafka APIs.

Each API is described in a functional way and linked to the technical contract definition (e.g. OpenAPI definition for sync APIs) which is stored in GitLab.

The API guidelines of Simpl-Open can be found in the Simpl Contributions Code of Conduct & Guidelines.

The '***Monitoring Integration***' column indicted if an API endpoint emits business log to the centralised monitoring component. In the end state all API endpoints should emits business logs to ensure auditability and traceability of all flows.

<table>
<thead>
<tr class="header">
<th><strong>#</strong></th>
<th><blockquote>
<p><strong>Component</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Sync APIs</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Async APIs</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Monitoring Integration (yes/no)</strong></p>
</blockquote></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td><blockquote>
<p><strong>Name</strong></p>
</blockquote></td>
<td><blockquote>
<p><strong>Technical definition</strong></p>
</blockquote></td>
<td><blockquote>
<p><strong>Name</strong></p>
</blockquote></td>
<td><blockquote>
<p><strong>Technical definition</strong></p>
</blockquote></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>1</p>
</blockquote></td>
<td><blockquote>
<p>SD Tooling</p>
</blockquote></td>
<td><blockquote>
<p>SD Tooling</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/SD%20Controller/enrichAndValidate">/api/v1/sd/enrichAndValidate</a> Register Asset to the Connector</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/SD%20Controller/enrichAndValidate">/api/v1/sd/enrichAndValidate</a> Validate Self- Descriptions</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/Policy%20Controller/getIdentityAttributes">/api/v1/policy/identity/attributes</a> Retrieve available identity attributes</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/Policy%20Controller/getAccessPolicyActions">/api/v1/policy/access/actions</a> Get access policy actions</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/Policy%20Controller/getAccessPolicyJsonLD">/api/v1/policy/access</a> Create Access Policies POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/Policy%20Controller/getUsagePolicyJsonLD">/api/v1/policy/usage</a> Create Usage Policies POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/SD%20Controller/publish">/api/v1/sd/publish</a> Publish Self-Descriptions POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/Contract%20Controller/validate">/api/v1/contract/validate</a> Return JSON validated</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/Conversion%20Controller/getTtlFileContent">/api/v1/shape/fileContent</a> Returns the TTL shape file content for the specified ecosystem and name</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling&amp;/Conversion%20Controller/getAvailableTtlFiles_1">/api/v1/shape/files</a> retrieve all available shapes</p>
<p>/schemas</p>
<p>SD Tooling Validation</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling%2BValidation&amp;/validation-controller/validateTTL">/validate-ttl</a> Validate TTL file POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling%2BValidation&amp;/validation-controller/validateJson">/validate-jsonld</a> Validate JSON file</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=SD%2BTooling%2BValidation&amp;/Status%20Controller/getStatus">/status</a> Return a JSON object with the status information of microservice</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/sdtooling-api-be/-/blob/main/openapi.json">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/sdtooling-api-be/-/blob/main/openapi.json">/simpl-open/development/data1</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/sdtooling-api-be/-/blob/main/openapi.json">/sdtooling-api-be/-/blob/main</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/sdtooling-api-be/-/blob/main/openapi.json">/openapi.json</a></p>
</blockquote></td>
<td><blockquote>
<p>c: schema- changed</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>5</p>
</blockquote></td>
<td><blockquote>
<p>Signer Service</p>
</blockquote></td>
<td><blockquote>
<p><strong>/v1/sign</strong>: sign self-description.</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer/-/blob/ocm-wstack/gen/http/openapi3.json">https://gitlab.eclipse.org/eclipse</a></p>
<p><a href="https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer/-/blob/ocm-wstack/gen/http/openapi3.json">/xfsc/tsa/signer/-/blob/ocm-</a> <a href="https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer/-/blob/ocm-wstack/gen/http/openapi3.json">wstack/gen/http/openapi3.json</a></p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>6</p>
</blockquote></td>
<td><blockquote>
<p>Catalogue Client Application</p>
</blockquote></td>
<td><blockquote>
<p>XSFC ADV Search</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=XSFC%2BADV%2BSearch&amp;/Search%20Controller/postQuickSearch">/api/v1/sd/search/quick</a> quick search;</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=XSFC%2BADV%2BSearch&amp;/Search%20Controller/postAdvancedSearch">/api/v1/sd/search/advanced</a> advanced search GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=XSFC%2BADV%2BSearch&amp;/Search%20Controller/getSelfDescriptions">/api/v1/sd/search</a> Returns self-description</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=XSFC%2BADV%2BSearch&amp;/Shape%20Controller/getFiles">/api/v1/shape/files</a> Return all available shapes ttl file based on ecosystem</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=XSFC%2BADV%2BSearch&amp;/Shape%20Controller/getFile">/api/v1/shape/file</a> Return the file shape ttl if present</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/xsfc-advsearch-be/-/blob/main/openapi.json">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/xsfc-advsearch-be/-/blob/main/openapi.json">/simpl-open/development/data1</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/xsfc-advsearch-be/-/blob/main/openapi.json">/xsfc-advsearch-be/-/blob/main</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/xsfc-advsearch-be/-/blob/main/openapi.json">/openapi.json</a></p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>7</p>
</blockquote></td>
<td><blockquote>
<p>Schema Management</p>
</blockquote></td>
<td><blockquote>
<p><strong>changeSchemaConfiguration</strong>: update the yaml configuration;</p>
<p><strong>uploadSchemaConfiguration</strong>: add a new yaml configuration;</p>
<p><strong>revokeSchema</strong>: delete the configuration and remove the schema from the catalogue;</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">/simpl-open/development/gaia-</a> <a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">x-edc/poc-gaia-edc/-/blob</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">/feature/1234/Swagger.json</a></p>
</blockquote></td>
<td><blockquote>
<p>p: schema- changed</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th></th>
<th></th>
<th><blockquote>
<p><strong>listAvailableSchema</strong>: list all the schemas currently loaded in the catalogue;</p>
<p><strong>transformSchema</strong>: transform the yaml configuration to a semantic schema, publish to the catalogue, inform provider;</p>
<p><strong>syncSchema</strong>: return all the events in topic schema- changed since offset.</p>
</blockquote></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>8</p>
</blockquote></td>
<td><blockquote>
<p>Vocabulary Management</p>
</blockquote></td>
<td><blockquote>
<p><strong>listVocabularies; removeVocabulary; UploadVocabulary.</strong></p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">/simpl-open/development/gaia-</a> <a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">x-edc/poc-gaia-edc/-/blob</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">/feature/1234/Swagger.json</a></p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>9</p>
</blockquote></td>
<td><blockquote>
<p>Catalogue</p>
</blockquote></td>
<td><ol type="a">
<li><blockquote>
<p>get a full list of all vocabularies and schemas stored in the catalogue;</p>
</blockquote></li>
<li><blockquote>
<p>add a vocabulary or schema to the catalogue;</p>
</blockquote></li>
<li><blockquote>
<p>get a specific schema/vocabulary;</p>
</blockquote></li>
<li><blockquote>
<p>delete a schema/vocabulary;</p>
</blockquote></li>
<li><blockquote>
<p>revoke a self-description;</p>
</blockquote></li>
<li><blockquote>
<p>get the complete self-description;</p>
</blockquote></li>
<li><blockquote>
<p>publish a self-description to the catalogue;</p>
</blockquote></li>
<li><blockquote>
<p>sends a cypher query to the Neo4J database for search (used for quick and advanced search);</p>
</blockquote></li>
<li><blockquote>
<p>validate a self description on Semantics, VPSignature and/or VCSignature depending on the options selected in the request.</p>
</blockquote></li>
</ol></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">/simpl-open/development/gaia-</a> <a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">x-edc/poc-gaia-edc/-/blob</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/gaia-x-edc/poc-gaia-edc/-/blob/feature/1234/Swagger.json">/feature/1234/Swagger.json</a></p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>12</p>
</blockquote></td>
<td><blockquote>
<p>Query Mapper A dapter</p>
</blockquote></td>
<td><blockquote>
<p><strong>quickSearch AdvancedSearch</strong></p>
</blockquote></td>
<td><blockquote>
<p><a href="https://adapter.dev.simpl-europe.eu/swagger-ui/index.html">https://adapter.dev.simpl-</a> <a href="https://adapter.dev.simpl-europe.eu/swagger-ui/index.html">europe.eu/swagger-ui/index.</a> <a href="https://adapter.dev.simpl-europe.eu/swagger-ui/index.html">html</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>13</p>
</blockquote></td>
<td><blockquote>
<p>Tier 1 Authentication Provider</p>
</blockquote></td>
<td><blockquote>
<p>Keycloak</p>
<p>OIDC: set of APIs for managing authentication;</p>
<p>GET Realms: API for retrieving all the Realms configured; GET Realm by Realm Name: API for retrieving a Realm using its name;</p>
<p>GET Users: API for retrieving the user list of a Realm; GET Roles: API for retrieving the role list of a Realm; GET Roles by User ID: API for retrieving the roles assigned to a user.</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://www.keycloak.org/docs-api/latest/rest-api/index.html">https://www.keycloak.org/docs-</a> <a href="https://www.keycloak.org/docs-api/latest/rest-api/index.html">api/latest/rest-api/index.html</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>14</p>
</blockquote></td>
<td><blockquote>
<p>Tier 2 Authentication Provider</p>
</blockquote></td>
<td><blockquote>
<p>Keypair Controller</p>
<p>GET /keypair - Get installed KeyPair POST /keypair - Import KeyPair</p>
<p>POST /keypair/generate - Generate KeyPair</p>
<p>CRS Controller</p>
<p>POST /csr/generate - Generate CSR</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/authentication_provider/-/tree/main/openapi?ref_type=heads">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/authentication_provider/-/tree/main/openapi?ref_type=heads">/simpl-open/development/iaa</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/authentication_provider/-/tree/main/openapi?ref_type=heads">/authentication_provider/-/tree</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/authentication_provider/-/tree/main/openapi?ref_type=heads">/main/openapi?ref_type=heads</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>15</p>
</blockquote></td>
<td><blockquote>
<p>User &amp; Roles</p>
</blockquote></td>
<td><blockquote>
<p>User Roles</p>
<p>role-controller: a set of APIs for managing roles and the assignment between role and identity attributes;</p>
<p>POST /role/{id}/identity-attributes - <em>a ssigns the identity attributes to a role;</em></p>
<p>POST /role/{id}/duplicate-identity- attribute - <em>copies the identity attributes assignment from a source role to another target role;</em></p>
<p>POST /role/assigned-identity- attributes - <em>retrieves the identity attributes for a set of roles;</em></p>
<p>DELETE /role - <em>delete the assignment of identity attributes from a role.</em></p>
<p>credential-controller: a set of APIs for getting the information about the credential installed within the agent;</p>
<p>GET /credential - <em>gets the information about the credential installed;</em></p>
<p>POST /credential - <em>installs the credential;</em> DELETE /credential - <em>deletes the credential installed;</em></p>
<p>GET /credential/public-key - <em>gets the public key information about the credential installed;</em></p>
<p>GET /credential/my-id - <em>gets the id information about the credential installed.</em></p>
<p>user-controller: a set of APIs for managing users and related information associated with the user;</p>
<p>GET /user - <em>gets the Tier 1 users;</em></p>
<p>GET /user/{uuid}/roles - <em>gets the Tier 1 roles associated with the user.</em></p>
<p>session-controller: a set of APIs for managing information about the session of a participant, including the retrieval of identity attributes from the ephemeral proof;</p>
<p>GET /session/{participantId} - <em>retrieves the session information of a participant.</em></p>
<p>identity-attribute-controller: a set of APIs for managing information about the identity attributes stored locally in the agent;</p>
<p>GET /identity-attribute/search - <em>searche s the identity attributes stored locally in the agent.</em></p>
<p>agent-controller: a set of APIs for managing agent communication and providing request and synchronisation functionalities for identity attributes from the ephemeral proof to the local copy.</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/users-roles/-/tree/main/openapi?ref_type=heads">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/users-roles/-/tree/main/openapi?ref_type=heads">/simpl-open/development/iaa</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/users-roles/-/tree/main/openapi?ref_type=heads">/users-roles/-/tree/main</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/users-roles/-/tree/main/openapi?ref_type=heads">/openapi?ref_type=heads</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>16</p>
</blockquote></td>
<td><blockquote>
<p>Security Attributes Provider</p>
</blockquote></td>
<td><blockquote>
<p>Security Attributes Provider</p>
<p>identity-attribute-controller: a set of APIs for managing identity attributes and the assignment/unassignment functionalities to the participant:</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/security-attributes-provider/-/tree/main/openapi?ref_type=heads">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/security-attributes-provider/-/tree/main/openapi?ref_type=heads">/simpl-open/development/iaa</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/security-attributes-provider/-/tree/main/openapi?ref_type=heads">/security-attributes-provider/-</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/security-attributes-provider/-/tree/main/openapi?ref_type=heads">/tree/main/openapi?</a> <a href="https://code.europa.eu/simpl/simpl-open/development/iaa/security-attributes-provider/-/tree/main/openapi?ref_type=heads">ref_type=heads</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th></th>
<th></th>
<th><blockquote>
<p>GET /identity-attribute/{id} - <em>retrieves the identity attribute;</em></p>
<p>PUT /identity-attribute/{id} - <em>updates the identity attribute;</em></p>
<p>POST /identity-attribute - <em>creates the identity attribute;</em></p>
<p>GET /identity-attribute/search - <em>searche s the identity attributes;</em></p>
<p>DELETE /identity-attribute/{id} - <em>deletes the identity attribute;</em></p>
<p>PUT /identity-attribute/assignable/</p>
<p>{value} - <em>changes the assignable value to make an attribute assignable or not assignable;</em></p>
<p>PUT /identity-attribute/assign- participant/{userId} - <em>assigns the identity attributes to a participant;</em></p>
<p>DELETE /identity-attribute/unassign- participant/{userId} - <em>deletes the assignment (unassign) the identity attributes to a participant;</em></p>
<p>PUT /identity-attribute/add- participant-type/{participantType} - <em>ass igns the identity attributes to a participant type.</em></p>
<p>mtls-controller</p>
<p>GET /mtls/identity-attribute - <em>retrieves the identity attributes assigned to a participant's ID;</em> GET /mtls/identity-attribute/</p>
<p>{certificateId} - <em>retrieves the identity</em></p>
<p><em>attributes assigned to a credential Id.</em></p>
</blockquote></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>17</p>
</blockquote></td>
<td><blockquote>
<p>Identity Provider</p>
</blockquote></td>
<td><blockquote>
<p>Identity Provider</p>
<p>participant-controller: a set of APIs for managing participants including the onboarding functionalities</p>
<p>PUT /participant/{userId} - <em>changes the detail of a participant;</em></p>
<p>GET /participant - <em>retrieves the participant's information;</em></p>
<p>POST /participant - <em>creates an applicant participant;</em></p>
<p>POST /participant/initialize - <em>at the approval of the onboarding request, creates the participant and its credentials;</em></p>
<p>POST /participant/attachment - <em>uploads the documents needed during the onboarding procedure;</em></p>
<p>GET /participant/{participantId}</p>
<p>/credential-validity - <em>retrieves the expiration date of the credential of a participant;</em> GET /participant/search - <em>searches for participants.</em></p>
<p>mtls-ephemeral-proof-controller</p>
<p>POST /mtls/token - <em>generates the ephemeral proof of a participant.</em></p>
<p>mtls-controller</p>
<p>GET /mtls/echo - <em>technical API for testing mTLS communication.</em></p>
<p>certificate-controller</p>
<p>GET /certificate/{certificateId} - <em>retriev es the credential of a participant;</em></p>
<p>DELETE /certificate/{certificateId} - <em>d eletes (revokes) a credential of a participant.</em></p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/identity-provider/-/tree/main/openapi?ref_type=heads">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/identity-provider/-/tree/main/openapi?ref_type=heads">/simpl-open/development/iaa</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/identity-provider/-/tree/main/openapi?ref_type=heads">/identity-provider/-/tree/main</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/identity-provider/-/tree/main/openapi?ref_type=heads">/openapi?ref_type=heads</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td><blockquote>
<p>EJBCA REST Interface API</p>
<p>GET /ejbca/publicweb/status/ocsp - <em>check s the status and availability of the OCSP (Online Certificate Status Protocol) service provided by EJBCA;</em></p>
<p>GET /ejbca/publicweb/webdist/certdist</p>
<p>- <em>distributes certificate-related files, such as Certificate Authority (CA) certificates and Certificate Revocation Lists (CRLs).</em></p>
</blockquote></td>
<td><blockquote>
<p><a href="https://docs.keyfactor.com/ejbca/latest/ejbca-rest-interface">https://docs.keyfactor.com</a></p>
<p><a href="https://docs.keyfactor.com/ejbca/latest/ejbca-rest-interface">/ejbca/latest/ejbca-rest-</a> <a href="https://docs.keyfactor.com/ejbca/latest/ejbca-rest-interface">interface</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>18</p>
</blockquote></td>
<td><blockquote>
<p>Onboarding</p>
</blockquote></td>
<td><blockquote>
<p>Onboarding Template APIs</p>
<p>GET /onboarding-template/{participantType}: Get Onboarding Template by Participant Type</p>
<p>PUT /onboarding-template/{participantType}: Update Onboarding Template</p>
<p>DELETE /onboarding-template/</p>
<p>{participantType}: Delete Onboarding Template PATCH /onboarding-template/</p>
<p>{participantType}: Update Onboarding Template GET /onboarding-template: Get Onboarding Templates</p>
<p>Onboarding Status APIs</p>
<p>GET /onboarding-status/{value}: Get Onboarding Status by Value</p>
<p>PUT /onboarding-status/{value}: Update Onboarding Status</p>
<p>DELETE /onboarding-status/{value}: Delete Onboarding Status</p>
<p>GET /onboarding-status/is-final: Check if Onboarding Status is Final</p>
<p>GET /onboarding-status/initial: Get Initial Onboarding Status</p>
<p>MIME Type APIs</p>
<p>GET /mime-type/{id}: Get MIME type by ID PUT /mime-type/{id}: Update MIME type by ID</p>
<p>DELETE /mime-type/{id}: Delete MIME type by ID GET /mime-type: Get all MIME types</p>
<p>POST /mime-type: Create a new MIME type</p>
<p>Onboarding Request Apis</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/onboarding/-/tree/main/openapi?ref_type=heads">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/onboarding/-/tree/main/openapi?ref_type=heads">/simpl-open/development/iaa</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/onboarding/-/tree/main/openapi?ref_type=heads">/onboarding/-/tree/main</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/iaa/onboarding/-/tree/main/openapi?ref_type=heads">/openapi?ref_type=heads</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th></th>
<th></th>
<th><blockquote>
<p>GET /onboarding-request: Search Onboarding Requests</p>
<p>POST /onboarding-request: Create Onboarding Request</p>
<p>POST /onboarding-request/{id}/document: Add Document to Onboarding Request</p>
<p>PATCH /onboarding-request/{id}/document: Set Document for Onboarding Request</p>
<p>PATCH /onboarding-request/{id}/status: Set Onboarding Request Status</p>
<p>PATCH /onboarding-request/{id}/expiration- timeframe: Set Expiration Timeframe for Onboarding Request</p>
<p>PATCH /onboarding-request/{id}/comment: Add Comment to Onboarding Request</p>
<p>GET /onboarding-request/</p>
<p>{onboardingRequestId}: Get Onboarding Request GET /onboarding-request/</p>
<p>{onboardingRequestId}/document/{documentId}</p>
<p>: Get Document from Onboarding Request DELETE /onboarding-request/</p>
<p>{onboardingRequestId}/document/{documentId}</p>
<p>: Delete Document from Onboarding Request Participant Type APIs</p>
<p>GET /participant-type: Get all participant types Credential Request APIs</p>
<p>POST /credential-request: Create a new credential request</p>
</blockquote></th>
<th></th>
<th></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>20</p>
</blockquote></td>
<td><blockquote>
<p>Connector</p>
</blockquote></td>
<td><blockquote>
<p><strong>Management API</strong></p>
<p><strong>Configuring and managing Assets (Any kind of resources);</strong></p>
<p><strong>Assign Policies;</strong></p>
<p><strong>Assign Contract Templates.</strong></p>
</blockquote></td>
<td><blockquote>
<p><a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/management-api/0.7.0">https://app.swaggerhub.com</a></p>
<p><a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/management-api/0.7.0">/apis/eclipse-edc-bot</a></p>
<p><a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/management-api/0.7.0">/management-api/0.7.0</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>21</p>
</blockquote></td>
<td><blockquote>
<p>Connector</p>
</blockquote></td>
<td><blockquote>
<p><strong>Control Plane</strong></p>
<p><strong>Start Contract negotiation.</strong></p>
</blockquote></td>
<td><blockquote>
<p><a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/control-api/0.7.0">https://app.swaggerhub.com</a></p>
<p><a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/control-api/0.7.0">/apis/eclipse-edc-bot/control-</a> <a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/control-api/0.7.0">api/0.7.0</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>22</p>
</blockquote></td>
<td><blockquote>
<p>Connector</p>
</blockquote></td>
<td><blockquote>
<p><strong>Data Plane</strong></p>
<p><strong>Data Transfer, CRUD.</strong></p>
</blockquote></td>
<td><blockquote>
<p><a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/public-api/0.7.0">https://app.swaggerhub.com</a></p>
<p><a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/public-api/0.7.0">/apis/eclipse-edc-bot/public-api</a></p>
<p><a href="https://app.swaggerhub.com/apis/eclipse-edc-bot/public-api/0.7.0">/0.7.0</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>23</p>
</blockquote></td>
<td><blockquote>
<p>Triggering Module</p>
</blockquote></td>
<td><blockquote>
<p>Deployment Script ID management API is providing the following functionalities:</p>
<p>Adding the Deployment Script (also from the UI, which relies on this API);</p>
<p>Removing the Deployment Script (also from the UI, which relies on this API. The removal process will remove the deployment script only from the repository and not from the database, to keep a trace for future potential business needs. If the business decides to also remove it from the data base, the technological implementation is effortless); Triggering the deployment Script (at the time of contracting an offer on the catalogue, if the offer has a DeploymentScriptID, the API will be called and that script will be executed).</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/infrastructure/infrastructure-be/-/blob/develop/openapi/script-management-api.yaml">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/infrastructure/infrastructure-be/-/blob/develop/openapi/script-management-api.yaml">/simpl-open/development</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/infrastructure/infrastructure-be/-/blob/develop/openapi/script-management-api.yaml">/infrastructure/infrastructure-</a> <a href="https://code.europa.eu/simpl/simpl-open/development/infrastructure/infrastructure-be/-/blob/develop/openapi/script-management-api.yaml">be/-/blob/develop/openapi</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/infrastructure/infrastructure-be/-/blob/develop/openapi/script-management-api.yaml">/script-management-api.yaml</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>24</p>
</blockquote></td>
<td><blockquote>
<p>Contract Manager Orchestrator</p>
</blockquote></td>
<td><blockquote>
<p>Issue Verifiable credential</p>
<p>POST /contract/v1/credentials/agreements/</p>
<p>{contractAgreementId}/definitions/</p>
<p>{contractDefinitionId}</p>
<p>Confirm signing of the Contract Agreement (setup status) POST /contract/v1/agreements/</p>
<p>{contractAgreementId}/definitions/</p>
<p>{contractDefinitionId}/status Get Contract Agreement</p>
<p>GET /contract/v1/agreements/</p>
<p>{contractAgreementId} Get Contract Agreement File</p>
<p>GET /contract/v1/agreements/file/</p>
<p>{contractAgreementId}</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/develop/http">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/develop/http">/simpl-open/development</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/develop/http">/contract-billing/contract/-/tree</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/develop/http">/develop/http</a></p>
</blockquote></td>
<td><blockquote>
<p>Issue Verifiabl e credenti al</p>
<p>Response</p>
<p>C</p>
<p>o nt r a ct A</p>
<p>g r e e m e nt R</p>
<p>e s p o n s e E</p>
<p>v e nt</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">src/main/java/eu/europa/ec</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">/simpl/contracts/kafka/events ·</a> <a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">main · Simpl / Simpl-Open /</a> <a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">Development / Contract-Billing</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">/ contract · GitLab</a></p>
</blockquote></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>25</p>
</blockquote></td>
<td><blockquote>
<p>Contract Manager Backend</p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td><blockquote>
<p><strong>/</strong></p>
</blockquote></td>
<td><blockquote>
<p>Issue Verifiabl e credenti al Request</p>
<p>C</p>
<p>o</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">src/main/java/eu/europa/ec</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">/simpl/contracts/kafka/events ·</a> <a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">main · Simpl / Simpl-Open /</a> <a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">Development / Contract-Billing</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/contract/-/tree/main/src/main/java/eu/europa/ec/simpl/contracts/kafka/events">/ contract · GitLab</a></p>
</blockquote></td>
<td></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th></th>
<th></th>
<th></th>
<th></th>
<th><blockquote>
<p>nt r a ct A</p>
<p>g r e e m e nt R</p>
<p>e q u e st E</p>
<p>v e nt</p>
<p>Confirm signing of the Contract Agreem ent</p>
<p>S</p>
<p>ta tu s U</p>
<p>p d at e R</p>
<p>e q u e st E</p>
<p>v e nt</p>
</blockquote></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>27</p>
</blockquote></td>
<td><blockquote>
<p>VC Issuer</p>
</blockquote></td>
<td><blockquote>
<p>Issue Verifiable Credential.</p>
</blockquote></td>
<td><blockquote>
<p><img src="./media/image14.png" style="width:1.02847in;height:0.4375in" />Currently under investigation</p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>28</p>
</blockquote></td>
<td><blockquote>
<p>Contract Consumption Adapter</p>
</blockquote></td>
<td><blockquote>
<p>Contract Consumption</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=Contract%2BConsumption&amp;/Contract%20Negotiation/searchOffers">/api/v1/contract/offers/search</a> Request an offering from a provider</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=Contract%2BConsumption&amp;/Contract%20Negotiation/startNegotiation_1">/api/v1/contract/negotiation/start</a> Request contract negotiation for a specific asset</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=Contract%2BConsumption&amp;/Contract%20Negotiation/getNegotiationStatus_1">/api/v1/contract/negotiation/status/{id}</a> Receive the Status of contract negotiation</p>
<p>GET <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=Contract%2BConsumption&amp;/Transfer%20Process/getTransferStatus_1">/api/v1/transfer/status/{id}</a> Get the transfer process status</p>
<p>POST <a href="https://t1.gaiax-edc-dev-sd.dev.simpl-europe.eu/swagger-ui/webjars/swagger-ui/index.html?urls.primaryName=Contract%2BConsumption&amp;/Transfer%20Process/startTransfer_1">/api/v1/transfer/start</a> Initiate a new transfer process</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/contract-consumption-be/-/blob/develop/openapi.json?ref_type=heads">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/contract-consumption-be/-/blob/develop/openapi.json?ref_type=heads">/simpl-open/development/data1</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/contract-consumption-be/-/blob/develop/openapi.json?ref_type=heads">/contract-consumption-be/-/blob</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/data1/contract-consumption-be/-/blob/develop/openapi.json?ref_type=heads">/develop/openapi.json?</a> <a href="https://code.europa.eu/simpl/simpl-open/development/data1/contract-consumption-be/-/blob/develop/openapi.json?ref_type=heads">ref_type=heads</a></p>
</blockquote></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>29</p>
</blockquote></td>
<td><blockquote>
<p>Notification Service</p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td><blockquote>
<p>/</p>
</blockquote></td>
<td><blockquote>
<p>Notifi cation Message</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/notification-service/-/blob/develop/docs/asyncApi/asyncapi.yaml?ref_type=heads">https://code.europa.eu/simpl</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/notification-service/-/blob/develop/docs/asyncApi/asyncapi.yaml?ref_type=heads">/simpl-open/development</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/notification-service/-/blob/develop/docs/asyncApi/asyncapi.yaml?ref_type=heads">/contract-billing/notification-</a> <a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/notification-service/-/blob/develop/docs/asyncApi/asyncapi.yaml?ref_type=heads">service/-/blob/develop/docs</a></p>
<p><a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/notification-service/-/blob/develop/docs/asyncApi/asyncapi.yaml?ref_type=heads">/asyncApi/asyncapi.yaml?</a> <a href="https://code.europa.eu/simpl/simpl-open/development/contract-billing/notification-service/-/blob/develop/docs/asyncApi/asyncapi.yaml?ref_type=heads">ref_type=heads</a></p>
</blockquote></td>
<td></td>
</tr>
</tbody>
</table>

> completed, planned

### User Interfaces

> The Simpl-Open UX/UI Style Guide can be found in the Simpl
> Contributions Code of Conduct & Guidelines.

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>#</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Component</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Static View</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Description</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Functionalities</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>A</p>
</blockquote></td>
<td><blockquote>
<p>User &amp; Roles</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">ACV - Domain 1</a></p>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">- Onboarding &amp;</a> <a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">IAA</a></p>
</blockquote></td>
<td><blockquote>
<p>IAA frontend that allows to manage participant local users, assign roles to user and assign identity attributes to roles.</p>
</blockquote></td>
<td><blockquote>
<p>See the list of the users in the agent;</p>
<p>List the roles defined for the agent (both Participant and Governance Authority); List the local copy of identity attributes of the Data Space.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>B</p>
</blockquote></td>
<td><blockquote>
<p>Onboarding</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">ACV - Domain 1</a></p>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">- Onboarding &amp;</a> <a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">IAA</a></p>
</blockquote></td>
<td><blockquote>
<p>IAA frontend that allows Participant and Governance Authority representatives to manage the onboarding requests of</p>
</blockquote></td>
<td><blockquote>
<p>Governance Authority Representative</p>
<p>Manage onboarding procedure templates along with document templates; Approve or reject an onboarding request;</p>
<p>Request new documents on an open onboarding request; Add comments to an Onboarding Request.</p>
<p>Participant Representative</p>
<p>Creating temporary credentials for a dataspace applicant; Open a new onboarding request;</p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th></th>
<th></th>
<th></th>
<th><blockquote>
<p>new participants in the Governance Authority agent.</p>
</blockquote></th>
<th><blockquote>
<p>Add comments to an onboarding request;</p>
<p>Upload documents along with an onboarding request; Submit an onboarding request for review;</p>
<p>Upload a participant public key; Download participant credentials.</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>C</p>
</blockquote></td>
<td><blockquote>
<p>Security Attributes Provider</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">ACV - Domain 1</a></p>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">- Onboarding &amp;</a> <a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">IAA</a></p>
</blockquote></td>
<td><blockquote>
<p>IAA frontend component that allows a Governance Authority representative to manage the security attributes of a Data Space</p>
</blockquote></td>
<td><blockquote>
<p>Create identity attributes for the Data Space;</p>
<p>Assign identity attributes to a participant type (Consumer or Producer); Unassign identity attributes to a participant type.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>D</p>
</blockquote></td>
<td><blockquote>
<p>Identity Provider</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">ACV - Domain 1</a></p>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">- Onboarding &amp;</a> <a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">IAA</a></p>
</blockquote></td>
<td><blockquote>
<p>N/A not in MVP scope</p>
</blockquote></td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>E</p>
</blockquote></td>
<td><blockquote>
<p>Participant Utility</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">ACV - Domain 1</a></p>
<p><a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">- Onboarding &amp;</a> <a href="https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148161">IAA</a></p>
</blockquote></td>
<td><blockquote>
<p>IAA frontend that allows the management of credentials Participant Agent. It allows a Participant Representative to generate Keypairs and install credentials to complete the onboarding process</p>
</blockquote></td>
<td><blockquote>
<p>Create a Keypair;</p>
<p>Upload a locally generated Keypair;</p>
<p>Upload the credential provided by the Governance Authority at the end of the onboarding process.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>F</p>
</blockquote></td>
<td><blockquote>
<p>Catalogue Client Application</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">ACV - Domain 2</a></p>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">- Publish and</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">consume</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">resources</a></p>
</blockquote></td>
<td><blockquote>
<p>The Catalogue Client Application is the primary interface through which users interact with the Catalogue. It presents search fields and options to users, which in case of advanced search are defined by the schema.</p>
</blockquote></td>
<td><blockquote>
<p><strong>Quick Search:</strong></p>
<p>put a number of search terms into the bar</p>
<p><img src="./media/image61.jpeg" style="width:4.70078in;height:2.57365in" /></p>
<p>click on "Search" to receive the results</p>
<p><img src="./media/image62.jpeg" style="width:4.08119in;height:2.64875in" /></p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td><blockquote>
<p><strong>Advanced Search</strong></p>
<p>Select the Schema to search for</p>
<p><img src="./media/image62.jpeg" style="width:4.08119in;height:2.64875in" /></p>
<p>Fill out the properties that you want to search on</p>
<p><img src="./media/image63.jpeg" style="width:4.08119in;height:2.64875in" /></p>
<p>Click on "Search" to receive the results</p>
<p><img src="./media/image64.jpeg" style="width:4.08119in;height:2.64875in" /></p>
<p><strong>Data Consumption</strong></p>
<p>Search for a valid document (see above)</p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td><blockquote>
<p><img src="./media/image65.jpeg" style="width:4.79049in;height:5.13333in" /></p>
<p>Click on the "More details" button to enable the "Request resource" button Click on the "Request resource" button</p>
<p>A contract offer will appear after a short loading period</p>
<p><img src="./media/image66.jpeg" style="width:4.72839in;height:3.735in" /></p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td><blockquote>
<p>Clicking "Decline" will close the modal</p>
<p>Clicking "Accept" will start the contract negotiation and will redirect to the contract negotiation status page</p>
<p><img src="./media/image67.jpeg" style="width:4.77596in;height:4.22344in" /></p>
<p>The page refreshes every 3 seconds automatically to retrieve a new status until the status is "FINALIZED". It stops auto-refresh a the page to refresh the status.</p>
<p>When the status is "FINALIZED" the "Start Transfer" button will appear.</p>
<p>Clicking "Start transfer" will open a modal and it'll display the required data destination fields depending on resource type. For dat</p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td><blockquote>
<p><img src="./media/image68.jpeg" style="width:4.77673in;height:4.31771in" /></p>
<p>Fill out the fields one-by-one, then scroll down to the bottom of the form and click the "Start Transfer" button:</p>
<p><img src="./media/image69.png" style="width:4.72023in;height:2.5151in" /></p>
<p>You'll be redirected to the transfer process status page:</p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th></th>
<th></th>
<th></th>
<th></th>
<th><blockquote>
<p><img src="./media/image70.jpeg" style="width:4.7915in;height:3.72396in" /></p>
<p>The page refreshes every 3 seconds automatically until the "DEPROVISIONED" or "TERMINATED" state is reached. The page c</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>G</p>
</blockquote></td>
<td><blockquote>
<p>SD Tooling</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">ACV - Domain 2</a></p>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">- Publish and</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">consume</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">resources</a></p>
</blockquote></td>
<td><blockquote>
<p>Frontend with the forms for the provider to create Self- Descriptions. Written in Angular and NodeJS. The result is a SD in the form of a JSON-LD</p>
<p>document that can be uploaded to the catalogue.</p>
</blockquote></td>
<td><blockquote>
<p><img src="./media/image71.png" style="width:3.45556in;height:2.60417in" />Select Schema for the SD to create</p>
<p>Fill out the generated form with all mandatory properties</p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th></th>
<th></th>
<th></th>
<th></th>
<th><blockquote>
<p><img src="./media/image72.png" style="width:4.70078in;height:2.57365in" /></p>
<p>Publish the SD to the catalogue on the Governance Authority</p>
<p><img src="./media/image73.png" style="width:4.70078in;height:2.57365in" /></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>H</p>
</blockquote></td>
<td><blockquote>
<p>Schema Management UI</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">ACV - Domain 2</a></p>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">- Publish and</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">consume</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">resources</a></p>
</blockquote></td>
<td>TBD after MVP.</td>
<td></td>
</tr>
<tr class="even">
<td><blockquote>
<p>I</p>
</blockquote></td>
<td><blockquote>
<p>Vocabulary Management UI</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">ACV - Domain 2</a></p>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">- Publish and</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">consume</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">resources</a></p>
</blockquote></td>
<td>TBD after MVP.</td>
<td></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>J</p>
</blockquote></td>
<td><blockquote>
<p>Infrastructure Deployment Script Management UI</p>
</blockquote></td>
<td><blockquote>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">ACV - Domain 2</a></p>
<p><a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">- Publish and</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">consume</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/ACV%2B-%2BDomain%2B2%2B-%2BPublish%2Band%2Bconsume%2Bresources">resources</a></p>
</blockquote></td>
<td><blockquote>
<p>User Interface for adding and removing (invalidating) the Deployment Scripts, that can provision infrastructure resources and</p>
<p>/or deploy applications.</p>
</blockquote></td>
<td></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td></td>
<td><blockquote>
<p>Add/Upload a Deployment Script</p>
<p><img src="./media/image74.jpeg" style="width:4.45205in;height:2.3975in" /></p>
<p>List Deployment Scripts</p>
<p><img src="./media/image75.jpeg" style="width:4.35089in;height:1.015in" /></p>
<p>Download Script</p>
<p><img src="./media/image76.png" style="width:3.35492in;height:1.49323in" /></p>
<p>Inactivate Script</p>
<p><img src="./media/image77.png" style="width:2.6778in;height:1.39531in" /></p>
</blockquote></td>
</tr>
</tbody>
</table>

## Traceability from the functional architecture

> The following table presents a mapping between the components from the
> functional architecture and the ones from the application
> architecture.

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Functional Component</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Application Component</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Onboarding</p>
</blockquote></td>
<td><blockquote>
<p>Onboarding</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>IAA</p>
</blockquote></td>
<td><blockquote>
<p>Authorisation</p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>Tier 1 Authentication Provider</p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>Tier 2 Authentication Provider</p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>Identity Provider</p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>Security Attributes Provider</p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>User &amp; Roles</p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>Credential Database/Vault</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Vocabulary Management</p>
</blockquote></td>
<td><blockquote>
<p>Vocabulary Management</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Schema Management</p>
</blockquote></td>
<td><blockquote>
<p>Schema Management</p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>Schema Registry</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Service Offering Editor</p>
</blockquote></td>
<td><blockquote>
<p>SD Tooling</p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>Signer Service</p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>Wallet</p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>Policy Template Datastore</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Federated Catalogue</p>
</blockquote></td>
<td><blockquote>
<p>Catalogue</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Search</p>
</blockquote></td>
<td><blockquote>
<p>Catalogue Client Application</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Data Space Connector</p>
</blockquote></td>
<td><blockquote>
<p>Connector</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Contract Management</p>
</blockquote></td>
<td><blockquote>
<p>Contract Manager Orchestrator</p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>Contract Manager Backend</p>
</blockquote></td>
</tr>
<tr class="odd">
<td></td>
<td><blockquote>
<p>Contract Template Datastore</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Data Transfer</p>
</blockquote></td>
<td><blockquote>
<p>Connector</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Infrastructure Management</p>
</blockquote></td>
<td><blockquote>
<p>Triggering Module</p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td><blockquote>
<p>Infrastructure Provisioner</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Observability</p>
</blockquote></td>
<td><blockquote>
<p>Monitoring Module</p>
</blockquote></td>
</tr>
</tbody>
</table>

# Simpl-Open Data Architecture

Simpl-Open Data Architecture presents data entities and/or collections and how they are structured within the system.

Given that Simpl-Open combines existing/reusable open-source components and custom-built components, the following approach is followed:

1.  For open-source components, the dedicated sub-section provides a link to the available data model documentation of the component.

1.  For custom components, the dedicated sub-section describes the data model per component (as per the microservices approach) through the following layers:

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Layer</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Description</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Concep tual</p>
</blockquote></td>
<td><blockquote>
<p>The conceptual data model (CDM) operates at a high level, providing an overarching perspective on the application's data needs. It defines a broad and simplified view of the data to create a shared understanding of the application by capturing the essential concepts. These essential concepts are captured in an Entity Relationship Diagram (ERD) and the accompanying entity definitions.</p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th><blockquote>
<p>Logical</p>
</blockquote></th>
<th><blockquote>
<p>The logical data model (LDM) contains representations that fully defines relationships in data, adding the details and structure of essential entities. The LDM remains data platform agnostic because it focuses on business needs, flexibility and portability.</p>
<p>The LDM includes the specific attributes of each entity, the relationships between entities and the cardinality of those relationships.</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Physical</p>
</blockquote></td>
<td><blockquote>
<p>The physical data model (PDM) is a data model that represents relational data objects. It describes the technology-specific and database- specific implementation of the data model and is the last step in transforming from the logical data model to a working database. The physical data model includes all the needed physical details to build the database.</p>
</blockquote></td>
</tr>
</tbody>
</table>

## Open-Source Components Data Model

<table>
<thead>
<tr class="header">
<th><strong>OSS</strong></th>
<th><blockquote>
<p><strong>Data Model</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>XFSC</p>
<p>Signer</p>
</blockquote></td>
<td><blockquote>
<p>The self-description is wrapped into a verifiable credentials and the proof section of the VC contain the signature. The data model is defined here: <a href="https://www.w3.org/TR/vc-data-model/#proofs-signatures">https://www.w3.org/TR/vc-data-model/#proofs-signatures</a></p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>XFSC</p>
<p>catalogue</p>
</blockquote></td>
<td><blockquote>
<p>XFSC catalogue stores the data in three different ways:</p>
<p>File storage for the JSON-LD serialisation. Definition of the file format can be found <a href="https://json-ld.org/">https://json-ld.org/</a>. The data model itself depends on the schema definition used (defined in Additional Technical Specifications about Capabilities section).</p>
<p>Graph-DB (Neo4J) used as index to allow semantic queries. The data model of the database also depends on the schema.</p>
<p>Metadata stored in a relational database (PostgreSQL). Data Model is described in <a href="https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_metadata_store">https://gaia-x.gitlab.io/data-infrastructure-federation-</a> <a href="https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_metadata_store">services/cat/architecture-document/architecture/catalogue-architecture.html#_metadata_store</a></p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>HashiC orp Vault</p>
</blockquote></td>
<td><blockquote>
<p>Secrets data is stored in secrets engine <a href="https://developer.hashicorp.com/vault/docs/secrets">https://developer.hashicorp.com/vault/docs/secrets</a>. The data model depends on the model used currently a Key-Value (KV) Store Data Model is used.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Keycloak</p>
</blockquote></td>
<td><blockquote>
<p>Keycloak use a "code first" approach to data modelling. There are no data model diagrams available in their documentation, but the data model is described in their code repository: <a href="https://github.com/keycloak/keycloak/tree/main/model">https://github.com/keycloak/keycloak/tree/main/model</a></p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>EJBCA</p>
</blockquote></td>
<td><blockquote>
<p>EJBCA data model diagram is located <a href="https://doc.primekey.com/ejbca/ejbca-introduction/ejbca-architecture/internal-architecture">https://doc.primekey.com/ejbca/ejbca-introduction/ejbca-architecture/internal-architecture</a></p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Crosspl ane</p>
</blockquote></td>
<td><blockquote>
<p>Resource Definition:</p>
<p><a href="https://docs.crossplane.io/latest/concepts/composite-resource-definitions/">https://docs.crossplane.io/latest/concepts/composite-resource-definitions/</a></p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Kuberne tes</p>
</blockquote></td>
<td><blockquote>
<p>Kubernetes objects: <a href="https://kubernetes.io/docs/concepts/overview/working-with-objects/">https://kubernetes.io/docs/concepts/overview/working-with-objects/</a></p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Ansible</p>
</blockquote></td>
<td><blockquote>
<p>Ansible Data Manipulation:</p>
<p><a href="https://docs.ansible.com/ansible/latest/playbook_guide/complex_data_manipulation.html">https://docs.ansible.com/ansible/latest/playbook_guide/complex_data_manipulation.html</a></p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>ArgoCD</p>
</blockquote></td>
<td><blockquote>
<p>RBAC Model</p>
<p><a href="https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/#rbac-model-structure">https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/#rbac-model-structure</a></p>
</blockquote></td>
</tr>
</tbody>
</table>

## Custom Components Data Model

### Conceptual Data Model

#### CDM - Domain 1 - Onboarding & IAA

Conceptual data model of components from domain 1. Please refer to Domain 1 Logical Data Model for a complete description of entities and their fields.

##### CDM - Onboarding

Handles the onboarding of a new participant in the Data Space.

<img src="./media/image78.png" />

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Entity</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Description</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Participant Type</p>
</blockquote></td>
<td><blockquote>
<p>Participant type for the Data Spaces. It can be an application provider, data provider, data consumer, or infrastructure provider.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Credential Request</p>
</blockquote></td>
<td><blockquote>
<p>Represents a credential request created by a user that wants to initiate an Onboarding Process (see Onboarding Request).</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Onboarding Procedure Template</p>
</blockquote></td>
<td><blockquote>
<p>Template of the onboarding request that defines, for each participant type, the data that needs to be uploaded by an Applicant (see <a href="https://confluence.simplprogramme.eu/display/SIMPL/User%2BRoles">Use</a> <a href="https://confluence.simplprogramme.eu/display/SIMPL/User%2BRoles">r Roles</a>) to complete the Onboarding Process.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Document Template</p>
</blockquote></td>
<td><blockquote>
<p>A child of an Onboarding Procedure Template. Defines the document that needs to be uploaded along with an onboarding request.</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Mime Type</p>
</blockquote></td>
<td><blockquote>
<p>The mime type associated with a Document Template.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Onboarding Request</p>
</blockquote></td>
<td><blockquote>
<p>An instance of an Onboarding Procedure Template, created by an applicant. The onboarding request can change status based on the actions taken by the applicant (submission) and the governance authority representatives (e.g. Notary rejects, approves or reviews the onboarding request).</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Onboarding Status</p>
</blockquote></td>
<td><blockquote>
<p>A table containing all the statuses of the onboarding request state machine. It is needed to associate a human-readable name with the status.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Document</p>
</blockquote></td>
<td><blockquote>
<p>An instance of a Document linked to an Onboarding Request, uploaded by an Applicant (see <a href="https://confluence.simplprogramme.eu/display/SIMPL/User%2BRoles">User Roles</a>).</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Comment</p>
</blockquote></td>
<td><blockquote>
<p>A comment that can be added to an Onboarding Request by an Applicant or Governance Authority representative (e.g. Notary).</p>
</blockquote></td>
</tr>
</tbody>
</table>

##### CDM - Users Roles

Microservice that helps to map tier 1 roles with tier 2 security attributes.

<img src="./media/image79.png" style="width:6.97688in;height:0.56833in" />

<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>Entity</strong></p>
</blockquote></td>
<td><blockquote>
<p><strong>Description</strong></p>
</blockquote></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th><blockquote>
<p>Participan t Type</p>
</blockquote></th>
<th><blockquote>
<p>Participant type for the Data Spaces. It can be an application provider, data provider, data consumer, or infrastructure provider. Each participant type can be associated with zero, one, or more identity attributes.</p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Identity Attribute</p>
</blockquote></td>
<td><blockquote>
<p>A tier 2 identity attribute is associated with the participant type. It can be mapped to one or more tier 1 Roles.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Role</p>
</blockquote></td>
<td><blockquote>
<p>The tier 1 role of a user within the Simpl agent. It can be mapped to one or more tier 2 Identity Attributes.</p>
</blockquote></td>
</tr>
</tbody>
</table>

##### CDM - Security Attributes Provider

Microservice that provides Ephemeral Proofs to onboarded Data Space participants. It's the core of Dynamic Attribute Provisioning.  Deployed only by the Data Space Governance Authority.

<img src="./media/image80.png" style="width:4.36512in;height:2.31479in" />

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Entity</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Description</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Participant</p>
</blockquote></td>
<td><blockquote>
<p>An onboarded Data Space participant.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Participant Type</p>
</blockquote></td>
<td><blockquote>
<p>Participant type for the Data Spaces. It can be an application provider, data provider, data consumer, or infrastructure provider.</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Identity Attribute</p>
</blockquote></td>
<td><blockquote>
<p>A tier 2 identity attribute associated with the participant (see Dynamic Attribute Provisioning).</p>
</blockquote></td>
</tr>
</tbody>
</table>

##### CDM - Identity Provider

Microservice that handles the credentials for each Data Space participant. Deployed only by the Data Space Governance Authority.

<img src="./media/image81.png" style="width:4.61145in;height:1.99042in" />

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Entity</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Description</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Participant</p>
</blockquote></td>
<td><blockquote>
<p>An onboarded Data Space participant.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p>Certificate Signing Request</p>
</blockquote></td>
<td><blockquote>
<p>An x509 CSR provided by a participant requesting an onboarding.</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p>Certificate</p>
</blockquote></td>
<td><blockquote>
<p>An x509 Certificate signed by the Governance Authority and later provided to the participant.</p>
</blockquote></td>
</tr>
<tr class="even">
<td></td>
<td></td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td><blockquote>
<p>Tier 1 Public Key</p>
</blockquote></td>
<td><blockquote>
<p>The tier 1 public key used to sign tier 1 JWTs within the participant agent.</p>
</blockquote></td>
</tr>
</tbody>
</table>

##### CDM - Authentication Provider

<img src="./media/image82.png" style="width:1.24781in;height:0.62906in" />

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Entity</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Description</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p>KeyPair</p>
</blockquote></td>
<td><blockquote>
<p>The KeyPair (public and private) linked to participant credential.</p>
</blockquote></td>
</tr>
</tbody>
</table>

#### CDM - Domain 2 - Publish and consume resources

##### CDM - Contract Manager

<img src="./media/image83.png" style="width:6.28125in;height:6.28125in" />

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Entity</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Description</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>Infrastructure Provider</strong></p>
</blockquote></td>
<td><blockquote>
<p>Represents the signed agreement between a provider and a consumer.</p>
</blockquote></td>
</tr>
</tbody>
</table>

**CDM - Infrastructure Provider Storage**

Handles the storage and management of deployment scripts by infrastructure providers for provisioning infrastructure instances and applications.

<img src="./media/image84.png" />

> **Entity Description**

<table>
<thead>
<tr class="header">
<th><blockquote>
<p><strong>Entity</strong></p>
</blockquote></th>
<th><blockquote>
<p><strong>Description</strong></p>
</blockquote></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><blockquote>
<p><strong>Infrastructure Provider</strong></p>
</blockquote></td>
<td><blockquote>
<p>Represents the company that offers infrastructure deployment services.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p><strong>Deployment Script</strong></p>
</blockquote></td>
<td><blockquote>
<p>Represents the deployment script uploaded by the provider to enable provisioning of infrastructure instances and applications.</p>
</blockquote></td>
</tr>
<tr class="odd">
<td><blockquote>
<p><strong>Script Trigger</strong></p>
</blockquote></td>
<td><blockquote>
<p>Represents a provisioning request for a deployment script.</p>
</blockquote></td>
</tr>
<tr class="even">
<td><blockquote>
<p><strong>Script Identify</strong></p>
</blockquote></td>
<td><blockquote>
<p>Represents metadata about deployment scripts, including their hash for integrity checks.</p>
</blockquote></td>
</tr>
</tbody>
</table>

### Logical Data Model

#### LDM - Domain 1 - Onboarding & IAA

##### LDM - Onboarding

> Handles the onboarding of a new participant in the Data Space.
>
> <img src="./media/image85.jpeg" style="width:6.91818in;height:9.55312in" />
>
> <img src="./media/image86.jpeg" style="width:5.94512in;height:8.1in" />

MimeType

> <img src="./media/image4.png" /> **description**: A human-readable
> text that describes the mime type (e.g. "pdf", "zip")
>
> <img src="./media/image16.png" /> **value**: The actual mime type
> value following the RFC6838 (e.g. "application/pdf",
> "application/zip").

OnboardingProcedureTemplate

> The template of an onboarding procedure, specified for each
> participant type. Along with the document template defines the
> information that have to be filled by the applicant.
>
> <img src="./media/image16.png" /> **identifier:** Internal identifier
>
> <img src="./media/image16.png" /> **description:** A brief description
> of the onboarding procedure template (e.g. "The role of this
> participant in the dataspace is ")
>
> <img src="./media/image2.png" /> **participant\_type:** A reference to
> the participant type the onboarding procedure template refers to
>
> <img src="./media/image11.png" /> **document\_templates:** The
> collection of document templates requested
>
> <img src="./media/image2.png" /> **expiration\_timeframe**: An
> expiration timeframe after which the onboarding request is considered
> rejected, expressed in seconds.

DocumentTemplate

> The information related to a document that has to be uploaded.
>
> <img src="./media/image2.png" /> **identifier**: Internal identifier
>
> <img src="./media/image16.png" /> **description**: A brief description
> of the requested document (e.g. "Business License", "Proof of
> Identity")
>
> <img src="./media/image2.png" /> **mandatory**: Specifies if the
> document template has to be provided or is optional. Defaults to true
> (is mandatory)
>
> <img src="./media/image16.png" /> **mime\_type**: The document type,
> needed for enabling checks during the onboarding request submission.
> References the Mime Type entity.
>
OnboardingRequest
>
> Onboarding request represents an instance of an onboarding request
> created by an applicant.
>
> <img src="./media/image16.png" /> **identifier**: Internal identifier.
>
> <img src="./media/image3.png" /> **onboarding\_procedure\_template**:
> The onboarding procedure template that the onboarding request refers
> to. References the Onboarding procedure template
>
> <img src="./media/image11.png" /> **status**: The status of the
> onboarding request. References the Onboarding request status
>
> <img src="./media/image2.png" /> **applicant\_representative**: The
> applicant representative of the onboarding request. It's the username
> stored in Keycloak
>
> <img src="./media/image16.png" /> **documents**: The collection of
> documents reflecting the document templates present in the onboarding
> procedure template. Each document must be validated against the
> document template defined into the onboarding procedure template
>
> <img src="./media/image2.png" /> **comments**: The collection of
> comments related to this Onboarding Request. References the Comment
> entity
>
> <img src="./media/image17.png" /> **expiration\_timeframe:** An
> expiration timeframe after which the onboarding request is considered
> rejected. It's stored in seconds
>
> <img src="./media/image2.png" />
> **last\_participant\_update\_timestamp:** Timestamp of the latest
> modification performed by the participant.
>
Document
>
> Document uploaded by an applicant to complete the onboarding request.
>
> <img src="./media/image2.png" /> **document\_template**: The document
> template in the onboarding procedure this document refers to.
> References the Document template or nothing if the document is
> requested as additional during the onboarding of the applicant
> participant
>
> <img src="./media/image17.png" /> **description**: A brief description
> of the requested document (e.g. "Business License", "Proof of
> Identity")
>
> <img src="./media/image3.png" /> **mime\_type**: The document type,
> needed for enabling checks during the onboarding request submission.
> References the [Mime
> Type](https://confluence.simplprogramme.eu/display/SIMPL/Onboarding%2Bprocedure%2Btemplate)
> entity or nothing if the document is related to a document template
> (its' specified there)
>
> <img src="./media/image11.png" /> **content**: The actual content of
> the document uploaded by the applicant dataspace participant during
> the request creation or editing. If it is null, it means that the
> document is not yet provided by the applicant dataspace participant.
>
Comment
>
> The comments inserted by the people involved in the onboarding
> process.
>
> **author**: The author of the comment. It's the username stored in
> Keycloak
>
> **content**: The comment written by the author.
>
OnboardingRequestStatus
>
> Supporting table containing the status values (NEW, APPROVED, IN
> REVIEW, REJECTED).
>
> **value**: The actual status of an onboarding request
>
CredentialsRequest
>
> Contains the basic participant information that the applicant inserts
> when starting an onboarding procedure.
>
> **id**: The id of the request.
>
> **applicant\_representative**: The email of the applicant
> representative. In charge of the onboarding of the participant
>
> **participant\_type**: The participant type of the applicant
> representative
>
> **organization**: The name of the organisation applying for the Data
> Space.
>
EventLog
>
> Register Business Events related to an onboarding request (Comment
> Inserted, Onboarding Request Status Change).
>
> **id**: The id of the event.
>
> **onboarding\_request\_id**: The id of the related onboarding request
>
> **initiator\_user\_id**: The uuid of the user that caused the event
>
> **initiator\_service**: The id of the component or service that caused
> the event (e.g. background service monitoring stale onboarding
> request)
>
> **event\_type**: Type of event (e.g. COMMENT\_INSERTED,
> STATUS\_CHANGED).
>
> **event\_details**: Additional json metadata that contains details
> about the event (e.g. new state)
>
> **entity\_id**: The id of the entity related to the event (e.g. the id
> of the comment if the event Type is COMMENT\_INSERTED
>
> **creation\_timestamp**: The creation timestamp of the event.

##### LDM - Users Roles

> Microservice that helps to map tier 1 roles with tier 2 security
> attributes.

<img src="./media/image87.png" style="width:4.61458in;height:6.56771in" />

Role

> The Tier 1 Role that can be associated to a real user.
>
> <img src="./media/image16.png" /> **id**: The unique ID of the role
>
> <img src="./media/image2.png" /> **name:** The role name
>
> <img src="./media/image11.png" /> **description**: A human-readable
> text that describes the role.

IdentityAttributeRole

> The mapping between between the tier 1 role and the assignable tier 2
> identity attributes
>
> <img src="./media/image11.png" /> **id**: The unique ID of the
> attribute role association
>
> <img src="./media/image2.png" /> **ida\_code:** The unique identity
> attribute code
>
> <img src="./media/image16.png" /> **role\_id**: The role id mapped to
> the attribute
>
> <img src="./media/image2.png" /> **enabled**: True if the association
> is valid, false if the identity attribute has been disabled by the
> authority for the participant OR if the tier 1 manager decides to
> disable the association.

IdentityAttribute

> A local copy of the identity attributes that are valid for the
> participant.
>
> **id**: The unique ID of the local copy of the identity attribute
>
> **code**: The identity attribute unique code
>
> **name**: The human-readable identity attribute name
>
> **description**: The description of the identity attribute
> **assignable\_to\_roles**: True, if the identity attribute can be
> assigned to role **enabled**: True if the identity attribute is
> enabled for this participant
>
> **assigned\_to\_participant**: True if the identity attribute is
> assigned to this participant.

Credential

> Contains the certificate used by the participant agent to communicate
> with other participants or the governance authority. This table will
> be moved to Authentication Provider in the future.
>
> <img src="./media/image35.png" /> **id**: The id of the credential
>
> <img src="./media/image35.png" /> **content**: The base64 of the x509
> certificate

##### LDM - Security Attributes Provider

> Microservice that provides Ephemeral Proofs to onboarded Dataspace
> Participants. It's the core of the Dynamic Attribute Provisioning
> approach. Deployed only by the Data Space Governance Authority.

<img src="./media/image88.png" style="width:5.05208in;height:4.08333in" />

IdentityAttribute

> The complete list of all the identity attributes that are valid for
> the Data Space participants
>
> <img src="./media/image2.png" /> **id**: The unique ID of the local
> copy of the identity attribute
>
> <img src="./media/image17.png" /> **code**: The identity attribute
> unique code
>
> <img src="./media/image3.png" /> **name**: The human-readable identity
> attribute name
>
> <img src="./media/image11.png" /> **description**: The description of
> the identity attribute
>
> <img src="./media/image2.png" /> **assignable\_to\_roles**: True, if
> the identity attribute can be assigned to role
>
> <img src="./media/image16.png" /> **enabled**: True if the identity
> attribute is enabled for this participant.

ParticipantIdentityAttribute

> Maps a participant with their identity attribute
>
> <img src="./media/image16.png" /> **identity\_attribute\_id**: The id
> of the identity attribute
>
> <img src="./media/image2.png" /> **participant\_id:** The id of the
> participant associated to the entity attribute.

ParticipantTypeIdentityAttribute

> Maps a participant type with their available identity attribute.
>
> <img src="./media/image2.png" /> **identity\_attribute\_id**: The id
> of the identity attribute
>
> <img src="./media/image16.png" /> **participant\_type:** The id of the
> participant type.

##### LDM - Identity Provider

> Microservice that handles the credentials for each dataspace
> participant. Deployed only by the Data Space Governance Authority.

<img src="./media/image89.jpeg" style="width:6.84375in;height:4.30208in" />

Participant

> The complete list of all the identity attributes that are valid for
> the Data Space participants:
>
> <img src="./media/image2.png" /> **id**: The unique ID of the
> participant
>
> <img src="./media/image16.png" /> **participant\_type**: The type of
> the participant
>
> <img src="./media/image2.png" /> **organization**: The organisation
> name of the participant
>
> <img src="./media/image17.png" /> **certificate\_id**: The SHA384 code
> of the participant public key
>
> <img src="./media/image3.png" /> **expiry\_date**: The participant
> certificate expiry date.

Certificate

> Contains the certificate.
>
> <img src="./media/image54.png" /> **id**: The id of the participant
>
> <img src="./media/image54.png" /> **content**: The content of the
> certificate released to the participant.

CSR

> Contains the Certificate Signing Request sent by the participant
> during the onboarding phase.
>
> <img src="./media/image11.png" /> **id**: The id of the participant
>
> <img src="./media/image2.png" /> **content**: The content of the CSR
> created by the participant representative.

TierOnePublicKey

> Contains the tier 1 public key (Keycloak public key) used by the
> participant Keycloak to sign user tier1 JWTs.
>
> <img src="./media/image2.png" /> **id**: The id of the participant
>
> <img src="./media/image16.png" /> **content**: The participant public
> key.

##### LDM - Authentication Provider

> Microservice that manages the credentials and the tier2 authentication
> of a participant

<img src="./media/image90.png" style="width:2.51625in;height:1.485in" />

KeyPair

> The keypair created or uploaded by an applicant representative to
> initiate the credential creation after the approval of an onboarding
> request.
>
> <img src="./media/image2.png" /> **id**: The unique ID of the
> participant
>
> <img src="./media/image16.png" /> **private\_key**: The participant
> private key
>
> <img src="./media/image2.png" /> **public\_key**: The participant
> public key
>
> <img src="./media/image16.png" /> **creation\_timestamp**: The
> creation timestamp of the keypair.

Certificate

> To Be Defined

#### LDM - Domain 2 - Publish and consume resources

##### LDM - Contract Manager

Contract manager handles the integration between the connector and VC Issuer component, Signer component, and Wallet component. For MVP the Contract Manager will store contract agreement related data in a single table for two main purposes:

1.  Establish the data persistence for billing purposes (future feature)

2.  Demonstrate contract negotiation status (MVP Demo)

<img src="./media/image91.png" style="width:2.77054in;height:3.61667in" />

contract\_agreements

> <img src="./media/image11.png" /> **contract\_agreement\_id:** UUID of
> contract agreement issued by the Connector
>
> <img src="./media/image16.png" /> **contract\_definition\_id** ID of
> the contact definition
>
> <img src="./media/image2.png" /> **consumer\_signature\_date:** Date
> and time of the consumer signature event
>
> <img src="./media/image11.png" /> **provider\_signature\_date:** Date
> and time of the provider signature event
>
> <img src="./media/image2.png" /> **status:** Status of contract
> negotiations
>
> <img src="./media/image16.png" /> **contract\_negotiation\_id:** ID of
> the contract negotiation
>
> <img src="./media/image2.png" /> **asset\_id:** ID of the asset
>
> <img src="./media/image16.png" /> **provider\_id:** ID of the provider
>
> <img src="./media/image3.png" /> **consumer\_id:** ID of the consumer
>
> <img src="./media/image11.png" /> **contract\_offer\_id:** ID of the
> contract offer

**LDM - Infrastructure Provider Storage**

Handles the logical representation of the infrastructure provider's deployment scripts and their relationships, ensuring efficient storage, retrieval, and management.

<img src="./media/image92.png" />

Entity Descriptions and Attributes Infrastructure Provider

> **Description**: Represents the companies offering infrastructure
> deployment services.

<img src="./media/image16.png" /> Attributes:

> <img src="./media/image28.png" /> id: Unique identifier for the
> provider. <img src="./media/image36.png" /> name: The company name.

Deployment Script

> <img src="./media/image16.png" /> **Description**: Stores details
> about deployment scripts used for infrastructure provisioning.

<img src="./media/image3.png" /> Attributes:

> <img src="./media/image36.png" /> **id**: Unique identifier for the
> script.
>
> <img src="./media/image23.png" /> **title**: Title of the script.
>
> <img src="./media/image28.png" /> **description**: A short description
> of the script.
>
> <img src="./media/image23.png" /> **valid**: Indicates if the script
> is valid.
>
> <img src="./media/image40.png" /> **creation\_date**: Date when the
> script was uploaded.
>
> <img src="./media/image23.png" /> **update\_date**: Last modification
> date.
>
> <img src="./media/image28.png" /> **cloud\_provider\_id**: Links to
> the Infrastructure Provider table.
>
> <img src="./media/image23.png" /> **gitea\_sha**: Hash of the script
> in the repository.
>
> <img src="./media/image28.png" /> **location**: Location in the
> repository.
>
> <img src="./media/image53.png" /> **script\_identify\_id**: Links to
> the Script Identify table.

Script Trigger

> <img src="./media/image2.png" /> **Description**: Represents
> provisioning requests for deployment scripts.

<img src="./media/image16.png" /> Attributes:

> <img src="./media/image53.png" /> **id**: Unique identifier for the
> provisioning request.
>
> <img src="./media/image36.png" /> **status**: Status of the
> provisioning process (e.g., Received, Sent, Running).
>
> <img src="./media/image23.png" /> **resource\_status**: Status of the
> provisioned resource (e.g., Provisioning, Activated).
>
> <img src="./media/image36.png" /> **decommissioned\_date\_time**:
> Decommissioning timestamp.
>
> <img src="./media/image23.png" /> **key\_user**: Credential retrieval
> key part 1.
>
> <img src="./media/image34.png" /> **key\_vault**: Credential retrieval
> key part 2.
>
> <img src="./media/image23.png" /> **requester\_email**: Email address
> of the requester.
>
> <img src="./media/image28.png" /> **requester\_unique\_id**: Unique
> identifier for the resource request.
>
> <img src="./media/image23.png" /> **script\_id** : Links to the
> Deployment Script table.

Script Identify

> <img src="./media/image2.png" /> **Description**: Stores metadata for
> deployment scripts, such as hashes for integrity verification.

<img src="./media/image16.png" /> Attributes:

> <img src="./media/image23.png" /> **id**: Unique identifier for the
> metadata entry.
>
> <img src="./media/image36.png" /> **deployment\_script\_id**: Links to
> the Deployment Script table.
>
> <img src="./media/image53.png" /> **hash**: Hash of the deployment
> script.

### Physical Data Model

> Attributes labelled with "NN" are Not Null.

#### PDM - Domain 1 - Onboarding & IAA

> Contains the export of the physical data model of IAA Microservice.
> Please refer to the [LDM - Domain 1 - Onboarding &
> IAA](https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=28148031)
> for a description of entities and fields.

##### PDM - Onboarding

> Postgres physical data model of the Onboarding service. It handles the
> onboarding of a new participant in the Data Space.
>
> <img src="./media/image93.jpeg" style="width:4.11818in;height:2.62104in" />

##### PDM - Users Roles

> Postgres physical data model of the User Roles Microservice. It helps
> to map tier 1 roles with tier 2 security attributes.

<img src="./media/image94.png" style="width:6.99667in;height:2.3375in" />

##### PDM - Security Attributes Provider

> Postgres physical data model for the Security Attributes Microservice.
> It provides Ephemeral Proofs to onboarded Dataspace Participants. It's
> the core of the Dynamic Attribute Provisioning approach. Deployed only
> by the Data Space Governance Authority.

<img src="./media/image95.jpeg" style="width:7.04624in;height:2.39167in" />

##### PDM - Identity Provider

> Postgres physical data model for the Identity Provider Microservice.
> It handles the credentials for each dataspace participant. Deployed
> only by the Data Space Governance Authority.

<img src="./media/image96.jpeg" style="width:5.54541in;height:2.585in" />

##### PDM - Authentication Provider

> Postgres physical data model for the authentication provider
> microservice. It contains the keypair and the credentials (will be
> moved from UsersRoles) that the participant uses to communicate with
> other participants.

<img src="./media/image97.png" style="width:3.99551in;height:2.59583in" />

#### PDM - Domain 2 - Publish and consume resources

##### PDM - Contract Manager

> <img src="./media/image98.png" style="width:3.59375in;height:3.65625in" />
>
> **PDM - Infrastructure Provider Storage**

<img src="./media/image99.jpeg" style="width:6.94407in;height:2.56062in" />

# Simpl-Open Technology Architecture

Simpl-Open Technology Architecture develops the target technology architecture that enables the application architecture to be delivered through technology components and technology services. Each application component is mapped to a technology implementing the capabilities.

It identifies technology components through the following views:

<table>
<thead>
<tr class="header">
<th>
<p><strong>View</strong></p>
</th>
<th>
<p><strong>Description</strong></p>
</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p>Technology Components Static View</p>
</td>
<td>
<p>Provide, per business domain, an enriched view of the Application Components Static View by adding technology components that support the implementation of the application components.</p>
</td>
</tr>
<tr class="even">
<td>
<p>Technology Components Dynamic View</p>
</td>
<td>
<p>Provide a dynamic view (sequence diagrams) per business process (or sub-process) on how technology components are used to satisfy different workflows.</p>
</td>
</tr>
</tbody>
</table>

<table>
<tbody>
<tr class="odd">
<td>
<p>Technology Deployment View</p>
</td>
<td>
<p>Provides an aggregated view of how the different technology components (cross BPs and domains) are deployed for all Simpl- Open agent types (Governance Authority, Data Provider, Infrastructure Provider, Application Provider, Consumer).</p>
</td>
</tr>
</tbody>
</table>

Next to these architecture views, the following are provided:

- A table of OSS Technology - with reasons for selecting them and links to existing documentation such as data models and installation guides;
- Detailed technical specification that are particularly relevant for contributing to Simpl-Open and/or implementing it in a data space.

## Technology Components Views

Technology components views are presented per functional domain in following sub-sections. For each functional domain, are presented:

1.  a static view of the entire domain which enriches the application components view with the technologies that are implementing the components;
1.  a set of dynamic views (sequence diagrams) that present how a subset of the technology components are used to satisfy different (parts of) business processes.

### TCV - Domain 1 - Onboarding & IAA

This perspective illustrates the correlation between the architectural elements and the technologies, components, and interfaces intended for use in implementing the application components.

<img src="./media/image100.jpeg" />

<img src="./media/image101.jpeg" />

Onboarding
- The **Onboarding Manager** component is implemented as a Java backend application.
- The **Onboarding UI** component is implemented as an Angular frontend application.
- The **Onboarding Database**> component is implemented in PostgreSQL.

Identity Provider
- The **Credential Management** service is implemented as a Java backend application.
- The **Credential Verification** service is implemented as a Java backend application.
- The **Identity Provider UI** component is implemented as an Angular frontend application.
- The **Credential Factory** component is implemented with Enterprise JavaBeans Certificate Authority (EJBCA). 
- The **Identity Database** is implemented in PostgreSQL.

Security Attributes Provider
- The **Attributes Management** component is implemented as a Java backend application.
- The **Security Attributes Provider UI** component is implemented as an Angular frontend application.
- The **Attributes Database** is implemented in PostgreSQL.

User & Roles
- The **User & Roles Management** component is implemented as a Java backend application.
- The **User & Roles UI** component is implemented as an Angular frontend application.
- The **User & Roles Database** is implemented in PostgreSQL.

Tier 1 Authentication Provider
- The **Users Management** component, providing the Agent Users Management and Local IDP Federation services, is implemented with Keycloak.
- The **Tier 1 Authentication Provider UI** component is implemented as an Angular frontend application.
- The **User Database** is implemented in PostgreSQL.

Tier 2 Authentication Provider
- The **Credential Management** component is implemented as a Java backend application.
- The **Tier 2 Authentication Provider UI** component is implemented as an Angular frontend application.

Credentials Database/Vault
- The **Credentials Database/Vault** is implemented with Postgres. Will be replaced Hashicorp Vault in the future.

Authorisation
- The **Authorisation Tier 1 RBAC** component is implemented with Spring Cloud Gateway.
- The **Authorisation Tier 2 ABAC** component is implemented with Spring Cloud Gateway.
- The **Authorisation UI** component is implemented as an Angular frontend application.

##### TCV Dynamic - BP 03A - Onboarding of a participant - Tier II

This perspective illustrates the interactions and the flows between all the technological components.
<img src="./media/image102.png" />

##### TCV Dynamic - BP 03B - Onboarding Tier 1 - Organisation Local IDP(Directory) Connection/Mapping

This perspective illustrates the interactions and the flows between all the technological components.
<img src="./media/image103.png" />

#### TCV - Domain 2 - Publish and consume resources

This perspective illustrates the correlation between the architectural elements and the technologies, components, and interfaces intended for use in implementing the application components.

<img src="./media/image104.jpeg" />

Triggering Module
- The **Script Storage Management Module** component is implemented as a Java backend application.
- The **Script Execution Module** component is implemented as a Java backend application.
- The **Access Management Module** component is implemented as a Java backend application.
- The **Triggering Module UI** component is implemented as an Angular frontend application.
- The **API** interface is implemented as a Kafka consumer Json/Kafka.

Message Broker
- The **Message Broker** component is implemented as a Kafka.

Infrastructure Provisioner
- The **Infrastructure Provisioner** component is implemented in ArgoCD.
- The **Infrastructure Provisioner** component is implemented in Crossplane.
- The **API** interface is implemented as a Kafka consumer Json/Kafka.

Infrastructure Provider Storage
- The **Database** is implemented in PostgreSQL.
- The **Repository** is implemented in Git-based.

Contract Manager Backend
- The **Contract Manager Backend** component is implemented as a Java backend application.
- The **API** interface is implemented as a Kafka consumer Json/Kafka.

Contract Manager Orchestrator
- The **Contract Manager Orchestrator** component is implemented as a Java backend application.
- The **API** interface is implemented as a Kafka consumer Json/Kafka.

Connector
- The **Connector** component is implemented as an Eclipse Dataspace Connector.
- The **Control plane** component is implemented as a Java backend application.
- The **Data plane** component is implemented as a Java backend application.
- The **Infrastructure orchestrator** is implemented as a Java backend application.
- The **Policy engine** component is implemented as a Java backend application.

Catalogue Client Application
- The **Catalogue Client Application** component is implemented as a Java backend application.
- The **Catalogue Client Application UI** component is implemented as an Angular frontend application.

Catalogue Schema Backend
- The **Catalogue Schema Backend** component is implemented as a Java backend application.

Contract Negotiation Adapter
- The **Contract Negotiation Adapter** component is implemented as a Java backend application.

SD Tooling
- The **SD Manager** component is implemented as a Java backend application.
- The **Validation BE** component is implemented as a Java backend application.
- The **SD Creation Tool** component is implemented with XFSC Organisation Credential Manager.
- The **SD Tooling UI** component is implemented as an Angular frontend application.

Signer Service
- The **Signer service** component is implemented with XFSC Organisation Credential Manager.

Wallet
- The **Wallet** component is implemented with XFSC Organisation Credential Manager.

Policy Template Datastore
- The **Policy template datastore** component is implemented with XFSC Organisation Credential Manager.

Query Mapper Adapter
- The **Query mapper adapter** component is implemented with Spring Cloud Gateway.

Schema Registry
- The **Schema registry** component is implemented as a File System.

Policy Template Datastore
- The **Policy Template Datastore** component is implemented as a File System.

Contract Template Datastore
- The **Contract Template Datastore** component is implemented as a File System.

Vocabulary Management
- The **Vocabulary management** component is implemented as a File System.
- The **Vocabulary management UI** component is implemented as an Angular frontend application.

Catalogue
- The **Search Engine** component is implemented with XFSC .
- The **Catalogue Database** component is implemented in PostgreSQL with Neo4J.
- The **Vocabulary Datastore** component is implemented as a File system.
- The **Management Service** is implemented with XFSC.
- The **Sematic Validation** service is implemented with RDFLib pySHACL.
- The **Quality rule validation** service is implemented with RDFLib pySHACL.
- The **Syntax Validation** service is implemented with RDFLib pySHACL.

##### TCV Dynamic - BP 05A - Add or Update Resource (Publish) on Catalogue

This perspective illustrates the interactions and the flows between all the technological components.

<img src="./media/image105.png" />

##### TCV Dynamic - BP 06 - Search on Catalogue (Infrastructure, Data, Application)

This perspective illustrates the interactions and the flows between all the technologies.

<img src="./media/image106.jpeg" />

The search stack is split into a consumer/provider part and a centralised one.

The first one includes a client that offers a UI to the end user. The frontend application, for the advanced search, checks the parameters of the search with a local instance of the schema cache system previously synced with the instance present on the Governance Authority side. This allows us to perform a check on the parameters inserted in the Advanced search UI and send to the Query Mapper Adapter queries that are consistent with the schemas of the resources present in the Data Space. Furthermore, on both sides is present an instance of the Spring Cloud API Gateway which takes care of securing the connection towards the other agent.

In the Governance Authority instance, apart from the already mentioned components, there is the Query Mapper & Filter Adapter which is in charge of translating the incoming query to the required query language and applying the filtering based on access policies. Then this last component redirects the resulting query to the API of the catalogue. The XFSC catalogue includes an internal search engine that will be used to perform the query on the Self- description present underneath Neo4J DB. The catalogue has behind also a Postgres DB for managing metadata and ensuring efficient file identification and data consistency.

##### TCV Dynamic - BP 07A - Establish a usage contract agreement

This perspective illustrates the interactions and the flows between all the technological components.

<img src="./media/image107.jpeg" />

##### TCV Dynamic - BP 08 - Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider

This perspective illustrates the interactions and the flows between all the technological components.

<img src="./media/image108.png" />

##### TCV Dynamic - BP 09A - Data Resource Consumption - Consumer consumes a data resource from the provider

This perspective illustrates the interactions and the flows between all the technologies.

<img src="./media/image109.png" />

The data consumption BP9A is mainly addressed by the EDC connector Java backend.

The EDC connector is in charge of various steps of the Dataspace protocol. In particular, the core of the backend is the control plane that is in charge of the contract negotiation and the selection of the correct data plane depending on the type of resource requested while the actual data transfer is performed by the selected EDC connecter Java extension which will connect to the real data source.

In the consumption process policies should be checked and this action is performed by the Policy Module present in the EDC connector Java backend.

##### TCV Dynamic - BP 09B - Data Resource Consumption - Consumer receives data processing service over a dataset via an Application

This perspective illustrates the interactions and the flows between all the technologies.

<img src="./media/image110.png" />

The data consumption BP which encompasses also the infrastructure provider is addressed by the infrastructure-related components (see BP8 for the details about this part).

The request from the user is directed to the Data provider EDC connector Java backend which forwards the request to the custom EDC extension connector that is capable of interacting with infrastructure Provider APIs.

#### TCV - Domain 3 - Management/Operation of Data Space

This section describes the architecture for Monitoring and Logging, within a single node (Simpl-Open agent) and does not (yet) consider inter-nodes setup.

This perspective illustrates the correlation between the architectural elements and the technologies, components, and interfaces intended for use in implementing the application components.

<img src="./media/image111.jpeg" />

The monitoring service is based primarily on the Elastic stack.

Filebeat and Metricbeat are used to collect respectively technical logs and infrastructure metrics.

As Simpl-Open application services are deployed as containers in Kubernetes, both technical logs and infrastructure metrics are collected via the kube-api.

Technical logs are then forwarded to Logstash for processing and potential transformation. Business logs are directly sent by the application services to Logstash.

Metricbeat, Heartbeat and Logstash forward respectively infrastructure metrics and logs (technical and business) to Elasticsearch which acts as a central logs repository.

Kibana is used as a user interface to provide reporting, log visualisation, monitoring space and alerting capabilities. Kibana also queries the health endpoints of the services, exposed as REST/JSON APIs, to display their health in a dashboard.

A custom reporting application exposes a REST/JSON API to query logs for other purposes such as monitoring federation (i.e. forwarding some logs to the Governance Authority) or billing.

## Technology Deployment View

<img src="./media/image14.png" />

The following Technology Deployment View describes how the different technology components are deployed for all Simpl-Open agent types (Governance Authority, Data Provider, Infrastructure Provider, Application Provider, Consumer):

<img src="./media/image112.jpeg" />

Simpl-Open is designed to be a container-native application and is provided with all the required deployment artefacts to be deployed on a pre-existing **Kub ernetes Cluster**.

Each agent is deployed inside its own **Kubernetes Namespace**.

Three types of workloads are used:

1.  **Deployment** - used for managing a stateless application workload, where any Pod in the Deployment is interchangeable and can be replaced if needed.
1.  **StatefulSet** - used to run one or more related Pods that do track state somehow (for example, if the workload records data persistently). StatefulSet can match Pods with PersistentVolumes.
1.  **DaemonSet** - used for Pods that provide facilities that are local to nodes. Every time a node is added to the cluster, and it matches the specification in a DaemonSet, the control plane schedules a Pod for that DaemonSet onto the new node. Each pod in a DaemonSet performs a job similar to a system daemon on a classic Unix / POSIX server.

**Kubernetes Services** are used to expose certain components, running as one or more pods, behind a single outward-facing endpoint, even when the workload is split across multiple nodes.

## Technology Open-Source Products

The present section is divided into 2 parts:
- Roadmap of 3 Years with draft consideration about Open-Source Software product selection;
Open-Source Product Decision, as architecture is further analysed, and components / interface are confirmed.
- The Roadmap OSS selection is assumed to be valid until the respective capabilities are confirmed or amended by the Decisions that will happen in Agile fashion quarter by quarter.

#### Simpl-Open Technology Roadmap

The following illustration presents the Draft 3 Years Roadmap of the Open-Source Software product selection to implement the functional capabilities required by Simpl-Open.

Also below is presented the table with the rationale for selection, available today.

As a general process, quarter by quarter, release by release, the Architecture team will further analyse capability by capability and confirm or amend selection based on detailed requirement and detailed architecture, including interaction with other technologies/components.

<img src="./media/image113.jpeg" />

The draft table below provide a first rationale of selection identified as preliminary stages.

| Tools                        | Description                                                                                           | Rationale                                                                                                                             |
|------------------------------|-------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------|
| Eviden Open-Source     | Partitum: Proven solution for data space clearing house, running at Athumi (Belgium – Flanders).      | No integrated toolset matching client requirements. Removes financial burden, manages contracts, transactions, and billing.             |
| DAPS                         | Issues dynamic identity attributes based on scoped request.                                            | Matches Annex III of “Architecture Vision Document” for dynamic identity attributes and ephemeral proof.                                |
| EJBCA                        | Public key infrastructure certificate authority software.                                              | Needed for x.509 certificates in authentication mechanisms.                                                                             |
| Keycloak                     | Identity and Access Management software.                                                              | Manages authentication/authorization, federates with identity providers, supports 2FA, digital wallets, etc.                           |
| ELK Stack                    | Elastic Stack for logging and analytics.                                                              | Market standard and tender specification.                                                                                              |
| Prometheus                   | Monitoring and alerting toolkit.                                                                      | Market standard and tender specification.                                                                                              |
| Grafana                      | Analytics and interactive visualization web application.                                               | Market standard and tender specification.                                                                                              |
| mTLS                         | Mutual TLS for encrypted communications.                                                              | Recognized protocol by many open-source products.                                                                                      |
| Crossplane                   | Cloud-agnostic infrastructure provisioning and management.                                             | Abstracts cloud APIs, enables IaC, manages multi-cloud, reduces vendor lock-in.                                                        |
| Terraform                    | Infrastructure as code automation tool.                                                               | Declarative IaC, automation, broad cloud support, efficient orchestration.                                                             |
| Ansible                      | Application deployment and configuration management.                                                  | Agentless, idempotent playbooks, robust modules, YAML syntax.                                                                          |
| Kubernetes                   | Container orchestration platform.                                                                     | Auto-scaling, rolling updates, service discovery, top choice for containers.                                                           |
| UFW                          | Uncomplicated Firewall for Linux.                                                                     | Simple firewall rule management, user-friendly, secures systems.                                                                       |
| WireGuard                    | Secure, efficient VPN solution.                                                                       | State-of-the-art cryptography, lightweight, robust VPN security.                                                                       |
| nftables                     | Packet filtering framework for network control.                                                       | Advanced filtering, routing, efficient management.                                                                                     |
| ModSecurity                  | Web application firewall (WAF).                                                                       | Robust WAF, real-time threat detection, safeguards web apps.                                                                           |
| Ceph                         | Distributed storage system.                                                                           | Scalable, reliable, cost-effective, fault-tolerant storage.                                                                            |
| OKD (OpenShift)              | Open-source container orchestration and management.                                                   | Developer-friendly, integrated CI/CD, enhances DevOps workflows.                                                                      |
| OpenStack                    | Open-source cloud computing platform.                                                                 | Customizable private clouds, modular, reduces costs, avoids vendor lock-in.                                                            |
| Kubeless                     | Serverless framework for Kubernetes.                                                                  | Simplifies event-driven, microservices architectures, rapid scaling.                                                                   |
| OpenHPC                      | High-performance computing stack for clusters.                                                        | Simplifies HPC integration, optimized for scientific workloads.                                                                        |
| OpenWhisk                    | Open-source serverless platform.                                                                      | Event-driven, language-agnostic, fast development/deployment.                                                                         |
| eDelivery                    | Electronic data/document exchange for public administrations.                                         | Part of Digital Building Blocks from European Commission.                                                                              |
| eSignature                   | Electronic signature services.                                                                        | Part of Digital Building Blocks from European Commission.                                                                              |
| eInvoicing                   | Electronic invoicing for public procurement.                                                          | Part of Digital Building Blocks from European Commission.                                                                              |
| eID                          | Electronic identification services.                                                                   | Part of Digital Building Blocks from European Commission; enables secure, legal e-transactions.                                        |
| Eclipse EDC                  | EDC connector for ecosystem access.                                                                   | Open source, extensible, supports many cloud environments, avoids IPR issues.                                                          |
| XFSC Federated Catalogue     | Gaia-X resource and participant catalogue.                                                            | Reference implementation for Gaia-X Trustmodel.                                                                                        |
| piveau                       | Data management ecosystem for public sector.                                                          | Supports full data processing chain, extensible, cloud-ready.                                                                          |
| XFSC OCM                     | Organisation Credential Manager for Gaia-X.                                                           | Reference implementation for Gaia-X Trustmodel.                                                                                        |
| XFSC PCM                     | Personal Credential Manager for Gaia-X.                                                               | Reference implementation for Gaia-X Trustmodel.                                                                                        |
| Apache Spark                 | Multi-language engine for data engineering, science, and ML.                                          | Highly adopted, integrates with major frameworks.                                                                                      |
| Great Expectations           | A powerful platform to uphold data quality, offering broad flexibility and control for data quality tests. Provides auto-updating documentation for collaborative reporting. | Enables precise, readable data quality assertions accessible to technical and nontechnical teams alike.                                |
| Marquez, OpenLineage         | Open platform for collection and analysis of data lineage, tracking metadata about datasets, jobs, and runs. Contains open standards, metadata repository, and integrations with pipeline tools. | Helps identify root causes of issues and understand impact of changes.                                                                  |
| MLflow                       | Open-source platform managing ML lifecycle including experimentation, reproducibility, deployment, and model registry. Supports Large Language Models (LLM). | Facilitates end-to-end ML model management and deployment.                                                                              |
| Apache Jupyter               | JupyterLab: web-based interactive development environment for notebooks, code, and data. Modular, extensible, widely adopted in data science. | Enables flexible workflows in data science, scientific computing, and machine learning.                                                |
| Superset                     | Apache Superset: modern, open-source data exploration and visualization platform. Fast, intuitive, supports many databases, and offers rich charting options. | Suitable for users of all skill levels to explore and visualize data effectively.                                                      |
| UVdesk                       | Open-source ITSM tool selected as best match for tender requirements.                                  | Provides IT service management capabilities aligned with requirements.                                                                 |
| TheHive                      | Incident response and security platform used by cert.eu and other government institutions.             | Trusted platform for security incident management.                                                                                      |
| MISP                         | Threat intelligence platform used by cert.eu and other government institutions.                        | Supports sharing and analysis of threat intelligence.                                                                                   |
| Spring Cloud Gateway         | API gateway managing routing of API requests, security, and access/usage policies. Easily extendible and configurable. | Facilitates middleware API request management with security and policy controls.                                                       |
| Spring Cloud Circuit Breaker | Library implementing Circuit Breaker and other high-availability patterns (Retry, Bulkhead). Enhances system reliability by mitigating errors and high response times. | Useful for communication inside and outside SMP Agent perimeter.                                                                       |
| Webpack Module Federation    | Technology enabling creation of micro-frontends with dynamic loading of autonomous front-end modules mapped to microservices. | Accelerates distributed and scalable frontend development.                                                                             |
| Aruba Consent Management     | Consent management service binding consents to legal text versions, allowing revocation and audit of consent changes. | Ensures compliance and transparency in data provider-consumer consent management.                                                      |
| Spring Cloud Config          | Centralized configuration management service.                                                         | Simplifies management of application configurations across environments.                                                               |
| Swagger                      | De facto standard for REST API documentation.                                                         | Facilitates clear, standardized API documentation.                                                                                      |
| Data Mashup Editor           | Graphical tool simplifying harmonization of diverse data sources, handling real-time and batch streams, cloud-ready with intuitive UI. | Chosen for data processing and sharing building blocks due to flexibility and cloud suitability.                                        |
| Rule Manager                 | Tool for managing trigger rules and automated responses with user-friendly wizard, integrates with Data Mashup Editor, cloud-ready. | Adds monitoring and automation layers in data processing workflows.                                                                    |
| Airflow                      | Open-source platform for developing, scheduling, and monitoring batch-oriented workflows. Flexible, plugin-supportive, integrates with cloud and microservices environments. | Selected for data orchestration due to flexibility and distributed execution support.                                                  |

#### Simpl-Open Technology Choices

The table below presents the list of Open-Source Software used by Simpl-Open (MVP). Initiative and Recognised Business Open-Source


| Category                    | Subcategory/Function                | Tool/Service        | Description / Features                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | License / Community / Docs / Extensibility / Adoption                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | Rationale / Notable Advantages                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|-----------------------------|-------------------------------------|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Discovery                   | Catalogue at Governance Authority   | XFSC                | Federated Catalogue for Discovery and lookup of Self Descriptions (SD) for service offerings (Data, App, Infrastructure). Only FOSS federated catalogue supporting SD validation, search, and semantic validation. Uses NoSQL for knowledge search (M2M use cases).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | License: Apache 2.0<br>Community: XFSC<br>Docs: Web, PDF<br>Extensible: Yes<br>Adoption: Gaia-x Lighthouse                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | Only implementation supporting SD validation and semantic search. NoSQL backend enables complex knowledge graph/M2M search. CKAN not suitable for ontology/ML search.                                                                                                                          |
| Discovery                   | Credential Manager at Provider      | XFSC OCM            | Credential manager for storing, signing, revoking, verifying, and retrieving Self Descriptions as microservices. Supports OIDC4VP and OIDC4VC protocols.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | License: Apache 2.0<br>Community: XFSC<br>Docs: Web<br>Extensible: Yes<br>Adoption: Part of XFSC, easily replaceable by wallet with same protocols                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 | Best fit for SD needs, protocol-compliant, microservices-based, easily replaceable.                                                                                                                                                                     |
| Access control & trust      | Authentication Provider             | Keycloak            | Open-source Identity and Access Management. Provides user federation, strong authentication, user management, fine-grained authorization, REST API, and more.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | License: Apache 2.0<br>Community: Huge (21K+ stars)<br>Docs: Extensive<br>Extensible: Yes (native & REST API)<br>Adoption: Global, de facto standard                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      | On-premise, highly extensible, wide feature set, global adoption, Java-native.                                                                                                                                                                          |
| Provisioning                | VM/Container/Storage provisioning   | Crossplane          | Kubernetes add-on for declarative infrastructure automation using Kubernetes-style configs. Provisions/manages resources across AWS, GCP, Azure, etc. via CRDs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | License: Apache 2.0<br>Community: Large (9.6K+ stars)<br>Docs: Extensive<br>Extensible: Highly (CRDs)<br>Adoption: Growing among orgs seeking Kubernetes-native automation                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | Multi-cloud, Kubernetes-native, declarative, favored over Terraform for license and integration.                                                                                                                |
| Provisioning                | VM/Container/Storage provisioning   | ArgoCD              | Declarative GitOps continuous delivery for Kubernetes. Uses Git as source of truth for app configs, automates deployment/management, supports rollouts/rollbacks.                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | License: Apache 2.0<br>Community: Large, active<br>Docs: Extensive<br>Extensible: Highly (plugins)<br>Adoption: Widely used, including Fortune 500                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               | Simplifies/automates K8s deployment, ensures consistency, supports CD pipelines.                                                                                                                                   |
| Provisioning                | Post Configuration / App Deployment | Cloud-init          | Automates initialization/configuration of cloud instances. Runs post-provisioning tasks (app deployment, net/storage/security setup). Modular, customizable.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | License: Apache 2.0<br>Community: Moderate<br>Docs: Extensive<br>Extensible: Highly (custom scripts/plugins)<br>Adoption: Widely used in cloud/DevOps                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            | Automates cloud instance setup, reduces errors, improves reliability, flexible.                                                                                                                                   |
| Provisioning                | Storage (Repository)                | Gitea               | Lightweight, open-source, extensible code repository management. Web interface, collaboration, version control, issue tracking.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | License: MIT<br>Community: Large, active<br>Docs: Extensive<br>Extensible: Highly (plugins)<br>Adoption: Widely used in open-source/dev communities                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | Easy to use, scalable, customizable, ideal for code repo management.                                                                                                                                              |
| Data Exchange               | Data Exchange Service               | EDC                 | Implements data exchange/negotiation protocol (Data Space protocol). Only IDS connector with dataspace protocol implemented. Customizable, well-documented, active communities (Tractus-X, EDC).                                                                                                                                                                                                                                                                                                                                                                                                                                               | License: Apache 2.0<br>Community: Tractus-X, EDC<br>Docs: Tractus-X, EDC<br>Extensible: Well-structured interfaces<br>Adoption: Catena-X, Eona-X, others                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | Only IDS connector with dataspace protocol; good docs, customizable, active communities.                                                                                                                        |
| Monitoring, Logging, Audit  | Monitoring and Logging              | ELK (Elastic, Logstash, Kibana) | Industry standard for log management/analysis. Scalable, real-time search/analytics, data ingestion, visualization, reporting. Security: TLS, RBAC, audit logging.                                                                                                                                                                                                                                                                                                                                                                                                                                       | License: ELv2 / SSPL<br>Community: Largest in industry<br>Docs: Yes<br>Extensible: Yes<br>Adoption: Most adopted open-source stack globally                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Scalable, powerful, secure, open-source, huge community, continuous improvements.                                                                                                                                |
| Access control & trust      | Commons (Secrets Management)        | HashiCorp Vault     | Secrets management/encryption platform. Securely stores, manages, encrypts sensitive data (passwords, keys, certs). Secure access, auditing, revocation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       | License: BSL<br>Community: High, active<br>Docs: Extensive<br>Extensible: Plugins, cloud integrations<br>Adoption: Widely adopted, especially in compliance/security sectors                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        | High security, auditing, revocation, plugin support, widely adopted.                                                                                                                                              |
| Access control & trust      | Commons (Object Store)              | MinIO               | High-performance, S3-compatible object storage. Software-defined, runs on any cloud/on-prem. Built for large-scale AI/ML, data lake, and database workloads.                                                                                                                                                                                                                                                                                                                                                                                                                                            | License: AGPLv3<br>Community: High, active<br>Docs: Comprehensive<br>Extensible: Integrations with clouds, K8s, analytics<br>Adoption: Growing, especially in data-driven industries                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Open-source, scalable, performant, erasure coding, encryption, suitable for modern workloads.                                                                                                                    |
| Access control & trust      | Commons (Database)                  | PostgreSQL          | Advanced open-source relational database. Used by Keycloak, EJBCA, Spring Cloud Gateway, Java backends. Highly extensible, global adoption.                                                                                                                                                                                                                                                                                                                                                                                                                                                               | License: PostgreSQL<br>Community: Very high<br>Docs: Extensive<br>Extensible: Yes<br>Adoption: Global                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Highly extensible, mature, widely adopted, robust.                                                                                                                        |
| Access control & trust      | Common Identity Provider            | EJBCA               | Mature, platform-independent PKI/certificate authority. Scalable, robust, REST API, Java-based.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | License: LGPL-2.1<br>Community: Huge<br>Docs: Wide, helpful<br>Extensible: REST API<br>Adoption: Most mature, feature-rich open-source PKI                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           | 23 years mature, feature-rich, Java-based, widely used.                                                                                                                   |
| Access control & trust      | Commons Authorisation               | Spring Cloud Gateway| Libraries for building API Gateway on Spring WebFlux/WebMVC. Routing, security, monitoring, resiliency for APIs. Reactive, highly extensible.                                                                                                                                                                                                                                                                                                                                                                                                                                                            | License: Apache 2.0<br>Community: Huge (Spring)<br>Docs: Extensive<br>Extensible: Very high<br>Adoption: Spread globally                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Java-based, reactive, highly extensible, resilient, part of Spring ecosystem.                                                                                              |
| Message Broker              | Commons                             | Apache Kafka        | Distributed event streaming platform. Real-time pipelines, high-throughput, fault-tolerant, scalable, publish-subscribe, durable storage.                                                                                                                                                                                                                                                                                                                                                                                                                                                               | License: Apache 2.0<br>Community: Huge (29K+ stars)<br>Docs: Extensive<br>Extensible: Yes<br>Adoption: Global                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    | Scalable, reliable, durable, decouples producers/consumers, real-time processing.                                                                                         |
| Cache                       | Commons                             | Redis               | In-memory data structure store, widely used as cache. Supports strings, lists, sets, hashes. High throughput, low latency, persistence, replication, failover.                                                                                                                                                                                                                                                                                                                                                                                                                                           | License: RSALv2<br>Community: High<br>Docs: High<br>Extensible: Yes<br>Adoption: Global                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | Extremely fast, flexible, scalable, reliable, integrates with many languages/frameworks.                                                                                  |

The following table links the OSS components to their architecture documentation and installation guide:

| OSS                        | Architecture Documentation                                                                                                         | Installation Guide                                                                                                 |
|----------------------------|-------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| XFSC Signer                | [XFSC Signer Architecture](https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer)                                                     | [Helm Deployment README](https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer/-/blob/main/deployment/helm/README.md) |
| XFSC Federated Catalogue   | [Catalogue Architecture](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html) | [Installation & Configuration Guide](https://gitlab.eclipse.org/eclipse/xfsc/cat/fc-service/-/wikis/Installation%20&%20Configuration%20Guide) |
| HashiCorp Vault            | [Vault Architecture](https://developer.hashicorp.com/vault/docs/internals/architecture)                                            | [Vault Install](https://developer.hashicorp.com/vault/docs/install)                                                 |
| Keycloak                   | [Keycloak Architecture](https://www.keycloak.org/docs/latest/authorization_services/index.html#_overview_architecture)             | [Keycloak Guides](https://www.keycloak.org/guides)                                                                 |
| EJBCA                      | [EJBCA Architecture](https://doc.primekey.com/ejbca/ejbca-introduction/ejbca-architecture/internal-architecture)                  | [EJBCA Installation](https://docs.keyfactor.com/ejbca/latest/ejbca-installation)                                   |
| Crossplane                 | [Crossplane Architecture](https://docs.google.com/document/d/1whncqdUeU2cATGEJhHvzXWC9xdK29Er45NJeoemxebo/edit#heading=h.annq8ww6da48) | [Crossplane Install](https://docs.crossplane.io/latest/software/install/)                                          |
| ArgoCD                     | [ArgoCD Architecture](https://argo-cd.readthedocs.io/en/stable/operator-manual/architecture/)                                     | [ArgoCD Installation](https://argo-cd.readthedocs.io/en/stable/operator-manual/installation/)                      |
| Cloud-init                 | [Cloud-init Docs](https://cloudinit.readthedocs.io/en/latest/)                                                                     | [Cloud-init Install](https://cloudinit.readthedocs.io/en/latest/index.html)                                        |
| Gitea                      | [Gitea Installation](https://docs.gitea.com/category/installation)                                                                | [Gitea Docs](https://docs.gitea.com/)                                                                              |
| Apache Kafka               | [Kafka Documentation](https://kafka.apache.org/documentation/)                                                                     | [Kafka Quickstart](https://kafka.apache.org/quickstart)                                                            |
| Redis                      | [Redis Quick Start](https://redis.io/learn/howtos/quick-start)                                                                    | [Redis Install](https://redis.io/docs/latest/operate/oss_and_stack/install/install-redis/)                         |
| SD (GX-Trust Framework)    | N/A                                                                                                                               | [SD Tooling Validation API Install](https://code.europa.eu/simpl/simpl-open/development/data1/sdtooling-validation-api-be#installation) |
| XFSC SD Tooling            | [SD Tooling Architecture](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling)                                       | [SD Creation Wizard API](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-api)  |
| XFSC OCM                   | [OCM Architecture](https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack/architecture-documentation)  | [OCM Deployment](https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack/deployment)     |
| EDC                        | [EDC Documentation](https://eclipse-edc.github.io/documentation/)                                                                 | [EDC Deployment Guide](https://eclipse-edc.github.io/documentation/for-adopters/distributions-deployment-operations/) |
| ELK (Elastic, Logstash, Kibana) | [Elastic Docs](https://www.elastic.co/docs)                                                                                   | [Elasticsearch Getting Started](https://www.elastic.co/guide/en/elasticsearch/reference/current/getting-started.html) |
| MinIO                      | [MinIO Architecture](https://min.io/docs/minio/container/operations/concepts/architecture.html)                                   | [MinIO Install](https://min.io/docs/minio/container/operations/installation.html)                                  |
| PostgreSQL                 | [PostgreSQL Architecture](https://www.postgresql.org/docs/current/tutorial-arch.html)                                              | [PostgreSQL Install](https://www.postgresql.org/docs/current/install-binaries.html)                                |
| Spring Cloud Gateway       | [Spring Cloud Gateway Architecture](https://cloud.spring.io/spring-cloud-gateway/reference/html/#gateway-how-it-works)             | [Spring Cloud Gateway Docs](https://cloud.spring.io/spring-cloud-gateway/reference/html/)                          |

## Detailed Technical Specifications

This section presents technical implementation details that are particularly relevant for contributing to Simpl-Open and/or implementing it in a Data Space.

### Identification, Authentication & Authorisation
The IAA 2-Tier approach in Simpl-Open is already described in the **Data Spaces Concepts section of the Simpl-Open High-Level Overview.**
Because of the 2-Tier approach, the components are grouped into Tier 1 and Tier 2.

#### Tier 1 IAA Components
Tier 1 is meant to be under the control of the governance of the organisation that became a Participant of a Dataspace, its components are local to the participant agent and are dedicated to enabling and controlling the access of the organisation's end users to the resources/functionalities offered by the Simpl-Open agent and are:

##### Identification and Authentication
The component responsible for identification and authentication is the **Tier 1 Authentication Provider** realised using an extended version of Keycloak (OpenID Connect Identity Provider) integrated with the **User & Roles** component.

##### User & Roles
The User and Roles component is used to define roles used by the **Authorisation Tier 1**, manage roles assignment of **Tier 1 Authentication Provider** end users and assign identity attributes to roles (described in Identity Attributes and *User Roles* sections below)

##### Authorisation Tier 1
This component manages permissions, determining what actions each end user is authorised to perform on a specific Agent resource. It plays a critical role in maintaining system security by ensuring that only the necessary users have limited access to specific functions, realised through an **API Gateway,** more specifically **Spring Cloud Gateway** and relies on **Tier1 Authentication Provider** to retrieve roles of authenticated end users to enforce **RBAC (Role Based Access Control) policies** to authorise or deny the access to the requested agent resource.

**RBAC** policies will be applied to check if the end user has the authorisation to access the requested agent resource/functionality based upon its assigned roles.

#### Tier 1 Credential
The tier 1 credential consists of an OpenID Connect (OAuth 2.0) [AccessToken](https://oauth.net/2/access-tokens/) issued by the **Tier 1 Authentication Provider**, in the form of a JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519) [)](https://datatracker.ietf.org/doc/html/rfc7519) that contains standard [claims](https://openid.net/specs/openid-connect-core-1_0.html#Claims) extended with the following four custom claims:

###### Client Roles
The client roles is an array containing the list of roles assigned to the end user through the functionalities of the **User & Roles** component:

> client-roles : [ "NOTARY", "ONBOARDER_M"]

this will also be included in every tier 1 access token with the claim name "**client-roles**" of the JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519))

###### Participant ID
The participant ID is the unique and immutable ID used to identify the participant in the tier 2 IAA process. It is represented by a **GUID** formatted as shown in the following example:

> participant_id : "02309243-2f77-456a-a1db-d8e8bb006f74"

this will also be included in every tier 1 access token with the claim name "**participant_id**" of the JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519))

> Note that the participant ID will never change in time.

###### Credential ID
The credential ID is the unique ID used to identify the current credential participant in the tier 2 IAA process. It is represented by the **HASH** of the **Public key** used to issue the *Participant Credential* (see [ACV Dynamic - BP 03A - Onboard a Participant](https://confluence.simplprogramme.eu/display/SIMPL/ACV%2BDynamic%2B-%2BBP%2B03A%2B-%2BOnboard%2Ba%2BParticipant)) formatted as in [Subresource integrity W3C](https://www.w3.org/TR/SRI/) [Recommendation](https://www.w3.org/TR/SRI/) as shown in the following
example:

> credential_id : "sha384-Li9vy3DqF8tnTXuiaAJuML3ky+er10rcgNR/VqsVpcw+ThHmYcwiB1pbOxEbzJr7"

this will also be included in every tier 1 access token with the claim name "**credential_id**" of the JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519))

Note that the credential ID will change in time: e.g. when a credential is compromised a new issuance of credentials must occur, requesting a new keypair creation.

###### Identity Attributes
Participant identity attributes are used to enable the specification of access to a subset of functionalities for a participant. In the context of Tier 2 communication, the presence of Identity Attributes ensures ABAC compliance. Specifically, services provided by dataspace participants to other participants can be protected by one or more Attributes.

A subset of those attributes can be assigned to Tier 1 roles (see Tier 1 User Roles) meaning that every end user belonging to this role owns it and is represented as in the following example;

> identity_attributes : [ "DATA_CONSUMER", "DATA_ACCESS_LEVL1"]

this will also be included in every tier 1 access token with the claim name "**identity\_attributes**" of the JWT ([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519))

##### Tier 1 User Roles
Tier 1 roles are the core elements on which the RBAC policies are enforced and are also used by the participant governance to assign a subset of Participant Identity Attributes (see Identity Attributes) to its end users.

Here is the updated list of Roles that are used inside Simpl-Open:

| Human Readable Role Name         | Role Value         | Description                                                                                                                                                                                                                                                                                                                                                                              | Predefined | Participant Type      | Assigned Identity Attributes                                                                 | Id Component                |
|----------------------------------|--------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------|----------------------|---------------------------------------------------------------------------------------------|-----------------------------|
| Tier 2 authorisation manager     | T2IAA_M            | In the Dataspace Governance Authority is the one who is in charge of defining and changing the onboarding procedure itself, like setting up the mandatory documents and the rules that will be followed by the onboarding process.                                                                          | true       | Governance Authority |                                                                                             | IAA-ONB-FE IAA-ONB-BE       |
| Tier 2 authorisation operator    | NOTARY             | Tier 2 authorisation operator, the one who is in charge of taking care of onboarding requests and follow their process. It will ask for further documents, it will comment on the onboarding requests and reject/approve the requests.                                                                      | true       | Governance Authority |                                                                                             | IAA-ONB-FE IAA-ONB-BE       |
| Tier 2 setup administration role | ONBOARDER_M        | Tier 2 setup administrator role, the one who is in charge of finalising the tier 2 setup of an agent installation.                                                                                                                                                                                                                                 | true       | All Participant      |                                                                                             | IAA-U&R-FE IAA-U&R-BE       |
| Tier 2 identity attributes manager | IATTR_M          | This role is present only in the Dataspace Governance Authority and its duties are to cover the whole lifecycle of Identity Attributes, from the creation and management to the assignment to participants.                                                                                                | true       | Governance Authority |                                                                                             | IAA-SAP-FE IAA-SAP-BE       |
| Tier 1 user and role manager     | T1UAR_M            | Tier 1 user and roles manager. In the Dataspace Governance Authority, this role will manage local roles and dataspace identity attributes (defining them and assigning them to participant types + defining their assignability). In any dataspace participant, this role will manage local roles and identity attributes assignment to local roles. | true       | All Participant      |                                                                                             | IAA-U&R-FE IAA-U&R-BE       |
| Applicant Representative        | APPLICANT          | End user responsible for onboarding an applicant dataspace participant who sign up the public dataspace onboarding site to manage the onboarding request. Applicant's primary scope is to create an onboarding request and react on the Tier 2 authorisation operator (NOTARY) interaction to get the onboarding request approved.                   | true       | Governance Authority |                                                                                             | IAA-ONB-FE IAA-ONB-BE       |
|                                 | Ro-MU-CA           | Role defined in XFSC Federated Catalogue: Catalogue Administrator                                                                                                                                                                                                                                           | true       | Governance Authority |                                                                                             |                             |
|                                 | Ro-MU-A            | Role defined in XFSC Federated Catalogue: Participant Administrator                                                                                                                                                                                                                                         | true       | Providers            | DATA_PROVIDER_PUBLISHER APP_PROVIDER_PUBLISHER INFRA_PROVIDER_PUBLISHER                      |                             |
|                                 | Ro-SD-A            | Role defined in XFSC Federated Catalogue: Self-Description Administrator                                                                                                                                                                                                                                    | true       | Governance Authority |                                                                                             |                             |
|                                 | Ro-Pa-A            | Role defined in XFSC Federated Catalogue: Participant User Administrator                                                                                                                                                                                                                                    | true       | Providers            | DATA_PROVIDER_PUBLISHER APP_PROVIDER_PUBLISHER INFRA_PROVIDER_PUBLISHER                      |                             |
| Researcher                      | RESEARCHER         | Researcher who is able to access research only datasets                                                                                                                                                                                                                                                     | false      | Consumer             | DATA_SEARCHER                                                                                 |                             |
| SD Publisher                    | SD_PUBLISHER       | Role defined for the user who is responsible for creating and publishing the self-description on the catalogue                                                                                                                                                                                             | true       | Providers            | DATA_PROVIDER_PUBLISHER DATA_SEARCHER                                                        |                             |
| SD Consumer                     | SD_CONSUMER        | Tier-1 Role for Consumer                                                                                                                                                                                                                                                                                                                          | true       | Consumer             | CONSUMER                                                                                      |                             |

##### Tier 2 IAA Components
Tier 2 is meant to be under the control of the Dataspace Governance Authority and is used by all participant agents to ensure secured and encrypted communications (see *Encryption* and *Guaranteed Authenticity/Integrity* sections below), its components are both centralised (in the Authority Agent) and decentralised (local to all agents)

###### Centralised
Identity Provider Federation

This component includes functionalities about identity information and Tier 2 credential creation, validation and management. Starting from the onboarding process, the Identity Provider will be used for:
- Create the credential: when an applicant participant is onboarded by approving its onboarding request, a Tier 2 credential is created by the identity provider. The participant installs the credential within its own agent.
- Validate the credential: the identity provider verifies the received identity Tier 2 credentials.
- Management: during the lifecycle of a credential, it can be either renewed or revoked by the Dataspace Governance Authority.

Security Attribute Provider Federation

To implement ABAC policies, which are used in agent-to-agent communications, a set of valid and known Identity Attributes are needed and will be assigned to each dataspace participant by the Governance Authority.

The Security Attribute Provider component implements several functionalities:
- Identity Attributes management (create, delete and modify identity attributes)
- Identity Attributes Participant assignment (both during the Onboarding and after)
- Temporary attestation of the participant's identity attributes in the form of a *signed ephemeral proof*

###### Decentralised

Tier 2 Authentication Provider

This component is responsible for keeping the Tier 2 Credential received during the onboarding process and implements all Tier 2 Identification and Authentication functionalities such as:
- Keep safely store the participant agent Tier 2 Credential and its keypair
- Check and Validate any Tier 2 credentials coming from other participant agents during the mTLS Authentication against the **Identity Provider Federation**.
- Check and Validate the ephemeral proof received from other participant agents after the successful mTLS Authentication process.
- Check and validate the Tier 1 credential forwarded by other participant agents against the ephemeral proof (that contains also the caller **Tier 1 Authentication Provider** public key)
- Request ephemeral proof to the **Security Attribute Provider Federation** to be used in secured communications with other participant agents

Authorisation Tier 2

This component is realised through an **API Gateway,** more specifically **Spring Cloud Gateway** and relies on the **Tier 2 Authentication Provider** to check Tier 2 credentials and ephemeral proof received during the mTLS Authentication process to enforce **ABAC (Attribute Based Access Control) policies** to authorise or deny access to the requested agent resource.

ABAC policies will be enforced in any agent-to-agent communication, by verifying whether the requestor's attributes are permitted to access the requested resource and if needed the enforcement of ABAC policies can be done also in both Tier 1 and Tier 2 credentials (to check if the identity attribute is also present in the Tier 1 credential used by the end user of the caller participant agent)

##### Tier 2 Credential

The Tier 2 credential has the form of an X509 Certificate and is issued by a Certificate Authority embedded in the **Identity Provider Federation**.

###### Identity Attributes

Identity attributes are the most powerful and versatile tool at the disposal of the Dataspace Governance Authority to "design" the governance and the rules in the interactions between Dataspace participants. Some attributes are built in Simpl-Open (**Predefined = true**) and cannot be modified/removed.

Two important properties can be used in the definition of Identity attributes:

**Assignable**: if **true** means that any governance of a Participant that receives this identity attribute can assign it to any Tier 1 roles to then give it to its end users

**IsRight**: if **true** means that the identity attribute should be considered as a special centralised right.

Here is the updated list of Identity Attributes that are used inside Simpl-Open:

| Human Readable Attribute Name | Identity Attribute Value     | Participant Type | Description                                                                                                               | Predefined | Assignable | IsRight | Id Component | Compo                                  |
|------------------------------|-----------------------------|------------------|---------------------------------------------------------------------------------------------------------------------------|------------|------------|---------|--------------|-----------------------------------------|
| Consumer                     | CONSUMER                    | Consumer         | Identity attribute used for tagging an end user able to act as a user of a data consumer participant (can start contract and transfer process) | true       | true       | false   |              | Should be gateway within GA configura   |
| Data Provider                 | DATA_PROVIDER_PUBLISHER     | Data Provider    | Identity attribute used to tag the data provider that can publish SD on the catalogue                                     | true       | true       | true    |              | Should be gateway within GA configura   |
| Data searcher                 | DATA_SEARCHER               | Consumer         | Identity Attributes used for tagging an end user able to act only as a searcher in the catalogue, but he can't start a contract negotiation or transfer process | true       | true       | true    |              | Should be gateway within GA configura   |
| Basic Access Level            | ACCESS_LEVEL_BASIC          | Consumer         | Basic Access Level                                                                                                        | false      | true       | true    |              |                                         |
| Medium Access Level           | ACCESS_LEVEL_MEDIUM         | Consumer         | Medium Access Level                                                                                                       | false      | true       | true    |              |                                         |
| Full Access Level             | ACCESS_LEVEL_FULL           | Consumer         | Full Access Level                                                                                                         | false      | true       | true    |              |                                         |

###### Encryption

In mTLS (mutual Transport Layer Security) communication, **encryption of in-transit data** ensures that the information exchanged between a client and a server is protected from interception or tampering. This encryption is achieved through the following process:

1. **TLS Handshake**: Both the client and server initiate a TLS handshake, during which they exchange public keys and agree on encryption algorithms.
1. **Mutual Authentication**: Unlike regular TLS, in mTLS both the client and server authenticate each other by exchanging digital certificates, confirming the identity of both parties.
1. **Symmetric Encryption**: After authentication, a symmetric encryption key is established and used to encrypt all subsequent data transmitted between the client and server.

Through this process, **data in transit is securely encrypted**, preventing unauthorised access or modification, while ensuring that both the client and server are trusted entities.

###### Guaranteed Authenticity / Integrity

Supports the measures in place to ensure end-to-end data integrity, such that Simpl-Open agents can validate the authenticity of the delivered information.

This capability is achieved by implementing mTLS communication between agents, ensuring that communication can be established only between trusted and known participants from the Authority.

The Governance Authority during the onboarding processes creates unique Identity Credentials for each participant of the Dataspace.  Then the participant uses the credential during the mTLS communication.

## Components secured by Tier-1 and Tier-2 authentication

The following page lists the components that are protected by Tier1 and Tier2 authentication: [Secured Components](https://confluence.simplprogramme.eu/display/SIMPL/Secured%2BComponents) The included page could not be found.

### Quality Rules

For the MVP only *mandatory quality rules* are supported. A Quality Score can only be calculated for recommended quality rules thus this will also not be supported.

*Mandatory quality rules are always* enforced during the creation of a Self-Description (SD) for an offering, to ensure the data quality of the SD. A resource provider is not able to publish an SD that is not complying with the mandatory quality rules.

#### Quality Rule Formalisation

Quality rules are defined in the schema of the self-description (which are semantic RDF Graphs) and allow to express data types, constraints and conditions on those RDF Graphs. Thus, SHACL (Shape Constraint Language) Constraints are intended to be used as the formal notation to express quality rules.

The quality rules that can be defined for an SD property can be based on the data type and/or on a SHACL constraint. Example of Constraints: <img src="./media/image2.png" /> Minimum or maximum length of a string value

Value Ranges for Numbers Non-Negative Numbers Regular Expressions (Patterns) List of allowed values

Constraints based on other properties

**Data Model (initial)**

To define the quality rules, there are three basic entities:
- Quality Rule: The (mandatory) quality rule. It is uniquely defined by an id and contains a textual description of the rule in clear text;
- Rule Template: The template for the formal definition of the rule. It contains besides the ID a field with SHACL template that is parameterised.
- The number of parameters and their type is defined in a parameter\_schema, i.e., JSON Blob with the parameter and data types;
- Quality Dimension: The quality dimension used to group the quality rule for instance FAIR as an example.

Each Quality Rule has exactly one Dimension and one Rule Template associated. The template\_assoc also contains the concrete parameterisation for the rule template.

<img src="./media/image114.jpeg" />

**Score Calculation**

The score is calculated by dimension.

<img src="./media/image115.png" />

The kronecker-delta is 1 if the quality rule r is fulfilled for the self-description s, else 0.

The score for a self-description s and quality dimension d is calculated by the sum over all the Quality rules r for the Dimension d (R\_d) multiplied by their weight w. This is then normalised by the sum of all weights for the dimension. Because a value between 0-100 is desired instead of between 0-1, it is multiplied by 100.

A self-description is valid exactly if, for all quality dimension the score is greater than the specified threshold (min\_score).

**Calculation Process**

The calculation of the score (and the validation of the rules) is done during the publication of the self-description **s** in the query mapper. First, all the active quality rules are retrieved from the database (with the associated SHACL template). All the rules are looped over and validated against the self-description

**s.** The results are added to the quality report for **s**. After all the rules are processed, all the quality dimensions **d** are iterated over. For each dimension the score is calculated.

Next, it is checked whether all the mandatory rules are fulfilled and if the score for each dimension is above the defined threshold. If this is not the case, the publication is aborted, and the quality report is returned to the provider. Else, the publication continues, and the quality report is returned to the provider.

<img src="./media/image116.jpeg" />

#### Self-Description Tooling

The self-description tooling consists of four different components that are all in their respective repositories:

1. SD Schema Creator: [<span class="underline">SD Schemas</span>](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas)
    This component creates the schemas that describe the form and content of the self-description. It is used by the Governance Authority to set the standard for the Self-Description. Technically it is done by a set of configuration files in the form of YAML-Documents. Those files are verified and transformed into an ontology and SHACL Constraints that are used by the other components to create the wizards. The component is written in Python, and at least the YAML Configuration needs to be adjusted for the MVP.
1. SD Creation Wizard API: [SD Creation Wizard API](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-api)
    The main API project. Transform the SHACL-shapes from the SD Schema Creator into JSON forms that are used by the frontend to allow the provider to write new Self-Descriptions. The project is written in Java, currently there are no foreseen changes needed for the MVP.
1. SD Creation Wizard Frontend: [SD Creation Wizard Frontend](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-frontend)
    Frontend with the forms for the provider to create Self-Descriptions.  Written in Angular and NodeJS. The result is an SD in the form of a JSON-LD document that can be uploaded to the catalogue.
1. SD Validation API: [SD Validation API](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-validation-api)
    Validation of the Self-Description against SHACL files. Might be used for the Quality Rule Validation. Currently outside of the MVP. Written in Java.

<img src="./media/image117.jpeg" />

**Flow Diagram**

<img src="./media/image118.png" />

1.  Provider User select offering and fill form;
2.  SD Tooling FE do first syntax validation based on the schema and return feedback to user;
1.  User clicks on Save button;
1.  SD Tooling FE create a TTL file with the values inserted on the form;
1.  SD Tooling FE invoke an API to transmit TTL file created;
1.  SD Tooling BE downloads SLA Agreements PDF file from the Storage. (The file is static and pre-loaded on the storage);
1.  SD Tooling BE calculate hash with SHA-256 algorithm;
1.  SD Tooling BE downloads Billing Schema PDF file from the Storage. (The file is static and pre-loaded on the storage);
1.  SD Tooling BE calculate hash with SHA-256 algorithm;
1. SD Tooling BE downloads Contract Template PDF file from the Storage. (The file is static and pre-loaded on the storage);
1. SD Tooling BE calculate hash with SHA-256 algorithm;
1. SD Tooling BE attach hashing of three files and algorithm inside the TTL file;
1. SD Tooling BE invoke an API to Validation API tool for validation of graph TTL file against the schema;
1. SD Tooling BE receives Validation Result;
1. SD Tooling BE returns Updated TLL with the new fields (hash and algorithm);
1. SD Tooling FE generates JSON-LD file;
1. User can download JSON-LD file.

###### SD Schema Creator

**Background**

Self-Description in the context of DATA/APP are documents that describe the service offering (either Data, Application, or Infrastructure). The Schema of the Self-Description defines the format of the Self-Description, i.e. it is a description about what are the fields for the self-description, their data types and if they are mandatory or not.

Component Self-Description Schema Creator:

The Schema-Framework is a component that is able to generate the self-description schemas from configuration files. The idea is that from a simple configuration the schemas are generated and later used by the provider to write the self-description.

It should include validation of the schema files (syntax and semantic).

The basis of the implementation is the repository from Gaia-X Context [sd-schemas](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas/-/tree/main?ref_type=heads)

**Context View**

The main actor in the SD Schema Creator is the Data Governance Authority. They can configure the schema by changing the yaml files that define how the schemas for the different services should look like.

<img src="./media/image119.png" />

Component View

The input of the system is the SD Schema Configuration, the file uses the LinkML data model and is serialised as a YAML document. After the configuration is changed the process is triggered that first checks the syntax and the semantic. After the validation the configuration files are transformed into two different files that describe the semantic. One is an ontology, i.e. a formal representation of the knowledge which is used as a vocabulary for the SD Tool. The other are constraints in the form of SHACL-Shapes that are used as a template to build the forms in the SD Tool. Both semantic files are serialised as Turtle-files.

<img src="./media/image120.png" />

***Syntax Validation***

For YAML files there exist currently no standard for schema validation. To this end, the SD Schema Description is transformed into a JSON Serialisation and a JSON-Schema Description is used for the syntax validation. This JSON-Schema is written by the Data Governance Authority.

<img src="./media/image121.png" />

***Semantic Validation***

The Semantic Validation uses a Python script which reads some configuration and guidelines (for instance which fields are mandatory in the schema).

<img src="./media/image122.png" />

**Runtime View**

For the MVP the System is simply deployed as a GitLab repository. A GitLab CI Pipeline starts if the configuration is changed by the data governance authority and generates new files. If the Data Provider starts the SD Tool, the SD-Tool pulls from the repository the current SHACL Constraints and Ontology.

<img src="./media/image123.png" />

###### SD Tooling Syntax Validation & Schema Validation

**Vocabulary, Schema and Self-Descriptions**

<img src="./media/image124.png" />

The vocabulary is a formal description of an ontology, representing knowledge and relationships between the terminologies, containing inference and integrity rules for reasoning.

A schema is describing a data object with constraints on the content, structure and meaning of a graph. These conditions may constrain the number of values that a property may have, the type of values, numeric ranges, string matching patterns or logical combinations of constraints.

The Self-Description is an instance of a schema object, meaning that values are assigned to the properties.

Syntax Validation

**Syntax Validation** during the process of creating the SD comprises the following:
- Formatting: Check if the file is malformed (e.g. missing brackets etc.);
- Data Types: Check for the correctly applied values according to data types. Allowed data Types according to [dataTypeAbbreviation.yaml](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-schemas/sd-schemas/-/blob/main/single-point-of-truth/yaml/validation/trusted-cloud/dataTypeAbbreviation.yaml?ref_type=heads).

The syntax validation for data types in the SD Frontend is based on the schema definition, which is the single point of truth.

The Syntax validation on the provider node is based on the schemas that are imposed by Simpl and are intended to guide the user to provide an error free Self-Description.

The Syntax validation on the Governance Authority Node ensures that only valid Self-Descriptions will be published to the catalogue.

**Allowed Data Types**
```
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
trusted-cloud:meaningfulString: 'class-placeholder-from-dataTypeAbbreviation.yaml'
```

Semantic Validation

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

Constraints can be defined according to [Shapes Constraint Language](https://www.w3.org/TR/shacl/#property-shapes)

#### Policies

For this context, both access and usage policies for resources (Data, Application, or Infrastructure) are defined. The below definition of the Data Space Support Center is followed:

<img src="./media/image11.png" /> *Access Rules/Policy: define whether access to a resource is allowed or not.* <img src="./media/image17.png" /> *Usage Rules/Policy: define how a resource might or may not be used.*

*Access control policies control the authorisation to access specific data while the data rights owner retains direct control over the data.  Usage policies, including consent, regulate the permissible actions and behaviours related to the utilisation of the accessed data, which means keeping control of data even after the items have left the trust boundaries of the data owner.* Policies can only be enforced when technically feasible, otherwise only legal enforcement is possible

[https://dssc.eu/space/BVE/357075567/Access+%26+Usage+Policies+Enforcement\#Data-Space-Registry](https://dssc.eu/space/BVE/357075567/Access%2B%26%2BUsage%2BPolicies%2BEnforcement#Data-Space-Registry)

Following this definition the access policies are checked before the provider gives (at least partial) control over to the consumer. The usage policies describe the behaviour after the consumer has access to the resource (Data, Application or Infrastructure).

**Policy Language**

A formal and machine-readable way to express and enforce the policies is needed. Open Digital Rights Language (ODRL) is intended to be used to write both access and usage policies.  <https://www.w3.org/TR/odrl-model/>

The key components of ODRL are:

Here are the key components of an ODRL usage policy:

1.  **Asset**: The digital content or service to which the policy applies;
1.  **Permissions**: Actions that are allowed with respect to the asset (e.g., read, download);
1.  **Prohibitions**: Actions that are explicitly forbidden;
1.  **Constraints**: Conditions or limitations that must be met for the permissions to apply (e.g., time restrictions);
1.  **Duties**: Obligations that must be fulfilled by the user in order to exercise a permission (e.g., attribution, payment).

Different ways exist to serialise the ODRL expressions, and JSON-LD is intended to be used for this part.

```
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

**Access Policy**

Here is an example of an access policy for a dataset provided by a data provider. The policy will specify who can access the data, under which conditions, and for how long.

Scenario:

- The dataset contains research data that can be accessed by different roles:
    - Researchers: Full access to the data for analysis;
    - Students: Limited access to anonymised data for study purposes;
    - External partners: Access to aggregated data for collaboration purposes.
- The access is granted for a specific period;
- The access is granted only for the geographic location of the EU.

Different datasets for the full data, anonymised data and aggregated data are used.
```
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
                    "operator": "http://www.w3.org/ns/odrl/2/geq", "rightOperand": "2024-01-01T00:00:00"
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

**Minimal Access Policy**

For the MVP, access policies with limited expressive power are planned to be supported. It is possible to define two different actions <http://www.w3.org/ns/odrl/2/>**read**: the attribute holder is able to search for the dataset/application/infrastructure;

<http://www.w3.org/ns/odrl/2/>**use**: The attribute holder can consume the dataset/application/infrastructure.

while **use** implies **read**.

Date time constraints are planned to be supported for specifying when the policy should be valid.

{RESSOURCE_URI}, {POLICY_URI}, {PROVIDER_URI} are later automatically replaced with the correct URI.  {SECURITY_ATTRIBUTE_URI} need to be specified but documentation with the available URI is provided, as well as the action (read for searching and use for consumption, which implies read)

```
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

1.  API to get all available attributes with description about the semantic. When will this be available, and can static get list so the development can start.

    1.  Prioritises before the MTLS;
    1.  Availability not clear;
    1.  Provide a static list.

1.  API to get the attributes of the searching consumer. For the use of filtering the results of the catalogue search:

    1.  over the public key;
    1.  from the JWT, attributes are in the payload.

1.  How to get Provider ID? While you use self-description? Is it somehow possible to get the ID of the provider from an API to add this information to the Self-description:

    1.  unique id of the agent is the public key, from the vault (HashiCorp/OCM) or the public endpoint;
    1.  self-description in long run of the participants.

1.  Map Policy to ABAC (who is doing it?):

    1.  ABAC only for first layer;
    1.  Second Layer with policy evaluation in EDC.

<img src="./media/image125.png" />

**Usage Policy**

The IDS Usage Control Language is based on ODRL: [https://international-data-spaces-association.github.io/DataspaceConnector/Documentation/v5](https://international-data-spaces-association.github.io/DataspaceConnector/Documentation/v5/UsageControl) [/UsageControl](https://international-data-spaces-association.github.io/DataspaceConnector/Documentation/v5/UsageControl)

The Usage Policy is part of the usage contract, as well as the Self-Description. It contains permissions, prohibitions and obligations. Usage Policy Examples:

***Allow the Usage of the Data***
```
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
```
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
```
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
```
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
```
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
    "permission": [{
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

1.  The data can only be used for academic research purposes;
1.  The data cannot be shared with third parties;
1.  The data must be deleted after the research project is completed;
1.  The data usage is monitored, and any breach of the policy will result in revocation of access.

**Policy Enforcement**

<img src="./media/image14.png" />

<img src="./media/image126.png" />

#### Federated Catalogue

Simpl is using the [XFSC Federated Catalogue](https://gitlab.eclipse.org/eclipse/xfsc/cat) as a Catalogue for Data, Apps and Infrastructure (see [architecture document of XFSC Federated Catalogue](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html))

The Federated Catalogue is not a monolithic application. It consists of multiple components, to reuse existing technology and to allow scaling. Those components can be deployed individually (see section Deployment View).

<img src="./media/image127.png" />

The components are:
| Name           | Responsibility                                                                                                                                                      |
|----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Catalogue      | Main component, implementing the core catalogue functionality.                                                                                                       |
| Authentication | External component implementing the authentication flow and user management.                                                                                         |
| Graph-DB       | Graph database, holding all claims contained in active Self-Descriptions. The Graph database is responsible for executing semantic search queries.                   |
| File Store     | The File store is a blob storage. It holds the Self-Description files and the files for the Schemas. This includes historical versions of the Self-Descriptions and Schemas. |
| Metadata Store | Store for metadata on the Self-Descriptions and Schemas stored in the File Store.                                                                                    |

The architecture of the core component is described in the next sections.

##### Authentication

The authentication component is responsible for authenticating users.  This is not a central component of the catalogue, as it will be implemented by Lot 1 "Authentication & Authorisation" of the GXFS-DE project. For the catalogue implementation, a mock integration is shown, using common, off the shelf software that implements the OpenID Connect standard [[14](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_14)].
The responsibilities of the authentication components are:
- Storage of Users;
- Storage of user roles for a Participant.

A user belongs to only one Participant, on whose behalf he or she acts (see specification section 2.4 for more details).

For the implementation, Keycloak will be used. It is widely used and also part of the implementation of other lots. Therefore, this integration of different lots is simplified. The user will get a JSON Web Token (JWT[[15](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_15)]) with user claims and authorities, which is used to authenticate requests to the catalogue REST API.

An alternative implementation would be Lissi[[16](https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_footnotedef_16)].  It is not further considered, as it is not as mature as Keycloak.

##### Graph database

The graph database holds the claims of verified, active Self-Descriptions. Claims of Self-Descriptions that fail the verification are not added to the graph database. Claims of Deprecated, Expired or Revoked Self-Descriptions will be deleted from the Graph database.

The Graph Database can be considered as a kind of search index. The single source of truth is the active Self-Descriptions, stored in the File Store. This means at any point in time the Graph database can be rebuilt from scratch by reimporting the claims of the Self-Descriptions. This allows the following:

1.  **Backup**: An explicit backup of the Graph database is not needed.  Backing up the Self-Description files (located in the File Storage) and the metadata (located in the Metadata Store) is sufficient to allow the rebuild of the Graph Database;
1.  **Scalability**: Querying the Graph database might be the most critical part regarding performance. Therefore, the Graph Database can be replicated in the future by multiple, independent instances. Since there are no strict consistency requirements, changes in the Graph can be applied independently. In the control flow, all write operations on Self-Descriptions pass the Metadata Store. Therefore, the consistency can be enforced by that database.

Generically returning the Self-Description files containing claims that influence query response is not possible. To get the relevant Self-Description files, the query to the Graph Database can be formulated to return the Gaia-X entity that is the *credentialSubject* of a Verifiable Credential. Then this can be used as a filter for the Self-Description endpoint, to download the Self-Description file.

Neo4j is used as implementation of the Graph database.

##### File Store

The File Store is responsible to persist all file-based content submitted to the catalogue. These are Self-Descriptions and Schemas.

For the sake of simplicity, a folder in the file system is used as a file store. For future scalability the file store can be simply realised using an Object Storage or Database.

##### Metadata Store

In the Metadata Store persists the metadata for the elements (Self-Descriptions, Schemas and Trust Anchors). It allows to efficiently identify the relevant files in the file storage, to process the incoming requests.

It is realised as relational database (e.g., PostgreSQL or MariaDB).  Since all write requests are handled by the database, the transactional functionality guarantees the consistency of the data.

Todo: include the sections in our Wiki
- [Federated Catalogue - Verification of self-description [WiP]](https://confluence.simplprogramme.eu/pages/viewpage.action?pageId=18547488)
- [Architecture Decisions](https://confluence.simplprogramme.eu/display/SIMPL/Architecture%2BDecisions)

#### Contract

The state machine for a Contract Negotiation is visualised in the figure below:

<img src="./media/image128.png" />

Transitions marked with C indicate a message sent by the [Consumer](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#consumer), transitions marked with P indicate a [Provider](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#provider) message. Terminal states are final; the state machine may not transition to another state. A new CN may be initiated if, for instance, the CN entered the TERMINATED state due to a network issue.  The associated message types to switch into the mentioned states are denoted in the bottom part of each status box. For further information refer to the specification section [contract negotiation protocol](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol).

After successful contract negotiation the Transfer Process can be invoked via the data plane. The state machine for the transfer process is shown in the diagram below:

<img src="./media/image129.png" />

Any implementation of Eclipse Dataspace Protocol must implement the state machines shown above where respective contract messages respectively Transfer messages induces switching of states.

In the EDC connector the IDS Dataspace protocol is implemented. Via State Transition Functions any specific actions can be triggered like invoking consent or contract managers. This is described in [Contract Negotiation Architecture](https://github.com/eclipse-edc/Connector/blob/main/docs/developer/ids-dataspace-protocol/contract-negotiation-architecture.md).

**Steps to be done for Contract Negotiations:**

Pre-requisites a provider has to do to publish a service offered at a
connector (using a provider connector):

1. Create an Asset on the provider side;
1. Create a Policy on the provider side;
1. Create a Contract definition on the provider side.

Steps to be done on the consumer side to request a service offer from a connector (using a consumer connector):
1. How to fetch catalogue on the consumer side;
1. Negotiate a contract on the consumer side;
1. Getting the contract agreement id.

These steps are described in [Transfer-01-negotation](https://github.com/eclipse-edc/Samples/tree/main/transfer/transfer-01-negotiation). After successful negotiation process the transfer process can be started.

#### Infrastructure Provisioning

In the first step, the Infrastructure Provider (or APP/Data Providers, upon their need) can use the Deployment Script Management to add their deployment scripts.

These scripts are Crossplane configuration files, that at the time of execution, will:

1. Provision the infrastructure resources (VM, Container or Storage);
1. Deploy Applications over the infrastructure resources (if needed);
1. Load data sets or images on the infrastructure resource (if needed).

After adding the deployment script (via the available UI or the API), the DeploymentScriptID, which is a unique ID for that deployment script will be returned.

In the second step, at the time of creating infrastructure offerings (or bundles of app/data + infrastructure, as it would be required for use cases explained in BP 09A and BP 09B), the DeploymentScriptID is being added to the Self-Description.

In the third step, when the offer has been selected and successfully contracted, the Infrastructure Provisioner API (the same API that handles the addition

/removal and modifications of the Deployment Scripts in step 1) is being called, and the DeploymentScriptID will be passed to that API for execution.

Therefore, that DeploymentScriptID is being validated, and if the
validation is successful, will be executed. The infrastructure
Provisioner Module will (as explained above):

1. Provision the infrastructure resources (VM, Container or Storage).;
1. Deploy Applications over the infrastructure resources (if needed);
1. Load data sets or images on the infrastructure resource (if needed).

And will share back the access data with the consumer.

The communication between the triggering module and the infrastructure provisioner is done via a message broker, to keep the process asynchronous.

#### Data Sharing

The data sharing between two participant agents is done via two connectors based on Eclipse [Dataspace Protocol](https://projects.eclipse.org/proposals/eclipse-dataspace-protocol) relying on the [IDSA Dataspace Protocol](https://github.com/International-Data-Spaces-Association/ids-specification))

Dataspace protocol is divided into two parts: First Contract Negotiation has to be invoked and after successful negotiation the Transfer process can be invoked. Contract Negotiation is done via [contract negotiation protocol](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol) for the data exchange service based on the trust protocol defined by Gaia-x.

The proposed data transaction model scope is compliant with the EDC Dataspace Protocol.

<img src="./media/image130.jpeg" />

The Information model of the dataspace model is described [here](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/model).

<img src="./media/image131.png" />

The figure sketches two implementations of a participant agent:

- A [Catalog Service](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#catalog-service) is a [Participant Agent](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant-agent) that makes a [DCAT Catalog](https://www.w3.org/TR/vocab-dcat-3/#Class%3ACatalog) available to other [Participants](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant) offering Data services and assets published by providers.
- A [Connector](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#connector--data-service-) is a [Participant Agent](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant-agent) (consumer) that performs [Contract Negotiation](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation) and [Transfer Process](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#transfer-process) operations with another [Connector](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#connector--data-service-) aka participant agent of a Provider. An outcome of a [Contract Negotiation](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation) may be the production of an [Agreement](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#agreement), which is an [ODRL Agreement](https://www.w3.org/TR/odrl-model/#policy-agreement) defining the [Usage Policy](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#policy) agreed to for a [Dataset](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#dataset).

For further information refer to the specification section [model](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/model).

[EDC connector](https://eclipse-edc.github.io/docs/%23/submodule/Connector/) has implemented the above-mentioned dataspace protocol as well as the depicted [data](https://app.swaggerhub.com/apis/eclipse-edc-bot/public-api/0.7.0) and [control](https://app.swaggerhub.com/apis/eclipse-edc-bot/control-api/0.7.0) planes and an additional [Management](https://app.swaggerhub.com/apis/eclipse-edc-bot/management-api/0.7.0) [API](https://app.swaggerhub.com/apis/eclipse-edc-bot/management-api/0.7.0).  This management API is described in detail [here](https://github.com/eclipse-tractusx/tractusx-edc/blob/main/docs/usage/management-api-walkthrough/README.md).

The Transfer process is described in the [Transfer Process Architecture](https://github.com/eclipse-edc/Connector/blob/main/docs/developer/ids-dataspace-protocol/transfer-process-architecture.md) and is implemented by providing a special extension to back-end systems.

In the context of the MVP, data orchestration refers to the data plane component responsible for the actual data transfer that takes place after a contract is established between the parties through the connector's control plane. This orchestration of data flow is a crucial step, as it translates contractual agreements into real actions for exchanging data between a source and a destination.

For the MVP release, this component will be implemented as an extension of the EDC connector, it has been depicted as an external entity in various diagrams and system architectures. This approach underscores the goal of creating an external and independent solution that is agnostic of the specific connector used. Such independence is achievable as long as the connector supports the IDSA Dataspace Protocol, which is a key requirement to ensure interoperability within distributed ecosystems like sovereign data spaces or shared data infrastructures.

The primary role of this orchestrator is to serve as a bridge between the actual data source, located outside of the Simpl system, and the designated destination where the data is intended to flow. It ensures seamless connectivity between these two points, handling the complexities of transferring data acr oss systems that may differ in protocols and technology. Additionally, the orchestrator is designed as a specific component tailored to each type of data source. This specialisation allows to externalise the technical management of heterogeneous data sources that will be handled in the Simpl scenario, reducing complexity and promoting flexibility in the integration of various data ecosystems.

**Steps to be done for transfer process:**

Either pull or push pattern can be used for transfer process:

1.  Consumer pull
1.  Provider push

Description according to SAMPLES from EDC: <https://github.com/eclipse-edc/Samples/tree/main/transfer>

[**Consumer pull**](https://eclipse-edc.github.io/docs/%23/submodule/Connector/docs/developer/transfer-process?id=consumer-pull)

Following diagram presents the state machine for this case:
<img src="./media/image132.jpeg" />
<img src="./media/image133.png" />

Following diagram presents the sequence diagram for this case:

<img src="./media/image134.png" />

1.  Provider and consumer agree to a contract (not displayed in the diagram);
1.  Consumer initiates the transfer process by sending a DataRequest with destination type HttpProxy;
1.  Provider Data Plane Selector is queried to find a suitable instance;
1.  Provider Control Plane build a DataAddress which type EDR, whose:
    - endpoint corresponds to the public API of the selected Data Plane; 
    - auth key is Authorisation;
    - auth code is a signed token generated by the Control Plane with claims;
    - ```dad``` containing the encrypted DataAddress of the actual data source (provider ecosystem);
    - ```cid``` claim containing the contract id.
1.  This DataAddress is sent to the consumer Control Plane through the DSP protocol;
1.  Consumer Control Plane converts the DataAddress into an EndpointDataReference object and dispatches it through the EndpointDataRe ferenceReceiverRegistry.

Once this process is completed, the consumer backend applications can use the received EndpointDataReference in order to query data from the provider Data Plane, by simply providing the provided token in the request header.

**NOTE:** *For a Data Plane instance to be eligible for the Consumer Pull transfer, it must:*
    - *contains HttpProxy in the allowedDestTypes;*
    - *contain a property which key publicApiUrl, which contains the actual URL of the Data Plane public API.*

[**Provider push**](https://eclipse-edc.github.io/docs/%23/submodule/Connector/docs/developer/transfer-process?id=provider-push)

Following diagram presents the state machine for this case:

<img src="./media/image135.png" />

Following diagram presents the sequence diagram for this case:

<img src="./media/image143.png" />

1.  Provider and consumer agree to a contract (not displayed in the diagram);
1.  Consumer initiates the transfer process, i.e. sends DataRequest with any destination type other than HttpProxy;
1.  Provider Control Plane retrieves the DataAddress of the actual data source and creates a DataFlowRequest based on the received DataRequ est and this data address;
1.  Provider Control Plane asks the selector which Data Plane instance can be used for this data transfer;
1.  Selector returns an eligible Data Plane instance (if any);
1.  Provider Control Plane sends the DataFlowRequest to the selected Data Plane instance through its control API (see DataPlaneControlApi);
1.  Provider Data Plane validates the incoming request;
1.  If request is valid, Provider Data Plane returns acknowledgement;
1.  DataPlaneManager of the Provider Data Plane processes the request: it creates a DataSource/DataSink pair based on the source /destination data addresses;
1.  Provider Data Plane fetches data from the actual data source (see DataSource);
1.  Provider Data Plane pushes data to the consumer services (see DataSink).

#### Data Visualisation

For visualisation the component [Apache Superset](https://superset.apache.org/) is chosen. Superset is a modern [data exploration and data visualization platform](https://superset.apache.org/docs/intro). It integrates well with a variety of data sources, and it is Open-Source under the [Apache License](https://apache.org/licenses/LICENSE-2.0). It comes out of the box with features to create a [dashboard](https://superset.apache.org/docs/using-superset/creating-your-first-dashboard) or how to [explore](https://superset.apache.org/docs/using-superset/exploring-data) [data](https://superset.apache.org/docs/using-superset/exploring-data).  It also provides [Security Configurations](https://superset.apache.org/docs/security/). A REST API for user & role management can be enabled and even permissions can be customised. Superse t's public **REST API** follows the [OpenAPI](https://swagger.io/specification/) specification and is documented [here](https://superset.apache.org/docs/api).

The community also provides [automatic builds](https://superset.apache.org/docs/installation/docker-builds) for multi platforms and even prebuild docker builds from a [Superset Docker Hub repository](https://hub.docker.com/r/apache/superset).

#### Logging, Monitoring & Reporting

##### Types of logs - Reference model

> The following table identifies the different types of logs that can be
> generated by an IT system together with their definition/description:

| Grouping             | Type of logs       | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|----------------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Business logs        | Business logs      | Record significant events or actions (related to steps within a business process or other functional use cases) that occur within a system, typically used for security, audit and troubleshooting purposes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| Technical logs       | Application logs   | Record events and activities generated by an application during its runtime, typically used for troubleshooting, monitoring performance and auditing activities within the application.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
|  Technical logs      | Database logs      | Record events and activities generated by a database (queries, transactions, schema changes), typically used for troubleshooting, ensuring data integrity (e.g., monitoring transaction rollbacks, deadlocks, or schema violations) and auditing access.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Technical logs        | System logs        | Record events and activities generated by the operating system (OS) and system-level processes. These logs provide valuable information for monitoring system health, diagnosing issues and ensuring security. System logs can include: low-level system events (kernel event, hardware error), system-level events (service startups/shutdowns/failure), authentication and authorisation events (login attempts, privilege escalation).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Technical logs        | Network logs       | Record events and activities related to network traffic, devices and communications within a network. These logs are essential for monitoring network health, diagnosing issues and ensuring security. Network logs can include: firewall logs (allowed/denied connections, intrusion detection alerts, security policy violations), router and switch logs (device startups, interface status changes, routing protocol updates), DNS logs (queries/responses, cache activity, DNS server configuration changes and errors), proxy logs (user access, URL requests, content filtering, bandwidth usage) and network traffic logs (packet-level data, including source and destination IP addresses, port numbers, protocols, packet payloads). |
| Technical logs        | Security logs      | Security logs are not a distinct type of log, they are a subset of all the other logs listed above, which allow to detect and respond to security incidents effectively. Examples: Intrusion detection alerts, security policy violations, anti-virus scans.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Infrastructure metrics | Infrastructure metrics | A metric is a piece of data that has a name, optional labels and a value. It is not a log per se, as they need to be retrieved by periodically scrapping an endpoint of the host system (pull instead of push paradigm). Once retrieved, the information is then persisted as a log.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Health check          | Health check       | A health check is a procedure that helps to determine if a component is functioning correctly or not. Just like infrastructure metrics, health checks are not logs per se; it is an API exposed by each component to return a simple status on the health of the component, which is queried periodically.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

##### Use Cases and Types of Logs

| Use case                                                                 | Type of logs required         | Type of metrics required    | Description                                                                                                                                                                                                                                       |
|--------------------------------------------------------------------------|------------------------------|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Log and monitor business actions, mostly for audit purposes.             | Business logs                |                            | A business log in this case represents a specific step in a business process that is relevant/meaningful to be tracked. E.g. Submission of an onboarding request.                                          |
| Log and monitor consumption of a resource (infra/data/app) for various reasons (billing, audit, policy enforcement, regulations compliance ...). |                              | Infrastructure metrics      | Depending on the type of data or infrastructure resource that is being consumed, different metrics can be relevant: CPU, RAM, I/O, transfer speed, ...                                                     |
|                                                                          | Technical logs               |                            | For application usage and for some data usage cases, application and database logs will give information on what is being done with the data/application.                                                  |
| Log and monitor the usage of a Simpl-Open agent (of its components) for the purposes of audit and troubleshooting. | Technical logs               |                            | All types of technical logs are relevant for troubleshooting purposes and some may also be relevant for audit.                                                                                              |
|                                                                          | Business logs                |                            | A business log is generated for each incoming and outgoing operation at the boundaries of the agent (communication towards Tier 1 or Tier 2 users).                                                        |
|                                                                          |                              | Infrastructure metrics      | Infrastructure metrics generated by the deployed components of the agent (CPU, RAM, Disk, ...).                                                                                                            |
| Monitor the health of the Simpl-Open agent.                              |                              | Health check                | Health is not logged but only monitored (the monitoring queries each technical component in real time to get its health status).

**Business Logging & Monitoring**

Business logs are generated for each type of operation on the Simpl-Open agent:
1.  For synchronous operations:
    1.  Request;
    1.  Response.
1.  For asynchronous operations:
    1.  Request;
    1.  ACK of the request;
    1.  Callback;
    1.  ACK of the callback.

Business logs are generated in 2 places (in 2 different Elastic indexes):
1. The Tier 1 API Gateway for Human to Machine interactions;
1. The tier 2 API Gateway for M2M interactions.

Business logs contain the following fields:
1. **Timestamp** - Date and time at which the log was created;
1. **Origin** - Reference to the end-user (Tier I) or Simpl-Open agent (Tier II) that initiates the HTTP call;
1. **Destination** - Reference to the end-user (Tier I) or Simpl-Open agent (Tier II) which is targeted by the HTTP call;
1. **Business Operations** - Reference to the operation that is triggered (List to be defined);
5. **Message type** - For both sync and async transactions, 4 types: request, request ACK, response, response ACK;
1. **Correlation ID** - ID automatically generated by the first request in a transaction and is reused by the response and ACKs to correlate between messages that are part of the same transaction.

Business operations reference list:

| Business Process | Step in BP | Business Operation                                                                                              | Technical API call/response                                                                                                 |
|------------------|------------|----------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| BP 03A           | 1          | Submission of an onboarding request by a provider or consumer.                                                  | POST /public/onboarding-api/onboarding-request                                                                              |
| BP 03A           | 3 - Yes    | Approval of an onboarding request by the Governance Authority.                                                  | POST /private/onboarding-api/onboarding-request/*/approve                                                                   |
| BP 03A           | 3 - No     | Rejection of an onboarding request by the Governance Authority.                                                 | POST /private/onboarding-api/onboarding-request/*/reject                                                                    |
| BP 03A           | 10 - Yes   | Confirmation of successful onboarding of a provider or consumer.                                                | POST /private/onboarding-api/onboarding-request/*/approve                                                                   |
| BP 03A           | 10 - No    | Confirmation of failed onboarding of a provider or consumer.                                                    | POST /private/onboarding-api/onboarding-request/*/reject                                                                    |
| BP 05            | 4          | Submission of a self-description to the catalogue by a provider.                                                | POST /api/sd/enrichAndValidate<br>POST /api/sd/publish                                                                      |
| BP 05            | 12 & 17    | Publication of a self-description to the catalogue by the Governance Authority                                  |                                                                                                                             |
| BP 06            | 1          | Search in the catalogue.                                                                                        | POST /api/search/v1/quick<br>POST /api/search/v1/advanced                                                                   |
| BP 07            | 1          | Submission of a contract request by a consumer to a provider.                                                   | POST /contractnegotiations                                                                                                  |
| BP 07            |            | Submission of a contract offer by a provider to a consumer.                                                     | N/A                                                                                                                         |
| BP 07            |            | Acceptance of a contract offer by a consumer to a provider.                                                     | N/A                                                                                                                         |
| BP 07            | 5          | Submission of a contract agreement by a provider to a consumer.                                                 | POST /contract/v1/credentials/agreements/{contractAgreementId}/definitions/{contractDefinitionId}                           |
| BP 07            | 10         | Verification of a contract agreement by a consumer to a provider.                                               | POST /contractnegotiation/v1/signed/{contractAgreementId}/{signed}<br>POST /contract/v1/credentials/agreements/{contractAgreementId}/definitions/{contractDefinitionId} |
| BP 08            | 1          | Submission of an infrastructure resource request by a consumer.                                                 | POST contract-consumption/transfer/start                                                                                    |
| BP 08            | 5          | Completion of an infrastructure resource deployment by a provider.                                              | POST infrastructure/scripts/trigger                                                                                         |
| BP 09A           | 1          | Submission of a request to transfer a data resource.                                                            | POST contract-consumption/transfer/start                                                                                    |
| BP 09A           | 6          | Completion of a data resource transfer by a provider.                                                           | POST contract-consumption/transfer/status/{id}                                                                              |
| BP 09B           | 1          | Submission of a request to load data/application on a provider infrastructure by a consumer.                    | POST contract-consumption/transfer/start                                                                                    |
| BP 09B           | 8          | Confirmation of a data/application resource deployment.                                                          | POST contract-consumption/transfer/status/{id}                                                                              |

Next to this predefined list of business operations, Simpl logs all incoming and outgoing requests between agents.

**Technical implementation**

Routes and ABAC/RBAC rules are loaded in the API Gateways through YAML files.

A separate configuration YAML file that maps routes and specific parameters (e.g. HTTP 200 response code) will be created. For MVP, static configuration will be used. After MVP it is aimed to support hot config changes.

##### Resource Consumption Logging & Monitoring

Consumption of a resource (infrastructure/data/application) is logged and monitored for 2 main use cases : 
- Policy enforcement;
- Billing.

The following (sub-)processes are considered:
1.  Data Consumption
    1.  Direct access to the dataset (BP 09A);
    1.  Data is accessible from an infrastructure tenant (BP TBD - possibly extension of 09A);
    1.  Data is accessible through a built-in application deployed on the infrastructure tenant (BP 09B);
1.  Infrastructure Consumption (BP 08).

For each of these scenarios, below Data Usage and Infrastructure Usage sections depict the applicable types of usage policy (which also drives billing) and how consumption can be monitored for each of them.

###### Data Usage

Direct access to the dataset

In this scenario, the data is shared directly between the provider and the consumer (outside of Simpl-Open) and as such no usage policy can be enforced (only "legal enforcement" possible). It corresponds to the "allow usage of data" and "use data and delete afterwards" policies.

This also implies that billing always happens as a one-time payment, upfront of the consumption (possible extension to BP 07). There is thus nothing that the Simpl-Open agent can log or monitor during consumption.

Data is accessible from an infrastructure tenant

In this scenario, the data provider shared the data on an infrastructure tenant provisioned by an infrastructure provider. 2 types of usage policies are considered, which can be technically enforced and billed:

1.  Based on the number of usages (e.g. access the data 3 times)
1.  Based on the duration (e.g. access the data for 7 days)

In both cases, policy enforcement and billing can be performed based on the logs from the storage.

> <img src="./media/image14.png" /> Architecture assumptions:
> - It is assumed that VMs and containers always have an attached storage;
> - It is assumed that Simpl-Open only supports natively S3-compliant storage but is extensible to support other storages (offering an API).

The logs (e.g. storage, bandwidth) are collected over HTTP through the S3 logging API ([Object Storage: Standardising on the S3 API - Architecting IT](https://www.architecting.it/blog/object-storage-standardising-on-the-s3-api/)).

> <img src="./media/image14.png" /> The exact list of logs that will be collected by Simpl-Open and the mechanism to collect these logs are still to be defined based on what is offered by the S3 logging API.

Data is accessible through a built-in application deployed on the infrastructure tenant

In this scenario, the data provider gives the consumer access to an application that offers restricted viewing (such as read only) or processing capabilities over the data resource. Only Scenario 1 is considered (a stand-alone application will be deployed on a dedicated infrastructure resource per consumer).

1 type of usage policy is considered, which can be technically enforced and billed:
1. Based on duration (e.g. access the data for 7 days)

> <img src="./media/image14.png" /> Architecture assumptions:
> - It is assumed that the application is always deployed and terminated together with the infrastructure resource as part of the deployment script;
> - It is assumed that Simpl-Open only supports native applications deployed on Kubernetes but is extensible to support other platforms (offering an API).

In this case, monitoring the status of the underlying infrastructure resource is sufficient. To do so, the following 2 options exist:
1. Collecting log files from the infra resource;
1. Collecting logs from the infrastructure provider API.

The first option could be more restrictive as it requires access to the infrastructure resource itself.

Simpl-Open therefore implements option 2 and collects logs through the kube-api exposed by the infrastructure provider.

###### Infrastructure Usage

2 types of usage policies are considered, which can be technically enforced and billed:
1. Based on duration (e.g. access to a VM for 7 days);
1. Based on resource utilisation (e.g. CPU, RAM, storage, bandwidth).

In the first case, monitoring the status of the infrastructure resource is sufficient and in the second case, it requires access to infrastructure metrics of the resource.

> <img src="./media/image14.png" /> Architecture assumptions:
> - It is assumed that Simpl-Open only supports natively:
>   - S3-compliant storage
>   - Kubernetes containers platform
>   - VMWare virtual machines
>
>   but is extensible to support other platforms (offering an API).

Both the status of the resource and infrastructure metrics can be collected through the infrastructure provider APIs:
- S3 API for storage;
- kube-api for containers;
- VMWare API for VMs.

> <img src="./media/image14.png" /> The exact list of logs/metrics that will be collected by Simpl-Open and the mechanism to collect these logs are still to be defined based on what is offered by the APIs.

**Reporting**

> <img src="./media/image14.png" /> This section is only a placeholder for capabilities falling behind the scope of the MVP (December 2024) and will be completed at a later time.

# Simpl-Open Security Architecture

## Introduction and Perimeter of Intervention

The scope of Simpl-Open's security is limited to its role as an agent that facilitates communication between participants (nodes). An example of a typical end-to-end (E2E) flow is outlined below:

1. A Consumer decides to access a dataset managed by a Data Provider.
    - The Data Provider ensures the security of its dataset and compliance with the applicable regulations, at the time of its creation.
    - Only a portion of the dataset may be made available for sharing.
    - Simpl-Open does not oversee the control of datasets, which remain entirely under the ownership and management of the Data Provider.
1.  A Consumer reserves an infrastructure tenant from an Infrastructure Provider.
    - This tenant is a Platform-as-a-Service (PaaS) environment derived from Infrastructure-as-a-Service (IaaS) and PaaS services provided by the Infrastructure Provider.
    - Both the Data Provider and the Consumer can access this dedicated tenant.
1.  Data is transferred from a Data Provider to a Provider's infrastructure (dedicated tenant) using the Simpl-Open Agent, which manages:
    1.  Contract Establishment between consumer and provider's organisations.
    1.  Secure Communication: Ensuring safe data transfer from the provider (source) organisation to the consumer (target) organisation.
    1.  Access Control: Granting tenant access to authorised personnel only.

This typical end-to-end flow is presented on the following figure.

<span id="_bookmark26"
class="anchor"></span><img src="./media/image145.png" />

Simpl-Open functions as middleware, managing Agent-to-Agent communication flows without storing any datasets. As the primary decision-makers in data processing, legal and security responsibilities regarding the data rest solely with the participants (Data Controllers). This includes their obligations to comply with legal and regulatory requirements for both data usage and provision.

As Simpl-Open is a distributed System, the classical end-to-end responsibilities (such as security, operations etc.) are segmented as follows:

- **Network** responsibility: facilitates the pure exchange of information through a network of Simpl-Open agents (i.e. deployment of Simpl-Open).
- **Local Node** responsibility: each participant (node) is accountable for managing its datasets, applications, infrastructure, and workstation in compliance with its local regulations.

This segmentation of responsibilities is depicted on the following figure.

<img src="./media/image146.png" />

The overall security of a Data Space is the result of contributions from multiple actors, with their respective responsibilities, structured as follows:

1. **Governance Authority**: orchestrates the security framework across all participants.
1. **Every Participant**: Each participant is required to have local IT security plans and implement measures for their personnel, IT systems, and local deployment of the Simpl-Open agent.
1. **Deployment of Simpl-Open network**: provides security capabilities to ensure a robust protection for the node-to-node communication.
1. **Simpl-Open agent**: Each agent includes features to comply with the Simpl-Open IT Security Plan, ensuring alignment with the product’s security requirements.
1. **Simpl-Open development**: The development process adheres to stringent security measures, ensuring the product is resilient against potential threats.

This section focuses exclusively on the architecture of Simpl-Open as a product.

Separate architecture documents will be created for each deployment of Simpl-Open, including IT security plans tailored to specific Data Spaces and detailing the responsibilities assigned to each participant.

## DevSecOps Security Architecture related aspects

Several aspects of Security have been implemented specifically into the "[DevSecOps Approach](https://confluence.simplprogramme.eu/display/SIMPL/DevSecOps%2BApproach)" section of the Architecture document, on those areas:

<table>
<thead>
<tr class="header">
<th>
<p><strong>Domain</strong></p>
</th>
<th>
<p><strong>Confluence Reference</strong></p>
</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p>User Managem ent</p>
</td>
<td>
<p><img src="./media/image147.jpeg" /></p>
<p>Audit process (WIP)</p>
</td>
</tr>
<tr class="header">
<th></th>
<th>
<p><img src="./media/image148.jpeg" /></p>
</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>
<p>OVH</p>
<p>audit trails</p>
</td>
<td>
<p>OVH <a href="https://www.ovhcloud.com/en/logs-data-platform/">Log Data Platform</a> service is used for K8s audit logs management.</p>
</td>
</tr>
<tr class="even">
<td>
<p>Security testing (SAST, SCA, DAST)</p>
</td>
<td>
<p>SAST, DAST and SCA are implemented as part of the DevSecOps pipelines, as described in the DevSecOps Approach section.</p>
</td>
</tr>
<tr class="odd">
<td>
<p>Backup and restore</p>
</td>
<td>
<p>Cluster backups are made using <a href="https://velero.io/">Velero</a>.</p>
</td>
</tr>
</tbody>
</table>

These part covers the aspect related to the "Production of Simpl-Open" as SW product.

## Simpl-Open (Product) Security Architecture

The following tables present the features that have already been introduced as part of the security architecture of Simpl-Open.

These features were identified consequently to other business features described in SC1 Annex 1 or were implemented based on standard best practices in application architecture.

> <img src="./media/image14.png" /> In future version of the architecture document (2025/Q2 and Q4), each relevant section could be updated to highlight how the security controls are implemented in Simpl-Open. This could be in the shape of a dedicated security related paragraph in the respective sections, describing the specific security control implementation.

### Functional Security

The following table presents the features that have been analysed and designed to address the security aspects listed below.

| ID  | Domain                   | Node                          | Feature                                                                                  | Section of document                                                                                                                 |
|-----|--------------------------|-------------------------------|------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| 1   | Tier 1 Access Control    | All                           | RBAC (Role Based Access Control)                                                         | Simpl-Open Technology Architecture > Detailed Technical Specifications > Identification, Authentication & Authorisation             |
| 2   | Tier 2 Access Control    | Governance Authority (Management) | ABAC (Attribute Based Access Control)                                                    | Simpl-Open Technology Architecture > Detailed Technical Specifications > Identification, Authentication & Authorisation             |
| 3   | Local Directory System   | All                           | Tier 1 Authentication Provider (OpenID Connect)<br><br>User & Roles                      | Simpl-Open Technology Architecture > Detailed Technical Specifications > Identification, Authentication & Authorisation             |
| 4   | Tier 1 Authorisation     | All                           | Authorisation Tier 1                                                                     | Simpl-Open Technology Architecture > Detailed Technical Specifications > Identification, Authentication & Authorisation             |
| 5   | Tier 2 Authorisation     | Governance Authority          | Authorisation Tier 2                                                                     | Simpl-Open Technology Architecture > Detailed Technical Specifications > Identification, Authentication & Authorisation             |
| 6   | Tier 1 Authentication    | All                           | Tier 1 Authentication Provider (OpenID Connect)                                          | Simpl-Open Technology Architecture > Detailed Technical Specifications > Identification, Authentication & Authorisation             |
| 7   | Tier 2 Authentication    | Governance Authority          | Identity Provider Federation<br><br>Security Attribute Provider                          | Simpl-Open Technology Architecture > Detailed Technical Specifications > Identification, Authentication & Authorisation             |
| 8   | Tier 2 Authentication    | All                           | Tier 2 Authentication Provider                                                           | Simpl-Open Technology Architecture > Detailed Technical Specifications > Identification, Authentication & Authorisation             |
| 9   | Communication            | All                           | Encryption Integrity<br>Authentication                                                   | Simpl-Open High Level Overview > Data Space Concepts (see "Data Space Participant: Tier I and Tier II")                             |
| 10  | Logging                  | All                           | Logging<br>Monitoring Reporting                                                          | Simpl-Open Technology Architecture > Detailed Technical Specifications > Logging, Monitoring & Reporting                            |

### Technical Security

Technical security includes deployment aspects of the open-source technology components, which are outlined below. These have been implemented based on general secure development guidelines and standard security architecture patterns.

| ID  | Domain                  | Node                   | Components                                                                                      | Section of document                                                                                                  |
|-----|-------------------------|------------------------|-------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| 1   | Local Directory System  | All                    | Keycloak federated with any Local IDP<br><br>User & Roles microservice                          | Simpl-Open Technology Architecture > Technology Components Views > TCV - Domain 1<br>- Onboarding & IAA              |
| 2   | Tier 1 Authorisation    | All                    | Spring Cloud Gateway                                                                            | Simpl-Open Technology Architecture > Technology Components Views > TCV - Domain 1<br>- Onboarding & IAA              |
| 3   | Tier 2 Authorisation    | Governance Authority   | Spring Cloud Gateway                                                                            | Simpl-Open Technology Architecture > Technology Components Views > TCV - Domain 1<br>- Onboarding & IAA              |
| 4   | Tier 1 Authentication   | All                    | Keycloak                                                                                        | Simpl-Open Technology Architecture > Technology Components Views > TCV - Domain 1<br>- Onboarding & IAA              |
| 5   | Tier 2 Authentication   | Governance Authority   | EJBCA<br><br>Security Attribute Provider microservice                                           | Simpl-Open Technology Architecture > Technology Components Views > TCV - Domain 1<br>- Onboarding & IAA              |
| 6   | Tier 2 Authentication   | All                    | Tier 2 Authentication Provider microservice                                                     | Simpl-Open Technology Architecture > Technology Components Views > TCV - Domain 1<br>- Onboarding & IAA              |
| 7   | Logging                 | All                    | Monitoring Service (ELK)                                                                        | Simpl-Open Technology Architecture > Technology Components Views > TCV - Domain 3<br>- Management/Operation of Data Space |

### Deployment Consideration

Next to the above features implemented as part of the Simpl-Open product, every participant should consider the following typical infrastructure deployment practices (outside of Simpl-Open scope), including technical security / hardening features, such as:

- DMZ protected access and Network Security of the DMZ (DDoS or any other attack), IDS, FW, VPN
- 2-3 tiers deployment view (Via Container Security or VMs/Network Security)
    - API Gateway / Front End Layer\
    - Backend Services
    - Secure Interface towards each Node Applications/Data Sources
    
These recommended measures are depicted on the following figure:

<img src="./media/image149.png" />

### Agent-to-Agent Communication - Details

This section describes the handshake process to establish a secured mTLS connection with another agent.

#### Initial version (MVP release)

The initial version of the handshake process is designed to assume that, the called endpoint belongs to another Simpl-Open agent (is secured by its Tier 2 Authorisation Gateway) and for this reason is triggered in any HTTP call performed by the **mTLS HTTP Client** (the only option for the MVP) to try to establish a [mTLS](https://en.wikipedia.org/wiki/Mutual_authentication#mTLS) connection. However, if the target endpoint does not belong to a Simpl-Open agent, the communication fallback to standard HTTPS (TLS)

Handshake process steps:
1. The caller mTLS client uses the Tier 2 Authentication Provider to retrieve a valid Ephemeral Proof
   1.  if it already exists, from the agent cache.
   1.  if not present in the cache, a new proof is then requested from the Authority and stored in the cache for subsequent calls until it expires.
1. The caller agent performs an mTLS authentication
   1.  the caller agent performs always a credential check (OCSP request) to the Authority Identity Provider.
   1.  the called agent Tier 2 Authentication Gateway performs a credential check (OCSP request) to the Authority Identity Provider only if no validated proof associated with the credential's public key is found in his cache.
1. The caller agent always sends the ephemeral proof to be validated
   1.  the called agent checks the cache to see if the proof was already validated (if true step 3.b is not performed).
   1.  the proof is validated and stored in the cache with a TTL (Time To Live) calculated according to its expiration time.
1. Call the endpoint
   1.  after that ABAC policies are enforced and passed, and the request is processed.

<img src="./media/image150.jpeg" />

#### Enhanced version

The enhanced version of the handshake process is designed to discover if the called endpoint belongs to another Simpl-Open agent (is secured by its Tier 2 Authorisation Gateway) and only in this case an attempt to establish a [mTLS](https://en.wikipedia.org/wiki/Mutual_authentication#mTLS) connection is done. Anyway, if the target endpoint does not belong to a Simpl-Open Agent the communication fallback to standard HTTPS (TLS), the main optimisations done are:
- No mTLS authentication is done for non-Simpl-Open endpoints
- Only one credential check per called agent per proof is performed 
- No multiple exchanges of the proof that are already exchanged
- Extended Ephemeral Proof Validation(issuance and expiration time are checked to be valid by all agents) 

Handshake process steps:
1.  The caller agent mTLS client (client/transparent proxy/any other implementation) uses the Tier 2 Authentication Provider to retrieve a valid Ephemeral Proof and its HASH
    1.  if it already exists, from the agent cache
    1.  if not present in the cache a new proof is then requested from the Authority and stored in the cache for subsequent calls until it expires.
1.  The caller agent performs a preflight call (HTTP OPTION) to the Called T2 preflight endpoint using the proof HASH as query string param, to notify which proof will be used:
    1.  If the called agent retrieves the proof return a **200 - OK HTTP** status code otherwise a **204 - No Content** that means that the proof needs to be validated (all other statuses means that the called endpoint doesn't belong to another agent and the handshake is stopped)
1.  The caller agent performs an mTLS authentication
    1.  the caller agent tries to retrieve the credential check response associated with the received credential's public key from the cache
    1.  if no credential check response is found in the cache, the caller agent performs a credential check request (OCSP) to the Authority Identity Provider and stores it in the cache with a specified TTL
    1.  the called agent Tier 2 Authentication Gateway tries to retrieve the credential check response associated with the received credential's public key from the cache
    1.  if no credential check response is found in the cache, the called agent Tier 2 Authentication Gateway performs a credential check request (OCSP) to the Authority Identity Provider and stores it in the cache with a specified TTL
1.  only if a **204 - No Content** status code was received in step 2 then the caller agent sends the ephemeral proof to be validated:
    1.  the proof is validated and stored in the cache with a TTL calculated according to its expiration time(and not greater than a specified MaxTTL parameter)
1.  Call the endpoint
    1.  after that ABAC policies are enforced and passed, and the request is processed

<span id="_bookmark29" > class="anchor"></span><img src="./media/image151.jpeg" />

### Principles of Operations Security: Technical Accounts for Administration

The administration of the Simpl-Open agent requires technical accounts that are allowed to:
- Perform the first configuration of the agent
- Create the accounts for managing the operations of the agent components. A standard structure for these accounts will be proposed but this structure should be tailored to the business and technical organisation of each participant, where rights are assigned to roles, and roles are assigned to people.

# DevSecOps Approach

This section gives an overview of the architecture for the DevSecOps tools and environments for Simpl-Open. The following diagram is taken over from Specific Contract 1 - Terms of reference, which provides an overall view of the required DevSecOps approach completed with the relevant choices of tools/technologies in our implementation.

<img src="./media/image152.jpeg" />

## Overview

This architecture diagram below shows the main components of the DevSecOps toolchain used to comply with the above-mentioned approach for the development of Simpl-Open.

The central CI/CD pipeline to build and test the applications and components, as well as the code repositories, are on a GitLab instance on code.europe. eu.

OVH is used for the different Kubernetes clusters:
- Dedicated cluster with various namespaces for development;
- Dedicated cluster with various namespaces for integration;
- Dedicated cluster with various namespaces for end-to-end testing;
- Dedicated clusters for Keycloak identity management, GitLab Runners, DevSecOps tools and DevSecOps tool testing (staging env for DevSecOps tools).

Tickets, test cases and test reports are found in Jira, which is set up along with Xray for test management. The diagram reflects the current status of the toolchain, with planned elements shown shaded.

<img src="./media/image153.jpeg" />

## Planning and Design of Clusters

The DevSecOps team provides the infrastructure resources to the development teams. It is responsible for the setup of the Kubernetes clusters on OVH and the management of those.

The cluster "Dev-components" is set up as the development environment.  Each team gets isolated name space(s) to run their services.

To avoid vendor-lock-in, it is proposed to avoid using managed services on OVH like managed databases. This guarantees that the designed solution will also work on other cloud platforms without modifications needed.

The DevSecOps team manages the clusters via Rancher and provides access to the projects and namespaces only to the team members of the product streams.

The expected workload for each of the environments is estimated based on the input from the different development teams and used for initial cluster sizing.

The table below shows the different stages and what they are used for.

| Stage      | Purpose                                                                                                                                                                                                                                                      | Data                                                                                                                                                                                                                           | Operations Level Agreement | Target User Group (responsible for deployment)    | Release Management / Deployment Strategy (when relevant)        |
|------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------|---------------------------------------------------|-----------------------------------------------------------------|
| Dev        | The development stage is where new features and enhancements are developed and tested; Isolated Simpl product teams dev environments (optional: connected to feature branches); No involvement in commercial applications.                                   | Synthetic, manually created data per dev test to conduct functional testing of the individual product. (For further details see Test Plan.)                                             | n/a                       | Developers of consortia members, QA engineers for testing       | Dev versions, e.g. 0.0.4-snapshot. Daily and continuous builds and/or feature branch.           |
| Int        | The integration stage is dedicated to comprehensive testing of features and fixes before they are promoted to release branch; Used for functional testing of API endpoints and correct interaction between different components.                            | Synthetic, manually created data per dev test to conduct functional testing of individual product; May use sanitized production data. The sanitization process will ensure no sensitive information will be used.             | n/a                       | QA engineers for testing, release candidate versions            | Manual sync for release candidate.                              |
| Pre-Prod   | The pre-production stage serves as a pre-production environment where the validation of the system's end-to-end workflows (End-to-end testing) are taking place from user scenario point of view; Also responsible for all non-functional testing (load/stress testing, security testing by DAST). | Subset of production data or representative data to simulate the production environment accurately; Data will be sanitized or anonymized to protect sensitive information while preserving the integrity of the test.         | n/a                       | E2E testing team, stable release versions                       | Manual sync for released version. Aimed to automate as maturity grows. |

## Cluster Provisioning and Setup

### Environment Onboarding Process

If a Dev-Team needs a new environment for any stage, they need to create an issue in the following GitLab repo: Simpl/Operations/Environment- onboarding.

The DevSecOps team will create the environment with the default tool stack and grant access to it afterwards.

Process Description:
1. Create project in Rancher in the desired cluster (dev, int, …);
1. Deploy default toolstack (ingress etc.);
1. Create project in Argo CD;
1. Grant access to Rancher project and Argo CD project.

## Security and Access Control

The following best practices are used to secure the environments.

### Access Management

Access is granted / revoked based on the process described below.

<img src="./media/image154.jpeg" />

**Definition of Basic roles (as tracked in PMO master list)**
| User role name       | Description                                                                                   |
|----------------------|-----------------------------------------------------------------------------------------------|
| ADMIN                | Role for the operation of the DevSecOps toolchain                                             |
| PSO/ EC              | Members of PSO accessing the DevSecOps toolchain for quality assurance purposes               |
| DEVELOPER            | Developers who will use the DevOps pipeline for development activities                        |
| LEAD DEVELOPER       | Developer with code ownership and elevated security privileges                                |
| DEVELOPER OPS        | Developers with elevated infrastructure privileges                                            |
| LEAD DEVELOPER OPS   | Developers with code ownership and elevated security + infrastructure privileges              |
| TESTER               | Testers who will take part in the testing of developed code                                   |

### Mapping of basic roles

This table shows the mapping between the basic roles and the internal roles within each tool.

| Basic Role         | code.europe.eu                                                                 | Argo CD                     | Rancher                     | Vault             | Fortify                     |
|--------------------|--------------------------------------------------------------------------------|-----------------------------|-----------------------------|-------------------|-----------------------------|
| **everyone on PMO master list**<br>(non-need for any specific DevSecOps role) | DEVELOPER on Simpl group level<br>(subject to self-registration) | n/a                         | n/a                         | n/a               | n/a                         |
| ADMIN              | MAINTAINER set manually for DevSecOps team                                     | ADMIN for Argo CD           | ADMIN                       | ADMIN             | Security Lead (Admin)       |
| PSO/EC             | DEVELOPER on Simpl group level<br>(subject to self-registration)               | READ-ONLY                   | READ-ONLY                   | DENY-ALL          | n/a                         |
| DEVELOPER          | DEVELOPER on Simpl group level<br>(subject to self-registration)               | Project Member<br>(per project) | n/a                         | n/a               | Developer<br>(per application) |
| LEAD DEVELOPER     | DEVELOPER on Simpl group level<br>CODEOWNER in repository<br>(subject to self-registration) | Project Member<br>(per project) | n/a                         | n/a               | Lead Developer<br>(per application) |
| DEVELOPER OPS      | DEVELOPER on Simpl group level<br>(subject to self-registration)               | Project Member<br>(per project) | Project Member<br>(per project) | DEV<br>(per project) | Developer<br>(per application) |
| TESTER             | DEVELOPER on Simpl group level<br>(subject to self-registration)               | READ-ONLY                   | n/a                         | n/a               | Tester                      |

Keycloak is used as a central instance for user management and providing the login mechanisms for the different tools:

<img src="./media/image155.jpeg" />

### Security Checks

Application security scans will be done by Fortify on Demand (FoD).
The scope is the following:
- Static Application Security Test (SAST);
- Static Component Analysis (SCA);
- Container Scanning;
- Dynamic Application Security Test (DAST).

**SAST** (Static Application Security Testing) is a method of testing the source code of an application for security vulnerabilities without executing the application. It's a type of white-box testing that analyses the application's internal structures and logic on the code level for flaws that might lead to security risks and vulnerabilities.  Main advantages of using SAST:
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

- Purpose: The primary goal is to ensure that containers are free from known security vulnerabilities and adhere to organisational security policies.  This helps in maintaining the integrity, confidentiality and availability of applications running inside these containers.
- Components Scanned:
    - Base Images: Checking if the base images from which containers are built have any known vulnerabilities.
    - Dependencies: Examining all the software libraries and dependencies included within the image for vulnerabilities or outdated versions.
    - Configuration: Assessing the container's configuration files for potential security misconfigurations.

**WHEN:** *container scanning is performed in the development lifecycle at every branch and i every commit/merge*

**WHAT:** *the containers and images used are scanned*

**WHERE:** *during the development lifecycle*

**WHO:** *the pipeline is starting the analysis automatically*

**DAST** (Dynamic Application Security Testing) is a method used to identify security vulnerabilities in an application by analysing it during runtime. It simulates attacks on a running application, typically from an external perspective, to uncover vulnerabilities that can be exploited in real-world scenarios. Main advantages of using DAST:
- Identifies vulnerabilities of the Simpl software as an attacker would exploit them
- Finds issues related to application logic, runtime behaviour and server configuration.

**WHEN:** *at the end of the development lifecycle, after e2e
testing.*

**WHAT:** *DAST is performed on the Agents.*

**WHERE:** *DAST is performed in the pre-prod environment*

**WHO:** *the end2end team is responsible for configuring and running
the scans*

DAST is implemented using the WebInspect service of the Fortify online platform.

While SAST, SCA and Container Scanning are integrated into the component pipeline and used on the component level, DAST will be triggered manually after deployment of the integrated Simpl agent in the pre-prod environment and the completion of preparational steps.  This testing type may require a runtime of up to 2-3 days by Fortify.  Once the testing is complete the Fortify dashboard will provide an overview of the results. Similarly to SAST and SCA developers can review the identified issues and act on them as necessary.

### Kubernetes best practices

In order to set up a flexible and scalable environment for managing our containerised applications, Kubernetes has been identified as the best fit technology. The primary reasons for the choice are:
- vendor neutral platform;
- support of microservices infrastructure;
- autoscaling capabilities to handle growing and fluctuating workloads; - support for DevSecOps;
- support of multi-tenant environments;
- high availability.

Main features of Kubernetes:

- **Network Policies**: Defined network policies [network policies](https://kubernetes.io/docs/concepts/services-networking/network-policies/) to control traffic within the cluster; OVH provides a default set of policies. Inside the Kubernetes cluster ingress and egress isolation for pod level according to the specific needs of the cluster are used.
- **Secret Management**: Usage of Kubernetes Secrets and/or Vault to store sensitive data securely.  Secrets used in the pipeline are stored in an external tool like Vault;
- **Role-Based Access Control (RBAC)**: Implemented RBAC to manage access to cluster resources based on user roles; Keycloak groups are mapped to Rancher projects to ensure proper isolation of namespaces. User roles are mapped to Keycloak groups/roles.
- **Service Accounts**: Usage of Service Accounts to authenticate and authorise pods;
- **Image Scanning**: The integrity and security of container images are verified before deployment in the pipeline; This is done by using Trivy/Fortify triggered by the pipeline.
- **Regular Updates and Patching**: To keep the Kubernetes distribution and components up-to-date with the latest security patches regular updates are done. Since Kubernetes is a managed service, updates are made available by OVH. Admins regularly check update options and decide to stay with the current version or update.

## Continuous Deployment and GitOps

This section outlines the implementation of continuous deployment (CD) and GitOps in Simpl-Open using GitLab CI/CD, Helm Charts, Argo CD and multiple environments.

The goal is to automate the release management process, ensuring consistent and reliable deployments across various environments.

### Architecture

The architecture consists of:

1. **GitLab**: The source code is managed on the GitLab instance at [code.europa.eu](https://code.europa.eu/). There also the CI/CD pipeline is used;
1. **Helm Charts**: Package managers for Kubernetes applications;
1. **Argo CD**: A continuous deployment tool for automating the application release process for the development, integration and pre-prod environments
1. **Fleet Management**: A K8 concept and tool to centrally manage DevSecOps tools, agents, components on every cluster in the landscape.
1. **Multiple Environments**: The deployment is done in multiple environments.

### GitFlow

The project uses GitFlow, as a branching strategy for Git repositories designed to streamline collaboration and manage releases in software projects. GitFlow has become widely adopted in software development workflows, especially for projects with regular release cycles.

The advantages of the GitFlow approach:
- Clearly defines branches for development, features, releases and hotfixes;
- Makes it easier for teams to work on different features or issues simultaneously;
- Facilitates managing multiple releases and hotfixes.

Artefacts should be versioned according to the Semantic Versioning Concept. The GitFlow approach in Simpl is depicted in the following diagram:

<img src="./media/image156.jpeg" />

Explanation for the branches:

1.  **main**: The main branch, which represents the production-ready code;
2.  **develop**: The development branch, where new features are developed and tested;
3.  **feature/**\*: Feature branches for specific tasks or fixes;
4.  **release**: Release branch for release candidates;
5.  **hotfix**: Forked from tags of the main branch used for urgent fixes.

In GitLab (code.europa.eu) the main and develop branches are set up as protected. Merge to main can be initiated from develop, release and hotfix. Developers remove release and hotfix following the merge of the updated code to main. Develop is only allowed to merge code from feature/\* (for instance feature/SIMPL-1234). Developers remove the feature branch after merging to develop.

### CI/CD Pipeline

The pipeline is implemented using GitLab CI/CD. The are multiple steps included to ensure proper testing and security before the deployment:

<img src="./media/image157.jpeg" />

Pipeline features:

**Building the Code**: Compile the source code into executable binaries or artifacts;
**Perform Unit Testing**: Execute automated tests to verify individual components of the codebase for correctness;
**Create package for distribution**: Bundle the application into distributable formats like jar and publish to the GitLab artifacts;
**Perform Quality Testing with Sonar**: Perform static code analysis to identify code quality issues and technical debt;
**Build and Push Docker Image**: Create a Docker image from the application and push it to the GitLab Container registry;
**Perform Image Scan and produce SBOM**: Scan the Docker image for vulnerabilities and compliance issues using Trivy, list all dependencies created with Trivy and
Fortify;
**Perform SAST (Static Application Security Testing)/SCA (Software Composition Analysis)** : Analyse the source code for security vulnerabilities without executing the code using Fortify;
**SCA (Software Composition Analysis)**: Identify and analyse Open-Source components (dependencies scanning) for known vulnerabilities using Trivy for image scanning and Fortify for dependencies;
**Release reports, Java package and Helm Chart**: Update the version, package and release a Helm chart for Kubernetes deployments in the GitLab Package Registry;

Pipeline runs can be tracked on the UI of GitLab. Issues are indicated by the progress diagrams on the UI, details are provided by GitLab based on the logs of the failing jobs.

### Release Management

The release management process will be carried out on two distinct levels (App of Apps concept):
- Unitary Component development
- Agent Components (integration and pre-prod)

The following diagram shows the overall process: <img src="./media/image158.jpeg"t style="width:6.75764in;height:3.00687in" />

As shown in the diagram there are multiple stages with different environments:

1.  **Development Environment**: The development environment is where new features and enhancements are developed and tested on component level;
2.  **Integration Environment**: The integration environment is dedicated to integration activities and integration testing before they are promoted to pre-prod;
3.  **Pre-Prod Environment**: The pre-prod environment serves as an environment where features are integrated and tested together as a cohesive unit, end to end. This is where load testing is taking place.

A Production environment is not planned for Simpl-Open, just for Simpl-Labs and Simple-Live.

As an overall concept, the release management process is automated using GitLab CI/CD and Argo CD:

1. **Prepare a Release**: A new release version is created following the GitFlow approach on GitLab;
1. **Build and Test**: The extended pipeline stages run to validate the release quality, including E2E testing and extensive security scanning;
1. **Deploy**: Argo CD deploys the release to the target environment;
1. **Verify**: Verify the deployment by running tests and monitoring application logs.

### Helm Charts

Helm Charts are used to manage components and Kubernetes applications. Similarly, Helm Charts define the application on Agent level.

1.  **Chart Management**: Helm Charts are managed using GitLab CI/CD, allowing for automated updates and versioning;
1.  **Deployment**: Helm Charts are deployed to the target environment using Argo CD.

Component development teams release their component by a Helm Chart.  By the application of the App of Apps concept, on the Agent level (App) the individual components (Apps) are defined and managed. This is ensured by the configuration of Helm Charts in a hierarchical manner (Agent level configuration overwrites component level configuration).

Benefits of the App of Apps Concept:
- **Scalability**: Simplifies managing a large number of components in complex agents;
- **Centralised Management**: Enables a single point of control for all components;
- **Flexibility**: Supports managing components across multiple environments or clusters;
- **Modularity**: Each component remains independently manageable, facilitating updates and troubleshooting;
- **GitOps Alignment**: Integrates seamlessly with GitOps workflows for declarative management.

### Argo CD

Argo CD is used to automate the deployment process. It is deployed in each environment to support the release process.

1.  **Application Definition**: Define applications in Argo CD's configuration file (application.yaml);
2.  **Source Code Management**: Argo CD manage automatic deployments. Deployments happen based on the following triggers: by repo source code change, package registry change and manually. Dev team have the freedom to configure this for their components.
3.  **Deployment Strategies**: Choose deployment strategies for each application, such as rolling updates or blue-green deployments.

## Testing

The testing process is separated into different phases which are shown in the diagram below. The full test process is described in the testing document.

<img src="./media/image159.jpeg" />

## Monitoring and Logging

Monitoring and logging tools are used to track application performance and detect issues:

1. **Prometheus**: A monitoring tool that collects metrics from the environments/ tools and stores them in a timeseries database; Deployed as an agent on all clusters.
1. **Grafana**: A visualisation tool that displays dashboards based on Prometheus data. Centrally deployed on the DevSecOps-tools cluster
    as a central instance.
1. **Promtail**: will be deployed on the clusters as the agent to discover and gather logs.
1. **Loki**: will be deployed to centrally aggregate and manage collected logs.

Prometheus agents will be deployed to all Kubernetes clusters and connected to the central Prometheus instance (on the DevSecOps tool server) to consolidate metrics. Grafana, deployed on the DevSecOps cluster will use the data available for the Grafana central instance to visualise data.

Metrics data is retained for 1 month.

Currently, email based alerting mechanism is set up in Grafana to notify the operators for events configured in the tool. Further extension of the infrastructure will be done with the deployment of Promtail and Loki.

## Backup and restore

On the Kubernetes clusters Velero is used for backing up and restoring persistent volumes. The tool is deployed on the following clusters:

| Cluster               | Backup policy   |
|-----------------------|----------------|
| dev-components        | WEEKY, DAILY   |
| devint-agents         | WEEKY, DAILY   |
| devsecops-keycloak    | NONE           |
| devsecops-runners     | WEEKLY         |
| devsecops-tools       | WEEKY, DAILY   |
| devsecops-toolstest   | NONE           |
| preprod-agents        | WEEKY, DAILY   |

Backup is done for the specific Namespaces configured for the process.> Data restoration is carried out with the same tool.

## Deprovision of Environments

Deprovisioning refers to the process of removing or deleting resources that were initially provisioned. In this context, it involves removing the application from the Kubernetes clusters across different environments and deleting the infrastructure managed by Terraform.

For Simpl there are two steps for the deprovisioning: One for the application and the second for the overall infrastructure to shut down Simpl completely.

### Step 1: Application Deprovisioning

The application deployed via ArgoCD can be removed by deleting the relevant application resource. This can be achieved using the ArgoCD CLI or the ArgoCD API.

Please note that this process has to be repeated for every instance of the application running on different Kubernetes clusters within each environment.

### Step 2: Infrastructure Deprovisioning

Terraform maintains an up-to-date state file that reflects the current state of the infrastructure. To deprovision the infrastructure, it needs to be destroyed using Terraform.

Terraform offers the \`destroy\` command to delete the infrastructure which was deployed by Terraform. The command compares the state file to the current infrastructure and removes everything that exists.

The command has to be executed for each of the environments separately. This can be done exclusively by the admins of the DevSecOps team for each environment.

If the infrastructure including the DevSecOps-Tools-Cluster is destroyed, also the managed applications like Keycloak, Vault etc. are deleted. Any necessary data must be backed up before this process is started.

# Annexes

**Overall in charge [Unknown User (kristof.tkindt.external@atos.net)](https://confluence.simplprogramme.eu/display/~kristof.tkindt.external%40atos.net)**

## Annex 1 - Glossary of Terms

This section provides a comprehensive list of terms and definitions essential for understanding Simpl's terminology.

| Term                                   | Definition                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|---------------------------------------- |--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| (Simpl-Open) Agent                      | An agent is a deployed instance of Simpl-Open that serves as a local gateway towards the Data Space services.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Access Policy                           | Access policies are rules and conditions prepositioned as to how the provider wants to control the service. The access policy allows you to configure operations, permissions, access rules and selection rules that restrict/allow certain access to a service.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Applicant                               | An "applicant" refers to an entity that submits an application or request to join a Data Space. This term is typically used in contexts where a selection or approval process is in place. Applicants are at the initial stage of engagement with the Data Space, seeking approval or acceptance which is based on the criteria and procedures set by the Data Space Governance Authority.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Application Catalogue                   | Application providers publish their service descriptions to the application catalogue which can be queried and discovered by consumers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Authentication provider federation      | An Authentication Provider Federation is a collaborative arrangement between multiple authentication providers that enables users to authenticate seamlessly across different systems, organisations, or services using a unified and interoperable framework. This federation facilitates the sharing of authentication credentials and ensures a consistent and secure authentication experience across various platforms.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Capability                              | Capability refers to the inherent power, capacity, or potential of the Data Space to perform specific tasks or achieve certain outcomes. This could involve the ability to integrate, analyse and share data across different systems, the capacity to handle large volumes of data, or the potential to support complex data-driven processes.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| Catalogue                               | The catalogues enable the discovery of services within the Data Space.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Consent                                 | ‘Consent’ of the data subject means any freely given, specific, informed and unambiguous indication of the data subject's wishes by which he or she, by a statement or by a clear affirmative action, signifies agreement to the processing of personal data relating to him or her; (GDPR Art. 4(11)).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| Contract Offering                       | A contract offering is a promise made by the Provider to the Consumer (the offeree) to provide a service under certain conditions, quality KPI for a certain agreed price. Such an offering could, for example, consist of: SLA Agreement that guarantees the quality of service; A License agreement on which terms and conditions the service can be consumed; A Billing schema on how the service is invoiced and the pricing.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| CRUD interface                          | A set of backend API and fronted UIs that realise the Create, Read, Update and Delete operations on a specific entity.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Data access policy                      | A data policy defined by the data rights holder for the access of their shared data in a Data Space. Explanatory text: A data access policy that provides operational guidance to a data provider for deciding whether to process or reject a request for providing access to specific data. Data access policies are created and maintained by the data rights holders.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Data Catalogue                          | Data providers publish their service descriptions to the data catalogue which can be queried and discovered by consumers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Data policy                             | A set of rules, working instructions, preferences and other guidance to ensure that data is obtained, stored, retrieved and manipulated consistently with the standards set by the governance framework or data rights holders. Explanatory text: Data policies govern aspects of data management within or between Data Spaces, such as access, usage, security and hosting.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Data Space                              | A distributed system defined by a governance framework that enables secure and trustworthy data, application and infrastructure transactions between participants while supporting trust and sovereignty. A Data Space is implemented by one or more infrastructures and enables one or more use cases.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Data Space participant                  | A party that has committed to the governance framework of a particular Data Space and may have one or more roles in it.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| Data usage contract                     | An agreement between a data rights holder or data provider and a data recipient specifying the terms and conditions of a data exchange, which may refer to specific data policies. Explanatory text: The term data usage contract can also be used for usage contracts related to data services.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Digital signer role                     | Digital signer role is an extended role (in Tier 1) that identifies the end users who are able to digitally sign in on behalf of a participant.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| End user                                | An end user is either: a real person (human actor) that interacts with the Simpl-Open agent mostly through the UI; an IT system (machine actor) that interacts with the Simpl-Open agent through APIs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Feature                                 | A feature is a distinctive attribute or characteristic of the Data Space platform that contributes to its overall functionality. Features are specific aspects or components designed to provide particular services or tools to users, enhancing the user experience or enabling specific operations.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Functionality                           | Functionality refers to the range of operations and tasks that the Data Space is designed or expected to perform. It encompasses the practical uses and applications of the Data Space, ensuring that it serves its intended purpose effectively. Functionality includes both the basic operations (e.g., data storage, data querying) and more complex operations (e.g., automated data processing, real-time data analytics) that the Data Space may support.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Identity Attribute                      | Identity Attributes are the characteristics or values of a Simpl-Open agent (e.g. "Data Provider Publisher" or "Basic Access Level") involved in an access event. Identity Attributes are used to enforce ABAC (attributes-based access control) in the agent-to-agent communication (tier 2).                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Identity Authority (component)          | The identity authority is a potential module of the Governance Authority and is responsible for establishing, maintaining and verifying the identity of participants within that Data Space.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Identity provider federation            | An Identity Provider Federation is a collaborative arrangement between multiple identity providers that allows for the sharing and mutual recognition of user identities across different organisations, domains, or services. This federation enables users to use a single set of credentials to access multiple systems or services, thereby simplifying the authentication process and enhancing user convenience while maintaining security and trust.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| Infrastructure Catalogue                | Infrastructure providers publish their service descriptions to the infrastructure catalogue which can be queried and discovered by consumers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Onboarding request (request for onboarding) | An onboarding request is a formal application submitted by an entity (the applicant) to join a Data Space.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| Ontology                                | An ontology is a formalised and structured knowledge within a specific domain. It includes the concepts (also called the vocabulary) as well as the relationships between the concepts. For the use of the automatic validation, the ontology should be provided in an RDF Schema (RDFS) or Web Ontology Language (OWL) specifications.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Participant                             | A "participant" is an entity that has successfully passed the approval or acceptance in the application process and is now actively involved or engaged in the services offered by the applied Data Space. Participants are either governance authority, data providers, application providers, infrastructure providers or consumers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| Policy                                  | Policies define rules that Providers want to enforce in order to control the access and usage of their resources.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Quality Rules                           | Quality rules can be defined as a set of guidelines, standards, or criteria used to assess and ensure the quality of a self-description. Explanatory text: Data quality rules are a formal and structured definition of required quality of the resource description. These rules include assessing completeness, consistency, correctness and other quality aspects, e.g., defined in ISO 25012. The checks go beyond semantic conformance, such as identifying inconsistencies between data instances, detecting redundant information, or verifying data integrity. The data quality rules can be classified into mandatory rules and recommended rules. Mandatory rules need to be fulfilled completely for all instances, e.g., the creation date should never be after the update date. For the recommended rule it is possible to define a threshold on how many instances need to fulfil the rule, e.g., it is preferable to provide 4 keywords. |
| Representative                           | A "representative" refers to the human end user that takes actions on behalf of a participant, such as the: consumer, provider, or governance authority. The representative is special type of end user that represents the participant in the Data Space.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Resource description                     | Resource description refers to the metadata records that describe various resources, allowing identification, searchability, access management, preservation and prediction of resource behaviour. These resources can include data, applications, or infrastructure.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| Role Attribute                           | A role attribute refers to a specific property or characteristic assigned to a user role within a system. A role defines a set of permissions or access rights that a user has within the software and role attributes provide additional details or constraints that customise or refine these roles.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Schema                                   | A schema is a definition of the structure, format, and organisation of metadata. It comprises vocabularies, relationships among data objects and constraints for supporting resource description validation during creation and publishing.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              |
| Security attribute provider federation   | A Security Attribute Provider Federation is a collaborative network of multiple security attribute providers that enables the sharing and management of security-related attributes across different systems, organisations, or services. This federation facilitates a unified approach to attribute management, enhancing security, interoperability and user experience in various environments.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| Self-description (Technical term for 'resource description') | A metadata record that providers use to describe themselves, their data product offerings and the resources and services their data products are composed of. Explanatory text: The representation of these metadata must be comprehensible for the Data Space enabling services that manage self-descriptions through their lifecycle, as well as for data users and any software that assists them.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Semantic validation                      | Semantic validation involves verifying the data types and some constraints (like mandatory, cardinality, consistent with a vocabulary) for the different properties in the self-description. Example: Ensuring that a date of birth field contains a valid date that is in the past and not in the future.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Simpl-Open                               | Open-Source Smart Middleware Platform for Cloud-to-Edge Federations and Data Spaces.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
| Syntax validation                        | Syntax validation refers to the process of checking if the resource description conforms to the defined syntactical rules and formats. It ensures that the input is correctly structured according to the required grammar and patterns. Example: Ensuring that a JSON file is properly formatted with matching brackets and correct key-value pairs.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
| Usage Contract                            | A usage contract is the signed agreement between a provider and a consumer, that stipulates the type of services a provider offers to the consumer and includes the conditions and policies the service, provider and consumer needs to adhere to. The usage contract is formed and signed by both the Provider & Consumer during the contract negotiation process. The usage contract is afterwards used as an immutable credential by the Provider and the Consumer.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Usage Policy                              | Usage Policies are policies defined by the provider for the usage of their resource in a Data Space. The policies regulate the permissible actions and behaviours related to the utilisation of the accessed data/application/infrastructure. A usage policy defines what actions can be undertaken on a resource by what consumers and under what constraints.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Vocabulary Provider (component)           | The vocabulary provider defines the ontologies and vocabularies that are standardised in the Data Space.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |

1.[https://dssc.eu/space/Glossary/176553985/DSSC+Glossary+%7C+Version+2.0+%7C+September+2023](https://dssc.eu/space/Glossary/176553985/DSSC%2BGlossary%2B%7C%2BVersion%2B2.0%2B%7C%2BSeptember%2B2023)

## Annex 2 - Mapping between functional requirements and components

While L2 requirements are mapped to functional requirements through the use of components in Jira, the table below provides an extract from this mapping.

| Requirement ID | Summary                                                                                          | Component/s                                                                                                 |
|----------------|--------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| SIMPL-6122     | Data Visualization                                                                               | Data Transfer, Infrastructure Management                                                                    |
| SIMPL-6109     | Access policy enforcement                                                                        | EDC Connector                                                                                               |
| SIMPL-6100     | Requesting an infrastructure resource                                                            | Infrastructure Management                                                                                   |
| SIMPL-5396     | Request a data resource                                                                          | Data Space Connector, Data Transfer                                                                         |
| SIMPL-4889     | Publishing self-description                                                                      | Federated Catalogue, Resource Offering Editor                                                               |
| SIMPL-4497     | Returning query results                                                                          | Federated Catalogue, Search                                                                                 |
| SIMPL-4495     | Filter search result based on access policy                                                      | Federated Catalogue, Search                                                                                 |
| SIMPL-4422     | Monitoring Simpl-Open agent infrastructure technical logs                                        | Observability                                                                                               |
| SIMPL-4417     | Automated deployment of Simpl-Open pre-configured monitoring dashboard                           | Observability                                                                                               |
| SIMPL-3995     | Define the onboarding process documentation                                                      | Onboarding                                                                                                  |
| SIMPL-3886     | Monitoring Simpl business logs                                                                   | Observability                                                                                               |
| SIMPL-3381     | The Usage Contract Agreement stored in machine readable format                                   | Contract Management                                                                                         |
| SIMPL-3370     | Usage contract signature                                                                         | Contract Management                                                                                         |
| SIMPL-3363     | Contract negotiation protocol                                                                    | Contract Management, Data Space Connector                                                                   |
| SIMPL-2949     | Simpl shall log all business actions in the central logs repository                              | Observability                                                                                               |
| SIMPL-2946     | Log Simpl agent infrastructure metrics                                                           | Observability                                                                                               |
| SIMPL-2945     | Store technical logs of the infrastructure on which Simpl-Open is deployed in a log repository   | Observability                                                                                               |
| SIMPL-2941     | Simpl shall store technical logs of agent (software) components in a log repository              | Observability                                                                                               |
| SIMPL-2921     | Monitoring Simpl-Open agent infrastructure metrics                                               | Observability                                                                                               |
| SIMPL-2916     | Pre-configured monitoring dashboard                                                              | Observability                                                                                               |
| SIMPL-1789     | Integration with Cloud APIs through Crossplane                                                   | Infrastructure Management                                                                                   |
| SIMPL-1784     | Data sharing                                                                                     | Data Space Connector, Data Transfer                                                                         |
| SIMPL-1748     | End user authentication process - api                                                            | IAA                                                                                                         |
| SIMPL-1745     | Roles management operations                                                                      | IAA                                                                                                         |
| SIMPL-1739     | Triggering Mechanism                                                                             | Data Space Connector, Federated Catalogue, Infrastructure Management                                        |
| SIMPL-1738     | Infrastructure Specific Features                                                                 | Infrastructure Management                                                                                   |
| SIMPL-1734     | Advance search - Search parameters compliant with constraints and vocabularies                   | Schema Management, Search, Vocabulary Management                                                            |
| SIMPL-1720     | Search Results Limitation                                                                        | Search                                                                                                      |
| SIMPL-1719     | Advanced Search                                                                                  | Federated Catalogue, Search                                                                                 |
| SIMPL-1715     | Access policy definition                                                                         | Resource Offering Editor                                                                                    |
| SIMPL-1705     | Uploading self-description                                                                       | Federated Catalogue, Resource Offering Editor                                                               |
| SIMPL-1704     | Creating self-description                                                                        | Resource Offering Editor                                                                                    |
| SIMPL-1699     | Syntax Validation                                                                                | Federated Catalogue, Resource Offering Editor, Schema Management                                            |
| SIMPL-1698     | Validation of a resource description - feedback to the provider                                  | Federated Catalogue, Resource Offering Editor, Schema Management                                            |
| SIMPL-1696     | Mandatory quality rules                                                                          | Federated Catalogue                                                                                         |
| SIMPL-1689     | Users and roles configuration                                                                    | Onboarding, IAA                                                                                            |
| SIMPL-1687     | Credentials installation and review - status and information                                     | Onboarding, IAA                                                                                            |
| SIMPL-1686     | Credentials installation and review - services                                                   | Onboarding, IAA                                                                                            |
| SIMPL-1684     | Credential request - tracking by participant                                                     | Onboarding, IAA                                                                                            |
| SIMPL-1683     | Credential creation                                                                              | Onboarding, IAA                                                                                            |
| SIMPL-1682     | Create credential request                                                                        | Onboarding, IAA                                                                                            |
| SIMPL-1681     | Attribute selection                                                                              | Onboarding, IAA                                                                                            |
| SIMPL-1679     | Onboarding requests - rejection support                                                          | Onboarding, IAA                                                                                            |
| SIMPL-1677     | Onboarding requests - manual approval support                                                    | Onboarding, IAA                                                                                            |
| SIMPL-1676     | Onboarding requests - verification support                                                       | Onboarding, IAA                                                                                            |
| SIMPL-1674     | Onboarding request - tracking by applicant                                                       | Onboarding, IAA                                                                                            |
| SIMPL-1673     | Register onboarding application                                                                  | Onboarding                                                                                                  |
| SIMPL-1672     | View the onboarding process documentation and initiate the onboarding                            | Onboarding                                                                                                  |
| SIMPL-1654     | Participants detail operations - services                                                        | Onboarding, IAA                                                                                            |
| SIMPL-1653     | Participants detail operations - workflow                                                        | Onboarding, IAA                                                                                            |
| SIMPL-1650     | Participants list                                                                                | IAA                                                                                                         |
| SIMPL-1616     | Authentication between participant agents                                                        | IAA                                                                                                         |
| SIMPL-1615     | Ensure ABAC compliance                                                                           | IAA                                                                                                         |
| SIMPL-1614     | Controlling communication between participants                                                   | IAA                                                                                                         |
| SIMPL-1613     | Tier 2 attributes management - services                                                          | Onboarding, IAA                                                                                            |
| SIMPL-1612     | Tier 2 attributes management - workflow                                                          | IAA                                                                                                         |
| SIMPL-514      | Assign Contract Template                                                                         | Contract Management, Resource Offering Editor                                                               |
| SIMPL-503      | Access policy publication                                                                        | Resource Offering Editor                                                                                    |
| SIMPL-500      | Semantic Validation                                                                              | Federated Catalogue, Schema Management, Vocabulary Management                                               |
| SIMPL-469      | Quick Search                                                                                     | Federated Catalogue, Search                                                                                 |
| SIMPL-415      | Enforce usage policies                                                                           | Contract Management, Data Space Connector                                                                   |
| SIMPL-409      | Assign usage policy                                                                              | Resource Offering Editor                                                                                    |
| SIMPL-402      | Create usage policy                                                                              | Resource Offering Editor                                                                                    |

## Annex 3 - Non-Functional Requirements

This section provides an initial list of requirements stemming from the Simpl-Open tender specifications and which could drive elicitation of Simpl-Open non-functional requirements.

| Req ID    | Short Title                                 | Description                                                                                                                                                                                                                                                                                                                                                                  | Priority | Related architectural component(s)                  | Source                                                        | Baseline technologies                                             | Baseline component                        |
|-----------|---------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------|-----------------------------------------------------|---------------------------------------------------------------|-------------------------------------------------------------------|-------------------------------------------|
| CFN.001   | Interoperability with existing solutions     | Simpl shall provide the mechanisms to interoperate with existing solutions, such as the EOSC middleware functionalities, CEF BBs, specific Data Space solutions, and other artefacts.                                                                                                                                                | M        | Multiple                                            | Preparatory Study "Final Business Requirements" Framework Contract | API                                                               | New                                       |
| CFN.006   | Business continuity and disaster recovery    | Simpl shall offer the appropriate mechanisms to ensure its business continuity. Based on the monitored values of the status of the services where it is deployed, as well as the health of its components at all times, Simpl shall take the appropriate actions to provide (semi-automatic) self-healing mechanisms. In the event that automatic self-healing mechanisms cannot be launched, an alarm shall be raised. | M        | Orchestration                                       | Preparatory Study "Final Business Requirements"                  | AI techniques to detect anomalies and concept drifts. Decision Support Systems for the decision-making on the self-healing mechanisms are to be applied. | Orchestrator (Kubernetes, OpenNebula or similar) |
| CFN.009   | Infrastructure agnostic                     | Simpl shall be deployable on multiple types of deployment models (public, private, hybrid) and providers (e.g., OVH, hyperscalers, other providers).                                                                                                                                                                                 | M        | Distributed execution – Infrastructure management   | Preparatory Study "Final Business Requirements" Framework Contract | IaC (e.g., Ansible, Terraform)                                    | -                                         |
| CFN.020   | Encryption mechanisms                       | Simpl shall encrypt data at rest and data in motion following state of the art encryption protocols.                                                                                                                                                                                                                                 | M        | Security – Encryption                               | Preparatory study, "Final Business Requirements"                 | -                                                                 | -                                         |

## Annex 4 - Architecture Patterns

### Microservices Integration Patterns

The following diagram describes at a high-level how the different services of Simpl-Open integrate with each other within an agent but also between agents.

This architecture presents a combination of both API-driven and message-driven patterns.

To fulfil the specific requirements of Simpl-Open to have 2 tiers of IAA, 2 distinct API Gateways co-exist to handle cross-cutting concerns:

1.  The Tier I API Gateway is used to integrate and secure communications with the Tier I security provider from the participant and also with the User Interfaces (micro frontends) which are part of the agent itself;
1.  The Tier II API Gateway is used to integrate and secure communications with agents from other participants (or Governance Authority).

Both API Gateways will expose only synchronous HTTP endpoints to be called by their respective clients. When a request is received, the API Gateway will apply a set of filters which implement the so-called "cross-cutting concerns" (e.g. authorisation, service mesh, circuit breaker - to be further detailed later on). The last filter in the chain is a Proxy filter which redirects the request to the appropriate backend service which can handle it.

Backend services of 3 types exist:

1. Security related services which integrate synchronously over HTTP in a RESTful architecture;
1. Read-only services, which are aimed at providing a fast response to a frontend (which is blocked waiting for a response), that also integrate synchronously over HTTP in a RESTful architecture;
1. Data processing services, which modify the state of the system (typically Create/Update/Delete), that integrate asynchronously over a message broker and are divided into 2 parts:
    1. The Service Orchestrator receives the synchronous request from the API Gateway, publishes a message in the message broker (using the outbox pattern, see below section) and acknowledges the receipt of the request back to the API Gateway;
    1. The Service Processor consumes asynchronously messages from the message broker, processes them (potentially calling other services using the same asynchronous pattern) and publishes a response back to the message broker for consumption by the Orchestrator which provides it back to the client application (using polling or callback mechanism).

As it is assumed that data will not be directly consumed from the data provider node, a data & app copy/buffer (unclear at this stage how this should be) is represented on the diagram. This copy/buffer could also be located in an infrastructure provider node.

<img src="./media/image160.png" />

<img src="./media/image161.png" />

The following diagram describes at a high-level how the different components presented in the above diagram interact with each other to render a generic functionality.

For the sake of keeping this diagram simple, the outbox pattern is voluntarily not represented in this diagram and is subject to a dedicated diagram further down the page.

<img src="./media/image162.png" />

#### Outbox Pattern

In monolith and many older applications, transactions that spanned over multiple systems are commonly used. Since everything was considered to be local and within our control, applying ACID (Atomicity, Consistency, Isolation, Durability) principles was possible.

In microservices and distributed systems in general, this becomes increasingly challenging. Approaches such as implementing a multi-phase commit protocol are difficult and often require heavy weight infrastructure to pull off.

Let's take the case of a Backend Service A (e.g. the SD Publication Service for a provider) which needs to persist data locally within an agent (e.g. in the wallet) and at the same time must propagate that data to another Backend Service B (e.g. the Catalogue of the GA) to keep them in sync.

Our goal is to ensure that messages are going to be eventually published to the message broker and ultimately available for Service B, while still persisting the data to the database of Service A.

To make this possible, the data and the message that wish to be published will need to be saved to the database in a single transaction. This is called the **Outbox Pattern**. The outbox pattern allows us to avoid the distributed transaction but still atomically save to the database and publish a message.

The first part of the outbox pattern makes use of a transaction to save both the data and message in an atomic operation.

The second half of this pattern requires another process or worker that will be responsible for retrieving the pending messages from the database. Once successfully retrieved, it can then proceed to publish the corresponding messages and update the state of the entries accordingly.

The sequence diagram for the transactional outbox pattern looks like this:

<img src="./media/image163.png" />

## Annex 5 - Architecture building blocks

This Annex provides detailed descriptions of each of the building blocks that form Simpl-Open High Level Architecture.

**Integration layer architecture**

| Domain                    | Building Block / Feature           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
|---------------------------|------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Resource discovery        | Metadata description               | Resources (data, application and infrastructure) need a metadata description to be discoverable by consumers. This metadata description informs consumers about the content of the resource, as well as its location, author, usage policy, etc.                                               |
| Resource discovery        | Resource Catalogue                 | The resource catalogue contains the list of all the available resources (data, application and infrastructure) for the consumers. It ensures that the providers can publish metadata description of their resources and consumers can discover the existing resources in an easy way.         |
| Resource discovery        | Search engine                      | The resource catalogue mentioned above implements query algorithms to facilitate filtering to make it possible to find the best resources based on query parameters and matching metadata descriptions.                                                                                        |
| Access control & trust    | Identity provider federation       | Provides an identity federation for the participants of Simpl-Open. This block includes the identity information validation, creation and management.                                                                                                                                        |
| Access control & trust    | Authentication provider federation | Federates existing or Data Space specific authentication mechanisms. Participants will access with a specific token whenever consumption or data search is needed, avoiding unapproved access to data. Additionally, it addresses Infrastructure authentication mechanisms.                   |
| Access control & trust    | User roles                         | The roles needed to grant permissions and access to determined building blocks within Simpl-Open are assigned at this stage of the Access Control & Trust. Common roles across Simpl-Open enabled Data Spaces will provide interoperability.                                                  |
| Access control & trust    | Authorisation                      | This building block is responsible for handling the permissions of the different users so that it can be defined, what users what actions are allowed to perform on a specific resource. This building block is of crucial importance, as giving a limited access to the necessary users is one of the ways to keep a system secure. |
| Access control & trust    | Security attribute provider federation | For each type of resource, different policies will apply. Often, the providers will define the access policies by assigning security attributes to users. In general, security attribute providers can be third parties. This building block federates the attribute providers.                |
| Access control & trust    | Policy Enforcement                 | This building block ensures that all usage policies are effectively enforced within the Data Spaces.                                                                                                                                                                                        |
| Access control & trust    | Onboarding                         | Provides the necessary features to submit/review/approve onboarding requests and deliver to the applicant the necessary security credentials to join a Data Space.                                                                                    |
| Security                  | Encryption                         | Supports the creation and management of encryption and decryption, as well as key management in secure vaults.                                                                                                                                         |
| Security                  | Guaranteed authenticity and integrity | Supports the measures in place to ensure end-to-end data integrity, such that actors can validate the authenticity of the delivered information. This building block links to the key management services.                                           |
| Network                   | VPN                                | Virtual private networks may be created in order to protect the data traffic of Simpl-Open from external threats. The VPNs are also to be used to transfer data or applications within and across Data Spaces over the public internet.                                                     |
| Network                   | Firewall                           | This building block allows the creation of firewall rules in order to restrict the inbound and outbound traffic of the private networks. It provides an additional protection layer on top of identity and access management.                          |
| Federation management     | Federation orchestration           | Provides the means to connect resources in a service network. Manages the operation of networks including processes for monitoring, runtime issues, evaluation, etc. to meet the main principles of interoperability and federation. It also configures the system components of Simpl-Open network to smoothly collaborate in a Data Space. |
| IT Application Framework  | Configuration service              | This building block provides the necessary feature to configure all the other building blocks of Simpl-Open.                                                                                                                                           |
| IT Application Framework  | Circuit breaker                    | Handle faults that might take some time to recover from, when connecting to a remote service or resource. This can improve the stability and resiliency of a distributed application.                                                                |
| IT Application Framework  | Microfrontend framework            | Micro frontends allow to break down a frontend application into smaller, independent pieces that can each be developed, deployed and scaled separately.                                                                                               |
| IT Application Framework  | Policy engine                      | This building block provides technical enabler capability for the Policy Enforcement building block.                                                                                                           |
| IT Application Framework  | Service mesh                       | The service mesh building block provides a dedicated infrastructure layer for facilitating service-to-service communications between services or microservices using a proxy. It provides various benefits such as providing observability into communications, providing secure connections and automating retries for failed requests. |

**Data layer architecture**

| Domain                | Building Block / Feature      | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
|-----------------------|------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Data sharing          | Simple data transfer          | Simple data transfer building block is used for the exchange of small to medium sized sets of data between participants. The size of the data is typically less than a few MB’s to 100 MB’s. Simple data transfers can happen synchronously using a single network connection between participants.                                         |
| Data sharing          | Bulk data transfer            | Bulk transfer building block is used for the exchange of large chunks of data between participants. The size of the data is in the range of 100 MB’s and above. Bulk transfer building block typically proceeds as asynchronous processes where data is transmitted in digestible chunks and recombined at the receiver side. Bulk data transfer can be sped up by using multiple network connections. |
| Data sharing          | Data streaming                | Data streaming concerns a specific use case where the data exchange is not a singular occurrence, but should happen periodically. Small chunks of data are continuously being transmitted from provider to consumer. Possible sources for data streaming can be sensors or server logs. The use of data streaming typically coincides with real-time and near real-time data processing. |
| Data sharing          | Data store connector          | The data store connector foresees the integration with the internal data federation of a data provider. This connector foresees integrations with multiple popular data management solutions, such as NTFS file systems, MySQL or PostgreSQL relational databases, MongoDB key-value databases, …                                             |
| Application sharing   | Calculation algorithms        | Simpl-Open will provide the means to share basic data science algorithms (e.g., linear regression, logistic regression, Random Forest, K-means, …). The participant can download these tools in the infrastructure of their choosing.                                                                                                    |
| Application sharing   | Machine learning models       | Simpl-Open provides access to an ecosystem to share machine learning models. This is possible if the providers make these models discoverable and apply the correct access control policies such that consumers are authorised to access these machine learning models.                                                                  |
| Application sharing   | Software & apps               | In general, Simpl-Open could provide access to any type of software application. An example is a 3D rendering engine that can process the data from Destination Earth. This is possible if the providers make these apps discoverable and apply the correct access control policies such that consumers are authorised to access these machine learning models. |
| Data processing       | Data visualisation            | Simpl-Open provides access to Open-Source data visualisations tools like d3.js or leaflet.                                                                                                                                                                                                                                              |
| Data processing       | Data analytics tools          | Simpl-Open provides access to basic data processing tools like Hadoop Ecosystem, Spark and Jupyter notebook to create scripts for processing data and execute these scripts on shared data.                                                                                                                                            |
| Data processing       | Anonymisation                 | To ensure the privacy of data subject, data possibly has to be anonymised before it can be shared to certain data consumers. This anonymisation typically involves aggregating data from multiple data subjects such that individual records cannot be recovered.                                                                        |
| Data governance       | Data lineage                  | To monitor and ensure data integrity, tracking errors during data processing, it must be possible to show the complete flow of the data, from start to finish. Data lineage provides a complete overview of the actions that have been taken on the data by all participants.                                                           |
| Data governance       | Data profiling                | Data profiling is essentially the execution of the data governance strategy. It involves collecting descriptive statistics on the data, collecting data types, tagging data with keywords and other steps. It helps in analysing data, implementing a data governance strategy and determining data quality.                              |
| Data governance       | Data quality rules            | The consumers can assess the data quality of the offered data. The data quality will be described in the data catalogue according to certain data quality rules. These rules can contain attributes like data accuracy, whether data is complete, up to date, or available.                                                              |
| Distributed execution | Data distribution management  | As Simpl-Open connects data, applications and infrastructure, it should enable a distributed execution of algorithms. This building block manages the distribution of the data assets in such process.                                                                                                                                |
| Data orchestration    | Data orchestration            | The main building block for taking siloed data from multiple data storage locations, combining them and making them available to data consumer applications.                                                                                                                                                                            |

**Infrastructure layer architecture**

| Domain                      | Building Block / Feature           | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|-----------------------------|------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cloud computing & Edge computing | VM provisioning                     | Simpl-Open provides an abstraction layer to provision Virtual Machines on the underlying infrastructure. The consumers may select the virtual machine(s) which are the most tailored for their needs regarding a set of parameters (e.g. operation system, memory size, network bandwidth, etc.).         |
| Cloud computing & Edge computing | Container provisioning               | Allows the provisioning & deployment of container (images) in order to launch and stop the execution of container-based algorithms, generic applications or custom code. The containers may be preferred over the VMs for the consumers in case the application portability is the most important aspect for them. |
| Cloud computing & Edge computing | Serverless provisioning               | Serverless computing abstracts away most of the OS configuration, maintenance tasks and notion of the underlying instances that software runs on. Simpl-Open offers serverless computing services provided by the infrastructure.                                   |
| Cloud computing & Edge computing | Block storage                        | Simpl-Open provides an abstraction layer to provision various kinds of storage on the underlying infrastructure. Block storage provides low level storage capabilities to consumers to store any type of binary data in ordered blocks.                             |
| Cloud computing & Edge computing | File system provisioning              | Simpl-Open provides an abstraction layer to provision various kinds of storage on the underlying infrastructure. File systems are provided to consumers to store files in structured directories.                                                                  |
| PaaS services               | SQL databases                       | Standard relational databases. These are the most suitable option for storing primarily structured, transaction-oriented data, in case the structure does not change frequently and when the data integrity is important. The database options provided by Simpl-Open can be Open-Source or commercially licensed. A relevant tool example includes MySQL as the most prominent Open-Source solution in the current market. |
| PaaS services               | NoSQL databases                     | NoSQL databases are the best option in case the user needs more flexible schemas and/or horizontal scaling. They also enable faster queries due to the data model. Simpl-Open may offer cloud-native or Open-Source non-relational databases for the users. Among others, tools like Apache Cassandra or MongoDB provide this type of database management. |
| PaaS services               | Time series databases                | Databases designed specifically for the storage and retrieval of data associated with a timestamp (time series data). These databases are typically the most suitable for storing sensor data, as they can compress, manage and summarise the time series data and handle time-aware queries. As this type of data is useful for monitoring and reporting capabilities, tools like Prometheus and Grafana combined become a powerful stack for this purpose. |
| PaaS services               | Graph databases                      | Graph databases are built to allow an easy/performant way to query relationships. Graph databases use nodes to store data entities and edges to store relationships. The best examples are (social) networks or supply chains.                                      |
| PaaS services               | AI provisioning                      | Simpl-Open may provide abstractions to allow for a simple deployment and execution of AI models. The consumers may select from the AI services provided through Simpl-Open and use them to gain insights from their own data set(s). Many solutions can be found in the LF & AI landscape founded by Linux, for instance TensorFlow. |
| PaaS services               | Blockchain                           | Simpl-Open will provide blockchain services to enable building applications where a decentralised, shared system of records is needed. Its most important advantages are data integrity, reliability, the speed of the storage, immutability and transparency, therefore, it is ideal for, for example, recording logs for audit and regulatory compliance or documenting payments. |
| PaaS services               | Messaging busses                     | The messaging busses mediate the message exchange between different systems via a shared set of interfaces (message bus). The sender may publish messages on a queue, which will be transferred to the subscribing receiver(s). Apache Kafka is a relevant solution that specifically implements a messaging system as described. |
| PaaS services               | Analytics provisioning                | This building block enables the consumers of Simpl-Open to access high-level data analytics services without the need to provision the tooling manually (e.g., ETL services, Apache Spark).                                                                         |
| HPC                         | HPC                                  | In a later phase, Simpl-Open will provide high performance computing power to enable parallel data processing and the conduction of complex, resource-intensive calculations.                                                                                       |
| Distributed execution       | Infrastructure management            | The infrastructure management runs and clusters the underlying networked computers from different providers to create the impression that a single and reliable machine is processing the computations. It allows computations to be executed close to where the data is located. |
| Infrastructure orchestration | Infrastructure orchestration         | This building block is responsible for automating the provisioning of the infrastructure resources needed for the computations conducted on Simpl-Open. It allows the various infrastructure providers to interconnect and exposes them via a standard interface.  |


**Administration layer architecture**
| Domain      | Building Block / Feature           | Description                                                                                                                                                                                                                                                        |
|-------------|------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Contracts   | License asset management           | Administrates any topic related to recommended licenses by both Simpl-Open and the Member States, compatibility and harmonisation between the different Data Spaces.                                                                                               |
| Contracts   | SLA management                     | Hosts the mechanism that defines and shares the Service Level Agreements between contractors. Administration capabilities will handle SLA-related issues as well as SLA sharing when required.                                                                     |
| Contracts   | Usage contracts                    | Administrates the types of resources that will be provided to the consumers by the resource's providers and the conditions which consumers must adhere to.                                                                                                         |
| Contracts   | Billing                            | The administration of any topic related to the contract billing, such as conditions or specifications are included in this building block. Specifications may include procedures, due times, quantities, periods of payments, etc.                                 |
| Monitoring  | Data usage                         | Supervision of the amount and type of data flowing through Simpl-Open; and what it is being used for.                                                                                                                       |
| Monitoring  | Application usage                  | Supervision of what are the apps being used by any of the consumers; and how they are being used.                                                                                                                           |
| Monitoring  | Infrastructure usage               | Supervision of the particular infrastructure resources that are being used.                                                                                                                                                  |
| Monitoring  | Usage policies                     | Integration of usage control capabilities regarding the policies that can be defined in the environment. These policies will describe the terms and conditions under which apps, data or infra can be used on the consumer side.                                   |
| Monitoring  | Energy metrics and alerts          | Monitoring supervision will be reflected in a functionality that gathers metrics and gives alerts regarding the general state of Simpl-Open in terms of data, app and infra usage in order to optimise energy usage and meet sustainability goals.                 |
| Monitoring  | QoS metrics and alerts             | Monitoring supervision will be reflected in a functionality that gathers metrics and gives alerts regarding the general state of Simpl-Open in terms of data, app and infra usage, providing information about the quality of service that is being given.         |
| Monitoring  | Performance monitoring & enactment | As a previous stage to the performance reporting building block, usage and resource availability performance is monitored in a real-time basis to feed the information sets needed by the reporting block.                                                        |
| Reporting   | Performance                        | Allows the analysis of the performance of each of the functionalities to serve as a source for the general report building block. Along with the monitoring block, provides past performance and history records of the metrics gathered at the monitoring stage. |
| Reporting   | Platform usage                     | Creates reports and supervises the use of the global Simpl-Open platform in both the infrastructure and data layer by the consumers and providers.                                                                          |
| Reporting   | Energy efficiency & sustainability | To support the objective of the Green Deal, this component will provide insights into the energy efficiency and environmental performance of Simpl-Open’s building blocks to ensure that the resources operate in a low power mode.                                 |
| Reporting   | Log info extraction                | Provides the information needed obtained from sources such as the audit logging helping to generate a comprehensive report of the functionalities.                                                                           |
| Reporting   | Exporting                          | Exporting building block allows information gathered by the reporting processes to be external and available outside of Simpl-Open environment.                                                                             |
| Logging     | Logging                            | Record and manage events related to the state of the Simpl-Open agent, the usage of a resource and business events.                                                                                                         |
| Audit       | Audit                              | The administrator can investigate the activities taking part in each of the layers of Simpl-Open to further develop a reporting about issues or non-compliant conditions of the resource at data or infrastructure stages. This building block gathers the information of auditing actions performed in Simpl-Open context, allowing to undertake organisational or legal measures that ensure the compliant functioning of Simpl-Open. |

**Governance layer architecture**

| Domain  | Building Block / Feature | Description                                                                                                                                                                                                                   |
|---------|-------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Support | Support page            | Consumers will have access to a support webpage with collected and useful documentation regarding Simpl-Open with a FAQ format.                                                         |
| Support | Ticketing system        | Users will have availability of a ticketing system that logs the issues regarding Simpl-Open to be reported to the administration.                                                       |
| Support | Helpdesk                | Third party contractors can connect with the consumers and providers in case the issues remain unsolved. The governance board will coordinate these three sub-blocks.                   |
| CSIRT   | Incident response       | Coordination at the administration layer will give a response to security incidents with proper procedures to restore full Simpl-Open functionality as soon as possible.                |
| CSIRT   | Threat monitoring       | Proactive threat monitoring and follow-up of possible malicious activities affecting Simpl-Open to avoid potential security breaches before they happen.                                |