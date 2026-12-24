---
layout: "post"
title: "<programmers 알고리즘> \"N으로 표현\""
date: "2020-04-15 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-83/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/83"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>아래와 같이 5와 사칙연산만으로 12를 표현할 수 있습니다.</p>
<p>12 = 5 + 5 + (5 / 5) + (5 / 5)<br/>12 = 55 / 5 + 5 / 5<br/>12 = (55 + 5) / 5</p>
<p>5를 사용한 횟수는 각각 6,5,4 입니다. 그리고 이중 가장 작은 경우는 4입니다.<br/>이처럼 숫자 N과 number가 주어질 때, N과 사칙연산만 사용해서 표현 할 수 있는 방법 중 N 사용횟수의 최솟값을 return 하도록 solution 함수를 작성하세요.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<ul>
<li>N은 1 이상 9 이하입니다.</li>
<li>number는 1 이상 32,000 이하입니다.</li>
<li>수식에는 괄호와 사칙연산만 가능하며 나누기 연산에서 나머지는 무시합니다.</li>
<li>최솟값이 8보다 크면 -1을 return 합니다.</li>
</ul>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><figure><span><img alt="&lt;programmers 알고리즘&gt; &quot;N으로 표현&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/e7ff96c6a443d4543b3f5d0a.png"/></span></figure>
</p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<p><span>i 의 값을 구해야할 때 j+k = i 로 했을때</span></p>
<p><span>예를 들어</span></p>
<p><span>i가 5이면</span></p>
<p><span>1 4</span></p>
<p><span>2 3</span></p>
<p><span>3 2</span></p>
<p><span>4 1 </span></p>
<p><span>이런 for 문 만드는 점화식이다!</span></p>
<p> </p>
<p><span>규칙 찾기도 어려웠지만, 점화식만드는 for 문 조건식도 쉽지 않은듯,,,</span></p>
<hr/>
<p><a href="https://gurumee92.tistory.com/164">https://gurumee92.tistory.com/164</a></p>
<figure><a href="https://gurumee92.tistory.com/164">
<div> </div>
<div>
<p>프로그래머스 문제 풀이 N으로 표현</p>
<p>이 문제는 이시윤 강사님의 프로그래머스 강좌 "파이썬을 무기로, 코딩테스트 광탈을 면하자!"를 보고 정리한 내용입니다. 문제 URL N으로 표현 Contents 문제 지문 파악하기 강사님의 알고리즘 풀이 구르미의 알..</p>
<p>gurumee92.tistory.com</p>
</div>
</a></figure>
<p>너무 잘 설명해주셔서 참고가 많이 되었다!</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>def solution(N, number):
    answer = 0
    MIN = 10
    arr = [list() for _ in range(9)]
    
    for i in range(1,9):
        arr[i].append(int(str(N)*i))

    for i in range(2,9):
        for j in range(1,i):
            for op1 in arr[j]:
                for op2 in arr[i-j]:
                    arr[i].append(op1+op2)
                    arr[i].append(op1-op2)
                    arr[i].append(op1*op2)
                    if op2 != 0:
                        arr[i].append(op1//op2)
        if number in arr[i]:
            MIN = min(MIN,i)
    
    if MIN == 10:
        answer = -1
    else:
        answer = MIN
    
    print(answer)
    return answer

if __name__ == "__main__":
    N = 5
    number = 12
    solution(N,number)

</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/83">Tistory (2020-04-15)</a></small></p>
