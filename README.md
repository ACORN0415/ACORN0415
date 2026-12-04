<h1 align="center">박준형 · Junhyeong Park</h1>
<p align="center"><strong>Platform Engineering · GPU Computing · Compilers</strong></p>
<p align="center">
  <a href="#대표-작업">대표 작업</a> ·
  <a href="#지금-연구하는-것">최근 연구</a> ·
  <a href="#학력-및-경력">학력·경력</a> ·
  <a href="https://solved.ac/profile/acorn0415">Baekjoon / solved.ac</a>
</p>

GIS 기반 관제 플랫폼을 개발합니다. 중앙대학교 고성능컴퓨팅연구실에서 GPU 커널과 병렬 프로세서용 컴파일러를 연구했고, 개인 프로젝트로 PyTorch와 R 라이브러리의 성능을 최적화하고 있습니다.

## 대표 작업

### GIS 기반 관제 플랫폼

공간 데이터를 2D·3D 지도에 표시하고, 이벤트와 알림을 외부 시스템 및 장비와 연동합니다. 관제 화면 개발부터 회귀 테스트, 배포 검증, 운영 점검 자동화까지 맡고 있습니다.

`Go` · `TypeScript` · `MapLibre` · `Kubernetes`

### GPU 희소행렬 연산 최적화

희소행렬의 구조·크기·희소도에 따라 CUDA SpMM 커널의 성능이 어떻게 달라지는지 비교했습니다. 행렬 특성에 따라 전처리 파라미터를 선택하고 행의 순서를 조정해 커널 성능을 개선했습니다. [관련 논문 보기](#논문-및-학술-발표)

`CUDA` · `Nsight` · `SpMM`

### EOPPP 128코어 컴파일러

GCC GIMPLE/SSA를 바탕으로 C 코드의 연산을 128코어 FPGA 프로세서에 배치하고, 하드웨어가 실행할 코드로 변환하는 컴파일러를 구현했습니다. [EOPPP 소스 코드](https://github.com/ACORN0415/EOPPP)

`GCC Plugin` · `GIMPLE/SSA` · `FPGA`

## 지금 연구하는 것

**[영상 생성 모델의 KV 캐시 양자화](https://github.com/ACORN0415/Quantization)** · 스트리밍 영상 생성에서 KV 캐시를 저비트로 저장할 때 메모리 사용량과 생성 품질이 어떻게 달라지는지 비교한 연구입니다. 저장소에 실험 코드와 검증 기록을 정리했습니다.

### 개인 프로젝트 · 오픈소스 라이브러리 성능 최적화

기존 라이브러리의 병목을 찾아 대안 구현을 만들고, 같은 입력으로 원본과 결과의 일치 여부와 실행 시간을 비교합니다.

- **[PyTorch GPU 최적화](https://github.com/ACORN0415/torch-gpu-optimization)** · 고정 크기 히스토그램, 그룹 행렬 곱셈 등 PyTorch 연산을 Triton 커널로 구현하고, 입력 분포와 GPU에 따른 성능을 벤치마크합니다.
- **[R 패키지 성능 최적화](https://github.com/ACORN0415/r-package-performance)** · `vegan`, `e1071`, `Hmisc` 등 R 패키지 10개의 연산을 대상으로 네이티브 구현, CPU 병렬화, CUDA 가속을 실험합니다. 개선된 경우와 느려진 경우를 함께 기록합니다.

## 논문 및 학술 발표

| 연도 | 학회·구분 | 제목 |
| --- | --- | --- |
| 2026.08 | 석사 학위논문 | 정적 공간형 MIMD 아키텍처를 위한 GCC 플러그인 기반 컴파일러 구현 |
| 2026 | ICTC | Adaptive Parameter Selection and Residue Reordering for Row-Decomposed GPU SpMM |
| 2026 | 한국멀티미디어학회 춘계 | EOPPP 프로세서를 위한 GCC Plugin 기반 eFlow 코드 생성기 |
| 2026 | JCCI | 고성능 컴퓨팅을 위한 차세대 MIMD 아키텍처: 128코어 EOPPP 프로토타입의 설계와 성능 분석 |
| 2025 | ICTC | A Comparative Performance Analysis of SpMM Kernels based on Sparse Matrix Characteristics |
| 2025 | ICOIN | Performance Analysis of Knowledge Tracing Models with Mixed Precision: A Comparative Study on Server and Raspberry Pi Environments |
| 2024 | 한국통신학회 추계 | 혼합 정밀도 연산에서의 손실과 오류 수정 기법에 대한 연구 |
| 2024 | 한국전자거래학회 추계 | 혼합 정밀도와 양자화를 활용한 객체 탐지 모델 성능 비교 연구 |
| 2024 | ICTC | Comparative Analysis of Model Accuracy Using Mixed-precision Techniques at Various Levels of Sparsity |
| 2024 | 한국전자거래학회 추계 | 대형 언어 모델에서 가지치기와 혼합 정밀도 기법을 활용한 성능 비교 연구 **(우수논문상)** |

[GitHub Pages 학술 발표 목록](https://acorn0415.github.io/#pubs)

## 학력 및 경력

| 기간 | 이력 |
| --- | --- |
| 2026.08 ~ 현재 | 소프트웨어 개발 · GIS 기반 관제 플랫폼, 시스템 연동 및 운영 자동화 |
| 2024.03 ~ 2026.08 | 중앙대학교 대학원 컴퓨터공학 석사 · 고성능컴퓨팅연구실(HPCL) |
| 2022.06 ~ 2024.01 | 티맥스에듀 AI 연구원 · 추천 시스템 MLOps 및 운영, 지식 추적 연구개발, 교육 플랫폼 프론트엔드 |
| 2021.09 ~ 2021.12 | CSLEE · 프론트엔드 인턴 |
| 2021.07 ~ 2021.12 | 숭실대학교 · Unity 기반 AR/VR 실습교육 |
| 2020.09 ~ 2020.12 | 서울과학기술대학교 · IoT 스마트 메이커스 프로그램 |
| 2016.03 ~ 2022.02 | 숭실대학교 전자정보공학부 IT융합전공 · 전자전시회 31기 |

## 기술 스택

| 분야 | 기술 |
| --- | --- |
| **웹 · GIS** | TypeScript · JavaScript · React · Angular · Vue.js · MapLibre · HTML · CSS |
| **백엔드 · 데이터** | Go · Python · Spring · MySQL · MongoDB |
| **GPU · 머신러닝** | C/C++ · CUDA · Nsight · GCC · PyTorch |
| **MLOps · 운영** | Airflow · MLflow · Docker · Kubernetes · Linux · Nginx · Bash · Git · CI/CD |
| **게임 · AR/VR** | Unity · C# |

## GitHub 활동

[![GitHub 활동](https://github-readme-stats.vercel.app/api?username=ACORN0415&show_icons=true&theme=transparent)](https://github.com/ACORN0415?tab=repositories)
[![GitHub 언어 통계](https://github-readme-stats.vercel.app/api/top-langs/?username=ACORN0415&layout=compact&theme=transparent)](https://github.com/ACORN0415?tab=repositories)
