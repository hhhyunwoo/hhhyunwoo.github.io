---
layout: "post"
title: "<알고리즘> 2217번 \"로프\""
date: "2019-06-26 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-37/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/37"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>생각보다 시간이 꽤 오래 걸렸다.........</p>
<p>맨첨에 이중포문으로 O(n^2)로 계속 접근하니깐 시간초과가 계속 떴다.</p>
<p>0000000000000000</p>
<p>0000000000000000 이렇게 있으면 그냥 하나하나마다 자기 값보다 큰 값들을 비교하며 count 해서 계산했었는데 시간초과 계속 떴다.</p>
<p>ㅠㅠ </p>
<p>그래서 sorting 을 사용해서 조금 더 생각하며 풀었다.</p>
<p>어짜피 로프에 들어가는 무게는 동일하므로 k 값을 n-i로 잡아서 하니 바로 풀렸따 ....</p>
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
<p>42</p>
<p>43</p>
<p>44</p>
<p>45</p>
<p>46</p>
<p>47</p>
<p>48</p>
<p>49</p>
<p>50</p>
<p>51</p>
<p>52</p>
</td>
<td>
<p><span>#define</span> _CRT_SECURE_NO_WARNINGS</p>
<p><span>#include</span> <span>&lt;</span>stdio.h<span>&gt;</span></p>
<p><span>#include</span> <span>&lt;</span>stdlib.h<span>&gt;</span></p>
<p> </p>
<p><span>int</span> <span>*</span>arr;</p>
<p> </p>
<p><span>void</span> quick(<span>int</span> left, <span>int</span> right) {</p>
<p>    <span>int</span> i, j, pivot, temp;</p>
<p>    <span>if</span> (left <span>&lt;</span> right) {</p>
<p>        i <span>=</span> left;</p>
<p>        j <span>=</span> right <span>+</span> <span>1</span>;</p>
<p>        pivot <span>=</span> arr[left];</p>
<p>        <span>do</span> {</p>
<p>            <span>do</span> i<span>+</span><span>+</span>; <span>while</span> (arr[i] <span>&lt;</span> pivot);</p>
<p>            <span>do</span> j<span>-</span><span>-</span>; <span>while</span> (arr[j] <span>&gt;</span> pivot);</p>
<p>            <span>if</span> (i <span>&lt;</span> j) {</p>
<p>                temp <span>=</span> arr[i];</p>
<p>                arr[i] <span>=</span> arr[j];</p>
<p>                arr[j] <span>=</span> temp;</p>
<p>            }</p>
<p>        } <span>while</span> (i <span>&lt;</span> j);</p>
<p>        temp <span>=</span> arr[left];</p>
<p>        arr[left] <span>=</span> arr[j];</p>
<p>        arr[j] <span>=</span> temp;</p>
<p> </p>
<p>        quick(left, j <span>-</span> <span>1</span>);</p>
<p>        quick(j <span>+</span> <span>1</span>, right);</p>
<p>    }</p>
<p>}</p>
<p> </p>
<p><span>int</span> main() {</p>
<p>    <span>int</span> cnt <span>=</span> <span>0</span>;</p>
<p>    <span>int</span> i,j,temp;</p>
<p>    <span>int</span> max <span>=</span> <span>0</span>;</p>
<p>    <span>int</span> num;</p>
<p>    <span>scanf</span>(<span>"%d"</span>, <span>&amp;</span>num);</p>
<p>    arr <span>=</span> (<span>int</span><span>*</span>)<span>malloc</span>(<span>sizeof</span>(<span>int</span>)<span>*</span>(num<span>+</span><span>1</span>));</p>
<p>    <span>for</span> (i <span>=</span> <span>0</span>; i <span>&lt;</span> num; i<span>+</span><span>+</span>) </p>
<p>        <span>scanf</span>(<span>"%d"</span>, <span>&amp;</span>arr[i]);</p>
<p> </p>
<p>    quick(<span>0</span>, num);</p>
<p>    </p>
<p>    <span>for</span> (i <span>=</span> <span>1</span>; i <span>&lt;</span><span>=</span> num; i<span>+</span><span>+</span>) {</p>
<p>        <span>if</span> (max <span>&lt;</span> (num <span>-</span> i<span>+</span><span>1</span>)<span>*</span> arr[i])</p>
<p>            max <span>=</span> (num <span>-</span> i<span>+</span><span>1</span>)<span>*</span>arr[i];</p>
<p>    }</p>
<p> </p>
<p>    <span>printf</span>(<span>"%d"</span>, max);</p>
<p> </p>
<p>    </p>
<p>    <span>return</span> <span>0</span>;</p>
<p>}</p>
<p><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></p>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/37">Tistory (2019-06-26)</a></small></p>
