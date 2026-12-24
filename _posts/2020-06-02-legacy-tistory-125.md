---
layout: "post"
title: "[파이썬] <백준 알고리즘> 1261 번 \"알고스팟\""
date: "2020-06-02 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-125/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/125"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>알고스팟 운영진이 모두 미로에 갇혔다. 미로는 N*M 크기이며, 총 1*1크기의 방으로 이루어져 있다. 미로는 빈 방 또는 벽으로 이루어져 있고, 빈 방은 자유롭게 다닐 수 있지만, 벽은 부수지 않으면 이동할 수 없다.</p>
<p>알고스팟 운영진은 여러명이지만, 항상 모두 같은 방에 있어야 한다. 즉, 여러 명이 다른 방에 있을 수는 없다. 어떤 방에서 이동할 수 있는 방은 상하좌우로 인접한 빈 방이다. 즉, 현재 운영진이 (x, y)에 있을 때, 이동할 수 있는 방은 (x+1, y), (x, y+1), (x-1, y), (x, y-1) 이다. 단, 미로의 밖으로 이동 할 수는 없다.</p>
<p>벽은 평소에는 이동할 수 없지만, 알고스팟의 무기 AOJ를 이용해 벽을 부수어 버릴 수 있다. 벽을 부수면, 빈 방과 동일한 방으로 변한다.</p>
<p>만약 이 문제가<span> </span><a href="https://www.algospot.com/">알고스팟</a>에 있다면, 운영진들은 궁극의 무기 sudo를 이용해 벽을 한 번에 다 없애버릴 수 있지만, 안타깝게도 이 문제는<span> </span><a href="https://www.acmicpc.net/">Baekjoon Online Judge</a>에 수록되어 있기 때문에, sudo를 사용할 수 없다.</p>
<p>현재 (1, 1)에 있는 알고스팟 운영진이 (N, M)으로 이동하려면 벽을 최소 몇 개 부수어야 하는지 구하는 프로그램을 작성하시오.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p>첫째 줄에 미로의 크기를 나타내는 가로 크기 M, 세로 크기 N (1 ≤ N, M ≤ 100)이 주어진다. 다음 N개의 줄에는 미로의 상태를 나타내는 숫자 0과 1이 주어진다. 0은 빈 방을 의미하고, 1은 벽을 의미한다.</p>
<p>(1, 1)과 (N, M)은 항상 뚫려있다.</p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 알고스팟 운영진이 (N, M)으로 이동하기 위해 벽을 최소 몇 개 부수어야 하는지 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>역시 BFS로 안풀린다 ㅎㅎ</p>
<p>BFS하니깐 테스트 케이스는 다 맞는데 제출하니깐 틀렸습니다가 발생한다.</p>
<p> </p>
<p><a href="https://www.acmicpc.net/board/view/50822">https://www.acmicpc.net/board/view/50822</a></p>
<figure><a href="https://www.acmicpc.net/board/view/50822">
<div> </div>
<div>
<p>글 읽기 - 알고스팟 우선순위힙 이용 이유?</p>
<p>댓글을 작성하려면 로그인해야 합니다.</p>
<p>www.acmicpc.net</p>
</div>
</a></figure>
<p>이러한 이유때문에 우선순위 큐 즉, 힙을 사용해야 한답니다!!</p>
<p> </p>
<p>그래서 코드를 좀 수정하고 다익스트라 로직에 맞추어서 구현하였다.</p>
<p> </p>
<p>일반적인 일차우너 배열아 아닌 이차원 맵이기 때문에 visited를 2차원 배열로 만들고 INF 로 초기화 하였다.</p>
<p>시작점인 0,0은 0으로 초기화하고 진행하였다.</p>
<p> </p>
<p>사방으로 돌면서</p>
<p><span>if</span><span> MAP[ny][nx]==</span><span>'1'</span><span>:</span></p>
<p><span>               </span><span>if</span><span> visited[ny][nx]&gt;visited[y][x]+</span><span>1</span><span>:</span></p>
<p><span>                  visited[ny][nx]=visited[y][x]+</span><span>1</span></p>
<p><span>                  heappush(heap,(cnt+</span><span>1</span><span>,ny,nx))</span></p>
<p><span>            </span><span>else</span><span>:</span></p>
<p><span>               </span><span>if</span><span> visited[ny][nx]&gt;visited[y][x]:</span></p>
<p><span>                  visited[ny][nx]=visited[y][x]</span></p>
<p><span>                  heappush(heap,(cnt,ny,nx))</span></p>
<p> </p>
<p><span>이렇게 구현하였다. </span></p>
<p> </p>
<p><span>여기서도 visited로 방문한 곳은 방문하지 않도록 막아버린다면 다익스트라의 의미가 없어진다.</span></p>
<p><span>다시 한번 오더라도 크기의 비교를 진행해주어야한다.</span></p>
<p> </p>
<p><span>마지막에 목적지의 visited값을 리턴하면 끝!</span></p>
<h4><b>소스코드</b></h4>
<pre><code>
#1261 알고스팟

import sys
from collections import deque
from heapq import heappop,heappush
import copy
input=sys.stdin.readline

dy=[-1,1,0,0]
dx=[0,0,-1,1]

def bfs(MAP,row,col):
   heap= []
   heappush(heap,(0,0,0))
   visited=[[sys.maxsize for _ in range(col)]for _ in range(row)]
   visited[0][0]=0
   while heap:
      cnt,y,x=heappop(heap)
      for dir in range(0,4):
         ny,nx=y+dy[dir],x+dx[dir]
         if row&gt;ny&gt;=0 and col&gt;nx&gt;=0:
            if MAP[ny][nx]=='1':
               if visited[ny][nx]&gt;visited[y][x]+1:
                  visited[ny][nx]=visited[y][x]+1
                  heappush(heap,(cnt+1,ny,nx))
            else:
               if visited[ny][nx]&gt;visited[y][x]:
                  visited[ny][nx]=visited[y][x]
                  heappush(heap,(cnt,ny,nx))
   return visited[row-1][col-1]

if __name__ == "__main__":
   col,row = map(int,input().split())
   MAP=[list(str(input().rstrip())) for _ in range(row)]
   ans = bfs(MAP,row,col)
   print(ans)

'''
3 5
001
101
001
011
000
'''
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/125">Tistory (2020-06-02)</a></small></p>
