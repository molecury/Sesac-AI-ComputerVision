# 프로그래밍 / 프로그램
- 프로그래밍 : 레시피 작성
- 프로그램 : 레시피

# 프로그래밍 언어별 활용 (바이오, 의료)
 - Python : AI, 데이터 분석, 의료 영상 분석, 연구
 - R : 통계, 생물정보학
 - C/C++ : 운영체제, 의료기기 펌웨어

---

# Python 라이브러리 정리

## 1. 풍부한 라이브러리 생태계

- **라이브러리(library):** 다른 사람이 미리 만들어 둔 코드 모음
- 필요한 기능을 처음부터 만들지 않고, 가져와서 사용 가능

### 이 과정에서 만나게 될 라이브러리

| 라이브러리 | 하는 일 |
|---|---|
| **NumPy** | 숫자와 배열 계산 (이미지 = 숫자 배열!) |
| **Pandas** | 엑셀 같은 표 데이터 다루기 |
| **Matplotlib** | 그래프, 이미지 그리기 |
| **OpenCV** | 이미지 불러오기, 자르기, 필터 적용 |
| **scikit-learn** | 머신러닝 모델 만들기 |
| **PyTorch** | 딥러닝 모델 만들기 (의료 영상 AI의 핵심) |

---

## 2. 의료 분야에서 사용하는 라이브러리 (추가 조사)

### 2-1. 의료 영상 (CT, MRI, X-ray)

| 라이브러리 | 하는 일 | 사용 예 |
|---|---|---|
| **pydicom** | DICOM 파일 읽기·수정·저장 | CT 파일에서 촬영 정보와 영상 꺼내기 |
| **NiBabel** | NIfTI 등 뇌 영상 파일 읽기·저장 | 뇌 MRI 파일 불러오기 |
| **SimpleITK** | 의료 영상 처리 (DICOM, NIfTI 지원) | 크기·간격 맞추기, 영상끼리 위치 맞추기 |
| **TorchIO** | 3D 의료 영상 전처리, 데이터 증강 | 학습용 MRI를 회전·변형해 데이터 늘리기 |
| **MONAI** | PyTorch 기반 의료 영상 딥러닝 프레임워크 | 종양 영역 분할 모델 학습 |
| **nnU-Net** | 데이터에 맞춰 설정을 자동으로 잡는 영상 분할 도구 | 장기·병변 분할 모델 학습 |
| **TotalSegmentator** | CT·MRI 속 장기와 뼈를 자동으로 구분 | CT에서 간, 폐, 척추 영역 표시 |
| **PyRadiomics** | 영상에서 모양·밝기·질감 등을 숫자로 추출 | 종양의 특징을 표 데이터로 변환 |

> **용어**
> - **DICOM:** 병원 영상 장비에서 쓰는 표준 파일 형식 (영상 + 환자·촬영 정보)
> - **NIfTI:** 뇌 영상 연구에서 많이 쓰는 3D 영상 파일 형식
> - **분할(Segmentation):** 영상에서 장기나 병변의 영역을 칠하듯 구분하는 작업

### 2-2. 병리 영상 (현미경 조직 사진)

| 라이브러리 | 하는 일 | 사용 예 |
|---|---|---|
| **OpenSlide** | 용량이 매우 큰 조직 슬라이드 영상 읽기 | 필요한 부분만 잘라서 불러오기 |
| **TIAToolbox** | 병리 영상 분석용 AI 도구 모음 | 조직 영상 분석 |

### 2-3. 생체 신호 (심전도, 뇌파)

| 라이브러리 | 하는 일 | 사용 예 |
|---|---|---|
| **WFDB** | PhysioNet 형식의 생체 신호 읽기·쓰기·그리기 | 공개 심전도 데이터 불러오기 |
| **NeuroKit2** | 심전도(ECG), 맥파(PPG), 근전도(EMG), 호흡 등 분석 | 심박 변이도 계산 |
| **MNE-Python** | 뇌파(EEG), 뇌자도(MEG) 분석·시각화 | 뇌파 신호 분석 |

### 2-4. 임상 통계·바이오·신약

| 라이브러리 | 하는 일 | 사용 예 |
|---|---|---|
| **lifelines** | 생존 분석 (Kaplan-Meier, Cox 모델) | 치료법별 생존 기간 비교 |
| **Biopython** | DNA·단백질 서열 데이터 다루기 | 유전자 서열 파일 읽기 |
| **RDKit** | 화학 분자 구조 다루기 | 신약 후보 물질의 구조 분석 |

---

## 3. 의료 영상 AI에서 함께 쓰는 흐름

```mermaid
flowchart LR
    A["영상 불러오기<br/>pydicom, NiBabel"] --> B["전처리<br/>SimpleITK, TorchIO"]
    B --> C["모델 학습<br/>PyTorch, MONAI"]
    C --> D["결과 확인<br/>Matplotlib"]
```

- 처음 살펴볼 만한 순서: **pydicom → SimpleITK → MONAI**

---

## 4. 사용 시 주의점

- **개인정보:** DICOM 파일에는 환자 이름, 생년월일 등이 들어 있을 수 있음 → 익명화 필수, GitHub 업로드 금지
- **진단용 아님:** 연구용 도구의 결과를 실제 진단에 바로 사용하면 안 됨 (예: TotalSegmentator는 의료기기가 아니라고 공식 안내)
- **라이선스:** 무료로 공개된 도구라도 일부 기능은 별도 라이선스가 필요할 수 있음 (예: TotalSegmentator의 일부 작업)

---

## 참고 자료

- [TorchIO 논문](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC8542803/)
- [의료 영상 Python 라이브러리 모음](https://github.com/amine0110/best-python-libraries-for-medical-imaging)
- [MONAI](https://github.com/Project-MONAI/MONAI)
- [TotalSegmentator](https://github.com/wasserth/TotalSegmentator)
- [PyRadiomics](https://pyradiomics.readthedocs.io/)
- [OpenSlide Python](https://openslide.org/api/python)
- [WFDB](https://www.physionet.org/files/wfdb-python/4.1.0/README.md)
- [NeuroKit2](https://pypi.org/project/neurokit2/)
- [MNE-Python](https://mne.tools/)
- [lifelines](https://lifelines.readthedocs.io/en/latest/Quickstart.html)
- [RDKit](https://www.rdkit.org/docs)
- [Biopython](https://biopython.org)
