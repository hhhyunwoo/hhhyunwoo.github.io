---
layout: "post"
title: "<SWEA알고리즘> 4012번 \"요리사\""
date: "2020-04-29 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-95/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/95"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<p> </p>
<hr/>
<p><span><span><span>두 명의 손님에게 음식을 제공하려고 한다.</span></span></span></p>
<p><span><span><span>두 명의 손님은 식성이 비슷하기 때문에,<span> </span></span></span><span><span>최대한 비슷한 맛의 음식을 만들어 내야 한다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>N</span></span><span><span>개의 식재료가 있다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>식재료들을 각각 N / 2</span></span><span><span>개씩 나누어 두 개의 요리를 하려고 한다</span></span><span><span>. (N</span></span><span><span>은 짝수이다</span></span><span><span>.)</span></span></span></p>
<p><span><span><span>이때,<span> </span></span></span><span><span>각각의 음식을</span></span><span><span><span> </span>A</span></span><span><span>음식</span></span><span><span>, B</span></span><span><span>음식이라고 하자</span></span><span><span>.</span></span></span></p>
<p><span><span><span>비슷한 맛의 음식을 만들기 위해서는 A</span></span><span><span>음식과</span></span><span><span><span> </span>B</span></span><span><span>음식의 맛의 차이가 최소가 되도록 재료를 배분해야 한다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>음식의 맛은 음식을 구성하는 식재료들의 조합에 따라 다르게 된다.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><span><span><span>식재료 i</span></span><span><span>는 식재료</span></span><span><span><span> </span>j</span></span><span><span>와 같이 요리하게 되면 궁합이 잘 맞아 시너지<span> </span></span></span><span><span>Sij</span></span><span><span>가 발생한다</span></span><span><span>. (1 ≤ i ≤ N, 1 ≤ j ≤ N, i ≠ j)</span></span></span></p>
<p><span><span><span>각 음식의 맛은 음식을 구성하는 식재료들로부터 발생하는 시너지 Sij</span></span><span><span>들의 합이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><b><span><span><span>식재료 i</span></span><span><span>를 식재료</span></span><span><span><span> </span>j</span></span><span><span>와 같이 요리하게 되면 발생하는 시너지</span></span><span><span><span> </span>Sij</span></span><span><span>의 정보가 주어지고</span></span><span><span>,<span> </span></span></span><span><span>가지고 있는 식재료를 이용해<span> </span></span></span><span><span>A</span></span><span><span>음식과</span></span><span><span><span> </span>B</span></span><span><span>음식을 만들 때</span></span><span><span>,<span> </span></span></span><span><span>두 음식 간의 맛의 차이가 최소가 되는 경우를 찾고 그 최솟값을 정답으로 출력하는 프로그램을 작성하라</span></span><span><span>.</span></span></span></b></p>
<p><span><span><span> </span></span></span></p>
<p><b><span><span><span>[</span></span><span><span>예시</span></span><span><span>]</span></span></span></b></p>
<p><span><span><span>N = 4</span></span><span><span>인 예를 생각해보자</span></span><span><span>.<span> </span></span></span><span><span>시너지</span></span><span><span><span> </span>Sij</span></span><span><span>는</span></span><span><span><span> </span>[Table 1]</span></span><span><span>과 같이 주어진다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>(</span></span><span><span>세로축으로</span></span><span><span><span> </span>i</span></span><span><span>번째 위치에 있고 가로축으로</span></span><span><span><span> </span>j</span></span><span><span>번째 위치에 있는 값이</span></span><span><span><span> </span>Sij</span></span><span><span>이다</span></span><span><span>.)</span></span></span><br/><br/>                                       <span> </span></p>
<p><figure><span><img alt="&lt;SWEA알고리즘&gt; 4012번 &quot;요리사&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/435c327d51d554629f08a36f.png"/></span></figure>
</p>
<p><br/>                                                                     <b><span> </span>[Table 1]</b><br/><br/> </p>
<p><span><span><span>식재료 1</span></span><span><span>과 식재료</span></span><span><span><span> </span>2</span></span><span><span>를</span></span><span><span><span> </span>A</span></span><span><span>음식으로 만들고 식재료<span> </span></span></span><span><span>3</span></span><span><span>과 식재료</span></span><span><span><span> </span>4</span></span><span><span>를</span></span><span><span><span> </span>B</span></span><span><span>음식으로 만드는 경우를 생각하자</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><span><span><span>1)<span> </span></span></span><span><span>식재료</span></span><span><span><span> </span>1</span></span><span><span>을 식재료</span></span><span><span><span> </span>2</span></span><span><span>와 같이 요리했을 때 발생하는 시너지</span></span><span><span><span> </span>S12</span></span><span><span>는</span></span><span><span><span> </span>5</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>2)<span> </span></span></span><span><span>식재료</span></span><span><span><span> </span>2</span></span><span><span>를 식재료</span></span><span><span><span> </span>1</span></span><span><span>과 같이 요리했을 때 발생하는 시너지</span></span><span><span><span> </span>S21</span></span><span><span>는</span></span><span><span><span> </span>4</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>3) A</span></span><span><span>음식의 맛은</span></span><span><span><span> </span>5 + 4 = 9</span></span><span><span>가 된다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>4)<span> </span></span></span><span><span>식재료</span></span><span><span><span> </span>3</span></span><span><span>을 식재료</span></span><span><span><span> </span>4</span></span><span><span>와 같이 요리했을 때 발생하는 시너지</span></span><span><span><span> </span>S34</span></span><span><span>는</span></span><span><span><span> </span>3</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>5)<span> </span></span></span><span><span>식재료</span></span><span><span><span> </span>4</span></span><span><span>를 식재료</span></span><span><span><span> </span>3</span></span><span><span>과 같이 요리했을 때 발생하는 시너지</span></span><span><span><span> </span>S43</span></span><span><span>은</span></span><span><span><span> </span>3</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>6) B</span></span><span><span>음식의 맛은<span> </span></span></span><span><span>3 + 3 = 6</span></span><span><span>이 된다</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><span><span><span>따라서,<span> </span></span></span><span><span>두 음식 간의 맛의 차이는<span> </span></span></span><span><span>|9 – 6| = 3</span></span><span><span>이 된다</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><span><span><span>식재료 2</span></span><span><span>와 식재료</span></span><span><span><span> </span>4</span></span><span><span>를</span></span><span><span><span> </span>A</span></span><span><span>음식으로 만들고 식재료</span></span><span><span><span> </span>1</span></span><span><span>과 식재료</span></span><span><span><span> </span>3</span></span><span><span>을</span></span><span><span><span> </span>B</span></span><span><span>음식으로 만드는 경우를 생각하자</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><span><span><span>7)<span> </span></span></span><span><span>식재료</span></span><span><span><span> </span>2</span></span><span><span>를 식재료</span></span><span><span><span> </span>4</span></span><span><span>와 같이 요리했을 때 발생하는 시너지</span></span><span><span><span> </span>S24</span></span><span><span>는</span></span><span><span><span> </span>1</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>8)<span> </span></span></span><span><span>식재료</span></span><span><span><span> </span>4</span></span><span><span>를 식재료</span></span><span><span><span> </span>2</span></span><span><span>와 같이 요리했을 때 발생하는 시너지</span></span><span><span><span> </span>S42</span></span><span><span>는</span></span><span><span><span> </span>2</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>9) A</span></span><span><span>음식의 전력은</span></span><span><span><span> </span>1 + 2 = 3</span></span><span><span>이 된다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>10)<span> </span></span></span><span><span>식재료</span></span><span><span><span> </span>1</span></span><span><span>을 식재료</span></span><span><span><span> </span>3</span></span><span><span>과 같이 요리했을 때 발생하는 시너지</span></span><span><span><span> </span>S13</span></span><span><span>은</span></span><span><span><span> </span>3</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>11)<span> </span></span></span><span><span>식재료</span></span><span><span><span> </span>3</span></span><span><span>과 식재료</span></span><span><span><span> </span>1</span></span><span><span>을 같이 요리했을 때 발생하는 시너지</span></span><span><span><span> </span>S31</span></span><span><span>은</span></span><span><span><span> </span>2</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>12) B</span></span><span><span>음식의 맛은</span></span><span><span><span> </span>3 + 2 = 5</span></span><span><span>가 된다</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><span><span><span>따라서,<span> </span></span></span><span><span>두 음식간의 맛의 차이는<span> </span></span></span><span><span>|3 – 5| = 2</span></span><span><span>가 된다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>이 경우가 A</span></span><span><span>음식과</span></span><span><span><span> </span>B</span></span><span><span>음식 간의 맛의 차이가 최소인 경우이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>다른 경우에서는 맛의 차이가 2</span></span><span><span>보다 작을 수 없다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>따라서,<span> </span></span></span><span><span>본 예의 정답은</span></span><span><span><span> </span>2</span></span><span><span>가 된다</span></span><span><span>.</span></span></span></p>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>Input</b></h4>
<p> </p>
<hr/>
<p><br/><span><span><span>입력의 맨 첫 줄에는 총 테스트 케이스의 개수 T</span></span><span><span>가 주어지고</span></span><span><span>,</span></span></span></p>
<p><span><span><span>그 다음 줄부터 T</span></span><span><span>개의 테스트 케이스가 주어진다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>각 테스트 케이스의 첫 번째 줄에는 식재료의 수 N</span></span><span><span>이 주어진다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>다음 N</span></span><span><span>개의 줄에는<span> </span></span></span><span><span>N * N</span></span><span><span>개의 시너지</span></span><span><span><span> </span>Sij</span></span><span><span>값들이 주어진다</span></span><span><span>. i</span></span><span><span>와</span></span><span><span><span> </span>j</span></span><span><span>가 서로 같은 경우는</span></span><span><span><span> </span>0</span></span><span><span>으로 주어진다</span></span><span><span>.</span></span></span></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>Output</b></h4>
<p> </p>
<hr/>
<p><span><span><span>테스트 케이스 개수만큼 T</span></span><span><span>개의 줄에 각각의 테스트 케이스에 대한 답을 출력한다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>각 줄은 "#t"</span></span><span><span>로 시작하고 공백을 하나 둔 다음 정답을 출력한다</span></span><span><span>. (t<span> </span></span></span><span><span>는</span></span><span><span><span> </span>1</span></span><span><span>부터 시작하는 테스트 케이스의 번호</span></span></span></p>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<p> </p>
<hr/>
<p><span>왜이렇게 잘 안풀리는지 모르겠다.</span></p>
<p><span>아주 간단한 문제인데./</span></p>
<p> </p>
<p><span>맨첨에는 1쌍씩 즉, 2개씩 뽑아서 하는 문제인 줄 알고 계속 헤맸다.</span></p>
<p><span>그담에는 알고리즘 기법을 N개로 조합을 만들어서 시간초과 계속 뜨고,,, 조합 함수 문제인줄 알고 dfs로 바꿔서 했는데도 계속 시간초과 뜨고,,, </span></p>
<p> </p>
<p><span>흠,, dfs는 왜 시간초과 뜬지 모르겠다. 다시봐야겠다.</span></p>
<p><span>조합으로 접근했을때는 계속 이상하게 N개로 접근해서 시간초과 발생했다.</span></p>
<p> </p>
<p><span>아주 간단한 문제인데 요즘 집중이 잘 안된다 ㅜㅜㅜ</span></p>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>소스코드</b></h4>
<p> </p>
<pre><code>
#4012 swea 요리사
from itertools import permutations,combinations
import copy


MIN = 99999999999
def check(val1,val2,MAP):
    global MIN
    sum1,sum2=0,0
    for i in val1:
        for j in val1:
            if i == j: continue
            sum1 += MAP[i][j]

    for i in val2:
        for j in val2:
            if i == j: continue
            sum2 += MAP[i][j]

    MIN = min(MIN,abs(sum1-sum2))
    

if __name__ == "__main__":
    T = int(input())
    for TC in range(1,T+1):
        MIN = 999999999999
        N = int(input())
        MAP = [list(map(int,input().split())) for _ in range(N)]
        arr = [i for i in range(0,N)]

        for val in combinations(arr,N//2):
            val2 = [i for i in range(0,N) if i not in val]
            check(tmp1,tmp2,MAP)
            #print(val)
            
        print("#%d %d" %(TC,MIN))
</code></pre>
<p><br/><br/></p>
<h3> </h3>
<p> </p>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/95">Tistory (2020-04-29)</a></small></p>
