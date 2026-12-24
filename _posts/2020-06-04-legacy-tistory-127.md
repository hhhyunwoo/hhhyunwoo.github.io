---
layout: "post"
title: "[파이썬] <백준 알고리즘> 1300번 \"K번째 수\""
date: "2020-06-04 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-127/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/127"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>세준이는 크기가 N×N인 배열 A를 만들었다. 배열에 들어있는 수 A[i][j] = i×j 이다. 이 수를 일차원 배열 B에 넣으면 B의 크기는 N×N이 된다. B를 오름차순 정렬했을 때, B[k]를 구해보자.</p>
<p>배열 A와 B의 인덱스는 1부터 시작한다.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에 배열의 크기 N이 주어진다. N은 10</span>5<span>보다 작거나 같은 자연수이다. 둘째 줄에 k가 주어진다. k는 min(10</span>9<span>, N</span>2<span>)보다 작거나 같은 자연수이다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>B[k]를 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>넘모 넘모 넘모 어렵다.</p>
<p>살짝 DP 문제로 생각했지만 전혀 아니었다.</p>
<p> </p>
<p>이분탐색이라는 힌트를 얻고도 감도 못잡았다...</p>
<p> </p>
<p>이 문제의 핵심은 이분탐색이다!</p>
<p>근데 이분탐색에서도 주의해야 할 점이있다.</p>
<p>탐색의 기준값은 mid값보다 작은 수가 몇개가 있느냐 이다.</p>
<p>즉 mid가 6이라 했을때</p>
<p> </p>
<p>각 값의 배수에서 mid보다 작은 값의 개수를 보는 것이다.</p>
<p>1 ... n</p>
<p>2 4 6 ... 2*n</p>
<p>3 6 9 ... 3*n</p>
<p>...</p>
<p>이 값은 </p>
<p><span>tmp=</span><span>0</span></p>
<p><span>   </span><span>for</span><span> i </span><span>in</span><span> </span><span>range</span><span>(</span><span>1</span><span>,n+</span><span>1</span><span>):</span></p>
<p><span>      tmp+=</span><span>min</span><span>(mid//i,n)</span></p>
<p><span>   </span><span>return</span><span> tmp</span></p>
<p><span>이렇게 셀 수 있다.</span></p>
<p> </p>
<p><span>만약 tmp의 값이 k보다 작다면 front = mid+1로 옮기고</span><span></span></p>
<p><span>그게 아니라면 rear = mid+1로 해주면서</span></p>
<p><span>이분탐색을 진행하면 answer 값을 구할 수 있다.</span></p>
<h4><b>소스코드</b></h4>
<pre><code>
import sys
from collections import deque
from heapq import heappop,heappush
import copy
input=sys.stdin.readline

def check(n,mid):
   tmp=0
   for i in range(1,n+1):
      tmp+=min(mid//i,n)
   return tmp

if __name__ == "__main__":
   n=int(input())
   k=int(input())
   front,rear=1,k
   answer=0
   while rear&gt;=front:
      mid = (front+rear)//2
      res =check(n,mid)
      if res&gt;=k:
         answer=mid
         rear=mid-1
      else:
         front = mid+1
   print(answer)
</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/127">Tistory (2020-06-04)</a></small></p>
