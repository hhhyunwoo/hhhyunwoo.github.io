---
layout: "post"
title: "[파이썬] <백준 알고리즘> 1389번 \"케빈 베이컨의 6단계 법칙\""
date: "2020-06-28 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-163/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/163"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>케빈 베이컨의 6단계 법칙에 의하면 지구에 있는 모든 사람들은 최대 6단계 이내에서 서로 아는 사람으로 연결될 수 있다. 케빈 베이컨 게임은 임의의 두 사람이 최소 몇 단계 만에 이어질 수 있는지 계산하는 게임이다.</p>
<p>예를 들면, 전혀 상관없을 것 같은 인하대학교의 이강호와 서강대학교의 민세희는 몇 단계만에 이어질 수 있을까?</p>
<p>천민호는 이강호와 같은 학교에 다니는 사이이다. 천민호와 최백준은 Baekjoon Online Judge를 통해 알게 되었다. 최백준과 김선영은 같이 Startlink를 창업했다. 김선영과 김도현은 같은 학교 동아리 소속이다. 김도현과 민세희는 같은 학교에 다니는 사이로 서로 알고 있다. 즉, 이강호-천민호-최백준-김선영-김도현-민세희 와 같이 5단계만 거치면 된다.</p>
<p>케빈 베이컨은 미국 헐리우드 영화배우들 끼리 케빈 베이컨 게임을 했을때 나오는 단계의 총 합이 가장 적은 사람이라고 한다.</p>
<p>오늘은 Baekjoon Online Judge의 유저 중에서 케빈 베이컨의 수가 가장 작은 사람을 찾으려고 한다. 케빈 베이컨 수는 모든 사람과 케빈 베이컨 게임을 했을 때, 나오는 단계의 합이다.</p>
<p>예를 들어, BOJ의 유저가 5명이고, 1과 3, 1과 4, 2와 3, 3과 4, 4와 5가 친구인 경우를 생각해보자.</p>
<p>1은 2까지 3을 통해 2단계 만에, 3까지 1단계, 4까지 1단계, 5까지 4를 통해서 2단계 만에 알 수 있다. 따라서, 케빈 베이컨의 수는 2+1+1+2 = 6이다.</p>
<p>2는 1까지 3을 통해서 2단계 만에, 3까지 1단계 만에, 4까지 3을 통해서 2단계 만에, 5까지 3과 4를 통해서 3단계 만에 알 수 있다. 따라서, 케빈 베이컨의 수는 2+1+2+3 = 8이다.</p>
<p>3은 1까지 1단계, 2까지 1단계, 4까지 1단계, 5까지 4를 통해 2단계 만에 알 수 있다. 따라서, 케빈 베이컨의 수는 1+1+1+2 = 5이다.</p>
<p>4는 1까지 1단계, 2까지 3을 통해 2단계, 3까지 1단계, 5까지 1단계 만에 알 수 있다. 4의 케빈 베이컨의 수는 1+2+1+1 = 5가 된다.</p>
<p>마지막으로 5는 1까지 4를 통해 2단계, 2까지 4와 3을 통해 3단계, 3까지 4를 통해 2단계, 4까지 1단계 만에 알 수 있다. 5의 케빈 베이컨의 수는 2+3+2+1 = 8이다.</p>
<p>5명의 유저 중에서 케빈 베이컨의 수가 가장 작은 사람은 3과 4이다.</p>
<p>BOJ 유저의 수와 친구 관계가 입력으로 주어졌을 때, 케빈 베이컨의 수가 가장 작은 사람을 구하는 프로그램을 작성하시오.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에 유저의 수 N (2 ≤ N ≤ 100)과 친구 관계의 수 M (1 ≤ M ≤ 5,000)이 주어진다. 둘째 줄부터 M개의 줄에는 친구 관계가 주어진다. 친구 관계는 A와 B로 이루어져 있으며, A와 B가 친구라는 뜻이다. A와 B가 친구이면, B와 A도 친구이며, A와 B가 같은 경우는 없다. 친구 관계는 중복되어 들어올 수도 있으며, 친구가 한 명도 없는 사람은 없다. 또, 모든 사람은 친구 관계로 연결되어져 있다. 사람의 번호는 1부터 N까지이며, 두 사람이 같은 번호를 갖는 경우는 없다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 BOJ의 유저 중에서 케빈 베이컨의 수가 가장 작은 사람을 출력한다. 그런 사람이 여러 명일 경우에는 번호가 가장 작은 사람을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>다 대 다 의 최단 경로를 찾는 간단한 플로이드 와샬 알고리즘 문제이다.</p>
<p> </p>
<p>3중포문의 플로이드 와샬 알고리즘을 이용하여서 모든 노드에서 모든 노드로의 최단 경로를 구해주는 DP 테이블을 가지고 마지막 minimun 값을 계산해주면 된다.</p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
#1389 케빈 베이컨의 6단계 법칙

import sys
import copy
from collections import deque
input=sys.stdin.readline
inf=sys.maxsize

n,m=map(int,input().split())
arr=[[inf for _ in range(n+1)] for _ in range(n+1)]
for _ in range(m):
   a,b=map(int,input().split())
   arr[a][b]=1
   arr[b][a]=1
for i in range(1,n+1):arr[i][i]=0

for k in range(1,n+1):
   for i in range(1,n+1):
      for j in range(1,n+1):
         arr[i][j]=min(arr[i][j],arr[i][k]+arr[k][j])
ans=[]
for i in range(1,n+1):
   ans.append(sum(arr[i][1:]))
MIN=min(ans)
res=[]
for i in range(0,n):
   if ans[i]==MIN:res.append(i+1)
print(min(res))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
<p> </p>
<p><figure><span><img alt="[파이썬] &lt;백준 알고리즘&gt; 1389번 &quot;케빈 베이컨의 6단계 법칙&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/38790e4bd8bc3a3a23660a73.png"/></span></figure>
</p>
<p><a href="https://www.acmicpc.net/user/soyuz67">soyuz67</a>님의 숏코딩 파이썬 코드이다.</p>
<p> </p>
<p>마지막에 min 값을 구할때 전체 2차원 리스트 f에서 </p>
<p>f = list(map(sum,f)) 를 하면 row 마다 sum값이 리스톨 들어간다.</p>
<p>대박.</p>
<p>그 다음에 index를 찾을 때도 아주 간단하게 구현하셨다.</p>
<p>굳굳</p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/163">Tistory (2020-06-28)</a></small></p>
