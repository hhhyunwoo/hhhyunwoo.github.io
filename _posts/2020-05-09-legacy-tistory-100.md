---
layout: "post"
title: "<백준 알고리즘> 1373번 \"2진수 8진수\""
date: "2020-05-09 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-100/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/100"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span>2진수가 주어졌을 때, 8진수로 변환하는 프로그램을 작성하시오.</span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에 2진수가 주어진다. 주어지는 수의 길이는 1,000,000을 넘지 않는다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 주어진 수를 8진수로 변환하여 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>흐음,,, 좀 이상하다</p>
<p>아주 간단하게 문자열 계산하는 방식으로 짰는데 계속 시간초과가 발생한다.</p>
<p> </p>
<p>oct라는 함수를 사용해서 아주 파이썬스럽게 해결할 수는 있었지만,,, 문자열 다루는 함수가 왜 시간초과가 발생할까?</p>
<p> </p>
<p>아까 1, 2, 4 곱하는 형식을 사용해봤는데도 시간초과가 발생했따,,</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
def change(q):
    q,r = divmod(q,8)
    if q == 0:
        return str(r)
    else:
        return change(q) + str(r)

def change2(val):
    val= val[::-1]
    res = ""
    while 1:
        if not val: break
        res += str(int(val[:3][::-1],2) &amp; 7)
        val = val[3:]
    return res[::-1]
    
if __name__ =="__main__":
    print(oct(int(input(),2)[2:]))
    #num = input()
    #print(change2(num))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/100">Tistory (2020-05-09)</a></small></p>
