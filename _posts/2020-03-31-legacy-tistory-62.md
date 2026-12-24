---
layout: "post"
title: "<SWEA알고리즘> 4831번 \"전기 버스 \""
date: "2020-03-31 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-62/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/62"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/><hr/>
<p><span>A도시는 전기버스를 운행하려고 한다. 전기버스는 한번 충전으로 이동할 수 있는 정류장 수가 정해져 있어서, 중간에 충전기가 설치된 정류장을 만들기로 했다.<br/><br/>버스는 0번에서 출발해 종점인 N번 정류장까지 이동하고, 한번 충전으로 최대한 이동할 수 있는 정류장 수 K가 정해져 있다.<br/><br/>충전기가 설치된 M개의 정류장 번호가 주어질 때, 최소한 몇 번의 충전을 해야 종점에 도착할 수 있는지 출력하는 프로그램을 만드시오.<br/><br/>만약 충전기 설치가 잘못되어 종점에 도착할 수 없는 경우는 0을 출력한다. 출발지에는 항상 충전기가 설치되어 있지만 충전횟수에는 포함하지 않는다.</span></p>
<p><figure><span><img alt="&lt;SWEA알고리즘&gt; 4831번 &quot;전기 버스 &quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/ec4618b59fb08d8c19626ae4.png"/></span></figure>
</p>
<h4> </h4>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫 줄에 노선 수 T가 주어진다.  ( 1 ≤ T ≤ 50 )</span></p>
<p><br/><span>각 노선별로 K, N, M이 주어지고, 다음줄에 M개의 정류장 번호가 주어진다. ( 1 ≤<span> </span><span>K, N, M<span> </span></span>≤<span> </span><span>100 )</span></span><br/> </p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span><span>#과 노선번호, 빈칸에 이어 최소 충전횟수 또는 0을 출력한다.</span></span></p>
<p> </p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>생각보다 시간이 꽤 걸렸다,,,,</p>
<p>먼저 정류장을 갯수만큼 List를 만든다음에 0으로 초기화를 했다. 그리고 충전기가 설치된 정류장의 input 값을 토대로 List를 Index에 맞춰서 Count해주었다. </p>
<p>그다음 Original Position 과 가상의 Position을 만들었다.</p>
<p>버스가 한번에 갈 수 있는 거리를 기준으로 가상의 Position은 움직인다. 만약 그곳에 충전기가 없다면 뒤로 하나씩 움직인다. </p>
<p>그러다 가상의 위치와 현재위치가 만난다는 것은 충전을 못한다는 의미이다. 따라서 그렇게 되면 0을 출력하고 끝이난다. </p>
<p>그게 아니라면 계속해서 앞으로 움직이며 충전하는 횟수를 Count한다. </p>
<p>움직일 수 있는 최대의 거리를 먼저 움직이는 이유는 충전하는 최솟값을 구하기 때문이다.</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>T = int(input())
for TC in range(1, T+1):
    k,n,m = map(int,input().split())
    arr = list(map(int, input().split()))
    stop = []
    for i in range(200):
        stop.append(0)
    for i in range(m):
        stop[arr[i]] = 1
    
    j=0
    pos_org = 0
    pos2 = k
    cnt = 0
    while 1:
        if pos2 &gt;= n:
            print("#%d %d" %(TC, cnt))
            break

        if stop[pos2] == 1:
            cnt+=1  #Find the Gas station
            pos_org = pos2
            pos2 += k
        else:
            pos2 -= 1 #backstep
            if pos2 == pos_org:#We can not arrive
                print("#%d %d" %(TC, 0))
                break    
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/62">Tistory (2020-03-31)</a></small></p>
