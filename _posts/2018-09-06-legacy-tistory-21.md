---
layout: "post"
title: "<알고리즘> \"가장 긴 팰린드롬 찾기\""
date: "2018-09-06 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-21/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/21"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p><b><span>가장 긴 팰린드롬 찾기</span></b></p>
<p><b><span> </span></b></p>
<p>앞뒤를 뒤집어도 똑같은 문자열을 팰린드롬(Palindrome)이라고 한다.</p>
<p> </p>
<p>문제는 이러하다. (출처 - programmers.co.kr/)</p>
<p><figure><span><img alt="&lt;알고리즘&gt; &quot;가장 긴 팰린드롬 찾기&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/9d7af72cdb9e3c10520e8e83.png"/></span></figure>
<figure><span><img alt="&lt;알고리즘&gt; &quot;가장 긴 팰린드롬 찾기&quot; (원문 이미지 2)" loading="lazy" src="/assets/img/legacy/45184c68dc9cce1233bead8d.png"/></span></figure>
</p>
<p> </p>
<p>처음 봤을때 어떤 알고리즘을 써야하는지 1도 감이 안와서 그냥 무작정 해봤다. </p>
<p> </p>
<p>비교할 substring의 길이를 i로 잡고 쭉쭉 늘려가며 막 비교를 해보았다.</p>
<p>i를 짝수, 홀수로 나눠서 홀수만 먼저 구현해보았다.     </p>
<p><figure><span><img alt="&lt;알고리즘&gt; &quot;가장 긴 팰린드롬 찾기&quot; (원문 이미지 3)" loading="lazy" src="/assets/img/legacy/cae75ea2c7aedaac091dec10.png"/></span></figure>
</p>
<p> </p>
<p>좀 멍청한 방법이지만 그냥 다 비교해봤다.</p>
<p>홀수는 내가 만든 테스트에서는 잘 구현되는 것 처럼 보였다. ㅎㅎㅎ </p>
<p>그다음, 길이가 짝수일때를 구현하려고 하니깐, 너무 막막한거였다. </p>
<p>그래서 다른 사람들의 풀이를 조금 도움받아서 풀어보려고 구글링을 조금 해봤다.ㅎㅎ</p>
<p> </p>
<p>먼저 보통 팰린드롬 문제에서 사용하는 알고리즘은 </p>
<h2>Manacher's algorithm <span>이다.</span></h2>
<div><span> </span></div>
<div><span>한번 정리를 해보겠다. (사실 아직도 이 알고리즘이 이해가 안가는 부분이다. )</span></div>
<div><span> </span></div>
<div><span> </span></div>
<div><span>manacher의 알고리즘은 시간복잡도가 O(n)이라는 점에서 좋다. </span></div>
<div><span> </span></div>
<div><span>위에서 내가 사용한 방법의 시간복잡도는 O(n^2)으로 보이는데 훨씬 좋은 방법이다.</span></div>
<div><span> </span></div>
<div><figure><span><img alt="&lt;알고리즘&gt; &quot;가장 긴 팰린드롬 찾기&quot; (원문 이미지 4)" loading="lazy" src="/assets/img/legacy/a495ba0083887137db862705.png"/></span></figure>
<p>(출처 - algospot)</p>
<p> </p>
<p>이러한 알고리즘은 각 문자의 중심으로 하는 팰린드롬을 사용하기 때문에 String의 길이가 짝수인 경우는 확인이 불가능하다. </p>
<p>하지만 각 글자 사이에 더미 문자를 끼워넣어서 <span>'a#b#c#d#d#c#b#a' </span>꼴로 만들고 풀면 풀 수 있다.</p>
<p>(알고리즘에 대해 좀 이해가 안가는 부분이다. 더 알아 봐야겠다 ㅠㅠ)</p>
<p> </p>
<p> </p>
<p> </p>
<p> </p>
<span><br/></span></div>
<div><span> </span></div>
<p> </p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/21">Tistory (2018-09-06)</a></small></p>
