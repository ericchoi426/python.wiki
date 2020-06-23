


==================================================================

1번 문제 : encrypt phrase 질문

 

예)  input = "abcdqosrtoooooopq", phrase = "abopcdqtrs"

 

phrase 인덱스 a : 0 b :1 o:2 p:3 c:4 d:5 q:6 t:7 r:8 s:9

 

input을 phrase 인덱스로 표현

"abcdqosrtoooooopq" ==> 01456298722222236

 

 

2번문제: 평균값

 

score [[50,5],[20,3],[80,10],[100,2]] ==> [ 점수, 사람수]

level [ [ 2,8],[8,13]] ==> [ 낮은 등수, 높은 등수 ] [2,8] 2등부터 8등까지

 

 

score와 level을 입력 받아서 각 레벨별 평균 점수 구하고, 소수점 반올림

 

즉 [ 2,8] 벨이면 2등부터 8등까지 점수 평균 구하기

 

 

3번문제: 숫자 영어로 표현

 

1 : one

2: two

3: three

4: four

........

10: ten

11: eleven

........

19:nineteen

 

예) 45 ==>fourfive, 273==>twoseventhree

단 1이 맨 마직막이 아니면 두자리로 인식하고 맨 마지막이면 한자리 인식

 

51271 ==> 5/12/7/1 ==> fivetwelvesevenone

 

입력 : left, right offset 주어짐

 

left = 11, right = 16, offset = 234

 

234 ==> 2/3/4 twothreefour

235 ==> 2/3/5 twothreefive 식으로 증가함 따라서 최대 offset인

16값이 나올때까지 숫자를 영어로 변경해야함

즉 위의 경우 234만으로 16번째 인덱스가 안나오니까 다음 숫자를

영어로 만들어 이어 붙임

twothreefour + twothreefive ==> twothreefourtwothreefive

 

offset 시작숫자 즉 234 , 235, 236으로 증가되고

이를 순차적으로 영어로 표현하고 그중 시작 인덱스가 left값(11),

끝 인덱스가 right(16)인 값을 추출함

twothreefourtwothreefive

==> (11 ~ 16) : rtwoth

 

 


 


 

4번문제: 가장 큰 호수 작은 호수 계산

 

nxm matrix 를 입력 받는데, 각 셀은 땅과 물로 표시됨,

상,하,좌, 우 모두 땅으로 둘러싸인 물은 호수로 표현됨

 

주어진 matrix에서 최대 호수의 크기와 최소 호수의 크기를 구하라,

[ max_size,min_size]로 나타내고 단 호수가 없으면 [ -1,-1] 를 리턴하라

 
