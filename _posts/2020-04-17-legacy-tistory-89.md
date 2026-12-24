---
layout: "post"
title: "<백준 알고리즘> 7576번 \"토마토\""
date: "2020-04-17 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-89/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/89"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<p> </p>
<hr/>
<p>철수의 토마토 농장에서는 토마토를 보관하는 큰 창고를 가지고 있다. 토마토는 아래의 그림과 같이 격자 모양 상자의 칸에 하나씩 넣어서 창고에 보관한다.</p>
<p><figure><span><img alt="&lt;백준 알고리즘&gt; 7576번 &quot;토마토&quot; (원문 이미지 1)" loading="lazy" src="/assets/img/legacy/ac3d60ddc2b7585a07cc9d7d.png"/></span></figure>
</p>
<p>창고에 보관되는 토마토들 중에는 잘 익은 것도 있지만, 아직 익지 않은 토마토들도 있을 수 있다. 보관 후 하루가 지나면, 익은 토마토들의 인접한 곳에 있는 익지 않은 토마토들은 익은 토마토의 영향을 받아 익게 된다. 하나의 토마토의 인접한 곳은 왼쪽, 오른쪽, 앞, 뒤 네 방향에 있는 토마토를 의미한다. 대각선 방향에 있는 토마토들에게는 영향을 주지 못하며, 토마토가 혼자 저절로 익는 경우는 없다고 가정한다. 철수는 창고에 보관된 토마토들이 며칠이 지나면 다 익게 되는지, 그 최소 일수를 알고 싶어 한다.</p>
<p>토마토를 창고에 보관하는 격자모양의 상자들의 크기와 익은 토마토들과 익지 않은 토마토들의 정보가 주어졌을 때, 며칠이 지나면 토마토들이 모두 익는지, 그 최소 일수를 구하는 프로그램을 작성하라. 단, 상자의 일부 칸에는 토마토가 들어있지 않을 수도 있다.</p>
<p> </p>
<h4><b>Input</b></h4>
<p> </p>
<hr/>
<p><span>첫 줄에는 상자의 크기를 나타내는 두 정수 M,N이 주어진다. M은 상자의 가로 칸의 수, N은 상자의 세로 칸의 수를 나타낸다. 단, 2 ≤ M,N ≤ 1,000 이다. 둘째 줄부터는 하나의 상자에 저장된 토마토들의 정보가 주어진다. 즉, 둘째 줄부터 N개의 줄에는 상자에 담긴 토마토의 정보가 주어진다. 하나의 줄에는 상자 가로줄에 들어있는 토마토의 상태가 M개의 정수로 주어진다. 정수 1은 익은 토마토, 정수 0은 익지 않은 토마토, 정수 -1은 토마토가 들어있지 않은 칸을 나타낸다. </span><br/><br/></p>
<p> </p>
<h4><b>Output</b></h4>
<p> </p>
<hr/>
<p><br/><br/></p>
<p><span>여러분은 토마토가 모두 익을 때까지의 최소 날짜를 출력해야 한다. 만약, 저장될 때부터 모든 토마토가 익어있는 상태이면 0을 출력해야 하고, 토마토가 모두 익지는 못하는 상황이면 -1을 출력해야 한다.</span></p>
<p> </p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<p> </p>
<hr/>
<p><span>맨첨에는 단순하게 bfs, dfs안쓰고 main문안에서 while 문안에서 2중포문을 돌렸다. 당연히 시간초과 발생</span></p>
<p><span>bfs로 접근하지 못했던 것은 1이 여러개가 있다면 어떻게 병렬적으로 진행할 것인가? 라는 문제때문에 쓰지못했다.</span></p>
<p> </p>
<p><span>근데 시간초과 나고 보니깐 무조건 bfs사용해야 할 것 같아서 접근을 visited를 사용하여 걸리는 거리를 측정했다.</span></p>
<p><span>계속 1씩 증가하면서 MAP에 있는 visited 중에서 가장 큰 값을 가지고 계산했다.</span></p>
<p> </p>
<p><span>근데도 시간초과 발생.../</span></p>
<p><span>어찌합니까,,,</span></p>
<p> </p>
<p><span>그래서 좀 찾아보니깐 단순 list로 구현한 queue와 collection의 dequeue와 시간 복잡도 차이가 난다는 것을 알게되었고 , list 대신에 dequeue의 popleft를 사용하니깐 99프로 까지 진행되었다.</span></p>
<p> </p>
<p><span>*collections.dequeue.popleft() -&gt; O(1)</span></p>
<p> </p>
<p><span>list.pop(0) -&gt; O(N)</span></p>
<p><br/><br/></p>
<p><span>근데 갑자기 99프로에서 런타임이 발생했다.</span></p>
<p> </p>
<p><span>일단 런타임의 이유는 exit(1) 을 사용해서이다.</span></p>
<p> </p>
<p><span>flag를 사용해서 해결했는데 100프로에서 틀렸습니다가 발생...</span></p>
<p> </p>
<p><span>흑흑</span></p>
<p><br/><br/><br/></p>
<p><span>77ㅑ</span></p>
<p> </p>
<p><span>마지막 반례는 바보같이 문제를 잘못 봐서 생긴 일,,,,,</span></p>
<p> </p>
<p><span>토마토가 다 익어있으면 1이 아니라 0을 출력해야한다. ㅎㅎ</span></p>
<p> </p>
<p><span>어쨌든 풀이완료!</span></p>
<p><span>생각보다 시간이 오래걸렸다 ㅜㅜ</span></p>
<p><br/><br/></p>
<p> </p>
<p> </p>
<p> </p>
<h4><b>소스코드</b></h4>
<p> </p>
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
<div>65</div>
</div>
</td>
<td>
<div>
<div><span>import</span> copy</div>
<div><span>import</span> sys</div>
<div><span>import</span> collections</div>
<div> </div>
<div>dy <span></span><span>=</span> [<span></span><span>-</span><span>1</span>,<span>1</span>,<span>0</span>,<span>0</span>]</div>
<div>dx <span></span><span>=</span> [<span>0</span>,<span>0</span>,<span></span><span>-</span><span>1</span>,<span>1</span>]</div>
<div> </div>
<div><span>def</span> bfs():</div>
<div>    queue <span></span><span>=</span> collections.deque()</div>
<div>    visited <span></span><span>=</span> [[<span>0</span> <span>for</span> _ <span>in</span> <span>range</span>(M)]<span>for</span> _ <span>in</span> <span>range</span>(N)]</div>
<div>    <span>for</span> i <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>        <span>for</span> j <span>in</span> <span>range</span>(<span>0</span>,M):</div>
<div>            <span>if</span> MAP[i][j] <span></span><span>=</span><span></span><span>=</span> <span>1</span>:</div>
<div>                queue.append((i,j))</div>
<div>                visited[i][j] <span></span><span>=</span> <span>1</span></div>
<div>            <span>if</span> MAP[i][j] <span></span><span>=</span><span></span><span>=</span> <span></span><span>-</span><span>1</span>:</div>
<div>                visited[i][j] <span></span><span>=</span> <span></span><span>-</span><span>1</span></div>
<div>                </div>
<div>    <span>while</span> queue:</div>
<div>        pos <span></span><span>=</span> queue.popleft()</div>
<div>        y <span></span><span>=</span> pos[<span>0</span>]</div>
<div>        x <span></span><span>=</span> pos[<span>1</span>]</div>
<div>        <span>for</span> dir <span>in</span> <span>range</span>(<span>0</span>,<span>4</span>):</div>
<div>            newy <span></span><span>=</span> y <span></span><span>+</span> dy[dir]</div>
<div>            newx <span></span><span>=</span> x <span></span><span>+</span> dx[dir]</div>
<div>            <span>if</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newy<span></span><span>&lt;</span>N <span>and</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newx<span></span><span>&lt;</span>M <span>and</span> MAP[newy][newx] <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div>
<div>                MAP[newy][newx] <span></span><span>=</span> <span>1</span></div>
<div>                queue.append((newy,newx))</div>
<div>                visited[newy][newx] <span></span><span>=</span> visited[y][x] <span></span><span>+</span> <span>1</span></div>
<div>    <span>return</span> visited</div>
<div> </div>
<div><span>if</span> __name__ <span></span><span>=</span><span></span><span>=</span> <span>"__main__"</span>:</div>
<div>    M, N <span></span><span>=</span> map(<span>int</span>,sys.stdin.readline().split())</div>
<div>    MAP <span></span><span>=</span> [list(map(<span>int</span>,sys.stdin.readline().split())) <span>for</span> _ <span>in</span> <span>range</span>(N)]</div>
<div> </div>
<div>    flag <span></span><span>=</span> <span>1</span></div>
<div>    <span>for</span> i <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>        <span>for</span> j <span>in</span> <span>range</span>(<span>0</span>,M):</div>
<div>            <span>if</span> flag <span></span><span>=</span><span></span><span>=</span> <span>0</span> <span>or</span> MAP[i][j] <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div>
<div>                flag <span></span><span>=</span> <span>0</span></div>
<div>                break</div>
<div>    </div>
<div>    <span>if</span> flag <span></span><span>=</span><span></span><span>=</span> <span>1</span>: <span>#토마토가 다 익어있으면</span></div>
<div>        <span>print</span>(<span>0</span>)</div>
<div> </div>
<div>    <span>elif</span> flag <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div>
<div>        visited <span></span><span>=</span> bfs()</div>
<div>        cnt <span></span><span>=</span> <span>0</span></div>
<div>        <span>for</span> i <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>            <span>for</span> j <span>in</span> <span>range</span>(<span>0</span>,M):</div>
<div>                <span>if</span> flag <span></span><span>=</span><span></span><span>=</span> <span>1</span> <span>or</span> visited[i][j] <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div>
<div>                    flag <span></span><span>=</span> <span>1</span></div>
<div>                    break</div>
<div> </div>
<div>        <span>for</span> i <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>            <span>if</span> cnt <span></span><span>&lt;</span> max(visited[i]):</div>
<div>                cnt <span></span><span>=</span> max(visited[i])</div>
<div> </div>
<div>        </div>
<div>        <span>if</span> flag <span></span><span>=</span><span></span><span>=</span> <span>1</span>:</div>
<div>            <span>print</span>(<span></span><span>-</span><span>1</span>)</div>
<div>        <span>elif</span> cnt <span></span><span>=</span><span></span><span>=</span> <span>1</span>:</div>
<div>            <span>print</span>(<span>1</span>)</div>
<div>        <span>else</span>:</div>
<div>            <span>print</span>(cnt<span></span><span>-</span><span>1</span>)</div>
</div>
<div><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></div>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>
<p><br/><br/></p>
<h3> </h3>
<p> </p>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/89">Tistory (2020-04-17)</a></small></p>
