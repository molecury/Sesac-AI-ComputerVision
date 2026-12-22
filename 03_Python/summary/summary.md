# 프로그래밍 / 프로그램
- 프로그래밍 : 레시피 작성
- 프로그램 : 레시피

# 프로그래밍 언어별 활용 (바이오, 의료)
 - Python : AI, 데이터 분석, 의료 영상 분석, 연구
 - R : 통계, 생물정보학
 - C/C++ : 운영체제, 의료기기 펌웨어

 # 인터프리터 / 컴파일러
- 인터프리터 : 통역사 (실행 과정에서 코드를 해석, 실행 중 오류 발견)
- 컴파일러 : 번역가 (한시행 전에 코드를 변환, 컴파일 단계에서 오류 발견)

# IDE
IDE : 통합 개발 환경 (개발하기 위해 코드를 작성, 실행 및 오류 탐색을 전체적으로 할 수 있는 툴)
- EX) : VScode, PyCharm, Google Colab, Kaggle Notebook

# py, ipynb
py : 완성된 모델 학습 코드 및 서비스 배포 시에 유용
ipynb : 실험 결과나 시각화 자료같이 데이터를 즉각적으로 살펴봐야 하는 경우에 유용


# 주로 사용할 라이브러리
- Numpy
- Pandas
- Matplotlib
- OpenCV
- scikit-learn
- PyTorch


# 배운 명령어

## 1. print()로 출력하기

### 기본 사용법
- `print()`: 괄호 안의 내용을 화면에 출력하는 명령

```python
print("Hello, World!")   # Hello, World!
print(2026)              # 2026
```

**규칙**
- **글자:** 반드시 따옴표(`"` 또는 `'`)로 감싸기 → `"Hello"` 또는 `'Hello'`
- **숫자:** 따옴표 없이 쓰기 → `2026`, `36.5`
- **쉼표(`,`):** 여러 개를 이어서 출력, 쉼표 자리에는 **띄어쓰기 한 칸**이 들어감

```python
print("환자 체온:", 36.5, "도")
```

실행 결과
```text
환자 체온: 36.5 도
```

### 2. 계산

```python
print(3 + 5)     # 8
print(10 - 4)    # 6
print(2 * 3)     # 6    ← 곱하기는 x가 아니라 * (별표)
print(10 / 4)    # 2.5  ← 나누기는 ÷가 아니라 / (슬래시)
```

### 3. sep과 end
- `print()`는 값 사이에 띄어쓰기(`sep=" "`)를, 끝에 줄바꿈(`end="\n"`)을 자동으로 넣음
- `sep`은 separator(구분 기호)의 줄임말

| 옵션 | 역할 | 기본값 |
|---|---|---|
| `sep` | 값과 값 **사이**에 넣을 글자 | 띄어쓰기 `" "` |
| `end` | 출력 **끝**에 넣을 글자 | 줄바꿈 `"\n"` |

```python
print("2026", "10", "05", sep="-")
print("P001", "김철수", 45, sep=",")

print("체온 측정 중", end="")   # 줄을 바꾸지 않음
print("... 완료")
```

실행 결과
```text
2026-10-05
P001,김철수,45
체온 측정 중... 완료
```

- `end=""`: 줄을 바꾸지 않아 다음 출력이 이어 붙음
- `end`의 기본값이 `"\n"`이기 때문에 `print()`를 할 때마다 줄이 바뀜

### 4. 이스케이프 문자
- `\`(역슬래시) 뒤에 글자를 붙여 특별한 의미를 나타내는 문자 (한국어 키보드에서는 `₩`로 보이기도 함)

| 이스케이프 문자 | 뜻 |
|---|---|
| `\n` | 줄바꿈 (new line) |
| `\t` | 칸 띄우기 (tab) |
| `\\` | 역슬래시 문자 자체 |
| `\"`, `\'` | 따옴표 문자 자체 |

```python
print("이름\t나이\t진단")
print("김철수\t45\t폐렴")
print("1층: 응급실\n2층: 외래\n3층: 병동")
```

실행 결과
```text
이름    나이    진단
김철수  45      폐렴
1층: 응급실
2층: 외래
3층: 병동
```

# Python 규칙
## PEP8
    원문: https://peps.python.org/pep-0008/
    규칙	권장	비권장
    들여쓰기는 공백 4칸	공백 4칸	공백 2칸, Tab과 섞어 쓰기
    연산자 양옆에 공백 한 칸	total = a + b	total=a+b
    쉼표 뒤에만 공백	print(a, b)	print(a ,b)
    괄호 안쪽에 공백 없음	print(age)	print( age )
    한 줄은 79자 이내	길면 줄 나누기	옆으로 긴 줄
    # 뒤에 공백 한 칸	# 체온	#체온
    코드 뒤 주석은 2칸 이상 띄우기	x = 1  # 설명	x = 1# 설명

## 변수
**필수 (어기면 에러)**

| 규칙 | 가능 | 불가능 |
|---|---|---|
| 영문자, 숫자, 밑줄(`_`)만 사용 | `patient_1` | `patient-1` |
| 숫자로 시작 금지 | `patient2` | `2patient` |
| 띄어쓰기 금지 | `blood_pressure` | `blood pressure` |
| 예약어 금지 | `class_name` | `class`, `if`, `for`, `True` |

- 대소문자 구분: `Age`와 `age`는 서로 다른 변수
- 한글 이름도 동작하지만 영어 권장

**권장 (좋은 이름 짓기)**

| 나쁜 이름 | 좋은 이름 | 이유 |
|---|---|---|
| `a`, `x`, `t` | `temperature` | 무엇을 담았는지 알 수 있음 |
| `bloodpressure` | `blood_pressure` | 단어 사이를 밑줄로 구분 |
| `w` | `weight_kg` | 단위를 넣으면 실수가 줄어듦 |
| `data` | `xray_image` | 내용이 구체적임 |

### 여러 변수 한 번에 다루기

```python
# 여러 값을 한 번에 넣기 (왼쪽과 오른쪽의 개수가 같아야 함)
systolic_bp, diastolic_bp = 120, 80

# 같은 값 넣기
count_normal = count_abnormal = 0

# 두 변수의 값 서로 바꾸기
sample_a = "혈액"
sample_b = "소변"
sample_a, sample_b = sample_b, sample_a
print(sample_a)   # 소변
print(sample_b)   # 혈액
```

### 이름 표기법

| 대상 | 표기법 | 예시 |
|---|---|---|
| 변수, 함수 | `snake_case` (소문자 + 밑줄) | `heart_rate`, `calculate_bmi()` |
| 상수(바뀌지 않는 값) | `UPPER_SNAKE_CASE` (대문자 + 밑줄) | `MAX_TEMPERATURE = 42.0` |
| 클래스 | `PascalCase` (단어 첫 글자 대문자) | `PatientRecord` |

# Python Error
- SyntaxError : 문법 에러
- NameError : 변수명 에러
- IndentationError : 들여쓰기 에러

