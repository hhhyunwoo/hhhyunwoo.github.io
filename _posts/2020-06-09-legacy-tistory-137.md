---
layout: "post"
title: "[파이썬] <파이썬 문법> Counter 모듈 사용하기"
date: "2020-06-09 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-137/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/137"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h3><b>[파이썬] &lt;파이썬 문법&gt; Counter 모듈 사용하기</b></h3>
<p> </p>
<p>파이썬에서는 list의 요소의 개수를 세어주는 Counter 모듈이 존재한다.</p>
<p> </p>
<p>Counter 모듈과 일반 list.count(a)는 차이가 존재한다.</p>
<p>단순히 list에서 제공하는 count 함수를 사용하면 return 값이 파라미터의 개수가 된다.</p>
<p> </p>
<p>즉 ,</p>
<p>arr = [1,2,2,3,3]</p>
<p>arr.count(2) -&gt; 2</p>
<p>이렇게 된다.</p>
<p> </p>
<p>만약 list의 모든 값을 각각 count한 list나 dictionary가 필요하다면 Counter 모듈이 매우 효율적이다.</p>
<p> </p>
<p>Counter 를 쓸 때는 </p>
<p>Collection 모듈로부터 import 를 해주어야한다.</p>
<p> </p>
<p>from collections import Counter</p>
<p> </p>
<p> </p>
<h4><b>*Counter</b></h4>
<p> </p>
<p>arr = [6, 3, 2, 10, 10, 10, -10, -10, 7, 3]</p>
<p>일때</p>
<p>단순하게 Counter(arr)를 하면 어떤 값을 return 할까?</p>
<p><figure><span><img alt="[파이썬] &lt;파이썬 문법&gt; Counter 모듈 사용하기 (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/83c46ad25d67f5c7056de9ed.png"/></span></figure>
</p>
<p>이렇게 Counter를 리턴한다.</p>
<p> </p>
<p>만약 이 값을 좀 더 쉽게 사용하려면 </p>
<p>arr = dict(Counter(arr))</p>
<p>이렇게 dictionary로 변환을 하면 </p>
<p><figure><span><img alt="[파이썬] &lt;파이썬 문법&gt; Counter 모듈 사용하기 (원문 이미지 2)" loading="lazy" src="/assets/img/legacy/af1399438acb29bbf508900b.png"/></span></figure>
</p>
<p>이렇게 쉽게 사용할 수 있게 나온다.</p>
<p> </p>
<p> </p>
<p> </p>
<p> </p>
<p>그렇다면 여기서 최댓값을 찾으려면 어떻게 해야할까?</p>
<p> </p>
<p> </p>
<h4><b>*Counter.most_common</b></h4>
<p> </p>
<p> </p>
<p><figure><span><img alt="[파이썬] &lt;파이썬 문법&gt; Counter 모듈 사용하기 (원문 이미지 3)" loading="lazy" src="/assets/img/legacy/941fc97c86cecc6735d3ce59.png"/></span></figure>
</p>
<p>Counter 모듈의 most_common 함수를 사용하면 된다.</p>
<p>이렇게 하면 출력은</p>
<p><figure><span><img alt="[파이썬] &lt;파이썬 문법&gt; Counter 모듈 사용하기 (원문 이미지 4)" loading="lazy" src="/assets/img/legacy/9bcc28c8df0e81559b9971a8.png"/></span></figure>
</p>
<p> </p>
<p>최댓값부터 자동으로 정렬이 되어서 값과 개수가 Tuple로 만들어진 후 출력된다!</p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/137">Tistory (2020-06-09)</a></small></p>
