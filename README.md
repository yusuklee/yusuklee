### 안녕하세요, 이유석입니다 👋

AI 모델을 사람들이 실제로 쓰는 프로그램으로 만들고, 그 뒤에서 도는 데이터 파이프라인을 만듭니다.

- 🖌️ 만화 번역 앱 **[FastManga](https://github.com/yusuklee/FastManga)** 를 만들어 설치 파일로 배포하고 있습니다. 글자 탐지 · 읽기 · 번역 · 지우기 · 식자를 버튼 한 번에, 내 PC 의 GPU 에서 처리합니다.
- ⚡ 클릭 로그 276만 건을 1분 단위로 집계하는 **[실시간 파이프라인](https://github.com/yusuklee/ecommerce-clickstream-pipeline)** 을 만들었습니다. 초당 2만 건까지 처리했고, Spark 와 DB 를 강제로 멈춘 실험에서 유실 · 중복이 0건이었습니다.
- 📰 가짜뉴스와 추천 시스템을 다뤘습니다. 판정 근거를 보여 주는 뉴스 추천 데모 **[Crystal](https://github.com/yusuklee/Crystal)**, 추천 모델 4종을 비교하는 **[lifenology-lab](https://github.com/yusuklee/lifenology-lab)**, 논문 모델을 PyTorch 로 옮긴 **[REC4MIT](https://github.com/yusuklee/REC4MIT)**.
- 🌱 관심 분야는 AI 엔지니어링, AI 애플리케이션 개발, 게임 데이터 엔지니어링입니다.

### 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yusuklee/FastManga"><img src="https://raw.githubusercontent.com/yusuklee/FastManga/master/demo/hero_ko.gif" alt="FastManga: 번역 전과 후"></a>
<br><b><a href="https://github.com/yusuklee/FastManga">FastManga</a></b><br>
만화 번역 데스크톱 앱. 탐지(RF-DETR) · 글자 마스크(CTD, SAM 2.1) · OCR · 번역(LLM) · 지우기(LaMa, FLUX) · 식자를 한 흐름으로 묶었고, 효과음까지 다시 그립니다. 윈도우 설치 파일과 자동 업데이트, 화면 언어 4개.
<br><sub>Python · PyTorch · TypeScript · React</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/yusuklee/ecommerce-clickstream-pipeline"><img src="https://raw.githubusercontent.com/yusuklee/ecommerce-clickstream-pipeline/main/docs/pipeline_architecture_v3.png" alt="클릭스트림 파이프라인 구조"></a>
<br><b><a href="https://github.com/yusuklee/ecommerce-clickstream-pipeline">ecommerce-clickstream-pipeline</a></b><br>
쇼핑몰 클릭 로그를 1분 단위로 집계하는 파이프라인. 같은 JSON 을 3번 파싱하던 것을 1번으로 줄여 처리 한계를 초당 1.3만 건에서 약 2만 건으로 올렸습니다. 재실행 · Spark 종료 · DB 정지 실험으로 유실과 중복을 확인했습니다.
<br><sub>Kafka · Spark · PostgreSQL · Airflow · Docker</sub>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/yusuklee/Crystal"><img src="https://raw.githubusercontent.com/yusuklee/Crystal/main/docs/demo.gif" alt="Crystal 데모"></a>
<br><b><a href="https://github.com/yusuklee/Crystal">Crystal</a></b><br>
진위(veracity) 기반 설명형 뉴스 추천 데모. 기사마다 예측 진위와 확률을 보여 주고, 판정에 기여한 문장과 단어를 본문에 색칠합니다. Docker 이미지 한 줄로 실행됩니다.
<br><sub>RoBERTa · ContextCite · CROWN · FastAPI · Docker</sub>
</td>
<td width="50%" valign="top">
<a href="https://github.com/yusuklee/lifenology-lab"><img src="https://raw.githubusercontent.com/yusuklee/lifenology-lab/main/docs/demo.gif" alt="lifenology-lab 데모"></a>
<br><b><a href="https://github.com/yusuklee/lifenology-lab">lifenology-lab</a></b><br>
추천 모델 4종(NRMS · NAML · Rec4Mit · HDInt)을 갈아 끼우며 추천 결과의 진짜 · 가짜 뉴스 구성을 나란히 비교하는 데모. 모델과 데이터가 든 이미지로 GPU 없이 실행됩니다.
<br><sub>PyTorch · TensorFlow · FastAPI · Docker</sub>
</td>
</tr>
</table>

### 더 보기

- **[REC4MIT](https://github.com/yusuklee/REC4MIT)** — 가짜뉴스 확산을 완화하는 뉴스 추천 모델 Rec4Mit(WWW '22)의 PyTorch 구현
- **[de-bootcamp](https://github.com/yusuklee/de-bootcamp)** — 데이터 엔지니어링 부트캠프 실습: Airflow · Spark · Kafka · Kubernetes · AWS(S3, Redshift, Athena, Glue)
- **[Hanyang-Assingment-projects](https://github.com/yusuklee/Hanyang-Assingment-projects)** — 한양대학교 수업 과제: 멀티스레드 채팅 서버, 디스크 기반 B+ 트리, 인터프리터, 자료구조

### 쓰는 것

<p>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white">
<img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white">
<img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
<img alt="React" src="https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB">
<br>
<img alt="Kafka" src="https://img.shields.io/badge/Kafka-231F20?logo=apachekafka&logoColor=white">
<img alt="Spark" src="https://img.shields.io/badge/Spark-E25A1C?logo=apachespark&logoColor=white">
<img alt="Airflow" src="https://img.shields.io/badge/Airflow-017CEE?logo=apacheairflow&logoColor=white">
<img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
<img alt="Docker" src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
<img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white">
<img alt="AWS" src="https://img.shields.io/badge/AWS-232F3E?logo=amazonwebservices&logoColor=white">
</p>
