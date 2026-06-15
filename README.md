# woowacourse-aws-network

## Web

[Room Escape](52.79.82.32)


## AWS Network Configuration Chart

```mermaid
---
config:
  layout: elk
  theme: base
---
graph TB
    %% 전체를 감싸는 가장 큰 배경 박스
    subgraph BG[" "]
        direction TB
        
        IGW["☁️ Internet Gateway"]

        subgraph VPC["🔒 VPC"]
            subgraph AZ1["Availability Zone 1"]
                subgraph PublicSubnet["🌐 Public Subnet"]
                    EC2Public["🖥️ EC2 (Web Server)"]
                end
                subgraph PrivateSubnet["🔐 Private Subnet"]
                    EC2Private["🖥️ EC2 (App Server)"]
                end
            end
        end
    end

    %% 연결선 및 라벨
    IGW -->|Internet Access| EC2Public
    EC2Public -->|HTTP/HTTPS Traffic| EC2Private

    %% 화살표와 텍스트는 검은색
    linkStyle default stroke:#000000,color:#000000,stroke-width:2px

    %% 1. 전체 배경 박스는 흰색으로 처리 (테두리도 보이지 않게 흰색 처리)
    style BG fill:#FFFFFF,stroke:#FFFFFF,stroke-width:0px,color:#000000

    %% 2. 지정된 3가지 색상으로 나머지 요소 롤백 (#C9E4CA, #87BBA2, #55828B)
    style VPC fill:#C9E4CA,stroke:#55828B,stroke-width:3px,color:#000000
    style AZ1 fill:none,stroke:#87BBA2,stroke-width:2px,stroke-dasharray:5,5,color:#000000
    style PublicSubnet fill:#87BBA2,stroke:#55828B,stroke-width:2px,color:#000000
    style PrivateSubnet fill:#87BBA2,stroke:#55828B,stroke-width:2px,color:#000000
    style EC2Public fill:#C9E4CA,stroke:#55828B,stroke-width:2px,color:#000000
    style EC2Private fill:#C9E4CA,stroke:#55828B,stroke-width:2px,color:#000000
    style IGW fill:#C9E4CA,stroke:#55828B,stroke-width:2px,color:#000000
```

## Passport for completing the board game
<p align="center">
  <img alt="request" width="450" height="280" src="https://github.com/user-attachments/assets/5c791e39-474e-44f1-bbc9-958189086290" /> 
  <img alt="response" width="450" height="280" src="https://github.com/user-attachments/assets/7f0ccc5a-eb13-4339-99d8-50b07483513f" />
</p>
