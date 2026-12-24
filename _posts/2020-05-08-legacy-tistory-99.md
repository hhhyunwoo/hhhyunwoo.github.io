---
layout: "post"
title: "<2018 카카오> \"파일명 정렬\""
date: "2020-05-08 00:00:00 +0900"
categories: ["tech/coding"]
permalink: "/posts/legacy-tistory-99/"
render_with_liquid: false
legacy_source: "Tistory"
legacy_url: "https://qrlagusdn.tistory.com/99"
legacy_original_category: "IT/알고리즘"
---

<div class="legacy-article">
<h4><b>문제 조건</b></h4>
<hr/>
<p>세 차례의 코딩 테스트와 두 차례의 면접이라는 기나긴 블라인드 공채를 무사히 통과해 카카오에 입사한 무지는 파일 저장소 서버 관리를 맡게 되었다.</p>
<p>저장소 서버에는 프로그램의 과거 버전을 모두 담고 있어, 이름 순으로 정렬된 파일 목록은 보기가 불편했다. 파일을 이름 순으로 정렬하면 나중에 만들어진 ver-10.zip이 ver-9.zip보다 먼저 표시되기 때문이다.</p>
<p>버전 번호 외에도 숫자가 포함된 파일 목록은 여러 면에서 관리하기 불편했다. 예컨대 파일 목록이 [img12.png,<span> </span>img10.png,<span> </span>img2.png,<span> </span>img1.png]일 경우, 일반적인 정렬은 [img1.png,<span> </span>img10.png,<span> </span>img12.png,<span> </span>img2.png] 순이 되지만, 숫자 순으로 정렬된 [img1.png,<span> </span>img2.png,<span> </span>img10.png, img12.png"] 순이 훨씬 자연스럽다.</p>
<p>무지는 단순한 문자 코드 순이 아닌, 파일명에 포함된 숫자를 반영한 정렬 기능을 저장소 관리 프로그램에 구현하기로 했다.</p>
<p>소스 파일 저장소에 저장된 파일명은 100 글자 이내로, 영문 대소문자, 숫자, 공백("<span> </span>), 마침표(.), 빼기 부호(-")만으로 이루어져 있다. 파일명은 영문자로 시작하며, 숫자를 하나 이상 포함하고 있다.</p>
<p>파일명은 크게 HEAD, NUMBER, TAIL의 세 부분으로 구성된다.</p>
<ul>
<li>HEAD는 숫자가 아닌 문자로 이루어져 있으며, 최소한 한 글자 이상이다.</li>
<li>NUMBER는 한 글자에서 최대 다섯 글자 사이의 연속된 숫자로 이루어져 있으며, 앞쪽에 0이 올 수 있다.<span> </span>0부터<span> </span>99999<span> </span>사이의 숫자로,<span> </span>00000이나<span> </span>0101<span> </span>등도 가능하다.</li>
<li>TAIL은 그 나머지 부분으로, 여기에는 숫자가 다시 나타날 수도 있으며, 아무 글자도 없을 수 있다.</li>
</ul>
<p>파일명HEADNUMBERTAIL</p>
<table>
<tbody>
<tr>
<td>foo9.txt</td>
<td>foo</td>
<td>9</td>
<td>.txt</td>
</tr>
<tr>
<td>foo010bar020.zip</td>
<td>foo</td>
<td>010</td>
<td>bar020.zip</td>
</tr>
<tr>
<td>F-15</td>
<td>F-</td>
<td>15</td>
<td>(빈 문자열)</td>
</tr>
</tbody>
</table>
<p>파일명을 세 부분으로 나눈 후, 다음 기준에 따라 파일명을 정렬한다.</p>
<ul>
<li>파일명은 우선 HEAD 부분을 기준으로 사전 순으로 정렬한다. 이때, 문자열 비교 시 대소문자 구분을 하지 않는다.<span> </span>MUZI와<span> </span>muzi,<span> </span>MuZi는 정렬 시에 같은 순서로 취급된다.</li>
<li>파일명의 HEAD 부분이 대소문자 차이 외에는 같을 경우, NUMBER의 숫자 순으로 정렬한다. 9 &lt; 10 &lt; 0011 &lt; 012 &lt; 13 &lt; 014 순으로 정렬된다. 숫자 앞의 0은 무시되며, 012와 12는 정렬 시에 같은 같은 값으로 처리된다.</li>
<li>두 파일의 HEAD 부분과, NUMBER의 숫자도 같을 경우, 원래 입력에 주어진 순서를 유지한다.<span> </span>MUZI01.zip과<span> </span>muzi1.png가 입력으로 들어오면, 정렬 후에도 입력 시 주어진 두 파일의 순서가 바뀌어서는 안 된다.</li>
</ul>
<p>무지를 도와 파일명 정렬 프로그램을 구현하라.</p>
<p> </p>
<h4><b>Input</b></h4>
<hr/>
<p>입력으로 배열<span> </span>files가 주어진다.</p>
<ul>
<li>files는 1000 개 이하의 파일명을 포함하는 문자열 배열이다.</li>
<li>각 파일명은 100 글자 이하 길이로, 영문 대소문자, 숫자, 공백("<span> </span>), 마침표(.), 빼기 부호(-")만으로 이루어져 있다. 파일명은 영문자로 시작하며, 숫자를 하나 이상 포함하고 있다.</li>
<li>중복된 파일명은 없으나, 대소문자나 숫자 앞부분의 0 차이가 있는 경우는 함께 주어질 수 있다. (muzi1.txt,<span> </span>MUZI1.txt,<span> </span>muzi001.txt,<span> </span>muzi1.TXT는 함께 입력으로 주어질 수 있다.)</li>
</ul>
<p> </p>
<h4><b>Output</b></h4>
<hr/>
<p><span>위 기준에 따라 정렬된 배열을 출력한다.</span></p>
<p> </p>
<h4><b>생각한 아이디어</b></h4>
<hr/>
<p>음 그냥 head, number, tail을 구분해서 푸는 간단한 문제이다.</p>
<p> </p>
<p>많은 사람들이 import re 해서 정규화를 사용하던데 정규화 부분은 꼭 공부를 해봐야겠다.</p>
<p>아직 잘 몰라서 못사용하고 있다.</p>
<p> </p>
<p>코드는 단순히 값들을 구분하고 정렬을 하면 나오는 간단한 문제이다!!</p>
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
</div>
</td>
<td>
<div>
<div><span>#2018 카카오 파일명 정렬</span></div>
<div> </div>
<div><span>def</span> solution(files):</div>
<div>    answer <span></span><span>=</span> []</div>
<div>    file_list <span></span><span>=</span> []</div>
<div>    <span>for</span> <span>file</span> <span>in</span> files:</div>
<div>        idx <span></span><span>=</span> <span>0</span></div>
<div>        tail <span></span><span>=</span> <span>""</span></div>
<div>        tmp <span></span><span>=</span> <span>""</span></div>
<div>        flag <span></span><span>=</span> <span>0</span></div>
<div>        <span>while</span> idx<span></span><span>&lt;</span><span>len</span>(<span>file</span>):</div>
<div>            <span>if</span> flag <span></span><span>=</span><span></span><span>=</span> <span>1</span> <span>and</span> <span>not</span> <span>file</span>[idx].isdigit():<span>#숫자 끝나면</span></div>
<div>                break</div>
<div>            <span>elif</span> flag <span></span><span>=</span><span></span><span>=</span> <span>0</span> <span>and</span> <span>file</span>[idx].isdigit():</div>
<div>                head <span></span><span>=</span> tmp</div>
<div>                tmp <span></span><span>=</span> <span>""</span></div>
<div>                flag <span></span><span>=</span> <span>1</span></div>
<div>            <span>else</span>:</div>
<div>                tmp <span></span><span>+</span><span></span><span>=</span> <span>file</span>[idx]</div>
<div>                idx <span></span><span>+</span><span></span><span>=</span> <span>1</span></div>
<div>        <span>if</span> tail <span></span><span>=</span><span></span><span>=</span> <span>""</span>:</div>
<div>            number <span></span><span>=</span> tmp</div>
<div>        file_list.append((head,<span>int</span>(number),<span>file</span>))</div>
<div>    file_list <span></span><span>=</span> sorted(file_list,key<span></span><span>=</span>lambda k: (k[<span>0</span>].lower(), k[<span>1</span>]))</div>
<div>    <span>for</span> <span>file</span> <span>in</span> file_list:</div>
<div>        answer.append(<span>file</span>[<span>2</span>])</div>
<div> </div>
<div>    <span>return</span> answer</div>
<div> </div>
<div><span>if</span> __name__ <span></span><span>=</span><span></span><span>=</span> <span>"__main__"</span>:</div>
<div>    <span>print</span>(solution([<span>"F-5 Freedom Fighter"</span>, <span>"B-50 Superfortress"</span>,<span>"A-10 Thunderbolt II"</span>, <span>"F-14 Tomcat"</span>]))</div>
</div>
</td>
<td><a href="http://colorscripter.com/info#e"><span>cs</span></a></td>
</tr>
</tbody>
</table>
</div>
<h3> </h3>
<h3>*파이썬 문법 정리</h3>
</div>

<p class="legacy-source"><small>원문: <a href="https://qrlagusdn.tistory.com/99">Tistory (2020-05-08)</a></small></p>
