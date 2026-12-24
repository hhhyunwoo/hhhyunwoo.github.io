---
layout: "post"
title: "<자바> String.substring() 메소드 사용법"
date: "2018-07-09 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-19/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/19"
legacy_original_category: "IT/자바"
---

<div class="legacy-article">
<p><span><b><span>String.substring() 메소드 사용법</span></b></span></p>
<p><span><b><span> </span></b></span></p>
<p><span><span><span><b><span></span></b><span>String 클래스에는 매우 많은 메소드가 존재한다. </span></span></span></span></p>
<p><span><span><span><span>그 중 substring()이라는 문자열을 자를 때 유용하게 사용되는 메소드를 배워보자.</span></span><br/></span></span></p>
<p><span><span><span> </span></span></span></p>
<p><span><span>substring에는 두가지 생성자가 있다.</span></span></p>
<p><span><span> </span></span></p>
<p><span><span><b>첫번째로, 파라미터가 한개인 경우이다.</b></span></span></p>
<p><figure><span><img alt="&lt;자바&gt; String.substring() 메소드 사용법 (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/0796c3bd14c84429e09e52d1.png"/></span></figure>
</p>
<p><span>이경우의 파라미터는 int 형으로 substring하고자 하는 문자열의 앞에서 부터 몇번째 위치인지를 지정하는 값이다. </span></p>
<p><span>그렇게 입력받은 파라미터값을 포함하여 그 이후의 모든 문자열을 리턴시키는 것이다.</span></p>
<p> </p>
<p><span>예를 들어</span></p>
<p><figure><span><img alt="&lt;자바&gt; String.substring() 메소드 사용법 (원문 이미지 2)" loading="lazy" src="/assets/img/legacy/db40cb6b69e63ae5044db947.png"/></span></figure>
</p>
<p> </p>
<p><span>일때, "llo" 3번째부터 출력하고 싶으면 "l"의 index값인 2를 인자로 넣어주게 되면 출력은</span></p>
<p><span> </span></p>
<p><figure><span><img alt="&lt;자바&gt; String.substring() 메소드 사용법 (원문 이미지 3)" loading="lazy" src="/assets/img/legacy/eee89f8ee225fd563b36a503.png"/></span></figure>
</p>
<p> </p>
<p><span>이렇게 나오게 된다.</span></p>
<p> </p>
<p> </p>
<p> </p>
<p><span><b>두번째 경우는 파라미터 값이 두개일때이다.</b></span></p>
<p><figure><span><img alt="&lt;자바&gt; String.substring() 메소드 사용법 (원문 이미지 4)" loading="lazy" src="/assets/img/legacy/be05c2851a0125da200f75e3.png"/></span></figure>
</p>
<p><span>생성자는 이러하다.</span></p>
<p><span>두가지 파라미터는 똑같이 int형 이다.</span></p>
<p><span> </span></p>
<p><span>첫번째 입력값은 문자열의 시작부분을 지정해주는 것이다. </span></p>
<p><span>두번째 입력값은 가저올 문자열의 끝 부분을 지정하는 것이다.</span></p>
<p><span> </span></p>
<p><span>예를 들어 </span></p>
<p><figure><span><img alt="&lt;자바&gt; String.substring() 메소드 사용법 (원문 이미지 5)" loading="lazy" src="/assets/img/legacy/17cf4ac1a5f722b09fbe42d4.png"/></span></figure>
</p>
<p><span>이라면 어떤 값이 리턴될까??</span></p>
<p> </p>
<p> </p>
<p><figure><span><img alt="&lt;자바&gt; String.substring() 메소드 사용법 (원문 이미지 6)" loading="lazy" src="/assets/img/legacy/6c4566f9eabe10719d1312c6.png"/></span></figure>
</p>
<p><span>index값이 2인 "l</span><span>"부터 index값이 4인 "o"전까지의 값인 "ll"이 리턴된다.</span></p>
<p><span> </span></p>
<p><span> </span></p>
<p> </p>
<p><span>상당히 많이쓰이는 Stri</span><span>ng클래스의 메서드이므로 꼭 알아둬야 할 것 같다.</span></p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/19">Tistory (2018-07-09)</a></small></p>
