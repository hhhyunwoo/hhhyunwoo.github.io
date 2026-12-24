---
layout: "post"
title: "[파이썬] <백준 알고리즘> 1916 번 \"최소비용 구하기\""
date: "2020-05-31 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-109/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/109"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span>N개의 도시가 있다. 그리고 한 도시에서 출발하여 다른 도시에 도착하는 M개의 버스가 있다. 우리는 A번째 도시에서 B번째 도시까지 가는데 드는 버스 비용을 최소화 시키려고 한다. A번째 도시에서 B번째 도시까지 가는데 드는 최소비용을 출력하여라. 도시의 번호는 1부터 N까지이다.</span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p>첫째 줄에 도시의 개수 N(1 ≤ N ≤ 1,000)이 주어지고 둘째 줄에는 버스의 개수 M(1 ≤ M ≤ 100,000)이 주어진다. 그리고 셋째 줄부터 M+2줄까지 다음과 같은 버스의 정보가 주어진다. 먼저 처음에는 그 버스의 출발 도시의 번호가 주어진다. 그리고 그 다음에는 도착지의 도시 번호가 주어지고 또 그 버스 비용이 주어진다. 버스 비용은 0보다 크거나 같고, 100,000보다 작은 정수이다.</p>
<p>그리고 M+3째 줄에는 우리가 구하고자 하는 구간 출발점의 도시번호와 도착점의 도시번호가 주어진다. 출발점에서 도착점을 갈 수 있는 경우만 입력으로 주어진다.</p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 출발 도시에서 도착 도시까지 가는데 드는 최소 비용을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>다익스트라 문제이다.</p>
<p> </p>
<p>솔직히 다익스트라 수업때 배우긴했지만 잘 생각이 안나서 복습좀 하고 풀었다.</p>
<p>어제는 1753번</p>
<p><a href="https://www.acmicpc.net/problem/1753">https://www.acmicpc.net/problem/1753</a></p>
<figure><a href="https://www.acmicpc.net/problem/1753">
<div> </div>
<div>
<p>1753번: 최단경로</p>
<p>첫째 줄에 정점의 개수 V와 간선의 개수 E가 주어진다. (1≤V≤20,000, 1≤E≤300,000) 모든 정점에는 1부터 V까지 번호가 매겨져 있다고 가정한다. 둘째 줄에는 시작 정점의 번호 K(1≤K≤V)가 주어진다.</p>
<p>www.acmicpc.net</p>
</div>
</a></figure>
<p>을 풀어봤는데 다익스트라의 방법은 생각은 났지만 왜 min heap을 사용하고, visited가 없어도 되는지가 잘 이해가 안되었는데 오늘 풀면서 싹 이해가 갔다!!</p>
<p> </p>
<p>*Min Heap</p>
<p>다익스트라의 원리가 current의 vertex에서 가장 가까운 vertex를 먼저 확인한다. 이를위해서 단순한 queue가 아니라 min heap을 사용하게 된다. heap에는 자신이 갈 수 있는 vertex와 거리 즉, weight를 넣어준다.</p>
<p>heap은 여기서 weight를 기준으로 min heap을 구성한다. </p>
<p>(사실 파이썬의 heapq가 어떤 값을 기준으로 min heap 을 구성하는 지는 모르겠지만 (weight,pos)이렇게 대입하면 첫번째 값인 weight를 기준으로 구성을 하더라)</p>
<p>그렇게 해서 먼저 뽑아낼 값은 가장 가까운 값이 된다.</p>
<p> </p>
<p>*Visited가 없어도 되는 이유</p>
<p><span>-&gt; 단방향이기 때문에 다시 돌아갈 일이 없다. 만약 visited로 막아버리면 </span></p>
<p><span>예를들어</span></p>
<p><span>1-&gt;4는 한번 탐색했지만 1-&gt;2-&gt;4 가 더 짧은 경우일 수도 있기때문에 모든 경우를 탐색해봐야한다. 따라서 visited로 막으면 안된다.</span></p>
<p> </p>
<p> </p>
<p><span>이 문제에서 좀 신경써야하는 부분은 같은 구간의 버스가 여러대 있을 수 있다는 것이다. <span>문제에도 그런 조건은 적혀있지 않아서 </span>조금 오바인듯 하다. </span></p>
<p><span>어쨌든 이런 부분을 해결해주고 다익스트라의 기본적인 작동원리를 이해한다면 풀 수 있는 문제이다.</span></p>
<h4><b>소스코드</b></h4>
<pre><code>import sys
from heapq import heappop,heappush 
input=sys.stdin.readline
INF=sys.maxsize

def dijk(MAP,start):
   dist=[INF for _ in range(n+1)]
   dist[start]=0
   heap=[]
   heappush(heap,(0,start))

   while heap:
      weight,cur=heappop(heap)
      for v in range(1,n+1):
         if MAP[cur][v]!=-1:
            if dist[v] &gt; MAP[cur][v] + weight:
               dist[v] = MAP[cur][v] + weight
               heappush(heap,(dist[v],v))
   return dist


if __name__ == "__main__":
   n,m=int(input()),int(input())
   MAP=[[-1 for _ in range(n+1)] for _ in range(n+1)]
   for _ in range(m):
      u,v,w=map(int,input().split())
      if MAP[u][v] != -1: #같은버스 여러대?
         MAP[u][v]=min(MAP[u][v],w)
      else: MAP[u][v]=w
   start,end=map(int,input().split())
   answer = dijk(MAP,start)
   print(answer[end])
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/109">Tistory (2020-05-31)</a></small></p>
