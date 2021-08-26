## Dynamic Programming (DP) : 동적 계획법
하나의 문제를 단 한 번만 풀도록 하는 알고리즘

---

### 다이나믹 프로그래밍을 사용할 수 있는 조건
1. 최적 부분 구조 (Optimal Substructure)  
- 큰 문제를 작은 문제로 나눌 수 있고, 작은 문제의 답을 모아서 큰 문제를 해결할 수 있다.
2. 중복되는 부분 문제 (Overlapping Subproblem)   
- 어떠한 문제를 해결하기 위해서는 동일한 작은 문제가 반복적으로 호출되어, **동일한 작은 문제를 반복적으로 해결**해야 한다.

### 메모이제이션 (Memoization)
이미 계산된 결과(작은 문제)는 별도의 메모리 영역에 저장하여 다시 계산하지 않도록 함

### 구현 방법
1. 탑다운 (하향식)

2. 보텀업 (상향식)

---
### Reference
[Youtube : 22강 - 다이나믹 프로그래밍](https://www.youtube.com/watch?v=FmXZG7D8nS4)  
[Youtube : 6. 다이나믹 프로그래밍](https://www.youtube.com/watch?v=5Lu34WIx2Us)

작성자 : leemik3