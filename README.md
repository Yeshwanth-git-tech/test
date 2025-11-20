# test
```mermaid
graph TB
    subgraph "Data Sources"
        A[Raw E-commerce Data<br/>Amazon Purchases CSV]
    end
    
    subgraph "AWS Cloud Infrastructure"
        subgraph "Storage Layer"
            B[AWS S3 Bucket<br/>Raw Data Storage]
            C[AWS S3 Bucket<br/>Processed Data<br/>Parquet Format]
        end
        
        subgraph "Processing Layer"
            D[AWS EMR Cluster<br/>Master: 1x m5.xlarge<br/>Workers: 2x m5.xlarge]
            E[Apache PySpark<br/>ETL Pipeline]
        end
        
        subgraph "Data Warehouse Layer"
            F[AWS Glue<br/>Data Catalog]
            G[AWS Athena<br/>Serverless SQL]
        end
        
        subgraph "Analytics Tables"
            H[(daily_sales<br/>Partitioned by year, month)]
            I[(state_sales<br/>Partitioned by year)]
            J[(category_sales<br/>Partitioned by year)]
            K[(olap_cube<br/>Multi-dimensional)]
        end
        
        subgraph "Visualization Layer"
            L[Amazon QuickSight<br/>SPICE Engine]
            M[Interactive Dashboard]
        end
    end
    
    subgraph "End Users"
        N[Business Analysts<br/>Data Scientists<br/>Decision Makers]
    end
    
    A -->|Upload| B
    B -->|Read Data| E
    D -->|Runs| E
    E -->|Transform & Aggregate| C
    C -->|Catalog| F
    F -->|Metadata| G
    G -->|Query| H
    G -->|Query| I
    G -->|Query| J
    G -->|Query| K
    H -->|Connect| L
    I -->|Connect| L
    J -->|Connect| L
    K -->|Connect| L
    L -->|Visualize| M
    M -->|Insights| N
    
    style A fill:#e1f5ff
    style B fill:#fff4e6
    style C fill:#fff4e6
    style D fill:#f3e5f5
    style E fill:#f3e5f5
    style F fill:#e8f5e9
    style G fill:#e8f5e9
    style H fill:#fff9c4
    style I fill:#fff9c4
    style J fill:#fff9c4
    style K fill:#fff9c4
    style L fill:#fce4ec
    style M fill:#fce4ec
    style N fill:#e0f2f1
```
