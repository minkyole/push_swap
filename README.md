<div align="center">

# 🔀 push_swap

**스택 두 개, 명령 11개로 가장 적게 정렬하기**

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![Algorithm](https://img.shields.io/badge/Algorithm-Quick_Sort-F7B93E?style=for-the-badge)
![42 Seoul](https://img.shields.io/badge/42_Seoul-000000?style=for-the-badge&logo=42&logoColor=white)

</div>

---

## 📖 소개

스택 A에 들어온 정수를 스택 B와 아래 명령만 써서 오름차순으로 정렬합니다.
목표는 **명령 수를 최소로** 만드는 것입니다.

| 종류 | 명령 | 동작 |
|---|---|---|
| 🔄 Swap | `sa` `sb` `ss` | 맨 위 두 원소 교환 |
| ➡️ Push | `pa` `pb` | 다른 스택 맨 위로 옮기기 |
| ⬆️ Rotate | `ra` `rb` `rr` | 맨 위 원소를 맨 아래로 |
| ⬇️ Reverse | `rra` `rrb` `rrr` | 맨 아래 원소를 맨 위로 |

## 🧠 알고리즘

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[입력 파싱 ·<br/>중복 · 범위<br/>검사] --> B{원소 개수}
    B -- 5개 이하 --> C[경우별 최소<br/>명령 정렬<br/>sort_two ~<br/>sort_five]
    B -- 6개 이상 --> D[피벗 2개로<br/>3구간 분할]
    D --> E[구간을 A와 B로<br/>나눠 보내기]
    E --> F[각 구간을<br/>재귀적으로 퀵<br/>정렬]
    F --> G[작은 구간은<br/>직접 정렬]
    C --> H[명령 리스트<br/>최적화<br/>sa+sb→ss,<br/>ra+rb→rr,<br/>rra+rrb→rrr]
    G --> H
    H --> I[명령 출력]
```

- **피벗 2개 퀵 정렬**: 한 번 나눌 때 3구간(작은 값 · 중간 값 · 큰 값)으로 갈라서 재귀 깊이를 줄였습니다.
- **명령 후처리**: 명령을 바로 출력하지 않고 리스트에 모은 뒤, 합칠 수 있는 명령을 하나로 줄여서 출력합니다.

## 🚀 빌드 및 실행

```bash
make
./push_swap 3 2 5 1 4

# 명령 수 세기
./push_swap 3 2 5 1 4 | wc -l
```

### ✅ Bonus: checker

```bash
make bonus
ARG="3 2 5 1 4"; ./push_swap $ARG | ./checker $ARG    # OK / KO
```

## 🗂️ 구조

<details>
<summary><b>파일별 역할 보기</b></summary>

| 파일 | 역할 |
|---|---|
| `main.c`, `push_swap_util.c` | 입력 파싱과 검사 |
| `list*.c` | 스택용 이중 연결 리스트 |
| `command*.c` | 스택 명령 구현 |
| `sort_two.c` ~ `sort_five*.c` | 원소 5개 이하 정렬 |
| `quick_sort*.c` | 피벗 2개 퀵 정렬 (분할 · 복원 · 크기별 처리) |
| `list_command*.c` | 명령 리스트 최적화 |
| `checker*_bonus.c` | Bonus: checker |

</details>
