---
layout: "post"
title: "[파이썬] <백준 알고리즘> 9251번 \"LCS\" (최장 공통 부분 수열 찾기)"
date: "2020-06-05 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-139/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/139"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>LCS(Longest Common Subsequence, 최장 공통 부분 수열)문제는 두 수열이 주어졌을 때, 모두의 부분 수열이 되는 수열 중 가장 긴 것을 찾는 문제이다.</p>
<p>예를 들어, ACAYKP와 CAPCAK의 LCS는 ACAK가 된다.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄과 둘째 줄에 두 문자열이 주어진다. 문자열은 알파벳 대문자로만 이루어져 있으며, 최대 1000글자로 이루어져 있다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 입력으로 주어진 두 문자열의 LCS의 길이를 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>아주 유명한 LCS 문제이다.</p>
<p><span>맨첨에 LIS 알고리즘 푸는 방법으로 접근했다.</span></p>
<p><span>1차원 DP로 그렇게 했더니 테스트 케이스는 다 맞았는데 </span></p>
<p><span>예를들어</span></p>
<p><span>ABCD</span></p>
<p><span>DBCA</span></p>
<p><span>같은 경우는 A가 젤 끝 A와 다시 비교되어서 B를 다시 보지 못한다.</span></p>
<p> </p>
<p><span>따라서 dp가 1차원이 아닌 2차원이 되어야한다.</span></p>
<p><span>그래서 새로운 알고리즘으로 다시 접근해야했다.</span></p>
<p> </p>
<p><span>알고리즘의 원리에 대해서는 다른 블로그 포스팅에서 너무 잘 나와있어서 참고하기가 좋았다.</span></p>
<p><span>2차원 DP를 만들면서</span></p>
<p><span>for</span><span> y </span><span>in</span><span> </span><span>range</span><span>(</span><span>1</span><span>,</span><span>len</span><span>(arr2)+</span><span>1</span><span>):</span></p>
<p><span>      </span><span>for</span><span> x </span><span>in</span><span> </span><span>range</span><span>(</span><span>1</span><span>,</span><span>len</span><span>(arr1)+</span><span>1</span><span>):</span></p>
<p><span>         </span><span>if</span><span> arr2[y-</span><span>1</span><span>]==arr1[x-</span><span>1</span><span>]:</span></p>
<p><span>            dp[y][x]=dp[y-</span><span>1</span><span>][x-</span><span>1</span><span>]+</span><span>1</span></p>
<p><span>         </span><span>else</span><span>:</span></p>
<p><span>            dp[y][x]=</span><span>max</span><span>(dp[y-</span><span>1</span><span>][x],dp[y][x-</span><span>1</span><span>])</span></p>
<p> </p>
<p><span>이렇게 수행해주면 된다.</span></p>
<p><span>즉, 값이 같다면 이전 (좌측 대각선 값)에 +1을 해주고</span></p>
<p>값이 다르다면 왼쪽값과 위쪽값의 최대값을 가지고 오면된다.</p>
<p> </p>
<p>나중에 LCS 알고리즘에 대해 다시 한번 정리해야겠다!</p>
<p> </p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>
import sys
from collections import deque
import copy
input=sys.stdin.readline
INF=sys.maxsize

if __name__ == "__main__":
   arr1=list(input().rstrip())
   arr2=list(input().rstrip())
   dp=[[0 for _ in range(len(arr1)+1)] for _ in range(len(arr2)+1)]
   for y in range(1,len(arr2)+1):
      for x in range(1,len(arr1)+1):
         if arr2[y-1]==arr1[x-1]:
            dp[y][x]=dp[y-1][x-1]+1
         else:
            dp[y][x]=max(dp[y-1][x],dp[y][x-1])
   print(dp[-1][-1])

</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/139">Tistory (2020-06-05)</a></small></p>
