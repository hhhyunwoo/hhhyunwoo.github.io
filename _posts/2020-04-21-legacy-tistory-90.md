---
layout: "post"
title: "<백준 알고리즘> 삼성기출 16234번 \"인구 이동\""
date: "2020-04-21 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-90/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/90"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<p> </p>
<hr/>
<p><br/>N×N크기의 땅이 있고, 땅은 1×1개의 칸으로 나누어져 있다. 각각의 땅에는 나라가 하나씩 존재하며, r행 c열에 있는 나라에는 A[r][c]명이 살고 있다. 인접한 나라 사이에는 국경선이 존재한다. 모든 나라는 1×1 크기이기 때문에, 모든 국경선은 정사각형 형태이다.</p>
<p>오늘부터 인구 이동이 시작되는 날이다.</p>
<p>인구 이동은 다음과 같이 진행되고, 더 이상 아래 방법에 의해 인구 이동이 없을 때까지 지속된다.</p>
<ul>
<li>국경선을 공유하는 두 나라의 인구 차이가 L명 이상, R명 이하라면, 두 나라가 공유하는 국경선을 오늘 하루동안 연다.</li>
<li>위의 조건에 의해 열어야하는 국경선이 모두 열렸다면, 인구 이동을 시작한다.</li>
<li>국경선이 열려있어 인접한 칸만을 이용해 이동할 수 있으면, 그 나라를 오늘 하루 동안은 연합이라고 한다.</li>
<li>연합을 이루고 있는 각 칸의 인구수는 (연합의 인구수) / (연합을 이루고 있는 칸의 개수)가 된다. 편의상 소수점은 버린다.</li>
<li>연합을 해체하고, 모든 국경선을 닫는다.</li>
</ul>
<p>각 나라의 인구수가 주어졌을 때, 인구 이동이 몇 번 발생하는지 구하는 프로그램을 작성하시오.</p>
<p> </p>
<h4><b>Input</b></h4>
<p> </p>
<hr/>
<p><br/>첫째 줄에 N, L, R이 주어진다. (1 ≤ N ≤ 50, 1 ≤ L ≤ R ≤ 100)</p>
<p>둘째 줄부터 N개의 줄에 각 나라의 인구수가 주어진다. r행 c열에 주어지는 정수는 A[r][c]의 값이다. (0 ≤ A[r][c] ≤ 100)</p>
<p>인구 이동이 발생하는 횟수가 2,000번 보다 작거나 같은 입력만 주어진다.</p>
<p> </p>
<p> </p>
<h4><b>Output</b></h4>
<p> </p>
<p><span>인구 이동이 몇 번 발생하는지 첫째 줄에 출력한다.</span></p>
<hr/>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<p> </p>
<hr/>
<p><span>계속 79% 9초남기고 시간초과가 발생했다.</span></p>
<p> </p>
<p><span>사실 문제자체는 그렇게 어려운 로직은 아니었다.</span></p>
<p> </p>
<p><span>하지만 인구이동이나, 어떤 부분을 이동시킬 것인지를 체크해주는 부분에서 3중, 또는 4중 포문이 발생해서 시간초과가 나타난 것 같다.</span></p>
<p> </p>
<p><span>결국 참고를 조금씩해서 겨우겨우 해결하긴 했다.</span></p>
<p><br/><br/></p>
<p><span>1) BFS를 통해서 이동할 수 있는 칸이 1칸 보다 커야 인구 이동이 발생한다.</span></p>
<p><span>즉, BFS로 인구 이동할 수 있는 칸을 체크했을때 1칸이라면 인구이동이 발생하지 않는 경우이기 때문에 migrate 함수를 실행시킬 필요가 없다.</span></p>
<p> </p>
<p><span>2) list로 queue를 만드는대신 deque로 queue를 만든다. 사실 이 부분이 얼마나 큰 영향을 끼치는지는 잘 모르겠다.</span></p>
<p> </p>
<p><span>3)input() 대신 sys.stdin.readline()</span></p>
<p> </p>
<p><span>4)인구 수와 연합 크기를 세는 부분을 따로 주었다가 BFS함수안에 합쳐서 튜플을 return 받았다. 이 부분은 꽤 영향이 있었던 것 같다.</span></p>
<p> </p>
<p><span>5) 마지막 즉, 연합이 만들어지지 않는 것을 체크하는 부분을 따로 뺐었는데 BFS for 문안에서 해결했다. 맨처음에는 각 칸에 idx가 다 다르다면 BFS가 1칸 밖에 이루어지지 않은 것이기 때문에 끝이라고 판단을 했는데 이것 또한 3중포문이 발생하였다. 그래서 BFS에서 count를 체크하여 1보다 크다면 flag를 1로 두고 계속 진행하고, 만약 모든 BFS의 return count가 1이라면 인구이동이 이루어지지 않아도 된다는 의미이기 때문에 여기서 flag를 걸고 while 문을 끝을 내었다.</span></p>
<p> </p>
<p><span>생각보다 시간초과 때문에 골치아픈 문제였다.</span></p>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>소스코드</b></h4>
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
<div>44</div>
<div>45</div>
<div>46</div>
<div>47</div>
<div>48</div>
<div>49</div>
<div>50</div>
<div>51</div>
<div>52</div>
<div>53</div>
<div>54</div>
<div>55</div>
<div>56</div>
<div>57</div>
<div>58</div>
<div>59</div>
<div>60</div>
<div>61</div>
<div>62</div>
<div>63</div>
<div>64</div>
</div>
</td>
<td>
<div>
<div><span>import</span> sys</div>
<div><span>import</span> copy</div>
<div><span>from</span> collections <span>import</span> deque</div>
<div> </div>
<div>dy <span></span><span>=</span> [<span></span><span>-</span><span>1</span>,<span>1</span>,<span>0</span>,<span>0</span>]</div>
<div>dx <span></span><span>=</span> [<span>0</span>,<span>0</span>,<span></span><span>-</span><span>1</span>,<span>1</span>]</div>
<div> </div>
<div><span>def</span> bfs(y,x,visited,idx):</div>
<div>    queue <span></span><span>=</span> deque()</div>
<div>    <a href="https://qrlagusdn.tistory.com/queue.append((y,x))">queue.append((y,x))</a></div>
<div>    visited[y][x] <span></span><span>=</span> idx</div>
<div>    count <span></span><span>=</span> <span>1</span></div>
<div> </div>
<div>    size <span></span><span>=</span> <span>1</span></div>
<div>    people <span></span><span>=</span> MAP[y][x]</div>
<div> </div>
<div>    <span>while</span> queue:</div>
<div>        pos <span></span><span>=</span> queue.popleft()</div>
<div>        y <span></span><span>=</span> pos[<span>0</span>]</div>
<div>        x <span></span><span>=</span> pos[<span>1</span>]</div>
<div>        <span>for</span> dir <span>in</span> <span>range</span>(<span>0</span>,<span>4</span>):</div>
<div>            newy <span></span><span>=</span> y<span></span><span>+</span> dy[dir]</div>
<div>            newx <span></span><span>=</span> x<span></span><span>+</span> dx[dir]</div>
<div>            <span>if</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newy<span></span><span>&lt;</span>N <span>and</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newx<span></span><span>&lt;</span>N <span>and</span> visited[newy][newx] <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div>
<div>                <span>if</span> L <span></span><span>&lt;</span><span></span><span>=</span> abs(MAP[newy][newx] <span></span><span>-</span> MAP[y][x]) <span></span><span>&lt;</span><span></span><span>=</span> R:</div>
<div>                    visited[newy][newx] <span></span><span>=</span> idx</div>
<div>                    <a href="https://qrlagusdn.tistory.com/queue.append((newy,newx))">queue.append((newy,newx))</a></div>
<div>                    count <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div>                    size <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div>                    people <span></span><span>+</span><span></span><span>=</span> MAP[newy][newx]</div>
<div>                    </div>
<div>    <span>return</span> (count,people<span></span><span>/</span><span></span><span>/</span>size)</div>
<div> </div>
<div> </div>
<div><span>def</span> migrate(p,idx):</div>
<div>    <span>for</span> y <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>        <span>for</span> x <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>            <span>if</span> visited[y][x] <span></span><span>=</span><span></span><span>=</span> idx:</div>
<div>                MAP[y][x] <span></span><span>=</span> p</div>
<div> </div>
<div><span>if</span> __name__ <span></span><span>=</span><span></span><span>=</span> <span>"__main__"</span>:</div>
<div>    N,L,R <span></span><span>=</span> map(<span>int</span>,<a href="https://qrlagusdn.tistory.com/sys.stdin.readline().split())">sys.stdin.readline().split())</a></div>
<div>    MAP <span></span><span>=</span> [list(map(<span>int</span>,<a href="https://qrlagusdn.tistory.com/sys.stdin.readline().split())) ">sys.stdin.readline().split())) </a><span>for</span> _ <span>in</span> <span>range</span>(N)]</div>
<div>    idx <span></span><span>=</span> <span>1</span></div>
<div>    cnt <span></span><span>=</span> <span>0</span></div>
<div> </div>
<div>    <span>while</span> <span>1</span>:</div>
<div>        visited <span></span><span>=</span> [[<span>0</span> <span>for</span> _ <span>in</span> <span>range</span>(N)]<span>for</span> _ <span>in</span> <span>range</span>(N)]</div>
<div>        idx <span></span><span>=</span> <span>1</span></div>
<div>        flag <span></span><span>=</span> <span>0</span></div>
<div>        <span>for</span> j <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>            <span>for</span> i <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>                <span>if</span> visited[j][i] <span></span><span>=</span><span></span><span>=</span> <span>0</span>: <span>#연합이 이루어지지 않은 나라가 있으면 </span></div>
<div>                    temp <span></span><span>=</span> bfs(j,i,visited,idx)</div>
<div>                    <span>if</span> temp[<span>0</span>] <span></span><span>&gt;</span> <span>1</span>: <span>#cnt &gt; 1 이어야 인구이동</span></div>
<div>                        migrate(temp[<span>1</span>],idx)</div>
<div>                        flag <span></span><span>=</span> <span>1</span></div>
<div>                    idx <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div> </div>
<div>        <span>if</span> flag <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div>
<div>            <span>print</span>(cnt)</div>
<div>            break</div>
<div>                        </div>
<div>        cnt <span></span><span>+</span><span></span><span>=</span> <span>1</span> <span>#인구이동 횟수</span></div>
</div>
<div><a href="https://qrlagusdn.tistory.com/&lt;a href=">http://colorscripter.com/info#e</a>" target="_blank" style="color:#e5e5e5text-decoration:none"&gt;Colored by Color Scripter</div>
</td>
<td><a href="https://qrlagusdn.tistory.com/&lt;a href=">http://colorscripter.com/info#e</a>" target="_blank" style="text-decoration:none;color:white"&gt;<span>cs</span></td>
</tr>
</tbody>
</table>
</div>
<p><br/><br/></p>
<h3> </h3>
<p> </p>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/90">Tistory (2020-04-21)</a></small></p>
