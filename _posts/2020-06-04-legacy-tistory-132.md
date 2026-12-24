---
layout: "post"
title: "[파이썬] <파이썬 문법> 딕셔너리 정렬하기"
date: "2020-06-04 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-132/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/132"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h3><b><span>[딕셔너리 Sorting하기]</span></b></h3>
<p> </p>
<p> </p>
<p><span>딕셔너리는 Key : Value 로 구성되어있다.</span></p>
<p> </p>
<h4><b><span>*key값을 기준으로 정렬</span></b></h4>
<p> </p>
<p><span>arr = {1:0, 2:1, 3:2}</span></p>
<p><span>arr=sorted(arr.items()) </span></p>
<p><span>로 하면 정렬이 된다.</span></p>
<p><br/><br/><br/></p>
<p><span>하지만 Value 값으로 정렬을 하고 싶으면 조금 복잡하다....</span></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b><span>*<span>Value </span>값을 기준으로 정렬</span></b></h4>
<p> </p>
<p><span>먼저 </span></p>
<p><span>import operator를 해준다.</span></p>
<p> </p>
<p><span>arr = {1:0, 2:1, 3:2}</span></p>
<p><span>arr=sorted(arr.items(), key=key=operator.itemgetter(1))</span></p>
<p> </p>
<p><span>이렇게 해준다.</span></p>
<p><span>operator.itemgetter(1)의 의미는</span></p>
<p><span>item 값이 (1,0)</span></p>
<p><span>이렇게 key, value 를 리턴해주는데 </span></p>
<p><span>item 값의 1번째 인덱스 값을 기준으로 소팅하겠다는 뜻이다!!</span></p>
<p> </p>
<p><span>따라서 우리가 원하는 value 를 기준으로 정렬하기 위해서는 itemgetter(1)을 해주면 된다.</span></p>
<p> </p>
<p><span>똑같은 방식으로 key 기준 정렬을 하고 싶으면 operator.itemgetter(0)을 수행하면 된다.</span></p>
<p> </p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/132">Tistory (2020-06-04)</a></small></p>
