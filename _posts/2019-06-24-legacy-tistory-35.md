---
layout: "post"
title: "<알고리즘> 11047번 \"동전 0\""
date: "2019-06-24 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-35/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/35"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>우리 동비나 형님의 말을 따라 그리디알고리즘을 마스터하기 위해 백준 그리디문제를 하루에 몇문제씩 풀 생각으로 열공하고있다. ㅎㅎ</p>
<p>11047번은 아주 쉬운 그리디 문제이다. </p>
<p>숫자도 이상하게 나와서 DP로 풀어야하는 것이 아닌 아주 전형적인 그리디알고리즘 문제!</p>
<p>쉽게 풀린다.!!</p>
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
<p>22</p>
<p>23</p>
<p>24</p>
<p>25</p>
<p>26</p>
<p>27</p>
<p>28</p>
<p>29</p>
<p>30</p>
<p>31</p>
<p>32</p>
</td>
<td>
<p><span>#define</span> _CRT_SECURE_NO_WARNINGS</p>
<p><span>#include</span> <span>&lt;</span>stdio.h<span>&gt;</span></p>
<p><span>#include</span> <span>&lt;</span>stdlib.h<span>&gt;</span></p>
<p> </p>
<p><span>int</span> num;</p>
<p> </p>
<p><span>int</span> main() {</p>
<p>    <span>int</span> k;</p>
<p>    <span>int</span> <span>*</span>arr;</p>
<p>    <span>int</span> cnt <span>=</span> <span>0</span>;</p>
<p>    <span>int</span> a <span>=</span> <span>0</span>;</p>
<p>    <span>int</span> i <span>=</span> <span>0</span>;</p>
<p>    <span>scanf</span>(<span>"%d %d"</span>, <span>&amp;</span>num, <span>&amp;</span>k);</p>
<p>    arr <span>=</span> (<span>int</span><span>*</span>)<span>malloc</span>(<span>sizeof</span>(<span>int</span>)<span>*</span>num);</p>
<p>    <span>for</span> (i <span>=</span> <span>0</span>; i <span>&lt;</span> num; i<span>+</span><span>+</span>)</p>
<p>        <span>scanf</span>(<span>"%d"</span>, <span>&amp;</span>arr[i]);</p>
<p> </p>
<p>    i <span>=</span> num <span>-</span> <span>1</span>;</p>
<p>    <span>while</span> (<span>1</span>) {</p>
<p>        <span>if</span> (k <span>&lt;</span><span>=</span> <span>0</span> <span>|</span><span>|</span> i <span>&lt;</span> <span>0</span>)</p>
<p>            <span>break</span>;</p>
<p>        a <span>=</span> k <span>/</span> arr[i];</p>
<p>        <span>if</span> (a) {</p>
<p>            k <span>-</span><span>=</span> a <span>*</span> arr[i];</p>
<p>            cnt <span>+</span><span>=</span> a;</p>
<p>        }</p>
<p>        <span>else</span></p>
<p>            i<span>-</span><span>-</span>;</p>
<p>    }</p>
<p>    <span>printf</span>(<span>"%d"</span>, cnt);</p>
<p>    <span>return</span> <span>0</span>;</p>
<p>}</p>
<p><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></p>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
<p> </p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/35">Tistory (2019-06-24)</a></small></p>
