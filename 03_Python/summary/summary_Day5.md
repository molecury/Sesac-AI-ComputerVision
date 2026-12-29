# Python Day 5. 반복문 (Loops)


## 1. 반복문 — 반복 대상을 기준으로 선택 

| 구분 | while | for |
|---|---|---|
| 반복 기준 | 조건이 참인 동안 | 이터러블의 값을 하나씩 순회 |
| 종료 | 조건이 거짓 또는 break | 값 소진 또는 break |
| 활용 | 종료 시점이 조건에 따라 달라질 때 | 데이터 전체 순회, 정해진 횟수 반복 |

```python
i = 0                         # 초기화
while i < 3:                  # 조건
    print(i)
    i += 1                    # 상태 변화

for i in range(3):
    print(i)
# 둘 다 0, 1, 2 출력
```

- while: 초기값 → 조건 확인 → 실행 → 상태 변화 → 다시 조건 확인
- for: 다음 값 가져오기 → 실행 → 다시 다음 값 가져오기
- 유한한 리스트를 순회할 때는 for가 인덱스 관리 없이 간결하다.
- while의 종료 조건이 처음부터 거짓이면 한 번도 실행하지 않는다.
- 무한 루프 중단: Colab 실행 중지 버튼 / 터미널 Ctrl+C

## 2. 반복 흐름 제어 

| 문법 | 동작 | 사용 상황 |
|---|---|---|
| break | 현재 반복문 전체 종료 | 원하는 값 최초 발견 |
| continue | 현재 회차의 남은 코드 생략 | 불필요한 데이터 건너뛰기 |
| while True + break | 종료 조건을 블록 내부에서 판단 | 올바른 입력을 받을 때까지 반복 |

- 중첩 반복문에서 break와 continue는 가장 가까운 반복문에 적용된다.
- while에서 continue가 상태 갱신을 건너뛰면 무한 루프가 발생할 수 있다.

```python
values = [1, 2, 3]
i = 0
while i < len(values):
    value = values[i]
    i += 1
    if value % 2 == 0:
        continue
    print(value)            # 1, 3
```

## 3. 이터러블과 자료형별 순회 

이터러블(Iterable): for문에서 값을 하나씩 얻을 수 있는 객체.

| 자료형 | 꺼내는 값 | 코드 |
|---|---|---|
| list, tuple | 요소 | `for x in data:` |
| str | 문자 | `for ch in text:` |
| dict | 키 | `for key in data:` |
| dict.items() | 키와 값의 쌍 | `for key, value in data.items():` |
| set | 요소 (순서 보장 없음) | `for x in data:` |

- int, float, bool은 이터러블이 아님.
- range, enumerate, zip의 결과도 반복 가능.
- 튜플 등 여러 값으로 이루어진 요소는 순회하면서 언패킹할 수 있다.

```python
records = [("C01", 320), ("C02", 510)]
for compound, mw in records:
    print(compound, mw)
```

## 4. 반복문과 함께 사용하는 기능

| 목적 | 문법 | 꺼내는 값 |
|---|---|---|
| 일정 횟수 반복 | `range(3)` | 0, 1, 2 |
| 특정 간격으로 반복 | `range(2, 8, 2)` | 2, 4, 6 |
| 번호와 값 동시 순회 | `enumerate(data)` | (번호, 값) |
| 여러 데이터 동시 순회 | `zip(a, b)` | 같은 위치의 값들 |
| 딕셔너리 순회 | `data.items()` | (키, 값) |

- range(start, stop, step): stop 미포함, 음수 간격 가능. 결과는 리스트가 아닌 range 객체.
- enumerate(data, start=1): 번호를 1부터 부여. 실제 리스트 인덱스와 혼동하지 않기.
- zip: 기본적으로 가장 짧은 이터러블을 기준으로 종료. 데이터 길이와 대응 관계 확인.
- range, enumerate, zip은 호출 가능한 내장 타입(강의에서는 함수로 소개), items()는 딕셔너리 메서드.
- enumerate, zip은 list()로 변환하여 결과를 확인할 수 있다.

```python
ids = ["C01", "C02", "C03"]
weights = [180, 520, 320]

print(list(enumerate(ids, start=1)))
# [(1, 'C01'), (2, 'C02'), (3, 'C03')]

print(list(zip(ids, weights)))
# [('C01', 180), ('C02', 520), ('C03', 320)]
```

## 5. 반복문을 활용한 문제 해결 패턴 

### 5.1 데이터 집계·탐색·수집

| 해결하려는 문제 | 초기값 | 반복문 내부의 핵심 코드 |
|---|---|---|
| 합계 | total = 0 | total += x |
| 조건에 맞는 개수 | count = 0 | if 조건: count += 1 |
| 최댓값 탐색 | best = data[0] | if x > best: best = x |
| 전체 값 변환 | result = [] | result.append(변환값) |
| 조건에 맞는 값 추출 | result = [] | if 조건: result.append(x) |
| 최초 일치값 탐색 | 상황에 따라 설정 | if 조건: 처리 후 break |

- 누적 변수와 결과 리스트는 일반적으로 반복문 밖에서 초기화한다.
- 최댓값 패턴은 비어 있지 않은 자료를 전제로 한다. 음수만 있는 데이터에서는 0으로 초기화하면 오답이 될 수 있다.
- 단순 합계와 최댓값은 sum(), max()로 대체 가능.
- 직접 구현한 갱신 패턴은 최댓값과 관련된 ID도 함께 기억해야 할 때 활용할 수 있다.

#### 응용: 화합물 데이터의 조건별 집계와 최대값 탐색

```python
ids = ["C01", "C02", "C03", "C04"]
weights = [180, 520, 320, 410]
count = 0
selected = []
best_id = ids[0]
best_mw = weights[0]

for compound, mw in zip(ids, weights):
    if mw <= 500:
        count += 1
        selected.append(compound)
    if mw > best_mw:
        best_mw = mw
        best_id = compound

print(count, selected)       # 3 ['C01', 'C03', 'C04']
print(best_id, best_mw)       # C02 520
```

- 500은 문법 실습용 필터 기준이며 약물 적합성을 판정하는 기준으로 사용한 것이 아님.
- 이 코드에서 조건에 맞는 개수는 len(selected)로도 구할 수 있음.
- 최대 분자량은 전체 입력 데이터에서 탐색한 결과.

### 5.2 입력 검증과 시도 횟수 제한

```python
tries = 0
success = False

while tries < 3:
    value = int(input("1~10 사이 정수: "))
    tries += 1
    if 1 <= value <= 10:
        success = True
        break

if success:
    print(value)
else:
    print("입력 실패")
```

- 반복 + 조건 검사 + 횟수 집계 + 성공 여부(불리언 변수).
- input()의 반환값은 문자열이므로 숫자 연산 전 int(), float()로 변환.
- 이 예제는 정수로 변환 가능한 입력을 가정한다. 숫자가 아닌 입력에 대한 예외 처리는 실습 범위에서 제외.

## 6. 중첩 반복문 — 다차원 데이터 처리 

- 바깥 반복문이 한 번 실행될 때마다 안쪽 반복문이 처음부터 실행된다.
- 안쪽 반복 횟수가 일정하면 전체 실행 횟수 = 바깥 횟수 × 안쪽 횟수.
- 의료영상 등 중첩 리스트 형태의 데이터를 순회할 때 사용 가능.

```python
image = [[10, 20, 30],
         [40, 200, 50],
         [60, 70, 80]]
total = 0

for row in image:
    for pixel in row:
        total += pixel

print(total)     # 560
```

바깥 for는 행 3개, 안쪽 for는 각 행의 픽셀 3개를 순회하므로 총 9개 픽셀을 처리한다.

## 7. 컴프리헨션 — 반복문을 이용한 자료 생성

### 리스트 컴프리헨션

| 목적 | 문법 |
|---|---|
| 값 변환 | `[x * 2 for x in a]` |
| 필터링 | `[x for x in a if x > 0]` |
| 필터링 후 변환 | `[x * 2 for x in a if x > 0]` |
| 조건별 값 변환 | `[x if x > 0 else 0 for x in a]` |
| 문자열 정리 | `[s.strip().lower() for s in names]` |

```python
weights = [180, 520, 320, 410]

# 일반 for
selected = []
for mw in weights:
    if mw <= 500:
        selected.append(mw)

# 리스트 컴프리헨션
selected = [mw for mw in weights if mw <= 500]
# [180, 320, 410]
```

- 뒤쪽 if는 요소의 포함 여부를 결정(필터링).
- 앞쪽 if-else는 담을 값을 결정(조건별 변환).
- 짧고 명확한 경우 사용. 조건이나 처리 단계가 복잡하면 일반 for 사용.

### 자료형별 컴프리헨션

| 종류 | 문법 | 특징 |
|---|---|---|
| 리스트 | `[x for x in a]` | 순서 유지, 중복 허용 |
| 집합 | `{x for x in a}` | 중복 제거, 순서 보장 없음 |
| 딕셔너리 | `{k: v for k, v in zip(a, b)}` | 키와 값 매핑 |

```python
ids = ["C01", "C02", "C03"]
weights = [180, 520, 320]
weight_dict = {k: v for k, v in zip(ids, weights)}
filtered = {k: v for k, v in weight_dict.items() if v <= 500}
# {'C01': 180, 'C03': 320}
```

- Pythonic: 무조건 코드를 짧게 하는 것이 아니라 Python의 기능을 활용해서 읽기 쉽게 작성하는 것.

## 8. 제너레이터

- (식 for x in a)는 튜플 컴프리헨션이 아니라 제너레이터 표현식.
- 값을 한꺼번에 저장하지 않고 필요할 때 하나씩 생성.
- 소진된 제너레이터는 다시 순회해도 값을 얻을 수 없음.

```python
gen = (x * 2 for x in [1, 2, 3])
print(list(gen))    # [2, 4, 6]
print(list(gen))    # []
```

튜플이 필요하면 `tuple(x * 2 for x in [1, 2, 3])`로 생성할 수 있다.

## 9. 실수하기 쉬운 부분 — 복습 체크리스트

- [ ] while의 모든 반복 경로에서 종료 조건에 도달할 수 있는가?
- [ ] continue가 인덱스 갱신을 건너뛰지 않는가?
- [ ] range의 끝이 포함되지 않는다는 것을 고려했는가?
- [ ] 누적 변수와 결과 리스트를 반복문 밖에서 초기화했는가?
- [ ] dict를 순회할 때 키만 필요한지, 키와 값 모두 필요한지 판단했는가?
- [ ] zip으로 묶는 자료의 길이와 순서가 올바른가?
- [ ] 컴프리헨션의 필터링 if와 조건별 변환 if-else를 구분할 수 있는가?
- [ ] 소진된 제너레이터를 다시 사용하고 있지 않은가?

---

## 정리 기준 (학습용 메모)

- 반복문 선택 → 순회 대상 → 순회 도구 → 데이터 처리 패턴 → 다차원 처리 → 간결한 자료 생성 순서로 재배치.
- 강의의 여러 예제를 기능별 패턴으로 통합하고 대표 예제만 남김.
- 강의 설명에 더해 zip의 길이 차이, range의 객체 타입, 중첩 제어문의 적용 범위, 빈 자료의 최댓값, tuple() 변환 등 혼동 방지용 보충을 짧게 포함.
- 화합물 예제는 강의에서 다룬 문법만을 활용한 별도 응용 예시.
