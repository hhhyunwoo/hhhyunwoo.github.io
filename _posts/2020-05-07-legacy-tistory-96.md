---
layout: "post"
title: "<2018 카카오 > \"n진수 게임\" (진법 변환)"
date: "2020-05-07 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-96/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/96"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<h2>N진수 게임</h2>
<p>튜브가 활동하는 코딩 동아리에서는 전통적으로 해오는 게임이 있다. 이 게임은 여러 사람이 둥글게 앉아서 숫자를 하나씩 차례대로 말하는 게임인데, 규칙은 다음과 같다.</p>
<ol>
<li>숫자를 0부터 시작해서 차례대로 말한다. 첫 번째 사람은 0, 두 번째 사람은 1, … 열 번째 사람은 9를 말한다.</li>
<li>10 이상의 숫자부터는 한 자리씩 끊어서 말한다. 즉 열한 번째 사람은 10의 첫 자리인 1, 열두 번째 사람은 둘째 자리인 0을 말한다.</li>
</ol>
<p>이렇게 게임을 진행할 경우,<br/>0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 1, 0, 1, 1, 1, 2, 1, 3, 1, 4, …<br/>순으로 숫자를 말하면 된다.</p>
<p>한편 코딩 동아리 일원들은 컴퓨터를 다루는 사람답게 이진수로 이 게임을 진행하기도 하는데, 이 경우에는<br/>0, 1, 1, 0, 1, 1, 1, 0, 0, 1, 0, 1, 1, 1, 0, 1, 1, 1, …<br/>순으로 숫자를 말하면 된다.</p>
<p>이진수로 진행하는 게임에 익숙해져 질려가던 사람들은 좀 더 난이도를 높이기 위해 이진법에서 십육진법까지 모든 진법으로 게임을 진행해보기로 했다. 숫자 게임이 익숙하지 않은 튜브는 게임에 져서 벌칙을 받는 굴욕을 피하기 위해, 자신이 말해야 하는 숫자를 스마트폰에 미리 출력해주는 프로그램을 만들려고 한다. 튜브의 프로그램을 구현하라.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<h3>입력 형식</h3>
<p>진법<span> </span>n, 미리 구할 숫자의 갯수<span> </span>t, 게임에 참가하는 인원<span> </span>m, 튜브의 순서<span> </span>p<span> </span>가 주어진다.</p>
<ul>
<li>2 ≦<span> </span>n<span> </span>≦ 16</li>
<li>0 ＜<span> </span>t<span> </span>≦ 1000</li>
<li>2 ≦<span> </span>m<span> </span>≦ 100</li>
<li>1 ≦<span> </span>p<span> </span>≦<span> </span>m</li>
</ul>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<h3>출력 형식</h3>
<p>튜브가 말해야 하는 숫자<span> </span>t개를 공백 없이 차례대로 나타낸 문자열. 단,<span> </span>10~15는 각각 대문자<span> </span>A~F로 출력한다.</p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>갑작스럽게 n진수 변환을 하니깐 코드가 조금 복잡하게 나왔다.</p>
<p>흠,,, idx를 찾는데 계속 m번까지 안찾고 바로 0번으로 가버려서 시간초과가 발생했는데 나는 내 알고리즘 로직 잘못이라고 생각하고 계속 헛돌았다.</p>
<p> </p>
<p>역시 디버깅의 중요성!</p>
<p> </p>
<p>아주 간단한 문제인데 조금 꼬아서 생각했더니 시간이 좀 걸렸다..ㅠㅠ</p>
<p> </p>
<p>다른분의 코드를 참고해서 아주 간단한 n진수 만드는 함수를 만들어봤다!</p>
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
</div>
</td>
<td>
<div>
<div>def change(number,base):</div>
<div>    i,j = divmod(number,base)</div>
<div>    if i == 0:</div>
<div>        return str(j)</div>
<div>    else:</div>
<div>        return change(i,base) + str(j)</div>
<div> </div>
</div>
<div><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></div>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>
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
</div>
</td>
<td>
<div>
<div><span>#2018 카카오 n진수 게임</span></div>
<div> </div>
<div>result <span></span><span>=</span> <span>""</span></div>
<div>alp <span></span><span>=</span> [<span>'A'</span>,<span>'B'</span>,<span>'C'</span>,<span>'D'</span>,<span>'E'</span>,<span>'F'</span>]</div>
<div><span>def</span> change(n, val):</div>
<div>    global result</div>
<div>    <span>if</span> val <span></span><span>=</span><span></span><span>=</span> <span>0</span>: <span>return</span></div>
<div>    r <span></span><span>=</span> val%n</div>
<div>    val <span></span><span>=</span> val<span></span><span>/</span><span></span><span>/</span>n</div>
<div>    change(n,val)</div>
<div>    <span>if</span> r<span></span><span>&gt;</span><span></span><span>=</span><span>10</span>:</div>
<div>        rr <span></span><span>=</span> r%<span>10</span></div>
<div>        r <span></span><span>=</span> alp[rr]</div>
<div>    result <span></span><span>+</span><span></span><span>=</span> <span>str</span>(r)</div>
<div>    </div>
<div><span>def</span> solution(n, t, m, p):</div>
<div>    global result</div>
<div>    answer <span></span><span>=</span> <span>''</span></div>
<div>    cnt <span></span><span>=</span> <span>0</span></div>
<div>    change_res <span></span><span>=</span> <span>"00"</span></div>
<div>    val <span></span><span>=</span> <span>1</span></div>
<div>    idx <span></span><span>=</span> <span>1</span></div>
<div>    <span>while</span> cnt<span></span><span>&lt;</span>t:</div>
<div>        result <span></span><span>=</span> <span>""</span></div>
<div>        change(n,val)</div>
<div>        change_res <span></span><span>+</span><span></span><span>=</span> result</div>
<div>        <span>if</span> idx%m <span></span><span>=</span><span></span><span>=</span> <span>0</span>:</div>
<div>            tmp <span></span><span>=</span> m</div>
<div>        <span>else</span>:</div>
<div>            tmp<span></span><span>=</span> idx%m</div>
<div>        <span>if</span> tmp <span></span><span>=</span><span></span><span>=</span> p:</div>
<div>            answer <span></span><span>+</span><span></span><span>=</span> change_res[idx]</div>
<div>            cnt <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div>        val <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div>        idx <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div>    <span>return</span> answer</div>
<div> </div>
<div><span>if</span> __name__ <span></span><span>=</span><span></span><span>=</span> <span>"__main__"</span>:</div>
<div>    <span>print</span>(solution(<span>16</span>,<span>16</span>,<span>2</span>,<span>2</span>))</div>
<div> </div>
<div> </div>
</div>
<div><a href="http://colorscripter.com/info#e">Colored by Color Scripter</a></div>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
<p> </p>
</div>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/96">Tistory (2020-05-07)</a></small></p>
