# Alba DSO Call Center & Nine Care Architecture

Below is the visual flow of our asset-light communication strategy.

```mermaid
graph TD
    %% Define Nodes/Components %%
    Pat[Patient Inbound Call]
    9200[Alba DSO 9200 Number<br/>Hosted by Unifonic]
    UniC[Unifonic Programmable Voice Cloud<br/>Tier 1 Saudi Infra]
    Webhook[The Webhook<br/>'Reverse API' Trigger]
    
    %% DSO Call Center (Phase 1) %%
    DSOCC[<b>Phase 1: Alba DSO Call Center</b><br/>Softphones / Web Portal]
    HumAg[Human Saudi Agents<br/>Dialuge & Triage]
    ClinicS[Clinical Schedule<br/>Manual Data Entry]
    
    %% Otomo AI Module (Phase 2) %%
    OtomoM[<b>Phase 2: Otomo AI Module</b><br/>Medical Intelligence Brain]
    SAI[Saudi Voice AI<br/>Khaleeji Dialogue]
    CRM[Nine Care CRM<br/>Subscription Database]
    EHR[TAJ Clinical EHR<br/>Direct API Writeback]

    %% Interactions %%
    Pat ==>|Dials| 9200
    9200 ==> UniC
    
    %% Logic Split: Phase 1 vs Phase 2 %%
    UniC -.->|No Answer<br/>After Hours| Webhook
    Webhook -.->|Wake Up| OtomoM

    %% DSO Flow (Phase 1) %%
    UniC ==>|SIP Transfer| DSOCC
    DSOCC ==>|Routes to| HumAg
    HumAg ==>|Updates| ClinicS
    
    %% Otomo Flow (Phase 2) %%
    OtomoM ==>|Speaks via| SAI
    OtomoM ==>|Checks Subs| CRM
    OtomoM ==>|Books Chair| EHR

    %% Styling %%
    classDef infra fill:#f9f,stroke:#333,stroke-width:2px,color:black;
    classDef dso fill:#ccf,stroke:#333,stroke-width:1px,color:black;
    classDef ai fill:#ffe0b2,stroke:#333,stroke-width:1px,color:black;
    
    class 9200,UniC infra;
    class DSOCC,HumAg,ClinicS dso;
    class OtomoM,SAI,CRM,EHR ai;
