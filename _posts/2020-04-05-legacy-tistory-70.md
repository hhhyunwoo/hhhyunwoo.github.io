---
layout: "post"
title: "<SWEA알고리즘> 4869번 \"종이붙이기\""
date: "2020-04-05 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-70/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/70"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span>어린이 알고리즘 교실의 선생님은 경우의 수 놀이를 위해, 그림처럼 가로x세로 길이가 10x20, 20x20인 직사각형 종이를 잔뜩 준비했다.</span></p>
<p><figure><span><img alt="&lt;SWEA알고리즘&gt; 4869번 &quot;종이붙이기&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/5bd5986d353917c4ce2daf82.png"/></span></figure>
</p>
<p><span>그리고 교실 바닥에 20xN 크기의 직사각형을 테이프로 표시하고, 이 안에 준비한 종이를 빈틈없이 붙이는 방법을 찾아보려고 한다. N이 30인 경우 다음 그림처럼 종이를 붙일 수 있다.</span><br/><br/><br/></p>
<p><figure><span><img alt="&lt;SWEA알고리즘&gt; 4869번 &quot;종이붙이기&quot; (원문 이미지 2)" loading="lazy" src="/assets/img/legacy/8b5c8606b1aee3d122584823.png"/></span></figure>
</p>
<p><br/><br/><span>10의 배수인 N이 주어졌을 때, 종이를 붙이는 모든 경우를 찾으려면 테이프로 만든 표시한 영역을 몇 개나 만들어야 되는지 계산하는 프로그램을 만드시오. 직사각형 종이가 모자라는 경우는 없다.</span></p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫 줄에 테스트 케이스 개수 T가 주어진다.  1≤T≤50</span><br/><span>다음 줄부터 테스트 케이스 별로 N이 주어진다. 10≤N≤300, N은 10의 배수</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 줄마다 "#T" (T는 테스트 케이스 번호)를 출력한 뒤, 답을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>간단하고 전형적인 DP 문제이다. 오랜만에 푸는 DP문제라서 접근법이 잘 생각나지 않았지만 피보나치 문제를 다시 떠올리며 접근하였더니 아주 쉽게 풀렸다. </p>
<p><span>dp[n-1] + |  </span></p>
<p><span>dp[n-2]+ ㅁ  </span></p>
<p><span>dp[n-2] + =</span></p>
<p><span>이렇게 3가지 방법을 생각하면 된다. </span></p>
<p><span>따라서 원하는 부분의 식은 </span></p>
<p><span>num = dp[i-1] + dp[i-2] * 2</span></p>
<p><span>이 된다.</span></p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
T = int(input())

for TC in range(1, T + 1):
    N = int(input())
    dp = list()
    dp.append(1)
    dp.append(3)
    for i in range(2,N//10):
        num = dp[i-1] + dp[i-2] * 2
        dp.append(num)

    print("#%d %d" %(TC, dp[i]))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/70">Tistory (2020-04-05)</a></small></p>
