D1.3.1.1 Functional and Technical Architecture Specifications
=============================================================

<table>
<tbody>
<tr class="odd">
<td><img src="./media/image1.png" style="width:2.54167in;height:1.25in" /></td>
<td><p>EUROPEAN COMMISSION</p>
<p>DIRECTORATE-GENERAL FOR COMMUNICATIONS NETWORKS, CONTENT AND TECHNOLOGY</p>
<p>Future Networks<br />
Cloud and Software</p>
<p> </p></td>
</tr>
</tbody>
</table>

<table>
<thead>
<tr class="header">
<th><strong>D1.3.1.1 Functional and Technical Architecture Specifications</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>SC1</strong></td>
</tr>
</tbody>
</table>

**Document Control Information**

<table>
<thead>
<tr class="header">
<th><strong>Settings</strong></th>
<th><strong>Value</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Document Title:</strong></td>
<td>D1.3.1.1 Functional and Technical Architecture Specifications</td>
</tr>
<tr class="even">
<td><strong>Project Title:</strong></td>
<td>SC1</td>
</tr>
<tr class="odd">
<td><strong>Document Author:</strong></td>
<td>Sovereign-X</td>
</tr>
<tr class="even">
<td><strong>Doc. Version:</strong></td>
<td>1.0</td>
</tr>
<tr class="odd">
<td><strong>Sensitivity:</strong></td>
<td>Limited</td>
</tr>
<tr class="even">
<td><strong>Date:</strong></td>
<td>23 Sep 2024 </td>
</tr>
</tbody>
</table>

**Document history:**

The Document Author is authorised to make the following types of changes
to the document without requiring that the document be re-approved:

-   Editorial, formatting, and spelling

-   Clarification

To request a change to this document, contact the Document Author or
Owner.

Changes to this document are summarised in the following table in
reverse chronological order (latest version first).

<table>
<thead>
<tr class="header">
<th><strong>Revision</strong></th>
<th><strong>Date</strong></th>
<th><strong>Created by</strong></th>
<th><strong>Short Description of Changes</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>1.0</td>
<td>23 Sep 2024</td>
<td>Sovereign-X</td>
<td>Version submitted for Acceptance</td>
</tr>
<tr class="even">
<td>0.2</td>
<td>23 Aug 2024 </td>
<td>Sovereign-X</td>
<td>SfR M6 second iteration</td>
</tr>
<tr class="odd">
<td>0.1</td>
<td>28 Jun 2024 </td>
<td>Sovereign-X</td>
<td>SfR M6 first Iteration</td>
</tr>
</tbody>
</table>

**Configuration Management: Document Location**

The latest version of this controlled document is stored in [D1.3.1
Functional and Technical Architecture
Specifications](Functional-and-Technical-Architecture-Specifications.md).

**DISCLAIMER**

As communicated and agreed with DG Connect, this deliverable is prepared
with a new approach (still under definition and development with PSO)
based on Confluence and Jira tools, using currently the temporary
Sovereign-X Confluence and Jira with its limitations. The exports
format, process, templates and the associated review process must still
be defined on the future PSO Confluence and Jira tools, and hence
Sovereign-X recommends that all comments related to template, format,
navigation, etc. issues are postponed for later implementation of the
final PSO Confluence/Jira.

**Table of Contents**
---------------------

[TOC]

Introduction
============

Scope of this document
----------------------

This document shall include the context view, the functional and
technical architecture of Simpl-Open, in the form of component and
sequence diagrams and, if appropriate, business process modelling.
Moreover, the architecture document shall include the information and
data flows, database schemas, deployment diagrams, etc.

Data Space Concepts
-------------------

This section defines general concepts that are necessary for a good
understanding of the Simpl-Open documentation and ecosystem in general.

### Data Space  

A data space is considered an open ecosystem of ***distributed,
federated actors that share*** data, applications, and infrastructure
amongst each other. 

The following context diagram introduces the main actors that will
interact with each other using Simpl-Open and their interactions.

Definition of these actors is provided in the Glossary (in annex).

 <img src="./media/image2.png" style="width:80%;height:80%" />

### Actors and Data Space Deployment 

As described above, a data space consists of **actors** (individuals or
entities) who need to interact with each other. In Simpl, it is assumed
that individuals (called **end-users**) are always part of an entity
(called **participant**). A participant can operate one or multiple
**node**(s) which represent a distinct and/or isolated set of IT
resources and can participate to different data spaces with various
participant **roles** (including Data Provider, Application Provider,
Consumer, Infrastructure Provider and Governance Authority). Nodes can
also be spread across physical locations.

Example: a university (= **participant**) which embodies students,
researchers or accountants (= **end-users**). The university has a
dedicated network (with connected IT resources) for its sciences
department (= the sciences **node**) hosted in Paris (= **physical
location**) and a dedicated network for its economy department (= the
economy **node**) hosted in Rome (= **physical location**). The sciences
department might want to offer the results of its research (= data
provider **role**) to a science-related data space while the economy
department might want to consume data (= consumer **role**) from an
economy-related data space.

**Simpl-Open Agent** is a middleware, to be deployed on each node,
acting as local gateway for secure communication within a data space.

The following diagram illustrates this deployment view:

<img src="./media/image3.png" style="width:6.125in;height:4.19167in" />

The following diagram translates the above deployment view into a data
domain model to better understand the relationship and cardinality
between the different entities. 

<img src="./media/image4.png" style="width:6.925in;height:1.91667in" />

### Data space Participant: Tier I and Tier II

Identification, authentication and authorisation are of paramount
importance within a data space.

The identification must be supported by the governance authority. This
authority is in charge of reviewing the identity details of
organisations that want to participate in the data space. If the
authority approves the organisation, it provides a proof of
identification that the organisation installs in its Simpl-Open Agent.
With this proof, the participant authenticates itself to other data
space participants and other participants define authorisation rules
based on the verifiable identity.

The identification system plays an important role in two functionalities
of Simpl:

1.  Establish secure communication channels.

2.  Provide the information on which participants can base themselves to
    define access control policies.

To keep the identification system manageable in a large scale
environment, the identification is split into two tiers:

1.  The **first tier** manages the identification, authentication and
    authorisation of organisation's members (humans or machines) to use
    the Simpl-Open Agent of their organisation;

2.  The **second tier** identifies and authenticates the organisation as
    a whole in the Simpl network.

The figure below depicts this two-tier approach:

<img src="./media/image5.png" style="width:6.50833in;height:1.8in" />

In the **first tier**, the Simpl-Open Agent connects to the preferred
IAA system of the organisation: EU Login, eID, Microsoft AD, OpenID
Connect, etc. This mechanism is already well established and not unique
to Simpl.

The **second tier** involves the machine to machine authentication and
identification of an organisation in the Simpl network. Each
organisation holds an "Identity" file to support the identification,
authentication and authorisation of the organisation in the data space.
Recalling the two functionalities that the IAA supports, the necessary
content of this Identity file becomes apparent:

-   For the **establishment of a secure communication channel between
    participants (1)**, the Identity file should contain a proof of the
    organisation’s public key. Each data space participant will create a
    cryptographic public/private keypair that is used in the
    asynchronous authentication mechanisms needed to establish a
    communication channel. An example of how such a secure communication
    channel can be established is the well-known TLS/SSL protocol. The
    Identity file associates the public key of an organisation to its
    identity. Proving the identity of the organisation then becomes
    proving the possession of the private key that belongs to the
    respective public key. This way, the organisation can be
    authenticated in the network and a secure communication channel can
    be established.

-   **Access control and authorisation by providers (2)** can be
    performed based on custom identity attributes of an organisation.
    Examples of such attributes are the organisation name, geographical
    location, whether it is a private or public institution, etc. Based
    on these attributes, providers can define access control policies
    for their resources. For example, a provider can open a resource to
    all public institutions, or to all participants from a specific
    Member State. On the other hand, the access control policies can be
    more stringent and access is only allowed for a specific
    organisation. The Identity file proves the attributes of an
    organisation, and, as such, ensures the trust on which a provider
    can rely to enforce their access control.

Architecture Approach
---------------------

The architecture of Simpl-Open is created using a layered approach,
inspired by the TOGAF methodology, which is reflected in the structure
of this document:

1.  Business Architecture - describes how Simpl-Open should achieve its
    business goals and respond to the strategic drivers set out in the
    Architecture Vision. This layer was already defined in the
    preparatory study and this document only provides an update on the
    functional capabilities (which have evolved since then) and
    revisited concepts of business processes.

2.  Application Architecture - develops the target application
    architecture of Simpl-Open that enables the business architecture
    and the architecture vision, in a way that addresses the
    requirements. It identifies architecture components through Solution
    Views (business process-based approach, both static and dynamic) and
    Deployment Views (agent type-based approach, static only).

3.  Technology Architecture - develops the target technology
    architecture that enables the application architecture to be
    delivered through technology components and technology services.
    Each application building block is mapped to a technology
    implementing the capabilities. Just like for the application
    architecture, both Solution and Deployment Views are defined.

The list of architecture principles to which we adhere is presented in
the next section. Some of the architecture patterns used are also
described in Annex 3 - Architecture Patterns.

Architecture Principles
-----------------------

Simpl-Open is designed upon ten architectural principles. Each of these
principles is applied throughout Simpl-Open’s design. They are all
equally important to the design. The following figure provides an
overview of these principles:

<img src="./media/image6.png" style="width:7.20833in;height:3.29167in" />

-   **Federation**: Federated systems describe autonomous entities, tied
    together by a specified set of standards, frameworks, and legal
    rules. Simpl-Open should federate data, infrastructure and
    applications. This principle is key to enable interoperability and
    information sharing among the different entities that will be part
    of Simpl, while giving maximum autonomy to service owners.

-   **Modularity**: The architecture of Simpl-Open needs to be defined
    in a modular way which allows the replacement or addition of
    components without affecting the rest of the system. This also
    provides the possibility to implement every component with a
    different open-source technology. Through modularity, Simpl-Open
    users are able to deploy a specific subset of components that are
    tailored for their purposes.

-   **Loose coupling**: Components and services should have minimal
    dependencies on each other. Standardised, business-oriented APIs
    make sure consumers are not impacted by changes to services. This
    allows service owners to change implementation, switch out
    components, or modify data records behind the APIs without
    downstream impact to end users. This principle ties in with the
    *modularity* and *resilience* principle.

-   **Resilience:** Components of the architecture must be fault
    tolerant, such that failures in one of them will have minimal impact
    on other components. Single points of failure need to be avoided to
    the maximum extent possible as the main objective is achieving a
    distributed architecture.

-   **Openness & agnosticism**: The open specification allows insights
    into all parts of the architecture without any proprietary claims.
    It makes adding, updating or changing components easy for all users.
    Services should be provided irrespective of specific technologies
    and should be executable in all environments.

-   **Composability & extensibility**: Simpl-Open's architecture should
    allow services to deliver value to the business in different
    contexts, providing the necessary tools to facilitate their
    composition together with other services to form new aggregated
    services. Simpl-Open remains open to iterative growth allowing the
    addition of new services and capabilities that fit future use cases
    to the platform. An open development community should be promoted in
    order to enable the contribution of new features that extend
    Simpl-Open's functionalities by its members.

-   **Interoperability**: Simpl-Open enables interoperability between
    its participants to share resources in a well-specified manner. The
    architecture should describe the technical means to achieve this and
    be agnostic to the specific implementation details of each
    participant.

-   **Scalability & elasticity**: Simpl-Open provides the means to
    accommodate larger workloads and allow new entities and users on the
    platform without affecting the performance. Both vertical scaling –
    i.e. the practice of adding more resources to a single node – and
    horizontal scaling – i.e. the process of duplicating nodes – should
    be possible. Simpl-Open’s performance should be able to follow user
    demand without deteriorating.

-   **Security, privacy & trust**: Users of Simpl-Open must be confident
    that when they interact with other entities they are doing so in a
    secure and trustworthy environment and in full compliance with
    relevant regulations. Data confidentiality, availability and
    integrity must be guaranteed. Privacy of data subjects, Simpl-Open
    users, or individuals must be assured.

-   **Discoverability**: All services that are deployed in Simpl-Open
    will be ‘publicly’ exposed and discoverable in a service registry or
    catalogue. In this context, ‘public’ is seen as visible by all
    approved participants of a data space, not the public internet.
    Services will adhere to a service description, providing interested
    parties with a clear understanding of their business purpose and
    technical interface.

Assumptions and Architecture Decisions
--------------------------------------

This information is based on currently available information tailored
for MVP (December 2024 release) only.

<table>
<thead>
<tr class="header">
<th><strong>ID</strong></th>
<th><strong>Topic</strong></th>
<th><strong>Assumptions / Decisions</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ASM-01</td>
<td>Data space data management (downloading data vs using it)</td>
<td><ol type="1">
<li><p>Infrastructure provider is a mandatory intermediary to enable security of data processing.</p></li>
<li><p>It is the responsibility of the infrastructure provider to setup access control on the provisioned infrastructure tenant for the consumer.</p></li>
<li><p>It is the responsibility of the data provider to setup policy enforcement measures (e.g. restricting download) on the infrastructure tenant for the consumer.</p></li>
<li><p>In the case where data from the data provider is downloaded directly by the consumer (without an infrastructure provider involved), then the "technical enforcement" is replaced by a "legal enforcement".</p></li>
</ol></td>
</tr>
<tr class="even">
<td>ASM-02</td>
<td>Possible data sharing scenarios</td>
<td><p>The following scenarios to share data exist:</p>
<ol type="1">
<li><p>Simple Data Download: <br />
Data Provider is willing to offer the possibility of downloading the dataset to the consumer. <br />
The contract will create some legally binding usage policies. → in scope for the MVP.</p></li>
<li><p>The data/app provider offers one, or a bundle of infrastructure instances that host both the data, and the application that can process the data. The consumer still has the possibility of downloading the data, but the contract may prevent it or put limitations/usage policies on it. → not in scope for the MVP (but could be implemented in the future).</p></li>
<li><p>The data/app provider offers a bundle of infrastructure instances that host the data and the application that process the data separately. The access will be provided only to the application (or the infra instance that hosts the application). The consumer cannot access the data, and as part of the contract they shouldn't even try. → could potentially be in scope for the MVP.</p></li>
<li><p>Compute to Data or loading the data in confidential memory enclaves (such as Intel SGX). An advanced version of Scenario 3, with more technical complexities. → not in scope for the MVP (but could be implemented in the future).</p></li>
</ol></td>
</tr>
<tr class="odd">
<td>ASM-03</td>
<td>Actors with multiple participant roles</td>
<td><ol type="1">
<li><p>One agent per participant role (i.e. multiple agents required if a participant plays multiple roles in the data space).</p></li>
<li><p>One standard deployment script per type of participant will be provided.</p></li>
</ol></td>
</tr>
<tr class="even">
<td>ASM-04</td>
<td>Distinction between Certificate/Credentials</td>
<td>There is a clear distinction between credentials for securing the data space (Tier 1 and 2 IAA) and the credentials for signing SDs and contracts (legally binding signature).</td>
</tr>
<tr class="odd">
<td>ASM-05</td>
<td>Data sharing connector</td>
<td><ol type="1">
<li><p>A connector agnostic "Asset Manager" will be developed, which can access different storage types and handle the data transfer. For the MVP, existing plugins of the EDC connector will be used (such as the S3 object storage extension, that can handle access management and data transfer, in case of contracting). The asset manager will be a module of the agents. </p></li>
<li><p>The combination of the connector (any) and the asset manager will be a part of the agents, for example the consumer and the provider agent. </p></li>
</ol></td>
</tr>
<tr class="even">
<td>ASM-06</td>
<td>Contract signature</td>
<td>For the MVP, only a dummy signature will be used (not a legally valid one).</td>
</tr>
</tbody>
</table>

Simpl-Open Business Architecture
================================

Business Processes
------------------

The following table summarises the list of business processes that are
then elaborated in a dedicated sub-section here-below.

<table>
<thead>
<tr class="header">
<th><strong>BP abbreviation</strong></th>
<th><strong>Label ID (for Jira)</strong></th>
<th><strong>Business Process</strong></th>
<th><strong>ID</strong></th>
<th><strong>Sub-process</strong></th>
<th><strong>Timing</strong></th>
<th><strong>Published or not</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>SEGOA</td>
<td>1_Setup_of_Dataspace</td>
<td>1 - Setup of Dataspace: Role of Governance Authority</td>
<td>BP 01</td>
<td></td>
<td>Later: Q3</td>
<td>No</td>
</tr>
<tr class="even">
<td>SECAV</td>
<td>2_Setup_of_ID/Trust_Catalogues_and_Vocabulary</td>
<td>2 - Setup of ID/Trust, Catalogues and Vocabulary</td>
<td>BP 02</td>
<td></td>
<td>Later: Q3</td>
<td>No</td>
</tr>
<tr class="odd">
<td>ONPRO (BP 03A)<br />
<br />
<br />
ONCON (BP 03B)</td>
<td>3_Onboarding_of_a_new_Dataspace_Participant_(TI,TII)</td>
<td>3 - Onboarding of a new Dataspace Participant: Providers of data, application or infrastructure and Consumers </td>
<td>BP 03A</td>
<td>BP – 03A – Onboarding of a New Dataspace Participant - Providers (data - application - infrastructure) &amp; Consumers</td>
<td></td>
<td>Yes</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>BP 03B</td>
<td>BP – 03B – Onboarding of a New Dataspace - Participant End-User</td>
<td></td>
<td>Yes</td>
</tr>
<tr class="odd">
<td></td>
<td>4_Registration_of_"Individual"_Participants</td>
<td>4 - Registration of "Individual" Participants</td>
<td>BP 04</td>
<td>BP 04</td>
<td>On hold until further notice</td>
<td>No</td>
</tr>
<tr class="even">
<td>PROAD</td>
<td>5_A_provider_adds_a_new_Resource_to_Dataspace</td>
<td>5 - A provider adds or updates a new Resource on data, application or infrastructure, on the Dataspace’s Catalogue</td>
<td>BP 05A</td>
<td><p>BP – 05 – A Provider adds or updates a new data-, application-, or infrastructure resource on the Dataspace’s Catalogue</p>
<p><em>Update is managed via 12A</em></p></td>
<td></td>
<td>Yes</td>
</tr>
<tr class="odd">
<td>SEARE</td>
<td>6_A_Consumers_search_Resources_on_the_Dataspace</td>
<td>6 - Consumers search Resources on Dataspace’s Catalogues</td>
<td>BP 06</td>
<td>BP – 06 – Consumers search Resources on Dataspace’s Catalogues</td>
<td></td>
<td>Yes</td>
</tr>
<tr class="even">
<td>ESCON</td>
<td>7_Consumers_establish_a_Contract_with_a_Provider</td>
<td>7 - Consumers establish a Contract with the Provider for selected Catalogue items</td>
<td>BP 07A</td>
<td>BP 07A - Consumers establish a Contract with the Provider for selected Catalogue items (Infrastructure)</td>
<td>Later: Q3</td>
<td>No</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td></td>
<td>BP 07B</td>
<td>BP 07B - Consumers establish a Contract with the Provider for selected Catalogue items (Data/Application)</td>
<td>Later: Q3</td>
<td>No</td>
</tr>
<tr class="even">
<td>USERE</td>
<td>8_Consumers_select_and_use_an_Infrastructure_Resource</td>
<td>8 - Consumers select and use an Infrastructure Catalogue Resource from the Infrastructure Provider</td>
<td>BP 08</td>
<td>BP – 08 – Consumer consumes an infrastructure resource from the provider</td>
<td></td>
<td>No</td>
</tr>
<tr class="odd">
<td>DECOM</td>
<td>9_Consumers_select_and_use_data/application_Resources</td>
<td>9 - Consumers select and use data/application Catalogue Resources from the Data or Application provider on the secure processing environment (established by 8)</td>
<td>BP 9A</td>
<td>BP – 09A – Consumer consumes a data resource from the provider</td>
<td></td>
<td>No</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>BP 9B</td>
<td>BP 09B - Consumers selects and uses a Catalogue Resource from the Provider (Application)</td>
<td>Later: Q3</td>
<td>No</td>
</tr>
<tr class="odd">
<td></td>
<td></td>
<td>10 - Placeholder - </td>
<td>BP 10</td>
<td></td>
<td>Later</td>
<td>No</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td>11 - Placeholder</td>
<td>BP 11</td>
<td></td>
<td>Later</td>
<td>No</td>
</tr>
<tr class="odd">
<td>MANOP</td>
<td>12_Management/Operations_of_the_Dataspace</td>
<td><p>12 - Management / operations of dataspace business (catalogues, vocabulary, clean up, etc.):</p>
<ul>
<li><p>audit of the dataspace usage</p></li>
<li><p>management of participants</p></li>
<li><p>helpdesk (to be seen how/if/what is in scope)</p></li>
<li><p>CSIRT</p></li>
<li><p>billing should be a detailed use case</p></li>
</ul></td>
<td>BP 12D</td>
<td>BP 12D Audit by Governance Authority</td>
<td>Later: Q3-Q4</td>
<td>No</td>
</tr>
<tr class="even">
<td></td>
<td></td>
<td></td>
<td>BP 12E</td>
<td>BP 12E Billing of Catalogue Resources Utilisations</td>
<td>Later: Q3-Q4</td>
<td>No</td>
</tr>
<tr class="odd">
<td>ITADM</td>
<td>13_IT_Administration</td>
<td>13 - IT Administration</td>
<td></td>
<td>No Business Process, only workflows/architecture views.</td>
<td></td>
<td>No</td>
</tr>
</tbody>
</table>

**The following actors intervene as part of the business processes:**

-   Governance Authority

-   Provider:

    -   Infrastructure Provider

    -   Data Provider

    -   Application Provider

-   Consumer

-   Participant

-   Applicant

-   Representative

-   End-user

For a definition of these actors, please refer to the Glossary. Also
note that in the context of business processes, these actors can also
include the human end-user as a representative of their entity within
the data space.

**The following legend outlines the symbols used in the business process
diagrams:**

<img src="./media/image7.png" style="width:5.975in;height:1.10833in" />

-   The "Start" symbol, represented by a green oval, indicating the
    beginning of a process.

-   The "Action" symbol, shown as a grey rectangle, representing an
    activity or task to be completed.

-   The "End" symbol, depicted as a red oval, marking the conclusion of
    a process.

-   Decision points are illustrated by a white diamond labelled
    "Decision," which signifies a point where a decision must be made,
    leading to different subsequent actions.

-   The other diamond with a solid cross in middle indicates a parallel
    process.

-   Additionally, there is a symbol for "Documents," represented by a
    white rectangle with a folded corner, indicating documentation or
    forms involved in the process. 

### BP – 03A – Onboarding of a New Dataspace Participant - Providers (data - application - infrastructure) & Consumers

The onboarding process for a new *Applicant* details the tasks and
decisions required to onboard a new organisation to a *Dataspace*. Both
*Providers* and *Consumers* can apply to a *Dataspace* and will be
referred to as *(Dataspace) Applicants* from here on. *Dataspace
Applicants* are assumed to be an organisation and not an individual
person. The *Applicant Representative*, the person/people acting on
behalf of the *Applicant*, applying to the dataspace is assumed to be a
member of the *Applicant* organisation's directory.

*Applicants* submit their onboarding requests to the *Governance
Authority*. Upon approval, they set up the *Simpl-Agent*, a local
gateway enabling interaction with the dataspace. As such installing the
*Simpl-Agent* is a crucial step for onboarding to the dataspace. The
*Applicant Representative* must install and configure the *Simpl-Agent*.
After successful setup, the *Applicant* receives the necessary *security
credentials*, completing the onboarding process and allowing
participation in the dataspace.

The actors involved in this process are the: *Governance Authority*,
*Applicant*, and *Applicant Representative*.

####  Prerequisites for the business process:

The following prerequisites must be met to enable the process to occur:

1.  **Dataspace description:** The document(s) describing the
    dataspace’s objectives, candidature criteria and requirements
    applicable to an organisation for onboarding must be developed and
    made available to a potential applicant (e.g., website publication).

#### Business Process Diagram & Steps

*This chapter presents a diagram visualising the business process,
labelled with specific steps. Each step is further detailed in the
accompanying 'Step Description'.*

<img src="./media/image8.png" style="width:4.70625in;height:6.33483in" />

Figure 2: Diagram representing the Onboarding of a New Dataspace
Participant - Providers (data - application - infrastructure) &
Consumers.

#### Steps Description:

Below there is the description of the steps involved in this business
process. Each step outlines the specific actions and decisions required
to successfully complete the process:

1.  **Prepare & submit onboarding request:** This initial step involves
    the prospective *Applicant* preparing a comprehensive application to
    participate to the dataspace, gathering the required information
    based on the documentation made available by the *Governance
    Authority* (see prerequisites 1). After the preparation of the
    onboarding request, the *Applicant* fills in and digitally signs the
    forms and any other documents that may be mandatory and submits them
    to the *Governance Authority* for review.

2.  **Review onboarding request:** After receiving the onboarding
    request, the *Governance Authority* starts the review of the
    process. It verifies the *Applicant*’s onboarding request against a
    predefined set of criteria and the alignment with the dataspace
    objectives (see prerequisite 1). The review process of the
    onboarding request can be either manually or automatically done by
    the *Governance Authority*.

3.  **Request Approved?:** As an outcome of the review in <span
    class="underline">step 2</span>, the *Governance Authority* approves
    or rejects the request. If the request is approved, the process
    continues to agent deployment in <span class="underline">step
    4</span>. In case deficiencies are found, the *Applicant* shall be
    allowed to address them and start over the process from s<span
    class="underline">tep 1</span>.

4.  **Agent deployment:** If the application is approved, the
    *Applicant* *Representative* downloads and installs the minimal set
    of modules from *Simpl-Open* that are required to have an operative
    *Simpl-Open* *The* *Applicant* *Representative* then deploys and
    configures the Simpl-Open modules on the *Applicant*'s
    infrastructure to establish the necessary environment for operation
    within the dataspace.

5.  **Generate public/private keypair:** The *Applicant*'s agent
    generates a *public/private key pair* to enable encrypted
    communications and data integrity within the dataspace. The private
    key is securely stored in the agent. The applicant representative
    shares the public key with the *Governance Authority* to request
    signed security credentials.

6.  **Create & sign security credentials:** The *Governance Authority*
    creates and signs digital security credentials (e.g., x.509
    certificates) incorporating the *Applicant*'s public key, which
    serves to verify that the security credentials are issued to the
    correct entity.

7.  **Send the security credentials:** The *Governance Authority* sends
    the signed security credentials to the *Applicant*. The security
    credentials are essential to ensure secure operations within the
    dataspace.

8.  **Store & install security credentials:** The *Applicant
    Representative* stores and installs the signed identity security
    credentials in its *Simpl-Open Agent*. After which the *Applicant
    Representative* initiates the verification request of the installed
    security credentials to the *Governance Authority* to verify if the
    secure connection is operational*.*

9.  **Verify security credentials:** The *Governance Authority* verifies
    the received identity security credentials.

10. **Passed Verification?**: As an outcome of the review in <span
    class="underline">step 9</span>, if the *Applicant* passed the
    verification check, then the process moves to <span
    class="underline">step 13</span> If the participant fails the
    verification check, then the process moves to <span
    class="underline">step 11</span>

11. **Notify of failure:** The applicant is notified of the failure by
    the *Governance Authority*.

12. **Remediate issues:** The *Applicant* is offered the possibility to
    correct issues or deficiencies discovered by the *Governance
    Authority* during the verification process. After the corrections
    are made, the applicant can return to <span class="underline">step
    9</span> to retry verification.

13. **Notify of a successful verification result:** The applicant is
    notified of its verification and is successfully onboarded onto the
    dataspace.

#### Related EPICs:

See below for a table of the list of currently defined EPICs that are
related to the business process:

### BP – 03B – Onboarding of a New Dataspace - Participant End-User

The process of onboarding a new *Participant End User* outlines the
tasks and decisions required by various actors to grant a *Participant
End User* access to the dataspace. Before *Participant End Users* can
participate, the *Participant* must be successfully onboarded into the
dataspace (Business Process – 03A). For onboarding the *Participant End
User,* *the* *Participant* must link its local preferred *authentication
mechanism* to the *identity provider* of the *Governance Authority*.
This allows the *Participant* to assign user and role credentials to the
*Participant End User*. Which in turn enables the *Participant End User*
to access the dataspace.

The following actor is involved in this process: *Participant*.

#### Prerequisites business process:

The following prerequisites must be met to enable the process to occur:

1.  **Participant Onboarded:** The *Participant* should have
    successfully completed the onboarding business process (Business
    Process – 03A).

2.  **Local preferred authentication mechanism:** The *Participant* must
    have a local preferred *authentication mechanism* available to use
    for verification of the *Participant End User identity.*

3.  **Dataspace list of available roles:** The *Governance Authority*
    should share a copy of the list of predefined roles that can be used
    within the dataspace. The provision of this list is necessary for
    the *Participant* to map the internal role directory to the
    available dataspace roles of the *identity provider* that is
    provided by the *Governance Authority*.

#### Business Process Diagram & Steps

This chapter presents a diagram visualising the business process,
labelled with specific steps. Each step is further detailed in the
accompanying 'Step Description'.

<img src="./media/image9.png" style="width:4.175in;height:5.69167in" />

#### Step Description:

Below there is a detailed description of the steps involved in this
business process. Each step outlines the specific actions and decisions
required to successfully complete the process:

1.  **Connect to identity provider:** This step involves the
    *Participant* initiating and connecting its local preferred
    authentication mechanism with the identity provider of the
    *Participant Simpl-Agent*.

2.  **Verify identity provider connection:** The *Participant* verifies
    whether the local preferred authentication mechanism has
    successfully connected with the identity provider.

3.  **Passed Verification?**: As an outcome of the review in <span
    class="underline">step 2</span>, if the *Participant* passed the
    verification check, then the process moves to <span
    class="underline">step 5</span>*.* If the participant fails the
    verification check, then the process moves to <span
    class="underline">step 4</span>.

4.  **Remediate Issues:** The *Participant* is offered the possibility
    to correct issues or deficiencies discovered during the verification
    process. After the corrections are made the applicant can return to
    <span class="underline">step 1</span> to retry the identity provider
    connection.

5.  **Assignment and mapping of roles/end-user:** In this step, the
    *Participant* assigns dataspace user roles by mapping them with
    roles retrieved from the local preferred authentication mechanism.
    This ensures that each *End User* has the appropriate access and
    permissions within the dataspace.

### BP – 05 – A Provider adds or updates a new data-, application-, or infrastructure resource on the Dataspace’s Catalogue

This Business Process describes the publication and updating of
resources on the dataspace's catalogue. Resource *Providers* supply
*Resource Descriptions* which may include access policies, usage
policies and Usage Contract templates. *Resource Descriptions* can refer
to data, applications, or infrastructure. These descriptions are
validated for the correctness of syntaxes, semantics, and compliance
with quality standards defined by the *Governance Authority*.
*Providers* receive feedback on these validations. Once validated, the
descriptions are published to the catalogue, making resources
discoverable and accessible by other dataspace *Participants*.

When updating a resource, it is important to consider that *Resource
Descriptions* are immutable because they have unique signatures assigned
at the time of creation. This immutability ensures the integrity and
consistency of the resource, preventing unauthorised changes. As a
result, updating a resource involves deprecating the old version and
uploading a new version with a new immutable signature. 

The Update sub-process is presented below for information purposes only.
However, its implementation **is not foreseen for the MVP** (December 2024).

The following actors are involved in the current process: *Governance
Authority* and *Provider*.

#### Prerequisites business process:

The following prerequisites must be met to enable the process to occur:

-   **Provider Onboarded:** Before the *Provider* can add any resources
    to a dataspace, they should have successfully completed the
    onboarding business process (Business Process – 3A).

-   **End User Authenticated & Authorised:** It is assumed that the End
    User, who is effectively performing the steps in the process, is
    authenticated and has the appropriate role and permissions to
    perform them (Business Process – 3B).

-   **Schemas Provided:** The *Governance Authority* has defined and
    made available schemas for the different types of resources
    descriptions. These schemas may refer to vocabularies also available
    in the dataspace. Moreover, the *Governance Authority* has defined
    quality rules that will add further restrictions on acceptable
    *Resource Description*s so that their quality is guaranteed.

#### Business Process Diagram & Steps

This chapter presents a diagram visualising the business process,
labelled with specific steps. Each step is further detailed in the
accompanying 'Step Description'.

<img src="./media/image10.png" style="width:5.69167in;height:9.06667in" />

#### Step Description:

Below there is a detailed description of the steps involved in this
business process. Each step outlines the specific actions and decisions
required to successfully complete the process:

1.  **Select publish or update of a resource:** The Provider decides
    whether to publish a new resource or update an existing resource in
    the dataspace catalogue. This step initiates the process and sets
    the context for the subsequent actions.

2.  **Create Resource Description:** The *Provider* fetches schemas
    which describe the mandatory and recommended fields provided by the
    data *Governance Authority*. Based on the schema retrieved, the
    resource *Provider* can create the description of the resource. 

3.  **Provide additional resource specific information:** To fully
    describe data, application, and infrastructure resources, additional
    resource-specific information is required. The specific details
    within the resource schema may vary depending on the resource type.
    For example:

    1.  Data Resources may require: Data Provenance, Format under which
        the data is distributed, Schema of the dataset, Related
        datasets, Target users, Data Quality, Encryption, and
        Anonymisation/Pseudonymisation.

    2.  Application Resources may require: Application package,
        Application link, Format under which the application is
        distributed, Target users, Requirements on the runtime
        environment, and URL or file of the documentation on how to use
        the application.

    3.  Infrastructure Resources may require: Resource Type, Region and
        availability zone. Size and capacity, Operating system and
        image, Network configuration, Security settings, Instance type,
        Storage type, Backup and redundancy, Scalability options,
        Monitoring and logging, Tags and metadata, and External URL.

    4.  Additionally, resource providers may choose to assign further
        information, such as access policies, usage policies, Usage
        Contract template details, and more, to these resources.

4.  **Sign & submit Resource Description:** The description is digitally
    signed by the Provider and sent to the Governance Authority for
    validation.

5.  **Validate syntaxes & semantics:** The *Resource Description* is
    validated on the correctness of the included syntaxes (e.g.,
    specific format and structure rules) and is semantically validated
    against the relevant vocabularies by the *Governance Authority*.

6.  **Passed Validation?:** If both the syntax and semantics are
    successfully validated, then the process continues to <span
    class="underline">step 7</span>. If either or both syntax and
    semantics do not pass validation, then the process returns to <span
    class="underline">step 6</span>.

7.  **Remediate issues:** After the *Provider* receives the error
    report, the *Provider* can correct the errors, and reverts to <span
    class="underline">step 2</span> for the 'Publish' process and <span
    class="underline">step 11</span> for the "Modify' process.

8.  **Validate quality rules:** The *Resource Description* is validated
    against the quality rules defined by the *Governance Authority*.

9.  **Passed Validation?:** If the quality is successfully validated,
    then the process continues to <span class="underline">step 9</span>.
    If the quality does not pass validation, then the process goes
    to <span class="underline">step 6</span>.

10. **Publish the resource description:** Once all validations are
    successfully completed, the *Resource Description* of the resource
    is published on the dataspace catalogue, making it discoverable to
    other *Participants *(Business Process – 06).

11. **Retrieve the current Resource Description and prefilled template:** The *Provider* requests the current *Resource Description* and the current *Resource Description* Schema from the registry.

12. **Modify Resource Description:** Based on the schema retrieved,
    the *Provider* can modify the *Resource Description*.
    The *Provider* will always use the latest version of the schema even
    if it is different from the schema of the original *Resource
    Description*.

13. **Modify additional resource specific information:** The description
    can require different modifications of information depending on the
    type of resource. For example:

    1.  Data Resources may require: Data Provenance, Format under which
        the data is distributed, Schema of the dataset, Related
        datasets, Target users, Data Quality, Encryption, and
        Anonymisation/Pseudonymisation.

    2.  Application Resources may require: Application package,
        Application link, Format under which the application is
        distributed, Target users, Requirements on the runtime
        environment, and URL or file of the documentation on how to use
        the application.

    3.  Infrastructure Resources may require: Resource Type, Region and
        availability zone. Size and capacity, Operating system and
        image, Network configuration, Security settings, Instance type,
        Storage type, Backup and redundancy, Scalability options,
        Monitoring and logging, Tags and metadata, and External Url.

    4.  Additionally, resource providers may choose to assign further
        information, such as access policies, usage policies, contract
        details, and more, to these resources.

14. **Deprecate previous version of resource description:** The
    *Governance Authority* automatically deprecates the *Resource
    Description* after the new *Resource Description* is fully
    validated.

### BP – 06 – *Consumer*s search Resources on Dataspace’s Catalogues

This business process describes how a dataspace *Consumer* can search
resources on the catalogue of (a) dataspace(s). Within the process the
user can search for *Resource Descriptions*, which can refer to data,
applications, or infrastructure resources. There are three types of
‘search’ available: quick search, federated search, and advanced search.

-   **Quick Search:** Use one or multiple search terms that are matched
    against any field in the resource description.

-   **Federated Search:** Perform searches across multiple dataspaces
    simultaneously.

-   **Advanced Search:** Specify values for one or more attributes of
    the resource description to refine the search results.

The following actors are involved within this process: *Governance
Authority* and *Consumer*.

#### Prerequisites business process:

The following prerequisites must be met to enable the process to occur:

-   **Consumer Onboarded:** Before the *Consumer* can consume any
    resources to a dataspace they should have successfully completed the
    onboarding business process (Business Process – 3A);

-   **End User Authenticated & Authorised:** It is assumed that the *End User*,
    who is effectively performing the steps in the process, is
    authenticated and has the appropriate role and permissions to
    perform them (Business Process – 3B).

#### Business Process Diagram & Steps

This chapter presents a diagram visualising the business process,
labelled with specific steps. Each step is further detailed in the
accompanying 'Step Description'.

<img src="./media/image11.png" style="width:4.11614in;height:4.30055in" />

Figure 2: Business process diagram depicting the consumption of
resources on a dataspace’s catalogue.

#### Step Description:

Below there is a detailed description of the steps involved in this
business process. Each step outlines the specific actions and decisions
required to successfully complete the process:

1.  **Search in the catalogue:** The *Consumer* initiates a search in
    the dataspace catalogue using either a quick search, advanced
    search, or a federated search (searching multiple catalogues at
    once) within the same or another dataspace. To achieve this, the
    *Consumer* inputs the search terms relevant to their intended
    search.

2.  **Execute query:** The *Governance Authority* finds *Resource
    Descriptions* matching the provided search terms within the
    dataspace's own catalogues or, in case of the federated search,
    within catalogues shared by other dataspaces.

3.  **Filter results based on access & usage policies:** The results are
    filtered by the *Governance Authority* to include only those
    *Resource Descriptions* for which the access and usage policies
    permit the *Consumer* (and potentially the specific *End User* of
    the *Consumer*) to access and use the associated resource.

4.  **Send results:** The *Governance Authority* sends the filtered
    search results back to the participant’s system, showing only the
    *Resource Descriptions* they are permitted to access.

5.  **Access results:** The results of the search query are accessed by
    the *Consumer*.

6.  **The Consumer selects one of the resources:** The *Consumer*
    accesses and consults the Usage Contract template identifying the
    terms and conditions related to the use of selected resource it has
    discovered in the Dataspace's Catalogues and decides whether or not
    to consume the resource.

### BP - 07B - Consumer establishes a Usage Contract Agreement with the Provider for selected Catalogue items

This Business Process outlines the tasks and decisions required for
*Consumers* to establish a Usage Contract Agreement with a *Provider*,
which is necessary when the former wants to consume a data, application,
or infrastructure resource offered by the latter. Usage Contract
Agreements must be in place before the resource that is offered can be
consumed. Not only do such contracts ensure that *Consumers* agree to
the licensing that is proposed by the *Provider*, but they also specify
for both parties their rights, limits and obligations (e.g., price,
limit of purpose, data retention, SLA). Both the *Consumer* and the
*Provider* are legally bound to the Usage Contract Agreement by their
signature. Hence, Usage Contract Agreements are typically established at
two junctures. First of all, contracts are set each time a *Consumer*
decides to consume a new resource of a *Provider.* Secondly, they are
established when an existing contract between a *Consumer* and a
*Provider Contract* has expired (contracts are immutable, when a
*Consumer* wants to continue to use a resource a new contract should be
established which means that the process starts all over again).

The following actors are involved in this process: *Consumers,
Providers*

#### Prerequisites business process:

The following prerequisites must be met to enable the process to occur:

-   **Consumer / Provider Onboarded:** Before the *Consumer / Provider*
    can establish a Usage Contract Agreement, they should have
    successfully completed the onboarding business process (Business
    Process – 3A).

-   **End User Authenticated & Authorised:** It is assumed that the *End User*, 
    who is effectively performing the steps in the process, is
    authenticated and has the appropriate role and permissions to
    perform them (Business Process – 3B).

-   **The Provider has added a resource to the Dataspace’s Catalogue:**
    The *Provider* has added a Data, Application, Infrastructure
    resource to the Dataspace’s Catalogue (Business Process – 5A). The
    resource is thus discoverable by the *Consumer.*

-   **The Consumer has searched, discovered and has decided to access a
    Resource in the Dataspace’s Catalogues:** The *Consumer* has
    discovered and selected the resource it needs in the Dataspace’s
    Catalogue, consulted all the terms and conditions described in the
    Usage Contract template associated in the Catalogue offering, and
    has decided to consume the resource offered by
    the *Provider *(Business Process – 6)*.*

#### Business Process Diagram & Steps

This chapter presents a diagram visualising the business process,
labelled with specific steps. Each step is further detailed in the
accompanying 'Step Description'.

<img src="./media/image12.png" style="width:5.80833in;height:8.69167in" />

#### Step Description:

Below there is a detailed description of the steps involved in this
business process. Each step outlines the specific actions and decisions
required to successfully complete the process:

1.  **The Consumer requests a Usage Contract Offer to consume a
    resource:** The *Consumer* wants to use a resource from
    a *Provider* for which a contract is required and for which the
    C*onsumer* does not have a valid contract

2.  **The Provider sends detailed Usage Contract Offer:**
    The *Provider *sends a detailed Usage Contract Offer (which includes
    a usage policy, access policy, SLA, billing, etc.) to the *Consumer*

3.  **The Consumer decides whether it agrees to the terms and
    conditions:** Upon receival of the detailed Usage Contract Offer,
    the *Consumer* decides whether it agrees with the stipulated terms
    and conditions of the *Provider*.

4.  **Agreed?:** If the *Consumer* agrees with the terms of the Usage
    Contract Offer, the process continues to <span
    class="underline">step 6</span>. If the *Consumer* disagrees, the
    process continues to <span class="underline">step 5</span>.

5.  **Terminate process:** If the *Consumer* does not agree with the
    terms of the Usage Contract Offer set by the *Provider*, the
    Business Process is terminated, since negotiating the terms of a
    Usage Contract Offer is not in scope of the Simpl-Open.

6.  **The Consumer signs the Usage Contract Offer:** The *Consumer*
    signs the Usage Contract Offer and sends it back to the *Provider*.

7.  **The Provider validates the Usage Contract Offer signed by the
    Consumer:** The *Provider* receives the signed Usage Contract Offer
    from the *Consumer* and validates the validity of the signature and
    the content of the contract.

8.  **Validated?:** In case the *Provider* assesses the Usage Contract
    Offer invalid, the process continues to <span class="underline">step
    9</span>*.* On the other hand, if the *Provider* assesses the Usage
    Contract Offer valid, the process continues to <span
    class="underline">step 10</span>.

9.  **Terminate process:** The *Provider* assesses the Usage Contract
    Offer as invalid and terminates the process. The process continues
    to step <span class="underline">10</span>.

10. **Notify Consumer:** The consumer is notified of the process
    termination and the underlying reason(s) for failure and the
    Consumer is recommended to restart the contracting process.

11. **The Provider creates and signs the Usage Contract Agreement:** The
    Usage Contract Offer has been validated by the *Provider*.
    Consequently, the *Provider* creates and signs the Usage Contract
    Agreement (which contains the Usage Contract Offer signed by the
    Consumer) on their side and therefore formally agrees to it.

12. **The Provider persists the Usage Contract Agreement:** The Usage
    Contract Agreement that stipulates the use of the specific resource
    under the terms stipulated in the contract between the *Consumer*
    and the *Provider* is established. The Provider persists it in its
    Simpl-Open agent to be used later for Policy Enforcement, Billing
    and SLA Management.

13. **The Consumer validates the signed Usage Contract Agreement:** The
    *Consumer* receives a copy of the signed Usage Contract Agreement
    from the *Provider* and validates the validity of the signature and
    the content of the Usage Contract Agreement.

14. **Validated?**: In case the *Consumer* assesses the Usage Contract
    Agreement invalid, the process continues to <span
    class="underline">step 5</span>*.* On other hand, if the *Consumer*
    assesses the Usage Contract Agreement valid, the process continues
    to <span class="underline">step 14</span>.

15. **The Consumer persists the Usage Contract Agreement:** The Provider
    persists the Usage Contract Agreement it in its Simpl-Open agent to
    be used later for Policy Enforcement, Billing and SLA Management.
    From this point, the logging and monitoring related to the contract
    (which supports the usage in line with the usage policy, the
    billing, the SLAs) in terms of the consumption of a resource starts.

### BP – 08 – Consumer consumes an infrastructure resource from the provider

This business process covers the access and consumption of an
infrastructure resource by a *Consumer* that is provided by an
*Infrastructure Provider*. Consumers can consume data, applications, and
infrastructure resources. This business process focusses on
infrastructure consumption while data and application consumption are
treated under business process 09A.  

The following actors are involved in the process: *Governance
Authority*, *Provider*, and *Consumer*.

#### Prerequisites:

The prerequisites for this business process are outlined below. These
prerequisites must be met to enable the process to occur:

-   **Consumer / Provider Onboarded:** Before the *Consumer / Provider*
    can consume / provide any of the available resources, they should
    have successfully completed the onboarding business process
    (Business Process – 3A);

-   **Consumer / Provider Authenticated & Authorised:** It is assumed
    that both the *Consumer* and *Provider* are authenticated and have
    the appropriate role and permissions to perform the necessary
    actions (Business Process – 3B);

-   **Resource description is present in the catalogue:** A *Resource
    Description* must be published in the catalogue for the *Consumer*
    to find a resource on the dataspace (Business Process – 05). As
    such, it is assumed that the *Consumer* has searched in the
    catalogue and found the *Resource Description* (Business Process -
    06).

#### Business Process Diagram & Steps

This chapter presents a diagram visualising the business process,
labelled with specific steps. Each step is further detailed in the
accompanying 'Step Description'.

 <img src="./media/image13.png" style="width:6.2in;height:4.40833in" />

#### Step Description:

Below is a description of the steps involved in this business process.
Each step outlines the specific actions and decisions required to
successfully complete the process:

1.  **Request infrastructure:** The *Consumer* requests the
    infrastructure resource from the *Infrastructure* *Provider*.

2.  **BP - 07B - Consumer establishes a Usage Contract with the Provider
    for selected Catalogue items (optional):** If the infrastructure
    resource has controlled access, the *Consumer *and *Infrastructure
    Provider* establish a formal agreement that outlines the terms and
    conditions for using the requested infrastructure. This contract
    includes details such as the duration of access, permitted uses, and
    any associated fees. The entire process can be seen in business
    process - 07.

3.  **Deploy requested infrastructure resource:** The *Infrastructure*
    *Provider* deploys and configures the infrastructure resources to an
    infrastructure tenant dedicated to the specific consumer.

4.  **Apply access policy and usage contract:** The *Infrastructure*
    *Provider* applies the access policy and usage contract of the
    *Consumer* to ensure compliance with predefined rules and
    agreements.

5.  **Provide access to infrastructure resource:** The *Infrastructure*
    *Provider* applies the access control rules and provides the
    *Consumer* with the right access credentials.

6.  **Access the resource:** The *Consumer* accesses the infrastructure
    resource and is able to consume the resource for its intended
    purpose. the access is granted based on the contractual details
    (including the access policies and other contractual terms).

### BP – 09A – Consumer consumes a data resource from the provider

This business process covers the access and consumption of a data
resource by a *Consumer* that is provided by a *Data Provider*. *Data
Providers* are able to grant *Consumers* full or restricted access to
a data resource. The extent to which a *Consumer* has access to a data
resource simultaneously determines how that dataset is made available
and transferred. These scenarios are described below.

#### Scenarios:

**Scenario 1: the *Consumer* has full and direct access to the dataset**

In this case, the *Consumer* gets full and direct access to the dataset
from the *Data Provider* since the data is allowed to leave the secure
environment. *Consumer* access rights are determined by the usage and
access policies, which are already defined by the Data Provider. These
policies are checked during the initial access and can be automatically
enforced before the data resource has been downloaded by the *Consumer*
(e.g., the policy sets criteria regarding the type of *Consumers* that
are allowed to download the dataset). Once a data resource has been
downloaded by the *Consumer*, the usage policy can only be enforced by
means of legal action and based on the legally binding contract. The
Data Provider can provide access to the dataset using various methods
(e.g., direct download link, file transfer via various existing methods,
email, etc.).

**Scenario 2: the *Consumer* has restricted access to the dataset
(Secured via Apps)**

In this case, the data is not allowed to leave the secure environment.
The *Consumer* gets access to an application, which has processing
capabilities on the data (e.g., aggregated view on the data or
visualisations). The *Consumer* requests the *Data Provider* for access
to the data resource (with the restrictions). In case dedicated
infrastructure instances have been provisioned to host the data and
applications, the *Consumer* receives access to restricted endpoints to
the application and not directly to the infrastructure instance or the
data storage.

The following actors are involved in the process: *Governance
Authority*, *Data Provider*, and *Consumer*.

#### Prerequisites:

The prerequisites for this business process are outlined below. These
prerequisites must be met to enable the process to occur:

-   **Consumer / Provider Onboarded:** Before the *Consumer / Provider*
    can consume / provide any of the available resources, they should
    have successfully completed the onboarding business process
    (Business Process – 3A);

-   **End User Authenticated & Authorised:** It is assumed that the *End
    User*, who is effectively performing the steps in the process, is
    authenticated and has the appropriate role and permissions to
    perform them (Business Process – 3B);

-   **Resource description is present in the catalogue:** A *Resource
    Description* must be published in the catalogue for the *Consumer*
    to find a resource on the dataspace (Business Process – 05). As
    such, it is assumed that the *Consumer* has searched in the
    catalogue and found the *Resource Description* (Business Process -
    06).

#### Business Process Diagram & Steps:

This chapter presents a diagram visualising the business process,
labelled with specific steps. Each step is further detailed in the
accompanying 'Step Description'.

<img src="./media/image14.png" style="width:4.25833in;height:5.37256in" />

#### Step Description:

Below is a description of the steps involved in this business process.
Each step outlines the specific actions and decisions required to
successfully complete the process:

1.  **Request dataset:** The *Consumer* initiates the process by
    requesting a specific dataset from the *Data Provider*. This request
    is based on the information found in the catalogue, which was
    previously searched and identified by the *Consumer*.

2.  **BP - 07B - Consumer establishes a Usage Contract with the Provider
    for selected Catalogue items (optional):** If the data resource has
    controlled access, the *Consumer* and *Data Provider* establish a
    formal agreement that outlines the terms and conditions for using
    the requested data. This contract includes details such as the
    duration of access, permitted uses, and any associated fees. The
    entire process can be seen in business process - 07.

3.  **Verify access policy:** The *Data Provider* verifies the
    *Consumer’s* credentials and the resource's access policies to
    ensure that they are authorised to access the requested dataset. 

4.  **Access?:** A decision point where the *Data Provider* determines
    whether the *Consumer* has the necessary permissions to access the
    dataset. If access is granted, the continuation of the process
    depends on whether the *Consumer* has been granted full access
    (scenario 1) or restricted access (scenario 2) to the data resource.
    Furthermore, in case of a full access, the continuation of the
    process also depends on whether the *Consumer* downloads the data
    resource and consumes it on its own infrastructure (scenario 1a) or
    whether the *Consumer* consumes the dataset via the infrastructure
    of an *Infrastructure Provider* (scenario 1b). If no access has been
    granted, the process continues to <span class="underline">step
    5</span>.

5.  **Terminate process:** If the *Consumer* does not have the required
    permissions or fails the access policy check, the process is
    terminated, and the *Consumer* is notified.

6.  **Choose access scenario according to access policy: **The Customer
    is able to choose either one on or both of the access scenario based
    on what is allowed by the access policy.

7.  **Scenario choice?: **A decision point where the *Customer*
    determines which access scenario it utilises. If the Customer
    chooses scenario they continue to <span class="underline">step
    8</span> for full and direct access to the dataset. If they decide
    to utilise scenario 2 then they continue to <span
    class="underline">step 10</span> for restricted access to the
    dataset secured via an application.

8.  **Provide endpoint for consumption:** The *Data Provider* provides
    the *Consumer* with a specific endpoint (for example, an URL or API)
    from which the dataset can be accessed or downloaded.

9.  **Download data:** The *Consumer* downloads the dataset directly
    from the provided endpoint.

10. **Provide access to the application to the Consumer:** The *Data
    Provider* grants the *Consumer* limited access to the application or
    specific endpoints on the infrastructure instance.

11. **Access data resource over application:** The *Consumer* accesses
    the data resource through the application/endpoint provided by the
    *Data Provider*, ensuring the *Consumer* is only able to use the
    data in compliance with access restrictions and usage policies.

Functional Architecture/Capabilities
------------------------------------

The conceptual architecture of Simpl-Open was already described in the
[Architecture Vision
Document](https://ec.europa.eu/newsroom/dae/redirection/document/86241)
of the Simpl Preparatory Study. The capabilities of Simpl-Open and the
building blocks that support these capabilities are presented.

The following figure presents, as reference, an overview of the
conceptual architecture (capabilities), built around four layers: the
data layer, the infrastructure layer, the administration layer and the
governance layer.

<img src="./media/image15.png" style="width:6.98333in;height:2.725in" />

For a complete description of these capabilities and the building blocks
composing them, please refer to the [Architecture Vision
Document](https://ec.europa.eu/newsroom/dae/redirection/document/86241).

On top of the capabilities already defined in the architecture vision,
the following capabilities have been added:

<table>
<thead>
<tr class="header">
<th><strong>Capability</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Authorisation and Authentication features</td>
<td>Providing more granularity features to meet the required granularity imposed by the Tiering and the Options.</td>
</tr>
<tr class="even">
<td>Application Framework related capabilities</td>
<td><p>Provides the necessary capabilities for the data spaces to deploy the services in accordance with the proposed architecture.</p>
<p>E.g. API Gateway, circuit breaker, service mesh, etc.</p></td>
</tr>
<tr class="odd">
<td>Policy Enforcement</td>
<td>To ensure that all usage policies are effectively enforced within the data spaces.</td>
</tr>
</tbody>
</table>

The following figure presents an updated view of the functional
architecture of Simpl-Open. This figure represents a single agent node,
but every participant, according to its assigned role(s), will deploy a
subset of the required capabilities for its needs.

<img src="./media/image16.png" style="width:9.58333in;height:6.575in" />

The architecture of Simpl-Open follows a loosely coupled self-contained
architecture which groups components into building blocks, capability by
capability.  This approach permits the deployment the Simpl-Open agent
in different in different flavours depending on the type of participant,
e.g. an Infrastructure Provider requires a different subset from the
full Simpl-Open stack than a Data Provider. This modular architecture
within a data space is presented on the following figure:

<img src="./media/image17.png" style="width:9.70833in;height:5.29167in" />

To enable the deployment of this modular architecture, Simpl-Open uses a
Capability Manager which allows for selective inclusion of capabilities,
infrastructure components and features; as depicted on the following
figure:

<img src="./media/image18.png" style="width:6.74167in;height:4.625in" />

Once the agent is deployed, it is able to establish trust to other
agents by using the Gaia-X provided trust building mechanisms over SSI
concepts or by using a specific onboarding process associated with the
data space (e.g. issuing an identity certificate), which creates within
the data space a service mesh.  After establishing this, each
participant of the data space can provide over an API gateway the
resources to other participants, which are able to consume it, after
authentication, by using the service mesh capabilities (see following
figure).

<img src="./media/image19.png" style="width:9.59167in;height:3.16667in" />

The same service mesh mechanism allows as well to federate across data
spaces, as depicted on the following figure:

<img src="./media/image20.png" style="width:9.45833in;height:5.51667in" />

### Scope covered by the MVP

Below figure depicts the capabilities that will be (partially)
implemented as part of the MVP (December 2024):

<img src="./media/image21.png" style="width:7.14167in;height:4.775in" />

The current version of this document depicts the architecture of the MVP
only and as such, following sections only focusses on components
implementing the capabilities mentioned above as being in scope of the
MVP.

Placeholders have also been added for content that will be made
available after the MVP, with clear disclaimers at the beginning of the
respective sections.

Functional Deployment Views
---------------------------

The deployment view for MVP (December 2024 release) will be confirmed
end of September 2024.

This chapter present the "Draft" deployment views for the
functionalities that we expect to be deployed on the Simpl-Agent
following the Dataspace participant role:

-   Governance Authority;

-   Data Provider;

-   Application Provider;

-   Infrastructure Provider;

-   Consumer.

### Governance Authority

<img src="./media/image22.png" style="width:9.51667in;height:5.79167in" />

### Data Provider

<img src="./media/image23.png" style="width:7.15833in;height:5.05833in" />

### Application Provider

<img src="./media/image24.png" style="width:7.10833in;height:5.00833in" />

### Infrastructure Provider

<img src="./media/image25.png" style="width:7.23333in;height:5.16667in" />

### Consumer

<img src="./media/image26.png" style="width:6.775in;height:4.125in" />

Simpl-Open Application Architecture
===================================

Simpl-Open Application Architecture develops the target application
architecture of Simpl-Open that enables the business architecture and
the architecture vision, in a way that addresses the requirements.

It identifies architecture components through following views:

<table>
<thead>
<tr class="header">
<th><strong>View</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Application Components Static View</td>
<td>Provide a view of the application "Solution", with all the main components and interactions, using a business process-based approach.</td>
</tr>
<tr class="even">
<td>Application Components Dynamic View</td>
<td>Provide a dynamic view on how application components are used to satisfy different workflows, using a business process-based approach.</td>
</tr>
<tr class="odd">
<td>Application Deployment View</td>
<td>Provides an aggregated view of the different components (cross BPs) per Simpl-Open agent type (Governance Authority, Data Provider, Infrastructure Provider, Application Provider, Consumer).</td>
</tr>
</tbody>
</table>

Next to these architecture views, are provided:

-   Workflows - technical information flows, not identified as business
    processes, which explain how a specific sequence/composition of
    application components could satisfy a business process
    implementation, with clear distinction of human and
    machine* *actors;

-   Interfaces - describes APIs and/or UIs for each relevant
    architecture component presented in above views.

The following figure presents an overview of the application
architecture components, grouped by L0 business process of the business
architecture:

<img src="./media/image27.png" style="width:6.74167in;height:3.14167in" />

Detailed Workflows
------------------

Provide more insight related to the Business Process, with clear
distinction of ***<span class="underline">Human and Machine</span>***
actors.

<table>
<thead>
<tr class="header">
<th><strong>Workflows</strong></th>
<th><strong>Timing</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>01xyz - Setup of Dataspace: Role of Governance Authority</td>
<td>Q4 (still TBD end of September, only basic editor functionality)</td>
</tr>
<tr class="even">
<td>02xyz - Setup of ID/Trust, Catalogues and Vocabulary</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>03A - Onboarding Tier II: Registered Participant</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>03B - Onboarding Tier I: Directory connection/mapping on Participant's Organisation</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>04A - Registration of "Individual" Participants: Onboarding Tier II</td>
<td>On Hold</td>
</tr>
<tr class="even">
<td>04B - Registration of "Individual" Participants: Onboarding Tier I</td>
<td>On Hold</td>
</tr>
<tr class="odd">
<td>05A - Add Resource to Catalogue</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>05B - Editor of Catalogue related SD/Objects</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>05C- Editor of Contract related SD/Objects</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>06 Consumers search Resources on Dataspace’s Catalogues</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>08 Consumers selects and uses a Catalogue Resource from the Infrastructure Provider</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>12A - Update of Existing SD (as combination of Change Status of SD, Retrieve SD Administrative Metadata, Retrieve SD Full)</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>12B - Local Node Logging, Monitoring (collection and visualisation of events)</td>
<td></td>
</tr>
</tbody>
</table>

### *WF – 12B – Single node logging & monitoring*

This workflow depicts the collecting, standardising, and storing of logs
and metrics, monitoring of the Simpl-Agent, and the visualisation and
reporting of data. The logs include gathering metrics like performance
data, error logs, and usage statistics. Furthermore, visualisations and
reports provide insights into system performance and user activities.
This workflow is applicable to all the Participants, namely the
Consumers, Providers and the Governance Authority.

 The actor involved in this process is the: *Participant*.

#### Prerequisites:

The prerequisites for this workflow are outlined below. These
prerequisites must be met to enable the process to occur:

-   **Participant Onboarded:** Before the *Participant* can log &
    monitor its Simpl-Agent, they should have successfully completed the
    onboarding business process (Business Process – 3A).

#### Workflow Diagram & Steps

This chapter presents a diagram visualising the workflow, labelled with
specific steps. Each step is further detailed in the accompanying 'Step
Description'.

<img src="./media/image28.png" style="width:4.59167in;height:8.11667in" />

#### Step Description:

Below is a description of the steps involved in this workflow. Each step
outlines the specific actions and decisions required to successfully
complete the workflow:

1.  **Continuously generate logs & metrics:** Continuously produce logs
    and metrics within the various components of the Simpl-Agent;

2.  **Collect logs & metrics:** Gather metrics from the Simpl-Agent.
    These metrics cover technical logs (e.g., performance data),
    business logs (e.g., business actions), and infrastructure metrics.
    (e.g., usage statistics);

3.  **Standardise log format:** Convert all collected logs into a
    consistent format to facilitate analysis and integration with other
    monitoring tools;

4.  **Persist logs & metrics:** Persist the collected logs and metrics
    in a durable, accessible location for future analysis and access;

5.  **Retrieve service health:** Check the current status and health of
    services running within the Simpl-Agent;

6.  **Monitor Simpl-Agent**: Monitor the Simpl-Agent to ensure it is
    functioning correctly, tracking the usage, its performance, and any
    errors or warnings;

7.  **Generate alerts**: Alerts get generated when predefined thresholds
    exceeded;

8.  **Visualise logs:** Perform queries and provide aggregated views
    (e.g., table, diagrams, etc.) of the collected logs to identify
    patterns, trends, and anomalies;

9.  **Generate reports:** Compile the logged data into reports to
    provide insights (e.g., system performance, user activities, and
    issues encountered);

10. **Visualise reports:**  Access the reports via the interface and UI,
    and use visualisations from the reports to make the data more
    accessible;

11. **Export reports:** Export of generated reports in various formats
    for sharing and further analysis.

#### Types of logs - Reference model

The following table identifies the different types of logs that can be
generated by an IT system together with their definition/description:

<table>
<thead>
<tr class="header">
<th><strong>Grouping</strong></th>
<th><strong>Type of logs</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>Business logs</strong></td>
<td>Business logs</td>
<td>Record significant events or actions (related to steps within a business process or other functional use cases) that occur within a system, typically used for security, audit, and troubleshooting purposes.</td>
</tr>
<tr class="even">
<td><strong>Technical logs</strong></td>
<td>Application logs</td>
<td>Record events and activities generated by an application during its runtime, typically used for troubleshooting, monitoring performance, and auditing activities within the application.</td>
</tr>
<tr class="odd">
<td></td>
<td>Database logs</td>
<td>Record events and activities generated by a database (queries, transactions, schema changes), typically used for troubleshooting, ensuring data integrity and auditing access.</td>
</tr>
<tr class="even">
<td></td>
<td>System logs</td>
<td>Record events and activities generated by the operating system (OS) and system-level processes. These logs provide valuable information for monitoring system health, diagnosing issues, and ensuring security. System logs can include: low-level system events (kernel event, hardware error), system-level events (service startups/shutdowns/failure), authentication and authorisation events (login attempts, privilege escalation).</td>
</tr>
<tr class="odd">
<td></td>
<td>Network logs</td>
<td>Record events and activities related to network traffic, devices, and communications within a network. These logs are essential for monitoring network health, diagnosing issues, and ensuring security. Network logs can include: firewall logs (allowed/denied connections, intrusion detection alerts, security policy violations), router and switch logs (device startups, interface status changes, routing protocol updates), DNS logs (queries/responses, cache activity, DNS server configuration changes and errors), proxy logs (user access, URL requests, content filtering, bandwidth usage) and network traffic logs (packet-level data, including source and destination IP addresses, port numbers, protocols, packet payloads).</td>
</tr>
<tr class="even">
<td></td>
<td>Security logs</td>
<td>Security logs are not a distinct type of log, they are a subset of all the other logs listed above, which allow to detect and respond to security incidents effectively.<br />
Ex: Intrusion detection alerts, security policy violations, anti-virus scans.</td>
</tr>
<tr class="odd">
<td><strong>Infrastructure metrics</strong></td>
<td>Infrastructure metrics</td>
<td>A metric is a piece of data that has a name, optional labels, and a value. It is not a log per-se, as they need to be retrieved by periodically scrapping an endpoint of the host system (pull instead of push paradigm). Once retrieved, the information is then persisted as a log.</td>
</tr>
<tr class="even">
<td><strong>Health check</strong></td>
<td>Health check</td>
<td>A health check is a procedure that helps to determine if a component is functioning correctly or not. Just like infrastructure metrics, health checks are not logs per-se, it is an API exposed by each component to return a simple status on the health of the component, which is queried periodically.</td>
</tr>
</tbody>
</table>

For the sake of simplicity, application, database, system, network and
security logs are grouped under the more generic term of **Technical
Logs**.

#### Use Cases and Types of Logs

<table>
<thead>
<tr class="header">
<th><strong>Use case</strong></th>
<th><strong>Type of logs required</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Log and monitor business actions, mostly for audit purposes.</td>
<td>Business logs</td>
<td>A business log in this case represents a specific step in a business process that is relevant/meaningful to be tracked. E.g. Submission of an onboarding request.</td>
</tr>
<tr class="even">
<td>Log and monitor consumption of a resource (infra/data/app) for various reasons (billing, audit, policy enforcement, regulations compliance ...).</td>
<td>Infrastructure metrics</td>
<td>Depending on the type of data or infrastructure resource that is being consumed, different metrics can be relevant: CPU, RAM, I/O, transfer speed, ...</td>
</tr>
<tr class="odd">
<td></td>
<td>Technical logs</td>
<td>For application usage and for some data usage cases, application and database logs will give information on what is being done with the data/application.</td>
</tr>
<tr class="even">
<td>Log and monitor the usage of a Simpl-Open agent (of its components) for the purposes of audit and troubleshooting.</td>
<td>Technical logs</td>
<td>All types of technical logs are relevant for troubleshooting purposes and some may also be relevant for audit.</td>
</tr>
<tr class="odd">
<td></td>
<td>Business logs</td>
<td>A business log is generated for each incoming and outgoing operation at the boundaries of the agent (communication towards Tier 1 or Tier 2 users).</td>
</tr>
<tr class="even">
<td></td>
<td>Infrastructure metrics</td>
<td>Infrastructure metrics generated by the deployed components of the agent (CPU, RAM, Disk, ...).</td>
</tr>
<tr class="odd">
<td>Monitor the health of the Simpl-Open agent.</td>
<td>Health check</td>
<td>Health is not logged but only monitored (the monitoring queries each technical component in real time to get its health status).</td>
</tr>
</tbody>
</table>

Application Components Views
----------------------------

<table>
<thead>
<tr class="header">
<th><strong>ID</strong></th>
<th><strong>Architecture Components View</strong></th>
<th><strong>Timing (architecture)</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>ACV 03A</td>
<td>ACV 03A - Onboarding of a participant - Tier II</td>
<td>Available</td>
</tr>
<tr class="even">
<td>ACV 03B</td>
<td>ACV 03B - Onboarding Tier 1: Organisation Local IDP(Directory) Connection/Mapping</td>
<td>Available</td>
</tr>
<tr class="odd">
<td>ACV 04A</td>
<td>ACV 04A - Onboarding Tier II: Node for onboard Individual Participant</td>
<td>Currently on-hold</td>
</tr>
<tr class="even">
<td>ACV 04B</td>
<td>ACV 04B - Onboarding Tier I: for Individuals not affiliated to Organisation</td>
<td>Currently on-hold</td>
</tr>
<tr class="odd">
<td>ACV 05A</td>
<td>ACV 05A - Add or Update Resource (Publish) on Catalogue</td>
<td>Available</td>
</tr>
<tr class="even">
<td>ACV 05C</td>
<td>ACV 05C - Creating new Contract Templates</td>
<td>Draft Available</td>
</tr>
<tr class="odd">
<td>ACV 06</td>
<td>ACV 06 - Search on Catalogue (I,D,A)</td>
<td>Available</td>
</tr>
<tr class="even">
<td>ACV 07A</td>
<td>ACV 07A Consumers establish a Contract with the Provider for selected Catalogue items (Infrastructure)</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>ACV 07B</td>
<td>ACV O7B Consumers establish a Contract with the Provider for selected Catalogue items (Data/Application)</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>ACV 08</td>
<td>ACV 08 - Infrastructure Resource Consumption</td>
<td>Available</td>
</tr>
<tr class="odd">
<td>ACV 09A</td>
<td>ACV 09A Consumers selects and uses a Catalogue Resource from the Provider (Data)</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>ACV 09B</td>
<td>ACV 09B Consumers selects and uses a Catalogue Resource from the Provider (Application)</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>ACV 12B</td>
<td>ACV 12B - Local Node Logging, Monitoring (collection and visualisation of events)</td>
<td>Available</td>
</tr>
<tr class="even">
<td>ACV 12C</td>
<td>ACV12C - Dataspace Consolidation of Logging and Monitoring (collection and visualisation of events)</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>AV 12D</td>
<td>ACV 12D - Audit by Governance Authority</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>AV 12E</td>
<td>ACV 12E - Billing of Catalogue Resources Utilisations</td>
<td>Q4</td>
</tr>
</tbody>
</table>

### ACV 03A - Onboarding of a participant - Tier II

#### Application Components Static View

The Tier 2 onboarding process requires actions on both the Governance
Authority and the applicant's sides. On the Governance Authority side,
it involves the Identity Provider, Onboarding, Security Attributes
Provider, Authorisation, User & Roles, and Authentication Provider
modules. On the applicant's side, it involves the Authorisation and
Credential Storage components.

The onboarding flow within the Simpl-Open Agent of the Governance
Authority starts with the Authorisation module, which creates a
temporary Tier 1 credential for the applicant to submit the onboarding
request. To complete this creation, the Authorisation module interacts
with the Authentication Provider and User & Roles modules.

Specifically, the Onboarding module is the core for managing onboarding
requests. This is where the applicant creates their request, and the
Governance Authority Tier 2 authorisation operator approves or rejects
them.

This approval changes the status of the application request to
"approved". The applicant should then create its own keypair to be
associated with the credential and submit the public key to the
governance authority which triggers the creation of a Tier 2 credential
by the Identity Provider module. This module not only creates and stores
the credential but also returns it to the participant and verifies its
validity.

The Security Attributes Provider module registers the participant's
attributes upon approval of their onboarding request.

The onboarding flow is completed within the participant's Simpl-Open
Agent, where the Authorisation module manages the installation of the
credential within secure storage.

[International Data Spaces Association -
DAPS](https://github.com/International-Data-Spaces-Association/IDS-G/tree/main/Components/IdentityProvider/DAPS)
is used as reference specifications to build the Security Attributes
Provider.

<img src="./media/image29.png" style="width:6.50833in;height:8.84167in" />

#### Application Components Dynamic View

A new participant in a data space – whether a data provider, application
provider, infrastructure provider, or consumer – begins by registering
itself and obtaining a temporary Tier 1 credential.

Using the Tier 1 credential, the new participant submits an onboarding
request by completing the required information forms.

The onboarding application is then processed by the Governance
Authority* *and either approved or rejected. Note that only the approval
or rejection is implemented in Simpl-Open, however definition and
examination of the onboarding application documentation should be
supported by the data space through other channels.

Assuming the onboarding request gets approved, the new participant
creates a Tier 2 key pair and begins the process of obtaining a valid
identity credential for its Simpl-Open Agent. This credential proves the
‘identity’ of the installed Simpl-Open Agent and enables secure
communication with other data space participants. Simpl-Open Agents will
only permit communication with other network participants that hold a
valid identity credential.

After the participant has successfully acquired a valid identity
credential, they proceed to install this credential within their
Simpl-Open Agent. This installation process involves integrating the
credential into the agent’s system, ensuring that it is properly
recognised and authenticated.

##### Onboard a Participant

<img src="./media/image30.png" style="width:5.53333in;height:9.24167in" />

### ACV 03B - Onboarding Tier 1 - Organisation Local IDP(Directory) Connection/Mapping

#### Application Components Static View

The Tier 1 onboarding process involves the Authentication Provider and
User & Roles modules.  
The Authentication Provider establishes federation with the
participant's local Identity Provider (IdP), allowing the participant to
use existing users from their directory within the Simpl-Open Agent.   
The User & Roles module handles role management and assigns roles to the
participant's users. It retrieves user information from the
Authentication Provider module and saves the User-Role pairing in the
database.

<img src="./media/image31.png" style="width:6.35in;height:5.43333in" />

#### Application Components Dynamic View

##### Connect/map Organisation Local IDP(Directory)

After successful completion of 03B, the participant must federate the
local identity provider to the Authentication provider module of the
Simpl-Open Agent. This step is crucial as it ensures that the Simpl-Open
Agent can accurately verify and manage existing users identities.  
Finally, the new participant is responsible for assigning users to their
respective roles within the Simpl-Open Agent for their organisation.
This assignment ensures that each user has the appropriate access and
permissions to perform their tasks effectively.

<img src="./media/image32.png" style="width:6.5in;height:5.95833in" />

### ACV 05A - Add or Update Resource (Publish) on Catalogue

#### Application Components Static View

Remark on Catalogue Deployments

In the current architecture view the catalogues are depicted as separate
components, but the component is the same for each, yet a different
schema is used for each. The reason the catalogue is deployed multiple
times is for testing purposes. The way this is deployed is subject to
change. In the future the catalogues (data, infrastructure and
application) may be kept in a single component deployment and can be
separated by the different schemas.

The view shows the static application view of the process to add a
resource (dataset, application or infrastructure) to the respective
catalogues. It shows the main functional components that are involved
into the publication of a self-description to the catalogue. The first
main component is the schema creation component. This component allows
the governance authority agent to define how the schema of the
self-descriptions should look like, i.e. what are the properties. To
this end, they can use the UI or API to create or update configurations
that define how the schema should look like. Those configurations are
automatically transformed into semantic files (ontology and schema) and
stored in a schema registry. The schema is published to the catalogue
and this registry is pulled by the SD Tool on the provider node. Those
schemas are used by the SD Tooling on the Provider Node to support the
provider in defining the self-description over either UI or API. The
policies are part of the self-description and the definition is
supported by a policy creator component. We support two types of
policies:

-   Access Policy: define whether access to a resource is allowed or
    not;

-   Usage Policy: define how a resource might or may not be used.

The policies are serialised in a standard formal format to support
interoperability. The self-descriptions are signed by the signer service
to ensures that the document has not been altered after it was signed
and to authenticate the provider as the author of the self-description.
Both the signed self-description and the related metadata like status,
are published over API to the catalogue (running on the governance
authority node) and stored in databases. 

Any communication/transfer between agents will be done via connectors.
They are responsible to trigger negotiation protocol between both agents
to enable consumption of service offerings.

<img src="./media/image33.png" style="width:6.76667in;height:7.58333in" />

#### Application Components Dynamic View

This section shows the dynamic application view of the publication to
the catalogue, i.e. the process how the functional components interact
to accomplish specific tasks.

Adding to the catalogue is composed of 2 sub-processes:

1.  Define and Publish Self-Description.

2.  Retrieve Self-Description Metadata.

An update on the catalogue is composed of 4 sub-processes:

1.  Retrieve Self-Description Metadata - Optional sub-process to get
    information such as the status of the currently published SD -
    identical to the above.

2.  Retrieve Full Self-Description - Retrieve the currently published SD
    to pre-populate the new SD (Updated Version of the previously
    downloaded SD).

3.  Define and Publish Self-Description - Publish a new offering -
    identical to the above.

4.  Change Self-Description Status - Retire/Deprecate the previous SD.

These 4 sub-processes are described below.

##### Define and Publish Self-Description

This process describes how the self-description can be defined and then
published to the catalogue. The first step is to sync the schemas with
the governance node. Next using the user interface or the API the
provider can define the self-description, either he modifies an existing
self-description as a template or starts with a new one from scratch.
After the self-description is defined a syntax validation checks if the
format is correct and, if not, responds to the user to correct before
publication. Next the self-description is handled by the signing
service. The service signs the self-description with the private key of
the provider and publish the signed self-description to the catalogue.
The final signed self-description is stored locally (on the provider
node) in the wallet as well. The catalogue on the governance node checks
the semantic of the self-description by checking against vocabularies
and if everything is compliant stores the self-description with its
metadata in the catalogue.

<img src="./media/image34.png" style="width:6.225in;height:7.925in" />

##### Retrieve SD Metadata

This process defines how metadata (e.g. status) of the self-description
can be retrieved by the provider. The possible statuses of a
self-description are defined in this documentation
<https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05_FC_CCF/fc_ccf/>.
First the provider over the SD Manager requests the metadata and sends
the ID of the requested self-description to the management service of
the catalogue on the governance authority node. The management service
processes the request and queries the database for the metadata. The
metadata is returned to the provider and displayed to the provider end
user.

<img src="./media/image35.png" style="width:5.86667in;height:5.86667in" />

##### Retrieve Full Self-Description

This process defines how the self-description can be retrieved by the
provider. First the provider over the SD Manager requests the
self-description and sends the ID of the requested self-description to
the management service of the catalogue on the governance authority
node. The management service processes the request and queries the
database for the self-description. The self-description is returned to
the provider and displayed to the provider end user. Optionally can the
self-description be stored on the provider node.

<img src="./media/image36.png" style="width:4.875in;height:6.325in" />

##### Change SD Status

This process defines how the status of the self-description can be
changed by the provider. The possible statuses of a self-description are
defined in this documentation
<https://gaia-x.gitlab.io/technical-committee/federation-services/federation-service-specifications/L05_FC_CCF/fc_ccf/>.
First the provider over the SD Manager requests status change and sends
the ID of the requested self-description to the management service of
the catalogue on the governance authority node. The management service
processes the request and updates the database for the metadata. The
result of the update is returned to the provider and displayed to the
provider end user.

<img src="./media/image37.png" style="width:4.875in;height:4.875in" />

### ACV 05C - Creating new Contract Templates

The content of this section is currently a draft as requirements and
business process for contracts are not clearly defined yet.

#### Application Components Static View

Both contract templates are created and edited by the Governance
Authority using a Contract Template Editor.

The Editor persists the contract template in a Registry sitting at the
Governance Authority side.

The Provider can then pull the templates into its local Template
Datastore which can be used by the SD creation tool.

<img src="./media/image38.png" style="width:5.09167in;height:8.09732in" />

#### Application Components Dynamic View

##### Define Contract Template

<img src="./media/image39.png" style="width:5.71667in;height:5.71667in" />

### ACV 06 - Search on Catalogue (Infrastructure, Data, Application)

#### Application Components Static View

The Catalogue component contains the internal Search engine and
databases that contain the signed Self-Descriptions (SD) and the
corresponding metadata, together with related usage policies and access
policies.

The Vocabulary Datastore contains all available vocabularies that can be
used within the data space. The vocabulary is synchronised with the
Search Client of the Simpl-Open agent where the search is performed and
will be used for defining the search fields in the UI as well as
validating the search parameters.

The access to the catalogue is exposed by an API, that is extended by an
adapter that maps the incoming search parameters to the query language
corresponding to the selected database, as well as the filtering of data
based on access rights of the user according to the access policies in
the self-description. The Policy Engine Component enforces the access
policies.

The Search Client has a Vocabulary Checker component, that uses the
synchronised vocabulary for defining the search fields in the UI as well
as validating the search parameters, that are used in the Search.

Any communication/transfer between agents will be done via connectors.
They are responsible to trigger negotiation protocol between both agents
to enable consumption of service offerings.

<img src="./media/image40.png" style="width:6.21667in;height:8.3in" />

#### Application Components Dynamic View

The process describes the end user searching for a resource in the
catalogue. The end user can either use the quick search or the advanced
search. During the search term definition, the vocabulary checker will
provide autocomplete functionality based on the existing vocabularies.
The search request is sent to the catalogue. The query mapper is
translating the query input to the related databased query language. The
search engine executes the search queries and returns the results. The
returned results are filters based on the access policies provided in
the self-description. The result is then displayed in the end User's
search Client.

<img src="./media/image41.png" style="width:6.41667in;height:5.65833in" />

### ACV 08 - Infrastructure Resource Consumption

Assumptions:

-   Infrastructure of the data space governance authority had been set
    up (agent deployed)

-   Infrastructure of the infrastructure provider had been set up (agent
    deployed);

-   Infrastructure Consumer has been onboarded to the data space (as per
    BPs 03A and 03B) 

-   Infrastructure Consumer is authenticated and has been authorised;

-   Main Infrastructure instance of the infrastructure consumer had been
    set up (agent deployed).

#### Application Components Static View

The following process is describing the mechanism to provision / deploy
an infrastructure resource. The infrastructure provisioning mechanism
contains two major modules:

1.  **Triggering Module** 
    The reason this module is being designed separately is to make it
    more scalable and adaptable in the future (e.g., turning it into a
    connector extension). 

> Functions: 

-   Add Script (to the database and repository);

-   Remove/Invalidate the script (from the repository and database);

-   Retrieve deployment script (from repository/database);

-   Validate Deployment script (hash comparison, to check the script
    integrity and authenticity); 

-   Trigger Execution (via the broker, evoke the Infrastructure
    Provisioning Module);

-   Event Listening (via the broker, checks if the provisioning is
    done);

-   Retrieve access data (via the broker, retrieves access data);

-   Share access data.

2.  **Infrastructure Provisioner**: That asynchronously
    provisions/deploys the infrastructure resource, sets access
    policies, and provides access information. 

Both modules will follow the microservice architecture to provider
proper APIs, to be accessible by other modules of the Simpl-Open agent. 

<img src="./media/image42.png" style="width:9.425in;height:6.33333in" />

#### Application Components Dynamic View

**Triggering Module:**

-   Add Script (to the database and repository).

-   Remove/Invalidate the script (from the repository and database).

-   Retrieve deployment script (from repository/database).

-   Validate Deployment script (hash comparison, to check the script
    integrity and authenticity). 

-   Trigger Execution (via the broker, evoke the Infrastructure
    Provisioning Module).

-   Event Listening (via the broker, checks if the provisioning is
    done).

-   Retrieve access data (via the broker, retrieves access data).

-   Share access data.

<img src="./media/image43.png" style="width:6.125in;height:4.79167in" />

**Script Storage Management Module (Triggering Module's sub-module)**

Script Storage Management Module, a sub-module of the Triggering Module,
is offering the following add/remove functions:

-   **Add Script (to the database and repository) **

> <img src="./media/image44.png" style="width:4.8in;height:3.48333in" />

-   **Remove/Invalidate the script (from the repository and database)**

> <img src="./media/image45.png" style="width:4.8in;height:3.48333in" />
>
> **Bigger picture of the logic of Script Storage Management Module**
>
> <img src="./media/image46.png" style="width:6.125in;height:6.75in" />

### ACV 12B - Local Node Logging, Monitoring (collection and visualisation of events)

The content of this section is currently a draft as requirements and
workflow for monitoring are not clearly defined yet.

This section describes the architecture for Monitoring and Logging,
within a single node (Simpl-Open agent) and does not (yet) consider
inter-nodes setup.

#### Application Components Static View

The diagram presents a static application view of the Monitoring Module.

<img src="./media/image47.png" style="width:4.875in;height:4.8in" />

The monitoring modules collect following elements from each Simpl-Open
application service:

-   Technical logs generated by the application and the underlying
    platform - e.g. access logs, error logs, etc.;

-   Business events generated by the application upon specific triggers
    in the business workflow - e.g. "Participant successfully
    onboarded", "1GB of data transferred";

-   Infrastructure metrics - e.g. CPU utilisation, RAM utilisation,
    etc.;

-   Health checks which are APIs implemented by the application
    components of the Simpl-Open agent to report on the status of the
    service - e.g. HTTP 200 "OK".

Technical logs, which are collected by a log collection agent and
business logs are forwarded to the log ingestion pipeline to standardise
their format before storing them in the logs repository.

Infrastructure metrics are collected by an infrastructure metrics
collection agent which stores them directly in the logs repository.

The logs repository serves as a central hub to feed:

1.  The monitoring space, which displays dashboards built on top of the
    different logs but also queries health endpoints to display their
    status;

2.  The logs visualisation module to run queries on the logs and
    visualise them in a user interface;

3.  The reporting module which includes both a user interface from which
    exports can also be performed, and an API to query logs for other
    purposes such as monitoring federation or billing.

The monitoring space is connected with an alert manager to trigger
alerts based on predefined thresholds.

#### Application Components Dynamic View

Below diagram describes how the components presented above interact with
each other to rend the functionalities.

<img src="./media/image48.png" style="width:6.85833in;height:3.24167in" />

Application Deployment Views
----------------------------

The content presented in this section is a draft based on the currently
available knowledge. The complete views for the MVP (December 2024) will
be provided by end of September 2024 for the GA, Data Provider, Infra
Provider and Consumer. Application Provider view fall behind the scope
of the MVP.

The following diagrams presents an overview of the Application
Architecture for each type of Simpl-Open agent deployment : 

1.  Data Provider.

2.  Governance Authority.

3.  Infrastructure Provider. 

4.  Consumer.

5.  Application Provider (will be provided later).

### ADV 01 - Governance Authority Agent

<img src="./media/image49.png" style="width:6.18333in;height:5.9in" />

### ADV 02 - Data Provider Agent

<img src="./media/image50.png" style="width:6.78333in;height:6.13333in" />

### ADV 03 - Infrastructure Provider Agent

<img src="./media/image51.png" style="width:7.1in;height:6.575in" />

### ADV 04 - Application Provider Agent

### ADV 05 - Consumer Agent

<img src="./media/image52.png" style="width:6.81667in;height:7.60833in" />

Interfaces
----------

The content presented in this section is a draft based on the currently
available knowledge. The complete content for the MVP (December 2024)
will be provided by end of September 2024.

### APIs

completed, planned

<table>
<thead>
<tr class="header">
<th><strong>#</strong></th>
<th><strong>Component</strong></th>
<th><strong>Sync APIs</strong></th>
<th><strong>Async APIs</strong></th>
<th><strong>Agent type</strong></th>
<th></th>
<th></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td></td>
<td></td>
<td><strong>Name</strong></td>
<td><strong>Technical definition</strong></td>
<td><strong>Name</strong></td>
<td><strong>Technical definition</strong></td>
<td></td>
</tr>
<tr class="even">
<td>1</td>
<td>sd-creator-backend</td>
<td><ul>
<li><p><strong>a) getAvailableShapes</strong>: retrieve all available shapes/schemas</p></li>
<li><p><strong>b) getJSON?name=foo.json</strong>: retrieve the specific json-document for a shape/schema</p></li>
<li><p><strong>c)getJsonLd</strong>: create Self-description, (includes syntax verification and calculation of automatic fields)</p></li>
</ul></td>
<td></td>
<td>c: schema-changed</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>2</td>
<td>sd-validation-backend</td>
<td><ul>
<li><p><strong>validateSyntax</strong>: validate the syntax of the given self-description</p></li>
</ul></td>
<td></td>
<td>/</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>3</td>
<td>signer-orchestrator</td>
<td><ul>
<li><p><strong>getStatusSD</strong>: retrieve status of self-description (possible with context message)</p></li>
<li><p><strong>publishSD</strong>: sign and publish self-description</p></li>
<li><p><strong>revokeSD</strong>: revoke self-description</p></li>
<li><p><strong>getPublicationResult</strong>: publication result</p></li>
<li><p><strong>syncSchema: call GA node to get schema changes since offset</strong></p></li>
</ul></td>
<td></td>
<td><p>p: sd-awaiting-signature</p>
<p>c: sd-status-change</p>
<p>c: sd-awaiting-publication</p>
<p>p: schema-changed</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>4</td>
<td>signer-kafka-adapter</td>
<td>/</td>
<td>/</td>
<td><p>c: sd-awaiting-signature</p>
<p>p: sd-status-change</p>
<p>p: sd-awaiting-publication</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>5</td>
<td>signer-service-be</td>
<td><ul>
<li><p><strong>/v1/sign</strong>: sign self-description <a href="https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer/-/blob/ocm-wstack/gen/http/openapi3.json">https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer/-/blob/ocm-wstack/gen/http/openapi3.json</a></p></li>
</ul></td>
<td></td>
<td>/</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>6</td>
<td>catalogue-search-backend</td>
<td><ul>
<li><p><strong>quickSearch</strong>: quick search</p></li>
<li><p><strong>advanceSearch</strong>: advance search</p></li>
</ul></td>
<td></td>
<td>/</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>7</td>
<td>schema-management-backend</td>
<td><ul>
<li><p><strong>changeSchemaConfiguration</strong>: update the yaml configuration</p></li>
<li><p><strong>uploadSchemaConfiguration</strong>: add a new yaml configuration</p></li>
<li><p><strong>revokeSchema</strong>: delete the configuration and remove the schema from the catalogue</p></li>
<li><p><strong>listAvailableSchema</strong>: list all the schemas currently loaded in the catalogue</p></li>
<li><p><strong>transformSchema</strong>: transform the yaml configuration to a semantic schema, publish to the catalogue, inform provider</p></li>
<li><p><strong>syncSchema</strong>: return all the events in topic schema-changed since offset</p></li>
</ul></td>
<td></td>
<td>p: schema-changed</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>8</td>
<td>vocabulary-management-backend</td>
<td><ul>
<li><p><strong>listVocabularies</strong></p></li>
<li><p><strong>removeVocabulary</strong></p></li>
<li><p><strong>UploadVocabulary</strong></p></li>
</ul></td>
<td></td>
<td>/</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>9</td>
<td>xsfc_catalogue</td>
<td><p><a href="https://fc-server.dev.simpl-europe.eu/swagger-ui/index.html#/">https://fc-server.dev.simpl-europe.eu/swagger-ui/index.html#/</a></p>
<ul>
<li><p>a) <a href="https://fc-server.dev.simpl-europe.eu/schemas">https://fc-server.dev.simpl-europe.eu/schemas</a>: get a full list of all vocabularies and schemas stored in the catalogue</p></li>
<li><p>b) <a href="https://fc-server.dev.simpl-europe.eu/schemas">https://fc-server.dev.simpl-europe.eu/schemas</a>: add a vocabulary or schema to the catalogue</p></li>
<li><p>c) <a href="https://fc-server.dev.simpl-europe.eu/schemas/:schemaId">https://fc-server.dev.simpl-europe.eu/schemas/:schemaId</a>: get a specific schema/vocabulary</p></li>
<li><p>d) <a href="https://fc-server.dev.simpl-europe.eu/schemas/:schemaId">https://fc-server.dev.simpl-europe.eu/schemas/:schemaId</a>: delete a schema/vocabulary</p></li>
<li><p>e) <a href="https://fc-server.dev.simpl-europe.eu/self-descriptions/:self_description_hash/revoke">https://fc-server.dev.simpl-europe.eu/self-descriptions/:self_description_hash/revoke</a>: revoke a self-description</p></li>
<li><p>f) <a href="https://fc-server.dev.simpl-europe.eu/self-descriptions/:self_description_hash">https://fc-server.dev.simpl-europe.eu/self-descriptions/:self_description_hash</a>: get the complete self-description</p></li>
<li><p>g) <a href="https://fc-server.dev.simpl-europe.eu/self-descriptions/resource">https://fc-server.dev.simpl-europe.eu/self-descriptions/resource</a>: publish a self-description to the catalogue</p></li>
<li><p>h) <a href="https://fc-server.dev.simpl-europe.eu/query/search">https://fc-server.dev.simpl-europe.eu/query/search</a> sends a cypher query to the Neo4J database for search (used for quick and advanced search)</p></li>
</ul></td>
<td></td>
<td>/</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>10</td>
<td>cataloque-orchestrator</td>
<td><ul>
<li><p><strong>publishSD</strong>: write the publication request to the broker</p></li>
</ul></td>
<td></td>
<td><p>p: sd-publication-request</p>
<p>c: sd-publication-result</p>
<p>p: sd-revokation-request</p>
<p>c: sd-revokation-result</p></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>11</td>
<td>cataloque-kafka-adapter</td>
<td>/</td>
<td></td>
<td><p>c: sd-publication-request</p>
<p>p: sd-publication-result</p></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>12</td>
<td>cataloque-query-mapper-adapter</td>
<td><ul>
<li><p><strong>quickSearch</strong></p></li>
<li><p><strong>AdvancedSearch</strong></p></li>
</ul></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>13</td>
<td>Authentication Provider</td>
<td><strong>OIDC API <a href="https://www.keycloak.org/docs-api/latest/rest-api/index.html">https://www.keycloak.org/docs-api/latest/rest-api/index.html</a></strong></td>
<td></td>
<td></td>
<td></td>
<td>All</td>
</tr>
<tr class="odd">
<td>14</td>
<td>Credential Storage DB for MVP and Vault for future releases</td>
<td><strong>Vault API (Store/Retrieve)<a href="https://developer.hashicorp.com/vault/docs?product_intent=vault">https://developer.hashicorp.com/vault/docs?product_intent=vault</a></strong></td>
<td></td>
<td></td>
<td></td>
<td>All </td>
</tr>
<tr class="even">
<td>15</td>
<td>User Roles</td>
<td><strong>User Roles API</strong></td>
<td><img src="./media/image53.png" style="width:3.475in;height:3.475in" /></td>
<td></td>
<td></td>
<td>All</td>
</tr>
<tr class="odd">
<td>16</td>
<td>Security ID Attributes Provider</td>
<td><strong>Security ID Attributes Provider API</strong></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>17</td>
<td>Identify Provider</td>
<td><strong>Identity Provider API</strong></td>
<td>Governance Authority</td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>18</td>
<td>Onboarding</td>
<td><strong>Onboarding API</strong></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>19</td>
<td>catalogue-schema-backend</td>
<td><p><strong>getJSON: </strong>retrieve the specific json-document for the advanced search form</p>
<p><strong>getAvailableShapesCategorized: </strong>show all available schema for advanced search</p></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

### User Interfaces

Logical Data Model
------------------

The content presented in this section is a draft based on the currently
available knowledge. The complete content for the MVP (December 2024)
will be provided by end of September 2024.

This section will describe the logical data model for custom built
components of architecture.

For OSS (reusable) components, a link to their data model (logical
and/or physical) is given on Technology Open Source Products section,
under Simpl-Open Technology Architecture.

Simpl-Open Technology Architecture
==================================

Simpl-Open Technology Architecture develops the target technology
architecture that enables the application architecture to be delivered
through technology components and technology services. Each application
component is mapped to a technology implementing the capabilities.

It identifies technology components through following views:

<table>
<thead>
<tr class="header">
<th><strong>View</strong></th>
<th><strong>Description</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Mapping of Application to Technology</td>
<td>Provides a correlation between the application components and the technologies used to implement them.</td>
</tr>
<tr class="even">
<td>Technology Components Static View</td>
<td>Provide a view of the technology components that support the implementation of the application components, using a business process-based approach.</td>
</tr>
<tr class="odd">
<td>Technology Components Dynamic View</td>
<td>Provide a dynamic view (sequence diagrams) on how technology components are used to satisfy different workflows, using a business process-based approach.</td>
</tr>
<tr class="even">
<td>Technology Deployment View</td>
<td>Provides an aggregated view of the different technology components (cross BPs) per Simpl-Open agent type (Governance Authority, Data Provider, Infrastructure Provider, Application Provider, Consumer).</td>
</tr>
</tbody>
</table>

Next to these architecture views, are provided:

-   Table of OSS Technology - with reasons for selecting them and links
    to existing documentation such as data models and installation
    guides;

-   Additional detailed technical specification about capabilities.

Technology Components Views
---------------------------

<table>
<thead>
<tr class="header">
<th><strong>ID</strong></th>
<th><strong>Architecture View (link to dedicated section)</strong></th>
<th><strong>Timing</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>TCV 03A</td>
<td>TCV 03A - Onboarding of a participant - Tier II</td>
<td>Available</td>
</tr>
<tr class="even">
<td>TCV 03B</td>
<td>TCV 03B - Onboarding Tier 1: Organisation Local IDP(Directory) Connection/Mapping</td>
<td>Available</td>
</tr>
<tr class="odd">
<td>TCV 04A</td>
<td>TCV 04A - Onboarding Tier II: Node for onboard Individual Participant</td>
<td>Currently on-hold</td>
</tr>
<tr class="even">
<td>TCV 04B</td>
<td>TCV 04B - Onboarding Tier I: for Individuals not affiliated to Organisation</td>
<td>Currently on-hold</td>
</tr>
<tr class="odd">
<td>TCV 05A</td>
<td>TCV 05A - Add or Update Resource (Publish) on Catalogue</td>
<td>Available</td>
</tr>
<tr class="even">
<td>TCV 05C</td>
<td>TCV 05C - Creating new Contract Templates</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>TCV 06</td>
<td>TCV 06 - Search on Catalogue (I,D,A)</td>
<td>Available</td>
</tr>
<tr class="even">
<td>TCV 08</td>
<td>TCV 08 - Infrastructure Resource Consumption</td>
<td>Available</td>
</tr>
<tr class="odd">
<td>TCV 07A</td>
<td>TCV 07A Consumers establish a Contract with the Provider for selected Catalogue items (Infrastructure)</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>TCV 07B</td>
<td>TCV O7B Consumers establish a Contract with the Provider for selected Catalogue items (Data/Application)</td>
<td>Q4</td>
</tr>
<tr class="odd">
<td>TCV 09A</td>
<td>TCV 09A Consumers selects and uses a Catalogue Resource from the Provider (Data)</td>
<td>Q4</td>
</tr>
<tr class="even">
<td>TCV 09B</td>
<td>TCV 09A Consumers selects and uses a Catalogue Resource from the Provider (Application)</td>
<td>After MVP</td>
</tr>
<tr class="odd">
<td>TCV 12B</td>
<td>TCV 12B - Local Node Logging, Monitoring (collection and visualisation of events)</td>
<td>Available</td>
</tr>
<tr class="even">
<td>TCV 12C</td>
<td>TCV 12C - Dataspace Consolidation of Logging and Monitoring (collection and visualisation of events)</td>
<td>After MVP</td>
</tr>
<tr class="odd">
<td>TCV 12D</td>
<td>TCV 12D - Audit by Governance Authority</td>
<td>After MVP</td>
</tr>
<tr class="even">
<td>TCV 12E</td>
<td>TCV 12E - Billing of Catalogue Resources Utilisations</td>
<td>After MVP</td>
</tr>
</tbody>
</table>

### TCV 03A - Onboarding of a participant - Tier II

#### Mapping of Application to Technology

This perspective illustrates the correlation between the architectural
elements and the technologies, components, and interfaces intended for
use in implementing the application components.

<img src="./media/image54.png" style="width:6.35833in;height:8.68333in" />

#### Technology Components Static View

This perspective illustrates the technologies, components, and
interfaces intended for use in implementing the application components.

<img src="./media/image55.png" style="width:6.11667in;height:8in" />

### TCV 03B - Onboarding Tier 1 - Organisation Local IDP(Directory) Connection/Mapping

#### Mapping of Application to Technology

This perspective illustrates the correlation between the architectural
elements and the technologies, components, and interfaces intended for
use in implementing the application components.

<img src="./media/image56.png" style="width:7.19167in;height:6.325in" />

#### Technology Components Static View

This perspective illustrates the technologies, components, and
interfaces intended for use in implementing the application components.

<img src="./media/image57.png" style="width:7.175in;height:6.275in" />

### TCV 05A - Add or Update Resource (Publish) on Catalogue

#### Mapping of Application to Technology

This view shows the mapping to the architectural components to the
technology, file formats and languages that are intended to be used for
implementing the application components.

<img src="./media/image58.png" style="width:7in;height:6.14167in" />

#### Technology Components Static View

This view shows the technology, file formats and languages that are
intended to be used for implementing the application components.

<img src="./media/image59.png" style="width:6.925in;height:5.875in" />

### TCV 05C - Creating new Contract Templates

### TCV 06 - Search on Catalogue (Infrastructure, Data, Application)

#### Technology Components Static View

This view shows the technology, file formats and languages that are
intended to be used for implementing the application components.

<img src="./media/image60.png" style="width:7.01667in;height:6.59167in" />

### TCV 08 - Infrastructure Resource Consumption

#### Technologies 

<table>
<thead>
<tr class="header">
<th>Usage</th>
<th>Technology</th>
<th>Description</th>
<th>Rationale </th>
<th>URL</th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Provisioning </td>
<td>Crossplane </td>
<td>Crossplane is an open-source Kubernetes add-on that allows to define and automate the infrastructure using Kubernetes-style configuration files. It extends the Kubernetes API to allow to provision and manage cloud resources and services from various providers, such as AWS, GCP, Azure, and more, in a unified manner.</td>
<td><p>License: Apache License 2.0.</p>
<p>Multi-cloud environment operation. </p>
<p>Crossplane simplifies infrastructure management by bringing the benefits of the Kubernetes declarative model to cloud provisioning. By using Crossplane, teams can leverage the familiar Kubernetes tools and workflows to manage infrastructure alongside their applications, leading to a more consistent, scalable, and efficient infrastructure management process.</p>
<p>Crossplane is favored over Terraform (<a href="https://blog.crossplane.io/crossplane-vs-terraform/">https://blog.crossplane.io/crossplane-vs-terraform/</a>), also because of more permissive license. </p></td>
<td><a href="https://www.crossplane.io/">https://www.crossplane.io/</a></td>
</tr>
<tr class="even">
<td>Provisioning</td>
<td>Kubernetes</td>
<td>Kubernetes is an open-source container orchestration platform that automates the deployment, scaling, and management of containerised applications. It provides a robust framework for deploying and running applications in production environments, managing resources, and handling containerised workloads efficiently.</td>
<td><p>License: Apache License 2.0.</p>
<p>Kubernetes offers a scalable and portable platform for managing containerised applications, enabling automated deployment, scaling, and management of applications across hybrid, multi-cloud, and on-premises environments. With features like orchestration, service discovery, load balancing, and self-healing, Kubernetes enhances application availability, resilience, and scalability while streamlining container management operations.</p></td>
<td><a href="https://kubernetes.io/">https://kubernetes.io/</a></td>
</tr>
<tr class="odd">
<td>Provisioning (Post Configuration)</td>
<td>Ansible</td>
<td>Ansible is an open-source automation tool that simplifies the management and configuration of systems and applications. It uses simple YAML configuration files called playbooks to define automation tasks and execute them on remote servers. Ansible is agentless, meaning it doesn't require software to be installed on the target systems, making it simple to deploy and use.</td>
<td><p>GNU General Public License (GPL) version 3. </p>
<p>Ansible simplifies the automation of infrastructure provisioning, specially for post deployment and configuration management, application deployment, and orchestration tasks across diverse environments. By using Ansible playbooks, organisations can automate repetitive tasks, enforce consistency, and improve operational efficiency without requiring extensive coding or specialised skills, thereby accelerating IT workflows and enhancing infrastructure automation capabilities.</p></td>
<td><a href="https://www.ansible.com/">https://www.ansible.com/</a></td>
</tr>
<tr class="even">
<td>Commons</td>
<td>PostgreSQL</td>
<td>PostgreSQL is an open-source relational database management system known for its advanced features, extensibility, and compliance with SQL standards. It provides a robust platform for storing and managing structured data with support for various data types, indexing, transactions, and advanced querying capabilities.</td>
<td><p>License: PostgreSQL License (Similar to MIT)</p>
<p>PostgreSQL is a powerful and reliable database solution suitable for a wide range of applications, including web applications, data warehousing, geospatial applications, and more. It offers features for data integrity, concurrency control, extensibility through user-defined functions, and a vibrant community supporting ongoing development.</p></td>
<td><a href="https://www.postgresql.org/">https://www.postgresql.org/</a></td>
</tr>
</tbody>
</table>

#### Interfaces

<table>
<thead>
<tr class="header">
<th><strong>Interface</strong></th>
<th><strong>Source</strong></th>
<th><strong>Destination</strong></th>
<th><strong>Protocol </strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Connector Gateway</td>
<td></td>
<td></td>
<td>HTTP, HTTPS</td>
</tr>
<tr class="even">
<td>Storage Connection</td>
<td></td>
<td></td>
<td>JDBC, ODBC, Connection String</td>
</tr>
<tr class="odd">
<td>Download Interface</td>
<td></td>
<td></td>
<td>FTP, SFTP</td>
</tr>
</tbody>
</table>

### TCV 12B - Local Node Logging, Monitoring (collection and visualisation of events)

The content of this section is currently a draft as requirements and
business process for monitoring are not clearly defined yet.

This section describes the architecture for Monitoring and Logging,
within a single node (Simpl-Open agent) and does not (yet) consider
inter-nodes setup.

#### Technology Components Static View

Below diagram presents the technology stack used to implement the
monitoring module.

<img src="./media/image61.png" style="width:6.5in;height:5.99167in" />

The monitoring module is based primarily on the Elastic stack.

Filebeat and Metricbeat are used to collect respectively technical logs
and infrastructure metrics.

As Simpl-Open application services are deployed as containers in
Kubernetes, both technical logs and infrastructure metrics are collected
via the kube-api.

Technical logs are then forwarded to Logstash for processing and
potential transformation. Business logs are directly sent by the
application services to Logstash.

Metricbeat and Logstash forward respectively infrastructure metrics and
logs (technical and business) to Elasticsearch which acts as central
logs repository.

Kibana is used as user interface to provide reporting, log
visualisation, monitoring space and alerting capabilities. Kibana also
queries health endpoints of the services, exposed as REST/JSON APIs, to
display their health in a dashboard.

A custom reporting application exposes a REST/JSON API to query logs for
other purposes such as monitoring federation (i.e. forwarding some logs
to the Governance Authority) or billing.

Technology Deployment Views
---------------------------

The content presented in this section is a draft based on the currently
available knowledge. The complete views for the MVP (December 2024) will
be provided by end of September 2024 for the GA, Data Provider, Infra
Provider and Consumer. Application Provider view fall behind the scope
of the MVP.

### TDV 01 - Governance Authority Node

### TDV 02 - Data Provider Node

### TDV 03 - Infrastructure Provider Node

### TDV 04 - Application Provider Node

### TDV 05 - Consumer Node

Technology Open-Source Products
-------------------------------

The present section is divided in 2 parts:

-   Roadmap of 3 Years with draft consideration about Open-Source
    Software product selection;

-   Open-Source Product Decision, as architecture is further analysed
    and components / interface are confirmed. 

We assume to be valid the Roadmap OSS selection, until the respective
capabilities are confirmed or amended by the Decisions that will happen
in Agile fashion quarter by quarter.

### 3 Years Overview/Roadmap

The following illustration presents the Draft 3 Years Roadmap of
Open-Source Software product selection to implement the functional
capabilities required by Simpl-Open.

Also below is presented the table with the rational for selection,
available today.

As general process, quarter by quarter, release by release, the
Architecture team will further analyse capability by capability and
confirm or amend selection based on detailed requirement and detailed
architecture, including interaction with other technologies /
components.

<img src="./media/image62.png" style="width:9.575in;height:6.5in" />

The draft table below provide a first rationale of selection identified
as preliminary stages.

<table>
<thead>
<tr class="header">
<th><strong>Tools</strong></th>
<th><strong>Description</strong></th>
<th><strong>Rationale</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Eviden Open-Source</td>
<td><p>Partitum is a Proven solution component of the Eviden Clearing house as a service. This solution is currently running at Athumi (Belgium – Flanders). A data space intermediate, that is responsible for securely exchanging data between the different actors in a data space community and monetisation.</p>
<p>The product provides the necessary tools to remove financial burden for the actors by:</p>
<p>·        Onboard the different actors in your eco-system and taking care of the contractual and financial agreements necessary to exchange data;</p>
<p>·        Clearing of transactions based upon contractual agreements between the actors and their risk profile;</p>
<p>·        Settlement of executed transactions between different actors;</p>
<p>·        Automatically invoicing through billing or self-billing.</p></td>
<td>No integrated toolset available in the market matching client requirements</td>
</tr>
<tr class="even">
<td>DAPS</td>
<td>Issue dynamic identity attributes based on scoped request</td>
<td>It fits the second authentication mechanism described in Annex III of the “Architecture Vision Document” where identity attributes are dynamically by the Identity Attributes along with an ephemeral proof</td>
</tr>
<tr class="odd">
<td>EJBCA</td>
<td><p>Public key infrastructure certificate authority software.</p>
<p><a href="https://www.ejbca.org/">https://www.ejbca.org/</a></p></td>
<td>It is needed in all the envisioned authentication mechanisms between Participants as they require the issuance of a x.509 certificate.</td>
</tr>
<tr class="even">
<td>Keycloak</td>
<td><p>Identity and Access Management software</p>
<p><a href="https://www.keycloak.org/">https://www.keycloak.org/</a></p></td>
<td>This component will manage the authentication and authorisation of the End Users. It can be easily federated with existing Participants’ identity providers and extended to implement several types of authentication mechanisms (2FA, Digital Wallet, etc.)</td>
</tr>
<tr class="odd">
<td>ELK Stack</td>
<td><a href="https://www.elastic.co/elastic-stack/">https://www.elastic.co/elastic-stack/</a></td>
<td>As suggested by Tenders Specifications and based on Market Standard</td>
</tr>
<tr class="even">
<td>Prometheus</td>
<td><a href="https://prometheus.io/">https://prometheus.io/</a></td>
<td>As suggested by Tenders Specifications and based on Market Standard</td>
</tr>
<tr class="odd">
<td>Grafana</td>
<td><a href="https://grafana.com/">https://grafana.com/</a></td>
<td>As suggested by Tenders Specifications and based on Market Standard</td>
</tr>
<tr class="even">
<td>MTLS</td>
<td>Mutual TLS (mTLS) is a security practice that provides encrypted communications between every workload and application in your infrastructure, regardless of location</td>
<td>Recognised protocols by several Open-Source products</td>
</tr>
<tr class="odd">
<td>Crossplane</td>
<td><p>Crossplane enables cloud-agnostic infrastructure provisioning and management.</p>
<p><a href="https://www.crossplane.io/">https://www.crossplane.io/</a></p></td>
<td>To abstract away cloud-specific APIs, enabling consistent control of resources across various cloud providers. It empowers DevOps teams to define infrastructure as code (IaC) and easily manage multi-cloud environments, enhancing agility and reducing vendor lock-in.</td>
</tr>
<tr class="even">
<td>Terraform</td>
<td><p>Terraform automates infrastructure as code, simplifying provisioning and scaling.</p>
<p><a href="https://www.terraform.io/">https://www.terraform.io/</a></p></td>
<td>For its declarative IaC approach, enabling infrastructure automation through code. Terraform's extensive provider ecosystem ensures broad cloud support and efficient orchestration, facilitating rapid scaling and reducing operational overhead.</td>
</tr>
<tr class="odd">
<td>Ansible</td>
<td><p>Ansible orchestrates application deployment and configuration with minimal complexity.</p>
<p><a href="https://www.ansible.com/">https://www.ansible.com/</a></p></td>
<td>Agentless automation for simplified application provisioning and configuration management. Ansible's idempotent playbooks, robust modules, and YAML-based syntax simplify complex tasks, ensuring consistency and efficient operations across infrastructure.</td>
</tr>
<tr class="even">
<td>Kubernetes</td>
<td><p>Kubernetes is a container orchestration platform, simplifying application deployment and scaling.</p>
<p><a href="https://kubernetes.io/">https://kubernetes.io/</a></p></td>
<td>For containerised workload management and orchestration. Its advanced features, including auto-scaling, rolling updates, and service discovery, simplify application lifecycle management and enhance resource utilisation, making it a top choice for container-based applications.</td>
</tr>
<tr class="odd">
<td>UFW</td>
<td>Uncomplicated Firewall (UFW) simplifies firewall management for Linux systems.</td>
<td>Straightforward firewall rule management on Linux. Its user-friendly interface and uncomplicated syntax make it a powerful tool to secure systems against unwanted network traffic while simplifying the configuration of firewall policies.</td>
</tr>
<tr class="even">
<td>WireGuard</td>
<td><p>WireGuard offers secure, efficient VPN solutions for network privacy and protection.</p>
<p><a href="https://www.wireguard.com/">https://www.wireguard.com/</a></p></td>
<td>To secure network communications with state-of-the-art cryptography. lightweight design, minimal attack surface, and dynamic routing capabilities to provide robust VPN security, ensuring high-speed, low-latency connections for infrastructure.</td>
</tr>
<tr class="odd">
<td>nftables</td>
<td>nftables is a versatile packet filtering framework for fine-grained network control.</td>
<td>For advanced network filtering and routing. Its expressive syntax and performance optimisations help network administrators to efficiently manage packet filtering, firewall rules, and network address translation (NAT).</td>
</tr>
<tr class="even">
<td>ModSecurity</td>
<td>ModSecurity provides web application firewall (WAF) protection against online threats.</td>
<td>To secure web applications with robust WAF capabilities. Its comprehensive rule sets and real-time threat detection safeguard applications from web-based attacks, ensuring data integrity and user trust.</td>
</tr>
<tr class="odd">
<td>Ceph</td>
<td><p>Ceph is a distributed storage system for scalable, reliable data storage.</p>
<p><a href="https://ceph.io/en/">https://ceph.io/en/</a></p></td>
<td>For cost-effective, highly available storage solutions. Its distributed architecture, erasure coding, and RADOS (Reliable Autonomic Distributed Object Store) technology deliver scalable, fault-tolerant storage, making it ideal for cloud and data-intensive workloads.</td>
</tr>
<tr class="even">
<td>OKD (OpenShift)</td>
<td><p>OKD, the open-source version of OpenShift, offers container orchestration and management.</p>
<p><a href="https://www.okd.io/">https://www.okd.io/</a></p></td>
<td>To deploy, manage, and scale containerised applications with Kubernetes simplicity. OKD's developer-friendly features, integrated CI/CD, and extensive ecosystem enhance DevOps workflows and application delivery, without worrying about the infrastructure.</td>
</tr>
<tr class="odd">
<td>OpenStack</td>
<td><p>OpenStack is an open-source cloud computing platform for building private and public clouds.</p>
<p><a href="https://www.openstack.org/">https://www.openstack.org/</a></p></td>
<td>To create customisable, private cloud environments. The modular architecture provides flexibility and control over cloud resources, enabling tailored cloud solutions, reducing costs, and avoiding vendor lock-in.</td>
</tr>
<tr class="even">
<td>Kubeless</td>
<td>Kubeless is a serverless framework for Kubernetes, enabling function-as-a-service (FaaS).</td>
<td>Serverless application development over Kubernetes. Simplifies event-driven, microservices-based architectures, providing rapid scaling and efficient resource utilisation, perfect for modern application workloads. Suitable for providers who are already running Kubernetes.</td>
</tr>
<tr class="odd">
<td>OpenHPC</td>
<td>OpenHPC provides a comprehensive high-performance computing (HPC) stack for clusters.</td>
<td>To build and manage high-performance computing clusters. OpenHPC simplifies the integration of HPC software components, ensuring optimised performance for scientific and computational workloads.</td>
</tr>
<tr class="even">
<td>OpenWhisk</td>
<td><p>OpenWhisk is an open-source serverless platform with support for multiple programming languages.</p>
<p><a href="https://openwhisk.apache.org/">https://openwhisk.apache.org/</a></p></td>
<td>Serverless capabilities for flexible, event-driven application development. OpenWhisk's language-agnostic approach simplifies serverless computing, facilitating faster development and deployment of cloud-native functions.</td>
</tr>
<tr class="odd">
<td>eDelivery</td>
<td>eDelivery helps public administrations to exchange electronic data and documents with other public administrations, businesses and citizens at the national level and across borders, in an interoperable, secure and reliable way.</td>
<td>Part of Digital Building Blocks from European Commission.</td>
</tr>
<tr class="even">
<td>eSignature</td>
<td>The DIGITAL eSignature Building Block allows public administrations, businesses, and citizens to electronically sign any document, anywhere in Europe, at any time, in line with the eIDAS Regulation for e-signatures, e-seals and related services offered by Trust Service Providers.</td>
<td>Part of Digital Building Blocks from European Commission.</td>
</tr>
<tr class="odd">
<td>eInvoicing</td>
<td>The eInvoicing Building Block aims to promote the successful uptake of electronic invoicing in Europe, respecting the European standard on electronic invoicing and Directive 2014/55/EU on electronic invoicing in public procurement.</td>
<td>Part of Digital Building Blocks from European Commission.</td>
</tr>
<tr class="even">
<td>eID</td>
<td>The eID Building Block allows public administrations and private service providers to easily extend the use of their online services to citizens from other Member States, in line with the eIDAS Regulation. In the digital age, public administrations and businesses need to carry out fast, secure electronic transactions and validate the identities of those involved with the same legal validity as traditional paper processes. Electronic identification (eID) makes this possible.</td>
<td>Part of Digital Building Blocks from European Commission.</td>
</tr>
<tr class="odd">
<td>Eclipse EDC</td>
<td><p>The EDC connector is a software installed by the participating company or a platform thereby providing technical access to the ecosystem. A connector can consist of monolithic or self-contained software.</p>
<p><a href="https://github.com/eclipse-edc/Connector">https://github.com/eclipse-edc/Connector</a></p></td>
<td>As an open source project hosted by the Eclipse Foundation, the EDC provides a growing list of modules for many widely-deployed cloud environments (AWS, Azure, GCP, OTC, etc.) "out-of-the-box" and can easily be extended for more customised environments, while avoiding any intellectual property rights (IPR) headaches.</td>
</tr>
<tr class="even">
<td>XFSC Federated Catalogue</td>
<td><p>The “Federated Catalogue” service includes a catalogue where Gaia-X resources, asset items, and participants can be found by potential consumers and end users. Resources, asset items and participants are provided at Gaia-X using self-descriptions.</p>
<p><a href="https://gitlab.eclipse.org/eclipse/xfsc/cat">https://gitlab.eclipse.org/eclipse/xfsc/cat</a></p></td>
<td>The reference implementation of organisational Federated Catalogue supporting SD according to the Gaia-X Trustmodel.</td>
</tr>
<tr class="odd">
<td>piveau</td>
<td><p>piveau is a data management ecosystem for the public sector.</p>
<p><a href="https://www.piveau.de/en/">https://www.piveau.de/en/</a></p></td>
<td>It provides components and tools to support the entire data processing chain from harvesting, aggregation, provision, and use. It is highly extensible, focuses on open standards and is designed for use in the cloud and reacts reliably and quickly to unforeseen access peaks.</td>
</tr>
<tr class="even">
<td>XFSC OCM</td>
<td><p>The “Organisation Credential Manager” service establishes trust between the different participants within the decentralised Gaia-X ecosystem. It includes all trust-related functions required to manage and offer Gaia-X self-descriptions in the W3C Verifiable Credential Format.</p>
<p><a href="https://gitlab.eclipse.org/eclipse/xfsc/ocm">https://gitlab.eclipse.org/eclipse/xfsc/ocm</a></p></td>
<td>The reference implementation of organisational Credential Manager due to Gaia-X Trustmodel.</td>
</tr>
<tr class="odd">
<td>XFSC PCM</td>
<td><p>The “Credential Manager” service enables Gaia-X users to manage their credentials themselves. To do this, the user needs secure storage (user wallet) and presentation capabilities in the authentication and authorisation processes.</p>
<p><a href="https://gitlab.eclipse.org/eclipse/xfsc/pcm">https://gitlab.eclipse.org/eclipse/xfsc/pcm</a></p></td>
<td>The reference implementation of personal Credential Manager due to Gaia-X Trustmodel.</td>
</tr>
<tr class="even">
<td>Apache Spark</td>
<td><p>Apache Spark is a multi-language engine for executing data engineering, data science, and machine learning on single-node machines or clusters.</p>
<p><a href="https://spark.apache.org/">https://spark.apache.org/</a></p></td>
<td>Apache Spark is highly adopted by thousands of companies. It also integrates with all important frameworks on Data Science and Machine Learning, SQL Analytics and BL and Storage and Infrastructure.</td>
</tr>
<tr class="odd">
<td>Great Expectations</td>
<td><p>A powerful platform to uphold data quality</p>
<p><a href="https://greatexpectations.io/">https://greatexpectations.io/</a></p></td>
<td>Great Expectations offer broad flexibility and control when creating data quality tests. It also provides auto-updating documentation to ease reports of test suites and results in collaborative environments.</td>
</tr>
<tr class="even">
<td>Marquez, OpenLineage</td>
<td><p>OpenLineage is an open platform for collection and analysis of data lineage. It tracks metadata about datasets, jobs, and runs, giving users the information required to identify the root cause of complex issues and understand the impact of changes.</p>
<p><a href="https://openlineage.io/">https://openlineage.io/</a></p></td>
<td>OpenLineage contains an open standard for lineage data collection, a metadata repository reference implementation (Marquez), libraries for common languages, and integrations with data pipeline tools.</td>
</tr>
<tr class="odd">
<td>MLflow</td>
<td><p>MLflow is an open-source platform to manage the ML lifecycle, including experimentation, reproducibility, deployment, and a central model registry.</p>
<p><a href="https://mlflow.org/">https://mlflow.org/</a></p></td>
<td>MLflow offers several key components to access, evaluate, process and deploy Large Language Models (LLM).</td>
</tr>
<tr class="even">
<td>Apache Jupyter</td>
<td><p>JupyterLab is a web-based interactive development environment for notebooks, code, and data.</p>
<p><a href="https://jupyter.org/">https://jupyter.org/</a></p></td>
<td>Its flexible interface allows users to configure and arrange workflows in data science, scientific computing, computational journalism, and machine learning. A modular design invites extensions to expand and enrich functionality. This tool is highly adopted in the data science community</td>
</tr>
<tr class="odd">
<td>Superset</td>
<td><p>Apache Superset is an open-source modern data exploration and visualisation platform.</p>
<p><a href="https://superset.apache.org/">https://superset.apache.org/</a></p></td>
<td>Superset is fast, lightweight, intuitive, and loaded with options that make it easy for users of all skill sets to explore and visualise their data, from simple line charts to highly detailed geospatial charts. It supports a wide range of data bases.</td>
</tr>
<tr class="even">
<td>UVdesk</td>
<td><a href="https://www.uvdesk.com/en/">https://www.uvdesk.com/en/</a></td>
<td>open-source ITSM tool selected as the tool best matching the tender requirements.</td>
</tr>
<tr class="odd">
<td>TheHive</td>
<td><a href="https://thehive-project.org/">https://thehive-project.org/</a></td>
<td>Same toolset as the one used for cert.eu and other governments institutions.</td>
</tr>
<tr class="even">
<td>MISP</td>
<td><a href="https://www.misp-project.org/">https://www.misp-project.org/</a></td>
<td>Same toolset as the one used for cert.eu and other governments institutions.</td>
</tr>
<tr class="odd">
<td>Spring Cloud Gateway</td>
<td><p>software components that act as an API Gateway</p>
<p><a href="https://spring.io/projects/spring-cloud-gateway">https://spring.io/projects/spring-cloud-gateway</a></p></td>
<td>This component will manage the routing of API Requests to the several services that compose the SMP middleware. It is easily extendible and configurable in order to implement specific cross cutting concerns as security and the control of Access &amp; Usage policies.</td>
</tr>
<tr class="even">
<td>Spring Cloud Circuit Breaker</td>
<td><p>Library implementing the Circuit Breaker pattern and other HA patterns</p>
<p><a href="https://spring.io/projects/spring-cloud-circuitbreaker">https://spring.io/projects/spring-cloud-circuitbreaker</a></p></td>
<td>Mitigates high response times and network errors, enhancing system reliability. It implements the Circuit Breaker, Retry and Bulkhead patterns. It is useful for communication inside and outside the SMP Agent perimeter.</td>
</tr>
<tr class="odd">
<td>Webpack Module Federation</td>
<td>Technology enabling the creation of micro-frontends</td>
<td>A common Application Shell will be implemented, that dynamically loads the several autonomous Front End modules. Each module can be mapped to a specific micro-service and developed independently by the same Team that is in charge of it, increasing the speed of development of distributed and scalable applications.</td>
</tr>
<tr class="even">
<td>Aruba Consent Management</td>
<td>Consent management service</td>
<td>It manages consent given by Data Providers to the Consumers. It binds consents to specific versions of a legal text. Data Providers can revoke their consent at any time. Specific events are raised for every notable change in the system, that can be easily reviewed and audited.</td>
</tr>
<tr class="odd">
<td>Spring Cloud Config</td>
<td><a href="https://spring.io/projects/spring-cloud-config">https://spring.io/projects/spring-cloud-config</a></td>
<td></td>
</tr>
<tr class="even">
<td>Swagger</td>
<td><a href="https://swagger.io/">https://swagger.io/</a></td>
<td>The de facto standard of documentation for REST APIs.</td>
</tr>
<tr class="odd">
<td>Data Mashup Editor (Eng opensource)</td>
<td>The mission of the Data Mashup Editor is to develop a powerful and intuitive graphical tool that simplifies the process of harmonising data from diverse sources, leveraging cutting-edge technologies and intelligent data integration techniques. The Data Mashup Editor is dedicated to ensuring data accessibility, usability, and accuracy, enabling informed decision-making across industries and domains and unlocking the true value of data assets.</td>
<td>The Data Mashup Editor was chosen as one of the tools for data processing building block and data sharing building block due to its ability to seamlessly handle both real-time and batch data streams, while redirecting the output to various entities adopting different technologies and protocols simultaneously. Its internal architecture makes it highly suitable for cloud deployment, ensuring optimal performance and distributed executions. Additionally, it offers an intuitive user experience through its graphical interface, making it easy for users to utilise the tool effectively.</td>
</tr>
<tr class="even">
<td>Rule Manager (Eng opensource)</td>
<td>The Digital Enabler Rule Manager is a powerful tool designed for managing trigger rules and automated responses based on specific data values within your platform. This tool offers a user-friendly guided wizard for defining and implementing rules for data processing within the platform.</td>
<td>The Rule Manager was chosen as one of the tools for ata processing building block and data sharing building block due to its capability to create rules of varying complexity based on the data within the system and this gives the possibility of adding a monitoring layer in the processing steps. It integrates seamlessly with the Data Mashup Editor, providing a comprehensive solution for data manipulation. Its internal architecture is well-suited for cloud deployment, ensuring excellent performance and distributed executions. Furthermore, its graphical interface provides users with an intuitive experience, simplifying the process of effectively utilising the tool.</td>
</tr>
<tr class="odd">
<td>Airflow</td>
<td><p>Apache Airflow is an open-source platform for developing, scheduling, and monitoring batch-oriented workflows.</p>
<p><a href="https://airflow.apache.org/">https://airflow.apache.org/</a></p></td>
<td>Airflow was chosen as the data orchestration component, in the supporting data services building block, due to its exceptional flexibility, allowing the installation of plugins as needed. Moreover, it seamlessly integrates with cloud architectures, providing excellent support for distributed execution in a microservices environment.</td>
</tr>
</tbody>
</table>

### Analysis and on-going selection

#### Simpl-Open Technology Decisions

The table below presents the list of Open-Source Software used by
Simpl-Open (Q3/2024).

Initiative and Recognised Business Open-Source

<table>
<thead>
<tr class="header">
<th><strong>Capability</strong></th>
<th><strong>Sub-Capability</strong></th>
<th><strong>Tool</strong></th>
<th><strong>Description</strong></th>
<th><strong>URL</strong></th>
<th><strong>Rationale</strong></th>
<th><strong>Additional Considerations</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Discovery</td>
<td>Metadata</td>
<td>SD (GX-Trustframework)</td>
<td>Metadata of Participants and serviceofferings (App, Data, Infra) described as GAIA-X Self Description using an ontology</td>
<td><a href="https://gaia-x.gitlab.io/policy-rules-committee/trust-framework/">https://gaia-x.gitlab.io/policy-rules-committee/trust-framework/</a></td>
<td><ul>
<li><p>Licence: <a href="https://creativecommons.org/licenses/by-nc-nd/4.0/">CreativeCommons</a></p></li>
<li><p>Community Support: Gaia-X</p></li>
<li><p>Functionality Coverage:<br />
covers all the capabilities and can be easily enhanced for additional ones.</p></li>
<li><p>Documentation Available:<br />
<a href="https://gaia-x.gitlab.io/policy-rules-committee/trust-framework/">here</a></p></li>
<li><p>Extensibility: yes</p></li>
<li><p>Adoption by Business:<br />
<a href="https://gaia-x.eu/who-we-are/lighthouse-projects/">Gaia-x Lighthouse</a>,  all data space initiatives claiming to be GAIA-X compliant.</p></li>
</ul></td>
<td><a href="https://gaia-x.gitlab.io/gaia-x-community/gaia-x-self-descriptions/core/core.html">Ontology</a> highly adopted in data space initiatives. Best choice to convince participants to provide self descriptions in this way. It can be easily enhanced with sectoral specific parameters.</td>
</tr>
<tr class="even">
<td>Discovery</td>
<td>Metadata</td>
<td>XFSC SD Tooling</td>
<td>Tooling to create and manage meta data to describe the service offerings (Data, App, Infrastructure)</td>
<td><a href="https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling">https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling</a></td>
<td><ul>
<li><p>Licence: <a href="https://projects.eclipse.org/license/Apache-2.0">Apache 2.0</a></p></li>
<li><p>Community Support: <a href="https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling">XFSC</a></p></li>
<li><p>Functionality Coverage:<br />
full coverage</p></li>
<li><p>Documentation Available: <a href="https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling/sd-creation-wizard-frontend">yes</a></p></li>
<li><p>Extensibility: yes</p></li>
<li><p>Adoption by Business: <a href="https://www.trusted-cloud.de/">TrustedCloud</a> (<a href="https://www.trusted-cloud.de/sites/default/files/trusted_cloud_kriterienkatalog_v2_0_en_final_1.pdf">Spec</a>)</p></li>
</ul></td>
<td><p>No other FOSS tool available to create customised SD. Schemas can be created via L<a href="https://linkml.io/linkml/generators/index.html">inkML Generator Tool</a> </p>
<p>Fully customisable SD definitions possible.</p></td>
</tr>
<tr class="odd">
<td>Discovery</td>
<td>Catalogue at Governance Authority</td>
<td>XFSC Federated Catalogue</td>
<td>Federated Catalogue providing Discovery capability to look up on Self Descriptions of service offerings (Data, App, Infrastructure)</td>
<td><a href="https://gitlab.eclipse.org/eclipse/xfsc/cat">https://gitlab.eclipse.org/eclipse/xfsc/cat</a></td>
<td><ul>
<li><p>Licence: <a href="https://projects.eclipse.org/license/Apache-2.0">Apache 2.0</a></p></li>
<li><p>Community Support: <a href="https://gitlab.eclipse.org/eclipse/xfsc/cat">XFSC</a></p></li>
<li><p>Functionality Coverage: very high coverage</p></li>
<li><p>Documentation Available:<br />
<a href="https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html">Web</a>, <a href="https://gitlab.com/gaia-x/data-infrastructure-federation-services/cat/architecture-document/-/jobs/artifacts/main/raw/build/pdf/architecture/catalogue-architecture.pdf?job=generate_pdf">PDF</a></p></li>
<li><p>Extensibility: yes</p></li>
<li><p>Adoption by Business: <br />
<a href="https://gaia-x.eu/who-we-are/lighthouse-projects/">Gaia-x Lighthouse</a></p></li>
</ul></td>
<td><p>The only implementation of a FOSS federated catalogue supporting SD. i.e. validation of SD when published and searching for SD providing an internal search engine.  It also already support semantic validation. In addition the search engine is based on NoSQL which provides the base for knowledge search needed for M2M use cases.</p>
<p>CKAN is using PostgresSQL as database. Hence it is not well prepared for ontology searches. There are plugins available to enable limited Ontology search capabilities like SparQL extensions. However, they do not scale and will fail on complex knowledge graph search as needed for ML algorithms.</p>
<p>Either a PropertyGraph Database like Neo4J or an RDF-Triple Storage like Apache Fuseki Jena, Virtuoso etc is needed.</p></td>
</tr>
<tr class="even">
<td>Discovery</td>
<td>Credential Manager at Provider</td>
<td>XFSC OCM</td>
<td>The credential manager to store the Self Descriptions on organisational side. It also covers signing of Self Descriptions created by a provider, revoking a credential, verification and retrieval of credentials as microservices.</td>
<td><a href="https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack">https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack</a></td>
<td><ul>
<li><p>Licence: <a href="https://projects.eclipse.org/license/Apache-2.0">Apache 2.0</a></p></li>
<li><p>Community Support: <a href="https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack">XFSC</a></p></li>
<li><p>Functionality Coverage: high</p></li>
<li><p>Documentation Available:<br />
<a href="https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack/architecture-documentation">Web</a></p></li>
<li><p>Extensibility: yes</p></li>
<li><p>Adoption by Business: </p></li>
</ul></td>
<td>This is created as part of XFSC matching the needs best for SD. Can be easily replaced with any other wallet solution providing the same protocols in exchanging credentials (<a href="https://openid.net/specs/openid-4-verifiable-presentations-1_0.html">OIDC4VP</a> and <a href="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html">OIDC4VC</a>)</td>
</tr>
<tr class="odd">
<td>Access control &amp; trust</td>
<td>Authentication Provider</td>
<td>Keycloak</td>
<td><p>Open Source Identity and Access Management</p>
<p>Add authentication to applications and secure services with minimum effort.<br />
No need to deal with storing users or authenticating users.</p>
<p>Keycloak provides user federation, strong authentication, user management, fine-grained authorisation, and more.</p></td>
<td><a href="https://www.keycloak.org/">https://www.keycloak.org/</a></td>
<td><ul>
<li><p>License: <a href="https://projects.eclipse.org/license/Apache-2.0">Apache 2.0</a></p></li>
<li><p>Community Support: Huge community based upon years of being active(21K stars on girthub)<a href="https://www.keycloak.org/community">https://www.keycloak.org/community</a></p></li>
<li><p>Functionality Coverage: Very high</p></li>
<li><p>Documentation Available: Documentation is wide and focus on every aspects of the tool <a href="https://www.keycloak.org/documentation">https://www.keycloak.org/documentation</a></p></li>
<li><p>Extensibility: yes natively and through REST API(<a href="https://www.keycloak.org/docs/latest/server_development/index.html">https://www.keycloak.org/docs/latest/server_development/index.html</a>)</p></li>
<li><p>Adoption by Business: Spread adoption around the world</p></li>
</ul></td>
<td>An on-premise solution that is a de facto standard and offers a wide-range set of features and a native(java) extensible interface.</td>
</tr>
<tr class="even">
<td>Provisioning</td>
<td>VM/Container/Storage provisioning </td>
<td>Crossplane </td>
<td>Crossplane is an open-source Kubernetes add-on that allows to define and automate the infrastructure using Kubernetes-style configuration files. It extends the Kubernetes API to allow to provision and manage cloud resources and services from various providers, such as AWS, GCP, Azure, and more, in a unified manner.</td>
<td><a href="https://www.crossplane.io/">https://www.crossplane.io/</a></td>
<td><p>License: Apache License 2.0.</p>
<p>Multi-cloud environment operation. </p>
<p>Crossplane simplifies infrastructure management by bringing the benefits of the Kubernetes declarative model to cloud provisioning. By using Crossplane, teams can leverage the familiar Kubernetes tools and workflows to manage infrastructure alongside their applications, leading to a more consistent, scalable, and efficient infrastructure management process.</p>
<p>Crossplane is favored over Terraform (<a href="https://blog.crossplane.io/crossplane-vs-terraform/">https://blog.crossplane.io/crossplane-vs-terraform/</a>), also because of more permissive license. </p></td>
<td></td>
</tr>
<tr class="odd">
<td>Provisioning</td>
<td>Container Orchestration</td>
<td>Kubernetes</td>
<td>Kubernetes is an open-source container orchestration platform that automates the deployment, scaling, and management of containerised applications. It provides a robust framework for deploying and running applications in production environments, managing resources, and handling containerised workloads efficiently.</td>
<td><a href="https://kubernetes.io/">https://kubernetes.io/</a></td>
<td><p>License: Apache License 2.0.</p>
<p>Kubernetes offers a scalable and portable platform for managing containerised applications, enabling automated deployment, scaling, and management of applications across hybrid, multi-cloud, and on-premises environments. With features like orchestration, service discovery, load balancing, and self-healing, Kubernetes enhances application availability, resilience, and scalability while streamlining container management operations.</p></td>
<td></td>
</tr>
<tr class="even">
<td>Provisioning </td>
<td>Post Configuration</td>
<td>Ansible</td>
<td>Ansible is an open-source automation tool that simplifies the management and configuration of systems and applications. It uses simple YAML configuration files called playbooks to define automation tasks and execute them on remote servers. Ansible is agentless, meaning it doesn't require software to be installed on the target systems, making it simple to deploy and use.</td>
<td><a href="https://www.ansible.com/">https://www.ansible.com/</a></td>
<td><p>GNU General Public License (GPL) version 3. </p>
<p>Ansible simplifies the automation of infrastructure provisioning, specially for post deployment and configuration management, application deployment, and orchestration tasks across diverse environments. By using Ansible playbooks, organisations can automate repetitive tasks, enforce consistency, and improve operational efficiency without requiring extensive coding or specialised skills, thereby accelerating IT workflows and enhancing infrastructure automation capabilities.</p></td>
<td></td>
</tr>
<tr class="odd">
<td>Data Exchange</td>
<td>Data Exchange Service</td>
<td>EDC</td>
<td>The data exchange service implementing the negotiation protocol (data space protocol)</td>
<td><a href="https://projects.eclipse.org/projects/technology.edc">https://projects.eclipse.org/projects/technology.edc</a></td>
<td><ul>
<li><p>Licence: <a href="https://projects.eclipse.org/license/Apache-2.0">Apache 2.0</a></p></li>
<li><p>Community Support:  Tractus-X and <a href="https://github.com/eclipse-edc/Connector">EDC</a>.</p></li>
<li><p>Functionality Coverage:<br />
Dataspace Protocol, Data&amp;Control-Plane, Policy-Engine, Contract Negotiation</p></li>
<li><p>Documentation Available:<br />
<a href="https://github.com/eclipse-tractusx/tractusx-edc/tree/main/docs">Tractus-X</a> and <a href="https://github.com/eclipse-edc/Connector/tree/main/docs/developer">EDC</a></p></li>
<li><p>Extensibility: well structured interfaces to customise component</p></li>
<li><p>Adoption by Business: <a href="https://catena-x.net/"><span class="underline"><br />
</span>Catena-X,</a> <a href="https://eona-x.eu/">Eona-X</a>, several other data initiatives using <a href="https://internationaldataspaces.org/data-connector-report/">forks</a> of it. <a href="https://eclipse-edc.github.io/docs/#/documentation/KNOWN_FRIENDS">Known Friends</a> of EDC.</p></li>
</ul></td>
<td><p>Can be replaced with any other IDS connector implementing the <a href="https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol">IDSA Dataspace Protocol</a> and using <a href="https://www.w3.org/TR/odrl-model/">ODRL</a> expressions for policy . The EDC connector is choosen because it has a good documentation, provides good interfaces and can be easily customised. Second there are two joined active communities to drive the development: <a href="https://github.com/eclipse-tractusx/tractusx-edc">Tractus-X</a> and <a href="https://github.com/eclipse-edc/Connector">EDC</a>.</p>
<p>In addition, the first IDS connector <a href="https://internationaldataspaces.org/t-systems-and-idsa-achieve-milestone-for-data-spaces-first-certification-of-a-connector-promotes-standardization-and-interoperability/">passing</a> the IDSA certification was the TSI connector based on EDC.</p>
<p>Also EDC is the only available IDS connector which has already implemented the dataspace protocol. Other initiatives will follow.</p></td>
</tr>
<tr class="even">
<td><p>Monitoring,</p>
<p>Logging,</p>
<p>Reporting,</p>
<p>Audit</p></td>
<td>Monitoring and Logging</td>
<td>ELK (Elastic, Logstash, Kibana)</td>
<td>Reliably and securely take data from any source, in any format, then search, analyse, and visualise.</td>
<td><a href="https://www.elastic.co/">https://www.elastic.co/</a></td>
<td><ul>
<li><p>License: ELv2 / SSPL</p></li>
<li><p>Community Support: Largest community in the industry <a href="https://www.elastic.co/fr/community">https://www.elastic.co/fr/community</a></p></li>
<li><p>Functionality Coverage: Very high</p></li>
<li><p>Documentation Available: Yes <a href="https://www.elastic.co/docs">https://www.elastic.co/docs</a></p></li>
<li><p>Extensibility: yes</p></li>
<li><p>Adoption by Business:  Most adopted open sources logging/monitoring/reporting/auditing stack in the world.</p></li>
</ul></td>
<td></td>
</tr>
</tbody>
</table>

#### Technology Framework or Unitary Components

<table>
<thead>
<tr class="header">
<th><strong>Common Technologies</strong></th>
<th><strong>Sub-Capability</strong></th>
<th><strong>Tool</strong></th>
<th><strong>Description</strong></th>
<th><strong>URL</strong></th>
<th><strong>Rationale</strong></th>
<th><strong>Additional Considerations</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Access control &amp; trust</td>
<td>Commons</td>
<td>HashiCorp Vault</td>
<td>Used by Keycloak, EJBCA, Spring Cloud Gateway, and when access to stored credentials is needed by a Java Backend</td>
<td><a href="https://www.vaultproject.io/">https://www.vaultproject.io/</a></td>
<td><ul>
<li><p>License: </p></li>
<li><p>Community Support:</p></li>
<li><p>Functionality Coverage:</p></li>
<li><p>Documentation Available:</p></li>
<li><p>Extensibility:</p></li>
<li><p>Adoption by Business: </p></li>
</ul></td>
<td>HashiCorp Vault is a secrets management and encryption platform that securely stores, manages, and encrypts sensitive data such as passwords, API keys, and certificates. It provides secure access, auditing, and revocation of secrets across distributed infrastructure, applications, and services, enabling secure development, deployment, and operation of modern systems.</td>
</tr>
<tr class="even">
<td>Access control &amp; trust</td>
<td>Commons</td>
<td>MinIO</td>
<td>MinIO is a high-performance, S3 compatible object store. It is built for<br />
large scale AI/ML, data lake and database workloads. It is software-defined<br />
and runs on any cloud or on-premises infrastructure</td>
<td><a href="https://min.io/">https://min.io/</a></td>
<td><ul>
<li><p>License: GNU AGPL v3</p></li>
<li><p>Community Support:</p></li>
<li><p>Functionality Coverage:</p></li>
<li><p>Documentation Available:</p></li>
<li><p>Extensibility:</p></li>
<li><p>Adoption by Business: </p></li>
</ul></td>
<td><a href="http://Min.io">Min.io</a> is an open-source, Amazon S3-compatible, distributed object storage server for cloud-native and edge computing applications. It provides a highly available, scalable, and performant storage solution with features like erasure coding, bitrot protection, and encryption, making it suitable for a wide range of use cases, from dev to production.</td>
</tr>
<tr class="odd">
<td>Access control &amp; trust</td>
<td>Commons</td>
<td>PostgreSQL</td>
<td>used by Keycloak, EJBCA, Spring Cloud Gateway, and when a DB is needed by a Java Backend</td>
<td><a href="https://www.postgresql.org/">https://www.postgresql.org/</a></td>
<td><ul>
<li><p>License: <a href="https://opensource.org/license/postgresql">PostgreSQL License</a></p></li>
<li><p>Community Support: Very high <a href="https://www.postgresql.org/community/">https://www.postgresql.org/community/</a></p></li>
<li><p>Functionality Coverage: Complete <a href="https://www.postgresql.org/about/featurematrix/">https://www.postgresql.org/about/featurematrix/</a></p></li>
<li><p>Documentation Available: Yes, documentation is wide and focuses on every aspect of the Database <a href="https://www.postgresql.org/docs/">https://www.postgresql.org/docs/</a></p></li>
<li><p>Extensibility: yes</p></li>
<li><p>Adoption by Business:  Spread adoption around the world</p></li>
</ul></td>
<td>The World's Most Advanced Open-Source Relational Database</td>
</tr>
<tr class="even">
<td>Access control &amp; trust</td>
<td><p>Common</p>
<p>Identity provider</p></td>
<td>EJBCA</td>
<td>One of the world's most popular PKIs, EJBCA gives you time-proven flexibility and robustness. Unlike other open-source certificate authority and PKI solutions, EJBCA is platform-independent and can be scaled up and down to match your needs.</td>
<td><a href="https://www.ejbca.org/">https://www.ejbca.org/</a></td>
<td><ul>
<li><p>License: <a href="https://github.com/Keyfactor/ejbca-ce?tab=LGPL-2.1-1-ov-file">LGPL-2.1</a></p></li>
<li><p>Community Support: Huge community based on the mailing list, github, forums, and slack channel</p></li>
<li><p>Functionality Coverage: Very high </p></li>
<li><p>Documentation Available: Documentation is wide and helps understand how to use and interact with the tool <a href="https://docs.keyfactor.com/ejbca/latest/">https://docs.keyfactor.com/ejbca/latest/</a></p></li>
<li><p>Extensibility: yes using REST API</p></li>
<li><p>Adoption by Business: </p></li>
</ul></td>
<td>The most mature (23 years), used, and rich in features, java-based PKI solution in the open-source panorama.</td>
</tr>
<tr class="odd">
<td>Access control &amp; trust</td>
<td><p>Commons</p>
<p>Authorisation</p></td>
<td>Spring Cloud Gateway</td>
<td>It is a spring project that provides libraries for building an API Gateway on top of Spring WebFlux or Spring WebMVC. Spring Cloud Gateway aims to provide a simple, yet effective way to route to APIs and provide cross cutting concerns to them such as: security, monitoring/metrics, and resiliency.</td>
<td><a href="https://spring.io/projects/spring-cloud-gateway">https://spring.io/projects/spring-cloud-gateway</a></td>
<td><ul>
<li><p>License: <a href="https://projects.eclipse.org/license/Apache-2.0">Apache 2.0</a></p></li>
<li><p>Community Support: Huge community based upon the spring framework community <a href="https://spring.io/community">https://spring.io/community</a></p></li>
<li><p>Functionality Coverage: High including cross-cutting concerns features</p></li>
<li><p>Documentation Available: Documentation is wide and focuses on every aspect of the framework<br />
 <a href="https://docs.spring.io/spring-cloud-gateway/reference/">https://docs.spring.io/spring-cloud-gateway/reference/</a></p></li>
<li><p>Extensibility: yes very high</p></li>
<li><p>Adoption by Business: Spread adoption around the world</p></li>
</ul></td>
<td>Based upon the best java-based backed framework in the world(spring) it also offers a reactive implementation that ensures the maximum level of resiliency and extensibility.</td>
</tr>
<tr class="even">
<td>Message Broker</td>
<td>Commons</td>
<td>Apache Kafka</td>
<td>Apache Kafka is an open-source distributed event streaming platform designed for building real-time data pipelines and streaming applications. It serves as a high-throughput, fault-tolerant, and horizontally scalable platform that can handle large volumes of data and stream events in real-time. Kafka uses a publish-subscribe model and durable storage for storing and processing streams of records.<br />
Message Brokerage: In addition to its streaming capabilities, Kafka can effectively serve as a message broker, facilitating communication between different components of a system through the asynchronous exchange of messages. It provides features like message queueing, topic partitioning, and consumer group management, making it suitable for implementing a decoupled, event-driven architecture.</td>
<td><a href="https://kafka.apache.org/">https://kafka.apache.org/</a></td>
<td><p>License: Apache License 2.0</p>
<p>Apache Kafka's role as a message broker offers several advantages for handling asynchronous events and message-based communication within distributed systems:<br />
Scalability: Kafka's distributed architecture allows for horizontal scaling, enabling high throughput and low latency message processing even under heavy loads.<br />
Durability: Messages are stored durably in Kafka, providing fault tolerance and preventing data loss in case of system failures.<br />
Reliability: Kafka ensures reliable delivery of messages to consumers through features like message retention and configurable acknowledgment settings.<br />
Decoupling: By decoupling producers and consumers through topics, Kafka enables loosely coupled communication between system components, improving flexibility and resilience.<br />
Real-time Processing: Kafka's ability to process and react to events in real-time makes it suitable for use cases requiring low-latency messaging, stream processing, and complex event-driven architectures.</p></td>
<td></td>
</tr>
</tbody>
</table>

#### OSS Reference Documentation

<table>
<thead>
<tr class="header">
<th><strong>OSS</strong></th>
<th><strong>Architecture Documentation</strong></th>
<th><strong>Data Model</strong></th>
<th><strong>Installation Guide</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>XFSC Signer</td>
<td><a href="https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer">https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer</a></td>
<td>The self-description is wrapped into an verifiable credentials and the proof section of the VC contain the signature. The data model is defined here: <a href="https://www.w3.org/TR/vc-data-model/#proofs-signatures">https://www.w3.org/TR/vc-data-model/#proofs-signatures</a></td>
<td><a href="https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer/-/blob/main/deployment/helm/README.md">https://gitlab.eclipse.org/eclipse/xfsc/tsa/signer/-/blob/main/deployment/helm/README.md</a></td>
</tr>
<tr class="even">
<td>XFSC catalogue</td>
<td><a href="https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html">https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html</a></td>
<td><p>XFSC catalogue stores the data in three different ways:</p>
<ul>
<li><p>File storage for the JSON-LD serialisation. Definition of the file format can be found <a href="https://json-ld.org/">https://json-ld.org/</a>. The data model itself depend on the schema definition used (defined in Additional Technical Specifications about Capabilities section).</p></li>
<li><p>Graph-DB (Neo4J) used as index to allow semantic queries. The data model of the database also depends on the schema.</p></li>
<li><p>Metadata stored in a relational database (PostgreSQL). Data Model is described in <a href="https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_metadata_store">https://gaia-x.gitlab.io/data-infrastructure-federation-services/cat/architecture-document/architecture/catalogue-architecture.html#_metadata_store</a></p></li>
</ul></td>
<td><a href="https://gitlab.eclipse.org/eclipse/xfsc/cat/fc-service/-/wikis/Installation%20&amp;%20Configuration%20Guide">https://gitlab.eclipse.org/eclipse/xfsc/cat/fc-service/-/wikis/Installation%20&amp;%20Configuration%20Guide</a></td>
</tr>
<tr class="odd">
<td>HashiCorp Vault</td>
<td><a href="https://developer.hashicorp.com/vault/docs/internals/architecture">https://developer.hashicorp.com/vault/docs/internals/architecture</a></td>
<td>Secrets data is stored in secrets engine <a href="https://developer.hashicorp.com/vault/docs/secrets">https://developer.hashicorp.com/vault/docs/secrets</a>. The data model depends on the model used currently a Key-Value (KV) Store Data Model is used.</td>
<td><a href="https://developer.hashicorp.com/vault/docs/install">https://developer.hashicorp.com/vault/docs/install</a></td>
</tr>
<tr class="even">
<td>Keycloak</td>
<td><a href="https://www.keycloak.org/docs/latest/authorization_services/index.html#_overview_architecture">https://www.keycloak.org/docs/latest/authorization_services/index.html#_overview_architecture</a></td>
<td>Keycloak use a "code first" approach to data modeling. There is no data model diagrams available in their documentation but the data model is described in their code repository: <a href="https://github.com/keycloak/keycloak/tree/main/model">https://github.com/keycloak/keycloak/tree/main/model</a></td>
<td><a href="https://www.keycloak.org/guides">https://www.keycloak.org/guides</a></td>
</tr>
<tr class="odd">
<td>EJBCA</td>
<td><a href="https://doc.primekey.com/ejbca/ejbca-introduction/ejbca-architecture/internal-architecture">https://doc.primekey.com/ejbca/ejbca-introduction/ejbca-architecture/internal-architecture</a></td>
<td>EJBCA data model diagram is located <a href="https://doc.primekey.com/ejbca/ejbca-introduction/ejbca-architecture/internal-architecture">https://doc.primekey.com/ejbca/ejbca-introduction/ejbca-architecture/internal-architecture</a></td>
<td><a href="https://docs.keyfactor.com/ejbca/latest/ejbca-installation">https://docs.keyfactor.com/ejbca/latest/ejbca-installation</a></td>
</tr>
</tbody>
</table>

Additional Detailed Technical Specification about Capabilities
--------------------------------------------------------------

Details about Capabilities described in the [Architecture Vision
Document](https://ec.europa.eu/newsroom/dae/redirection/document/86241).

The content presented in this section is a draft based on the currently
available knowledge. The complete views for the MVP (December 2024) will
be provided by end of September 2024.

### Administration Services

#### Access Control & Trust

How IAA works at a high level:

1.  **Roles** are used to enforce **RBAC** (role-based access control)
    to end users that access SIMPL Open functionalities in tier 1;

2.  **Identity Attributes** are used to enforce **ABAC
    (**attributes-based access control) in the agent-to-agent
    (node-to-node) communication in tier 2;

3.  **Assignable Identity Attributes** are used to be assigned to
    **Roles** enabling end users belonging to those roles to act on
    behalf of the Participant in a certain context.

**<span class="underline">Second Tier IAA - X.509 certificates with
dynamic attribute provisioning</span>**

**1.1 - John Doe** logs into the **Consumer** IAA Tier 1 System.

**1.2 -** IAA Tier 1 System retrieve user roles from SMP Agent **User
roles** module and assign to **John Doe** the rights to access the
data space functionality through **Consumer**'s SMP Agent, from now on
all actions performed by **John Doe** are actually performed by the SMP
Agent of **Consumer** which in turn interacts with the other SMP Agents
(Provider and/or Data space built-in services).

**2.1 -John Doe** makes the infrastructure request to
the **Provider** SMP Agent that validates it against
the **Administration services**:

**2.2 - Provider** and **Consumer** authenticate each other using the
mutual x509 TLS Authentication.

**2.3 - Provider** and **Consumer** verify the x509 certificate through
**OCSP** protocol to **Identity provider federation**

**2.4 - Provider** enforces access control policy based on embedded
identity attributes and authorize **Consumer** SMP Agent.

**2.5 - Consumer** request his own identity attributes ephemeral
proof to **Identity provider federation**.

**2.6 - Identity provider federation** responds to
**Consumer** ephemeral proof with identity attributes.

**2.7 - Consumer sends** ephemeral proof with identity attributes
to **Provider**.

**2.8 - Provider** checks and validates the ephemeral proof, then
enforces access control policy based on embedded identity attributes and
authorizes **Consumer** SMP Agent.

**3.1 -** Once verification against **Administration services** is
successfully passed, the **Provider** uses his own **Infrastructure/User data services** module to fulfill received requests:

**3.2 - Provider** checks the "business" policies
querying **Contracts** module(optionally also **Contracts** could be a
centralized service).

**3.3 - Provider** enforces retrieved contract policies.

**3.4 -** Activate the **Provisioning** module to fulfil the requested
resource.

**4 - Provider** returns an affirmative response
to **Consumer** request.

<img src="./media/image63.png" style="width:9.18333in;height:6.79167in" />

##### Authentication Provider Federation

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Authorisation

This component manages permissions, determining what actions each user
is authorized to perform on a specific resource. It plays a critical
role in maintaining system security by ensuring that only the necessary
users have limited access to specific functions.

Two different kinds of Authorisation will be applied in a SIMPL agent:

RBAC policies - related to Tier 1, the RBAC policies will be applied to
check if end user has the authorisation to access the functionality
based upon its assigned roles.

ABAC policies -Related to Tier 2, identity attributes will enforce
agent-to-agent communication by verifying whether the requestor's
attributes are permitted to access the requested resource, based on the
Security Attributes assigned by the data space authority participant
during the onboarding process.

##### Identity Provider Federation

This component includes functionalities about identity information
validation, creation, and management.

Starting from the onboarding process, the Identity Provider will be used
for:

-   Create the credential: when an applicant participant is onboarded by
    approving its onboarding request, a Tier 2 credential is created by
    the identity provider. The participant installs the credential
    within its own agent.

-   Validate the credential: the identity provider verifies the received
    identity security credentials.

-   Management: during the lifecycle of a credential, it can be either
    renewed or revoked by the Dataspace Governance Authority.

##### Policy Enforcement

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Security Attribute Provider Federation

###### Participant ID

The participant ID is the unique and immutable ID used to identify the
participant in the tier 2 IAA process. It is represented by a **GUID**
formatted as shown in the following example:

participant\_id : "02309243-2f77-456a-a1db-d8e8bb006f74"

this will also be included in every tier 1 access token with the claim
name "**participant\_id**" of the
JWT([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519))

Note that the participant ID will never change in time.

###### Credential ID

The credential ID is the unique ID used to identify the current
credential participant in the tier 2 IAA process. It is represented by
the **HASH** of the **Public key** used to issue the *Participant
Credential*(see [ACV 03A - Onboarding of a participant - Tier
II](Functional-and-Technical-Architecture-Specifications.md?#acv-03a---onboarding-of-a-participant---tier-ii))
formatted as in [Subresource integrity W3C
Recommendation](https://www.w3.org/TR/SRI/) as shown in the following
example:

credential\_id :
"sha384-Li9vy3DqF8tnTXuiaAJuML3ky+er10rcgNR/VqsVpcw+ThHmYcwiB1pbOxEbzJr7"

this will also be included in every tier 1 access token with the claim
name "**credential\_id**" of the
JWT([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519))

Note that the credential ID will change in time: e.g. when a credential
is compromised a new issuance of credentials must occur, requesting a
new keypair creation.

###### Identity Attributes

Participant identity attributes are used to enable the specification of
access to a subset of functionalities for a participant. In the context
of Tier 2 communication, the presence of Identity Attributes ensures
ABAC compliance. Specifically, services provided by dataspace
participants to other participants can be protected by one or more
Attributes. 

A subset of those attributes can be assigned to Tier 1 roles meaning that every end user belonging to this role owns it, and is represented as in the following example; 

identity\_attributes : \[ "DATA\_CONSUMER", "DATA\_ACCESS\_LEVL1"\]

this will also be included in every tier 1 access token with the claim
name "**identity\_attributes**" of the
JWT([rfc7519](https://datatracker.ietf.org/doc/html/rfc7519))

Here is the updated list of Identity Attributes that are used inside
SIMPL Open:

<table>
<thead>
<tr class="header">
<th><strong>Human Readable Attribute Name</strong></th>
<th><strong>Identity Attribute Value</strong></th>
<th><strong>Participant Type</strong></th>
<th><strong>Description</strong></th>
<th><strong>Predefined</strong></th>
<th><strong>Assignable</strong></th>
<th><strong>IsRight</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Consumer</td>
<td>CONSUMER</td>
<td>Consumer</td>
<td>Identity attribute used for tagging an end user able to act as a user of a data consumer participant</td>
<td>true</td>
<td>false</td>
<td>false</td>
</tr>
<tr class="even">
<td>Data Provider</td>
<td>DATA_PROVIDER</td>
<td>Data Provider</td>
<td>Identity attribute used to tag the data provider</td>
<td>true</td>
<td>false</td>
<td>false</td>
</tr>
<tr class="odd">
<td>Application Provider</td>
<td>APP_PROVIDER</td>
<td>Application Provider</td>
<td>Identity attribute used to tag the application provider</td>
<td>true</td>
<td>false</td>
<td>false</td>
</tr>
<tr class="even">
<td>Infrastructure Provider</td>
<td>INFRA_PROVIDER</td>
<td>Infrastructure Provider</td>
<td>Identity attribute used to tag the infrastructure provider</td>
<td>true</td>
<td>false</td>
<td>false</td>
</tr>
<tr class="odd">
<td>Data Provider Publisher</td>
<td>DATA_PROVIDER_PUBLISHER</td>
<td>Data Provider</td>
<td>Identity attribute needed for publishing Data Catalog</td>
<td>true</td>
<td>true</td>
<td>true</td>
</tr>
<tr class="even">
<td>Application Provider Publisher</td>
<td>APP_PROVIDER_PUBLISHER</td>
<td>Application Provider</td>
<td>Identity attribute needed for publishing Application Catalog</td>
<td>true</td>
<td>true</td>
<td>true</td>
</tr>
<tr class="odd">
<td>Infrastructure Provider Publisher</td>
<td>INFRA_PROVIDER_PUBLISHER</td>
<td>Infrastructure Provider</td>
<td>Identity attribute needed for publishing Infrastructure</td>
<td>true</td>
<td>true</td>
<td>true</td>
</tr>
<tr class="even">
<td>Basic Access Level</td>
<td>ACCESS_LEVEL_BASIC</td>
<td>Consumer</td>
<td>Basic Access Level</td>
<td>false</td>
<td>true</td>
<td>true</td>
</tr>
<tr class="odd">
<td>Medium Access Level</td>
<td>ACCESS_LEVEL_MEDIUM</td>
<td>Consumer</td>
<td>Medium Access Level </td>
<td>false</td>
<td>true</td>
<td>true</td>
</tr>
<tr class="even">
<td>Full Access Level</td>
<td>ACCESS_LEVEL_FULL</td>
<td>Consumer</td>
<td>Full Access Level</td>
<td>false</td>
<td>true</td>
<td>true</td>
</tr>
</tbody>
</table>

##### User Roles

Here is the updated list of Roles that are used inside SIMPL Open:

<table>
<thead>
<tr class="header">
<th><strong>Human Readable Role Name</strong></th>
<th><strong>Role Value</strong></th>
<th><strong>Description</strong></th>
<th><strong>Predefined</strong></th>
<th><strong>Participant Type</strong></th>
<th><strong>Assigned Identity Attributes</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Tier 2 authorization manager</td>
<td>T2IAA_M</td>
<td>In the Dataspace Governance Authority is the one who is in charge of defining and changing the onboarding procedure itself, like setting up the mandatory documents and the rules that will be followed by the onboarding process. </td>
<td>true</td>
<td>Governance Authority</td>
<td></td>
</tr>
<tr class="even">
<td>Tier 2 authorization operator</td>
<td>NOTARY</td>
<td>tier 2 authorization operator, the one who is in charge of taking care of onboarding requests and follow their process. It will ask for further documents, it will comment on the onboarding requests, and reject/approve the requests</td>
<td>true</td>
<td>Governance Authority</td>
<td></td>
</tr>
<tr class="odd">
<td>Tier 2 setup administration role</td>
<td>ONBOARDER_M</td>
<td>tier 2 setup administrator role, the one who is in charge of finalizing the tier 2 setup of an agent installation.</td>
<td>true</td>
<td>All Participant</td>
<td></td>
</tr>
<tr class="even">
<td>Tier 2 identity attributes manager</td>
<td>IATTR_M</td>
<td>This role is present only in the Dataspace Governance Authority and its duties are to cover the whole lifecycle of Identity Attributes, from the creation and management to the assignment to participants</td>
<td>true</td>
<td>Governance Authority</td>
<td></td>
</tr>
<tr class="odd">
<td>Tier 1 user and role manager</td>
<td>T1UAR_M</td>
<td>Tier 1 user and roles manager. In the Dataspace Governance Authority, this role will manage local roles and dataspace identity attributes (defining them and assigning them to participant types + defining their assignability). In any dataspace participant, this role will manage local roles and identity attributes assignment to local roles</td>
<td>true</td>
<td>All Participant</td>
<td></td>
</tr>
<tr class="even">
<td></td>
<td>Ro-MU-CA</td>
<td>Role defined in XFSC Federated Catalogue: Catalogue Administrator</td>
<td>true</td>
<td>Governance Authority</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Ro-MU-A</td>
<td>Role defined in XFSC Federated Catalogue: Participant Administrator</td>
<td>true</td>
<td>Providers</td>
<td><p>DATA_PROVIDER_PUBLISHER</p>
<p>APP_PROVIDER_PUBLISHER</p>
<p>INFRA_PROVIDER_PUBLISHER</p></td>
</tr>
<tr class="even">
<td></td>
<td>Ro-SD-A</td>
<td>Role defined in XFSC Federated Catalogue: Self-Description Administrator</td>
<td>true</td>
<td>Governance Authority</td>
<td></td>
</tr>
<tr class="odd">
<td></td>
<td>Ro-Pa-A</td>
<td>Role defined in XFSC Federated Catalogue: Participant User Administrator</td>
<td>true</td>
<td>Providers</td>
<td><p>DATA_PROVIDER_PUBLISHER</p>
<p>APP_PROVIDER_PUBLISHER</p>
<p>INFRA_PROVIDER_PUBLISHER</p></td>
</tr>
<tr class="even">
<td>Researcher</td>
<td>RESEARCHER</td>
<td>Researcher that is able to access research only datasets</td>
<td>false</td>
<td>Consumer</td>
<td>ACCESS_LEVEL_MEDIUM</td>
</tr>
</tbody>
</table>

#### Audit

##### Audit Logging

###### Business Logging

Business logs are generated for each type of operation on the Simpl-Open
agent:

1.  For synchronous operations:

    1.  Request;

    2.  Response.

2.  For asynchronous operations:

    1.  Request;

    2.  ACK of the request;

    3.  Callback;

    4.  ACK of the callback.

Business logs are generated in 2 places (in 2 different Elastic
indexes):

1.  The Tier 1 API Gateway for Human to Machine interactions;

2.  The tier 2 API Gateway for M2M interactions.

Business logs contain the following fields:

1.  1.  **Timestamp** - Date and time at which the log was created;

    2.  **Origin** - Reference to the end-user (Tier I) or Simpl-Open
        agent (Tier II) that initiates the HTTP call;

    3.  **Destination** - Reference to the end-user (Tier I) or
        Simpl-Open agent (Tier II) which is targeted by the HTTP call;

    4.  **Business Operations** - Reference to the operation that is
        triggered (List to be defined);

    5.  **Message type** - For both sync and async transactions, 4
        types: request, request ACK, response, response ACK;

    6.  **Correlation ID** - ID automatically generated by the first
        request in a transaction and is reused by the response and ACKs
        to correlate between them messages that are part of a same
        transaction.

#### Contracts

##### Billing

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Licence asset management

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### SLA Management

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Usage Contracts

#### Federation Management

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Federation Orchestration

#### Monitoring

Only Business Monitoring (logging all actions taken by users) is in
scope of the MVP and the relevant content is depicted under the Audit
Logging section.

This section is only a placeholder for capabilities falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Application Usage

##### Data Usage

##### Infrastructure Usage

##### Energy metrics and alerts

##### Performance Monitoring & Enactment

##### QoS metrics and alerts

##### Usage Policies

#### Network

This section is only a placeholder for capabilities falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Firewall

##### VPN

#### Reporting

This section is only a placeholder for capabilities falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Energy efficiency/sustainability

##### Exporting

##### Log info extraction

##### Performance

##### Platform usage

#### Security

##### Encryption

##### Guaranteed Authenticity / Integrity

### Infrastructure Services & Supporting Infrastructure Services

#### Cloud & Edge Computing

##### Container Provisioning

##### Storage Provisioning

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### VM Provisioning

#### HPC

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

#### Infrastructure Discovery

##### Infrastructure Catalogue

##### Metadata Description (Infra)

Structure of Self Descriptions (SD) and Policies are defined under the
Data discovery capability and are also applicable here to
infrastructure.

The difference is on the mapping of required attributes to SD entities
and attributes.

**Infrastructure Offering:**

<table>
<thead>
<tr class="header">
<th><strong>Simpl Attribute</strong></th>
<th><strong>Entity</strong></th>
<th><strong>Attribute</strong></th>
<th><strong>Cardinality</strong></th>
<th><strong>Mandatory / Recommended</strong></th>
<th><strong>Data Type</strong></th>
<th><strong>Constraint</strong></th>
<th><strong>Comment</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Resource Type</td>
<td>infrastructure-properties</td>
<td></td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:in("vm" "container" "block_storage" "object_storage" "relational_db" "document_db")</td>
<td></td>
</tr>
<tr class="even">
<td>Region and availability zone</td>
<td>infrastructure-properties</td>
<td></td>
<td>1..n</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:in("eu-west-1" "eu-west-2" "eu-west-3" "eu-central-1" "eu-north-1" "eu-south-1" "eu-south-2")</td>
<td></td>
</tr>
<tr class="odd">
<td>Size and capacity</td>
<td>infrastructure-properties</td>
<td></td>
<td>0..1</td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:pattern "\d+(\.\d+)?\s?(B|KB|MB|GB|TB|PB|EB|ZB|YB)"</td>
<td></td>
</tr>
<tr class="even">
<td>Operating system and image</td>
<td>infrastructure-properties</td>
<td></td>
<td>0..1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>Network configuration</td>
<td>infrastructure-properties</td>
<td></td>
<td>0..1</td>
<td>Recommended</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>Security settings (access control, security groups/firewalls, encryption)</td>
<td>infrastructure-properties</td>
<td></td>
<td>0..1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>Instance type</td>
<td>infrastructure-properties</td>
<td></td>
<td>0.1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>Storage type</td>
<td>infrastructure-properties</td>
<td></td>
<td>0.1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>Backup and redundancy</td>
<td>infrastructure-properties</td>
<td></td>
<td>0..1</td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:in("full-backup" "incremental-backup" "differential-backup")</td>
<td></td>
</tr>
<tr class="even">
<td>Scalability options</td>
<td>infrastructure-properties</td>
<td></td>
<td>0..1</td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:in("dynamic-scaling" "scheduled-scaling", "sharding")</td>
<td></td>
</tr>
<tr class="odd">
<td>Monitoring and logging</td>
<td>infrastructure-properties</td>
<td></td>
<td>0..1</td>
<td>Recommended</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>Tags and metadata</td>
<td>infrastructure-properties</td>
<td>keywords</td>
<td>0..16</td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:maxLength 50</td>
<td></td>
</tr>
<tr class="odd">
<td>External Url</td>
<td>infrastructure-properties</td>
<td></td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:maxLength 255</td>
<td></td>
</tr>
</tbody>
</table>

##### Search Engine (Infra)

#### PaaS Services

This section is only a placeholder for capabilities falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

#### Supporting Infrastructure Services

##### Distributed Management

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Infrastructure Orchestration

### User Data Services & Supporting Data Services

#### Application Discovery

This section is only a placeholder for capabilities falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Application Catalogue

##### Metadata Description (App)

##### Search Engine (App)

#### Application Sharing

This section is only a placeholder for capabilities falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Calculation Algorithms

##### Machine Learning Model

##### Software, Apps (3D rendering engines, etc..)

#### Data Discovery

##### Data Catalogue

##### Metadata description (Data)

###### Structure of Self Descriptions (SD)

The structure of Self Descriptions should be based on the [GAIA-X
Trustframework](https://gaia-x.gitlab.io/policy-rules-committee/trust-framework/trust_anchors/).
There are already GAIA-X powered data spaces providing such a SD. This
way the created SD can be easily reused and be enhanced by the special
requierements of each sectoral data space. 

**<span class="underline">Base Entities and their relationship due to
GAIA-X Trustframework</span>**

<img src="./media/image64.png" style="width:7.05in;height:3.40833in" />

The description of the attributes for each Entity is described in the
[GX-Trustframework](https://gaia-x.gitlab.io/policy-rules-committee/trust-framework/service_and_subclasses/)
document and the respective chapters.

**<span class="underline">Proposed enhancements based on SIMPL
requirements related to ServiceOffering from GAIA-X
Trustframework</span>**

<img src="./media/image65.png" style="width:6.5in;height:5.90833in" />

**<span class="underline">Mapping of SIMPL required attributes to SD
Entities and attributes</span>**

Suggestions for enhancing the SD with Data Types and Constraints: 

In order to allow ServiceProvider reusing their Self Descriptions
according to GAIA-X Trustframework, we suggest to map the attributes to
mandatory attributes defined by GAIA-X Trustframework and enhance the SD
with SIMPL entities for additional mandatory attributes due to SIMPL
needs.

**Data Offering:**

<table>
<thead>
<tr class="header">
<th><strong>Simpl Attribute</strong></th>
<th><strong>Entity</strong></th>
<th><strong>Attribute</strong></th>
<th><strong>Cardinality</strong></th>
<th><strong>Mandatory / Recommended</strong></th>
<th><strong>Data Type</strong></th>
<th><strong>Constraint</strong></th>
<th><strong>Comment</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Unique identifier</td>
<td>service-offering</td>
<td>id</td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td></td>
<td>The id of the ServiceOffering. usually refering to a DID. <strong>Set automatically.</strong></td>
</tr>
<tr class="even">
<td>Title</td>
<td>service-offering</td>
<td>name</td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:maxLength 255</td>
<td>A human readable name of the service offering</td>
</tr>
<tr class="odd">
<td>Description</td>
<td>service-offering</td>
<td>description</td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:maxLength 1000</td>
<td>a short description of the service offering</td>
</tr>
<tr class="even">
<td>Location of the dataset (e.g. URL, handle)</td>
<td>service-offering</td>
<td>serviceAccessPoint</td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:anyURI</td>
<td>sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&amp;//=]*)"</td>
<td>a list of <a href="https://en.wikipedia.org/wiki/Service_Access_Point">Service Access Point</a> which can be an endpoint as a mean to access and interact with the resource</td>
</tr>
<tr class="odd">
<td>Keywords</td>
<td>service-offering</td>
<td>keywords</td>
<td>0..16</td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:maxLength 50</td>
<td>list of keywords</td>
</tr>
<tr class="even">
<td>Language (of the metadata, like the title, description)</td>
<td>service-offering</td>
<td>inLanguage</td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:languageIn ("bg" "hr" "cs" "da" "nl" "en" "et" "fi" "fr" "de" "el" "hu" "ga" "it" "lv" "lt" "mt" "pl" "pt" "ro" "sk"  "sl" "es" "sv")</td>
<td>The language of the content or performance or used in an action. Please use one of the language codes from the <a href="http://tools.ietf.org/html/bcp47">IETF BCP 47 standard</a>. See also <a href="https://schema.org/availableLanguage">availableLanguage</a>.</td>
</tr>
<tr class="odd">
<td>Version</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>The version of the self-description. Technical property, set automatically.</td>
</tr>
<tr class="even">
<td>Creation date</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>xsd:dateTimeStamp</td>
<td></td>
<td>The first onboarding date. Technical property, set automatically.</td>
</tr>
<tr class="odd">
<td>Last update date</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>xsd:dateTimeStamp</td>
<td></td>
<td> The last update date. Technical property, set automatically.</td>
</tr>
<tr class="even">
<td>SD Schema</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>Reference to the used Schema ID (and version). Technical property, set automatically.</td>
</tr>
<tr class="odd">
<td>Data Provider</td>
<td>provider-information</td>
<td>providedBy</td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:maxLength 255</td>
<td>Reference to Participant SD. <strong>To be Set automatically.</strong></td>
</tr>
<tr class="even">
<td>Contact point (who to contact in case of questions/issues)</td>
<td>provider-information</td>
<td>contact</td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:pattern "^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$"</td>
<td>email adress of the contact point</td>
</tr>
<tr class="odd">
<td>License</td>
<td>offering-price</td>
<td>license</td>
<td>1..n</td>
<td>Mandatory</td>
<td>xsd:anyURI</td>
<td><p>sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&amp;//=]*)"</p>
<p>sh:maxLength 255</p></td>
<td>A list of <a href="https://github.com/spdx/license-list-data/tree/master/jsonld">SPDX</a> identifiers or URL to document</td>
</tr>
<tr class="even">
<td>Price Type</td>
<td></td>
<td></td>
<td></td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:in("free" "commercial")</td>
<td>Link to price in the future.</td>
</tr>
<tr class="odd">
<td>Price (free, under cost)</td>
<td>offering-price</td>
<td>price</td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:decimal</td>
<td>sh:minInclusive 0</td>
<td></td>
</tr>
<tr class="even">
<td>Currency</td>
<td></td>
<td></td>
<td></td>
<td>Mandatory</td>
<td>xsd:string</td>
<td>sh:in("BGN" "EUR" "CZK" "DKK" "HUF" "PLN" "RON" "SEK" )</td>
<td></td>
</tr>
<tr class="odd">
<td>Access policy (to define who can access the dataset)</td>
<td>service-policy</td>
<td>policy</td>
<td>0..n</td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:pattern "[:,\{\}\[\]]|(\".*?\")|('.*?')|[-\w.]+"</td>
<td>a list of policy expressed using a DSL (e.g., Rego or ODRL) (access control, throttling, usage, retention, …)</td>
</tr>
<tr class="even">
<td>Usage policy (to define how a dataset can be used)</td>
<td>service-policy</td>
<td>policy</td>
<td>0..n</td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:pattern "[:,\{\}\[\]]|(\".*?\")|('.*?')|[-\w.]+"</td>
<td>a list of policy expressed using a DSL (e.g., Rego or ODRL) (access control, throttling, usage, retention, …)</td>
</tr>
<tr class="odd">
<td>Compliance: Indicates compliance with relevant data protection regulations and standards.</td>
<td>service-policy</td>
<td>dataProtectionRegime</td>
<td>0..n</td>
<td>Recommended</td>
<td>xsd:string</td>
<td>sh:pattern "[:,\{\}\[\]]|(\".*?\")|('.*?')|[-\w.]+"</td>
<td></td>
</tr>
<tr class="even">
<td>Provenance</td>
<td>dataset-properties</td>
<td>producedBy</td>
<td>1</td>
<td>Recommended</td>
<td>xsd:anyURI</td>
<td>sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&amp;//=]*)"</td>
<td>a resolvable link to the participant self-description legally enabling the data usage</td>
</tr>
<tr class="odd">
<td>Format under which the data is distributed (e.g. csv, xml, …)</td>
<td>dataset-properties</td>
<td></td>
<td>1</td>
<td>Mandatory</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>Schema of the dataset, depends on the type of data for JSON it would be JSON Schema Description that states what fields the data has and the types.</td>
<td>dataset-properties</td>
<td>openAPI</td>
<td>0..n</td>
<td>Recommended</td>
<td>xsd:anyURI</td>
<td>sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&amp;//=]*)"</td>
<td>URL of the <a href="https://github.com/OAI/OpenAPI-Specification/blob/3.1.0/versions/3.1.0.md">OpenAPI documentation</a></td>
</tr>
<tr class="odd">
<td>Additional Information about the dataset</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>xsd:anyURI</td>
<td>sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&amp;//=]*)"</td>
<td></td>
</tr>
<tr class="even">
<td>Related datasets</td>
<td>dataset-properties</td>
<td></td>
<td>0..n</td>
<td>Recommended</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>Target users</td>
<td>dataset-properties</td>
<td></td>
<td>0..n</td>
<td>Recommended</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>Data Quality (to include metrics such as completeness, accuracy, timeliness and other)</td>
<td>dataset-properties</td>
<td></td>
<td>0..n</td>
<td>Recommended</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>Encryption: Describes the encryption algorithms and keys used to secure the data.</td>
<td>dataset-properties</td>
<td></td>
<td>0..1</td>
<td>Recommended</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>Anonymization/pseudonymization: Indicates whether sensitive information has been anonymized or pseudonymized to protect privacy.</td>
<td>dataset-properties</td>
<td></td>
<td>0..1</td>
<td>Recommended</td>
<td>xsd:string</td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td><strong>Contract template Name</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td>1..n</td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>Name of the template</td>
</tr>
<tr class="even">
<td><strong>Contract template Hash </strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td></td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>hash value of the linked document</td>
</tr>
<tr class="odd">
<td><strong>Contract template (human-readable) newly added</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td>1..n</td>
<td></td>
<td>xsd:anyURI</td>
<td>sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&amp;//=]*)"</td>
<td>a resolvable link to the Terms and Conditions applying to that service.</td>
</tr>
<tr class="even">
<td><strong>Contract template</strong> <strong>Hash Algorithm</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td></td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>Hash Algorithm that has been used to create the hash value of the linked document</td>
</tr>
<tr class="odd">
<td><strong>SLA template Name</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td>1..n</td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>Name of the template</td>
</tr>
<tr class="even">
<td><strong>SLA template Hash </strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td></td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>hash value of the linked document</td>
</tr>
<tr class="odd">
<td><strong>SLA template (human-readable) newly added</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td>1..n</td>
<td></td>
<td>xsd:anyURI</td>
<td>sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&amp;//=]*)"</td>
<td>a resolvable link to the Terms and Conditions applying to that service.</td>
</tr>
<tr class="even">
<td><strong>SLA template</strong> <strong>Hash Algorithm</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td></td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>Hash Algorithm that has been used to create the hash value of the linked document</td>
</tr>
<tr class="odd">
<td><strong>billing template Name</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td>1..n</td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>Name of the template</td>
</tr>
<tr class="even">
<td><strong>billing template Hash </strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td></td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>hash value of the linked document</td>
</tr>
<tr class="odd">
<td><strong>billing template (human-readable) newly added</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td>1..n</td>
<td></td>
<td>xsd:anyURI</td>
<td>sh:pattern "[(http(s)?):\/\/(www\.)?a-zA-Z0-9@:%._\+~#=]{2,256}\.[a-z]{2,6}\b([-a-zA-Z0-9@:%_\+.~#?&amp;//=]*)"</td>
<td>a resolvable link to the billing template applying to that service.</td>
</tr>
<tr class="even">
<td><strong>billing template</strong> <strong>Hash Algorithm</strong></td>
<td>TBD</td>
<td>termsAndConditions</td>
<td></td>
<td></td>
<td>xsd:string</td>
<td></td>
<td>Hash Algorithm that has been used to create the hash value of the linked document</td>
</tr>
</tbody>
</table>

**termsAndCondition structure (defined by GAIA-X Trustframework)**

<table>
<thead>
<tr class="header">
<th><strong>Attribute</strong></th>
<th><strong>Cardinality</strong></th>
<th><strong>DataType</strong></th>
<th><strong>Comment</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>URL</td>
<td>1</td>
<td>xsd:string</td>
<td>a resolvable link to document</td>
</tr>
<tr class="even">
<td>hash</td>
<td>1</td>
<td>xsd:string</td>
<td>SHA256 of the above document</td>
</tr>
</tbody>
</table>

**dataAccountExport structure (defined by GAIA-X Trustframework)**

The purpose is to enable the participant ordering the service to assess
the feasibility to export its personal and non-personal data out of the
service.  
This export shall cover account data e.g., account holder’s billing
information, information on the PII held - but also data provided
previously to the service by the user.

<table>
<thead>
<tr class="header">
<th><strong>Attribute</strong></th>
<th><strong>Cardinality</strong></th>
<th><strong>DataType</strong></th>
<th><strong>Comment</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>requestType</td>
<td>1</td>
<td>xsd:string</td>
<td>the mean to request data retrieval: API, email, webform,<br />
unregisteredLetter, registeredLetter, supportCenter</td>
</tr>
<tr class="even">
<td>accessType</td>
<td>1</td>
<td>xsd:string</td>
<td>type of data support: digital, physical</td>
</tr>
<tr class="odd">
<td>formatType</td>
<td>1</td>
<td>xsd:string</td>
<td>type of Media Types (formerly known as MIME types) as defined by the <a href="https://www.iana.org/assignments/media-types/media-types.xhtml">IANA</a>.</td>
</tr>
</tbody>
</table>

###### Policy

For our context we want to define both access and usage policies for
resources (Data, Application or Infrastructure)

We follow the definition of the Data Space Support Center:

-   *Access Rules/Policy: define whether access to a resource is allowed
    or not.*

-   *Usage Rules/Policy: define how a resource might or may not be
    used.*

*Access control policies control the authorisation to access specific
data while the data rights owner retains direct control over the data.
Usage policies, including consent, regulate the permissible actions and
behaviours related to the utilisation of the accessed data, which means
keeping control of data even after the items have left the trust
boundaries of the data owner.*

<https://dssc.eu/space/BVE/357075567/Access+%26+Usage+Policies+Enforcement#Data-Space-Registry>

Following this definition the access policies are checked before the
provider gives (at least partial) control over to the consumer. The
usage policies describe the behavior after the consumer has access to
the resource (Data, Application or Infrastructure).

**<span class="underline">Policy Language</span>**

We need a formal and machine-readable way to express and enforce the
policies. We want to use Open Digital Rights Language (ODRL) to write
both access and usage policies. <https://www.w3.org/TR/odrl-model/>

The key components of ODRL are:

Here are the key components of an ODRL usage policy:

1.  **Asset**: The digital content or service to which the policy
    applies;

2.  **Permissions**: Actions that are allowed with respect to the asset
    (e.g., read, download);

3.  **Prohibitions**: Actions that are explicitly forbidden;

4.  **Constraints**: Conditions or limitations that must be met for the
    permissions to apply (e.g., time restrictions);

5.  **Duties**: Obligations that must be fulfilled by the user in order
    to exercise a permission (e.g., attribution, payment).

Different ways exist to serialize ODRL expressions we want to use
JSON-LD for this part:

{

"@context": "http://www.w3.org/ns/odrl.jsonld",

"@type": "Policy",

"uid": "http://example.com/policy/123",

"profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",

"permission": \[

{

"target": "http://example.com/asset/image123",

"action": "http://www.w3.org/ns/odrl/2/distribute",

"constraint": \[

{

"leftOperand": "http://www.w3.org/ns/odrl/2/purpose",

"operator": "http://www.w3.org/ns/odrl/2/eq",

"rightOperand": "http://www.example.com/vocab\#nonCommercial"

},

{

"leftOperand": "http://www.w3.org/ns/odrl/2/payAmount",

"operator": "http://www.w3.org/ns/odrl/2/eq",

"rightOperand": "0"

}

\],

"duty": \[

{

"action": "http://www.w3.org/ns/odrl/2/attribution"

}

\]

}

\],

"prohibition": \[

{

"target": "http://example.com/asset/image123",

"action": "http://www.w3.org/ns/odrl/2/modify"

}

\]

}

**<span class="underline">Access Policy</span>**

Here is an example for an access policy for a dataset provided by a data
provider. The policy will specify who can access the data, under what
conditions, and for how long.

Scenario:

-   The dataset contains research data that can be accessed by different
    roles:

    -   Researchers: Full access to the data for analysis;

    -   Students: Limited access to anonymized data for study purposes;

    -   External partners: Access to aggregated data for collaboration
        purposes.

-   The access is granted for a specific period;

-   The access is granted only for the geographic location of the EU.

We use different datasets for the full data, anonymized data and
aggregated data.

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

"permission": \[

{

"assignee": {

"uid": "SECURITY\_ATTRIBUTE",

"role": "http://www.w3.org/ns/odrl/2/assignee"

},

"action": \[

{ "name": "http://www.w3.org/ns/odrl/2/read" }

\],

"target": "http://example.com/dataset/research123/aggregated",

"constraint": \[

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

\]

}

\]

}

**<span class="underline">Minimal Access Policy</span>**

For the MVP we plan to support access policies with limited expressive
power. It is possible to define two different actions

-   <http://www.w3.org/ns/odrl/2/>**read**: the attribute holder is able
    to search for the dataset/application/infrastructure;

-   <http://www.w3.org/ns/odrl/2/>**use**:  The attribute holder can
    consume the dataset/application/infrastructure.

while **use** implies **read**.

For constraints we plan to support date time constraints that allow to
specify when the policy should be valid.

{RESSOURCE\_URI}, {POLICY\_URI}, {PROVIDER\_URI} are later automatically
replaced with the correct URI. {SECURITY\_ATTRIBUTE\_URI} need to be
specified but we provide a documentation with the available URI, as well
as the action (read for searching and use for consumption, which implies
read)

{

"@context": "http://www.w3.org/ns/odrl.jsonld",

"@type": "Policy",

"uid": "{POLICY\_URI}",

"profile": "http://www.w3.org/ns/odrl/2/odrl.jsonld",

"target": "{RESSOURCE\_URI}",

"assigner": {

"uid": "{PROVIDER\_URI}",

"role": "http://www.w3.org/ns/odrl/2/assigner"

},

"permission": \[

{

"assignee": {

"uid": "{SECURITY\_ATTRIBUTE\_URI}",

"role": "http://www.w3.org/ns/odrl/2/assignee"

},

"action": \[

{ "name": "http://www.w3.org/ns/odrl/2/{read/use}" }

\],

"target": "{RESSOURCE\_URI}",

"constraint": \[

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

\]

}

\]

}

1.  API to get all available attributes with description about the
    semantic. When will this be available and can we get static list so
    we can start developing.

    1.  Prioritizes before the MTLS.

    2.  Availability not clear.

    3.  Provide a static list.

2.  API to get the attributes of the searching consumer. For the use of
    filtering the results of the catalogue search:

    1.  over the public key.

    2.  from the JWT, attributes are in the payload.

3.  How to get Provider ID? While you use self-description? Can we
    somehow get the ID of the provider from an API to add this
    information to the Self-description:

    1.  unique id of the agent is the public key, from the vault
        (HashiCorp/OCM) or the public endpoint.

    2.  self-description in long run of the participants.

4.  Map Policy to ABAC (who is doing it?):

    1.  ABAC only for first layer.

    2.  Second Layer with policy evaluation in EDC.

<img src="./media/image66.png" style="width:6.49167in;height:3.80833in" />

##### Search Engine (Data)

#### Data Governance

##### Data Lineage

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Data Profiling

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Data Quality Rules

#### Data Processing

##### Data Analytics

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Data Anonymisation

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Data Visualisation

Expected content in October 2024

#### Data Sharing 

##### Simple Data Transfer

##### Bulk Data Transfer

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Data Storage Connector

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

##### Data Streaming

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

#### Supporting Data Services

##### Data Orchestration

##### Distributed Execution

This section is only a placeholder for a capability falling behind the
scope of the MVP (December 2024) and will be completed at a later time.

Annexes
=======

**Glossary of Terms**
---------------------

This section provides a comprehensive list of terms and definitions
essential for understanding Simpl's terminology.

### Simpl Glossary 

<table>
<thead>
<tr class="header">
<th><strong>Term</strong></th>
<th><strong>Definition</strong></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td><strong>(Simpl-Open) Agent</strong></td>
<td>An agent serves as a local gateway towards the data space services.</td>
</tr>
<tr class="even">
<td><strong>Access Policy</strong></td>
<td>Access policies are rules and conditions prepositioned as to how the provider wants to control the service. The access policy allows you to configure operations, permissions, access rules, and selection rules that restricts/allow certain access to a service.</td>
</tr>
<tr class="odd">
<td><strong>Actor</strong></td>
<td>An actor refers to an entity or participant that interacts with the system. Actors can be users, applications, Simpl-agent, etc. They play specific roles and have distinct permissions within the data space ecosystem.</td>
</tr>
<tr class="even">
<td><strong>Applicant</strong></td>
<td>An "applicant" refers to an entity that submits an application or request to join a data space. This term is typically used in contexts where a selection or approval process is in place. Applicants are at the initial stage of engagement with the data space, seeking approval or acceptance which is based on the criteria and procedures set by the Data Space Governance Authority </td>
</tr>
<tr class="odd">
<td><strong>Application Catalogue</strong></td>
<td>Application providers publish their service descriptions to the application catalogue which can be queried and discovered by consumers.</td>
</tr>
<tr class="even">
<td><strong>Application Provider</strong></td>
<td>The application providers cover all the data space actors offering applications to the consumers or any other type of participant. The term “application” is used in a rather broad sense in this document, and it covers any sort of executables including applications, as well as algorithms, such as a trained AI model that users can leverage to analyse their data. Application providers can also define the access control policies regarding their resources and bill the users for their usage. </td>
</tr>
<tr class="odd">
<td><strong>Authentication provider</strong><br />
<strong>federation</strong></td>
<td>An Authentication Provider Federation is a collaborative arrangement between multiple authentication providers that enables users to authenticate seamlessly across different systems, organisations, or services using a unified and interoperable framework. This federation facilitates the sharing of authentication credentials and ensures a consistent and secure authentication experience across various platforms.</td>
</tr>
<tr class="even">
<td><strong>Capability</strong></td>
<td>Capability refers to the inherent power, capacity, or potential of the data space to perform specific tasks or achieve certain outcomes. This could involve the ability to integrate, analyse, and share data across different systems, the capacity to handle large volumes of data, or the potential to support complex data-driven processes.</td>
</tr>
<tr class="odd">
<td><strong>Catalogue</strong></td>
<td>The catalogues enable the discovery of services within the data space. </td>
</tr>
<tr class="even">
<td><strong>Consent</strong></td>
<td>‘Consent’ of the data subject means any freely given, specific, informed and unambiguous indication of the data subject's wishes by which he or she, by a statement or by a clear affirmative action, signifies agreement to the processing of personal data relating to him or her; (<a href="https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX:32016R0679&amp;qid=1695204484632#d1e1489-1-1"><span class="underline">GDPR Art. 4(11)</span></a>)<sup>1</sup></td>
</tr>
<tr class="odd">
<td><strong>Consumer</strong></td>
<td>A consumer aims at using data, applications and infrastructure shared by providers. They can search for these and use them as allowed by the policies. For data, this means typically either using them online by utilising the infrastructure and applications provided by application and infrastructure providers, or if policy allows, download them for local usage. </td>
</tr>
<tr class="even">
<td><strong>Contract Offering</strong></td>
<td><p>A contract offering is a promise made by the Provider to the Consumer (the offeree) to provide a service under certain conditions, quality KPI for a certain agreed price.</p>
<p>Such an offering could, for example, consist of:</p>
<ul>
<li><p>SLA Agreement that guarantees the quality of service;</p></li>
<li><p>A License agreement on which terms and conditions the service can be consumed;</p></li>
<li><p>A Billing schema on how the service is invoiced and the pricing.</p></li>
</ul></td>
</tr>
<tr class="odd">
<td><strong>CRUD interface</strong></td>
<td>A set of backend API and fronted UIs that realise the Create, Read, Update and Delete operations on a specific entity</td>
</tr>
<tr class="even">
<td><strong>Data access policy</strong></td>
<td><p>A data policy defined by the data rights holder for the access of their shared data in a data space.<sup>1</sup></p>
<p>Explanatory text:</p>
<p>A data access policy that provides operational guidance to a data provider for deciding whether to process or reject a request for providing access to specific data. Data access policies are created and maintained by the data rights holders.</p></td>
</tr>
<tr class="odd">
<td><strong>Data Catalogue</strong></td>
<td>Data providers publish their service descriptions to the data catalogue which can be queried and discovered by consumers.</td>
</tr>
<tr class="even">
<td><strong>Data policy</strong></td>
<td><p>A set of rules, working instructions, preferences and other guidance to ensure that data is obtained, stored, retrieved, and manipulated consistently with the standards set by the governance framework or data rights holders.<sup>1</sup></p>
<p>Explanatory text: </p>
<p>Data policies govern aspects of data management within or between data spaces, such as access, usage, security, and hosting.</p></td>
</tr>
<tr class="odd">
<td><strong>Data Provider</strong></td>
<td>This category covers all the data space actors <span class="underline">offering data</span> to the consumers. They can share one or more data sets and regulate the access and usage over the data with the help of policies. In order to compensate the data usage, the data providers can also bill the data space consumers. An example of a data provider can be an energy network operator sharing data on the energy grid load towards energy production facilities (who act as consumers) for production optimisation application. </td>
</tr>
<tr class="even">
<td><strong>Data space</strong></td>
<td>A distributed system defined by a governance framework that enables secure and trustworthy data, application, and infrastructure transactions between participants while supporting trust and sovereignty. A data space is implemented by one or more infrastructures and enables one or more use cases.<sup>1</sup></td>
</tr>
<tr class="odd">
<td><strong>Data space governance authority</strong></td>
<td>The data space participant that is accountable for creating, developing, operating, maintaining and enforcing the governance framework for a particular data space.<sup>1</sup></td>
</tr>
<tr class="even">
<td><strong>Data space participant</strong></td>
<td>A party that has committed to the governance framework of a particular data space and may have one or more roles in it.</td>
</tr>
<tr class="odd">
<td><strong>Data usage contract</strong></td>
<td><p>An agreement between a data rights holder or data provider, and a data recipient specifying the terms and conditions of a data exchange, which may refer to specific data policies.<sup>1</sup></p>
<p>Explanatory text:</p>
<p>The term data usage contract can also be used for usage contracts related to data services.</p></td>
</tr>
<tr class="even">
<td><strong>Digital signer role</strong></td>
<td>Digital signer role is an extended role (in Tier 1) that identifies the end users who are able to digitally sign in on behalf of a participant. </td>
</tr>
<tr class="odd">
<td><strong>End user</strong></td>
<td><p>An end user is either:</p>
<ul>
<li><p>a real person (human actor) that interacts with the Simpl-Open agent mostly through the UI;</p></li>
<li><p>an IT system (machine actor) that interacts with the Simpl-Open agent through APIs.</p></li>
</ul></td>
</tr>
<tr class="even">
<td><strong>Feature </strong></td>
<td>A feature is a distinctive attribute or characteristic of the data space platform that contributes to its overall functionality. Features are specific aspects or components designed to provide particular services or tools to users, enhancing the user experience or enabling specific operations.</td>
</tr>
<tr class="odd">
<td><strong>Functionality</strong></td>
<td>Functionality refers to the range of operations and tasks that the data space is designed or expected to perform. It encompasses the practical uses and applications of the data space, ensuring that it serves its intended purpose effectively. Functionality includes both the basic operations (e.g., data storage, data querying) and more complex operations (e.g., automated data processing, real-time data analytics) that the data space may support.</td>
</tr>
<tr class="even">
<td><strong>Identity Attribute</strong></td>
<td>Identity Attributes are the characteristics or values of a Simpl-Open agent (e.g. "Data Provider Publisher" or "Basic Access Level") involved in an access event. Identity Attributes are used to enforce ABAC (attributes-based access control) in the agent-to-agent communication (tier 2).</td>
</tr>
<tr class="odd">
<td><strong>Identity Authority (component)</strong></td>
<td>The identity authority is a potential module of the Governance Authority and is responsible for establishing, maintaining, and verifying the identity of participants within that data space.</td>
</tr>
<tr class="even">
<td><strong>Identity provider federation</strong></td>
<td>An <strong>I</strong>dentity Provider Federation is a collaborative arrangement between multiple identity providers that allows for the sharing and mutual recognition of user identities across different organisations, domains, or services. This federation enables users to use a single set of credentials to access multiple systems or services, thereby simplifying the authentication process and enhancing user convenience while maintaining security and trust.</td>
</tr>
<tr class="odd">
<td><strong>Infrastructure Catalogue</strong></td>
<td>Infrastructure providers publish their service descriptions to the infrastructure catalogue which can be queried and discovered by consumers.</td>
</tr>
<tr class="even">
<td><strong>Infrastructure Provider </strong></td>
<td>The infrastructure providers offer infrastructure resources and services to the to the consumers (or possibly to any other type of participant) to enable them to process the data provided by the data providers. They can, for example, launch virtual machines or containers and run applications, algorithms, or other executables on top of the underlying infrastructure. Similarly to the data providers, the infrastructure providers can define access control policies for the infrastructure resources and bill the middleware users for their usage. </td>
</tr>
<tr class="odd">
<td><strong>Onboarding request (request for onboarding)</strong></td>
<td>An onboarding request is a formal application submitted by an entity (the applicant) to join a data space.</td>
</tr>
<tr class="even">
<td><strong>Ontology</strong></td>
<td>An ontology is a formalised and structured knowledge within a specific domain. It includes the concepts (also called the vocabulary) as well as the relationships between the concepts. For the use of the automatic validation, the ontology should be provided in an RDF Schema (RDFS) or Web Ontology Language (OWL) specifications.</td>
</tr>
<tr class="odd">
<td><strong>Participant</strong></td>
<td>A "participant" is an entity that has successfully passed the approval or acceptance in the application process and is now actively involved or engaged in the services offered by the applied data space. Participants are either governance authority, data providers, application providers, infrastructure providers or consumers.</td>
</tr>
<tr class="even">
<td><strong>Policy</strong></td>
<td>Policies define rules that Providers want to enforce in order to control the access and usage of their resources.</td>
</tr>
<tr class="odd">
<td><strong>Quality Rules</strong></td>
<td><p>Quality rules can be defined as a set of guidelines, standards, or criteria used to assess and ensure the quality of a self-description.</p>
<p><em>Explanatory text:  </em><br />
<em>Data quality rules are a formal and structured definition of required quality of the resource description. These rules include assessing completeness, consistency, correctness, and other quality aspects, e.g., defined in ISO 25012. The checks go beyond semantic conformance, such as identifying inconsistencies between data instances, detecting redundant information, or verifying data integrity. The data quality rules can be classified into mandatory rules and recommended rules. Mandatory rules need to be fulfilled completely for all instances, e.g., th</em>e creation date should never be after the update date<em>. For the recommended rule it is possible to define a threshold on how many instances need to fulfil the rule, e.g., it is preferable to provide 4 keywords.</em></p></td>
</tr>
<tr class="even">
<td><strong>Representative</strong></td>
<td>A "representative" refers to the human end user that takes actions on behalf of a participant, such as the: consumer, provider, or governance authority. The representative is special type of end user that represents the participant in the data space.</td>
</tr>
<tr class="odd">
<td><strong>Resource description</strong></td>
<td>Resource description refers to the metadata records that describe various resources, allowing identification, searchability, access management, preservation, and prediction of resource behaviour. These resources can include data, applications, or infrastructure.</td>
</tr>
<tr class="even">
<td><strong>Role Attribute</strong></td>
<td>A role attribute refers to a specific property or characteristic assigned to a user role within a system. A role defines a set of permissions or access rights that a user has within the software, and role attributes provide additional details or constraints that customise or refine these roles.</td>
</tr>
<tr class="odd">
<td><strong>Security attribute provider</strong><br />
<strong>federation</strong></td>
<td>A Security Attribute Provider Federation is a collaborative network of multiple security attribute providers that enables the sharing and management of security-related attributes across different systems, organisations, or services. This federation facilitates a unified approach to attribute management, enhancing security, interoperability, and user experience in various environments.</td>
</tr>
<tr class="even">
<td><strong>Self-description (Technical term for 'resource description')</strong></td>
<td><p>A metadata record that providers use to describe themselves, their data product offerings, and the resources and services their data products are composed of.<sup>1</sup></p>
<p>Explanatory text:</p>
<p>The representation of these metadata must be comprehensible for the data space enabling services that manage self-descriptions through their lifecycle, as well as for data users and any software that assists them.</p></td>
</tr>
<tr class="odd">
<td><strong>Semantic validation</strong></td>
<td><p>Semantic validation involves verifying the data types and some constraints (like mandatory, cardinality, consistent with a vocabulary) for the different properties in the self-description.</p>
<p>Example: Ensuring that a date of birth field contains a valid date that is in the past and not in the future.</p></td>
</tr>
<tr class="even">
<td><strong>Simpl-Open</strong></td>
<td>Open-Source Smart Middleware Platform for Cloud-to-Edge Federations and Data Spaces.</td>
</tr>
<tr class="odd">
<td><strong>Syntax validation</strong></td>
<td><p>Syntax validation refers to the process of checking if the resource description conforms to the defined syntactical rules and formats. It ensures that the input is correctly structured according to the required grammar and patterns.</p>
<p>Example: Ensuring that a JSON file is properly formatted with matching brackets and correct key-value pairs.</p></td>
</tr>
<tr class="even">
<td><strong>Usage Contract</strong></td>
<td><p>A usage contract is the signed agreement between a provider and a consumer, that stipulates the type of services a provider offers to the consumer and includes the conditions and policies the service, provider, and consumer needs to adhere to.</p>
<p>The usage contract is formed and signed by both the Provider &amp; Consumer during the contract negotiation process. The usage contract is afterwards used as an immutable credential by the Provider and the Consumer.</p></td>
</tr>
<tr class="odd">
<td><strong>Usage Policy</strong></td>
<td><p>Usage Policies are policies defined by the provider for the usage of their resource in a data space. The policies regulate the permissible actions and behaviors related to the utilisation of the accessed data/application/infrastructure.</p>
<p>A usage policy defines what actions can be undertaken on a resource by what consumers and under what constraints.</p></td>
</tr>
<tr class="even">
<td><strong>Vocabulary Provider (component)</strong></td>
<td>The vocabulary provider defines the ontologies and vocabularies that are standardised in the data space. </td>
</tr>
</tbody>
</table>

<sup>1</sup><https://dssc.eu/space/Glossary/176553985/DSSC+Glossary+%7C+Version+2.0+%7C+September+2023>

Technology Landscape of Dataspace Open Source Initiative
--------------------------------------------------------

The purpose of this section is to provide a basis for discussions on how
the work of existing initiatives can be taken on-board in the Simpl-Open
project.

First initiatives providing blue prints and specification on data spaces
are considered. Data space is a shared environment/system where data can
be stored, accessed, and exchanged. Second some Open Source Initiatives
are introduced providing free open source software (FOSS) components
which are considered as candidates to be reused for Simpl. FOSS is a
piece of work that anyone can use, change and share freely.

### Open Source Initiative

#### DSSC

Funded by the European Commission as part of the Digital Europe Program,
the [Data Spaces Support Centre
(DSSC)](https://dssc.eu/space/Mission/45285499/Mission) is aimed at the
public sector and companies that want to create sovereign data spaces.
The DSSC provides a [blue print for data
spaces](https://dssc.eu/space/BVE/357073006/Data+Spaces+Blueprint+v1.0)
which is a consistent and comprehensive collection of guidelines to
support the implementation, deployment and maintenance of data spaces.
The blueprint consists of a set of building blocks that specify the
required functionalities and capabilities. However DSSC does not provide
any components to materialise a data space, but a
[glossary](https://dssc.eu/space/BVE/357073672/DSSC+Glossary) with the
definitions of terminology and a curated catalogue [(DSSC
Toolbox)](https://dssc.eu/space/News/blog/533430342/The+DSSC+Toolbox+and+its+validation+scheme)
of tools that comply with the DSSC Blueprint.

#### Gaia-X 

The [Gaia-X European Association for Data and Cloud
AISBL](https://gaia-x.eu/who-we-are/association/) represents the core of
the organisational structure. It is an international non-profit
association under Belgian law (French: association internationale sans
but lucratif, shortened to AISBL). It was founded to develop the
technical framework and operate the Gaia-X Federation services.

[Gaia-X](https://gaia-x.eu/) provides an architecture that defines trust
attributes for identities, services, data, and resources and the
mechanism to digitally validate them via [W3C Verifiable
Credentials](https://www.w3.org/TR/vc-data-model/). The members of the
Association translated EU High Level [Objectives into
criteria](https://gaia-x.gitlab.io/policy-rules-committee/compliance-document/)
which can be digitally validated by distributed
[extensible](https://registry.gaia-x.eu/v1/api/trusted-schemas-registry/v2/schemas)
schemata. Trust anchors are defined as service providers that issue
assurances that participants are truthful on who they claim to be.  

Gaia-X developed OSS components operated by [Digital Clearing
Houses](https://gaia-x.eu/gxdch/) for compliance validation. The Digital
Clearing House brings together agencies from the areas of competition,
consumer, and data protection willing to share information and discuss
how best to enforce rules in the interests of the individual.   

Standard provided by Gaia-X:

-   Architecture;

-   Conceptual model and Schema for distributed digital Infrastructure
    and Data-Ecosystems;

-   Trust Framework (set of rules on common governance and basic level
    of interoperability while letting the users fully control their
    choices whilst defining the minimum baseline for the Gaia-X
    ecosystem);

-   Protocol.

FOSS : Gaia-X Federation Services developed OSS components:  

-   [Registry](https://gitlab.com/gaia-x/lab/compliance/gx-registry): Identity, Trust Anchors, Schemata;  

-   [Compliance](https://gitlab.com/gaia-x/lab/compliance): Policy engine;

-   OIDC4VC-Profile

-   [ODRL VC Profile](https://gitlab.com/gaia-x/lab/policy-reasoning/odrl-vc-profile);

-   [Credential Event Service](https://gitlab.com/gaia-x/lab/credentials-events-service):
    Catalogue Synchronisation, in productive use by Gaia-X members.  

#### International Data Spaces Association 

**The International Data Spaces
Association:** \[[IDSA](https://internationaldataspaces.org/)\] is a
non-profit association whose
[members](https://internationaldataspaces.org/we/members/) are drawn
from across virtually every major industry. It provides a [Reference
Architecture for Data
Spaces](https://docs.internationaldataspaces.org/knowledge-base/ids-ram-4.0)
and specifically on the definition of the [Data Spaces
Protocol](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol),
the [IDSA
Rulebook](https://docs.internationaldataspaces.org/knowledge-base/ids-rulebook)
as Business, Legal and Operational view on Dataspaces, it works on
translation of the IDSA Communication protocol with various
international standards ISO, ISO/IEC, CEN/CENELEC and IEEE. IDSA handed
over the IDSA Dataspace Protocol as initial commit to [Eclipse Dataspace
Protocol](https://projects.eclipse.org/projects/technology.dataspace-protocol-base)
to drive the specification process.

The ISDA Connector report lists 14 ([March
24](https://internationaldataspaces.org/data-connector-report/)) OSS
implementations (total: 28)  

FOSS: IDSA maintains the
“[Basecamp](https://github.com/International-Data-Spaces-Association/IDS-BaseCamp)”
OSS repository with member contributions from productive services
including but not limited to:  

-   [Dynamic Attribute Provisioning
    Services](https://github.com/International-Data-Spaces-Association/omejdn-daps);

<!-- -->

-   [Clearinghouse](https://github.com/International-Data-Spaces-Association/ids-clearing-house-service):
    A connector that bases all its functions on a logging service that
    records information relevant for clearing, billing, and usage
    control;

<!-- -->

-   Connector: technical component run by a participant that provides
    connectivity with similar components run by other participants;  

<!-- -->

-   [Metadata](https://github.com/International-Data-Spaces-Association/metadata-broker-open-core)
    Broker: A connector which contains an endpoint for the registration,
    publication, maintenance and query of Self-Descriptions;  

-   [Vocabulary
    Provider](https://github.com/International-Data-Spaces-Association/IDS-VocabularyProvider):
    IDS vocabulary provider is one of the main components of IDS for the
    documentation and administration of vocabularies. 

#### iShare 

The  [iSHARE](https://ishare.eu/home/about/) Foundation is an
international non-profit foundation responsible for the development and
maintenance of the  [iSHARE
Trust](https://ishare.eu/home/about/trust-framework/) Framework, its
technical specifications, the Change Management process, and its global
adoption and implementation. **iShare** can provide a registry for data
space participants and provides a framework to manage legal contractual
agreements. It is complementary and compatible to Gaia-X and IDSA  

FOSS: [iShare
Satellites](https://github.com/iSHAREScheme/iSHARESatellite) (Identity,
Participant registry), in productive use.  

#### X-Road 

**[X-](https://x-road.global/)Road is** a centrally managed distributed
Data[ Exchange](https://en.wikipedia.org/w/index.php?title=Data_Exchange_Layer&action=edit&redlink=1)
Layer (DXL) between information systems. It is originally built by the
government of Estonia. Over the course of a few years, the system has
enabled Estonia to create, maintain databases and securely store
virtually all state registers, databases and files serving legislation
and government, administration and jurisprudence purely electronically
and, to the extent required by law and accurately to this extent, also
exchange data. X-Road is maintaining an own solution but now evaluating
moving to Gaia-X Trust Framework and IDSA Data Space Protocol as its
foundational services.   

#### MyData Global 

**[MyData Global](https://mydata.org/)** focuses on an architecture for
personal data. This is currently conceptually aligned with IDSA, iShare,
Gaia-X. Several funded projects have been building Open Source Software
to implement MyData principles for control over personal data, namely
Prometheus-X, EONA-X.   

#### BDVA 

**[BDVA](https://bdva.eu/)** provides technical and non-technical
roadmaps, strategic agendas, and high-level architectures for Big Data
Value with specific focus on data usage, analytics, and AI. It defines
mechanisms to create value out of data and defines Methodologies and
Models as well as ethical guidelines for its use. BDVA members create
OSS components which may be transferred to BDVA (e.g. a Federated
catalog for Data Hubs (data and data services) developed by the
EUHubs4Data project). BDVA does not create technical specifications.   

#### FIWARE 

**FIWARE** has been working with Gaia-X, IDSA and BDVA at a “DSBA
Architecture Convergence”. Additionally, it is providing an
implementation based on the European Telecommunications Standards
Institute (TM forum, NGSI-LD) to extend to Linked Data and Marketplaces.
FIWARE is working in sectoral data spaces to define common data models
and API for Data Exploration.  

 FOSS: [FIWARE
Connector](https://github.com/Engineering-Research-and-Development/fiware-true-connector)
(enables the trusted data exchange in order to be an active part of an
IDS Ecosystem), Various LD-Broker ([Orion Context
Broker](https://github.com/telefonicaid/fiware-orion/), [LD-Context
Broker](https://github.com/FIWARE/context.Orion-LD), [Scorpio
Broker](https://github.com/ScorpioBroker/ScorpioBroker), [Stellio
Context Broker](https://github.com/stellio-hub/stellio-context-broker)),
[FIWARE Marketplace  ](http://marketplace.fiware.org/)

#### XFSC 

The German Government has provided funding to the Gaia-X initiatives
([Gaia-X Federation Services](https://www.gxfs.eu/de/)) to provide a set
of FOSS solutions to extend the Gaia-X Trust Framework to Domain and
Ecosystem specific extensions and to provide ecosystem (“Federation”)
Services which has been made available as the Eclipse governed
**XFSC.**  

FOSS : [Self Description
Tooling](https://gitlab.eclipse.org/eclipse/xfsc/self-description-tooling),
[Trust API](https://gitlab.eclipse.org/eclipse/xfsc/tsa),
[Notary](https://gitlab.eclipse.org/eclipse/xfsc/notarization-service),
[Federated Catalogue](https://gitlab.eclipse.org/eclipse/xfsc/cat),
[Wallets](https://gitlab.eclipse.org/eclipse/xfsc/organisational-credential-manager-w-stack),
Auditing ([DELS](https://gitlab.eclipse.org/eclipse/xfsc/del),
[DCT](https://gitlab.eclipse.org/eclipse/xfsc/dct)),
[TRAIN](https://gitlab.eclipse.org/eclipse/xfsc/train)  

#### Eclipse Data Space Components (EDC) 

**Eclipse Data Space Components (EDC)** can be used to implement IDSA
Dataspaces protocol compliant connectors. Provides components for
Authorisation (DID), Publication and Discovery (DCAT) and Policies
(ODRL); Basis for EONA-X, Catena-X and DRM connector. **Tractus-X** is
one example for a Data Space Connector based on the EDC in Catena-X.  A
slide presentation is available
[here](https://github.com/eclipse-dataspaceconnector/Collateral/raw/main/Latest%20Presentations/2022-04-26%20Eclipse%20Dataspace%20Connector%20-%20Overview%20Deck.pdf).

FOSS: [Connector](https://github.com/eclipse-edc/Connector) with
extensions for Contract,
[Monitor](https://eclipse-edc.github.io/docs/#/submodule/Connector/docs/developer/policy-monitor)
and Policy Engine, [Federated Catalogue,
 ](https://eclipse-edc.github.io/docs/#/submodule/FederatedCatalog/)

#### Tractus-X 

**[Tractus-](https://github.com/eclipse-tractusx)X is** the [OSS
repository](https://github.com/orgs/eclipse-tractusx/repositories) of
[Catena-X](https://catena-x.net/de/). It contains domain specific and
generally useful components (e.g., Semantic Hub = Vocabulary Provider)
and the implementation of the Catena-X, EDC based Data Connector.  

#### Prometheus-X 

The project **Prometheus-X** has implemented a specific connector to
realise the requirements for Personal Data Spaces, it is compliant to
Gaia-X and IDSA and used in Skills, Travel, Health data space
implementations.  

FOSS: [Personal
Consent](https://github.com/Prometheus-X-association/consent-manager)
(Module), [PX Dataspace
Connector](https://github.com/Prometheus-X-association/dataspace-connector),
[(Personal)
Data](https://github.com/Prometheus-X-association/catalog-registry)
Catalogue, [Contract-Manager](https://github.com/Prometheus-X-association/contract-manager).

#### Pontus-X 

**[Pontus-X](https://www.pontus-x.eu)** is an implementation providing a
compute2data connector and a blockchain based DAO schema used by &gt; 10
projects out of the German Gaia-X funding calls.  

FOSS: [Ocean Protocol
Provider](https://github.com/oceanprotocol/provider), [Ocean
Aquarius](https://github.com/oceanprotocol/aquarius),
[Nautilus](https://github.com/deltaDAO/nautilus) (catalogue),
[Contracts](https://github.com/deltaDAO/contracts).  

#### DAWEX 

**[DAWEX](https://www.dawex.com/)** is a proprietary commercial SaaS and
is used by several Gaia-X projects as Data Exchange Provider. The
company is currently evaluating to license some of their components as
open source.  

#### Eclipse Dataspace Working Group (EDWG) 

The [**<span class="underline">Eclipse Dataspace Working Group</span>**
(](https://dataspace.eclipse.org/)EDWG) is coordinating various Eclipse
projects (IDSA Data Space Protocol, Gaia-X Trust Protocol, EDC). This is
a crucial group to harmonise the gaps between the various open source
data initiatives.

#### European Commission

The European Commission also provides some [building
blocks](https://ec.europa.eu/digital-building-blocks/sites/display/DIGITAL/Digital+Homepage)
to be considered to be reused for Simpl.

FOSS: eDelivery, eID, eInvoicing, Once Only Technical System (OOTS),
eSignature.

### Evaluation of Data space initiatives

In this section we map initiatives to Simpl-Open conceptual architecture
including interoperability and Incompatibility considerations. 

Some of the paper providing more details about the initiative, including
useful preliminary studies:  

-   [IDSA-Position-Paper-Data-Spaces-Landscape-1.pdf;](https://strive.devops.t-systems.net/confluence/download/attachments/154141651/IDSA-Position-Paper-Data-Spaces-Landscape-1.pdf?version=1&modificationDate=1714978800806&api=v2)
     

<!-- -->

-   [240313 DSS DSBA
    Convergence.pd](https://strive.devops.t-systems.net/confluence/download/attachments/154141651/240313%20DSS%20DSBA%20Convergence.pdf?version=1&modificationDate=1714978791920&api=v2);

<!-- -->

-   Overview of IDS Dataspace connector implementations: 
    <https://internationaldataspaces.org/adopt/data-spaces-radar/> ; 

-   Data Exchange Service:
    [CEN-WS\_TDT\_CEN-WS\_TDT\_FINAL\_document\_-\_CWA\_TDT\_part1.pdf](file:///C:/confluence/download/attachments/163808587/CEN-WS_TDT_CEN-WS_TDT_FINAL_document_-_CWA_TDT_part1.pdf).

The table below introduce a summary view of:  

-   Model/Architecture/Specifications initiatives (the same initiative
    sometimes provides Specification and Products);  

<!-- -->

-   Products/Components based initiatives.  

 

<table>
<thead>
<tr class="header">
<th></th>
<th>Defines Specifications</th>
<th>Contracts</th>
<th>Access Control &amp; Trust</th>
<th>Audit</th>
<th>Application sharing</th>
<th>Application discovery</th>
<th>Infrastructure Sharing</th>
<th>Infrastructure Discovery</th>
<th>Data Sharing</th>
<th>Data Discovery</th>
<th>Data Governance</th>
<th>Data Processing</th>
<th><p>Legend</p>
<p>X:  Foundational Standards (limited OSS)</p>
<p>O: OSS available</p>
<p>o:  OSS available,<br />
refactoring planned</p></th>
</tr>
</thead>
<tbody>
<tr class="odd">
<td>Gaia-X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td></td>
<td></td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>X</td>
<td>Schema &amp; Trust Framework</td>
</tr>
<tr class="even">
<td>iShare</td>
<td></td>
<td>X</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="odd">
<td>IDSA</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>X</td>
<td>X</td>
<td>X</td>
<td></td>
<td>Data Space Protocol</td>
</tr>
<tr class="even">
<td>X-Road</td>
<td></td>
<td>o</td>
<td>o</td>
<td>o</td>
<td>o</td>
<td>o</td>
<td></td>
<td></td>
<td>o</td>
<td>o</td>
<td>o</td>
<td>o</td>
<td>&lt;Data Spaces&gt; [i]</td>
</tr>
<tr class="odd">
<td>MyData</td>
<td>X</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Personal Dataspaces</td>
</tr>
<tr class="even">
<td>FIWARE</td>
<td></td>
<td>O</td>
<td>O</td>
<td>O</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>O</td>
<td>O</td>
<td>O</td>
<td>O</td>
<td></td>
</tr>
<tr class="odd">
<td>BDVA</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>EDC</td>
<td></td>
<td>O</td>
<td>O</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>O</td>
<td>O</td>
<td>O</td>
<td>O</td>
<td>(Components)</td>
</tr>
<tr class="odd">
<td>XFSC</td>
<td></td>
<td></td>
<td>O</td>
<td></td>
<td>O</td>
<td>O</td>
<td></td>
<td></td>
<td>O</td>
<td></td>
<td>O</td>
<td></td>
<td></td>
</tr>
<tr class="even">
<td>Pontus-X</td>
<td>X</td>
<td>O</td>
<td>O</td>
<td>O</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>O</td>
<td>O</td>
<td>O</td>
<td>O</td>
<td>Compute to Data, DAO</td>
</tr>
<tr class="odd">
<td>Prometheus-X</td>
<td></td>
<td>O</td>
<td>O</td>
<td>O</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>O</td>
<td>O</td>
<td>O</td>
<td>O</td>
<td>Scope: Personal Dataspaces</td>
</tr>
<tr class="even">
<td>DAWEX</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td>Consideration to Open Source</td>
</tr>
<tr class="odd">
<td>Simpl</td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
<td></td>
</tr>
</tbody>
</table>

\[i\] Note: X-Road is assessing to move to Gaia-X Trust Framework and
IDSA Data Protocol Standard.

 

### Conceptual Model for Simpl

Based on the DSSC Blueprint the conceptual model for Simpl-Open is shown
in the diagram below. There are overarching standards (e.g W3C
standards), data models (e.g DCAT) and regulations (e.g. European Data
Act, GDPR, etc) valid for any data space using Simpl. The Data space
Governance Authority is responsible to define a legal framework,
guidelines on contracts and Policy and Rules for a specific eco system
as well as Registry Services to provide a list of trust anchors and
schemas to be used to describe the service offerings to enable
catalogues of operator services and the supported verifiable credentials
(VC). The Operators of Federation Services are working of behave of Data
space Governance Authority and do provide Validation & Verification
services, Policy Engines, Federated Catalogues and Auditing based on the
guidelines defined by the Data space Governance Authority.  The
Participants (Service Providers or Service Consumers) use Credential
Managers to proof their authorisation and do exchange service via Data
Exchange Services. In the control plane the communication protocol,
identity verification and policy and contract negotiation will be
handled. The data transfer finally will be performed via the data plane.

Optionally additional services can be provided by participants as
denoted in the box named "Services". Finally, as shown at the bottom of
the diagram, a global standard for digital distributed ecosystems ensure
interoperability between data spaces (aka eco systems).  

<img src="./media/image67.png" style="width:7.01667in;height:4.91667in" />

### Functional Overview

Functional Overview of the technical dataspace components defined by
[DSSC Toolbox](https://dssc.eu/space/bv15e/766067344/Services+for+Implementing+Technical+Building+Blocks):

<img src="./media/image74.png" />

#### Simpl-Open shall rely on following global W3C standards:

-   Decentralised Identifier: W3C:DID;

-   Distributed Credential Validations: W3C:VC;

-   Data Catalogue Vocabularies: W3C:DCAT;

-   Rights Definition Language: W3C:ODRL;

-   Semantic Standards: W3C:RDF.

#### Basic Enablers for Trust and Data Sovereignty

<img src="./media/image68.png" />

Interoperability cannot not only be ensured by technology but must be
encompassed by organisational agreements and guidelines. This
overarching standardisation can only be achieved by ongoing
harmonisation processes and alignments between the various initiatives.
The most advanced specifications are provided by GAIA-X for
decentralised digital data and infrastructure ecosystems. IDSA however
drives the standardisation process to align the specifications with
standards (e.g [Eclipse Dataspace
Protocol](https://projects.eclipse.org/proposals/eclipse-dataspace-protocol)
relying on the [IDSA Dataspace
Protocol](https://github.com/International-Data-Spaces-Association/ids-specification)).
In addition, there are biweekly alignment meetings between DSSC and IDSA
to harmonise the IDSA rule book with DSSC blue prints (see DSSC
Toolbox).  The enabler for interoperability is using the [Dataspace
protocol](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol)
as [contract negotiation
protocol](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol)
for the data exchange service based on the trust protocol defined by
Gaia-x. Hence any IDS connector implementing the dataspace protocol can
be used for data exchange services. Gaia-X proposes the usage of Data
Exchange Service based on Data Transactions. The proposed data
transaction model scope is compliant to the IDSA Dataspace Protocol.

<img src="./media/image69.png" style="width:7.03333in;height:3.575in" />

When needed, Mydata provides guard rails for processing personal data in
data spaces.

##### IDSA Dataspace Protocol:

The Information model of the dataspace model is described
[here](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/model). 

<img src="./media/image75.png" />

The figure sketches two implementations of a participant agent: 

-   A [Catalog
    Service](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#catalog-service)
    is a [Participant
    Agent](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant-agent)
    that makes a [DCAT
    Catalog](https://www.w3.org/TR/vocab-dcat-3/#Class:Catalog)
    available to other
    [Participants](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant)
    offering Data services and assets published by providers;

-   A
    [Connector](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#connector--data-service-)
    is a [Participant
    Agent](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#participant-agent)
    (consumer) that performs [Contract
    Negotiation](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation)
    and [Transfer
    Process](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#transfer-process)
    operations with another
    [Connector](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#connector--data-service-)
    aka participant agent of a Provider. An outcome of a [Contract
    Negotiation](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#contract-negotiation)
    may be the production of an
    [Agreement](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#agreement),
    which is an [ODRL
    Agreement](https://www.w3.org/TR/odrl-model/#policy-agreement)
    defining the [Usage
    Policy](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#policy)
    agreed to for a
    [Dataset](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#dataset).

For further informations refer to the specification section
[model](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/model). 

The state machine for a Contract Negotiation is visualised in the figure
below:

<img src="./media/image76.webp" />

Transitions marked with C indicate a message sent by the
[Consumer](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#consumer),
transitions marked with P indicate a
[Provider](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/overview/terminology#provider)
message. Terminal states are final; the state machine may not transition
to another state. A new CN may be initiated if, for instance, the CN
entered the TERMINATED state due to a network issue. The associated
message types to switch into the mentioned states are denoted in the
bottom part of each status box. For further information refer to the
specification section [contract negotiation
protocol](https://docs.internationaldataspaces.org/ids-knowledgebase/v/dataspace-protocol/contract-negotiation/contract.negotiation.protocol).

Any implementation of Eclipse Dataspace Protocol must implement the
state machine shown above where respective contract messaged induces
switching of states. 

##### [Eclipse Dataspace Components](https://eclipse-edc.github.io/docs/#/README) (EDC):

[EDC
connector](https://eclipse-edc.github.io/docs/#/submodule/Connector/)
has implemented the above-mentioned dataspace protocol as well as the
depicted
[data](https://app.swaggerhub.com/apis/eclipse-edc-bot/public-api/0.7.0)
and
[control](https://app.swaggerhub.com/apis/eclipse-edc-bot/control-api/0.7.0)
planes and an additional [Management
API](https://app.swaggerhub.com/apis/eclipse-edc-bot/management-api/0.7.0).
This management API is described in detail
[here](https://github.com/eclipse-tractusx/tractusx-edc/blob/main/docs/usage/management-api-walkthrough/README.md).
Below the conceptional data model of the data plane is shown.

<img src="./media/image77.png" />

Further API:

-   [Dataspace
    Protocol](https://eclipse-edc.github.io/Connector/openapi/dsp-api/)

-   [Observability](https://eclipse-edc.github.io/Connector/openapi/observability-api/)

-   [Identity
    Hub](https://eclipse-edc.github.io/docs/#/submodule/IdentityHub/)

Architecture Patterns
---------------------

### Microservices Integration Patterns

The following diagram describes at a high level how the different
services of Simpl-Open integrate with each other within an agent but
also between agents.

This architecture presents a combination of both API-driven and
message-driven patterns.

To fulfill the specific requirements of Simpl-Open to have 2 tiers IAA,
2 distinct API Gateways co-exist to handle cross-cutting concerns:

1.  The Tier I API Gateway is used to integrate and secure
    communications with the Tier I security provider from the
    participant and also with the User Interfaces (microfrontends) which
    are part of the agent itself;

2.  The Tier II API Gateway is used to integrate and secure
    communications with agents from other participants (or Governance
    Authority).

Both API Gateways will expose only synchronous HTTP endpoints to be
called by their respective clients. When a request is received, the API
Gateway will apply a set of filters which implement the so-called
"cross-cutting concerns" (e.g. authorisation, service mesh, circuit
breaker - to be further detailed later on). The last filter in the chain
is a Proxy filter which redirects the request to the appropriate backend
service which can handle it.

Backend services of 3 types exist:

1.  Security related services which integrate synchronously over HTTP in
    a RESTful architecture;

2.  Read-only services, which are aimed at providing a fast response to
    a frontend (which is blocked waiting for a response), that also
    integrate synchronously over HTTP in a RESTful architecture;

3.  Data processing services, which modify the state of the system
    (typically Create/Update/Delete), that integrate asynchronously over
    a message broker and are divided in 2 parts:

    1.  The Service Orchestrator receives the synchronous request from
        the API Gateway, publish a message in the message broker (using
        the outbox pattern, see below section) and acknowledge receipt
        of the request back to the API Gateway;

    2.  The Service Processor consumes asynchronously messages from the
        message broker, process them (potentially calling other services
        using the same asynchronous pattern) and publishes a response
        back to the message broker for consumption by the Orchestrator
        which provides it back to the client application (using polling
        or callback mechanism).

As it is assumed that data will not be directly consumed from the data
provider node, a data & app copy/buffer (unclear at this stage how this
should be) is represented on the diagram. This copy/buffer could also be
located in an infrastructure provider node.

<img src="./media/image70.png" style="width:6.20833in;height:8.66667in" />

The following diagram describes at a High Level how the different
components presented on the above diagram interact with each other to
render a generic functionality.

For the sake of keeping this diagram simple, the outbox pattern is
voluntarily not represented in this diagram and is subject to a
dedicated diagram further down the page.

<img src="./media/image71.png" style="width:7.025in;height:4.15in" />

### Outbox Pattern

In monolith and many older applications, we commonly used transactions
that spanned over multiple systems. Since everything was considered to
be local and within our control, applying ACID (Atomicity, Consistency,
Isolation, Durability) principles was possible.

In microservices and distributed systems in general, this becomes
increasingly challenging. Approaches such as implementing a multi-phase
commit protocol are difficult and often require heavy weight
infrastructure to pull off.

Let's take the case of a Backend Service A (e.g. the SD Publication
Service for a provider) which needs to persist data locally within an
agent (e.g. in the wallet) and at the same time must propagate that data
to another Backend Service B (e.g. the Catalogue of the GA) to keep them
in sync. 

Our goal is to ensure that messages are going to be eventually published
to the message broker, and ultimately available for Service B, while
still persisting the data to the database of Service A.

To make this possible, we will need to save the data **and*** *the
message that we wish to publish to the database in** **a single
transaction. This is called the **Outbox Pattern**. The outbox pattern
allows us to avoid the distributed transaction but still atomically save
to the database and publish a message.

The first part of the outbox pattern makes use of a transaction to save
both the data and message in an atomic operation.

The second half of this pattern requires another process or worker that
will be responsible for retrieving the pending messages from the
database. Once successfully retrieved, it can then proceed to publish
the corresponding messages and update the state of the entries
accordingly.

The sequence diagram for the transactional outbox pattern looks like
this:

<img src="./media/image72.png" style="width:7.04167in;height:3.24167in" />
