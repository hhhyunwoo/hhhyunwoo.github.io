---
layout: "post"
title: "<알고리즘> 1138번 \"한 줄로 서기\""
date: "2020-03-19 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-54/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/54"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<p>오랜만에 다시 시작하는 알고리즘 문제라 그런지 엄청 헤맸다....</p>
<p>전형적인 그리디 문제이다.</p>
<p>왜 처음에 접근한 방식이 안 풀린지 아직도 잘 모르겠다. 한번 더 점검해보고 다시 생각해봐야겠다.</p>
<p> </p>
<p>이 문제는 먼저 Input 값이 정렬되어있다는 점에 초점을 맞추어야한다.</p>
<p>키가 가장 작은 "1" 부터 "N"까지 순서대로 각 자신의 왼쪽에 자신보다 키가 큰 사람의 수를 보여준다.</p>
<p>(키가 같은 사람은 없음)</p>
<p> </p>
<p><b>1. 틀린 접근법</b></p>
<p>처음에 생각한 방식은 "1"이 주어짐으로써 1번의 위치를 알 수 있다.</p>
<div>
<table>
<tbody>
<tr>
<td>
<div>
<div>1</div>
<div>2</div>
<div>3</div>
<div>4</div>
<div>5</div>
<div>6</div>
<div>7</div>
<div>8</div>
<div>9</div>
<div>10</div>
<div>11</div>
<div>12</div>
<div>13</div>
<div>14</div>
<div>15</div>
<div>16</div>
<div>17</div>
<div>18</div>
<div>19</div>
<div>20</div>
<div>21</div>
<div>22</div>
<div>23</div>
<div>24</div>
<div>25</div>
<div>26</div>
<div>27</div>
<div>28</div>
<div>29</div>
<div>30</div>
<div>31</div>
<div>32</div>
<div>33</div>
<div>34</div>
<div>35</div>
<div>36</div>
<div>37</div>
<div>38</div>
<div>39</div>
<div>40</div>
<div>41</div>
<div>42</div>
<div>43</div>
</div>
</td>
<td>
<div>
<div><span>#include</span> <span></span><span>&lt;</span>iostream<span></span><span>&gt;</span></div>
<div> </div>
<div><span>using</span> <span>namespace</span> <span>std</span>;</div>
<div> </div>
<div> </div>
<div> </div>
<div><span>int</span> main(<span>void</span>) {</div>
<div> </div>
<div>    <span>int</span> n,i,pos1,pos2,<span>front</span><span>=</span><span>0</span>, rear<span></span><span>=</span><span>0</span>;</div>
<div> </div>
<div>    <span>int</span> arr[<span>11</span>] <span></span><span>=</span> { <span>0</span>, };</div>
<div> </div>
<div>    <span>cin</span> <span></span><span>&gt;</span><span></span><span>&gt;</span> n;</div>
<div> </div>
<div>    <span>cin</span> <span></span><span>&gt;</span><span></span><span>&gt;</span> pos1;</div>
<div> </div>
<div>    <span>front</span> <span></span><span>=</span> pos1; rear <span></span><span>=</span> pos1;</div>
<div> </div>
<div>    arr[<span>front</span>] <span></span><span>=</span> <span>1</span>;</div>
<div> </div>
<div>    <span>for</span> (i <span></span><span>=</span> <span>2</span>; i <span></span><span>&lt;</span><span></span><span>=</span> n; i<span></span><span>+</span><span></span><span>+</span>) {</div>
<div> </div>
<div>        <span>cin</span> <span></span><span>&gt;</span><span></span><span>&gt;</span> pos2;</div>
<div> </div>
<div>        <span>if</span> (pos1 <span></span><span>!</span><span></span><span>=</span> pos2)</div>
<div> </div>
<div>            arr[<span></span><span>-</span><span></span><span>-</span><span>front</span>] <span></span><span>=</span> i;</div>
<div> </div>
<div>        <span>else</span></div>
<div> </div>
<div>            arr[<span></span><span>+</span><span></span><span>+</span>rear] <span></span><span>=</span> i;</div>
<div> </div>
<div>        pos1 <span></span><span>=</span> pos2;</div>
<div> </div>
<div>    }</div>
<div> </div>
<div>    <span>for</span> (i <span></span><span>=</span> <span>0</span>; i <span></span><span>&lt;</span> n; i<span></span><span>+</span><span></span><span>+</span>)</div>
<div> </div>
<div>        <span>cout</span> <span></span><span>&lt;</span><span></span><span>&lt;</span> arr[i] <span></span><span>&lt;</span><span></span><span>&lt;</span> <span>" "</span>;</div>
<div> </div>
<div>    <span>return</span> <span>0</span>;</div>
<div> </div>
<div>}</div>
</div>
<div><a href="https://qrlagusdn.tistory.com/&lt;a href=">http://colorscripter.com/info#e</a>" target="_blank" style="color:#4f4f4ftext-decoration:none"&gt;Colored by Color Scripter</div>
</td>
<td> </td>
</tr>
</tbody>
</table>
</div>
<p> </p>
<p>(N이 4라고 가정)</p>
<p>Input :</p>
<p>4</p>
<p>2 2 1 0</p>
<p>=&gt;</p>
<p>□ <span>□ <span>□ <span>□ <span>에서 처음에 1이 가장 작으므로 왼쪽에 2명의 사람이 있다는 것이므로 1번의 위치는 알 수 있다.</span></span></span></span></p>
<p> </p>
<p><span><span><span><span><span>□<span> </span></span><span>□<span> 1</span><span><span> </span><span>□<span> </span></span></span></span></span></span></span></span></p>
<p><span><span><span><span><span><span><span><span>이제 여기서 1번의 Index를 바탕으로 나는 front와 rear를 잡았다.</span></span></span></span></span></span></span></span></p>
<p><span><span><span><span><span><span><span><span>if) 2번째의 값이 주어졌을 때 만약 1번의 값과 같다면 (2번의 값도 2), 1의 rear 즉 1번의 뒤쪽으로 가야한다고 생각했다.</span></span></span></span></span></span></span></span></p>
<p><span><span><span><span><span><span><span><span>else if) 만약 2번째의 값이 1번의 값보다 작다면 1의 왼쪽 즉 front로 가야한다고 생각했다.</span></span></span></span></span></span></span></span></p>
<p> </p>
<p>이런 방식으로 쭉 접근하면 값은 나오는 것 같았는데 접근 방식이 잘못된 것같다. 아직 반례를 못찾았는데</p>
<p>*혹시 왜 틀린지 아시는 분 말씀해주시면 감사하겠습니다!!!</p>
<p> </p>
<p> </p>
<p><b>2. 정답</b></p>
<div>
<table>
<tbody>
<tr>
<td>
<div>
<div>1</div>
<div>2</div>
<div>3</div>
<div>4</div>
<div>5</div>
<div>6</div>
<div>7</div>
<div>8</div>
<div>9</div>
<div>10</div>
<div>11</div>
<div>12</div>
<div>13</div>
<div>14</div>
<div>15</div>
<div>16</div>
<div>17</div>
<div>18</div>
<div>19</div>
<div>20</div>
<div>21</div>
<div>22</div>
<div>23</div>
<div>24</div>
<div>25</div>
<div>26</div>
<div>27</div>
<div>28</div>
<div>29</div>
<div>30</div>
<div>31</div>
<div>32</div>
<div>33</div>
<div>34</div>
<div>35</div>
<div>36</div>
<div>37</div>
<div>38</div>
<div>39</div>
<div>40</div>
<div>41</div>
<div>42</div>
<div>43</div>
</div>
</td>
<td>
<div>
<div><span>#include</span> <span></span><span>&lt;</span>iostream<span></span><span>&gt;</span></div>
<div> </div>
<div><span>using</span> <span>namespace</span> <span>std</span>;</div>
<div> </div>
<div> </div>
<div> </div>
<div><span>int</span> main(<span>void</span>) {</div>
<div> </div>
<div>    <span>int</span> n, i, j, pos;</div>
<div> </div>
<div>    <span>int</span> arr[<span>11</span>] <span></span><span>=</span> { <span>0</span>, };</div>
<div> </div>
<div>    <span>cin</span> <span></span><span>&gt;</span><span></span><span>&gt;</span> n;</div>
<div> </div>
<div>    <span>for</span> (i <span></span><span>=</span> <span>1</span>; i <span></span><span>&lt;</span><span></span><span>=</span> n; i<span></span><span>+</span><span></span><span>+</span>) {</div>
<div> </div>
<div>        <span>cin</span> <span></span><span>&gt;</span><span></span><span>&gt;</span> pos;</div>
<div> </div>
<div>        <span>for</span> (j <span></span><span>=</span> <span>0</span>; j <span></span><span>&lt;</span> n; j<span></span><span>+</span><span></span><span>+</span>) {</div>
<div> </div>
<div>            <span>if</span> (arr[j] <span></span><span>=</span><span></span><span>=</span> <span>0</span> <span></span><span>&amp;</span><span></span><span>&amp;</span> pos <span></span><span>=</span><span></span><span>=</span> <span>0</span>) {</div>
<div> </div>
<div>                arr[j] <span></span><span>=</span> i;</div>
<div> </div>
<div>                <span>break</span>;</div>
<div> </div>
<div>            }</div>
<div> </div>
<div>            <span>else</span> <span>if</span> (arr[j] <span></span><span>=</span><span></span><span>=</span> <span>0</span>)</div>
<div> </div>
<div>                pos<span></span><span>-</span><span></span><span>-</span>;</div>
<div> </div>
<div>        }</div>
<div> </div>
<div>    }</div>
<div> </div>
<div>    <span>for</span> (i <span></span><span>=</span> <span>0</span>; i <span></span><span>&lt;</span> n; i<span></span><span>+</span><span></span><span>+</span>)</div>
<div> </div>
<div>        <span>cout</span> <span></span><span>&lt;</span><span></span><span>&lt;</span> arr[i] <span></span><span>&lt;</span><span></span><span>&lt;</span> <span>' '</span>;</div>
<div> </div>
<div>    <span>return</span> <span>0</span>;</div>
<div> </div>
<div>}</div>
</div>
<div><a href="https://qrlagusdn.tistory.com/&lt;a href=">http://colorscripter.com/info#e</a>" target="_blank" style="color:#4f4f4ftext-decoration:none"&gt;Colored by Color Scripter</div>
</td>
<td> </td>
</tr>
</tbody>
</table>
</div>
<p>혼자 못풀었다는 부분에 정말 큰 충격을 받았지만,,,</p>
<p>조금 도움을 받아서 다시 생각한 뒤 풀었다.</p>
<p>처음에 줄 배열을 0으로 초기화를 한다.</p>
<p> </p>
<p>처음에 말한 것 처럼 키가 제일 작은 1부터 순서대로 값이 주어진 다는 것에 초점을 맞추어야한다.</p>
<p>따라서 배열에 0이라는 값이 들어있는 부분은 분명히 자신보다 키가 크다는 것이고, 넘어갈 때마다 count를 해주어야한다.</p>
<p> </p>
<p>따라서 for 문을 돌리면서 0인 부분은 분명히 자신보다 키가 크므로 count를 하면서 넘어간다.</p>
<p>count를 다 세었으면 이제 값을 넣어야한다. 값을 넣을 때 자신보다 키가 작은 친구가 있는 부분에 들어가면 안되기 때문에 배열 값이 0인 곳에 들어가면 끝!</p>
<p> </p>
<p>다시생각하면 간단한 문제인데 처음 접근법이 왜 틀린지 다시 생각해봐야겠다.</p>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/54">Tistory (2020-03-19)</a></small></p>
