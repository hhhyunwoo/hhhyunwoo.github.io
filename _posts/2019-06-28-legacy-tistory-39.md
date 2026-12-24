---
layout: "post"
title: "<알고리즘> 2875번 \"대회 or 인턴\""
date: "2019-06-28 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-39/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/39"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>아주 간단한 그리디 문제이다.</p>
<p>k1과 k2로 나머지 값을 </p>
<p>k1 <span>=</span> n <span>-</span> <span>2</span> <span>*</span> i</p>
<p>k2 <span>=</span> m <span>-</span> i</p>
<p>이렇게 잡아주고 i를 ++해주며 반복문을 돌렸다.</p>
<p>만약에 </p>
<p><span>if</span><span> (k1 </span><span>&lt;</span><span> </span><span>0</span><span> </span><span>|</span><span>|</span><span> k2 </span><span>&lt;</span><span> </span><span>0</span><span> </span><span>|</span><span>|</span><span> (k1 </span><span>+</span><span> k2 </span><span>&lt;</span><span> k))</span></p>
<p><span>라면 종료해주고 이전의 MAX값을  출력한다.</span></p>
<p> </p>
<table>
<tbody>
<tr>
<td>
<p>1</p>
<p>2</p>
<p>3</p>
<p>4</p>
<p>5</p>
<p>6</p>
<p>7</p>
<p>8</p>
<p>9</p>
<p>10</p>
<p>11</p>
<p>12</p>
<p>13</p>
<p>14</p>
<p>15</p>
<p>16</p>
<p>17</p>
<p>18</p>
<p>19</p>
<p>20</p>
<p>21</p>
</td>
<td>
<p><span>#define</span> _CRT_SECURE_NO_WARNINGS</p>
<p><span>#include</span> <span>&lt;</span>stdio.h<span>&gt;</span></p>
<p><span>#include</span> <span>&lt;</span>stdlib.h<span>&gt;</span></p>
<p> </p>
<p><span>int</span> main() {</p>
<p>    <span>int</span> n, m, k;</p>
<p>    <span>int</span> k1, k2;<span>//k1은 여자나머지, k2는 남자나머지</span></p>
<p>    <span>scanf</span>(<span>"%d %d %d"</span>, <span>&amp;</span>n, <span>&amp;</span>m, <span>&amp;</span>k);</p>
<p>    <span>int</span> MAX <span>=</span> <span>-</span><span>1</span>, i <span>=</span> <span>0</span>;</p>
<p>    <span>while</span> (<span>1</span>) {</p>
<p>        k1 <span>=</span> n <span>-</span> <span>2</span> <span>*</span> i;</p>
<p>        k2 <span>=</span> m <span>-</span> i;</p>
<p>        <span>if</span> (k1 <span>&lt;</span> <span>0</span> <span>|</span><span>|</span> k2 <span>&lt;</span> <span>0</span> <span>|</span><span>|</span> (k1 <span>+</span> k2 <span>&lt;</span> k))</p>
<p>            <span>break</span>;</p>
<p>        </p>
<p>        <span>if</span> (i <span>&gt;</span> MAX)</p>
<p>            MAX <span>=</span> i;</p>
<p>        i<span>+</span><span>+</span>;</p>
<p>    }</p>
<p>    <span>printf</span>(<span>"%d"</span>, MAX);</p>
<p>}</p>
<p><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></p>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/39">Tistory (2019-06-28)</a></small></p>
