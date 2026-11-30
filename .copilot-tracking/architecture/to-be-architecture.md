---
title: AutoOps OCR To-Be Architecture
description: Planned logical C4 views for Trade Finance Application OCR in AutoOps
ms.date: 2026-11-30
ms.topic: architecture
---

## Status and scope

**Status:** Draft for human review

AutoOps is the in-scope system. The AutoOps team owns and operates the OCR
Processing Service. Its AutoOps Application displays OCR results, and the OCR
Processing Service extracts field values and returns results to the
application. DropPoint uploads forms; TSA reviews results and ambiguous cases,
then submits review outcomes through AutoOps. Operation is a separate user role
that retrieves reviewed outcomes from the AutoOps Application.

DropPoint owns original application forms and TSA review outcomes. The
destination and mechanism for submitting review outcomes outside AutoOps are
not defined, so no external handoff is shown. Ownership and persistence of
extracted OCR results are undecided, so no data stores are shown. Technologies,
protocols, deployment topology, and ambiguity thresholds are also unspecified.

## Legend

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart LR
    person_legend(["`**Name**
*[Person]*
Description`"])
    sys_legend["`**Name**
*[Software System]*
Description`"]
    ctr_legend("`**Name**
*[Container]*
Description`")
    cmp_legend["`**Name**
*[Component]*
Description`"]
    ext_legend["`**Name**
*[External System]*
Description`"]
    ext_legend_store[("`**Name**
*[External Data Store]*
Description`")]
    infra_legend["`**Name**
*[Infrastructure Node]*
Description`"]

    subgraph deploy_legend["`**Parent Name** *[Deployment Node]*`"]
        subgraph deploy_nested_legend["`**Nested Name**
*[Deployment Node]*`"]
            ctr_legend_i("`**Name**
*[Container Instance]*
Description`")
        end
    end

    subgraph bnd_legend["`**Name**
*[Software System]*`"]
        ctr_legend_store[("`**Name**
*[Internal Data Store]*
Description`")]
    end

    %% Layout only: chains the entries into a single row
    person_legend ~~~ sys_legend
    sys_legend ~~~ ctr_legend
    ctr_legend ~~~ cmp_legend
    cmp_legend ~~~ ext_legend
    ext_legend ~~~ ext_legend_store
    ext_legend_store ~~~ infra_legend
    infra_legend ~~~ deploy_legend
    deploy_legend ~~~ bnd_legend

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef external fill:#999999,stroke:#6b6b6b,color:#ffffff
    classDef infrastructure fill:#b0c4de,stroke:#7b899b,color:#000000

    class person_legend person
    class sys_legend system
    class ctr_legend,ctr_legend_i,ctr_legend_store container
    class cmp_legend component
    class ext_legend,ext_legend_store external
    class infra_legend infrastructure

    style deploy_legend fill:none,stroke:#2e6295,color:#2e6295
    style deploy_nested_legend fill:none,stroke:#2e6295,color:#2e6295
    style bnd_legend fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

## Level 1: System Context

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_droppoint(["`**DropPoint**
*[Person]*
Uploads application forms`"])
        person_tsa(["`**TSA**
*[Person]*
Reviews OCR output and submits review outcomes`"])
        person_operation(["`**Operation**
*[Person]*
Retrieves TSA-reviewed outcomes`"])
    end

    subgraph layout_center[" "]
        sys_autoops["`**AutoOps**
*[Software System]*
Displays OCR results and supports TSA review`"]
    end

    person_droppoint -->|"`uploads Trade Finance Application forms to`"| sys_autoops
    person_tsa -->|"`reviews OCR output and submits review outcomes through`"| sys_autoops
    person_operation -->|"`retrieves TSA-reviewed outcomes from`"| sys_autoops

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef system fill:#1168bd,stroke:#0b4884,color:#ffffff

    class person_droppoint,person_tsa,person_operation person
    class sys_autoops system

    style layout_top fill:none,stroke:none
    style layout_center fill:none,stroke:none
```

## Level 2: Containers

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_droppoint(["`**DropPoint**
*[Person]*
Uploads application forms`"])
        person_tsa(["`**TSA**
*[Person]*
Reviews OCR output and submits review outcomes`"])
        person_operation(["`**Operation**
*[Person]*
Retrieves TSA-reviewed outcomes`"])
    end

    subgraph layout_center[" "]
        subgraph sys_autoops["`**AutoOps**
*[Software System]*`"]
            ctr_autoops_application("`**AutoOps Application**
*[Container]*
Displays OCR results and supports TSA review`")
            ctr_ocr_processing_service("`**OCR Processing Service**
*[Container]*
Extracts field values and prepares review flags`")
        end
    end

    person_droppoint -->|"`uploads application forms to`"| ctr_ocr_processing_service
    ctr_ocr_processing_service -->|"`returns extracted fields and ambiguity flags to`"| ctr_autoops_application
    person_tsa -->|"`reviews OCR output and submits review outcomes through`"| ctr_autoops_application
    person_operation -->|"`retrieves TSA-reviewed outcomes from`"| ctr_autoops_application

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff

    class person_droppoint,person_tsa,person_operation person
    class ctr_autoops_application,ctr_ocr_processing_service container

    style layout_center fill:none,stroke:none
    style layout_top fill:none,stroke:none
    style sys_autoops fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

## Level 3: OCR Processing Service Components

```mermaid
---
config:
  flowchart:
    subGraphTitleMargin:
      bottom: 30
---
flowchart TB
    subgraph layout_top[" "]
        person_droppoint(["`**DropPoint**
*[Person]*
Uploads application forms`"])
        person_tsa(["`**TSA**
*[Person]*
Reviews OCR output and submits review outcomes`"])
        person_operation(["`**Operation**
*[Person]*
Retrieves TSA-reviewed outcomes`"])
    end

    subgraph layout_center[" "]
        subgraph ctr_ocr_processing_service["`**OCR Processing Service**
*[Container]*`"]
            cmp_application_intake["`**Application Intake**
*[Component]*
Receives Trade Finance Application forms`"]
            cmp_ocr_field_association["`**OCR and Field Association**
*[Component]*
Associates values by layout and excludes crossed-out text`"]
            cmp_ambiguity_routing["`**Ambiguity Routing**
*[Component]*
Flags uncertain associations or cross-out status for TSA review`"]
            cmp_result_delivery["`**Result Delivery**
*[Component]*
Prepares extracted fields and review flags for AutoOps`"]
        end
    end

    subgraph layout_bottom[" "]
        ctr_autoops_application("`**AutoOps Application**
*[Container]*
Displays OCR results and supports TSA and Operation workflows`")
    end

    person_droppoint -->|"`uploads application forms to`"| cmp_application_intake
    cmp_application_intake -->|"`passes forms to`"| cmp_ocr_field_association
    cmp_ocr_field_association -->|"`routes uncertain associations to`"| cmp_ambiguity_routing
    cmp_ocr_field_association -->|"`provides extracted fields to`"| cmp_result_delivery
    cmp_ambiguity_routing -->|"`adds review flags to`"| cmp_result_delivery
    cmp_result_delivery -->|"`returns extracted fields and ambiguity flags to`"| ctr_autoops_application
    person_tsa -->|"`reviews OCR output and submits review outcomes through`"| ctr_autoops_application
    person_operation -->|"`retrieves TSA-reviewed outcomes from`"| ctr_autoops_application

    classDef person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef component fill:#85bbf0,stroke:#5d82a8,color:#000000

    class person_droppoint,person_tsa,person_operation person
    class ctr_autoops_application container
    class cmp_application_intake,cmp_ocr_field_association,cmp_ambiguity_routing,cmp_result_delivery component

    style layout_bottom fill:none,stroke:none
    style layout_center fill:none,stroke:none
    style layout_top fill:none,stroke:none
    style ctr_ocr_processing_service fill:none,stroke:#888888,stroke-dasharray:5 5,color:#888888
```

## Attribution

C4 model concepts are based on the [C4 Model](https://c4model.com/) by Simon
Brown, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
Mermaid flowchart syntax follows the [Mermaid documentation](https://mermaid.js.org/syntax/flowchart.html),
licensed under [MIT](https://github.com/mermaid-js/mermaid/blob/develop/LICENSE).
