---
layout: "post"
title: "<SWEA알고리즘> 4865번 \"글자수\""
date: "2020-04-02 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-69/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/69"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span>두 개의 문자열 str1과 str2가 주어진다. 문자열 str1에 포함된 글자들이 str2에 몇 개씩 들어있는지 찾고, 그중 가장 많은 글자의 개수를 출력하는 프로그램을 만드시오.</span><br/><br/><span>예를 들어 str1 = “ABCA”, str2 = “ABABCA”인 경우, str1의 A가 str2에 3개 있으므로 가장 많은 글자가 되고 3을 출력한다.</span><br/><br/><span>파이썬의 경우 딕셔너리를 이용할 수 있다.</span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫 줄에 테스트 케이스 개수 T가 주어진다.  1≤T≤50</span><br/><br/><span>다음 줄부터 테스트 케이스 별로 길이가 N인 문자열 str1과 길이가 M인 str2가 각각 다른 줄에 주어진다. 5≤N≤100, 10≤M≤1000, N≤M</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>각 줄마다 "#T" (T는 테스트 케이스 번호)를 출력한 뒤, 답을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>파이썬의 딕셔너리와 set함수로 중복을 제거한다면 아주 간단하게 풀 수 있다.</p>
<p>딕셔너리란 C언어의 구조체와 아주 동일한 듯 하면서 조금 다르다. </p>
<p>List - Value 이렇게 지정되는데 딕셔너리에서 List는 중복이 불가능하다.</p>
<p>따라서 이번 문제의 글자 수를 판단하는데 Value 값에 Count를 넣어서 증가시켜준다면 아주 간단하게 접근이 가능하다.</p>
<p> </p>
<p>한가지 간과했던 건 X의 str에서 중복되는 부분을 그냥 접근해버리면 오류가 발생한다.</p>
<p>그래서 arr1 = list(set(arr1)) 이라는 간단한 함수를 사용해서 arr1 의 중복 값을 삭제해주었다.</p>
<p> </p>
<p>그렇게 arr1으로 만든 딕셔너리와, arr2를 비교하며 count 해주면 쉽게 풀린다.</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>T = int(input())
for TC in range(1, T+1):
    arr1 = str(input())
    arr2 = str(input())

    arr1 = list(set(arr1))

    cntDic = {arr1[0] : 0}
    for i in range(1,len(arr1)):
        cntDic[arr1[i]] = 0

    for i in range(0,len(arr1)):
        for j in range(0,len(arr2)):
            if arr1[i] == arr2[j]:
                cntDic[arr1[i]] += 1
    
    MAX = -1
    for i in range(0,len(arr1)):
        if cntDic[arr1[i]] &gt;= MAX:
            MAX = cntDic[arr1[i]]
    print("#%d %d" %(TC,MAX))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
<p>- Array = list(set(Array)) 를 하면 Array 에서 중복되는 Value값을 찾아내서 중복되지 않게 1개만 남겨둔다. </p>
<p>(뒤에 것을 삭제하나?)</p>
<p>- 딕셔너리를 통해 1대1 대응 문제를 간단하게 풀 수 있다.</p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/69">Tistory (2020-04-02)</a></small></p>
