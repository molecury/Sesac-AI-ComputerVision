# 목차

===========================================================
# 실제 의료, 바이오에서 사용되는 예시로 작성하는 지침, 실제 예시, 프로젝트에서 쓰이는 예시를 들어도 괜찮을 듯

# 자료형

## 숫자형
- int
- float

### 산술연산자
- +
- -
- *
- /
- **
- //
- %

### 복합대입연산자
- +=
- -=
- *=
- /=

### 부동 소수점 오차


## 문자열 자료형
- str
- input()
- 형 변환
- int의 변환 불가함
- 문자열 연산
- len()
- in
- indexing
- slicing
- formatting
- {} 소수점 자릿수 정하기
- 퍼센트로 표시하기
- 칸 맞추기
- 정렬과 소수점 자릿수를 함께 쓰기
- format() 함수
- 문자열 메서드 
- startswith(), endswith()
- upper(), lower()
- strip()



# type()으로 자료형 확인
===========================================================

# 요약 및 예제

> 예제의 환자 정보와 검사 수치는 모두 연습용으로 만든 가상의 값

# 자료형

- **자료형(Data Type):** 데이터가 어떤 종류의 값인지 구분하는 기준
- 숫자는 계산 가능, 문자열은 연결하거나 일부를 꺼낼 수 있음

| 자료형 | 이름 | 예시 | 의료 데이터 예 |
|---|---|---|---|
| `int` | 정수 | `12`, `0`, `-80` | 병상 수, 세포 수, 냉동 보관 온도 |
| `float` | 실수 | `7.4`, `0.88` | 혈액 pH, 약물 농도, AI가 예측한 확률 |
| `str` | 문자열 | `"BRCA1"`, `"S-07"` | 유전자 이름, 검체 번호, 진단명 |
| `bool` | 불리언 | `True`, `False` | 검사 양성 여부, 알레르기 여부 |

---

## 숫자형

### int
- 소수점이 **없는** 수

```python
bed_count = 12         # 병상 수
freezer_temp = -80     # 검체 냉동 보관 온도 (℃)
print(type(freezer_temp))   # <class 'int'>
```

### float
- 소수점이 **있는** 수
- `80`은 int, `80.0`은 float → 값은 같지만 자료형이 다름
- 아주 큰 수나 작은 수는 `e`(10의 거듭제곱)로 표현 가능

```python
blood_ph = 7.4        # 혈액 pH
rbc = 4.8e6           # 적혈구 수: 4.8 × 10⁶
drug_conc = 2.5e-3    # 약물 농도: 2.5 × 10⁻³

print(rbc)            # 4800000.0
print(drug_conc)      # 0.0025
```

### 산술연산자

| 연산자 | 뜻 | 예시 | 결과 |
|---|---|---|---|
| `+` | 더하기 | `17 + 5` | `22` |
| `-` | 빼기 | `17 - 5` | `12` |
| `*` | 곱하기 | `17 * 5` | `85` |
| `/` | 나누기 | `17 / 5` | `3.4` |
| `**` | 거듭제곱 | `17 ** 2` | `289` |
| `//` | 나눗셈의 **몫** | `17 // 5` | `3` |
| `%` | 나눗셈의 **나머지** | `17 % 5` | `2` |

- 검체 17개를 5개씩 상자에 담으면 → 상자 3개(`//`), 남은 검체 2개(`%`)
- 나누기(`/`)의 결과는 나누어떨어져도 항상 `float`
- `int`와 `float`를 함께 계산하면 결과는 `float`
- **우선순위:** `()` → `**` → `*` `/` `//` `%` → `+` `-`

**예제: 수액 투여 계산**
```python
morning = 500      # 오전 투여량 (mL)
afternoon = 300    # 오후 투여량 (mL)
goal = 1000        # 하루 목표량 (mL)

total = morning + afternoon
print("총 투여량:", total, "mL")          # 총 투여량: 800 mL
print("남은 양:", goal - total, "mL")     # 남은 양: 200 mL
print("3일 투여량:", total * 3, "mL")     # 3일 투여량: 2400 mL
print("시간당 투여량:", total / 8, "mL")  # 시간당 투여량: 100.0 mL
```

**예제: 괄호를 빠뜨리면 틀리는 평균 혈압**
- 하루 3번 측정한 수축기 혈압의 평균 구하기

```python
bp1, bp2, bp3 = 118, 124, 130
print(round(bp1 + bp2 + bp3 / 3, 1))     # 285.3  ← 오답 (bp3 / 3을 먼저 계산)
print(round((bp1 + bp2 + bp3) / 3, 1))   # 124.0  ← 정답
```

**문제 1.** MRI 촬영에 총 200분이 걸렸음. `//`와 `%`를 사용해 몇 시간 몇 분인지 출력하기
- **응용:** 한 명당 35분이 걸린다면 200분 동안 몇 명을 촬영할 수 있고 몇 분이 남는지 구하기

<details>
<summary>정답 보기</summary>

```python
total_minutes = 200
hours = total_minutes // 60
minutes = total_minutes % 60
print(hours, "시간", minutes, "분")   # 3 시간 20 분
```

응용
```python
print(200 // 35, "명")        # 5 명
print(200 % 35, "분 남음")    # 25 분 남음
```

</details>

**문제 2.** 몸무게 70kg, 키 1.75m인 환자의 BMI를 `**`로 계산하기 (BMI = 몸무게 ÷ 키²)
- **응용:** 키가 `175`(cm)로 입력되어 있을 때 미터로 바꿔서 BMI 계산하기

<details>
<summary>정답 보기</summary>

```python
weight = 70
height = 1.75
print(weight / height ** 2)   # 22.857142857142858
```

- `**`가 `/`보다 먼저 계산되므로 괄호가 없어도 됨

응용
```python
height_cm = 175
print(weight / (height_cm / 100) ** 2)   # 22.857142857142858
```

</details>

### 복합대입연산자
- 변수에 계산 결과를 다시 넣을 때 짧게 쓰는 방법

| 긴 형태 | 짧은 형태 |
|---|---|
| `x = x + 3` | `x += 3` |
| `x = x - 3` | `x -= 3` |
| `x = x * 3` | `x *= 3` |
| `x = x / 3` | `x /= 3` |

**예제: 세포 배양 실험의 세포 수 변화**
```python
cells = 1000

cells *= 2      # 세포가 2배로 분열
print(cells)    # 2000

cells += 500    # 세포 추가
print(cells)    # 2500

cells -= 100    # 죽은 세포 제거
print(cells)    # 2400

cells /= 4      # 배양 접시 4개에 똑같이 나누기
print(cells)    # 600.0  ← 나누기 결과는 float
```

**문제 3.** 병원에 마스크가 500개 있음. 120개를 사용하고 300개를 새로 받았을 때 남은 개수를 복합대입연산자로 구하기
- **응용:** 남은 마스크를 병동 4곳에 똑같이 나눌 때 한 곳의 개수를 정수로 구하기

<details>
<summary>정답 보기</summary>

```python
mask = 500
mask -= 120
mask += 300
print(mask)   # 680
```

응용
```python
mask //= 4     # /=를 쓰면 170.0(float)
print(mask)    # 170
```

</details>

### 부동 소수점 오차
- 컴퓨터는 숫자를 2진수로 저장하는데, `0.1`이나 `0.7` 같은 일부 소수는 정확하게 표현할 수 없음
- 가장 가까운 값으로 저장하면서 아주 작은 오차가 생김 → 버그가 아님

```python
print(0.1 + 0.7)          # 0.7999999999999999
print(0.1 + 0.7 == 0.8)   # False
```

| 해결 방법 | 용도 |
|---|---|
| `round(숫자, 자릿수)` | 지정한 소수점 자릿수까지 반올림 |
| `math.isclose(a, b)` | 작은 오차를 고려해 두 수가 같은지 비교 |
| `Decimal("0.1")` | 약물 용량, 금액처럼 정확한 소수 계산이 필요할 때 |

**예제: 약물 0.1mL와 0.7mL를 더한 용량 확인**
```python
import math
from decimal import Decimal

dose = 0.1 + 0.7
print(round(dose, 2) == 0.8)              # True
print(math.isclose(dose, 0.8))            # True
print(Decimal("0.1") + Decimal("0.7"))    # 0.8
```

- `round()`는 결과를 반올림할 뿐, 오차 자체를 없애는 것은 아님

**문제 4.** 0.1mL씩 3번 투여한 총량이 0.3mL와 같은지 `math.isclose()`로 확인하기
- **응용:** `round()`로 소수점 첫째 자리까지 반올림해서 비교하기

<details>
<summary>정답 보기</summary>

```python
import math

total = 0.1 + 0.1 + 0.1
print(total == 0.3)               # False
print(math.isclose(total, 0.3))   # True
```

응용
```python
print(round(total, 1) == 0.3)   # True
```

</details>

---

## 문자열 자료형

### str
- **문자열(string):** 글자를 순서대로 늘어놓은 것, 따옴표로 감싸서 만듦
- 큰따옴표와 작은따옴표 모두 사용 가능
- 문자열 안에 따옴표를 넣을 때는 바깥과 안쪽을 다른 종류로 사용
- 여러 줄은 따옴표 3개(`"""` 또는 `'''`), 아무 글자도 없으면 빈 문자열(`""`)

```python
gene = "BRCA1"
note = "환자가 '머리가 어지러워요'라고 말함"
memo = ""   # 빈 문자열

report = """[뇌 MRI 판독]
소견: 좌측 전두엽에 2cm 병변
결론: 추가 검사 필요"""
print(report)
```

실행 결과
```text
[뇌 MRI 판독]
소견: 좌측 전두엽에 2cm 병변
결론: 추가 검사 필요
```

### input()
- 화면에 안내 문구를 보여 주고 사용자의 입력을 받는 함수
- 숫자를 입력해도 **항상 문자열**로 돌아옴

```python
weight = input("몸무게(kg): ")   # 45 입력
print(type(weight))              # <class 'str'>
print(weight / 2)                # TypeError: 문자열은 나눌 수 없음
```

### 형 변환
- 자료형을 다른 자료형으로 바꾸는 것

| 함수 | 하는 일 | 예시 | 결과 |
|---|---|---|---|
| `int()` | 정수로 바꾸기 | `int("250")` | `250` |
| `float()` | 실수로 바꾸기 | `float("7.4")` | `7.4` |
| `str()` | 문자열로 바꾸기 | `str(98)` | `"98"` |

- `input()`이나 파일에서 읽은 값은 숫자처럼 보여도 문자열 → 계산 전에 변환 필요
- 숫자를 문자열과 `+`로 이어 붙일 때는 `str()` 사용

```python
# 몸무게 1kg당 10mg을 투여하는 가상의 약
weight = float(input("몸무게(kg): "))      # 45 입력
print("투여량:", weight * 10, "mg")        # 투여량: 450.0 mg
print("산소포화도: " + str(98) + "%")      # 산소포화도: 98%
```

**문제 5.** 파일에서 읽은 혈압 값이 `"120"`과 `"80"`임. 두 값의 차이(맥압)를 구하기
- **응용:** 같은 값으로 평균 동맥압을 구하고 소수점 첫째 자리까지 반올림하기 (이완기 + (수축기 − 이완기) ÷ 3)

<details>
<summary>정답 보기</summary>

```python
sbp = "120"
dbp = "80"
print(int(sbp) - int(dbp))   # 40
```

응용
```python
s = int(sbp)
d = int(dbp)
print(round(d + (s - d) / 3, 1))   # 93.3
```

</details>

### int의 변환 불가함
- 숫자 모양이 아닌 문자열은 변환 불가 → `ValueError` 발생
- 소수점이 있는 **문자열**도 `int()`로 바로 변환 불가 → `float()`를 먼저 사용

```python
int("250mg")         # ValueError: 숫자가 아닌 글자 포함
int("13.8")          # ValueError: 소수점이 있는 문자열
int(float("13.8"))   # 13
```

- `int()`는 반올림이 아니라 소수점 아래를 **버림**

```python
print(int(7.8))      # 7
print(int(-20.6))    # -20
print(round(7.8))    # 8  ← 반올림은 round()
```

**문제 6.** 혈당 검사 값 `"98.7"`을 소수점 아래를 버린 정수로 바꾸기
- **응용:** 같은 값을 버림이 아니라 반올림한 정수로 바꾸기

<details>
<summary>정답 보기</summary>

```python
glucose = "98.7"
print(int(float(glucose)))   # 98
```

응용
```python
print(round(float(glucose)))   # 99
```

</details>

### 문자열 연산

| 연산 | 뜻 | 예시 | 결과 |
|---|---|---|---|
| `+` | 이어 붙이기 | `"고" + "혈압"` | `"고혈압"` |
| `*` | 반복하기 | `"AT" * 4` | `"ATATATAT"` |

```python
print("-" * 20)
print("복약 안내문")
print("-" * 20)
```

실행 결과
```text
--------------------
복약 안내문
--------------------
```

- `98 + 2`는 `100`, `"98" + "2"`는 `"982"` → 문자열끼리 더하면 이어 붙음

### len()
- 문자열의 글자 수를 세는 함수, 띄어쓰기와 기호도 한 글자로 셈

```python
print(len("Hemoglobin"))   # 10

dna = "ATGCGTAC"
print("염기 서열 길이:", len(dna))   # 염기 서열 길이: 8
```

### in
- 특정 글자가 포함되어 있는지 확인, 결과는 `True` 또는 `False`
- 대소문자 구분

```python
record = "Type 2 diabetes mellitus (당뇨병)"
print("당뇨병" in record)      # True
print("diabetes" in record)    # True
print("Diabetes" in record)    # False  ← 대문자 D
```

**문제 7.** DNA 서열 `"CCATGGTA"`의 길이와, 시작 코돈 `"ATG"`가 들어 있는지 확인하기
- **응용:** G와 C가 차지하는 비율(GC 비율) 구하기 (힌트: `dna.count("G")`는 G의 개수)

<details>
<summary>정답 보기</summary>

```python
dna = "CCATGGTA"
print(len(dna))       # 8
print("ATG" in dna)   # True
```

응용
```python
gc = dna.count("G") + dna.count("C")
print(gc / len(dna))   # 0.5
```

</details>

### indexing
- **인덱싱:** 번호(인덱스)로 글자 하나를 꺼내는 것
- 번호는 **0부터** 시작, 공백도 번호를 차지함
- 뒤에서부터는 `-1`, `-2` 순서로 셈

| 문자 | P | 0 | 0 | 2 | 7 |
|---|---|---|---|---|---|
| 앞에서 | `[0]` | `[1]` | `[2]` | `[3]` | `[4]` |
| 뒤에서 | `[-5]` | `[-4]` | `[-3]` | `[-2]` | `[-1]` |

```python
patient_id = "P0027"
print(patient_id[0])    # P
print(patient_id[-1])   # 7
print(patient_id[5])    # IndexError: 없는 번호
```

- 0부터 세는 이유: 시작점에서 몇 칸 떨어져 있는지를 기준으로 하기 때문
- 영상의 픽셀 위치도 `(0, 0)`부터 시작

### slicing
- **슬라이싱:** `[시작:끝:간격]`으로 문자열의 일부를 잘라 내는 것
- **끝 번호의 글자는 포함하지 않음**
- 시작을 생략하면 처음부터, 끝을 생략하면 끝까지

| 형태 | 뜻 |
|---|---|
| `[:n]` | 앞에서 n글자 |
| `[-n:]` | 뒤에서 n글자 |
| `[::2]` | 2칸씩 건너뛰기 |
| `[::-1]` | 거꾸로 뒤집기 |

**예제: 영상 ID에서 정보 꺼내기**
```python
image_id = "CT-2026-0001"
print(image_id[:2])     # CT    ← 검사 종류
print(image_id[3:7])    # 2026  ← 3번부터 6번까지
print(image_id[-4:])    # 0001  ← 뒤에서 4글자
```

**예제: DNA 서열 자르기**
```python
dna = "ATGCGTAC"
print(dna[:3])      # ATG       ← 첫 번째 코돈
print(dna[3:6])     # CGT       ← 두 번째 코돈
print(dna[::2])     # AGGA      ← 2칸씩 건너뛰기
print(dna[::-1])    # CATGCGTA  ← 거꾸로
```

**문제 8.** `"MRI_brain_0032.dcm"`에서 검사 종류 `MRI`와 확장자 `dcm`을 슬라이싱으로 꺼내기
- **응용:** 영상 번호 `0032`를 꺼내 정수로 바꾸기

<details>
<summary>정답 보기</summary>

```python
filename = "MRI_brain_0032.dcm"
print(filename[:3])    # MRI
print(filename[-3:])   # dcm
```

응용
```python
number = filename[10:14]
print(number)        # 0032
print(int(number))   # 32
```

</details>

### formatting
- **f-string:** 따옴표 앞에 `f`를 붙이고 `{ }` 안에 변수를 넣는 방법
- `{ }` 안에서 계산도 가능

```python
drug = "해열제"
count = 3
days = 5
print(f"{drug}를 하루 {count}번 복용")      # 해열제를 하루 3번 복용
print(f"{days}일 동안 총 {count * days}번")  # 5일 동안 총 15번
```

### {} 소수점 자릿수 정하기
- 형식: `{값:.자릿수f}`

```python
average = (98 + 105 + 120) / 3        # 3번 측정한 혈당의 평균
print(f"평균 혈당: {average:.1f}")    # 평균 혈당: 107.7
print(f"평균 혈당: {average:.2f}")    # 평균 혈당: 107.67
print(f"평균 혈당: {average:.0f}")    # 평균 혈당: 108
```

### 퍼센트로 표시하기
- 형식: `{값:.자릿수%}`
- AI 모델이 내놓는 0~1 사이의 확률을 보기 좋게 바꿀 때 사용
- 참고: 천 단위 쉼표는 `{값:,}`

```python
normal, tumor = 0.1186, 0.8814
print(f"정상 {normal:.1%}, 종양 {tumor:.1%}")   # 정상 11.9%, 종양 88.1%

pixels = 512 * 512
print(f"영상의 픽셀 수: {pixels:,}개")          # 영상의 픽셀 수: 262,144개
```

**문제 9.** AI 모델이 검사 영상 200장 중 187장을 맞혔음. 정확도를 소수점 첫째 자리 퍼센트로 출력하기
- **응용:** 틀린 영상의 수와 비율을 한 문장으로 출력하기

<details>
<summary>정답 보기</summary>

```python
correct = 187
total = 200
print(f"정확도: {correct / total:.1%}")   # 정확도: 93.5%
```

응용
```python
wrong = total - correct
print(f"오답: {wrong}장 ({wrong / total:.1%})")   # 오답: 13장 (6.5%)
```

</details>

### 칸 맞추기
- 형식: `{값:정렬기호칸수}`

| 형식 | 뜻 | 결과 (`x = "DNA"`) |
|---|---|---|
| `{x:<8}` | 8칸, 왼쪽 정렬 | `[DNA     ]` |
| `{x:>8}` | 8칸, 오른쪽 정렬 | `[     DNA]` |
| `{x:^8}` | 8칸, 가운데 정렬 | `[  DNA   ]` |

```python
x = "DNA"
print(f"[{x:<8}]")   # [DNA     ]
print(f"[{x:>8}]")   # [     DNA]
print(f"[{x:^8}]")   # [  DNA   ]
```

### 정렬과 소수점 자릿수를 함께 쓰기
- 형식: `{값:>8.1f}` → 8칸, 오른쪽 정렬, 소수점 1자리

**예제: 활력 징후 기록표**
```python
heart_rate, temperature, spo2 = 72, 36.85, 98

print(f"{'HR':<6}{heart_rate:>8.1f}")
print(f"{'Temp':<6}{temperature:>8.2f}")
print(f"{'SpO2':<6}{spo2:>8.1f}")
```

실행 결과
```text
HR        72.0
Temp     36.85
SpO2      98.0
```

- 한글은 영문보다 넓게 보여서 칸이 어긋날 수 있음

### format() 함수
- f-string 이전에 쓰던 방식, 다른 사람의 코드에서 자주 보임
- `{}` 자리에 `format()` 괄호 안의 값이 순서대로 들어감

```python
print("검체 {}의 DNA 농도: {:.2f} ng/µL".format("S-07", 52.348))
# 검체 S-07의 DNA 농도: 52.35 ng/µL
```

### 문자열 메서드
- **메서드(method):** 문자열 뒤에 점(`.`)을 찍고 쓰는 함수 → "문자열이 할 수 있는 동작"
- 형태: `문자열.메서드()`

| 메서드 | 하는 일 | 예시 | 결과 |
|---|---|---|---|
| `replace(a, b)` | a를 b로 바꾸기 | `"ATGC".replace("T", "U")` | `"AUGC"` (DNA → RNA) |
| `split(구분자)` | 구분자로 쪼개기 | `"HR,72,bpm".split(",")` | `['HR', '72', 'bpm']` |
| `find(a)` | a의 위치 찾기 | `"CCATGG".find("ATG")` | `2` |
| `count(a)` | a가 나오는 횟수 | `"ATGCGT".count("G")` | `2` |
| `구분자.join(목록)` | 목록을 이어 붙이기 | `"_".join(["MRI", "brain", "01"])` | `"MRI_brain_01"` |

- 메서드는 **원본을 바꾸지 않음** → 결과를 변수에 다시 넣어야 반영됨

### startswith(), endswith()
- `startswith(a)`: a로 시작하는지 확인
- `endswith(a)`: a로 끝나는지 확인

```python
filename = "XR_hand_0105.png"
print(filename.startswith("XR"))    # True   ← X-ray 영상인지
print(filename.endswith(".dcm"))    # False  ← DICOM 파일이 아님
```

- **DICOM:** 의료 영상의 표준 파일 형식(확장자 `.dcm`), 영상과 함께 환자 정보와 촬영 조건이 담겨 있음

### upper(), lower()
- `upper()`: 모두 대문자로, `lower()`: 모두 소문자로
- 사람마다 다르게 입력한 진단명이나 유전자 이름을 통일해서 비교할 때 유용

```python
g1 = "brca1"
g2 = "BRCA1"
print(g1 == g2)                   # False
print(g1.upper() == g2.upper())   # True
print("atgc".upper())             # ATGC
```

### strip()
- 문자열 양쪽의 공백과 줄바꿈 제거

```python
sample_id = "  S-07 "

sample_id.strip()               # 결과를 저장하지 않음
print(f"[{sample_id}]")         # [  S-07 ]  ← 그대로

sample_id = sample_id.strip()   # 다시 할당
print(f"[{sample_id}]")         # [S-07]
```

**문제 10.** `"  Diabetes "`와 `"DIABETES"`가 같은 진단명인지 메서드를 사용해 비교하기
- **응용:** `"Type 2 DIABETES"`에 `diabetes`가 들어 있는지 대소문자와 상관없이 확인하기

<details>
<summary>정답 보기</summary>

```python
a = "  Diabetes "
b = "DIABETES"
print(a.strip().lower() == b.strip().lower())   # True
```

응용
```python
record = "Type 2 DIABETES"
print("diabetes" in record.lower())   # True
```

</details>

---

# type()으로 자료형 확인
- `type()`: 값이나 변수의 자료형을 알려 주는 함수

```python
cell_count = 1200
blood_ph = 7.4
gene = "BRCA1"
is_positive = False

print(type(cell_count))    # <class 'int'>
print(type(blood_ph))      # <class 'float'>
print(type(gene))          # <class 'str'>
print(type(is_positive))   # <class 'bool'>
```

- **주의:** `1200`은 숫자, `"1200"`은 문자열

**예제: 의료 영상의 픽셀 값 변환**
- 영상 원본의 픽셀 값은 보통 0~255 사이의 `int`
- AI 모델에 넣을 때는 0.0~1.0 사이의 `float`로 바꾸는 경우가 많음 → 더 안정적으로 학습하기 위함

```python
pixel = 204
normalized = pixel / 255
print(normalized)         # 0.8
print(type(pixel))        # <class 'int'>
print(type(normalized))   # <class 'float'>
```

**문제 11.** 다음 값의 자료형을 예상한 뒤 `type()`으로 확인하기: `98`, `"98"`, `98.0`, `98 / 2`
- **응용:** `98 + 98.0`과 `"98" + "98"`의 결과를 예상한 뒤 확인하기

<details>
<summary>정답 보기</summary>

```python
print(type(98))       # <class 'int'>
print(type("98"))     # <class 'str'>
print(type(98.0))     # <class 'float'>
print(type(98 / 2))   # <class 'float'>  ← 나누기 결과는 항상 float
```

응용
```python
print(98 + 98.0)     # 196.0  ← int + float = float
print("98" + "98")   # 9898   ← 문자열은 이어 붙음
```

</details>

---

# 종합 문제: 환자 검사 결과지 만들기

아래 데이터로 실행 결과와 같은 결과지를 출력하기

```python
raw_id = "  p0001 "
filename = "CT_chest_0001.dcm"
weight = "70"
height = "1.75"
prob = 0.9372
```

실행 결과
```text
====================
환자 ID: P0001
검사 종류: CT
DICOM 파일: True
BMI: 22.9
폐렴 확률: 93.7%
====================
```

<details>
<summary>정답 보기</summary>

```python
patient_id = raw_id.strip().upper()           # 공백 제거 후 대문자로
exam = filename[:2]                           # 앞에서 2글자
is_dicom = filename.endswith(".dcm")          # 확장자 확인
bmi = float(weight) / float(height) ** 2      # 문자열을 숫자로 바꿔 계산

print("=" * 20)
print(f"환자 ID: {patient_id}")
print(f"검사 종류: {exam}")
print(f"DICOM 파일: {is_dicom}")
print(f"BMI: {bmi:.1f}")
print(f"폐렴 확률: {prob:.1%}")
print("=" * 20)
```

</details>
