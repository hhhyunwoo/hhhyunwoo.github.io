---
layout: "post"
title: "[파이썬] <백준 알고리즘> 4864번 \"숫자카드\""
date: "2020-07-02 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-166/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/166"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>송도에 사는 상근이와 친구들은 송도에서 열리는 펜타포트 락 페스티벌에 가려고 한다. 올해는 맥주를 마시면서 걸어가기로 했다. 출발은 상근이네 집에서 하고, 맥주 한 박스를 들고 출발한다. 맥주 한 박스에는 맥주가 20개 들어있다. 목이 마르면 안되기 때문에 50미터에 한 병씩 마시려고 한다.</p>
<p>상근이의 집에서 페스티벌이 열리는 곳은 매우 먼 거리이다. 따라서, 맥주를 더 구매해야 할 수도 있다. 미리 인터넷으로 조사를 해보니 다행히도 맥주를 파는 편의점이 있다. 편의점에 들렸을 때, 빈 병은 버리고 새 맥주 병을 살 수 있다. 하지만, 박스에 들어있는 맥주는 20병을 넘을 수 없다.</p>
<p>편의점, 상근이네 집, 펜타포트 락 페스티벌의 좌표가 주어진다. 상근이와 친구들이 행복하게 페스티벌에 도착할 수 있는지 구하는 프로그램을 작성하시오.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p>첫째 줄에 테스트 케이스의 개수 t가 주어진다. (t ≤ 50)</p>
<p>각 테스트 케이스의 첫째 줄에는 맥주를 파는 편의점의 개수 n이 주어진다. (0 ≤ n ≤ 100).</p>
<p>다음 n+2개 줄에는 상근이네 집, 편의점, 펜타포트 락 페스티벌 좌표가 주어진다. 각 좌표는 두 정수 x와 y로 이루어져 있다. (두 값 모두 미터, -32768 ≤ x, y ≤ 32767)</p>
<p>송도는 직사각형 모양으로 생긴 도시이다. 두 좌표 사이의 거리는 x 좌표의 차이 + y 좌표의 차이 이다. (맨해튼 거리)</p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 테스트 케이스에 대해서 상근이와 친구들이 행복하게 페스티벌에 갈 수 있으면 "happy", 중간에 맥주가 바닥나면 "sad"를 출력한다. </span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>플로이드 와샬 + BFS 문제이다.</p>
<p> </p>
<p>다른 숏코딩을 보니깐 단순하게 2중포문으로 끝내던데 잘 이해가 안갔다.</p>
<p> </p>
<p>나는 플로이드 와샬 알고리즘을 통해 노드와 노드간의 모든 최단 거리를 구해둔 후 </p>
<p>집에서 목적지까지 가는데 BFS를 쓰면서 편의점을 하나씩 탐색하면서 진행했다.</p>
<p> </p>
<p>시간 복잡도가 조금 애매하긴 했지만 생각보다 잘 통과해서 다행이다.</p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
#9205 맥주 마시면서 걸어가기
import sys
from collections import deque
input=sys.stdin.readline
t=int(input())
inf=2**32

def bfs(start):
    queue=deque([start])
    visited=[start]
    beer_dist=50*20
    while queue:
        cur=queue.popleft()
        if  beer_dist&gt;=arr[cur][target]:
            return 1
        for i in range(1,n+1):#모든 편의점을 본다
            if i not in visited and beer_dist&gt;=arr[cur][i]:#방문 안한 편의점
                queue.append(i)
                visited.append(i)
    return -1

for _ in range(t):
    n=int(input())
    arr=[[inf for _ in range(n+2)] for _ in range(n+2)]
    #start_x,start_y=map(int,input().split())
    conv=[list(map(int,input().split())) for _ in range(n+2)]
    #end_x,end_y=map(int,input().split())
    for i in range(0,n+2):
        for j in range(0,n+2):
            arr[i][j]=abs(conv[i][0]-conv[j][0])+abs(conv[i][1]-conv[j][1])
    for k in range(0,n+2):
        for i in range(0,n+2):
            for j in range(0,n+2):
                arr[i][j]=min(arr[i][j],arr[i][k]+arr[k][j])
    home,target=0,n+1
    #50*20
    if bfs(home)==1:print("happy")
    else:print("sad")
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/166">Tistory (2020-07-02)</a></small></p>
