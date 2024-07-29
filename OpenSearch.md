> [!NOTE]
> 
> AWS OpenSearch Service를 Docker Image로 통해 local 환경에서 구현해서 활용

![image](https://github.com/user-attachments/assets/a2f74fa0-688d-494d-b011-26f566e897f3)

![image](https://github.com/user-attachments/assets/2e390912-03a7-49b7-b3e3-0dbe7a7aeba2)

```
project-root/
├── docker-compose.dev.yml
├── docker/
│   └── Dockerfile-opensearch
└── opensearch-init/
    ├── init-opensearch.sh
    ├── setup-opensearch.sh
    └── webtoon-mapping.json
```