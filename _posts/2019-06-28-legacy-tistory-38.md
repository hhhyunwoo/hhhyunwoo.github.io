---
layout: "post"
title: "<알고리즘> 1120번 \"문자열\""
date: "2019-06-28 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-38/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/38"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>간단한 그리디 문제이다.</p>
<p>A 문자열과 B문자열과 비교했을때 동일한 문자의 개수의 MAX값만을 구하면 된다.</p>
<p>예를들어 </p>
<p>A : adaabc</p>
<p>B: aababbc</p>
<p> </p>
<p>일때 </p>
<p>a d a a b c</p>
<p>a a b a b b c</p>
<p>-&gt; 같은 문자 개수 : 3개</p>
<p> </p>
<p>  a d a a b c</p>
<p>a a b a b b c</p>
<p>-&gt; 같은 문자 개수 : 4개</p>
<p> </p>
<p>따라서 이 MAX값을 가지고 계산하면 cnt2 - MAX 가 답이다!!!</p>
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
<p>33</p>
<p>34</p>
<p>35</p>
<p>36</p>
<p>37</p>
<p>38</p>
<p>39</p>
<p>40</p>
<p>41</p>
</td>
<td>
<p><span>#define</span> _CRT_SECURE_NO_WARNINGS</p>
<p><span>#include</span> <span>&lt;</span>stdio.h<span>&gt;</span></p>
<p><span>#include</span> <span>&lt;</span>stdlib.h<span>&gt;</span></p>
<p> </p>
<p><span>int</span> main() {</p>
<p>    <span>char</span> arr1[<span>51</span>] <span>=</span> { <span>'\0'</span>, };</p>
<p>    <span>char</span> arr2[<span>51</span>] <span>=</span> { <span>'\0'</span>, };</p>
<p>    <span>int</span> cnt1 <span>=</span> <span>0</span>, cnt2 <span>=</span> <span>0</span>,count <span>=</span> <span>0</span>;</p>
<p>    <span>int</span> i<span>=</span><span>0</span>, j<span>=</span><span>0</span>,k<span>=</span><span>0</span>;</p>
<p>    <span>int</span> MAX <span>=</span> <span>-</span><span>1</span>;</p>
<p>    <span>int</span> idx;</p>
<p> </p>
<p>    <span>scanf</span>(<span>"%s %s"</span>, arr1, arr2);</p>
<p> </p>
<p>    <span>while</span> (<span>1</span>) {</p>
<p>        <span>if</span> (arr1[i] <span>=</span><span>=</span> <span>'\0'</span>)</p>
<p>            <span>break</span>;</p>
<p>        i<span>+</span><span>+</span>;</p>
<p>        cnt1<span>+</span><span>+</span>;</p>
<p>    }</p>
<p>    i <span>=</span> <span>0</span>;</p>
<p>    <span>while</span> (<span>1</span>) {</p>
<p>        <span>if</span> (arr2[i] <span>=</span><span>=</span> <span>'\0'</span>)</p>
<p>            <span>break</span>;</p>
<p>        i<span>+</span><span>+</span>;</p>
<p>        cnt2<span>+</span><span>+</span>;</p>
<p>    }</p>
<p>    <span>for</span> (i <span>=</span> <span>0</span>; i<span>&lt;</span><span>=</span>cnt2<span>-</span>cnt1; i<span>+</span><span>+</span>) {</p>
<p>        count <span>=</span> <span>0</span>;</p>
<p>        <span>for</span> (j <span>=</span> i, k <span>=</span> <span>0</span>; k <span>&lt;</span> cnt1; j<span>+</span><span>+</span>, k<span>+</span><span>+</span>) {</p>
<p>            <span>if</span> (arr1[k] <span>=</span><span>=</span> arr2[j])</p>
<p>                count<span>+</span><span>+</span>;</p>
<p>        }</p>
<p>        <span>if</span> (count <span>&gt;</span> MAX) {</p>
<p>            MAX <span>=</span> count;</p>
<p>            idx <span>=</span> i;</p>
<p>        }</p>
<p>    }</p>
<p>    <span>//cnt2 - MAX</span></p>
<p>    <span>printf</span>(<span>"%d"</span>, cnt1 <span>-</span> MAX);</p>
<p>}</p>
<p><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></p>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/38">Tistory (2019-06-28)</a></small></p>
