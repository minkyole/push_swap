# push_swap

> 42 Seoul · 스택 두 개와 제한된 명령으로 정렬하기 (C)

스택 A의 정수들을 스택 B와 아래 11가지 명령만 써서 **가장 적은 명령 수**로 정렬합니다.

| 명령 | 동작 |
|---|---|
| `sa` `sb` `ss` | 맨 위 두 원소 교환 |
| `pa` `pb` | 다른 스택 맨 위로 옮기기 |
| `ra` `rb` `rr` | 위로 회전 |
| `rra` `rrb` `rrr` | 아래로 회전 |

## 알고리즘

- **원소 5개 이하**: 2·3·4·5개 경우를 각각 최소 명령으로 직접 정렬 (`sort_two` ~ `sort_five`)
- **그 이상**: 피벗 2개로 구간을 3개로 나누는 **퀵 정렬**을 스택 A와 B를 오가며 재귀적으로 수행
- **명령 최적화**: 생성한 명령 리스트를 후처리해서 합칠 수 있는 명령을 `ss` / `rr` / `rrr`로 합침

## 빌드 및 실행

```bash
make
./push_swap 3 2 5 1 4

# 명령 수 확인
./push_swap 3 2 5 1 4 | wc -l

# Bonus: checker로 결과 검증
make bonus
ARG="3 2 5 1 4"; ./push_swap $ARG | ./checker $ARG   # OK / KO
```

## 구조

| 파일 | 역할 |
|---|---|
| `main.c`, `push_swap_util.c` | 입력 파싱과 중복·범위 검사 |
| `list*.c` | 스택용 이중 연결 리스트 |
| `command*.c` | 스택 명령 구현 |
| `sort_two.c` ~ `sort_five*.c` | 원소 5개 이하 정렬 |
| `quick_sort*.c` | 피벗 2개 퀵 정렬 (분할, 복원, 크기별 처리) |
| `list_command*.c` | 명령 리스트 최적화 (`ss`, `rr`, `rrr`) |
| `checker*_bonus.c` | Bonus: checker 프로그램 |
