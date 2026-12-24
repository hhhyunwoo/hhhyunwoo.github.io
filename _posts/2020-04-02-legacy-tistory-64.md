---
layout: "post"
title: "<SWEA알고리즘> 4836 \"색칠하기\""
date: "2020-04-02 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-64/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/64"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><figure><span><img alt="&lt;SWEA알고리즘&gt; 4836 &quot;색칠하기&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/073db0c34657b8af2f86a0d1.png"/></span></figure>
</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span><span>첫 줄에 테스트 케이스 개수 T가 주어진다.   ( 1 ≤ T ≤ 50 )</span></span></p>
<p><span><span>다음 줄부터 테스트케이스의 첫 줄에 칠할 영역의 개수 N이 주어진다. ( 2 ≤ N ≤ 30 )</span></span></p>
<p><span><span>다음 줄에 왼쪽 위 모서리 인덱스 r1, c1, 오른쪽 아래 모서리 r2, c2와 색상 정보 color가 주어진다. ( 0 ≤ r1, c1, r2, c2 ≤ 9 )<br/><br/>color = 1 (빨강), color = 2 (파랑)</span></span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 줄마다 "#T" (T는 테스트 케이스 번호)를 출력한 뒤, 답을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>처음에는 일반적인 좌표평면을 생각해서 한참 고민했다. 예제를 넣었는데도 겹치는 부분이 없었다.</p>
<p>계속 다시 읽어보면서 친구와 논의해보니 일반 좌표평면처럼 겹치는 부분을 의미하는 것이 아니라 하나의 사각형이다. 즉, 점이 아니라 칸을 의미하는 것!</p>
<p>그렇게 하니 간단하게 풀릴 줄 알았다...</p>
<p>근데.. 어떤 방식으로 빨강과 파랑이 겹치는지 케이스를 나누려고 했다. 그랬더니 엄청 많은 케이스가 나오는 것이다.</p>
<p>아무리 생각해도 너무 복잡해서 다른 분의 아이디어를 조금 참조 했다.</p>
<p> </p>
<p>좌표 즉, 점 부분을 List로 만들어서 Red와 Blue 두개의 좌표 리스트를 만드는 것이다. 그리고 2중 포문을 통하여 겹치는 횟수를 구한다!!</p>
<p>아주 아주 스마트한 접근이다. </p>
<p>예를 들어(x,y) = (1,2) 인 점과 (2,4)의 점이 Red이면 Red = [(1,2), (2,4)...] 이런식으로 좌표평면의 리스트를 만든다.</p>
<p>이렇게 접근하니 아주 간단하게 문제가 풀렸다. </p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>T = int(input())
for TC in range(1, T+1):
    N = int(input())
    red = list()
    blue = list()
    cnt = 0
    for i in range(N):
        x1,y1,x2,y2,color = map(int,input().split())
        for x in range(x1, x2+1):
            for y in range(y1,y2+1):
                if color == 1:#red
                    red.append((x,y))
                else:
                    blue.append((x,y))
    
    for i in range(len(red)):
        for j in range(len(blue)):
            if red[i][0] == blue[j][0] and red[i][1] == blue[j][1] :
                cnt += 1

    print("#%d %d" %(TC, cnt))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
<p>- 파이썬에는 &amp;&amp;, || 와 같은 연산자가 없다. and, or로 사용한다. 아주 직관적이다.</p>
<p> </p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/64">Tistory (2020-04-02)</a></small></p>
