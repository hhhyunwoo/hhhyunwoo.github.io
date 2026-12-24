---
layout: "post"
title: "<SWEA 알고리즘> 4835번 \"구간합 구하기\""
date: "2020-03-31 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-60/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/60"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>파이썬으로 알고리즘 공부를 시작했다.</p>
<p>아직 문법이 익숙지 않은 것도 있고 알고리즘 손 놓은지 약 4개월이 다 되어간다. 취업을 위해서라도 오늘부터 꾸준히 쉬운문제부터 열심히 해야겠다!! ㅎㅎ</p>
<h4> </h4>
<h4><b>문제 조건</b></h4>
<hr/>
<p><figure><span><img alt="&lt;SWEA 알고리즘&gt; 4835번 &quot;구간합 구하기&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/9e30f5427a238f8109b0827e.png"/></span></figure>
</p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫 줄에 테스트 케이스 개수 T가 주어진다.  ( 1<span> </span></span>≤<span> </span><span>T<span> </span></span>≤<span> </span><span>50 )</span></p>
<p><br/><span>다음 줄부터 테스트케이스의 첫 줄에 정수의 개수 N과 구간의 개수 M 주어진다. (<span> </span><span>10<span> </span></span></span>≤<span> </span><span><span>N<span> </span></span></span>≤<span> </span><span><span>100,  2<span> </span></span></span>≤<span> </span><span><span>M ＜ N )</span></span></p>
<p><br/><span>다음 줄에 N개의 정수 ai가 주어진다. ( 1<span> </span></span>≤<span> </span><span>a<span> </span></span>≤<span> </span><span>10000 )</span></p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 줄마다 "#T" (T는 테스트 케이스 번호)를 출력한 뒤, 답을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p><span>아주 기초적인 문제라서 블로그를 찾아올 사람이 있을지는 모르겠지만 적어본다. 정말 간단한 그리디 문제이다. </span></p>
<p><span>테스트 케이스의 개수에 맟는 최대 최소의 범위를 잡아두고 List의 첫번째부터 Sequential하게 나아가면서 끝에 도달하면 계산 후 출력하는 형식이다.</span></p>
<p><span>아래의 코드를 보면 아주 쉽게 이해가 갈 듯하다.</span></p>
<h4><b>소스코드</b></h4>
<pre><code>T = int(input())
for TC in range(1, T+1):
    N,M = map(int,input().split())
    arr = list(map(int,input().split()))

    i = 0
    min = 9999999
    max = -9999999
    while 1:
        sum = 0
        if i+M &gt; N:
            break
        for j in range(i,i+M):
            sum += arr[j]
        if sum&gt;max:
            max = sum
        if sum &lt; min:
            min = sum
        i += 1

    print('#%d %d' %(TC, max-min))
</code></pre>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/60">Tistory (2020-03-31)</a></small></p>
