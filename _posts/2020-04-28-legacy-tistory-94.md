---
layout: "post"
title: "<SWEA알고리즘> 4008번 \"숫자 만들기\""
date: "2020-04-28 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-94/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/94"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<p> </p>
<hr/>
<p><span><span><span>선표는 게임을 통해 사칙 연산을 공부하고 있다.</span></span></span></p>
<p><span><span><span>N</span></span><span><span>개의 숫자가 적혀 있는 게임 판이 있고</span></span><span><span>, +, -, x, /<span> </span></span></span><span><span>의 연산자 카드를 숫자 사이에 끼워 넣어 다양한 결과 값을 구해보기로 했다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>수식을 계산할 때<span> </span></span><b><span>연산자의 우선 순위는 고려하지 않고 왼쪽에서 오른쪽으로 차례대로 계산</span></b></span><span><span>한다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>예를 들어 1, 2, 3<span> </span></span></span><span><span>이 적힌 게임 판에</span></span><span><span><span> </span>+</span></span><span><span>와</span></span><span><span><span> </span>x</span></span><span><span>를 넣어</span></span><span><span><span> </span>1 + 2 * 3</span></span><span><span>을 만들면</span></span><span><span><span> </span>1 + 2</span></span><span><span>를 먼저 계산하고 그 뒤에</span></span><span><span><span> </span>*<span> </span></span></span><span><span>를 계산한다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>즉 1+2*3</span></span><span><span>의 결과는</span></span><span><span><span> </span>9</span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><span><span><span>주어진 연산자 카드를 사용하여 수식을 계산했을 때 그 결과가 최대가 되는 수식과 최소가 되는 수식을 찾고,<span> </span></span></span><span><span>두 값의 차이를 출력하시오</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><b><span><span><span>[</span></span><span><span>예시</span></span><span><span>]</span></span></span></b></p>
<p><span><span><span>[Figure 1]<span> </span></span></span><span><span>과 같이</span></span><span><span><span> </span>[3,5,3,7,9]</span></span><span><span>가 적힌 숫자판과</span></span><span><span><span> </span>[‘+’ 2</span></span><span><span>개</span></span><span><span>, ‘-‘ 1</span></span><span><span>개</span></span><span><span>, ‘/’ 1</span></span><span><span>개</span></span><span><span>]</span></span><span><span>의 연산자 카드가 주어진 경우를 생각해보자</span></span><span><span>.</span></span></span></p>
<p><figure><span><img alt="&lt;SWEA알고리즘&gt; 4008번 &quot;숫자 만들기&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/c742bf48ada93d0303d316b6.png"/></span></figure>
</p>
<p><b><span><span><span>[Figure 1]</span></span></span></b></p>
<p><span><span><span> </span></span></span></p>
<p><span><span><span>아래 [Table 1]</span></span><span><span>은 만들 수 있는 수식과 계산 결과이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>                   </span></span></span></p>
<table>
<tbody>
<tr>
<td>
<p><span><span><span><span>수식</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>수식의 계산 결과</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 + 5 + 3 - 7 / 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>0</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 + 5 + 3 / 7 - 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>-8</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 + 5 - 3 + 7 / 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>1</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 + 5 - 3 / 7 + 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>9</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 + 5 / 3 + 7 - 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>0</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 + 5 / 3 - 7 + 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>4</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 / 5 + 3 + 7 - 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>1</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 / 5 + 3 - 7 + 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>5</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 / 5 - 3 + 7 + 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>13</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 - 5 + 3 + 7 / 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>0</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 - 5 + 3 / 7 + 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>9</span></span></span></span></p>
</td>
</tr>
<tr>
<td>
<p><span><span><span><span>3 - 5 / 3 + 7 + 9</span></span></span></span></p>
</td>
<td>
<p><span><span><span><span>16</span></span></span></span></p>
</td>
</tr>
</tbody>
</table>
<p><span><span><span>                                  <span> </span><b>[Table 1]</b></span></span></span><br/> </p>
<p><span><span><span>이 경우 최댓값은 3 - 5 / 3 + 7 + 9 = 16,<span> </span></span></span><span><span>최솟값은</span></span><span><span><span> </span>3 + 5 + 3 / 7 - 9 = -8<span> </span></span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>즉 결과는 최댓값과 최솟값의 차이 ( 16 - ( -8 ) )<span> </span></span></span><span><span>로</span></span><span><span><span> </span>24<span> </span></span></span><span><span>가 답이 된다</span></span><span><span>.</span></span></span></p>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>Input</b></h4>
<p> </p>
<hr/>
<p><b><span><span><span>[</span></span><span><span>제약사항</span></span><span><span>]</span></span></span></b></p>
<p><span><span><span>1.<span> </span></span></span><span><span>시간 제한</span></span><span><span><span> </span>:<span> </span></span></span><span><span>최대</span></span><span><span><span> </span>50<span> </span></span></span><span><span>개 테스트 케이스를 모두 통과하는 데</span></span><span><span><span> </span>C / C++ / Java<span> </span></span></span><span><span>모두</span></span><span><span><span> </span>3<span> </span></span></span><span><span>초</span></span></span></p>
<p><span><span><span>2.<span> </span></span></span><span><span>게임 판에 적힌 숫자의 개수</span></span><span><span><span> </span>N<span> </span></span></span><span><span>은</span></span><span><span><span> </span>3<span> </span></span></span><span><span>이상<span> </span></span></span><span><span>12<span> </span></span></span><span><span>이하의 정수이다</span></span><span><span>. ( 3<span> </span></span></span><span><span>≤ N<span> </span></span></span><span><span>≤<span> </span></span></span><span><span>12 )</span></span></span></p>
<p><span><span><span>3.<span> </span></span></span><span><span>연산자 카드 개수의 총 합은 항상 N - 1<span> </span></span></span><span><span>이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>4.<span> </span></span></span><span><span>게임 판에 적힌 숫자는 1<span> </span></span></span><span><span>이상</span></span><span><span><span> </span>9<span> </span></span></span><span><span>이하의 정수이다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>5.<span> </span></span></span><span><span>수식을 완성할 때 각 연산자 카드를 모두 사용해야 한다</span></span><span><span>..</span></span></span></p>
<p><span><span><span>6.<span> </span></span></span><span><span>숫자와 숫자 사이에는 연산자가</span></span><span><span><span> </span>1<span> </span></span></span><span><span>개만 들어가야 한다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>7.<span> </span></span></span><span><span>완성된 수식을 계산할 때 연산자의 우선 순위는 고려하지 않고</span></span><span><span>,<span> </span></span></span><span><span>왼쪽에서 오른쪽으로 차례대로 계산한다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>8.<span> </span></span></span><span><span>나눗셈을 계산 할 때 소수점 이하는 버린다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>9. 입력으로 주어지는 숫자의 순서는 변경할 수 없다.</span></span></span></p>
<p><span><span><span>10.<span> </span></span></span><span><span>연산 중의 값은 -100,000,000<span> </span></span></span><span><span>이상</span></span><span><span><span> </span>100,000,000<span> </span></span></span><span><span>이하임이 보장된다</span></span><span><span>.</span></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><b><span><span><span>[</span></span><span><span>입력</span></span><span><span>]</span></span></span></b></p>
<p><span><span><span>입력의 맨 첫 줄에는 총 테스트 케이스의 개수 T<span> </span></span></span><span><span>가 주어지고</span></span><span><span>,</span></span></span></p>
<p><span><span><span>그 다음 줄부터 T<span> </span></span></span><span><span>개의 테스트 케이스가 주어진다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>각 테스트 케이스의 첫 번째 줄에는 숫자의 개수 N<span> </span></span></span><span><span>이 주어진다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>다음 줄에는 '+', '-', '*', '/'<span> </span></span></span><span><span>순서대로 연산자 카드의 개수가 공백을 사이에 두고 주어진다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>다음 줄에는 수식에 들어가는 N<span> </span></span></span><span><span>개의 숫자가 순서대로 공백을 사이에 두고 주어진다</span></span><span><span>.</span></span></span></p>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>Output</b></h4>
<p> </p>
<hr/>
<p><b><span><span><span>[</span></span><span><span>출력</span></span><span><span>]</span></span></span></b></p>
<p><span><span><span>테스트 케이스 개수만큼 T<span> </span></span></span><span><span>개의 줄에 각각의 테스트 케이스에 대한 답을 출력한다</span></span><span><span>.</span></span></span></p>
<p><span><span><span>각 줄은 "#t"<span> </span></span></span><span><span>로 시작하고 공백을 하나 둔 다음 정답을 출력한다</span></span><span><span>. ( t<span> </span></span></span><span><span>는</span></span><span><span><span> </span>1<span> </span></span></span><span><span>부터 시작하는 테스트 케이스의 번호이다</span></span><span><span>. )</span></span></span></p>
<p><span><span><span>정답은 연산자 카드를 사용하여 만들 수 있는 수식으로 얻은 결과값 중 최댓값과 최솟값의 차이이다.</span></span></span></p>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<p> </p>
<hr/>
<p><span>처음에 바로 순열로 접근했는데 시간초과 계속 뜬다... 백준 문제는 바로 permutation으로 쉽게 풀었는데 ㅜㅜ</span></p>
<p> </p>
<p><span>아마도 ++ 이렇게 겹치는 문자들이 나오면 순열통해서 나온 것들 중에 중복이 매우 많이 발생해서 그런것 같다. 그래서 permutation 값을 set으로 중복 제거하고 계산했는데도 계속 시간초과가 발생하였다.</span></p>
<p><span>permutation 연산자체가 시간이 꽤 걸리는 듯 하다.</span></p>
<p> </p>
<p><span>그래서 조금 헤매다가 결국 dfs로 풀었다....</span></p>
<p> </p>
<p><span>나눗셈 같은 경우 헤매다가 조금 찾아봐서 int(a/b) 이렇게 접근하면 파이썬 형식의 나눗셈이 아니라 우리가 일반적으로 아는 나눗셈 연산이 진행된다.</span></p>
<p> </p>
<p><span>되게 빨리 풀 수 있을 거라 생각했는데 시간이 꽤 걸렸다 ㅜㅜㅜ</span></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>소스코드</b></h4>
<p> </p>
<pre><code>
from itertools import permutations
MAX = -999999999
MIN = 999999999
def dfs(arr, op_list,op):
    global MAX, MIN
    if sum(op_list) == 0:
        MAX = max(MAX,cal(arr,op))
        MIN = min(MIN,cal(arr,op))
        return
    
    for i in range(0,4):
        if op_list[i] != 0:
            op_list[i] -= 1
            op.append(i)
            dfs(arr,op_list,op)
            op.pop()
            op_list[i] += 1


def cal(arr,val):
    sum = arr[0]
    for i in range(0,len(val)):
        if val[i] == 0:
            sum += arr[i+1]
        elif val[i] == 1:
            sum -= arr[i+1]
        elif val[i] == 2:
            sum *= arr[i+1]
        elif val[i] == 3:
            sum = int(sum/arr[i+1])
            
    return sum

if __name__ == "__main__":
    T = int(input())
    for TC in range(1,T+1):
        MAX = -999999999
        MIN = 999999999
        N = int(input())
        op_list = list(map(int,input().split()))
        arr = list(map(int,input().split()))

        dfs(arr,op_list,[])

        print("#%d %d" %(TC,MAX-MIN))
</code></pre>
<p><br/><br/></p>
<h3> </h3>
<p> </p>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/94">Tistory (2020-04-28)</a></small></p>
