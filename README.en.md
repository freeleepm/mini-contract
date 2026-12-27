  Mini Contract.Pro (Free Open Source Electronic Contract)
  ===============


Current Latest Version: v4.1.0 (Mobile UI v2.0 Complete Redesign)

[![输入图片说明](https://img.shields.io/static/v1?label=licents&message=Apache%20License%202.0&color=green)](https://gitee.com/leepm/mini-contract/blob/master/LICENSE)[![输入图片说明](https://img.shields.io/static/v1?label=Author&message=shawn&color=blue)](https://gitee.com/leepm/mini-contract)[![输入图片说明](https://img.shields.io/static/v1?label=version&message=4.1.0&color=green)](https://gitee.com/leepm/mini-contract)[![star](https://gitee.com/leepm/mini-contract/badge/star.svg?theme=dark)](https://gitee.com/leepm/mini-contract)[![fork](https://gitee.com/leepm/mini-contract/badge/fork.svg?theme=dark)](https://gitee.com/leepm/mini-contract)[![GitHub stars](https://img.shields.io/github/stars/freeleepm/mini-contract.svg?style=social&label=Stars)](https://github.freeleepm/mini-contract)[![GitHub forks](https://img.shields.io/github/forks/freeleepm/mini-contract.svg?style=social&label=Fork)](https://github.freeleepm/mini-contract)







<h3 align="center">Mini Contract.Pro</h3>



🔥🔥🔥  As a free open-source product with independent intellectual property rights, Mini Contract Pro has always adhered to the principle of "making digital contract development simpler". Mini Contract.Pro is also an open-source electronic signature solution designed specifically for developers, innovatively adopting a "Dual-Mode Engine" + "Dual Signing Modes" architecture. Through modular design, it meets the full-scenario requirements from judicial-level signing to lightweight collaboration. The first open-source electronic signature platform to support both evidence chain and non-evidence chain dual modes, while also pioneering "Quick Sign" and "Secure Sign" dual signing modes that allow signers to complete contracts without registration. We have helped 100+ enterprise customers achieve digital transformation of contract signing processes.



####  Dual-Mode Engine (Flexibly Address Business Scenarios)

**Trusted Evidence Chain Mode**

Based on distributed trusted evidence storage system adhering to electronic signature laws, it generates an evidence storage report including timestamps and national standard hashes for each contract, ensuring non-repudiation of signatures. This mode has been certified by national information security centers and is particularly suitable for high-value scenarios such as core commercial business, human resources contracts, and intellectual property agreements, with evidence query response speeds reaching millisecond level.



**Lightweight Non-Evidence Chain Mode**

Built on fully self-developed distributed storage architecture and digital signature technology, integrating self-signed CA certificate system for end-to-end encryption and tamper-proof protection. Through intelligent routing algorithms and layered caching strategies, interface call costs are reduced by 60% while response speed increased by 3x. The system features comprehensive audit logs and operation traceability mechanisms, automatically recording key nodes throughout the contract lifecycle including creation, modification, and signing, ensuring every operation is traceable and auditable. Developers can implement full lifecycle contract management without connecting to third-party evidence storage institutions. It is particularly suitable for high-frequency scenarios such as internal approvals, supplier reconciliations, and quick signing, with a capacity to handle tens of millions of signing requests per day. An ideal choice for enterprises seeking high cost-effectiveness.



####  Dual Signing Modes (Pioneering Flexible Signing Experience)

On top of the "Dual-Mode Engine", Mini Contract.Pro also pioneers **Dual Signing Modes**, offering two flexible options from the signer's identity authentication perspective:

**Quick Sign**

No registration or login required. Signers access the signing page directly via a signing link. The system generates a temporary secure token for each signing session — signers only need to verify their phone number to complete the signature, with the entire process taking as little as 30 seconds. Ideal for external partners, clients, and suppliers who are not platform users — no app download or account registration needed. Just click the link and sign, significantly lowering the signing barrier and boosting conversion rates.

> ⚠️ Quick Sign only supports **individual (personal) signing** and does not support signing with an enterprise seal. For enterprise seal scenarios, please use "Secure Sign" mode.

**Secure Sign**

Signers must first log in to the platform and complete identity verification through multi-factor liveness detection before signing. The signing process is deeply integrated with the user account system, with all operations linked to the authenticated real identity, ensuring the signing has full legal validity. Supports both personal signing and enterprise seals. Suitable for high-value scenarios such as core commercial contracts, employment agreements, and equity agreements that have strict requirements for identity authenticity and legal enforceability.

> Both signing modes can be mixed within the same contract — for example, the initiator uses "Secure Sign" (enterprise seal) while external signers use "Quick Sign" (personal signature), balancing security and convenience.

**Mode Comparison:**

| Feature | Quick Sign | Secure Sign |
|---------|:---:|:---:|
| Registration & Login | ✘ | ✔ |
| KYC Verification | ✘ | ✔ |
| Personal Signing | ✔ | ✔ |
| Enterprise Seal | ✘ | ✔ |
| Target Signers | External partners, clients, suppliers | Internal staff, legal representatives |
| Signing Time | As fast as 30s | First-time KYC required |

#### `sign_security_level` Design Analysis

**Original Design Intent**
The system implements a **two-layer security level control**:
- **Global Config**: `infra_config` table, key `seal.sign.default-security-level` (configurable via Admin Panel).
- **Task Level**: `seal_sign_task.sign_security_level` field (snapshotted during task creation).

**Design Concept (Snapshot Strategy)**:
Captures a snapshot of the global configuration at the time of task creation. Subsequent processes (link generation/verification) rely on the task's own security level, remaining independent of future global configuration changes.

**Current Challenge**:
If the system is initially set to "Quick Sign" and many tasks are created, and later the administrator changes the global setting to "Secure Sign" to enhance security, the "Snapshot Strategy" would allow old tasks to maintain the lower security level. This contradicts the administrator's expectation of "immediate privilege tightening."

**Improved Strategy: Global Baseline Principle**
This project adopts: `Final Security Level = max(Global Config, Task Level)`
- **Global Config as Baseline**: If the global setting is changed to "Secure Sign," all historical tasks and links immediately require login.
- **Task-Level Hardening**: If the global setting is "Quick Sign," but a specific important task is set to "Secure Sign," that task will still enforce mandatory login.

#### Developer-Friendly

**Plug-and-Play Toolkit**

* Electronic signature/seal cloud hosting service

* Multi-party contract collaborative editing (supports 50+ signing parties operating in parallel)

* Intelligent riding seal generation engine (pixel-level positioning accuracy)

* Full-channel signing pages (Web/H5/Mini Program/APP multi-platform adaptive)



**Deep Open Capabilities**

* Provides SDKs in multiple languages including Java/Python/Go

* Opens rich API interfaces



### Why Choose Mini Contract Pro?

**All-in-One Integration Solution**
We integrate mainstream electronic contract service providers in the market (including but not limited to Fadada, e-SignBao, Junziqian, etc.), providing standardized API integration solutions. Developers don't need to integrate with different vendors individually; they can quickly access multiple services through a unified interface, saving more than 90% of integration time. The pre-configured vendor qualification certification system can help you quickly pass compliance audits.



**Cost Optimization Advantage**
Through the scale effect of centralized procurement, we provide developers with more favorable interface prices than official channels (average discount of 15%-30%). Supports vendor combination selection on demand, avoiding single vendor lock-in risks, truly achieving controllable costs.



**Enterprise-Level Technical Architecture**
Built on Vue3 + TypeScript + Pinia, adopting:

- Modular design: Supports on-demand loading of service provider functions
- Responsive layout: Perfectly adapts to PC/mobile dual platforms
- Configuration-based development: 90% of common requirements can be implemented through configuration
- Complete type support: Comprehensive TS type definitions and interface documentation



**Rapid Implementation Capability (Providing Out-of-the-Box Solution)**

- Standardized UI component library: Contains 30+ business-validated contract template components (MIT license for commercial use)
- Full-link monitoring: Full-process tracking and evidence storage from contract creation to archiving



### Commercial Licensing

1. The commercial version is identical to the open-source version in code, with no distinction;
2. Commercial licensing is perpetual, supporting permanent upgrades;
3. Commercial use requires authorization, and you can contact the technical team below for the authorization method.



### Open Source Notice

> ⚠️ **Compliance Disclaimer**: This project is intended strictly for personal learning and technical exchange. It is not guaranteed to be suitable for any specific production environment.

1. Only allowed for personal learning and research use;
2. Prohibited from selling this open-source code and resources in any form or name;
3. Strictly prohibited from using this project for any commercial applications or illicit business models that violate national laws and regulations.



### Core Business Scenarios

Mini Contract.Pro has served **100+ enterprise clients**, covering multiple industries and scenarios. Here are typical application scenarios:

#### 🏢 Human Resources & Recruitment

**Business Pain Points**
- High volume of employment contracts, labor agreements, and NDAs
- High cost and long cycle for printing and mailing paper contracts
- Inconvenient for remote employees to sign, affecting onboarding efficiency
- Difficult contract archiving and retrieval

**Solutions**
- ✅ **Batch Initiation**: Support batch upload of employee information, one-click signing initiation
- ✅ **Template Management**: Pre-built templates for labor contracts, NDAs, etc.
- ✅ **Mobile Signing**: Employees can complete signing on mobile, no need to be present
- ✅ **Auto Archiving**: Automatically archive after signing, support search by department and date
- ✅ **Expiry Reminder**: Automatic reminder to HR before contract expiration

**Case Study**: A tech company signs 500+ onboarding contracts monthly, efficiency increased by 80%

---

#### 💰 Commercial Trade

**Business Pain Points**
- Commercial agreements and guarantee contracts involve critical terms with high risk
- Require strict legal validity and evidence chain
- Customers distributed widely, high offline signing cost
- Long contract review process affects business flow speed

**Solutions**
- ✅ **Trusted Evidence**: Trusted evidence storage based on distributed system, ensuring legal validity
- ✅ **Multi-layer Verification**: Liveness detection + SMS verification + intent signing, triple protection
- ✅ **Approval Workflow**: Support multi-level approval, ensure compliance
- ✅ **Risk Audit**: Tianyan audit function auto-identifies risky clauses
- ✅ **Digital Seal**: Corporate seal digitization, remote signing

**Case Study**: A microfinance company processes 200+ loan agreements daily, disbursement speed increased by 60%

---

#### 📊 Sales & E-commerce

**Business Pain Points**
- Frequent sales contracts and agency agreement signing
- Customers scattered nationwide, high offline signing cost
- Long signing cycle affects payment collection
- Multiple contract versions, chaotic management

**Solutions**
- ✅ **Quick Initiation**: Sales staff complete contract initiation in 3 minutes on mobile
- ✅ **Real-time Tracking**: Signing progress pushed in real-time, timely reminders
- ✅ **AI Drafting**: AI quickly generates personalized contracts based on customer needs
- ✅ **Digital Seal**: Customers can sign by scanning QR code on mobile
- ✅ **Data Analytics**: Contract signing data visualization for management decisions

**Case Study**: A SaaS company signs 1000+ sales contracts monthly, signing cycle reduced by 70%

---

#### 🏠 Real Estate Leasing & Property

**Business Pain Points**
- Large number of lease contracts, complex management
- Frequent tenant changes, tedious contract signing
- Difficult to remind contract expiration timely
- Deposit clauses easily cause disputes

**Solutions**
- ✅ **Standardized Templates**: Standard templates for lease contracts, property service agreements
- ✅ **Expiry Alert**: Automatic reminder to landlord and tenant before lease expiration
- ✅ **Online Renewal**: One-click renewal after expiration, no need to re-enter information
- ✅ **Photo Contract**: Support uploading photos of handwritten contracts for quick digitization
- ✅ **Deposit Management**: Clearly mark deposit clauses to avoid disputes

**Case Study**: A chain apartment manages 5000+ properties, contract management efficiency increased by 90%

---

#### 🎓 Education & Training

**Business Pain Points**
- Large volume of training agreements and student contracts
- Students widely distributed, centralized signing unrealistic
- Refund agreements easily cause disputes
- Contract storage takes up large space

**Solutions**
- ✅ **Online Registration**: Auto-initiate contract signing after student enrollment
- ✅ **Parent Signature**: Support parent signing for minors
- ✅ **Installment Agreement**: Support training fee installment payment agreements
- ✅ **Refund Terms**: Clearly mark refund rules to reduce disputes
- ✅ **Certificate Management**: Electronic training certificates, view and download anytime

**Case Study**: An online education platform signs 50,000+ training agreements annually

---

#### 🏥 Healthcare

**Business Pain Points**
- Urgent signing of informed consent forms and treatment agreements
- Patient or family may not be present on-site
- Difficult to gather evidence in medical disputes
- High privacy protection requirements

**Solutions**
- ✅ **Emergency Signing**: Support remote video + electronic signature
- ✅ **Family Authorization**: Family members can remotely authorize signing
- ✅ **Distributed Evidence**: Ensure complete evidence chain for dispute handling
- ✅ **Privacy Protection**: Encrypted data storage, compliant with healthcare industry standards
- ✅ **Batch Management**: Batch processing of physical examination and hospitalization agreements

**Case Study**: A private hospital signs 300+ medical agreements monthly

---

#### 🚚 Logistics & Supply Chain

**Business Pain Points**
- Frequent signing of transportation contracts and freight agreements
- Drivers and cargo owners scattered across regions
- Complex contract terms, easy to cause disputes
- Difficult to gather evidence for cargo damage compensation

**Solutions**
- ✅ **Quick Contract**: Cargo owners and carriers quickly sign on mobile
- ✅ **Term Protection**: Clearly mark cargo damage compensation terms
- ✅ **Order Linking**: Transportation contracts automatically linked to order system
- ✅ **GPS Positioning**: Record location information during signing
- ✅ **Electronic Receipt**: Electronic cargo receipt

**Case Study**: A logistics company signs 500+ transportation contracts daily

---

#### 🏭 Manufacturing & OEM

**Business Pain Points**
- Large amounts in procurement and OEM contracts
- Require multiple signatories (purchasing, finance, legal, management)
- Frequent contract changes, difficult version management
- Suppliers distributed nationwide, high offline signing cost

**Solutions**
- ✅ **Multi-party Signing**: Support 50+ parties signing in parallel or sequence
- ✅ **Approval Workflow**: Flexibly configure approval flow, ensure compliance
- ✅ **Version Comparison**: Auto-record contract changes, support version comparison
- ✅ **Supplier Management**: Supplier information automatically linked to contracts
- ✅ **Riding Seal**: Multi-page contracts support riding seals, anti-tampering

**Case Study**: A manufacturing enterprise signs 2,000+ procurement contracts annually, approval efficiency increased by 85%

---

#### 💼 Enterprise Services & Outsourcing

**Business Pain Points**
- Frequent project outsourcing contracts and service agreements
- Clients nationwide, in-person signing unrealistic
- Project changes require supplementary agreements
- Difficult to track contract execution progress

**Solutions**
- ✅ **Online Negotiation**: Contract content can be negotiated and modified online
- ✅ **Supplementary Agreement**: Support quick generation of supplementary agreements
- ✅ **Milestone Binding**: Contracts linked to project milestones
- ✅ **Payment Terms**: Clearly mark payment nodes
- ✅ **Delivery Confirmation**: Electronic project delivery confirmation

**Case Study**: An IT outsourcing company signs 300+ service contracts monthly

---

#### 🎨 Creative & Copyright

**Business Pain Points**
- Urgent signing of copyright licensing and design contracts
- Creators and clients may be in different cities
- Complex copyright terms, easy to cause disputes
- Need strict evidence chain to protect originality

**Solutions**
- ✅ **Quick Contract**: Inspiration is fleeting, sign immediately to protect rights
- ✅ **Copyright Evidence**: Distributed evidence storage ensures copyright ownership
- ✅ **Authorization Scope**: Clearly define usage scope and duration
- ✅ **Revenue Sharing**: Clearly specify revenue distribution ratio
- ✅ **Breach Accountability**: Complete evidence chain facilitates rights protection

**Case Study**: A design company signs 1,000+ design contracts and copyright agreements annually

---

### Industry Coverage

```mermaid
graph TD
    A["Mini Contract.Pro<br/>100+ Enterprise Clients"] --> B["👥 HR & Recruitment"]
    A --> C["💰 Commercial Trade"]
    A --> D["📊 Sales & E-commerce"]
    A --> E["🏠 Real Estate"]
    A --> F["🎓 Education"]
    A --> G["🏥 Healthcare"]
    A --> H["🚚 Logistics"]
    A --> I["🏭 Manufacturing"]
    A --> J["💼 Enterprise Services"]
    A --> K["🎨 Creative & Copyright"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:3px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style G fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
    style H fill:#ede7f6,stroke:#512da8,stroke-width:2px
    style I fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style J fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
    style K fill:#e0f7fa,stroke:#006064,stroke-width:2px
```

### Core Value

| Dimension | Traditional Method | Mini Contract.Pro |
|-----------|-------------------|-------------------|
| **Signing Time** | 3-7 days | 3-30 minutes ⚡ |
| **Cost** | Print+Mail+Labor | Reduce 90% 💰 |
| **Legal Validity** | Require notarization | Distributed evidence 🔒 |
| **Management Efficiency** | Manual archiving | Auto-archive + Smart search 📊 |
| **Remote Signing** | Difficult | Anytime, anywhere 📱 |
| **Contract Changes** | Re-sign | Supplementary agreement ✏️ |
| **Evidence Preservation** | Hard to trace | Complete operation log 📝 |



## System Architecture

### Architecture Overview

Mini Contract.Pro adopts a modern cross-platform architecture design based on **uni-app + Vue 3 + UTS** technology stack, implementing multi-platform operation (iOS, Android, H5, Mini Programs, APP) with a single codebase. The system uses a **front-end and back-end separation** architecture, where the front-end is responsible for user interaction and business presentation, and the back-end provides RESTful API services.

```
┌─────────────────────────────────────────────────────────┐
│             User Interaction Layer (Multi-Platform)       │
│         iOS   │   Android   │   H5   │   Mini Programs  │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│                Frontend Application Layer (uni-app)        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Page Layer  │  │ Business Layer│  │  Data Layer  │  │
│  │   (Pages)    │  │  (Services)  │  │   (Pinia)    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  │
│  │  Components  │  │   API Layer  │  │    Utils     │  │
│  │   Library    │  │     (API)    │  │   Library    │  │
│  └──────────────┘  └──────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│            Network Communication Layer (HTTP/HTTPS)       │
└─────────────────────────────────────────────────────────┘
                           ↓
┌─────────────────────────────────────────────────────────┐
│              Backend Service Layer (RESTful API)          │
│   User Service │ Contract Service │ Sign Service │ Etc. │
└─────────────────────────────────────────────────────────┘
```

### Core Technology Stack

#### Development Environment
- **Application Name**: Mini Contract.Pro
- **Framework**: uni-app + Vue 3
- **Language**: UTS (TypeScript)
- **Version**: 3.4.0
- **Supported Platforms**: iOS, Android, H5, Mini Programs, APP
- **IDE**: HBuilder

#### Frontend Technologies
- **UI Framework**: @dcloudio/uni-ui (official component library)
- **State Management**: Pinia (lightweight, type-safe)
- **Style System**: SCSS + uni.scss (global variable management)
- **Icon System**: CSS Mask + SVG (modern minimalist style)
- **Build Tool**: @dcloudio/uniapp-cli

#### Core Features
- **Type Safety**: UTS provides complete TypeScript type support
- **Responsive Design**: Adapts to different screen sizes and device types
- **Component-based Development**: Highly encapsulated, reusable component library
- **Modular Architecture**: Clear directory structure and separation of concerns

### Layered Architecture Design

#### 1. Page Component Layer (pages/)
- **Responsibility**: User interface presentation and interaction
- **Features**: Organized by functional modules, each module manages independently
- **Design Principles**: Single responsibility, high cohesion and low coupling

#### 2. Public Component Library (components/)
- **Responsibility**: Reusable UI components
- **Features**:
  - Business-agnostic generic components
  - Highly encapsulated with unified interfaces
  - Support slots and event communication
- **Core Components**:
  - `KycModal`: KYC authentication modal
  - `EnterpriseKycModal`: Enterprise KYC authentication
  - `H5LoadingContainer`: H5 loading container
  - `H5ErrorContainer`: H5 error handling container

#### 3. API Interface Layer (api/)
- **Responsibility**: Encapsulates all backend API calls
- **Features**:
  - Classified management by business modules
  - Unified request/response handling
  - Complete error handling mechanism
  - Mock data support
- **Core Modules**:
  - `auth/`: User authentication
  - `contracts/`: Contract management
  - `enterprise/`: Enterprise management
  - `seals/`: Seal management
  - `templates/`: Template management
  - `ai-draft/`: AI drafting

#### 4. Utility Function Library (utils/)
- **Responsibility**: Common utility functions
- **Core Utils**:
  - `date.uts`: Date processing
  - `network.uts`: Network request encapsulation
  - `kyc-check.uts`: KYC check logic
  - `download.uts`: File download

### Cross-Platform Adaptation Strategy

#### H5 Special Handling
Due to the specificity of the H5 environment (such as page refresh, back button behavior, etc.), the system provides specialized adaptation solutions:

```typescript
// Wrap H5 pages with H5LoadingContainer
<template>
  <H5LoadingContainer :loading="isLoading">
    <!-- Page content -->
  </H5LoadingContainer>
</template>
```

#### Platform Difference Handling
```typescript
// Execute different logic based on platform
// #ifdef H5
// H5 specific code
// #endif

// #ifdef APP-PLUS
// APP specific code
// #endif
```

### Data Flow and State Management

#### Data Flow
```
User Action → Page Component → API Call → Backend Service
                ↓
         State Update → View Update
```

#### State Management Principles
1. **Local State**: Page-level temporary state, using `reactive` or `ref`
2. **Global State**: Cross-page shared state, using Pinia Store
3. **Persistence**: Important data persisted using `uni.setStorage`

### Directory Structure Explained

```json
mini-contract-pro/
├── App.uvue                        // Application config, global styles and lifecycle
├── main.uts                        // Application entry file, initialize Vue instance
├── index.html                      // H5 development template
├── manifest.json                   // Application packaging config (app name, appid, version)
├── pages.json                      // Page routing config, navigation bar, tabs, etc.
├── package.json                    // Project dependency management
├── uni.scss                        // SCSS global variable preset, unified style
├── vue.config.js                   // Vue development configuration
├── README.md                       // Project documentation
│
├── api/                            // 【API Interface Layer】Classified interface management
│   ├── index.uts                   // API main entry, exports all interfaces
│   ├── auth.uts                    // Authentication-related interfaces
│   ├── config.uts                  // API configuration (baseURL, timeout, etc.)
│   ├── auth/
│   │   └── login.uts               // Login interface
│   ├── ai-draft/
│   │   └── index.uts               // AI drafting interfaces
│   ├── contracts/
│   │   └── index.uts               // Contract management interfaces
│   ├── drafts/
│   │   └── index.uts               // Draft management interfaces
│   ├── enterprise/
│   │   └── index.uts               // Enterprise management interfaces
│   ├── seals/
│   │   └── index.uts               // Seal management interfaces
│   ├── templates/
│   │   └── index.uts               // Template management interfaces
│   ├── mock/                       // Mock data (for development/testing)
│   │   ├── index.uts
│   │   └── templates.uts
│   └── utils/
│       └── download.uts            // Download utility functions
│
├── components/                     // 【Public Component Library】Reusable UI components
│   ├── README.md                   // Component usage documentation
│   ├── KycModal.uvue               // KYC authentication modal
│   ├── EnterpriseKycModal.uvue     // Enterprise KYC modal
│   ├── H5LoadingContainer.uvue     // H5 loading container (handles H5 specifics)
│   ├── H5ErrorContainer.uvue       // H5 error container
│   ├── KYC_GUARD_USAGE.md          // KYC guard usage guide
│   ├── ENTERPRISE_KYC_MODAL_USAGE.md
│   └── H5_SERVICE_CHECK_GUIDE.md
│
├── pages/                          // 【Page Files】Organized by functional modules
│   ├── login/                      // Login module
│   │   └── index.uvue
│   ├── register/                   // Register module
│   │   └── index.uvue
│   ├── index/                      // Home page
│   │   └── index.uvue
│   │
│   ├── contract-manage/            // 【Contract Management Module】
│   │   ├── index.uvue              // Contract list
│   │   └── draft.uvue              // Draft box
│   │
│   ├── contract-create/            // 【Contract Creation Module】
│   │   ├── setup.uvue              // Creation setup (configure signers, process, etc.)
│   │   ├── file.uvue               // File upload creation
│   │   ├── image.uvue              // Image upload creation
│   │   └── h5-create.uvue          // H5 specific creation page
│   │
│   ├── contract-detail/            // 【Contract Details】
│   │   └── index.uvue
│   │
│   ├── contract-form/              // 【Contract Form Filling】
│   │   └── h5-fill.uvue            // H5 form filling page
│   │
│   ├── contract-sign/              // 【Contract Signing Module】
│   │   ├── index.uvue              // Native signing page
│   │   └── h5-sign.uvue            // H5 specific signing page
│   │
│   ├── contract-view/              // 【Contract Viewing】
│   │   └── h5-view.uvue            // H5 viewing page
│   │
│   ├── contract-review/            // 【Contract Review】
│   │   └── index.uvue
│   │
│   ├── contract-audit/             // 【Contract Audit (Tianyan Audit)】
│   │   ├── intro.uvue              // Audit introduction
│   │   ├── progress.uvue           // Audit progress
│   │   ├── report.uvue             // Audit report
│   │   ├── risk-detail.uvue        // Risk details
│   │   └── history.uvue            // Audit history
│   │
│   ├── ai-draft/                   // 【AI Drafting Module】
│   │   ├── index.uvue              // AI drafting home
│   │   ├── chat.uvue               // AI conversation page
│   │   ├── editor.uvue             // Editor page
│   │   ├── detail.uvue             // Details page
│   │   ├── preview.uvue            // Preview page
│   │   └── history.uvue            // History
│   │
│   ├── template-market/            // 【Template Market】
│   │   └── index.uvue
│   ├── template-detail/            // 【Template Details】
│   │   └── index.uvue
│   ├── template-preview/           // 【Template Preview】
│   │   └── index.uvue
│   │
│   ├── enterprise/                 // 【Enterprise Management Module】
│   │   ├── list.uvue               // Enterprise list
│   │   ├── add.uvue                // Add enterprise
│   │   ├── detail.uvue             // Enterprise details
│   │   ├── members.uvue            // Member management
│   │   ├── member-invite.uvue      // Invite members
│   │   ├── member-edit.uvue        // Edit member
│   │   ├── seals.uvue              // Enterprise seal management
│   │   ├── seal-create.uvue        // Create enterprise seal
│   │   └── seal-authorize.uvue     // Seal authorization
│   │
│   ├── profile/                    // 【Personal Center Module】
│   │   ├── index.uvue              // Personal center home
│   │   ├── personal-info.uvue      // Personal information
│   │   ├── seals.uvue              // Personal seal management
│   │   ├── seal-create.uvue        // Create personal seal
│   │   ├── settings.uvue           // Settings
│   │   ├── notifications.uvue      // Notifications
│   │   ├── packages.uvue           // Package management
│   │   ├── help.uvue               // Help center
│   │   └── about.uvue              // About application
│   │
│   ├── kyc/                        // 【KYC Authentication Module】
│   │   ├── personal/               // Personal authentication
│   │   │   └── index.uvue
│   │   └── enterprise/             // Enterprise authentication
│   │       └── index.uvue
│   │
│   ├── agreement/                  // 【Agreement Pages】
│   │   ├── user.uvue               // User agreement
│   │   └── privacy.uvue            // Privacy policy
│   │
│   └── pdf-preview/                // 【PDF Preview】
│       └── index.uvue
│
├── config/                         // 【App Configuration】Centralized global configs
│   ├── app.config.uts              // Brand config (product name, version, copyright, etc.)
│   └── seal.config.uts             // Seal service config (token TTL, platform type, etc.)
│
├── utils/                          // 【Utility Function Library】Common utilities
│   ├── date.uts                    // Date processing utilities
│   ├── share.uts                   // Share utilities (mini program share config)
│   ├── network.uts                 // Network request utilities
│   └── kyc-check.uts               // KYC check utilities
│
├── static/                         // 【Static Resources】Images, fonts, etc.
│   ├── icons/                      // Icon resources
│   ├── images/                     // Image resources
│   └── fonts/                      // Font resources
│
├── scripts/                        // 【Build Scripts】
│   ├── download-fontawesome.sh     // FontAwesome font download script
│   └── sync-app-name.js            // Sync product name to JSON configs
│
└── uni_modules/                    // 【uni-app Plugin Modules】
    └── [Third-party plugins]
```

### Design Philosophy

#### 1. Modular Design
- **Independent Business Modules**: Each business module (e.g., contract management, enterprise management) is an independent folder
- **Single Responsibility**: Each file is responsible for only one function
- **Easy Maintenance**: Low coupling between modules, modifying one module does not affect others

#### 2. Component-based Development
- **Component Reuse**: Extract common components to the `components/` directory
- **On-demand Loading**: Components are loaded on demand to reduce package size
- **Unified Interface**: Components communicate through props and events

#### 3. API Layering
- **Interface Encapsulation**: All API calls go through the `api/` layer
- **Unified Handling**: Unified error handling, loading state, retry mechanism
- **Type Safety**: Complete TypeScript type definitions

#### 4. Cross-platform Adaptation
- **Platform Detection**: Execute different logic based on running platform
- **Special Handling**: H5 environment special handling (loading, error containers)
- **Style Adaptation**: Use rpx units for screen adaptation

---

## Business Flow Overview

### User Authentication Flow

```mermaid
graph LR
    A["📱 Login"] --> B["📝 Register"]
    B --> C["✅ Personal KYC"]
    C --> D["🏢 Enterprise KYC<br/>(Optional)"]
    D --> E["🏠 Home"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
```

**Key Steps:**
1. User logs in or registers via phone, WeChat, etc.
2. Complete personal real-name authentication (KYC)
3. Optional: Create or join enterprise, complete enterprise authentication
4. Enter system and start using

### Data Flow

#### Request Flow

```mermaid
graph TD
    A["👤 User Action"] --> B["🎨 Page Component"]
    B --> C["💾 State Management"]
    C --> D["🔌 API Service"]
    D --> E["🌐 HTTP Request"]
    E --> F["☁️ Backend Service"]
    F --> G["🗄️ Database"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style G fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
```

#### Response Flow

```mermaid
graph TD
    A["☁️ Backend"] --> B["🌐 HTTP Response"]
    B --> C["🔌 API Handler"]
    C --> D["💾 Data Transform"]
    D --> E["🎨 Component Update"]
    E --> F["🖥️ UI Render"]
    F --> G["👁️ User Sees Result"]
    
    style A fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style B fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style C fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style E fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style F fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style G fill:#fff9c4,stroke:#f57f17,stroke-width:2px
```

### Typical Business Scenario: Complete Contract Creation Flow

```mermaid
graph LR
    A["👤 User Clicks<br/>Create Contract"] --> B["📄 Select Method<br/>Template/AI/File"]
    B --> C["✏️ Edit Content"]
    C --> D["⚙️ Configure Signers"]
    D --> E["🔌 API Call<br/>contracts.create()"]
    E --> F["🌐 HTTP POST<br/>/sign-task/create"]
    F --> G["☁️ Backend Process<br/>& Save to DB"]
    G --> H["✅ Return Contract ID"]
    H --> I["💾 Update State"]
    I --> J["✨ Show Success"]
    J --> K["🔗 Navigate to Detail"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style G fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
    style H fill:#ede7f6,stroke:#512da8,stroke-width:2px
    style I fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style J fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
    style K fill:#e0f7fa,stroke:#006064,stroke-width:2px
```

**Flow Description:**
1. **User Action**: Click create contract button
2. **Select Method**: Choose template, AI draft, file upload or image upload
3. **Edit Content**: Edit contract content
4. **Configure Signing**: Add signers, set signing order
5. **API Call**: Call create contract interface
6. **Backend Processing**: Backend validates data and saves to database
7. **Return Result**: Return newly created contract ID
8. **State Update**: Frontend updates page state
9. **User Feedback**: Show success message
10. **Page Navigation**: Auto-navigate to contract details page

---

## Core Business Modules Explained

### 1. User System Module

#### Feature Overview
- **Login/Register**: Supports multiple methods including SMS verification, account/password, WeChat authorization
- **Real-name Verification**: Personal identity verification with OCR document recognition
- **Enterprise Verification**: Enterprise-level identity verification with business license recognition

#### Technical Implementation
```typescript
// KYC authentication component usage example
import KycModal from '@/components/KycModal.uvue';

// Trigger KYC authentication
const showKycModal = () => {
  kycModalRef.value.show();
};
```

#### Page Structure
```
pages/
├── login/index.uvue          // Login page
├── register/index.uvue       // Register page
└── kyc/
    ├── personal/index.uvue   // Personal authentication
    └── enterprise/index.uvue // Enterprise authentication
```

### 2. Contract Management Module

#### Feature Overview
- **Contract Creation**: Supports multiple methods (template, file, image, AI drafting)
- **Contract List**: Display by status (all, pending, completed, rejected, etc.)
- **Draft Management**: Auto-save drafts, support continue editing
- **Contract Details**: View complete contract info, signing progress, operation logs
- **Contract Review**: Approval process management

#### Business Process

##### Contract Creation Flow (Visualization)

```mermaid
graph LR
    A["🏠 Home"] --> B{Creation Method}
    B -->|Template| C["📚 Template Market"]
    B -->|AI| D["🤖 AI Draft"]
    B -->|File| E["📤 File Upload"]
    B -->|Image| F["📷 Image Upload"]
    
    C --> G["✏️ Edit Contract"]
    D --> G
    E --> G
    F --> G
    
    G --> H["⚙️ Configure Signers"]
    H --> I["👁️ Preview"]
    I --> J["✍️ Initiate Signing"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style G fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
    style H fill:#ede7f6,stroke:#512da8,stroke-width:2px
    style I fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style J fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
```

**Process Description:**
1. **Creation Stage**: Supports four creation methods (template, AI, file, image)
2. **Editing Stage**: Unified editor for content adjustment
3. **Configuration Stage**: Set signers, signing order, form fields, etc.
4. **Preview Stage**: Confirm contract content is correct
5. **Initiation Stage**: Officially initiate signing process

##### Complete Signing Flow

```
Create Contract → Configure Signers → Set Signing Order → Initiate Signing
    ↓
Signer Receives Notification → View Contract → Fill Form (optional) → Sign
    ↓
All Parties Complete → Contract Archived → Generate Certificate
```

#### Page Structure
```
pages/
├── contract-manage/
│   ├── index.uvue          // Contract list
│   └── draft.uvue          // Draft box
├── contract-create/
│   ├── setup.uvue          // Creation setup
│   ├── file.uvue           // File upload
│   ├── image.uvue          // Image upload
│   └── h5-create.uvue      // H5 creation page
├── contract-detail/
│   └── index.uvue          // Contract details
├── contract-form/
│   └── h5-fill.uvue        // Form filling
└── contract-review/
    └── index.uvue          // Contract review
```

#### API Interface
```typescript
// Contract-related API
import { contracts } from '@/api/contracts/index';

// Create contract
contracts.create(contractData);

// Get contract list
contracts.list({ status, pageNo, pageSize });

// Get contract details
contracts.detail(contractId);

// Cancel contract
contracts.cancel(contractId);
```

### 3. Contract Signing Module

#### Feature Overview
- **Multi-party Signing**: Supports sequential and parallel signing
- **Signing Methods**: Handwritten signature, seal, riding seal
- **Security Verification**: SMS, email verification, login password
- **Signing Progress**: Real-time signing status

#### Signing Process

##### Contract Signing Flow (Visualization)

```mermaid
graph LR
    A["📋 Contract List"] --> B["📄 Contract Detail"]
    B --> C["🔐 Intent Verification<br/>(Optional)"]
    C --> D["🔏 Select Seal"]
    D --> E{Signing Type}
    E -->|Personal| F["👤 Personal Seal"]
    E -->|Enterprise| G["🏢 Enterprise Seal"]
    
    F --> H["📍 Confirm Position"]
    G --> H
    
    H --> I["✅ Submit Sign"]
    I --> J["⏳ Sign Progress"]
    J --> K["✔️ Sign Complete"]
    K --> L["📥 Download"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#ffebee,stroke:#c62828,stroke-width:2px
    style D fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style E fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style F fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style G fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style H fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
    style I fill:#ede7f6,stroke:#512da8,stroke-width:2px
    style J fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style K fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
    style L fill:#e0f7fa,stroke:#006064,stroke-width:2px
```

**Key Points:**
- Supports intent verification (SMS, email, login password)
- Supports personal signatures and enterprise seals
- Can set signing position (including riding seals)
- Real-time signing progress display
- Download contract after completion

##### Simplified Flow

```
Receive Notification → Open Contract → Intent Verification (optional) → Choose Method
    ↓
Add Signature/Seal → Confirm Position → Submit → Complete
```

#### Page Structure
```
pages/
├── contract-sign/
│   ├── index.uvue          // Signing page
│   └── h5-sign.uvue        // H5 signing page
└── contract-view/
    └── h5-view.uvue        // Contract viewing
```

#### Seal Management API
```typescript
// Seal-related API
import { seals } from '@/api/seals/index';

// Get seal list
seals.getSealList({ identityType, enterpriseId });

// Personal seal operations
seals.userSeal.create(data);
seals.userSeal.update(data);
seals.userSeal.delete(id);
seals.userSeal.page(params);

// Enterprise seal operations
seals.enterpriseSeal.create(data);
seals.enterpriseSeal.update(data);
seals.enterpriseSeal.delete(id);
seals.enterpriseSeal.page(params);

// Enterprise seal authorization
seals.enterpriseSeal.grantCreate(data);
seals.enterpriseSeal.grantDelete(id);
seals.enterpriseSeal.grantList(sealId);
```

### 4. Tianyan Audit Module (AI Intelligent Audit)

#### Feature Overview
- **Risk Identification**: Auto-identify risky clauses
- **Intelligent Analysis**: AI-based contract content analysis
- **Audit Report**: Generate detailed risk analysis report
- **History**: Save audit history

#### Audit Flow (Visualization)

```mermaid
graph LR
    A["📄 Contract Detail"] --> B["🔍 Initiate Audit"]
    B --> C["📖 Audit Intro"]
    C --> D["⏳ Audit Progress"]
    D --> E["📊 Audit Report"]
    E --> F{View Details}
    F -->|Risk Items| G["⚠️ Risk Detail"]
    F -->|History| H["📜 Audit History"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style G fill:#ffebee,stroke:#c62828,stroke-width:2px
    style H fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
```

**Key Points:**
- AI-based contract audit service
- Auto-identify and mark risky clauses
- Generate detailed risk analysis report
- Support viewing historical audit records
- Can repeatedly audit the same contract

#### Page Structure
```
pages/contract-audit/
├── intro.uvue          // Audit introduction
├── progress.uvue       // Audit progress
├── report.uvue         // Audit report
├── risk-detail.uvue    // Risk details
└── history.uvue        // Audit history
```

### 5. AI Drafting Module

#### Feature Overview
- **Conversational Drafting**: Generate contracts through natural language
- **Intelligent Editing**: AI-assisted modification and optimization
- **Template Recommendation**: Recommend suitable templates
- **History**: Save drafting history

#### AI Drafting Flow (Visualization)

```mermaid
graph LR
    A["🏠 Home"] --> B["🤖 AI Draft Home"]
    B --> C["💬 AI Chat"]
    C --> D{AI Generate}
    D -->|Success| E["📄 View Draft"]
    D -->|Continue| C
    
    E --> F["✏️ Editor"]
    F --> G["👁️ Preview"]
    G --> H{Operation}
    H -->|Save| I["💾 Save Draft"]
    H -->|Sign| J["✍️ Initiate Sign"]
    H -->|Edit| F
    
    B --> K["📜 History"]
    K --> E
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style G fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
    style H fill:#ede7f6,stroke:#512da8,stroke-width:2px
    style I fill:#fff9c4,stroke:#f57f17,stroke-width:2px
    style J fill:#e1bee7,stroke:#6a1b9a,stroke-width:2px
    style K fill:#e0f7fa,stroke:#006064,stroke-width:2px
```

**Key Points:**
- Conversational contract drafting experience
- AI generates contract based on conversation
- Support editing AI-generated content
- Can save as draft or initiate signing directly
- Save history for later review

#### Page Structure
```
pages/ai-draft/
├── index.uvue          // AI drafting home
├── chat.uvue           // AI conversation page
├── editor.uvue         // Editor page
├── detail.uvue         // Details page
├── preview.uvue        // Preview page
└── history.uvue        // History
```

### 6. Template System Module

#### Feature Overview
- **Template Market**: Provide various contract templates
- **Template Categories**: Categorized by industry and purpose
- **Template Details**: View template content and fill items
- **Template Usage**: Quick contract creation based on templates

#### Template Usage Flow (Visualization)

```mermaid
graph LR
    A["🏠 Home"] --> B["📚 Template Market"]
    B --> C{Browse}
    C -->|Filter| B
    C -->|Select| D["📄 Template Detail"]
    
    D --> E["👁️ Template Preview"]
    E --> F{Operation}
    F -->|Use Template| G["✏️ Fill Form"]
    F -->|Back| D
    
    G --> H["📝 Edit Contract"]
    H --> I["✍️ Initiate Sign"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style G fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
    style H fill:#ede7f6,stroke:#512da8,stroke-width:2px
    style I fill:#fff9c4,stroke:#f57f17,stroke-width:2px
```

**Key Points:**
- Browse rich contract template library
- Support filtering by industry and purpose
- Preview template content and fill items
- Quick contract creation based on templates
- Templates include preset signing areas

#### Page Structure
```
pages/
├── template-market/
│   └── index.uvue      // Template market
├── template-detail/
│   └── index.uvue      // Template details
└── template-preview/
    └── index.uvue      // Template preview
```

#### API Interface
```typescript
// Template-related API
import { templates } from '@/api/templates/index';

// Get template list
templates.list({ category, keyword });

// Get template details
templates.detail(templateId);

// Create contract from template
templates.createFromTemplate(templateId, formData);
```

### 7. Enterprise Management Module

#### Feature Overview
- **Enterprise List**: Manage multiple enterprise accounts
- **Enterprise Switching**: Quick switch between enterprises
- **Member Management**: Add, edit, delete members
- **Member Invitation**: Invite via phone/email
- **Role Permissions**: Set member roles and permissions
- **Enterprise Seals**: Create and manage enterprise seals
- **Seal Authorization**: Control member seal usage permissions

#### Enterprise Management Flow (Visualization)

```mermaid
graph LR
    A["👤 Profile"] --> B["🏢 Enterprise List"]
    B --> C{Operation}
    C -->|Add| D["➕ Add Enterprise"]
    C -->|Select| E["📋 Enterprise Detail"]
    
    D --> E
    E --> F{Manage}
    F -->|Members| G["👥 Member Manage"]
    F -->|Seals| H["🔏 Seal Manage"]
    
    G --> G1["📝 Member List"]
    G --> G2["📧 Invite Member"]
    G --> G3["✏️ Edit Member"]
    
    H --> H1["📋 Seal List"]
    H --> H2["➕ Create Seal"]
    H --> H3["🔐 Seal Grant"]
    
    style A fill:#e3f2fd,stroke:#1976d2,stroke-width:2px
    style B fill:#f3e5f5,stroke:#7b1fa2,stroke-width:2px
    style C fill:#e8f5e9,stroke:#388e3c,stroke-width:2px
    style D fill:#fff3e0,stroke:#f57c00,stroke-width:2px
    style E fill:#fce4ec,stroke:#c2185b,stroke-width:2px
    style F fill:#e0f2f1,stroke:#00796b,stroke-width:2px
    style G fill:#f1f8e9,stroke:#558b2f,stroke-width:2px
    style H fill:#ede7f6,stroke:#512da8,stroke-width:2px
    style G1 fill:#f1f8e9,stroke:#558b2f,stroke-width:1px
    style G2 fill:#f1f8e9,stroke:#558b2f,stroke-width:1px
    style G3 fill:#f1f8e9,stroke:#558b2f,stroke-width:1px
    style H1 fill:#ede7f6,stroke:#512da8,stroke-width:1px
    style H2 fill:#ede7f6,stroke:#512da8,stroke-width:1px
    style H3 fill:#ede7f6,stroke:#512da8,stroke-width:1px
```

**Key Points:**
- Support multiple enterprise account management
- Member management supports invitation and editing
- Enterprise seal authorization control
- Strict role permission management (Owner/Admin/Member)
- Seal authorization can set usage period and count limits

#### Page Structure
```
pages/enterprise/
├── list.uvue           // Enterprise list
├── add.uvue            // Add enterprise
├── detail.uvue         // Enterprise details
├── members.uvue        // Member management
├── member-invite.uvue  // Invite members
├── member-edit.uvue    // Edit member
├── seals.uvue          // Enterprise seal management
├── seal-create.uvue    // Create enterprise seal
└── seal-authorize.uvue // Seal authorization
```

#### API Interface
```typescript
// Enterprise-related API
import { enterprise } from '@/api/enterprise/index';

// Enterprise operations
enterprise.list();                    // Enterprise list
enterprise.create(enterpriseData);    // Create enterprise
enterprise.detail(enterpriseId);      // Enterprise details
enterprise.update(enterpriseId, data);// Update enterprise

// Member operations
enterprise.members.list(enterpriseId);
enterprise.members.invite(inviteData);
enterprise.members.update(memberId, data);
enterprise.members.remove(memberId);
```

### 8. Personal Center Module

#### Feature Overview
- **Personal Information**: View and edit user profile
- **Personal Seals**: Manage personal signatures and seals
- **Security Settings**: Change password, bind phone/email
- **Notifications**: View system notifications and messages
- **Package Management**: View and upgrade packages
- **Help Center**: FAQs and help documentation
- **About**: Application information and version

#### Page Structure
```
pages/profile/
├── index.uvue          // Personal center home
├── personal-info.uvue  // Personal information
├── seals.uvue          // Personal seal management
├── seal-create.uvue    // Create personal seal
├── settings.uvue       // Settings
├── notifications.uvue  // Notifications
├── packages.uvue       // Package management
├── help.uvue           // Help center
└── about.uvue          // About
```

## Development Guide

### Environment Setup

#### 1. Install Dependencies
```bash
# Install project dependencies
npm install

# Download FontAwesome fonts (for icons)
./scripts/download-fontawesome.sh
```

#### 2. Development Mode
```bash
# Start development server
npm run dev

# Develop for specific platform
npm run dev:h5          # H5
npm run dev:mp-weixin   # WeChat Mini Program
npm run dev:app         # APP
```

#### 3. Build Production
```bash
# Build all platforms
npm run build

# Build specific platform
npm run build:h5
npm run build:mp-weixin
npm run build:app
```

#### 4. Brand Configuration (Changing Product Name)

The product name, version, slogan, and other brand information are centrally managed in `config/app.config.uts`. All pages reference this file.

**To change the product name:**

```bash
# 1. Edit config/app.config.uts, modify APP_NAME and other constants
# 2. Run the sync script to update manifest.json / pages.json / package.json
npm run sync-name
```

> **Note:** CLI builds (`npm run dev` / `npm run build`) will auto-sync via npm pre-hooks.
> HBuilderX compilation does not trigger npm hooks — run `npm run sync-name` manually after changing the name.

**Configuration files overview:**

| File | Purpose |
|------|---------|
| `config/app.config.uts` | Single source of truth for brand info (name, version, slogan, copyright) |
| `config/seal.config.uts` | Seal service config (token TTL, platform type) |
| `api/config.uts` | API config (environment URLs, timeouts, etc.) |

### Page Development Guidelines

#### 1. Page Creation Process
```bash
# 1. Create page file in pages/ directory
pages/new-feature/index.uvue

# 2. Register page in pages.json
{
  "path": "pages/new-feature/index",
  "style": {
    "navigationBarTitleText": "New Feature"
  }
}

# 3. Navigate using uni.navigateTo()
uni.navigateTo({
  url: '/pages/new-feature/index'
});
```

#### 2. Page Template
```vue
<template>
  <view class="page-container">
    <!-- Page content -->
  </view>
</template>

<script setup lang="uts">
// Import dependencies
import { ref, reactive } from 'vue';

// Define reactive data
const data = ref<any>({});

// Page load
onLoad((options: any) => {
  console.log('Page params:', options);
  loadData();
});

// Load data
const loadData = async () => {
  // API call
};
</script>

<style lang="scss" scoped>
.page-container {
  padding: 30rpx;
  background-color: #F7F9FC;
}
</style>
```

### Component Development Guidelines

#### 1. Component Creation
```vue
<!-- components/CustomButton.uvue -->
<template>
  <button class="custom-button" @click="handleClick">
    <slot></slot>
  </button>
</template>

<script setup lang="uts">
// Define Props
interface Props {
  type?: 'primary' | 'default';
  disabled?: boolean;
}

const props = withDefaults(defineProps<Props>(), {
  type: 'default',
  disabled: false
});

// Define Emits
const emit = defineEmits<{
  click: [];
}>();

// Event handler
const handleClick = () => {
  if (!props.disabled) {
    emit('click');
  }
};
</script>

<style lang="scss" scoped>
.custom-button {
  /* Style definition */
}
</style>
```

#### 2. Component Usage
```vue
<template>
  <CustomButton type="primary" @click="handleSubmit">
    Submit
  </CustomButton>
</template>

<script setup lang="uts">
import CustomButton from '@/components/CustomButton.uvue';

const handleSubmit = () => {
  console.log('Submit');
};
</script>
```

### API Call Guidelines

#### 1. API Definition
```typescript
// api/contracts/index.uts
import request from '../index';

// Get contract list
export const getContractList = (params: any) => {
  return request({
    url: '/app-api/seal/sign-task/page',
    method: 'GET',
    params
  });
};

// Create contract
export const createContract = (data: any) => {
  return request({
    url: '/app-api/seal/sign-task/create',
    method: 'POST',
    data
  });
};
```

#### 2. API Usage
```typescript
// Use in page
import { getContractList, createContract } from '@/api/contracts/index';

// Get list
const loadList = async () => {
  try {
    const res = await getContractList({
      pageNo: 1,
      pageSize: 10
    });
    console.log('List data:', res.data);
  } catch (error) {
    console.error('Failed:', error);
    uni.showToast({
      title: 'Load Failed',
      icon: 'none'
    });
  }
};

// Create contract
const createNew = async () => {
  try {
    const res = await createContract({
      title: 'Contract Title',
      // ... other data
    });
    uni.showToast({
      title: 'Created Successfully',
      icon: 'success'
    });
  } catch (error) {
    console.error('Failed:', error);
  }
};
```

### State Management

#### 1. Pinia Store Definition
```typescript
// stores/user.ts
import { defineStore } from 'pinia';

export const useUserStore = defineStore('user', {
  state: () => ({
    userInfo: null,
    token: '',
    isLogin: false
  }),
  
  getters: {
    getUserInfo: (state) => state.userInfo,
    getToken: (state) => state.token
  },
  
  actions: {
    setUserInfo(info: any) {
      this.userInfo = info;
      this.isLogin = true;
    },
    
    logout() {
      this.userInfo = null;
      this.token = '';
      this.isLogin = false;
    }
  }
});
```

#### 2. Store Usage
```typescript
import { useUserStore } from '@/stores/user';

const userStore = useUserStore();

// Get state
const userInfo = userStore.getUserInfo;

// Update state
userStore.setUserInfo({
  id: 1,
  name: 'John'
});
```

### Cross-platform Adaptation

#### 1. Platform Detection
```typescript
// #ifdef H5
// H5 specific code
console.log('This is H5 platform');
// #endif

// #ifdef APP-PLUS
// APP specific code
console.log('This is APP platform');
// #endif

// #ifdef MP-WEIXIN
// WeChat Mini Program specific code
console.log('This is WeChat Mini Program');
// #endif
```

#### 2. H5 Special Handling
```vue
<template>
  <H5LoadingContainer :loading="isLoading">
    <H5ErrorContainer :error="error">
      <!-- Page content -->
    </H5ErrorContainer>
  </H5LoadingContainer>
</template>

<script setup lang="uts">
import H5LoadingContainer from '@/components/H5LoadingContainer.uvue';
import H5ErrorContainer from '@/components/H5ErrorContainer.uvue';

const isLoading = ref(false);
const error = ref(null);
</script>
```

### Style Development

#### 1. Global Style Variables
```scss
// uni.scss
$primary-color: #00C28A;    // Primary color
$text-color: #303133;       // Main text color
$border-color: #DCDFE6;     // Border color
$background-color: #F7F9FC; // Background color
```

#### 2. Responsive Units
```scss
// Use rpx units for responsive design
.container {
  padding: 30rpx;
  font-size: 28rpx;
  width: 750rpx;  // Design width
}
```

### Important Documentation

- **Complete Architecture Doc**: `ARCHITECTURE.md`
- **Component Documentation**: `components/README.md`
- **KYC Usage Guide**: `components/KYC_GUARD_USAGE.md`
- **Enterprise KYC Documentation**: `components/ENTERPRISE_KYC_MODAL_USAGE.md`
- **H5 Service Check**: `components/H5_SERVICE_CHECK_GUIDE.md`
- **Authentication API Documentation**: `API_DOCS_APP_AUTH.md`

### FAQs

#### Q1: How to add a new page?
**A:** 
1. Create `.uvue` file in `pages/` directory
2. Register page route in `pages.json`
3. Navigate using `uni.navigateTo()`

#### Q2: How to call backend API?
**A:** All API calls go through interface functions in `api/` directory to ensure unified request management and error handling.

#### Q3: How to use KYC authentication?
**A:** Refer to `components/KYC_GUARD_USAGE.md` and `components/ENTERPRISE_KYC_MODAL_USAGE.md` documentation.

#### Q4: How to handle H5 compatibility issues?
**A:** Wrap H5 pages with `H5LoadingContainer` and `H5ErrorContainer` components, refer to `components/H5_SERVICE_CHECK_GUIDE.md`.

#### Q5: How to develop cross-platform?
**A:** Use conditional compilation directives (like `#ifdef H5`) to handle platform differences, refer to cross-platform adaptation section in ARCHITECTURE.md.

#### Q6: How to manage global state?
**A:** Use Pinia for state management, create Store modules in `stores/` directory.



Project Screenshots
----

#### User (Mobile · UI v2.0, H5 / Mini Program / APP)

> ✨ **UI v2.0 Complete Redesign (39 Core & Detail Pages Covered)**: Crafted with a legal-grade **Obsidian × Champagne Gold × Warm Porcelain** design system, completely reimagining the mobile workspace, identity switcher, contract ledger, judicial evidence timeline, enterprise approvals, curated template library, full **Fayan AI Audit** suite, full **Shenbi AI Drafting** suite, PDF verification, enterprise seal vault, member collaboration, quota checkout, and account security.

----

![](.images/app-v2/v2_01_workspace.png)

> 1. **Home Workspace**: Obsidian-and-gold signing hub with one-tap initiation (Template / File / Photo / Batch), popular templates, and smart legal tools.
> 2. **Multi-Space Identity Switcher**: Bottom sheet drawer for instant switching between personal and verified enterprise spaces with strict data isolation.
> 3. **Personal Center**: Obsidian workspace card highlighting available contract quota, account settings, and enterprise shortcuts.

![](.images/app-v2/v2_02_contract_manage.png)

> 1. **Contract Ledger**: Real-time KPI status bar paired with paper-textured contract cards supporting instant search, reminders, and revocation.
> 2. **Contract Drafts**: Save unfinished contracts at any step and resume editing or initiation anytime.
> 3. **Contract Details Overview**: 4-step signing milestone tracker, direct **Fayan Audit Report** shortcut, and signer progress at a glance.

![](.images/app-v2/v2_03_contract_verify_approval.png)

> 1. **Judicial Evidence Timeline**: Full audit trail logging initiation, form filling, notifications, signing, and archiving with complete traceability.
> 2. **Enterprise Approval Center**: Unified workflow for *Pending / Approved / Submitted* contract and seal approval requests.
> 3. **PDF Contract Verification**: Upload any signed PDF to verify document hash integrity, digital signatures, and CA certificate validity online.

![](.images/app-v2/v2_04_templates.png)

> 1. **Curated Template Library**: Two-column industry index paired with parchment-style legal templates, supporting QR signing and quick initiation.
> 2. **Template Dossier**: Displays signing parties, form/signature field configurations, and online full-text PDF preview before creation.
> 3. **Fayan AI Audit Hub**: Legal LLM scans contract clauses in seconds with High/Medium/Low risk alerts, seamlessly connected with **Fayan Web Pro** (`fayan.leepm.com`).

![](.images/app-v2/v2_05_fayan_audit_full.png)

> 1. **Audit Progress**: Tracks clause scanning progress in real time with one-tap access to the completed report.
> 2. **Audit Archive**: Complete history of contract audits with safety scores and risk distributions for quick review.
> 3. **Intelligent Audit Report**: High-contrast safety score gauge with clause-by-clause legal risk breakdown and actionable revision suggestions.

![](.images/app-v2/v2_06_fayan_risk_shenbi.png)

> 1. **Risk Clause Detail**: Deep dive into each high-risk finding—showing risk index, original contract excerpts, legal analysis, revision advice, and clause locator.
> 2. **Shenbi AI Drafting Home**: Conversational AI drafting studio with 6 curated scenario prompts (Employment, Lease, Procurement, Service, NDA, Partnership) and AI disclosure.
> 3. **Shenbi AI Chat Studio**: Multi-turn legal Q&A to refine deal terms, with quick actions to generate official contracts or view generated PDFs directly.

![](.images/app-v2/v2_07_shenbi_delivery.png)

> 1. **Contract Text Editor**: Online fine-tuning for multi-thousand-word AI-drafted contracts with live word count, cloud auto-save, and A4 PDF generation.
> 2. **Drafting Session Archive**: Organizes sessions by *All / In Progress / Generated / Signed* with direct PDF preview from the list.
> 3. **Quick Action Drawer**: Clean bottom sheet to continue drafting, preview the PDF contract, or delete a session safely.

![](.images/app-v2/v2_08_enterprise_space.png)

> 1. **My Enterprises**: Multi-enterprise workspace list showing verification status, member count, role badges, and active space.
> 2. **Enterprise Overview**: Unified hub for enterprise verification details, credit code, member stats, and enterprise contract/seal/approval shortcuts.
> 3. **Enterprise KYC Verification**: 3-step verification milestone (*Upload Docs → Verify Info → Approved*) unlocking legal CA enterprise seal capabilities.

![](.images/app-v2/v2_09_enterprise_seals.png)

> 1. **Enterprise Seal Vault**: Manage corporate, contract, finance, and legal representative seals with real-time status and authorized member counts.
> 2. **Seal Authorization Center**: Fine-grained control over who can apply each enterprise seal, supporting instant grant and revocation.
> 3. **Add Enterprise**: Standardized onboarding form for enterprise name, 18-digit Unified Social Credit Code, contact, and legal representative details.

![](.images/app-v2/v2_10_enterprise_members.png)

> 1. **Enterprise Member Directory**: Clear roster displaying member avatars, role badges (*Owner / Admin / Member*), and join dates.
> 2. **Invite Enterprise Members**: Invite teammates via mobile number with preset Admin or Member roles.
> 3. **Edit Member Role**: Flexibly update member permissions to match organizational changes.

![](.images/app-v2/v2_11_profile_seals_quota.png)

> 1. **Personal Seal Management**: Cloud hosting for handwritten signatures and personal seals with status filters.
> 2. **Quota & Packages**: Obsidian balance card summarizing remaining, earned, and used quotas with tiered contract packages.
> 3. **Obsidian & Porcelain Checkout**: Clear order summary and payment channel selection with instant quota credit upon settlement.

![](.images/app-v2/v2_12_account_settings.png)

> 1. **Personal Profile**: Manage avatar, nickname, real-name verification status, bound phone number, and account privileges.
> 2. **System Settings**: Centralized access to password reset, phone number change, cache clearing, and legal policies.
> 3. **About App**: Brand identity, version build info, and core electronic signing capability matrix.

![](.images/app-v2/v2_13_security_help.png)

> 1. **Change Login Password**: Secure SMS-verified password reset to protect electronic signing accounts.
> 2. **Change Bound Phone Number**: Two-step verification (*Verify Original Phone → Bind New Phone*) ensuring uninterrupted notifications.
> 3. **Help Center**: Searchable FAQ knowledge base covering contract creation, AI drafting, Fayan audit, and signing workflows.

----

#### User (Mobile · UI v1.0 Classic)


![](.images/app/app_01@4x.png)

> Currently supports login via mobile phone number and account in 2 ways;
>
> Currently we support multiple ways to initiate contracts including templates, files, images, etc.;
>
> We also support AI contract drafting;
>
> Tianyan audit is mainly for contract risk review;



![](.images/app/app_02@4x.png)

> Template center supports pre-setting rich contract templates for users or enterprise employees to select contract templates to quickly create contracts;
>
> Users can clearly understand the data and fields to be filled in the current contract template in the template details, so that they can easily know whether this template matches their needs;



![](.images/app/app_03@4x.png)

> File upload to create a contract, you can set the corresponding signers, the number of signers here is completely set by the contract initiator;
>
> Support multiple images uploaded and merged into PDF and then create contracts, also can set the corresponding signers, the number of signers here is completely set by the contract initiator;



![](.images/app/app_04@4x.png)

> After completing the basic information for creating a contract, you can initiate the contract creation;



![](.images/app/app_05@4x.png)

> Contract management supports tab filtering of contracts with different statuses, and you can also view corresponding contract details by clicking on the contract



![](.images/app/app_06@4x.png)

> If the contract template requires filling in form information before signing, users need to fill in the form first before they can sign the contract;



![](.images/app/app_07@4x.png)

> During signing, it supports setting riding seals, free seals, and personal signatures;



![](.images/app/app_18@4x.png)
> For enhanced signing security, users can enable **intent-based signing** in contract templates. During actual signing, secondary security verification is required before signature submission. Currently supported verification methods include **login password, SMS verification code, and email verification code**.



![](.images/app/app_08@4x.png)

> User's personal center, supports switching the current enterprise



![](.images/app/app_09@4x.png)

> Users can freely add real-name enterprises, and the first user who creates an enterprise is the super administrator of that enterprise;
>
> After entering a certain enterprise, it supports enterprise-specific operations such as "contract creation", "contract management", "member management", "seal management", etc.;
>
> At the same time, uncertified enterprises also support enterprise real-name authentication



![](.images/app/app_10@4x.png)

> Administrators can authorize and manage seals;



![](.images/app/app_11@4x.png)

> Administrators can also manage members



![](.images/app/app_12@4x.png)

> Users can create their own seals, supporting upload, handwriting, template generation, etc.

![](.images/app/app_20@4x.png)

> Users can generate their own personalized signature and also view the entire contract signing process in the contract details.


![](.images/app/app_13@4x.png)

> Enterprise users support uploading and template generation of enterprise seals, and the number of seals of the same type is also limited; 



![](.images/app/app_14@4x.png)

> Supports intelligent audit of contracts, provides corresponding audit reports, and provides users with intelligent analysis of risk levels for reference;



![](.images/app/app_15@4x.png)

> For some personalized customers who hope to draft personalized contracts themselves, we currently support intelligent drafting through AI;



![](.images/app/app_16@4x.png)

> Drafted contract drafts can be edited and adjusted online to better meet your personalized needs;



![](.images/app/app_19@4x.png)

> Mobile contract quota management: View remaining contract quotas, select packages and complete settlement online. Quotas are credited instantly after operation, allowing you to manage contract allowances anytime, anywhere




#### User(PC)

> User web portal, you can sign and view your contracts in the backend

![](.images/pc/pc_01@4x.png)



![](.images/pc/pc_02@4x.png)

> PC also supports login via mobile phone number + password and SMS verification code;



![](.images/pc/pc03@4x.png)

> The workspace supports viewing basic contract information



![](.images/pc/pc_04@4x.png)
![](.images/pc/pc_16@4x.png)
![](.images/pc/pc_23@4x.png)
![](.images/pc/pc_24@4x.png)
![](.images/pc/pc_11@4x.png)
![](.images/pc/pc_12@4x.png)
![](.images/pc/pc_13@4x.png)
![](.images/pc/pc_14@4x.png)

> View all contract information, supports online signing and viewing contract progress status



![](.images/pc/pc_25@4x.png)

> Quickly select signers from historical signing records when creating contracts — auto-fills name, phone number, enterprise info, eliminating repetitive input and improving creation efficiency






![](.images/pc/pc_05@4x.png)
![](.images/pc/pc_06@4x.png)
![](.images/pc/pc_17@4x.png)
![](.images/pc/pc_18@4x.png)
![](.images/pc/pc_19@4x.png)

> Create and manage personal seals and enterprise seals by yourself 






![](.images/pc/pc_07@4x.png)


![](.images/pc/pc_08@4x.png)

 ![](.images/pc/pc_20@4x.png)
 ![](.images/pc/pc_21@4x.png)

> Administrators support creating contract templates

![](.images/pc/pc_33@4x.png)

> View Full Contract Signing Process

![](.images/pc/pc_26@4x.png)

> Contract templates support visual signing position design — administrators can preset fixed signature areas for each signer in the template, with automatic positioning during signing so signers don't need to manually select positions, ensuring precise and consistent placement


![](.images/pc/pc_09@4x.png)
![](.images/pc/pc_21@4x.png)

> Administrators can invite enterprise employees


![](.images/pc/pc_10@4x.png)

> View personal basic information



![](.images/pc/pc_27@4x.png)
![](.images/pc/pc_28@4x.png)
![](.images/pc/pc_29@4x.png)

> Contract Verification: Upload a signed PDF contract file, and the system automatically verifies file integrity, digital signature validity, and signing certificate status. If the contract does not contain a digital signature or the signature is invalid, the system provides clear anomaly alerts; if the signature is authentic and the file has not been tampered with, it displays "Verification Passed" along with signer information and signing time, ensuring contract authenticity and legal traceability



![](.images/pc/pc_30@4x.png)

> Contract Quota Management: Supports online addition of contract quotas with multiple tier packages from individual to large enterprise. Accepts mainstream settlement channels, and also supports manual quota allocation by administrators to meet commercial operation needs at different scales



### Recent Updates

##### V 4.1.0 (Mobile UI v2.0 Complete Redesign)

- [x] [Redesign] Complete Mobile UI v2.0 overhaul with a legal-grade **Obsidian × Champagne Gold × Warm Porcelain** design system across all 39 core & detail pages (Home, Contracts, Templates, AI Legal Tools, Enterprise, Seals, Approvals, Quota & Profile)
- [x] [Refactor] Home Workspace & Contract Ledger: sticky top header, obsidian signing hub, bottom-sheet multi-space identity switcher, paper-textured contract cards, and live KPI dashboard
- [x] [New] Contract Details & Judicial Evidence Upgrade: 4-step signing milestone tracker, full judicial evidence chain timeline, and automatic **Fayan Audit Report** shortcut for completed contracts
- [x] [Refactor] Curated Template Library & Dossier: two-column industry index paired with parchment-style templates, supporting QR signing and online full-text PDF preview
- [x] [Upgrade] AI Legal Dual-Engine Rebrand & Polish:
  - **Fayan AI Audit**: redesigned intro, progress, archive, safety score gauge report, and clause risk detail pages; integrated **Fayan Web Pro** (`fayan.leepm.com`) quick access and hid internal model names
  - **Shenbi AI Drafting**: redesigned drafting home, chat studio, online text editor, PDF delivery, and session history; added direct PDF preview from both chat and history, bottom-sheet session deletion, and instant optimistic message rendering
- [x] [Refactor] Enterprise Workspace: redesigned Enterprise Seal Vault (with real-time authorized member count calibration), Seal Authorization Center, Member Directory & Role Editor, Enterprise Approval Center, and Enterprise KYC data prefill with local draft persistence
- [x] [Optimize] Personal Center, Checkout & Account Security: redesigned profile info, personal seals, settings, password/phone update flows, help center, and about page; expanded payment channel mapping on the checkout page
- [x] [Fix] Cross-Platform Compatibility: fixed white input backgrounds in dark search bars on H5, resolved WeChat Mini Program dynamic `import` error and Flex layout edge cases, eliminated HBuilderX UTS compiler warnings, and passed all Mini Program compliance checks

#####  V 4.0.0 (2026-10-10)

- [x] [New] Contract Activity Timeline

- Added a timeline of actual contract events, including creation, form completion, the start of signing, participant signatures, contract completion, rejection, cancellation, and expiration.
- Displays actions, actors, and timestamps to make contract progress easier to understand.
- Includes existing signing-intent verification records, signing reminders, and notification requests. A recorded notification request does not mean an SMS was delivered.
- Provides timeline views in PC, H5, and uni-app contract details, with corresponding information added to OpenAPI contract detail responses.
- Historical contracts show only verifiable records; missing events and timestamps are not fabricated.

- [x] [New] Assisted Signature Generation

- Added a Generate Signature option within the existing handwriting area. Handwriting remains the default, without a separate workflow.
- Offers three Chinese typeface styles: Elegant Semi-Regular Script, Natural Running Script, and Free-flowing Cursive Script. Users can preview their own name.
- Supports PC, H5, QR-code signing, and relevant signature-creation canvases while preserving handwritten content for comparison and switching.
- Requires explicit acknowledgment before using a generated signature. The notice distinguishes a typeface-based appearance from authentic handwriting and clarifies that accepting the appearance does not constitute acceptance of a contract.
- Clearly identifies unsupported characters rather than silently substituting another font.

- [x] [New] Unified Signing Confirmation Records

- Reuses existing signing verification logs to record generated-signature consent and SMS, email, and password verification actions and results.
- Distinguishes verification-code requests from successful verification. Sending a code is not treated as identity confirmation.
- Exposes only necessary summaries in the contract timeline, without verification codes, passwords, tokens, or original signature images.
- Face verification has not been connected to a real service provider; the reserved event type is not presented as a completed face-verification capability.

- [x] [New] Return to the Business Application After Signing

- Supports a `returnUrl` for returning to the originating business application through a confirmation button after signing, reducing repeated use of the browser Back button.
- Applies consistent return-address validation across PC and H5, with the allowed-origin list managed centrally through database-backed settings.
- Keeps browser navigation through `returnUrl` separate from server-side notifications through the existing `callbackUrl`.

- [x] [Fix] OpenAPI Form Prefill and Signing State Transitions

- Fixed cases where participants remained in the form-filling stage even after `formData` supplied all data required for completion.
- Unified backend validation for page-based submissions and API processing, including required fields, formats, field ownership, ambiguous names, and conflicting values.
- Returns the resulting task state after creation to keep client responses consistent with processing outcomes.
- Participants with incomplete data must still finish their forms; completion by another participant does not bypass required steps.

- [x] [Fix] Duplicate Fixed-Position Signing Design

- Removed the separate template signing-position field and duplicate inheritance logic, reusing existing participant positions and validation.
- Routes OpenAPI position parameters through the existing creation workflow instead of maintaining separate rules for pages and APIs.
- Eliminated template-query failures caused by a dependency on the newly introduced position column when that column was absent.

- [x] [Fix] PC Signing Page Remaining Editable After Success

- Fixed standalone PC signing pages that emitted a close event after success but remained in editing mode.
- Displays the signing result and prevents duplicate submissions. Embedded portal pages retain the result until the user confirms and returns.
- Distinguishes an individual's completed signature from completion by all participants. A failed status refresh does not negate an already confirmed successful signature.

- [x] [Fix] Browser Navigation After Contract Creation

- Added creation-completion message handling between the browser and the uni-app H5 host, directing users to contract details, form filling, or signing as appropriate.
- Added message-origin and sender-window checks, plus duplicate-event handling, to prevent incorrect navigation.
- The uni-app H5 host code change is complete; release validation remains outstanding.

- [x] [Fix] Guest Signature Isolation and QR Session Validation

- Addressed the risk of guest signature resources being mixed through a shared placeholder identity. Temporary signatures are isolated by tenant, contract, and participant.
- Guests no longer read or save signatures through ordinary personal-seal lists. QR uploads, previews, and use are associated with the corresponding signing session.
- Expired temporary signatures must be drawn again, with no fallback to shared seals or arbitrary image URLs.
- Historical data is not automatically deleted. Access risks involving previously public images require separate review.

- [x] [Fix] Contract File Reading and Word Conversion

- Unified file reading for Word conversion, PDF signing, and related images to avoid fetching files from the wrong default storage location.
- Uses the file's corresponding storage configuration or restricted public-download rules, with improved handling of Chinese filenames, path prefixes, and encoding.
- Fixed conversion-format detection failures caused by treating the contract title as the Word source filename.
- Separated general file downloads from PDF content validation so Word files and signature images are not incorrectly validated as PDFs.

- [x] [Fix] Signing Interactions

- Fixed cases where cancelling a seal selection could leave a placement prompt visible. Selection and confirmation are handled separately.
- Hides cross-page seal controls, Add Seal actions, placement prompts, and editing dialogs after signing is complete.
- Fixed conflicts between the signature-generation entry and the handwriting canvas that could obstruct the button.
- Adjusted minimum signing-area dimensions and page-boundary handling to reduce failures caused by undersized preset areas. Custom seals larger than the standard dimensions remain subject to actual-size validation.

- [x] [Improved] Handwritten Signature Strokes

- Refined path smoothing, lightweight jitter reduction, and local direction assistance while preserving the user's stroke direction and release position.
- Adjusted width variation based on writing speed, direction, and pauses before release to soften abrupt tips and reduce overly uniform strokes.
- Unified drawing behavior across compact canvases, fullscreen handwriting, and QR signing, with improved high-density display clarity and export consistency.
- These changes assist stroke rendering; they do not recognize or replace name characters, or promise to turn arbitrary handwriting into calligraphy.

- [x] [Improved] Font Loading and Style Previews

- Each style shows a sample image using “小华同学”, allowing users to compare appearances before the full font loads.
- Prioritizes the selected font and handles other styles independently. A failed font download does not block styles that are already ready.
- Added per-style loading states and retries, and prevents stale results from overwriting new content after a name change or panel closure.
- Switched fonts to WOFF2, reducing the combined font-resource transfer size by approximately 46.6% compared with the original TTF files while retaining the full character sets.
- Aligned preview spacing, image proportions, and ink-color handling, with improved wide-screen comparisons and narrow-screen browsing.

- [x] [Improved] Consistent Seal Availability States

- PC and H5 now share availability messages. Company seals are hidden when the signing identity is not eligible; company participants without usable seals receive clear guidance.
- Distinguishes loading, load failure, unconfirmed identity, and no available company seals, with a reload action.
- Uses consistent filtered lists in the PC narrow-screen drawer and main panel.
- Does not change server-side seal permissions or grant additional access through display behavior.

- [x] [Improved] Signing Positions and Action Guidance

- Added page numbers and a navigation action for fixed signing positions on PC.
- Keeps signing areas proportional to the PDF on PC and H5, starting at the minimum dimensions and preserving proportions and page boundaries during resizing.
- Removed confusing coordinate percentages beside signing areas while retaining page numbers and document zoom controls.
- Simplified post-signing actions to reduce irrelevant controls and repetitive guidance.

- [x] [Improved] Error Messages

- Shows a clearer service-unavailable message when the signing certificate is missing, while retaining technical details in server logs.
- Provides guidance on file existence, access permissions, and storage configuration when file reading fails, without exposing sensitive credentials.
- Reduces duplicate error notifications for a single contract-creation failure.

##### V 3.4.0 (2026-04-05)

- [x] [New] Contract details: initiators can generate and copy signing links for pending participants while status is *Signing* or *Form Filling* (one-tap copy when only one pending signer; picker when multiple)
- [x] [New] Contracts API: signing-link helpers (e.g. `generateSignLink`)
- [x] [Optimize] HTTP layer: unified login-expiry cleanup and navigation; clearer handling for business codes such as *login required to view* and *current account is not a signer* (with switch-account / go-back guidance)
- [x] [Fix] Personal seal list: pagination and quota/limit counting when a status filter is applied (avoid under-counting when filtered `total` is smaller than the full list)
- [x] [Optimize] Profile seals page: clearer separation of personal vs enterprise seal entry flows; simpler list and reach-bottom loading
- [x] [Optimize] KYC (personal / enterprise), KYC modal prompts, help center, home, and enterprise entry flows for smoother UX and messaging

##### V 3.3.0

- [x] [New] Contract verification — verify file integrity, digital signatures, and signing certificates of signed PDFs
- [x] [New] Contract quota management — acquire contract quotas online (online settlement / manual allocation)
- [x] [New] Quickly select signers from historical records when creating contracts
- [x] [New] Visual signing position design for contract templates
- [x] [New] "Quick Sign" and "Secure Sign" dual signing modes
- [x] [Optimize] Centralized brand configuration for one-click global product name management

##### V 3.2.0

- [x] [New] Word to PDF conversion for contract initiation
- [x] [New] Secure confirmation signing support (intent-based signing via SMS, email, or login password)
- [x] [New] OCR recognition support for personal real-name authentication
- [x] [New] Signature position configuration support
- [x] [Optimized] Enhanced overall user experience and mobile-specific prompts
- [x] [Fixed] Resolved bugs reported in various issues

##### V 3.1.0

- [x] [New] WeChat & WeChat Official Account login now available  
- [x] [New] You can pre-place stamp/seal fields while creating a contract  
- [x] [New] Pick signers straight from your history—no re-typing  
- [x] [Fix] Mini-program compatibility issues resolved  
- [x] [Fix] Faster PDF loading performance  
- [x] [Fix] Various bugs reported in GitHub/other issues



##### V 3.0 Pro Version
- [x] 【New】Brand new page design style
- [x] 【New】Brand new technical architecture
- [x] 【New】Tianyan Audit (Intelligent contract review)
- [x] 【New】AI Drafting (AIGC contract generation)


### Technical Documentation

* Online Demo:
 https://m-sign.leepm.com (moblie) ，https://pc-sign.leepm.com (PC)

* official website：

   Https://s.leepm.com



### Star Trend

[![Star History Chart](https://api.star-history.com/svg?repos=freeleepm/mini-contract&type=Date)](https://star-history.com/#freeleepm/mini-contract&Date)


### Communication and Cooperation

If you have any ideas, opinions, or suggestions about the Mini Contract Pro product, or commercial cooperation needs, please scan the code to contact the Mini Contract Pro project team for further communication:
![Contact QR Code](.images/shawn_huangxing_qrcode.png)

## Product Recognition

> Since the product was open-sourced, it has received attention and recognition from many friends, and we have ultimately reached some in-depth cooperation. Currently, we have cooperated with over 300+ partners, including both "enterprise" friends and some "individual independent developers"

![Recognition](.images/img/hp_01@4x.png)
![Recognition](.images/img/hp_02@4x.png)
![Recognition](.images/img/hp_03@4x.png)
![Recognition](.images/img/hp_04@4x.png)
![Recognition](.images/img/hp_05@4x.png)



## Support Us

If you think this project is good, please Watch, Star, and Fork it ☺
