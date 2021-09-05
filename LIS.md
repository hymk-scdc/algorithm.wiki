## LIS (Longest Increasing Subsequence) Algorithm: 최장 증가 부분 수열 알고리즘

D[i] = array[i]를 마지막 원소로 가지는 부분 수열의 최대 길이
D[i] = max(D[i], D[j]+1) if array[j] < array[i]


![image](https://user-images.githubusercontent.com/57309696/132112874-3fec218e-a83c-4366-9d03-75231883316e.png)


---
### Reference
[Youtube : 유튜브 ™ 를위한 애드 블록 에 의해 청소 Share
(이코테 2021 강의 몰아보기) 6. 다이나믹 프로그래밍, 1:05:00 경](https://www.youtube.com/watch?v=5Lu34WIx2Us)