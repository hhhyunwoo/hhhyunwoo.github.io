---
layout: "post"
title: "<SWEA알고리즘> 4828번 \"min max\""
date: "2020-03-31 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-63/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/63"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/><hr/>
<p><span>N개의 양의 정수에서 가장 큰 수와 가장 작은 수의 차이를 출력하시오.</span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫 줄에 테스트 케이스의 수 T가 주어진다. ( 1 ≤ T<span> </span></span><span>≤<span> </span></span><span>50 )</span><br/><br/><span>각 케이스의 첫 줄에 양수의 개수 N이 주어진다. ( 5<span> </span></span><span>≤<span> </span></span><span>N<span> </span></span><span>≤<span> </span></span><span>1000 )</span><br/><br/><span>다음 줄에 N개의 양수 a</span>i<span>가 주어진다. ( 1<span> </span></span><span>≤<span> </span></span><span>a</span><span>i</span><span>≤<span> </span></span><span>1000000 )</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 줄마다 "#T" (T는 테스트 케이스 번호)를 출력한 뒤,</span><span><span> </span>답을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>정말 아주 아주 간단한 문제지만, 파이썬의 기본문법이 익숙하지 않았고, 너무 오랜만에 알고리즘 문제를 잡는 것이라서 시간이 정말 꽤 걸렸다,,, ㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋㅋ</p>
<p>아주 간단한 문제이다.</p>
<p>먼저 Python에서 인풋은 int(input())으로 받는다.</p>
<p>그리고 입력값이 연달아서 주어질때는 Python은 문자열로 인식해버린다.</p>
<p>그래서 파이썬에서는 공백에 따라 Split을 해주고 int로 형변환을 해주어야한다.</p>
<p>그 부분이 num = list(map(int, input().split())) 이다. </p>
<p> </p>
<p>이 부분만 알면 아주 간단하게 풀 수 있는 문제이다.</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
T = int(input())
ans = list()

for i in range(0, T):
    min =1000001
    max = 0
    k = int(input())
    
    num = list(map(int, input().split()))
    
    for j in range(0, k):
        if num[j]&gt;max: 
            max = num[j]
        if num[j]</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/63">Tistory (2020-03-31)</a></small></p>
