### Data Engineer → MLOps · From Pipeline to Model

**SLYKID**, a data engineer who builds the pipelines models run on — and is now taking them all the way to production.<br>
데이터가 모델이 되고, 모델이 서비스가 되기까지의 길을 만드는 데이터 엔지니어입니다.

- 📝 Blog: [Codiction](https://codiction.github.io) — 온프렘에서 AWS로, 파이프라인에서 모델로 가는 기록
- 🗂️ Archive: [Tistory](https://slyk1d.tistory.com)
- 🎓 서강대학교 AI·SW대학원 석사과정 (데이터사이언스·인공지능, 2025.03 – 2027.08 졸업 예정)
- 📜 ADP(데이터분석 전문가) · SQLD · 정보처리기사

---

## 💼 Tech Stack & Tools

### 📕 Language
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![Scala](https://img.shields.io/badge/Scala-DC322F?style=flat-square&logo=scala&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=flat-square)

### ⚙️ Data Engineering
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache%20Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![Apache Hadoop](https://img.shields.io/badge/Apache%20Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)
![Apache Hive](https://img.shields.io/badge/Apache%20Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

### ☁️ Cloud & Lakehouse
![AWS Glue](https://img.shields.io/badge/AWS%20Glue-232F3E?style=flat-square)
![Amazon S3](https://img.shields.io/badge/Amazon%20S3-569A31?style=flat-square)
![AWS Lake Formation](https://img.shields.io/badge/AWS%20Lake%20Formation-232F3E?style=flat-square)
![Apache Iceberg](https://img.shields.io/badge/Apache%20Iceberg-2C6EB5?style=flat-square)
![Databricks](https://img.shields.io/badge/Databricks-FF3621?style=flat-square&logo=databricks&logoColor=white)

### 🤖 ML & MLOps
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)

**Now learning →**
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

---

## 🗒️ Experience

### NICE ZiniData (Seoul, Korea) — Data Engineer · DataOps Team Lead
*2019.04 – 2026.12*
- 온프렘 Hadoop/Hive 플랫폼의 **AWS 레이크하우스(Glue · Iceberg · Lake Formation · S3) 마이그레이션을 기획부터 구현까지 리딩**
- Airflow · Spark 기반 데이터 파이프라인 구축과 운영 자동화
- 카드사 · POS 데이터 기반 **업종 분류 모델** 개발 · 운영 · 재학습, POS 데이터 기반 메뉴 분류 모델 개발
- AWS / Databricks 및 Apache Spark 기반 데이터 인프라 운영
- 팀원 전원 이탈 이후 **팀을 재구성하고 DataOps 팀장**으로 팀 운영

### B-UM Soft (Seoul, Korea) — Data Analyst
*2018.01 – 2019.04*
- 여행 추천 알고리즘 개발
- Hadoop / Spark 기반 분석 플랫폼 구축
- 문화기술 컨설팅, Hyperledger Fabric 기반 채용정보 플랫폼 컨설팅

---

## 📈 Projects
 
### Work
| Project | Duration | Description | Tech Stacks |
|---|---|---|---|
| AWS Migration & Modernization | 2026.01 – 2026.12 | 온프렘 Hadoop 기반 운영 데이터와 파이프라인을 AWS로 이관 · 현대화하는 실무 리드. 운영 파이프라인 36개 이관 (12월 기준 24개 완료) | MWAA, Glue, EMR, Lake Formation, S3 |
| AWS Migration PoC | 2025.07 – 2025.12 | 운영 파이프라인 11개로 AWS 이관 가능성 검증. 데이터 이관 · 접근제어 · 분석환경(SMUS) 테스트, 기존 모델 라이브러리 포팅 · 최적화 실험 | MWAA, Glue, EMR, SMUS, DataSync |
| 운영 파이프라인 효율화 | 2025.01 – 2025.06 | 수집~납품 파이프라인 36개 중 27개 개선. 파일 포맷 · 캐시 최적화로 평균 처리시간 7h → 3h, 분류 로직 재학습, 주소 정제 검수 로직 추가 | Airflow, Spark |
| 메뉴 카테고리 분류 고도화 | 2024.01 – 2024.12 | SAS 전처리 로직을 Spark SQL로 포팅, 형태소 분석 · 비지도 분석 후 딥러닝 분류 모델 개발 (커버리지 90 → 95%, 재현율 80 → 82%) | Spark SQL, Scala, Python, Deep Learning |
| 메타정보관리시스템 구축 | 2022.01 – 2022.06 | Apache Atlas로 사내 데이터 328종의 메타데이터 · 접근권한 관리 체계 구축 | Apache Atlas |
| POS 메뉴 표준화 파이프라인 | 2021.01 – 2021.12 | POS 데이터 수집부터 업종 매핑 · 메뉴 표준화 · 납품 데이터 생성까지 자동화 | Airflow |
| 가맹점 업종 분류 모델 | 2019.10 – 2022.12 | CNN-LSTM 업종 분류 모델 운영 (정확도 83~85%), 입수 · 전처리 · 예측 · 납품 파이프라인 구축 | TensorFlow, Airflow, Spark, PostgreSQL |
| 사내 빅데이터 분석 플랫폼 | 2018.01 – 2019.04 | Hadoop · Spark · Hive · Zeppelin 기반 분석 플랫폼 구축 (B-UM Soft) | Hadoop, Spark, Hive, Zeppelin |
 
### Side
| Project | Duration | Description | Tech Stacks |
|---|---|---|---|
| [Codiction](https://codiction.github.io) | 2026.12 – | 기술 블로그. 온프렘 → AWS 마이그레이션 실전기와 DE → MLOps 연재, GitHub Actions 자동 배포 | Jekyll, GitHub Actions |
| Quant MLOps Pipeline | 2027.01 – | 시장 데이터 수집 파이프라인을 학습 · 실험 관리 · 배포 · 모니터링까지 확장하는 개인 프로젝트 (진행 중) | Python, Spark, MLflow, Docker |
| Data Center Cooling RL | 2026.05 | 데이터센터 냉각 제어 강화학습, SAC · TD3 · PPO 성능 비교 (대학원 프로젝트) | Python, PyTorch, Stable-Baselines3 |

