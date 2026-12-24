---
layout: "post"
title: "<백준 알고리즘> 15953번 \"상금 헌터\""
date: "2020-04-05 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-75/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/75"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>친구들과 코딩 테스트 기출 문제를 풀면서 스터디를 하기로 했다.</p>
<p>처음 선정된 문제! 카카오 코딩 페스티벌 예선 문제이다. </p>
<p><a href="https://www.acmicpc.net/problem/15953">https://www.acmicpc.net/problem/15953</a></p>
<h4><b>문제 조건</b></h4>
<hr/>
<p><figure><span><img alt="&lt;백준 알고리즘&gt; 15953번 &quot;상금 헌터&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/8142d540e7d920c4cbe941bb.png"/></span></figure>
</p>
<p>제이지는 자신이 코드 페스티벌에 출전하여 받을 수 있을 상금이 얼마인지 궁금해졌다. 그는 자신이 두 번의 코드 페스티벌 본선 대회에서 얻을 수 있을 총 상금이 얼마인지 알아보기 위해, 상상력을 발휘하여 아래와 같은 가정을 하였다.</p>
<ul>
<li>
<p>제1회 코드 페스티벌 본선에 진출하여<span> </span>a등(1 ≤<span> </span>a<span> </span>≤ 100)등을 하였다. 단, 진출하지 못했다면<span> </span>a<span> </span>= 0으로 둔다.</p>
</li>
<li>
<p>제2회 코드 페스티벌 본선에 진출하여<span> </span>b등(1 ≤<span> </span>b<span> </span>≤ 64)등을 할 것이다. 단, 진출하지 못했다면<span> </span>b<span> </span>= 0으로 둔다.</p>
</li>
</ul>
<p>제이지는 이러한 가정에 따라, 자신이 받을 수 있는 총 상금이 얼마인지를 알고 싶어한다.</p>
<h4><b>Input</b></h4>
<hr/>
<p>첫 번째 줄에 제이지가 상상력을 발휘하여 가정한 횟수<span> </span>T(1 ≤ T ≤ 1,000)가 주어진다.</p>
<p>다음<span> </span>T개 줄에는 한 줄에 하나씩 제이지가 해본 가정에 대한 정보가 주어진다. 각 줄에는 두 개의 음이 아닌 정수<span> </span>a(0 ≤<span> </span>a<span> </span>≤ 100)와<span> </span>b(0 ≤<span> </span>b<span> </span>≤ 64)가 공백 하나를 사이로 두고 주어진다.</p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 가정이 성립할 때 제이지가 받을 상금을 원 단위의 정수로 한 줄에 하나씩 출력한다. 입력이 들어오는 순서대로 출력해야 한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>카카오 코딩 페스티벌 기출 문제라길래 쫄았는데 문제를 읽어보니 생각보다 간단해서 이렇게 푸는게 맞나라는 생각이 들었다. </p>
<p>아주 단순하게 처음에 주어진 값을 토대로 if 문으로 return 값을 제어하고 출력했다.</p>
<p>한 가지 집중해야하는 부분은 본선을 진출하더라도 상금을 받는 순위에 들지 못하면 상금은 없다는 부분을 생각해야한다. </p>
<p>그래서 첫 if 문에서 0 이거나 순위 밖이면 상금을 못받게 return 하였다.</p>
<h4><b>소스코드</b></h4>
<pre><code>
import sys

def A_money(a):
    if a==0 or a&gt;21: return 0
    elif a==1: return 5000000
    elif a&gt;1 and a&lt;=3: return 3000000
    elif a&gt;3 and a&lt;=6: return 2000000
    elif a&gt;6 and a&lt;=10: return 500000
    elif a&gt;10 and a&lt;=15: return 300000
    elif a&gt;15 and a&lt;=21: return 100000

def B_money(b):
    if b == 0 or b&gt;31: return 0
    elif b==1: return 5120000
    elif b&gt;1 and b&lt;=3: return 2560000
    elif b&gt;3 and b&lt;=7: return 1280000
    elif b&gt;7 and b&lt;=15: return 640000
    elif b&gt;15 and b&lt;=31: return 320000

T = int(input())
for TC in range(T):
    a, b = map(int, input().split())
    sum = A_money(a) + B_money(b)
    print(sum)
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/75">Tistory (2020-04-05)</a></small></p>
