---
layout: "post"
title: "<SWEA알고리즘> 4839번 \"이진 탐색\""
date: "2020-04-02 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-65/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/65"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><figure><span><img alt="&lt;SWEA알고리즘&gt; 4839번 &quot;이진 탐색&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/00a661e61e794829e6162997.png"/></span></figure>
</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span><span>첫 줄에 테스트 케이스 개수 T가 주어진다.  1&lt;=T&lt;=50</span></span></p>
<p><span><span>테스트 케이스 별로 책의 전체 쪽 수 P, A, B가 찾을 쪽 번호 Pa, Pb가 차례로 주어진다. 1&lt;= P, Pa, Pb &lt;=1000</span></span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 줄마다 "#T" (T는 테스트 케이스 번호)를 출력한 뒤, A, B, 0 중 하나를 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>자료구조를 배운 사람이라면 이진탐색은 아주 간단하게 풀 수 있는 문제이다.</p>
<p>Search 부분에서 가장 먼저 배우며 가장 간단한 방법이다. </p>
<p>이진탐색은 찾고자 하는 Value 의 값을 Start, Mid, End 와 비교하며 반틈씩 잘라가며 찾는 방식이다. 찾을 때 마다 탐색 범위가 1/2 가 되므로 시간 복잡도는 <span>T(n) = θ(log n)이다.</span><span></span></p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
T = int(input())
for TC in range(1, T+1):
    P, A, B = map(int, input().split())
    cntA = 0
    cntB = 0
    l = 1
    r = P
    while 1:
        c = int((l+r)/2)
        cntA += 1
        if c == A:
            break
        elif c &lt;= A:
            l = c
        else:
            r = c
    l = 1
    r = P
    while 1:
        c = int((l+r)/2)
        cntB += 1
        if c == B:
            break
        elif c &lt;= B:
            l = c
        else:
            r = c

    if cntA == cntB:
        print("#%d %d" %(TC, 0))
    elif cntA &gt; cntB:
        print("#%d %c" %(TC, 'B'))
    else:
        print("#%d %c" %(TC, 'A'))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/65">Tistory (2020-04-02)</a></small></p>
