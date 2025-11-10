# medical```mermaid
flowchart TB
    A[发现与早期研发\n• 靶点识别\n• 药物筛选\n• 化合物优化] --> B[临床前研究\n• 药理学/毒理学\n• 药代动力学\n• 初步制剂]
    B --> C{IND申请\n提交监管机构}
    C -->|批准| D[临床试验]
    C -->|拒绝| Z[终止或修改]
    D --> D1[I期：安全性/剂量]
    D1 --> D2[II期：有效性/副作用]
    D2 --> D3[III期：大规模验证]
    D3 --> E{NDA/BLA申请\n提交全部数据}
    E -->|批准| F[批准上市]
    E -->|拒绝| Z
    F --> G[生产与质控\n• GMP生产\n• 质量检验\n• 包装放行]
    G --> H[药品分销与供应]
    H --> I[上市后监测\n• 不良反应\n• IV期研究\n• 风险管理]
    I -->|发现风险| J{决策}
    J -->|更新说明书| F
    J -->|撤市| Z

    subgraph 支撑体系
        RA[法规事务] -.->|全程介入| A & B & C & D & E
        QMS[质量管理\nGLP/GCP/GMP] -.->|合规控制| B & D & G
        Patent[专利保护] -.-> A
        SCM[供应链管理] -.-> G & H
    end

    style A fill:#D6EAF8,stroke:#3498DB
    style B fill:#D6EAF8,stroke:#3498DB
    style D fill:#D5F5E3,stroke:#27AE60
    style G fill:#FDEBD0,stroke:#E67E22
    style I fill:#FADBD8,stroke:#E74C3C
    style RA,QMS,Patent,SCM fill:#E8DAEF,stroke:#9B59B6
```
