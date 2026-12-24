---
layout: "post"
title: "<알고리즘> 5585번 \"거스름돈\""
date: "2019-06-26 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-36/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/36"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>아주 전형적이고 간단한 그리디알고리즘 문제이다.</p>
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
</td>
<td>
<p><span>#define</span> _CRT_SECURE_NO_WARNINGS</p>
<p><span>#include</span> <span>&lt;</span>stdio.h<span>&gt;</span></p>
<p><span>#include</span> <span>&lt;</span>stdlib.h<span>&gt;</span></p>
<p> </p>
<p><span>int</span> main() {</p>
<p>    <span>int</span> n, num;</p>
<p>    <span>int</span> cnt <span>=</span> <span>0</span>;</p>
<p>    <span>int</span> a;</p>
<p>    <span>scanf</span>(<span>"%d"</span>, <span>&amp;</span>n);</p>
<p>    <span>if</span> (n <span>&lt;</span> <span>1</span> <span>|</span><span>|</span> n<span>&gt;</span><span>1000</span>) <span>return</span>;</p>
<p>    num <span>=</span> <span>1000</span> <span>-</span> n;</p>
<p>    <span>while</span> (<span>1</span>) {</p>
<p>        <span>if</span> (num <span>&lt;</span><span>=</span> <span>0</span>) <span>break</span>;</p>
<p>        </p>
<p>        <span>if</span> (num <span>&gt;</span><span>=</span> <span>500</span>) {</p>
<p>            a <span>=</span> num <span>/</span> <span>500</span>;</p>
<p>            cnt <span>+</span><span>=</span> a;</p>
<p>            num <span>-</span><span>=</span> a <span>*</span> <span>500</span>;</p>
<p>        }</p>
<p>        <span>else</span> <span>if</span> (num <span>&gt;</span><span>=</span> <span>100</span>) {</p>
<p>            a <span>=</span> num <span>/</span> <span>100</span>;</p>
<p>            cnt <span>+</span><span>=</span> a;</p>
<p>            num <span>-</span><span>=</span> a <span>*</span> <span>100</span>;</p>
<p>        }</p>
<p>        <span>else</span> <span>if</span> (num <span>&gt;</span><span>=</span> <span>50</span>) {</p>
<p>            a <span>=</span> num <span>/</span> <span>50</span>;</p>
<p>            cnt <span>+</span><span>=</span> a;</p>
<p>            num <span>-</span><span>=</span> a <span>*</span> <span>50</span>;</p>
<p>        }</p>
<p>        <span>else</span> <span>if</span> (num <span>&gt;</span><span>=</span> <span>10</span>) {</p>
<p>            a <span>=</span> num <span>/</span> <span>10</span>;</p>
<p>            cnt <span>+</span><span>=</span> a;</p>
<p>            num <span>-</span><span>=</span> a <span>*</span> <span>10</span>;</p>
<p>        }</p>
<p>        <span>else</span> <span>if</span> (num <span>&gt;</span><span>=</span> <span>5</span>) {</p>
<p>            a <span>=</span> num <span>/</span> <span>5</span>;</p>
<p>            cnt <span>+</span><span>=</span> a;</p>
<p>            num <span>-</span><span>=</span> a <span>*</span> <span>5</span>;</p>
<p>        }</p>
<p>        <span>else</span>{</p>
<p>            a <span>=</span> num <span>/</span> <span>1</span>;</p>
<p>            cnt <span>+</span><span>=</span> a;</p>
<p>            num <span>-</span><span>=</span> a <span>*</span> <span>1</span>;</p>
<p>        }</p>
<p>    }</p>
<p>    <span>printf</span>(<span>"%d"</span>, cnt);</p>
<p> </p>
<p>    <span>return</span> <span>0</span>;</p>
<p>}</p>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/36">Tistory (2019-06-26)</a></small></p>
