---
layout: "post"
title: "<알고리즘> 11399번 \"ATM\""
date: "2019-06-24 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-34/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/34"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>처음엔 순열을 사용하려고 구글링을 하여 재귀함수를 사용하였다.</p>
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
</td>
<td>
<p><span>#define</span> _CRT_SECURE_NO_WARNINGS</p>
<p><span>#include</span> <span>&lt;</span>stdio.h<span>&gt;</span></p>
<p><span>#include</span> <span>&lt;</span>stdlib.h<span>&gt;</span></p>
<p><span>int</span> arr[<span>1000</span>];</p>
<p><span>int</span> number;</p>
<p><span>int</span> min<span>=</span><span>9999</span>;</p>
<p><span>void</span> swap(<span>int</span> <span>*</span>a, <span>int</span> <span>*</span>b) {</p>
<p>    <span>int</span> temp;</p>
<p>    temp <span>=</span> <span>*</span>a;</p>
<p>    <span>*</span>a <span>=</span> <span>*</span>b;</p>
<p>    <span>*</span>b <span>=</span> temp;</p>
<p>}</p>
<p><span>void</span> makeMin() {</p>
<p>    <span>int</span> cnt <span>=</span> <span>0</span>;</p>
<p>    <span>int</span> sum<span>=</span><span>0</span>;</p>
<p>    <span>for</span> (<span>int</span> i <span>=</span> <span>0</span>; i <span>&lt;</span> number; i<span>+</span><span>+</span>) {</p>
<p>        cnt <span>=</span> <span>0</span>;</p>
<p>        <span>for</span> (<span>int</span> j <span>=</span> <span>0</span>; j <span>&lt;</span><span>=</span> i; j<span>+</span><span>+</span>)</p>
<p>            cnt <span>+</span><span>=</span> arr[j];</p>
<p>        sum <span>+</span><span>=</span> cnt;</p>
<p>    }</p>
<p>    <span>if</span> (min <span>&gt;</span> sum)</p>
<p>        min <span>=</span> sum;</p>
<p>}</p>
<p><span>int</span> permutation(<span>int</span> n, <span>int</span> r) {</p>
<p>    <span>if</span> (r <span>=</span><span>=</span> <span>0</span>) {</p>
<p>        makeMin();</p>
<p>        <span>return</span> <span>0</span>;</p>
<p>    }</p>
<p>    <span>for</span> (<span>int</span> i <span>=</span> n<span>-</span><span>1</span>; i <span>&gt;</span><span>=</span><span>0</span>; i<span>-</span><span>-</span>) {</p>
<p>        swap(<span>&amp;</span>arr[i], <span>&amp;</span>arr[n <span>-</span> <span>1</span>]);</p>
<p>        permutation(n <span>-</span> <span>1</span>, r <span>-</span> <span>1</span>);</p>
<p>        swap(<span>&amp;</span>arr[i], <span>&amp;</span>arr[n <span>-</span> <span>1</span>]);</p>
<p>    }</p>
<p>}</p>
<p><span>int</span> main() {</p>
<p>    <span>int</span> i;</p>
<p>    <span>scanf</span>(<span>"%d"</span>, <span>&amp;</span>number);</p>
<p>    <span>for</span> (i <span>=</span> <span>0</span>; i <span>&lt;</span> number; i<span>+</span><span>+</span>)</p>
<p>        <span>scanf</span>(<span>"%d"</span>, <span>&amp;</span>arr[i]);</p>
<p>    permutation(number, number);</p>
<p>    <span>printf</span>(<span>"%d"</span>, min);</p>
<p>    <span>return</span> <span>0</span>;</p>
<p>}</p>
<p><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></p>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
<p>재귀를 쓰니 시간초과가 떠서 다시 생각해보았다.</p>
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
<p>53</p>
<p>54</p>
<p>55</p>
<p>56</p>
<p>57</p>
<p>58</p>
<p>59</p>
<p>60</p>
<p>61</p>
<p>62</p>
</td>
<td>
<p><span>#define</span> _CRT_SECURE_NO_WARNINGS</p>
<p><span>#include</span> <span>&lt;</span>stdio.h<span>&gt;</span></p>
<p><span>#include</span> <span>&lt;</span>stdlib.h<span>&gt;</span></p>
<p><span>int</span> arr[<span>1000</span>];</p>
<p><span>int</span> number;</p>
<p><span>int</span> min<span>=</span><span>9999</span>;</p>
<p><span>void</span> makeMin() {</p>
<p>    <span>int</span> cnt <span>=</span> <span>0</span>;</p>
<p>    <span>int</span> sum<span>=</span><span>0</span>;</p>
<p>    <span>for</span> (<span>int</span> i <span>=</span> <span>0</span>; i <span>&lt;</span> number; i<span>+</span><span>+</span>) {</p>
<p>        cnt <span>=</span> <span>0</span>;</p>
<p>        <span>for</span> (<span>int</span> j <span>=</span> <span>0</span>; j <span>&lt;</span><span>=</span> i; j<span>+</span><span>+</span>)</p>
<p>            cnt <span>+</span><span>=</span> arr[j];</p>
<p>        sum <span>+</span><span>=</span> cnt;</p>
<p>    }</p>
<p>    <span>if</span> (min <span>&gt;</span> sum)</p>
<p>        min <span>=</span> sum;</p>
<p>}</p>
<p>quick(<span>int</span> left, <span>int</span> right) {</p>
<p>    <span>int</span> i, j, temp;</p>
<p>    <span>int</span> pivot;</p>
<p>    <span>if</span> (left <span>&lt;</span> right) {</p>
<p>        pivot <span>=</span> arr[left];</p>
<p>        i <span>=</span> left;</p>
<p>        j <span>=</span> right <span>+</span> <span>1</span>;</p>
<p>        <span>do</span> {</p>
<p>            <span>do</span> i<span>+</span><span>+</span>; <span>while</span> (arr[i] <span>&lt;</span> pivot);</p>
<p>            <span>do</span> j<span>-</span><span>-</span>; <span>while</span> (arr[j] <span>&gt;</span> pivot);</p>
<p>            <span>if</span> (i <span>&lt;</span> j) {</p>
<p>                temp <span>=</span> arr[i];</p>
<p>                arr[i] <span>=</span> arr[j];</p>
<p>                arr[j] <span>=</span> temp;</p>
<p>                <span>//swap(&amp;arr[i], &amp;arr[j]);</span></p>
<p>            }</p>
<p>        } <span>while</span> (i <span>&lt;</span> j);</p>
<p>        <span>//swap(&amp;left, &amp;j);</span></p>
<p>        temp <span>=</span> arr[left];</p>
<p>        arr[left] <span>=</span> arr[j];</p>
<p>        arr[j] <span>=</span> temp;</p>
<p>        quick(left, j<span>-</span><span>1</span>);</p>
<p>        quick(j <span>+</span> <span>1</span>, right);</p>
<p>    }</p>
<p>}</p>
<p> </p>
<p><span>int</span> main() {</p>
<p>    <span>int</span> i;</p>
<p>    <span>int</span> cnt <span>=</span> <span>0</span>; <span>int</span> sum <span>=</span> <span>0</span>;</p>
<p>    <span>scanf</span>(<span>"%d"</span>, <span>&amp;</span>number);</p>
<p>    <span>for</span> (i <span>=</span> <span>0</span>; i <span>&lt;</span> number; i<span>+</span><span>+</span>)</p>
<p>        <span>scanf</span>(<span>"%d"</span>, <span>&amp;</span>arr[i]);</p>
<p> </p>
<p>    quick(<span>0</span>, number<span>-</span><span>1</span>);</p>
<p>    <span>for</span> (<span>int</span> i <span>=</span> <span>0</span>; i <span>&lt;</span> number; i<span>+</span><span>+</span>) {</p>
<p>        cnt <span>=</span> <span>0</span>;</p>
<p>        <span>for</span> (<span>int</span> j <span>=</span> <span>0</span>; j <span>&lt;</span><span>=</span> i; j<span>+</span><span>+</span>)</p>
<p>            cnt <span>+</span><span>=</span> arr[j];</p>
<p>        sum <span>+</span><span>=</span> cnt;</p>
<p>    }</p>
<p> </p>
<p>    <span>printf</span>(<span>"%d"</span>, sum);</p>
<p>    <span>return</span> <span>0</span>;</p>
<p>}</p>
<p><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></p>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
<p>생각보다 시간이 오래걸렸다.</p>
<p>재귀없이 순열을 구현하려고 생각했는데 잘안되더라.</p>
<p>그래서 조금 참고를 하여서 sorting 후 계산을 하니 값이 나왔다.</p>
<p>!!!!!!!!!!!</p>
<p>자구때 배운 퀵소트를 활용하여 소팅하였따.</p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/34">Tistory (2019-06-24)</a></small></p>
