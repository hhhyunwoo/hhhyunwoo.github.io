---
layout: "post"
title: "<백준 알고리즘> 1654번 \"랜선 자르기\""
date: "2020-05-28 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-106/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/106"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>집에서 시간을 보내던 오영식은 박성원의 부름을 받고 급히 달려왔다. 박성원이 캠프 때 쓸 N개의 랜선을 만들어야 하는데 너무 바빠서 영식이에게 도움을 청했다.</p>
<p>이미 오영식은 자체적으로 K개의 랜선을 가지고 있다. 그러나 K개의 랜선은 길이가 제각각이다. 박성원은 랜선을 모두 N개의 같은 길이의 랜선으로 만들고 싶었기 때문에 K개의 랜선을 잘라서 만들어야 한다. 예를 들어 300cm 짜리 랜선에서 140cm 짜리 랜선을 두 개 잘라내면 20cm 은 버려야 한다. (이미 자른 랜선은 붙일 수 없다.)</p>
<p>편의를 위해 랜선을 자르거나 만들 때 손실되는 길이는 없다고 가정하며, 기존의 K개의 랜선으로 N개의 랜선을 만들 수 없는 경우는 없다고 가정하자. 그리고 자를 때는 항상 센티미터 단위로 정수길이만큼 자른다고 가정하자. N개보다 많이 만드는 것도 N개를 만드는 것에 포함된다. 이때 만들 수 있는 최대 랜선의 길이를 구하는 프로그램을 작성하시오.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에는 오영식이 이미 가지고 있는 랜선의 개수 K, 그리고 필요한 랜선의 개수 N이 입력된다. K는 1이상 10,000이하의 정수이고, N은 1이상 1,000,000이하의 정수이다. 그리고 항상 K ≦ N 이다. 그 후 K줄에 걸쳐 이미 가지고 있는 각 랜선의 길이가 센티미터 단위의 정수로 입력된다. 랜선의 길이는 2</span>31<span>-1보다 작거나 같은 자연수이다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 N개를 만들 수 있는 랜선의 최대 길이를 센티미터 단위의 정수로 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>2512 예산 문제와 아주 유사한 문제!</p>
<p>이분탐색 그리고 rear에 대한 값 지정만 잘해주면 간단하게 풀 수 있다.</p>
<p> </p>
<p>19프로라서 쫄았는데 쉽게 풀었던 문제</p>
<p> </p>
<p>아! 그리고 front를 0으로 지정해버리니깐 예를들어</p>
<p>1 1</p>
<p>1</p>
<p>1</p>
<p>인 예시의 답은 1인데 front가 0이면 mid값이 0으로 지정되어서 run time에러가 발생한다!</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
#1654 랜선 자르기

if __name__ == "__main__":
    k,n = map(int,input().split())
    arr = [int(input()) for _ in range(k)]
    answer = 0
    front,rear=1,sum(arr)//n
    while rear &gt;= front:
        mid = (front+rear)//2
        tmp = 0
        for a in arr:
            tmp += a//mid
        if tmp&gt;=n:
            answer = mid
            front = mid+1 
        else:
            rear = mid-1

    print(answer)
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/106">Tistory (2020-05-28)</a></small></p>
