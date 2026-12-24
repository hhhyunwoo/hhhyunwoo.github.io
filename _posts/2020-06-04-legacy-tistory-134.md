---
layout: "post"
title: "[파이썬] <백준 알고리즘> 1920번 \"수 찾기\""
date: "2020-06-04 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-134/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/134"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p><span>N개의 정수 A[1], A[2], …, A[N]이 주어져 있을 때, 이 안에 X라는 정수가 존재하는지 알아내는 프로그램을 작성하시오.</span></p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에 자연수 N(1≤N≤100,000)이 주어진다. 다음 줄에는 N개의 정수 A[1], A[2], …, A[N]이 주어진다. 다음 줄에는 M(1≤M≤100,000)이 주어진다. 다음 줄에는 M개의 수들이 주어지는데, 이 수들이 A안에 존재하는지 알아내면 된다. 모든 정수의 범위는 -2</span>31<span><span> </span>보다 크거나 같고 2</span>31<span>보다 작다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>M개의 줄에 답을 출력한다. 존재하면 1을, 존재하지 않으면 0을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p><span>당연히 브루트포스로 풀면 안되니깐 정답률이 28프로겠지??</span></p>
<p> </p>
<p><span>이분탐색느낌..</span></p>
<p> </p>
<p><span>솔직히 이분탐색이라는 힌트만 얻으면 쉽게 풀수 있는 문제이다.</span></p>
<p> </p>
<p><span>입력받는 arr값을 정렬해준 다음 이분탐색으로 log(n)의 시간복잡도로 n개를 풀면 nlog(n)이니깐 충분히 가능!</span></p>
<p> </p>
<p> </p>
<p><span>이진탐색 문제가 진짜 꼬아서 나오면 정말 답도 없게 어려울 듯 하다..</span></p>
<p>많이 풀어보자!</p>
<p> </p>
<h4><b>소스코드</b></h4>
<pre><code>

import sys
import operator
input=sys.stdin.readline

def find(target,arr):
   front,rear=0,len(arr)-1
   flag=0
   while rear&gt;=front:
      mid=(front+rear)//2
      if arr[mid] &gt;= target:
         if arr[mid]==target:
            flag=1
            break
         rear=mid-1
      else:
         front=mid+1
   return flag

if __name__ == "__main__":
   n=int(input())
   arr1=list(map(int,input().split()))
   m=int(input())
   arr2=list(map(int,input().split()))

   arr1=sorted(arr1)
   for a in arr2:
      print(find(a,arr1))

</code></pre>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/134">Tistory (2020-06-04)</a></small></p>
