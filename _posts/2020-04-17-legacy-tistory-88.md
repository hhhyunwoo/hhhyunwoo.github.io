---
layout: "post"
title: "<백준 알고리즘> 2178번 \"미로 탐색\""
date: "2020-04-17 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-88/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/88"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>N×M크기의 배열로 표현되는 미로가 있다.</p>
<table>
<tbody>
<tr>
<td>1</td>
<td>0</td>
<td>1</td>
<td>1</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
</tr>
<tr>
<td>1</td>
<td>0</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
<tr>
<td>1</td>
<td>1</td>
<td>1</td>
<td>0</td>
<td>1</td>
<td>1</td>
</tr>
</tbody>
</table>
<p>미로에서 1은 이동할 수 있는 칸을 나타내고, 0은 이동할 수 없는 칸을 나타낸다. 이러한 미로가 주어졌을 때, (1, 1)에서 출발하여 (N, M)의 위치로 이동할 때 지나야 하는 최소의 칸 수를 구하는 프로그램을 작성하시오. 한 칸에서 다른 칸으로 이동할 때, 서로 인접한 칸으로만 이동할 수 있다.</p>
<p>위의 예에서는 15칸을 지나야 (N, M)의 위치로 이동할 수 있다. 칸을 셀 때에는 시작 위치와 도착 위치도 포함한다.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p><span>첫째 줄에 두 정수 N, M(2 ≤ N, M ≤ 100)이 주어진다. 다음 N개의 줄에는 M개의 정수로 미로가 주어진다. 각각의 수들은<span> </span></span><b>붙어서</b><span><span> </span>입력으로 주어진다.</span></p>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 지나야 하는 최소의 칸 수를 출력한다. 항상 도착위치로 이동할 수 있는 경우만 입력으로 주어진다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p><span>맨 처음에는 시작점에서 끝점으로 가는 것이기 때문에 당연히 DFS로 쭉 파고드는 것이라 생각했다.</span></p>
<p><span>그런데 1프로에서 안가다가 계속 시간초과로 터졌다.</span></p>
<p> </p>
<p><span>조금 찾아보니 최단 거리는 무조건 BFS라고 한다!</span></p>
<p><span>DFS같은 경우는 최단 거리로 엄청나게 많은 경우의 수가 나오기 때문에 시간복잡도가 지수가 나온다.</span></p>
<p> </p>
<p><span>그래서 BFS로 구현을 하는데 아무리 생각해도 접근법이 이해가 안되었다. </span></p>
<p> </p>
<p><span>COUNT를 어떤식으로 해야하지?</span></p>
<p><span>큐에 append할때 count를 해버리니 모든 갈 수있는 경우에 다 count를 해버렸다.</span></p>
<p> </p>
<p><span>그래서 visited를 이용하는 것이다!</span></p>
<p><span>visited가 단순히 방문했다는 것을 의미하는 것이 아니라, 이전의 길에서 현재의 길까지 오는  길이를 체크하는 것이다.</span></p>
<p> </p>
<p><span>조금 다른 접근법이었다.</span></p>
<p> </p>
<p><span>원래 미로 찾기에서 BFS를 사용할 때 visited를 안쓰고 MAP의 값을 0으로 주어서 못가게 만들었었는데 이번 문제는 거리를 측정하는 것이기 때문에 조금 다른 방법을 적용해야 했던 것 같다.</span></p>
<p> </p>
<p><span>쉬운문제인 줄 알았는데 조금 어색해서 힘들었다.</span></p>
<p> </p>
<p><span>미로 최단 거리 문제 중 아주 전형적인 문제이다. </span></p>
<p><span>나중에 몇 번 더 풀어봐야겠다!</span></p>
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
</div>
</td>
<td>
<div>
<div><span>import</span> sys</div>
<div>dy <span></span><span>=</span> [<span></span><span>-</span><span>1</span>,<span>1</span>,<span>0</span>,<span>0</span>]</div>
<div>dx <span></span><span>=</span> [<span>0</span>,<span>0</span>,<span></span><span>-</span><span>1</span>,<span>1</span>]</div>
<div>answer <span></span><span>=</span> <span>99999999</span></div>
<div> </div>
<div><span>def</span> bfs(y,x,visited):</div>
<div>    queue <span></span><span>=</span> list()</div>
<div>    queue.append((y,x))</div>
<div>    cnt <span></span><span>=</span> <span>0</span></div>
<div>    newy,newx <span></span><span>=</span> <span>0</span>,<span>0</span></div>
<div> </div>
<div>    <span>while</span> queue:</div>
<div>        pos <span></span><span>=</span> queue.pop(<span>0</span>)</div>
<div>        cnt <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div>        y <span></span><span>=</span> pos[<span>0</span>]</div>
<div>        x <span></span><span>=</span> pos[<span>1</span>]</div>
<div>        <span>if</span> y <span></span><span>=</span><span></span><span>=</span> N<span></span><span>-</span><span>1</span> <span>and</span> x <span></span><span>=</span><span></span><span>=</span> M<span></span><span>-</span><span>1</span>:</div>
<div>            <span>return</span> visited[y][x]</div>
<div> </div>
<div>        <span>for</span> dir <span>in</span> <span>range</span>(<span>0</span>,<span>4</span>):</div>
<div>            newy <span></span><span>=</span> y<span></span><span>+</span>dy[dir]</div>
<div>            newx <span></span><span>=</span> x<span></span><span>+</span>dx[dir]</div>
<div>            <span>if</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newy<span></span><span>&lt;</span>N <span>and</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newx<span></span><span>&lt;</span>M <span>and</span> visited[newy][newx] <span></span><span>=</span><span></span><span>=</span> <span>0</span> <span>and</span> MAP[newy][newx] <span></span><span>=</span><span></span><span>=</span> <span>1</span>:</div>
<div>                queue.append((newy,newx))</div>
<div>                visited[newy][newx] <span></span><span>=</span> visited[y][x] <span></span><span>+</span> <span>1</span></div>
<div> </div>
<div> </div>
<div><span>def</span> dfs(y,x,visited,cnt):</div>
<div>    global answer</div>
<div>    <span>if</span> y <span></span><span>=</span><span></span><span>=</span> (N<span></span><span>-</span><span>1</span>) <span>and</span> x <span></span><span>=</span><span></span><span>=</span> (M<span></span><span>-</span><span>1</span>):</div>
<div>        answer <span></span><span>=</span> min(answer,cnt)</div>
<div>        <span>return</span></div>
<div>    <span>if</span> cnt <span></span><span>&gt;</span><span></span><span>=</span> answer:</div>
<div>        <span>return</span></div>
<div> </div>
<div>    <span>for</span> dir <span>in</span> <span>range</span>(<span>0</span>,<span>4</span>):</div>
<div>        newy <span></span><span>=</span> y<span></span><span>+</span>dy[dir]</div>
<div>        newx <span></span><span>=</span> x<span></span><span>+</span>dx[dir]</div>
<div>        <span>if</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newy<span></span><span>&lt;</span>N <span>and</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newx<span></span><span>&lt;</span>M <span>and</span> visited[newy][newx] <span></span><span>=</span><span></span><span>=</span> <span>0</span> <span>and</span> MAP[newy][newx] <span></span><span>=</span><span></span><span>=</span> <span>1</span>:</div>
<div>            visited[newy][newx] <span></span><span>=</span> <span>1</span></div>
<div>            dfs(newy,newx,visited,cnt<span></span><span>+</span><span>1</span>)</div>
<div>            visited[newy][newx] <span></span><span>=</span> <span>0</span></div>
<div> </div>
<div><span>if</span> __name__ <span></span><span>=</span><span></span><span>=</span> <span>"__main__"</span>:</div>
<div>    N,M <span></span><span>=</span> map(<span>int</span>,sys.stdin.readline().split())</div>
<div>    MAP <span></span><span>=</span> [[<span>0</span> <span>for</span> _ <span>in</span> <span>range</span>(M)] <span>for</span> _ <span>in</span> <span>range</span>(N)]</div>
<div>    arr <span></span><span>=</span> [<span>str</span>(sys.stdin.readline()) <span>for</span> _ <span>in</span> <span>range</span>(N)]</div>
<div>    <span>for</span> i <span>in</span> <span>range</span>(<span>0</span>,N):</div>
<div>        <span>for</span> j <span>in</span> <span>range</span>(<span>0</span>,M):</div>
<div>            MAP[i][j] <span></span><span>=</span> <span>int</span>(arr[i][j])</div>
<div>    </div>
<div>    visited <span></span><span>=</span> [[<span>0</span> <span>for</span> _ <span>in</span> <span>range</span>(M)] <span>for</span> _ <span>in</span> <span>range</span>(N)]</div>
<div>    visited[<span>0</span>][<span>0</span>] <span></span><span>=</span> <span>1</span></div>
<div>    <span>#dfs(0,0,visited,1)</span></div>
<div>    answer <span></span><span>=</span> bfs(<span>0</span>,<span>0</span>,visited)</div>
<div>    <span>print</span>(answer)</div>
<div>    </div>
</div>
<div><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></div>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/88">Tistory (2020-04-17)</a></small></p>
