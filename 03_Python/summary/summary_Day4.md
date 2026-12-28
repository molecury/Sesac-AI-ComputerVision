# Day 4. Python 조건문

- 학습 내용 : 불리언, 비교·논리 연산자, 객체 복사, 조건문
- 학습 목표 : 데이터를 비교하여 조건을 만들고, 조건에 따라 실행할 코드와 결과를 결정할 수 있음.
- 출처 : Python Day 4 · Python 조건문.pdf (1~44쪽)
- 정리 방식 : 핵심 개념 및 문법 → 실행 흐름 → 사용 기준 → 실습
- 의료·제약바이오 예제는 프로그래밍 연습용 가상 데이터 및 규칙이며, 실제 임상적 판단이나 신약 후보물질의 적합성을 판정하는 기준이 아님.

---

# 불리언(Boolean)

- 참(True)과 거짓(False)을 나타내는 자료형(bool)
- True, False의 첫 글자는 반드시 대문자로 작성함.
- 조건을 만족하는지 여부, 데이터 존재 여부, 분류 결과 등을 표현할 때 사용함.

## 비교 연산자(Comparison Operator)

- 두 값을 비교하여 True 또는 False를 반환함.

| 연산자 | 의미 | 예시 | 결과 |
|---|---|---|---|
| == | 같다 | 38 == 38 | True |
| != | 다르다 | 38 != 37 | True |
| > | 초과 | 38 > 38 | False |
| < | 미만 | 37 < 38 | True |
| >= | 이상 | 38 >= 38 | True |
| <= | 이하 | 38 <= 38 | True |

- = : 변수에 값을 대입
- == : 두 값이 같은지 비교
- 이상·이하는 경계값을 포함하고, 초과·미만은 경계값을 포함하지 않음.

```python
temp = 38.2
has_fever = temp >= 38.0

print(has_fever)        # True
print(type(has_fever))  # <class 'bool'>
```

비교 결과를 변수에 저장하고 이후 조건문에서 다시 사용할 수 있음.

### 범위 비교

```python
hb = 13.5
print(12.0 <= hb <= 16.0)              # True
print(12.0 <= hb and hb <= 16.0)       # True
```

- Python에서는 두 비교를 이어서 하나의 범위 조건으로 작성할 수 있음.
- 실습 예제에서는 환자 검사값, 실험 수치, 분자 물성 등이 설정한 범위 안에 있는지 확인하는 데 활용 가능함.

## 논리 연산자(Logical Operator)

- 여러 조건을 결합하거나 참·거짓을 반전함.

| A | B | A and B | A or B |
|---|---|---|---|
| True | True | True | True |
| True | False | False | True |
| False | True | False | True |
| False | False | False | False |

- and : 두 조건이 모두 참일 때 참
- or : 두 조건 중 하나 이상이 참일 때 참
- not : 참과 거짓을 반전 (not True → False, not False → True)
- 위 표는 A, B가 불리언 값일 때의 결과임. 다른 자료형도 조건에서 참·거짓으로 평가할 수 있음.

### 연산자 우선순위 및 실행 과정

- 비교 연산이 논리 연산보다 먼저 처리됨.
- 논리 연산자끼리는 not → and → or 순서로 우선순위가 높음.
- 복합 조건은 괄호를 사용하여 의도를 명확하게 표현할 수 있음.

```python
temp = 38.5
age = 70

print(temp >= 38.0 and age > 65)  # True
print(temp > 39 or age > 65)      # True
print(not temp >= 38.0)           # False
```

```text
temp >= 38.0 and age > 65
→ True and True
→ True

temp > 39 or age > 65
→ False or True
→ True

not temp >= 38.0
→ not True
→ False
```

## 불리언과 숫자 연산

- True는 산술 연산에서 1, False는 0처럼 계산됨.
- 만족하는 조건의 개수를 구할 때 활용 가능함.
- 비교식의 결과를 더하려면 각 비교식을 괄호로 감싸야 함.

```python
print(int(True))                       # 1
print(int(False))                      # 0
print(sum([True, False, True, True]))  # 3

temp = 38.5
age = 70
hb = 13.5

count = (temp >= 38.0) + (age > 65) + (hb < 12.0)
print(count)  # 2
```

## Truthy vs Falsy

- Truthy : 조건에서 참(True)으로 평가되는 값
- Falsy : 조건에서 거짓(False)으로 평가되는 값
- bool() : 전달한 값을 불리언으로 변환하는 내장 함수

| Falsy 예시 | Truthy 예시 |
|---|---|
| 0, 0.0 | 1, -1, 0.5 |
| "" (빈 문자열) | "abc", "0", "[]" |
| [], (), {}, set() | [0], (0,), {"id": 0} |
| None, False | True |

- 빈 자료구조와 빈 자료구조를 나타내는 문자열은 다름.
- 값이 들어 있는 리스트는 그 안의 값이 0이라도 참으로 평가됨.

```python
memo = ""
symptoms = ["기침", "발열"]

print(bool(memo))      # False
print(bool(symptoms))  # True
print(bool([0]))       # True
print(bool("[]"))      # True
```

조건문에는 비교식뿐 아니라 변수 자체를 사용할 수도 있음.

```python
if symptoms:
    print("증상 기록 있음")
```

symptoms가 빈 리스트가 아니므로 조건을 만족함. (p.24)

---

# 자료형 정리 및 객체 복사

## 가변 객체 vs 불변 객체

| 구분 | 불변 객체 | 가변 객체 |
|---|---|---|
| 자료형 | int, float, str, bool, tuple | list, dict, set |
| 내부 내용 직접 수정 | 불가능 | 가능 |
| 변수 재대입 | 가능 | 가능 |

- 변수는 객체를 가리키는 이름임.
- 단순 대입(=)은 객체를 새로 복사하는 동작이 아님.

```python
a = 10
b = a
b += 1

print(a)  # 10
print(b)  # 11
```

불변 객체인 정수 10 자체가 변경되지 않고, b가 11을 가리키게 됨.

## 단순 대입 vs 얕은 복사(Shallow Copy)

### 단순 대입

```python
original = ["A", "B", "C"]
backup = original
backup.append("D")

print(original)  # ['A', 'B', 'C', 'D']
print(backup)    # ['A', 'B', 'C', 'D']
```

```text
original ─┐
          ├──→ ["A", "B", "C", "D"]
backup   ─┘
```

- 두 변수가 동일한 리스트 객체를 가리키므로 한쪽에서 객체를 수정하면 다른 쪽에서도 수정된 내용을 확인하게 됨.

### 얕은 복사(copy)

```python
original = ["A", "B", "C"]
backup = original.copy()
backup.append("D")

print(original)  # ['A', 'B', 'C']
print(backup)    # ['A', 'B', 'C', 'D']
```

```text
original ──→ ["A", "B", "C"]
backup   ──→ ["A", "B", "C", "D"]
```

- copy() : 바깥쪽 자료구조를 새로 만드는 메서드
- 리스트, 딕셔너리, 집합에서 사용 가능
- 내부 원소를 참조하는 방식은 유지하므로 중첩된 가변 객체까지 독립적으로 복제하지는 않음.
- 문자열, 숫자로 구성된 단순 리스트나 딕셔너리를 수정할 경우에는 얕은 복사로 원본을 보존할 수 있음.

## 얕은 복사 vs 깊은 복사(Deep Copy)

```python
import copy

ward = [["김철수", 45], ["이영희", 32]]

shallow = ward.copy()
shallow[0][1] = 46
print(ward)  # [['김철수', 46], ['이영희', 32]]

deep = copy.deepcopy(ward)
deep[1][1] = 33
print(ward)  # [['김철수', 46], ['이영희', 32]]
print(deep)  # [['김철수', 46], ['이영희', 33]]
```

- 얕은 복사에서 내부 리스트를 수정하면 원본에도 영향을 줌.
- 깊은 복사는 중첩된 가변 객체도 재귀적으로 복사하여 예제의 원본과 복사본을 분리함.
- copy.deepcopy()는 copy 모듈에 있는 함수이므로 import copy가 필요함.

| 비교 기준 | b = a | b = a.copy() | b = copy.deepcopy(a) |
|---|---|---|---|
| 종류 | 단순 대입 | 얕은 복사 | 깊은 복사 |
| 바깥 객체 | 공유 | 별도 생성 | 별도 생성 |
| 중첩된 가변 객체 | 공유 | 공유 | 복사 |
| 사용 기준 | 동일 데이터 참조 | 한 겹의 자료구조 수정 | 중첩 데이터의 독립적인 수정 |

### 활용

- 의료영상 : 원본을 보존하면서 전처리 작업 수행
- 실험 데이터 : 조건을 변경한 복사본과 원본 데이터 비교
- 분자 데이터 : 중첩 리스트·딕셔너리로 구성된 레코드의 복사 및 수정

주의 : 위 복사 규칙은 Python 기본 자료형에 대한 설명임. 이후 사용하는 영상·과학계산 라이브러리의 복사 방식은 해당 자료형에 맞게 확인할 필요가 있음.

---

# 제어문(Control Statement)

- 제어문 : 조건에 따라 실행할 코드의 흐름을 결정하거나 작업을 반복하는 문법

| 구분 | 키워드 | 기능 |
|---|---|---|
| 조건문 | if | 조건에 따라 코드 실행 |
| 반복문 | while | 조건에 따라 반복 |
| 반복문 | for | 원소를 순회하며 반복 |

이번 강의에서는 조건문을 학습함.

# 조건문(Conditional Statement)

## if문

- 조건이 참이면 해당 블록을 실행하고, 거짓이면 건너뜀.

```python
temp = 38.4

if temp >= 38.0:
    print("기준값 이상")

print("측정 완료")
```

- temp가 38.4이면 두 문장이 출력됨.
- temp가 36.5이면 조건을 만족하지 않으므로 "측정 완료"만 출력됨.

### 기본 문법 및 작성 규칙

```text
if 조건:
    조건이 참일 때 실행할 코드
```

- if 뒤에 참·거짓을 판단할 조건 작성
- 문장 끝에 콜론(:) 작성
- 조건이 참일 때 실행할 코드는 들여쓰기
- 같은 블록의 들여쓰기 깊이는 일치해야 함. (스페이스 4칸 권장)
- 들여쓰기된 코드가 if문에 소속되고, 들여쓰기하지 않은 다음 코드는 조건과 관계없이 실행됨.

| 자주 하는 실수 | 원인 |
|---|---|
| 콜론 누락 | SyntaxError |
| 들여쓰기 누락 또는 불일치 | IndentationError |
| 비교 조건에 = 사용 | SyntaxError, ==로 비교해야 함. |

## if-else문

- 조건의 참·거짓에 따라 두 가지 실행 경로 중 하나를 선택함.
- else 뒤에는 조건을 작성하지 않음.

```python
temp = 37.5

if temp >= 38.0:
    message = "기준값 이상"
else:
    message = "기준값 미만"

print(message)  # 기준값 미만
```

### 기본값 설정 후 조건에 따라 변경

```python
temp = 37.5
message = "기준값 미만"

if temp >= 38.0:
    message = "기준값 이상"

print(message)  # 기준값 미만
```

- 기본값을 미리 지정하면 조건이 참인 경우에만 값을 변경할 수 있음.
- 두 코드가 같은 결과를 만드는 것은 기본값이 else에 해당하는 값이기 때문임.

## if-elif-else문

- 여러 조건 중 하나를 선택할 때 사용함.
- 위에서부터 순서대로 조건을 검사하며, 최초로 참인 조건의 블록을 실행함.
- 이후 조건은 평가하지 않음.
- 모든 조건을 만족하지 않으면 else 블록이 실행됨.

```python
score = 85

if score >= 90:
    grade = "A"
elif score >= 80:
    grade = "B"
else:
    grade = "C"

print(grade)  # B
```

| score | score >= 90 | score >= 80 | 최종 등급 |
|---:|---|---|---|
| 95 | True | 평가 안 함 | A |
| 85 | False | True | B |
| 70 | False | False | C |
| 90 | True | 평가 안 함 | A |
| 80 | False | True | B |

### 조건의 배치 순서

- 조건이 겹칠 때 좁은 범위를 먼저 검사해야 의도한 분류 결과가 나올 수 있음.

```python
score = 95

# 잘못된 분류 순서의 예
if score >= 80:
    grade = "B"
elif score >= 90:
    grade = "A"
else:
    grade = "C"

print(grade)  # B (의도와 다른 결과)
```

95는 첫 번째 조건도 만족하므로 아래의 조건까지 진행하지 않음.

### elif에서 범위 생략

```python
score = 85

if score >= 90:
    grade = "A"
elif 80 <= score < 90:
    grade = "B"
else:
    grade = "C"
```

- 위 예제의 elif에 도달한 시점에는 score < 90임이 확인된 상태임.
- 따라서 elif score >= 80: 으로 작성해도 결과가 같음.
- 이전 조건에서 해당 범위가 배제되었다는 전제가 필요함.

## 독립적인 if문 vs if-elif문
```python
score = 95

# 독립적인 if문 : 각 조건을 모두 검사
if score >= 90:
    print("A")
if score >= 80:
    print("B")
if score >= 70:
    print("C")

# if-elif문 : 최초로 참인 조건만 실행
if score >= 90:
    print("A")
elif score >= 80:
    print("B")
elif score >= 70:
    print("C")
```

| 구분 | 독립적인 if문 | if-elif문 |
|---|---|---|
| 검사 방식 | 각 조건을 별도로 검사 | 위에서부터 순서대로 검사 |
| 실행 블록 | 여러 개 가능 | 최대 하나 |
| 예제 출력 | A, B, C | A |
| 사용 기준 | 여러 조건의 충족 여부를 각각 확인 | 하나의 범주로 분류 |

## 논리 연산자를 활용한 조건문

- 복수의 조건을 and, or, not으로 결합하여 if문에 사용할 수 있음.

```python
age = 16
has_guardian = False

if age < 19 and not has_guardian:
    print("보호자 관련 확인 필요")
```

이는 과제의 가상 접수 규칙임.

## 중첩 조건문(Nested if)

- if문 내부에 다른 if문이 포함된 구조
- 바깥쪽 조건이 참인 경우에만 안쪽 조건을 추가로 검사함.
- 들여쓰기로 각 if, elif, else의 소속을 구분함.

```python
exam = "CT"
radiation_exams = ["CT", "흉부 X-ray"]
has_note = True

if exam in radiation_exams:
    if has_note:
        result = "검사 메모 확인"
    else:
        result = "방사선 검사 항목"
else:
    result = "기타 검사 항목"

print(result)  # 검사 메모 확인
```

### 중첩 if문 vs and

```python
# 두 조건이 모두 참인지 확인만 하는 경우
if exam in radiation_exams and has_note:
    result = "검사 메모 확인"
```

- 두 조건이 모두 참일 때만 하나의 작업을 수행하려면 and로 결합 가능함.
- 중첩 if문의 나머지 분기까지 같은 결과를 내려면 elif 및 else도 작성해야 함.

```python
if exam in radiation_exams and has_note:
    result = "검사 메모 확인"
elif exam in radiation_exams:
    result = "방사선 검사 항목"
else:
    result = "기타 검사 항목"
```

단순히 중첩을 and로 바꾸는 것보다 각 조건 조합의 결과가 동일한지를 먼저 확인하는 것이 중요함.

## in / not in을 활용한 조건문

- in : 원소가 포함되어 있는지 확인
- not in : 원소가 포함되어 있지 않은지 확인
- 리스트, 집합 등에서 특정 값의 존재 여부 판단에 활용함. 딕셔너리에서는 키를 확인함.

```python
measured_items = {"체온", "혈압"}
item = "맥박"

if item not in measured_items:
    print(f"{item} 기록 없음")  # 맥박 기록 없음
```

### 자주 하는 실수 : or의 양쪽 비교식 생략

```python
complaint = "복통"

# 잘못된 조건
if complaint == "흉통" or "호흡곤란":
    print("조건 충족")  # 의도와 달리 출력됨.
```

- complaint == "흉통" → False
- "호흡곤란" → 비어 있지 않은 문자열이므로 Truthy
- 따라서 전체 조건이 참으로 평가됨.

```python
# 방법 1 : 각각 완성된 비교식 작성
if complaint == "흉통" or complaint == "호흡곤란":
    print("조건 충족")

# 방법 2 : in 연산자로 목록과 비교
if complaint in ["흉통", "호흡곤란"]:
    print("조건 충족")
```

여러 값 중 하나와 일치하는지 검사할 때는 in으로 간결하게 작성할 수 있음.

## 조건부 표현식(Conditional Expression, 한 줄 if)

- 조건에 따라 두 값 중 하나를 선택하는 표현식
- 삼항 조건식이라고도 함.

```text
값1 if 조건 else 값2
```

```python
temp = 38.2
status = "기준값 이상" if temp >= 38.0 else "기준값 미만"

print(status)  # 기준값 이상
```

위 코드는 다음 조건문과 같은 값을 저장함.

```python
if temp >= 38.0:
    status = "기준값 이상"
else:
    status = "기준값 미만"
```

- 간단한 두 값의 선택에는 조건부 표현식이 적합함.
- 실행할 코드가 여러 줄이거나 판단 구조가 복잡하면 일반 조건문이 가독성 측면에서 적합함.

---

# AI 응용 : 기준값(Threshold)

- 모델의 예측 점수나 확률을 기준값과 비교해 분류에 사용함.
- 동일한 예측 점수라도 기준값을 바꾸면 분류 결과가 달라짐.

```python
prob = 0.42

threshold = 0.5
result = "양성 분류" if prob >= threshold else "음성 분류"
print(result)  # 음성 분류

threshold = 0.4
result = "양성 분류" if prob >= threshold else "음성 분류"
print(result)  # 양성 분류
```

| 모델 점수 | Threshold | prob >= threshold | 예측 분류 |
|---:|---:|---|---|
| 0.42 | 0.5 | False | 음성 |
| 0.42 | 0.4 | True | 양성 |
| 0.50 | 0.5 | True | 양성 |

- 이 방식에서는 threshold를 낮추면 양성으로 분류되는 데이터가 늘어나거나 같을 수 있음.
- 실제 적절한 분류 기준은 예측 성능과 연구 목적을 고려해 결정해야 함.
- 조건문은 모델 자체를 학습하는 코드가 아니라, 이미 주어진 예측값을 기준에 따라 분류하는 코드임.

---