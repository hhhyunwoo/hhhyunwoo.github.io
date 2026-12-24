---
layout: "post"
title: "<programmers 알고리즘> \"타겟 넘버\""
date: "2020-04-15 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-84/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/84"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>n개의 음이 아닌 정수가 있습니다. 이 수를 적절히 더하거나 빼서 타겟 넘버를 만들려고 합니다. 예를 들어 [1, 1, 1, 1, 1]로 숫자 3을 만들려면 다음 다섯 방법을 쓸 수 있습니다.</p>
<p>-1+1+1+1+1 = 3</p>
<p>+1-1+1+1+1 = 3</p>
<p>+1+1-1+1+1 = 3</p>
<p>+1+1+1-1+1 = 3</p>
<p>+1+1+1+1-1 = 3</p>
<p>사용할 수 있는 숫자가 담긴 배열 numbers, 타겟 넘버 target이 매개변수로 주어질 때 숫자를 적절히 더하고 빼서 타겟 넘버를 만드는 방법의 수를 return 하도록 solution 함수를 작성해주세요.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<ul>
<li>주어지는 숫자의 개수는 2개 이상 20개 이하입니다.</li>
<li>각 숫자는 1 이상 50 이하인 자연수입니다.</li>
<li>타겟 넘버는 1 이상 1000 이하인 자연수입니다.</li>
</ul>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><figure><span><img alt="&lt;programmers 알고리즘&gt; &quot;타겟 넘버&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/496f7ec231a3086526c16090.png"/></span></figure>
</p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<p> </p>
<p>연산자의 개수와 N의 값이 그렇게 크지 않기 때문에 단순하게 순열 조합을 사용하자 라는 아이디어를 적용하였다.</p>
<p> </p>
<p>순열이 필요한데 중복 순열이기 때문에 product라는 함수를 사용하였고 아주 간단하게 풀 수 있었다.</p>
<p> </p>
<p>DFS로 푼다면 조금 생각할 부분이 꽤 있었겠지만 중복 순열 함수를 사용하여 아주 직관적으로 풀었다.</p>
<p> </p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
from itertools import product
cnt = 0
def cal(numbers,op,target):
    global cnt
    sum = 0
    for i in range(0,len(numbers)):
        if op[i] == 0: #+
            sum += numbers[i]
        elif op[i] == 1: #-
            sum -= numbers[i]
    if sum == target:
        cnt+=1

def solution(numbers, target):
    op = [0,1]
    for val in product(op,repeat = len(numbers)):
        #print(val)
        cal(numbers,val,target)
    
    print(cnt)
    return cnt
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/84">Tistory (2020-04-15)</a></small></p>
