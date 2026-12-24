---
layout: "post"
title: "<SWEA알고리즘> 4881번 \"배열 최소 합\""
date: "2020-04-07 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-79/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/79"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span><span>NxN 배열에 숫자가 들어있다. 한 줄에서 하나씩 N개의 숫자를 골라 합이 최소가 되도록 하려고 한다. 단, 세로로 같은 줄에서 두 개 이상의 숫자를 고를 수 없다.<br/><br/>조건에 맞게 숫자를 골랐을 때의 최소 합을 출력하는 프로그램을 만드시오.</span></span></p>
<p><span><span>예를 들어 다음과 같이 배열이 주어진다.</span></span><br/> </p>
<table>
<tbody>
<tr>
<td>
<p><span><span><span>2</span></span></span></p>
</td>
<td>
<p><span><span><span>1</span></span></span></p>
</td>
<td>
<p><span><span><span>2</span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span>5</span></span></span></p>
</td>
<td>
<p><span><span><span>8</span></span></span></p>
</td>
<td>
<p><span><span><span>5</span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span>7</span></span></span></p>
</td>
<td>
<p><span><span><span>2</span></span></span></p>
</td>
<td>
<p><span><span><span>2</span></span></span></p>
</td>
</tr>
</tbody>
</table>
<p><br/><br/><span><span>이경우 1, 5, 2를 고르면 합이 8로 최소가 된다.</span></span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span><span>첫 줄에 테스트 케이스 개수 T가 주어진다.  1</span>≤<span>T</span>≤<span>50</span></span></p>
<p><span><span>다음 줄부터 테스트 케이스의 첫 줄에 숫자 N이 주어지고, 이후 N개씩 N줄에 걸쳐 10보다 작은 자연수가 주어진다. 3</span>≤<span>N</span>≤<span>10</span></span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 줄마다 "#T" (T는 테스트 케이스 번호)를 출력한 뒤,</span><span><span> </span>합계를 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>단순하게 Brute Force 완전탐색을 생각했다.</p>
<p>그렇게 DFS를 구현하고 완전탐색을 구현했다.</p>
<p> </p>
<p>먼저 N * N의 값에서 idx를 j 좌표로 두고 하나씩 움직였다.</p>
<p>그리고 세로줄의 인덱스를 Vistied 리스트를 만들어서 방문한지 안한지 조사했다.</p>
<p>그렇게 DFS를 만들고 수행하니깐 시간초과가 떴다.</p>
<p> </p>
<p>N의 최대값이 9라서 9^9 정도는 2초 안에 10개 테스트 케이스 진행할 수 있을줄 알았는데 안되더라.</p>
<p> </p>
<p>이때 가장 중요한 점!!!!!</p>
<h4><b>가지치기</b></h4>
<p><b>Pruning 알고리즘이다.</b></p>
<p>만약 DFS 중에 SUM값이 MIN 보다 크다면 이후에는 더해서 계산할 필요가 없다는 것이다.</p>
<p> </p>
<p>그렇게 Pruning 조건식을 추가하니깐 바로 Pass 되었다.</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>def count(idx, visited, SUM):
    global MIN
    if idx &gt;= N:
        if SUM &lt; MIN:
            MIN = SUM
        return
    ###############################
    #가지치기 하는 것 매우중요!!
    #가지치기 안하고 완전탐색했는데 시간초과떴다. 
    #가지치기를 하니깐 바로  PASS,,,
    if SUM &gt; MIN:
        return
    ##############################
    for k in range(0,N):
        if visited[k] == 0: #k번째 값에 접근한적이 없다면
            SUM += maze[idx][k]
            
            visited[k] = 1

            count(idx+1, visited, SUM)
            
            visited[k] = 0 #원상복구
            SUM -= maze[idx][k]


T = int(input())
for TC in range(1,T+1):
    N = int(input())
    maze = list()
    for i in range(N):
        arr = list(map(int,input().split()))
        maze.append(arr)
    

    visited = {}
    for i in range(0,N):
        visited[i] = 0
    SUM = 0
    MIN = 99999

    count(0, visited, SUM)

    print("#%d %d" %(TC, MIN))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
<p><span>- list 값을 바로 변경할 수 없다?</span></p>
<p><span>visited[k][1] = 1 이렇게 직접 변경이 불가능한 것 같다. 계속 에러가 발생하였다.</span></p>
<p><span>그래서 visited는 어짜피 key가 단일이라서 딕셔너리로 바꾸어서 진행하였다.</span></p>
<p><span>- <b>map_list = [list(map(int, input().split())) for _ in range(N)]</b></span></p>
<p><span>어떤 분이 이렇게 코드를 쓰셨다. 나는 이렇게 길게 썼는데. 익숙해져 봐야겠따.</span><span></span></p>
<p><span>    maze = </span><span>list</span><span>()</span></p>
<p><span>    </span><span>for</span><span> i </span><span>in</span><span> </span><span>range</span><span>(N):</span></p>
<p><span>        arr = </span><span>list</span><span>(</span><span>map</span><span>(</span><span>int</span><span>,</span><span>input</span><span>().split()))</span></p>
<p><span>        maze.append(arr)</span></p>
<p><span>- <b>use_check = [True for _ in range(N)]</b></span></p>
<p>이 부분도 나는 딕셔너리 초기화를 for문으로 했는데 이 분은 리스트 초기화를 이렇게 간단하게 했다.</p>
<p><span>    visited = {}</span></p>
<p><span>    </span><span>for</span><span> i </span><span>in</span><span> </span><span>range</span><span>(</span><span>0</span><span>,N):</span></p>
<p><span>        visited[i] = </span><span>0</span></p>
<p> </p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/79">Tistory (2020-04-07)</a></small></p>
