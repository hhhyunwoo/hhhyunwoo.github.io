---
layout: "post"
title: "<백준 알고리즘> 14502번 \"연구소\""
date: "2020-04-16 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-86/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/86"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>인체에 치명적인 바이러스를 연구하던 연구소에서 바이러스가 유출되었다. 다행히 바이러스는 아직 퍼지지 않았고, 바이러스의 확산을 막기 위해서 연구소에 벽을 세우려고 한다.</p>
<p>연구소는 크기가 N×M인 직사각형으로 나타낼 수 있으며, 직사각형은 1×1 크기의 정사각형으로 나누어져 있다. 연구소는 빈 칸, 벽으로 이루어져 있으며, 벽은 칸 하나를 가득 차지한다. </p>
<p>일부 칸은 바이러스가 존재하며, 이 바이러스는 상하좌우로 인접한 빈 칸으로 모두 퍼져나갈 수 있다. 새로 세울 수 있는 벽의 개수는 3개이며, 꼭 3개를 세워야 한다.</p>
<p>예를 들어, 아래와 같이 연구소가 생긴 경우를 살펴보자.</p>
<p>2 0 0 0 1 1 0</p>
<p>0 0 1 0 1 2 0</p>
<p>0 1 1 0 1 0 0</p>
<p>0 1 0 0 0 0 0</p>
<p>0 0 0 0 0 1 1</p>
<p>0 1 0 0 0 0 0</p>
<p>0 1 0 0 0 0 0</p>
<p>이때, 0은 빈 칸, 1은 벽, 2는 바이러스가 있는 곳이다. 아무런 벽을 세우지 않는다면, 바이러스는 모든 빈 칸으로 퍼져나갈 수 있다.</p>
<p>2행 1열, 1행 2열, 4행 6열에 벽을 세운다면 지도의 모양은 아래와 같아지게 된다.</p>
<p>2 1 0 0 1 1 0</p>
<p>1 0 1 0 1 2 0</p>
<p>0 1 1 0 1 0 0</p>
<p>0 1 0 0 0 1 0</p>
<p>0 0 0 0 0 1 1</p>
<p>0 1 0 0 0 0 0</p>
<p>0 1 0 0 0 0 0</p>
<p>바이러스가 퍼진 뒤의 모습은 아래와 같아진다.</p>
<p>2 1 0 0 1 1 2</p>
<p>1 0 1 0 1 2 2</p>
<p>0 1 1 0 1 2 2</p>
<p>0 1 0 0 0 1 2</p>
<p>0 0 0 0 0 1 1</p>
<p>0 1 0 0 0 0 0</p>
<p>0 1 0 0 0 0 0</p>
<p>벽을 3개 세운 뒤, 바이러스가 퍼질 수 없는 곳을 안전 영역이라고 한다. 위의 지도에서 안전 영역의 크기는 27이다.</p>
<p>연구소의 지도가 주어졌을 때 얻을 수 있는 안전 영역 크기의 최댓값을 구하는 프로그램을 작성하시오.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p> </p>
<p>첫째 줄에 지도의 세로 크기 N과 가로 크기 M이 주어진다. (3 ≤ N, M ≤ 8)</p>
<p>둘째 줄부터 N개의 줄에 지도의 모양이 주어진다. 0은 빈 칸, 1은 벽, 2는 바이러스가 있는 위치이다. 2의 개수는 2보다 크거나 같고, 10보다 작거나 같은 자연수이다.</p>
<p>빈 칸의 개수는 3개 이상이다.</p>
<h4><b>Output</b></h4>
<hr/>
<p><span>첫째 줄에 얻을 수 있는 안전 영역의 최대 크기를 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>음 처음에는 DFS로 벽을 세우고, DFS로 바이러스를 퍼트렸다.</p>
<p>그랬더니 비주얼 코드에서 케이스 하나 돌아가는데 막 1분이 걸렸다.</p>
<p> </p>
<p>그래서 바이러스 퍼트리는 부분을 BFS로 수정하였다. 그랬더니 조금 속도가 나아졌다.</p>
<p>근데 계속 7%에서 틀렸다고 나왔다.</p>
<p> </p>
<p>코드를 조금 수정해보니 성공했다.</p>
<p> </p>
<p>문제는 virus()에서 벽을 세운 맵을 기준으로 BFS를 수행하는데 2 인 부분을 찾아서 queue 에 넣었다. 근데 넣는 부분과 BFS를 진행하는 부분을 2중 포문 안에 while을 두고 진행했는데 그 부분이 문제인 것 같았다.</p>
<p>이유는 자세히 모르겠다 ㅜㅜ</p>
<p> </p>
<p>시간이 꽤 걸린 문제였다!</p>
<p> </p>
<h4><b>소스코드</b></h4>
<div><table><tr><td><div><div>1</div><div>2</div><div>3</div><div>4</div><div>5</div><div>6</div><div>7</div><div>8</div><div>9</div><div>10</div><div>11</div><div>12</div><div>13</div><div>14</div><div>15</div><div>16</div><div>17</div><div>18</div><div>19</div><div>20</div><div>21</div><div>22</div><div>23</div><div>24</div><div>25</div><div>26</div><div>27</div><div>28</div><div>29</div><div>30</div><div>31</div><div>32</div><div>33</div><div>34</div><div>35</div><div>36</div><div>37</div><div>38</div><div>39</div><div>40</div><div>41</div><div>42</div><div>43</div><div>44</div><div>45</div><div>46</div><div>47</div><div>48</div><div>49</div><div>50</div><div>51</div><div>52</div><div>53</div><div>54</div><div>55</div><div>56</div><div>57</div></div></td><td><div><div><span>#14502 연구소</span></div><div> </div><div><span>import</span> copy</div><div> </div><div>dy <span></span><span>=</span> [<span></span><span>-</span><span>1</span>,<span>1</span>,<span>0</span>,<span>0</span>]</div><div>dx <span></span><span>=</span> [<span>0</span>,<span>0</span>,<span></span><span>-</span><span>1</span>,<span>1</span>]</div><div>MAX <span></span><span>=</span> <span>0</span></div><div>MAP2 <span></span><span>=</span> list()</div><div><span>def</span> virus(MAP2):</div><div>    queue <span></span><span>=</span> list()</div><div>    </div><div>    <span>for</span> y <span>in</span> <span>range</span>(<span>0</span>,N):</div><div>        <span>for</span> x <span>in</span> <span>range</span>(<span>0</span>,M):</div><div>            <span>if</span> MAP2[y][x] <span></span><span>=</span><span></span><span>=</span> <span>2</span>:</div><div>                queue.append((y,x))</div><div> </div><div>    <span>while</span> queue:</div><div>        pos <span></span><span>=</span> queue.pop(<span>0</span>)</div><div>        y <span></span><span>=</span> pos[<span>0</span>]</div><div>        x <span></span><span>=</span> pos[<span>1</span>]</div><div>        <span>for</span> dir <span>in</span> <span>range</span>(<span>0</span>,<span>4</span>):</div><div>            newy <span></span><span>=</span> y<span></span><span>+</span>dy[dir]</div><div>            newx <span></span><span>=</span> x<span></span><span>+</span>dx[dir]</div><div>            <span>if</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newy<span></span><span>&lt;</span>N <span>and</span> <span>0</span><span>&lt;</span><span></span><span>=</span>newx<span></span><span>&lt;</span>M <span>and</span> MAP2[newy][newx] <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div><div>                MAP2[newy][newx] <span></span><span>=</span> <span>2</span></div><div>                queue.append((newy,newx))</div><div>    </div><div> </div><div><span>def</span> dfs(MAP,cnt):</div><div>    global MAX</div><div>    <span>if</span> cnt <span></span><span>=</span><span></span><span>=</span> <span>3</span>:</div><div>        <span>#빈칸 check</span></div><div>        MAP2 <span></span><span>=</span> copy.deepcopy(MAP) <span>#바이러스가 퍼질 새로운 맵 생성</span></div><div>        virus(MAP2)</div><div>        survive <span></span><span>=</span> <span>0</span></div><div>        <span>for</span> y <span>in</span> <span>range</span>(<span>0</span>,N):</div><div>            <span>for</span> x <span>in</span> <span>range</span>(<span>0</span>,M):</div><div>                <span>if</span> MAP2[y][x] <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div><div>                    survive <span></span><span>+</span><span></span><span>=</span> <span>1</span></div><div>        <span>if</span> MAX <span></span><span>&lt;</span> survive:</div><div>            MAX <span></span><span>=</span> survive</div><div>        <span>return</span></div><div> </div><div>    <span>for</span> row <span>in</span> <span>range</span>(<span>0</span>,N):</div><div>        <span>for</span> col <span>in</span> <span>range</span>(<span>0</span>,M):</div><div>            <span>if</span> MAP[row][col] <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div><div>                MAP[row][col] <span></span><span>=</span> <span>1</span></div><div>                dfs(MAP,cnt<span></span><span>+</span><span>1</span>)</div><div>                MAP[row][col] <span></span><span>=</span> <span>0</span></div><div> </div><div><span>if</span> __name__ <span></span><span>=</span><span></span><span>=</span> <span>"__main__"</span>:</div><div>    N,M <span></span><span>=</span> map(<span>int</span>,input().split())</div><div> </div><div>    MAP <span></span><span>=</span> [list(map(<span>int</span>,input().split())) <span>for</span> _ <span>in</span> <span>range</span>(N)]</div><div>    dfs(MAP,<span>0</span>)</div><div>    <span>print</span>(MAX)</div><div> </div></div><div><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></div></td><td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td></tr></table></div>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/86">Tistory (2020-04-16)</a></small></p>
