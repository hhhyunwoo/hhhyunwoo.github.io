---
layout: "post"
title: "<2018 카카오> \"방금그곡\""
date: "2020-05-07 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-97/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/97"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>라디오를 자주 듣는 네오는 라디오에서 방금 나왔던 음악이 무슨 음악인지 궁금해질 때가 많다. 그럴 때 네오는 다음 포털의 '방금그곡' 서비스를 이용하곤 한다. 방금그곡에서는 TV, 라디오 등에서 나온 음악에 관해 제목 등의 정보를 제공하는 서비스이다.</p>
<p>네오는 자신이 기억한 멜로디를 가지고 방금그곡을 이용해 음악을 찾는다. 그런데 라디오 방송에서는 한 음악을 반복해서 재생할 때도 있어서 네오가 기억하고 있는 멜로디는 음악 끝부분과 처음 부분이 이어서 재생된 멜로디일 수도 있다. 반대로, 한 음악을 중간에 끊을 경우 원본 음악에는 네오가 기억한 멜로디가 들어있다 해도 그 곡이 네오가 들은 곡이 아닐 수도 있다. 그렇기 때문에 네오는 기억한 멜로디를 재생 시간과 제공된 악보를 직접 보면서 비교하려고 한다. 다음과 같은 가정을 할 때 네오가 찾으려는 음악의 제목을 구하여라.</p>
<ul>
<li>방금그곡 서비스에서는 음악 제목, 재생이 시작되고 끝난 시각, 악보를 제공한다.</li>
<li>네오가 기억한 멜로디와 악보에 사용되는 음은 C, C#, D, D#, E, F, F#, G, G#, A, A#, B 12개이다.</li>
<li>각 음은 1분에 1개씩 재생된다. 음악은 반드시 처음부터 재생되며 음악 길이보다 재생된 시간이 길 때는 음악이 끊김 없이 처음부터 반복해서 재생된다. 음악 길이보다 재생된 시간이 짧을 때는 처음부터 재생 시간만큼만 재생된다.</li>
<li>음악이 00:00를 넘겨서까지 재생되는 일은 없다.</li>
<li>조건이 일치하는 음악이 여러 개일 때에는 라디오에서 재생된 시간이 제일 긴 음악 제목을 반환한다. 재생된 시간도 같을 경우 먼저 입력된 음악 제목을 반환한다.</li>
<li>조건이 일치하는 음악이 없을 때에는<span> </span>`(None)`을 반환한다.</li>
</ul>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p>입력으로 네오가 기억한 멜로디를 담은 문자열<span> </span>m과 방송된 곡의 정보를 담고 있는 배열<span> </span>musicinfos가 주어진다.</p>
<ul>
<li>m은 음<span> </span>1개 이상<span> </span>1439개 이하로 구성되어 있다.</li>
<li>musicinfos는<span> </span>100개 이하의 곡 정보를 담고 있는 배열로, 각각의 곡 정보는 음악이 시작한 시각, 끝난 시각, 음악 제목, 악보 정보가 ','로 구분된 문자열이다.
<ul>
<li>음악의 시작 시각과 끝난 시각은 24시간<span> </span>HH:MM<span> </span>형식이다.</li>
<li>음악 제목은 ',' 이외의 출력 가능한 문자로 표현된 길이<span> </span>1<span> </span>이상<span> </span>64<span> </span>이하의 문자열이다.</li>
<li>악보 정보는 음<span> </span>1개 이상<span> </span>1439개 이하로 구성되어 있다.</li>
</ul>
</li>
</ul>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>조건과 일치하는 음악 제목을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p><span>지하철에서 로직 생각하고 코드로 구현한 문제이다</span></p>
<p> </p>
<p><span>재밌는 문재였다.</span></p>
<p> </p>
<p><span>맨첨에는 단순하게 접근하였다가 #이 들어간 부분은 인덱스로 구별하지 못한다는 것을 알고 다시 한번 생각하게 되었다.</span></p>
<p> </p>
<p><span>그래서 replace를 생각했지만 그것보단 그냥 임의의 값으로 바꿔주는 것이 이득이라고 생각했다.</span></p>
<p><span>왜냐면 우리가 찾는 값은 멜로디가 아니라 단순 멜로디 유무를 통해 타이틀을 얻는 것이기 때문이다.</span></p>
<p> </p>
<p><span>그래서 멜로디 값들을 바꿔주었다.</span></p>
<p><span>나는 </span></p>
<p><span>1번 시간계산</span></p>
<p><span>2번 멜로디 변경 및 멜로디 계산</span></p>
<p><span>3번 계산한 멜로디들을 가지고 m이랑 비교</span></p>
<p><span>였다.</span></p>
<p> </p>
<p><span>살짝 애매한게 만약 시간이 23:09 - 00:05 인 부분 이랑 23:59 - 23:58 인 경우를 처리하지 않았을때도 통과가 되었다. </span></p>
<p><span>앗! 조건문에 00:00을 넘기지 않는다고 적혀있다,, ㅎㅎㅎ 뻘짓했네</span></p>
<p> </p>
<p><span>맨첨에는 none을 출력하지 않고 계속 런타임 에러가 발생해서 당황하면서 뻘짓한 것 같다.</span></p>
<p> </p>
<p><span>어쨌든 여기서 중요한 점은 시간계산하는 식 구하기와 멜로디를 변경할때 계산한 시간 값으로 하는 것인 것 같다</span></p>
<p> </p>
<p><span>흥미로운 문제였다. 딱 적당한 난이도,, ㅎㅎ</span></p>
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
</div>
</td>
<td>
<div>
<div><span># C# D# F# G# A# -&gt; 1,2,3,4,5</span></div>
<div><span>def</span> change(val): <span>#멜로디 #들어간것들 바꾸기</span></div>
<div>    tmp <span></span><span>=</span> <span>""</span></div>
<div>    i <span></span><span>=</span> <span>0</span></div>
<div>    <span>while</span> i<span></span><span>&lt;</span><span>len</span>(val):</div>
<div>        <span>if</span> i<span></span><span>+</span><span>1</span><span>&lt;</span><span>len</span>(val) <span>and</span> val[i<span></span><span>+</span><span>1</span>] <span></span><span>=</span><span></span><span>=</span> <span>'#'</span>:</div>
<div>            <span>if</span> val[i] <span></span><span>=</span><span></span><span>=</span> <span>'C'</span>:</div>
<div>                tmp <span></span><span>+</span><span></span><span>=</span> <span>'1'</span></div>
<div>            <span>elif</span> val[i] <span></span><span>=</span><span></span><span>=</span> <span>'D'</span>:</div>
<div>                tmp <span></span><span>+</span><span></span><span>=</span> <span>'2'</span></div>
<div>            <span>elif</span> val[i] <span></span><span>=</span><span></span><span>=</span> <span>'F'</span>:</div>
<div>                tmp <span></span><span>+</span><span></span><span>=</span> <span>'3'</span></div>
<div>            <span>elif</span> val[i] <span></span><span>=</span><span></span><span>=</span> <span>'G'</span>:</div>
<div>                tmp <span></span><span>+</span><span></span><span>=</span> <span>'4'</span></div>
<div>            <span>elif</span> val[i] <span></span><span>=</span><span></span><span>=</span> <span>'A'</span>:</div>
<div>                tmp <span></span><span>+</span><span></span><span>=</span> <span>'5'</span></div>
<div>            i <span></span><span>+</span><span></span><span>=</span> <span>2</span></div>
<div>        <span>else</span>:</div>
<div>            tmp <span></span><span>+</span><span></span><span>=</span> val[i]</div>
<div>            i <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div>    <span>return</span> tmp</div>
<div><span>def</span> solution(m, musicinfos):</div>
<div>    answer <span></span><span>=</span> <span>''</span></div>
<div>    m <span></span><span>=</span> change(m)</div>
<div>    musics <span></span><span>=</span> []</div>
<div>    mel_res <span></span><span>=</span> []</div>
<div>    res <span></span><span>=</span> []</div>
<div>    <span>for</span> val <span>in</span> musicinfos:</div>
<div>        musics.append(list(map(<span>str</span>,val.split(<span>','</span>))))</div>
<div>    <span>#start,end,title,melody</span></div>
<div>    <span>for</span> music <span>in</span> musics:</div>
<div>        <span>#시간계산</span></div>
<div>        start_h,start_m <span></span><span>=</span> <span>int</span>(music[<span>0</span>][:<span>2</span>]), <span>int</span>(music[<span>0</span>][<span>3</span>:])</div>
<div>        end_h,end_m <span></span><span>=</span> <span>int</span>(music[<span>1</span>][:<span>2</span>]), <span>int</span>(music[<span>1</span>][<span>3</span>:])</div>
<div>        <span>if</span> end_h <span></span><span>&lt;</span> start_h <span>or</span> (end_h<span></span><span>=</span><span></span><span>=</span>start_h <span>and</span> start_m<span></span><span>&gt;</span>end_m): <span>#23 - 00</span></div>
<div>            time <span></span><span>=</span> (<span>23</span><span>-</span>start_h<span></span><span>+</span>end_h)<span></span><span>*</span><span>60</span> <span></span><span>+</span> (<span>60</span><span>-</span>start_m <span></span><span>+</span> end_m)</div>
<div>        <span>else</span>:</div>
<div>            time <span></span><span>=</span> (end_h<span></span><span>-</span>start_h)<span></span><span>*</span><span>60</span> <span></span><span>+</span> end_m <span></span><span>-</span> start_m</div>
<div>        <span>#멜로디 변경 및 계산</span></div>
<div>        melody <span></span><span>=</span> change(music[<span>3</span>])</div>
<div>        <span>if</span> time<span></span><span>&gt;</span><span>len</span>(melody):</div>
<div>            tmp <span></span><span>=</span> melody<span></span><span>*</span>(time<span></span><span>/</span><span></span><span>/</span><span>len</span>(melody)) <span></span><span>+</span> melody[:time%<span>len</span>(melody)]</div>
<div>        <span>else</span>:</div>
<div>            tmp <span></span><span>=</span> melody[:time]</div>
<div>        mel_res.append([tmp,time,music[<span>2</span>]])</div>
<div>        <span>#멜로디,시간,제목 리턴</span></div>
<div> </div>
<div>    <span>#m 값 가지고 일치 여부 판단</span></div>
<div>    <span>for</span> mel <span>in</span> mel_res:</div>
<div>        <span>if</span> m <span>in</span> mel[<span>0</span>]:</div>
<div>            res.append(mel)</div>
<div>    </div>
<div>    res <span></span><span>=</span> sorted(res,key<span></span><span>=</span>lambda k: k[<span>1</span>],reverse<span></span><span>=</span>True)</div>
<div>    <span>if</span> <span>not</span> res:</div>
<div>        answer <span></span><span>=</span> <span>"(None)"</span></div>
<div>    <span>else</span>:</div>
<div>        answer <span></span><span>=</span> res[<span>0</span>][<span>2</span>]</div>
<div> </div>
<div>    <span>return</span> answer</div>
<div> </div>
<div><span>if</span> __name__ <span></span><span>=</span><span></span><span>=</span> <span>"__main__"</span>:</div>
<div>    <span>print</span>(solution(<span>'ABC'</span>,[<span>'23:59,23:58,WORLD,C#D#F#G#A#'</span>, <span>'13:00,13:05,WORLD2,ABCDEF'</span>]))</div>
</div>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>
<p> </p>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/97">Tistory (2020-05-07)</a></small></p>
