---
layout: "post"
title: "<SWEA알고리즘> 4873번 \"반복문자 지우기\""
date: "2020-04-05 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-73/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/73"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span><span>문자열 s에서 반복된 문자를 지우려고 한다. 지워진 부분은 다시 앞뒤를 연결하는데, 만약 연결에 의해 또 반복문자가 생기면 이부분을 다시 지운다.<br/><br/>반복문자를 지운 후 남은 문자열의 길이를 출력 하시오. 남은 문자열이 없으면 0을 출력한다.</span></span></p>
<p><span><span>다음은 CAAABBA에서 반복문자를 지우는 경우의 예이다.</span></span><br/> </p>
<p><span><span>C<b>AA</b>ABBA 연속 문자 AA를 지우고 C와 A를 잇는다.</span></span></p>
<p><span><span>CA<b>BB</b>A 연속 문자 BB를 지우고 A와 A를 잇는다.</span></span></p>
<p><span><span>C<b>AA<span> </span></b>연속 문자 AA를 지운다.</span></span></p>
<p><span><span>C 1글자가 남았으므로 1을 리턴한다.</span></span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span><span>첫 줄에 테스트 케이스 개수 T가 주어진다.  1≤T≤ 50</span></span></p>
<p><span><span>다음 줄부터 테스트 케이스의 별로 길이가 1000이내인 문자열이 주어진다.</span></span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>#과 1번부터인 테스트케이스 번호, 빈칸에 이어 답을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>맨 처음에 접근할 때는 String.replace()함수를 사용했다.</p>
<p>그럤더니 반복되는 문자를 문장내에서 싹 다 지워버렸다. 그래서 새로운 방법을 찾아보았다.</p>
<p> </p>
<p>만약 i 번째가 반복된다면 그 앞 부분 즉, str1 = [0: (i-1)]으로 자르고 뒷 부분 즉, str2 = [i+2:] 로 잘라서 저장했다.</p>
<p>그리고 str1과 str2 를 + 해서 연결해준다면 반복되는 부분이 삭제되고 저장이 된다.</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
T = int(input())

for TC in range(1, T + 1):
    string = str(input())
    i=0
    while 1:
        if i == len(string)-1:
            break
        if string[i] == string[i+1]:
            str1 = string[0:i]
            str2 = string[i+2:]
            string = str1 + str2
            #string = string.replace(string[i],"")
            i=0
        else:
            i += 1

    print("#%d %d" %(TC, len(string)))
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
<p>- 파이썬은 문자열을 다루는데 아주 간편한 언어인듯 하다.</p>
<p>- <span>string = string.replace(string[i],"") 로 하면 string[i]와 같은 문자가 있는 부분을 싹 다 지워준다.</span></p>
<p> </p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/73">Tistory (2020-04-05)</a></small></p>
