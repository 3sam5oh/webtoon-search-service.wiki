> [!NOTE]
> 
> AWS OpenSearch Service를 Docker Image로 통해 local 환경에서 구현해서 활용

## Local 구현?
- `비용 절감`: 실제 OpenSearch 클라우드 서비스는 높은 비용이 발생합니다. 테스트 및 개발 과정에서는 로컬에서 구현하면 비용을 절감할수 있습니다.
- `환경 일관성`: OpenSearch image를 활용하면 다른 개발자와 동일한 환경을 공유하기 좋습니다.
- `단일 노드 클러스트 활용`: 간편하게 테스트 환경을 구축할 수 있습니다.
- `빠른 피드백, 네트워크 지연 x`: 변경 사항을 즉시 확인할 수 있고, 네트워크 지연 없이 빠르게 작업이 가능합니다.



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