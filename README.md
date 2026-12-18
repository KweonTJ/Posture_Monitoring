# Posture Monitoring

OpenCV와 MediaPipe를 활용하여 웹캠 영상에서 사용자의 자세를 추정하고, 어깨 각도와 자세 분류 결과를 기반으로 자세 교정 알림을 제공하는 Python 기반 프로젝트입니다.

## 1. Project Overview

- **목적:** 실시간 자세 모니터링 및 올바른 착석 자세 유도
- **개발 언어:** Python
- **주요 기술:** OpenCV, MediaPipe Holistic, scikit-learn, NumPy, pandas
- **분류 방식:** 사전 학습된 자세 분류 모델 및 어깨 각도 기반 판단
- **실행 환경:** 웹캠 기반 실시간 영상 처리

## 2. Key Features

- **Pose Estimation**
  - MediaPipe Holistic 기반 얼굴 및 신체 랜드마크 추출
  - 양쪽 어깨의 좌표를 이용한 어깨 각도 계산
- **Posture Classification**
  - 사전 학습된 모델을 활용한 자세 분류 및 분류 확률 표시
  - 어깨 각도 임계값(178°) 기반 자세 경고
- **Real-Time Monitoring**
  - 웹캠 영상에서 자세, 어깨 각도 및 경과 시간 표시
  - 장시간 착석 및 자세 이상 감지 시 경고 메시지 제공
  - 명령행 인수를 통한 카메라 선택 지원

## 3. Source Code

- [`PoseProject_Final.py`](PoseProject_Final.py): 실시간 자세 추정, 분류 및 경고 알림 구현
- [`PoseProject_Final.ipynb`](PoseProject_Final.ipynb): 자세 모니터링 구현 노트북
- [`PoseEstimation.ipynb`](PoseEstimation.ipynb): 자세 데이터 수집 및 분류 모델 학습 노트북
- [`body_language.pkl`](body_language.pkl): 저장된 자세 분류 모델
- [`coords.csv`](coords.csv): 랜드마크 기반 자세 학습 데이터

## 4. Development Notes

- OpenCV, MediaPipe, scikit-learn, NumPy 및 pandas 라이브러리 필요
- 웹캠과 `body_language.pkl` 파일 필요
- 카메라 선택 옵션: `--camera_index`
- 개발 당시의 소스코드로, 최신 라이브러리 환경에서는 일부 코드 수정이 필요할 수 있음
- 경과 시간 처리 및 경고 조건은 실행 전 점검 필요
- 기반 프로젝트: [sala0320/PoseProject](https://github.com/sala0320/PoseProject)
