<div align="center">

# 유승미 · Backend / DevOps

**Java·Spring으로 API와 배치를 만들고, Kubernetes 위에서 장애를 직접 재현해 숫자로 확인합니다.**

[![Portfolio](https://img.shields.io/badge/Portfolio-151515?style=flat-square&logo=githubpages&logoColor=white)](https://kubistar.github.io/web-portfolio/)
[![Email](https://img.shields.io/badge/dbtmdal0205@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:dbtmdal0205@gmail.com)

</div>

---

## 🚀 대표 프로젝트

### 1. [snipy](https://github.com/Team-likelion-3rd-Project/likelion-devops-7th-3rd-team03/tree/develop) — URL 단축 · 클릭 통계 서비스
`4인 팀` `멋쟁이사자처럼 AWS DevOps 7기` `2026.06 ~ 11` · **담당: 클릭 수집·집계 파이프라인, 통계 API, CI 보안 게이트, 카나리 배포**

- **클릭 파이프라인:** redirect-service → Firehose(Direct PUT) → S3 → Athena 배치 CronJob → MySQL 경로를 만들고, Kinesis Stream을 Firehose 직접 전송으로 바꿈
- **배치 OOM 해결:** 대량 UPSERT 중 OOM → 1,000건 청크 + 지수 백오프 재시도 + 불량 행 이분 탐색 + 서킷 브레이커
- **EKS 실검증:** 실제 클러스터에서 돌려 보며 설정·IAM 버그 5건 찾고 수정 (하드코딩 ARN, 누락 권한 등)
- **CI/CD:** GitHub Actions에 Gitleaks·Trivy 보안 게이트 추가, Argo Rollouts 카나리 배포 (k6 검증 실패 시 자동 롤백)
- **부하 테스트(k6):** 평시 시나리오 약 600 req/s · 20분 동안 p95 21.73ms

### 2. [콘서트 좌석 예약 서비스](https://github.com/kubistar/server-java) — 선착순 티켓팅 API
`개인` `항해플러스 Lite` `2025.05 ~ 07`

- Redis 대기열(Sorted Set) → 좌석 5분 임시 배정 → 결제까지 이어지는 예약 흐름 구현
- Redis 분산 락 + 비관적 락으로 동시성 제어: 같은 좌석 100스레드 동시 요청 → **1건만 성공**, 동시 결제 10건 → **음수 잔액 0건**
- Kafka로 랭킹·알림 후처리 분리 (브로커 3대, Consumer Group 분리)

### 3. [동영상 플랫폼 정산·통계](https://github.com/kubistar/streaming) — Spring Batch
`개인` `2024.06 ~ 07`

- Spring Batch로 동영상 조회 통계와 정산 배치 구현

---

## 🛠 Tech Stack

<div align="center">

**Backend**<br>
<img src="https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white">
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white">
<img src="https://img.shields.io/badge/Spring_Batch-6DB33F?style=for-the-badge&logo=spring&logoColor=white">
<img src="https://img.shields.io/badge/JPA-59666C?style=for-the-badge&logo=hibernate&logoColor=white">
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">
<img src="https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white">
<img src="https://img.shields.io/badge/Kafka-231F20?style=for-the-badge&logo=apachekafka&logoColor=white">
<img src="https://img.shields.io/badge/JUnit5-25A162?style=for-the-badge&logo=junit5&logoColor=white">

**Container · Kubernetes**<br>
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white">
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white">
<img src="https://img.shields.io/badge/Kustomize-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white">
<img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black">

**CI/CD · Cloud**<br>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white">
<img src="https://img.shields.io/badge/Argo_CD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white">
<img src="https://img.shields.io/badge/Argo_Rollouts-EF7B4D?style=for-the-badge&logo=argo&logoColor=white">
<img src="https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logoColor=white">
<img src="https://img.shields.io/badge/Gitleaks-151515?style=for-the-badge&logoColor=white">
<img src="https://img.shields.io/badge/AWS_EKS·S3·Firehose·Athena-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white">
<img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white">

</div>

---

## 🏆 Award

[![N+1부터 영속성 컨텍스트까지, 직접 재현하는 JPA 5주 챌린지 2기 크루 03 우승](https://dingco.net/api/challenges/awards/d7c20827-eb50-4bef-8ecb-bf0e7fe364e8/badge.svg)](https://dingco.net/challenges/hall-of-fame#award-1ca175bb-9ef1-4529-9d3b-d684d22a6717)

---

<details>
<summary>📊 GitHub Activity</summary>
<br>

<img height="170" src="https://github-readme-stats.vercel.app/api?username=kubistar&show_icons=true&theme=transparent&hide_border=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs?username=kubistar&layout=compact&langs_count=6&theme=transparent&hide_border=true&hide=c%23" />

<a href="https://github.com/devxb/gitanimals"><img src="https://render.gitanimals.org/farms/kubistar" width="600" /></a>

</details>
