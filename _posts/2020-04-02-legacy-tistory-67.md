---
layout: "post"
title: "<SWEA알고리즘> 4864번 \"문자열 비교\""
date: "2020-04-02 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-67/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/67"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span><span>두 개의 문자열 str1과 str2가 주어진다. 문자열 str2 안에 str1과 일치하는 부분이 있는지 찾는 프로그램을 만드시오.<br/><br/>예를 들어 두 개의 문자열이 다음과 같이 주어질 때, 첫 문자열이 두번째에 존재하면 1, 존재하지 않으면 0을 출력한다.</span></span></p>
<p><span><span>ABC</span></span></p>
<p><span><span>ZZZZZ<b>ABC</b>ZZZZZ</span></span></p>
<p><span><span>두번째 문자열에 첫번째 문자열과 일치하는 부분이 있으므로 1을 출력.</span></span><br/> </p>
<p><span><span>ABC</span></span></p>
<p><span><span>ZZZZ<b>A</b>Z<b>BC</b>ZZZZZ</span></span></p>
<p><span><span>문자열이 일치하지 않으므로 0을 출력.</span></span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p> </p>
<p><span><span>첫 줄에 테스트 케이스 개수 T가 주어진다.  (1≤T≤50)</span></span></p>
<p><span><span>다음 줄부터 테스트 케이스 별로 길이가 N인 문자열 str1과 길이가 M인 str2가 각각 다른 줄에 주어집니다. (5≤N≤100, 10≤M≤1000, N≤M)</span></span></p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 줄마다 "#T" (T는 테스트 케이스 번호)를 출력한 뒤, 답을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>아주 간단한 패턴 매칭 문제이다.</p>
<p>파이썬에서는 </p>
<p>if A in B 라는 식으로 아주 간단하게 알아낼 수 있다.</p>
<p>파이썬은 문자열을 처리하는데 있어서 아주 아주 효율적인 언어인듯하다.</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
T = int(input())
for TC in range(1, T+1):
    str1 = str(input())
    str2 = str(input())

    if str1 in str2:
        print("#%d %d" %(TC,1))
    else :
        print("#%d %d" %(TC,0))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
<p>- 파이썬에서는 Match 알고리즘을 str1 in str2를 사용하여 아주 간단하게 사용가능하다.</p>
<p>- find() 함수를 사용한다면 match 여부는 물론이고 match되는 Index까지 알아낼 수 있다.</p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/67">Tistory (2020-04-02)</a></small></p>
