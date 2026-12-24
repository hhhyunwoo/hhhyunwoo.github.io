---
layout: "post"
title: "[파이썬] <백준 알고리즘> 2606번 \"바이러스\""
date: "2020-06-28 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-162/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/162"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>신종 바이러스인 웜 바이러스는 네트워크를 통해 전파된다. 한 컴퓨터가 웜 바이러스에 걸리면 그 컴퓨터와 네트워크 상에서 연결되어 있는 모든 컴퓨터는 웜 바이러스에 걸리게 된다.</p>
<p>예를 들어 7대의 컴퓨터가 &lt;그림 1&gt;과 같이 네트워크 상에서 연결되어 있다고 하자. 1번 컴퓨터가 웜 바이러스에 걸리면 웜 바이러스는 2번과 5번 컴퓨터를 거쳐 3번과 6번 컴퓨터까지 전파되어 2, 3, 5, 6 네 대의 컴퓨터는 웜 바이러스에 걸리게 된다. 하지만 4번과 7번 컴퓨터는 1번 컴퓨터와 네트워크상에서 연결되어 있지 않기 때문에 영향을 받지 않는다.</p>
<p><figure><span><img alt="[파이썬] &lt;백준 알고리즘&gt; 2606번 &quot;바이러스&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/0606398f7b06d9a88d30dabe.png"/></span></figure>
</p>
<p>어느 날 1번 컴퓨터가 웜 바이러스에 걸렸다. 컴퓨터의 수와 네트워크 상에서 서로 연결되어 있는 정보가 주어질 때, 1번 컴퓨터를 통해 웜 바이러스에 걸리게 되는 컴퓨터의 수를 출력하는 프로그램을 작성하시오.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에는 컴퓨터의 수가 주어진다. 컴퓨터의 수는 100 이하이고 각 컴퓨터에는 1번 부터 차례대로 번호가 매겨진다. 둘째 줄에는 네트워크 상에서 직접 연결되어 있는 컴퓨터 쌍의 수가 주어진다. 이어서 그 수만큼 한 줄에 한 쌍씩 네트워크 상에서 직접 연결되어 있는 컴퓨터의 번호 쌍이 주어진다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>1번 컴퓨터가 웜 바이러스에 걸렸을 때, 1번 컴퓨터를 통해 웜 바이러스에 걸리게 되는 컴퓨터의 수를 첫째 줄에 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>플로이드 와샬 알고리즘 분류에 있어서 플로이드 와샬 알고리즘으로 접근했다가 조금 혼란스러웠다.</p>
<p>단순하게 bfs로 하면되긴 하는데 흠..</p>
<p>만약 플로이드를 쓰게 되면 row가 1인 곳에서 값이 존재한다면 ++해줘서 답을 내면 될것 같다.</p>
<p> </p>
<p>그게 아니라 bfs를 쓴다면 단순하게 1에서 부터 시작된 바이러스의 경로가 겹치는 노드의 개수를 찾는 것이기 때문에 1에서부터 시작해서 진행하면된다! </p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
#2606 바이러스

import sys
import copy
from collections import deque
input=sys.stdin.readline
inf=sys.maxsize

n=int(input())
k=int(input())
for i in range(1,n+1): arr[i][i]=0
edge={i:[] for i in range(1,n+1)}
for _ in range(k):
   a,b=map(int,input().split())
   edge[a].append(b)
   edge[b].append(a)

res,queue,visited=[],[1],[1]
while queue:
   cur=queue.pop(0)
   for i in edge[cur]:
      if i not in visited:
         queue.append(i)
         visited.append(i)
         res.append(i)

print(len(res))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/162">Tistory (2020-06-28)</a></small></p>
