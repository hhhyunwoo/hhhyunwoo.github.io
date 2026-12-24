---
layout: "post"
title: "<백준 알고리즘> 11727번 \"연결 요소의 개수\""
date: "2020-04-16 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-87/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/87"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p> </p>
<h4><b>문제 조건</b></h4>
<p><span>방향 없는 그래프가 주어졌을 때, 연결 요소 (Connected Component)의 개수를 구하는 프로그램을 작성하시오.</span></p>
<hr/>
<p> </p>
<p> </p>
<h4><b>Input</b></h4>
<p><span>첫째 줄에 정점의 개수 N과 간선의 개수 M이 주어진다. (1 ≤ N ≤ 1,000, 0 ≤ M ≤ N×(N-1)/2) 둘째 줄부터 M개의 줄에 간선의 양 끝점 u와 v가 주어진다. (1 ≤ u, v ≤ N, u ≠ v) 같은 간선은 한 번만 주어진다.</span></p>
<hr/>
<p> </p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>째 줄에 연결 요소의 개수를 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<p>연결 요소라는 정의가 생소해서 처음에 접근이 힘들었다.</p>
<p>하지만 아래의 링크를 통해서 개념을 익히고 나니 쉽게 접근했다.</p>
<p><a href="https://ratsgo.github.io/data%20structure&amp;algorithm/2017/11/18/graph/">https://ratsgo.github.io/data%20structure&amp;algorithm/2017/11/18/graph/</a></p>
<figure><a href="https://ratsgo.github.io/data%20structure&amp;algorithm/2017/11/18/graph/">
<div> </div>
<div>
<p>그래프 기본 용어 · ratsgo's blog</p>
<p>이번 글에서는 그래프(Graph)라는 자료구조의 정의와 관련 용어들에 대해 살펴보도록 하겠습니다. 이 글은 고려대 김황남 교수님과 역시 같은 대학의 김선욱 교수님 강의와 위키피디아를 참고했음을 먼저 밝힙니다. 그럼 시작하겠습니다. graph 그래프란 일련의 노드(node, vertex, 정점, 꼭지점) 집합 $V$와 엣지(edge, 간선, 변) 집합 $E$로 구성된 자료구조의 일종입니다. 일반적으로 노드엔 데이터, 엣지엔 노드와 노드 사이의 관계 정보가</p>
<p>ratsgo.github.io</p>
</div>
</a></figure>
<p> </p>
<p>그런데 계속 시간초과 , 틀렸습니다 가 발생해서 조금 시간이 걸렸다.</p>
<p> </p>
<p><span>*시간초과 문제는 dfs를 bfs로 , 간선을 두배로 곱해주고 계산하는 방법을 바꾸면서 해결</span></p>
<p> </p>
<p><span>즉, 1 2 , 2 1 이런식으로 둘 다 확인하려고 간선을 두배로 더해줬다. 이 부분을 bfs에서 if else 두가지로 나누어서 해결함</span></p>
<p><span> </span></p>
<p><span>근데 계속 50%에서 틀렸다고 나왔다.</span></p>
<p><span> </span></p>
<p><span>반례를 찾아보니</span></p>
<p><span> </span></p>
<p><span>6 2</span></p>
<p><span>3 4</span></p>
<p><span>4 2</span></p>
<p><span>같은 경우 간선이 없는 정점 또한 연결요소로 보고 세어준다는 것이다.</span></p>
<p><span> </span></p>
<p><span>문제 해석에 대한 미숙이 문제였다.</span></p>
<p><span> </span></p>
<p><span>그래서 시작점을 1부터 끝까지 돌려버리는 것이 아니라, 간선을 확인하고 간선의 시작점을 시작점으로 잡고 bfs를 간선의 개수만큼 돌렸다.</span></p>
<p><span>그랬더니 완성!</span></p>
<h4><b>소스코드</b></h4>
<pre><code>
import sys

def bfs(start,visited,flag):
    queue = list()
    queue.append(start)

    while queue:
        start = queue.pop(0)
        for i in range(len(arr)):
            if start in arr[i]:
                if arr[i][0] == start and visited[arr[i][1]] == 0:
                    flag = 1
                    visited[arr[i][1]] = 1
                    queue.append(arr[i][1])

                elif arr[i][1] == start and visited[arr[i][0]] == 0:
                    flag = 1
                    visited[arr[i][0]] = 1
                    queue.append(arr[i][0])

            '''if arr[i][0] == start and visited[arr[i][1]] == 0:
                flag = 1
                visited[arr[i][1]] = 1
                queue.append(arr[i][1])'''
    return flag

if __name__ =="__main__":
    N, M = map(int,sys.stdin.readline().split())
    arr = list()
    for i in range(0,M):
        u, v = map(int,sys.stdin.readline().split())
        arr.append((u,v))
        #arr.append((v,u))
    arr = sorted(arr)

    cnt = 0
    visited = [0 for _ in range(N+1)]
    for j in range(len(arr)):
        start = arr[j][0]
        if visited[start] == 0:
            visited[start] = 1
            flag = bfs(start, visited,0)
            if flag == 1:
                cnt +=1
    for i in range(1,N+1):
        if visited[i] == 0:
            cnt+=1
    print(cnt)
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/87">Tistory (2020-04-16)</a></small></p>
