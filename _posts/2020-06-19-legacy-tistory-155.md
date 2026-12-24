---
layout: "post"
title: "[파이썬] <백준 알고리즘> 5014번 \"스타트링크\""
date: "2020-06-19 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-155/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/155"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>강호는 코딩 교육을 하는 스타트업<span> </span><a href="https://startlink.io/">스타트링크</a>에 지원했다. 오늘은 강호의 면접날이다. 하지만, 늦잠을 잔 강호는 스타트링크가 있는 건물에 늦게 도착하고 말았다.</p>
<p>스타트링크는 총 F층으로 이루어진 고층 건물에 사무실이 있고, 스타트링크가 있는 곳의 위치는 G층이다. 강호가 지금 있는 곳은 S층이고, 이제 엘리베이터를 타고 G층으로 이동하려고 한다.</p>
<p>보통 엘리베이터에는 어떤 층으로 이동할 수 있는 버튼이 있지만, 강호가 탄 엘리베이터는 버튼이 2개밖에 없다. U버튼은 위로 U층을 가는 버튼, D버튼은 아래로 D층을 가는 버튼이다. (만약, U층 위, 또는 D층 아래에 해당하는 층이 없을 때는, 엘리베이터는 움직이지 않는다)</p>
<p>강호가 G층에 도착하려면, 버튼을 적어도 몇 번 눌러야 하는지 구하는 프로그램을 작성하시오. 만약, 엘리베이터를 이용해서 G층에 갈 수 없다면, "use the stairs"를 출력한다.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에 F, S, G, U, D가 주어진다. (1 ≤ S, G ≤ F ≤ 1000000, 0 ≤ U, D ≤ 1000000) 건물은 1층부터 시작하고, 가장 높은 층은 F층이다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p>첫째 줄에 강호가 S층에서 G층으로 가기 위해 눌러야 하는 버튼의 수의 최솟값을 출력한다. 만약, 엘리베이터로 이동할 수 없을 때는 "use the stairs"를 출력한다.</p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>아주 단순한 BFS문제.</p>
<p> </p>
<p>근데 0 일 경우를 생각 안해주고 return 0 을 해버려서 계속 틀렸다 ㅎㅎ</p>
<p>어쨌든 아주 단순하게 올라가고 내려가는 값을 계속 queue에 넣어주고 bfs를 진행하면 답이 나온다.</p>
<p> </p>
<p>visited 체크를 진행하고 가장 먼저 도착지에 도달하는 tuple이 정답이다.</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>#5014 스타트링크

import sys
from collections import deque
input=sys.stdin.readline

def bfs():
   queue=deque()
   queue.append([s,0])
   visited=[0]*(f+1)
   visited[s]=1
   while queue:
      cur,cnt=queue.popleft()
      if cur==g:return cnt
      if f&gt;=cur+u and visited[cur+u]==0:
         queue.append([cur+u,cnt+1])
         visited[cur+u]=1
      
      if cur-d&gt;=1 and visited[cur-d]==0:
         queue.append([cur-d,cnt+1])
         visited[cur-d]=1
   return -1

f,s,g,u,d=map(int,input().split())
#총 f 층, s에서 시작, g로 가기, u,d
ans=bfs()
if ans==-1:print("use the stairs")
else:print(ans)
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/155">Tistory (2020-06-19)</a></small></p>
