---
layout: "post"
title: "[파이썬] <백준 알고리즘> 1038번 \"감소하는 수\""
date: "2020-06-04 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-126/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/126"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span>음이 아닌 정수 X의 자릿수가 가장 큰 자릿수부터 작은 자릿수까지 감소한다면, 그 수를 감소하는 수라고 한다. 예를 들어, 321과 950은 감소하는 수지만, 322와 958은 아니다. N번째 감소하는 수를 출력하는 프로그램을 작성하시오. 0은 0번째 감소하는 수이고, 1은 1번째 감소하는 수이다. 만약 N번째 감소하는 수가 없다면 -1을 출력한다.</span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에 N이 주어진다. N은 1,000,000보다 작거나 같은 자연수 또는 0이다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 N번째 감소하는 수를 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>만만한 DP로 봤는데 생각보다 구현하는데 시간이 많이 걸린 문제??</p>
<p> </p>
<p>음,, 나는 일단 DP로 규칙을  찾았다</p>
<p>1자리수 : 1,2,3,4,5,,,9</p>
<p>2자리수 : 10,[20,21], [30,31,32],,,[90,91,92,93,,,98]</p>
<p>3자리수 : [210], [310,320,321],,,,,</p>
<p>이렇게 나오는 값의 개수를 가지고 이차원 DP를 만들었다.</p>
<p> </p>
<p>'젤 큰 자리수 값'을 col로</p>
<p>'자리수'를 row로 잡으면</p>
<p>1 1 1 1 1 1 1 1 1</p>
<p>1 2 3 4 5 6 7 8 9</p>
<p>0 1 3 6 10 15 21 28 36 45</p>
<p>....</p>
<p>....</p>
<p>0 0 0 0 0 0 0 0 1</p>
<p>마지막값은 9876543210으로</p>
<p>row가 0부터 9까지로 끝이난다.</p>
<p> </p>
<p>점화식은</p>
<p><span>dp[row][col] = dp[row][col-</span><span>1</span><span>]+dp[row-</span><span>1</span><span>][col-</span><span>1</span><span>]</span><span></span></p>
<p><span>이렇게 나온다.</span></p>
<p> </p>
<p><span>이 방식으로 끝까지 2차원 dp를 생성하면 크게 시간이 많이 소요되지 않는다.</span></p>
<p><span>이제 나온 값으로 값을 찾아들어가는데 이부분에서 조금 어려웠다.</span></p>
<p> </p>
<p>재귀함수로 들어갔다.</p>
<p> </p>
<p>예를 들어 250번째 감소하는 수는 8420이다.</p>
<p>그럼 재귀함수에 </p>
<p>자리수 : 4 (즉, row값인 3)</p>
<p>젤 첫번째 수 : 8(즉, col 값인 7)</p>
<p>cnt 수 : 6 (즉 4자리수이고 젤 첫번째 수가 8인 값들 중에 6번째 수라는 의미)</p>
<p>-&gt; 8210 8310 8320 8321 8410 8420</p>
<p>이렇게 6번째 수라는 것이다.</p>
<p>즉, 8*** 을 찾는 것이다.</p>
<p> </p>
<p>다음 재귀에서는 4**을 찾는다.</p>
<p> </p>
<p>이제 2자리만 남았을 때는 넘겨받은 cnt값-1 을 return해준다.</p>
<p> </p>
<p>음,, 좀 복잡하게 짠 것 같지만 구현해서 다행!!</p>
<p> </p>
<p>다른분들도 재귀 및 메모이제이션 기법을 사용해서 간단하게 구현하더라.</p>
<p>재귀가 젤 어려워</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
import sys
from collections import deque
from heapq import heappop,heappush
import copy
input=sys.stdin.readline

res=""

def find_big(dp,row,order):
   tmp=0
   for i in range(0,9):
      tmp += dp[row][i]
      if tmp&gt;=order:
         return i,order-(tmp-dp[row][i])

def check(dp,num,first,second): #dp,자리수,젤큰자리의 수, 몇번째인지
   global res
   if num==1:
      res+=str(first+1)+str(second-1)
      return
   else:
      res+=str(first+1)
      first,second=find_big(dp,num-1,second)
      check(dp,num-1,first,second)

if __name__ == "__main__":
   n=int(input())
   if 10&gt;=n:print(n)
   elif n&gt;1022:
      print(-1)
   else:
      dp=[[0 for _ in range(10)] for _ in range(10)]
      for i in range(1,10):
         dp[0][i-1]=1
      dp[1][0]=1
      row=10
      cnt=10
      flag=0
      dp[0][9],dp[1][9]=9,1
      while flag!=1:
         SUM=0
         for col in range(1,10):
            if col==9: dp[row][col]+=SUM
            else:
               dp[row][col] = dp[row][col-1]+dp[row-1][col-1]
               SUM+=dp[row][col]
               cnt+=dp[row][col]
            if cnt&gt;=n:
               cnt2=n-(cnt-dp[row][col])
               flag=1
               break
         row+=1

      #row + 1 자리수, col+1 젤 첫번째 수, cnt2번째 수
      check(dp,row-1,col,cnt2)

      print(res)

</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/126">Tistory (2020-06-04)</a></small></p>
