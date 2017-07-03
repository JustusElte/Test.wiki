<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN" "http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>
<meta http-equiv="Content-Type" content="text/xhtml;charset=UTF-8"/>
<meta http-equiv="X-UA-Compatible" content="IE=9"/>
<meta name="generator" content="Doxygen 1.8.13"/>
<meta name="viewport" content="width=device-width, initial-scale=1"/>
<title>Projektarbeit: Diebstahlschutz.h Quellcode</title>
<link href="tabs.css" rel="stylesheet" type="text/css"/>
<script type="text/javascript" src="jquery.js"></script>
<script type="text/javascript" src="dynsections.js"></script>
<link href="doxygen.css" rel="stylesheet" type="text/css" />
</head>
<body>
<div id="top"><!-- do not remove this div, it is closed by doxygen! -->
<div id="titlearea">
<table cellspacing="0" cellpadding="0">
 <tbody>
 <tr style="height: 56px;">
  <td id="projectalign" style="padding-left: 0.5em;">
   <div id="projectname">Projektarbeit
   </div>
   <div id="projectbrief">Die Projektarbeit umfasst einen Lichtassistenten, ein Diebstahlschutz, eine automatische Bremse mit Bremsstärken abhängiger Visualisierung mittels Blinkfrequenzen.</div>
  </td>
 </tr>
 </tbody>
</table>
</div>
<!-- end header part -->
<!-- Erzeugt von Doxygen 1.8.13 -->
<script type="text/javascript" src="menudata.js"></script>
<script type="text/javascript" src="menu.js"></script>
<script type="text/javascript">
$(function() {
  initMenu('',false,false,'search.php','Suchen');
});
</script>
<div id="main-nav"></div>
</div><!-- top -->
<div class="header">
  <div class="headertitle">
<div class="title">Diebstahlschutz.h</div>  </div>
</div><!--header-->
<div class="contents">
<a href="_diebstahlschutz_8h.html">gehe zur Dokumentation dieser Datei</a><div class="fragment"><div class="line"><a name="l00001"></a><span class="lineno">    1</span>&#160;<span class="preprocessor">#ifndef Diebstahlschutz_h</span></div><div class="line"><a name="l00002"></a><span class="lineno">    2</span>&#160;<span class="preprocessor">#define Diebstahlschutz_h</span></div><div class="line"><a name="l00003"></a><span class="lineno">    3</span>&#160;</div><div class="line"><a name="l00004"></a><span class="lineno"><a class="line" href="class_diebstahlschutz.html">    4</a></span>&#160;<span class="keyword">class </span><a class="code" href="class_diebstahlschutz.html">Diebstahlschutz</a></div><div class="line"><a name="l00005"></a><span class="lineno">    5</span>&#160;{</div><div class="line"><a name="l00006"></a><span class="lineno">    6</span>&#160;<span class="keyword">private</span>:</div><div class="line"><a name="l00007"></a><span class="lineno">    7</span>&#160;  <span class="keywordtype">int</span> led_Gr;</div><div class="line"><a name="l00008"></a><span class="lineno">    8</span>&#160;  <span class="keywordtype">int</span> led_Ro;</div><div class="line"><a name="l00009"></a><span class="lineno">    9</span>&#160;  <span class="keywordtype">bool</span> ZuAuf = <span class="keyword">false</span>;</div><div class="line"><a name="l00010"></a><span class="lineno">   10</span>&#160;  <span class="keywordtype">long</span> Benutzer = 1553330;</div><div class="line"><a name="l00011"></a><span class="lineno">   11</span>&#160;<span class="keyword">public</span>:</div><div class="line"><a name="l00012"></a><span class="lineno">   12</span>&#160;  <a class="code" href="class_diebstahlschutz.html#a76ee1c78b700162d2862ae4cd6aa84c1">Diebstahlschutz</a>();</div><div class="line"><a name="l00013"></a><span class="lineno">   13</span>&#160;  <a class="code" href="class_diebstahlschutz.html#a76ee1c78b700162d2862ae4cd6aa84c1">Diebstahlschutz</a>(<span class="keywordtype">int</span> pin_led_Gr, <span class="keywordtype">int</span> pin_led_Ro);</div><div class="line"><a name="l00014"></a><span class="lineno">   14</span>&#160;  <a class="code" href="class_diebstahlschutz.html#a847c906a98c620d2df97e861b45b52f2">~Diebstahlschutz</a>();</div><div class="line"><a name="l00015"></a><span class="lineno">   15</span>&#160;  <span class="keywordtype">void</span> <a class="code" href="class_diebstahlschutz.html#afe1a686b7a87048f599f1bc4a5ea4760">Board</a>();</div><div class="line"><a name="l00016"></a><span class="lineno">   16</span>&#160;  <span class="keywordtype">void</span> <a class="code" href="class_diebstahlschutz.html#a2b152304e7aa9859763be75bf1d29d41">setPinGr</a>(<span class="keywordtype">int</span> pin_led_Gr);</div><div class="line"><a name="l00017"></a><span class="lineno">   17</span>&#160;  <span class="keywordtype">void</span> <a class="code" href="class_diebstahlschutz.html#ad93356f1cfd26f5bb7e40ce0427fd8ef">setPinRo</a>(<span class="keywordtype">int</span> pin_led_Ro);</div><div class="line"><a name="l00018"></a><span class="lineno">   18</span>&#160;  <span class="keywordtype">void</span> <a class="code" href="class_diebstahlschutz.html#a42c2afa4f5a2fb1fe595c06621e987f0">setStatus</a>(<span class="keywordtype">bool</span> system_ZuAuf);</div><div class="line"><a name="l00019"></a><span class="lineno">   19</span>&#160;  <span class="keywordtype">void</span> <a class="code" href="class_diebstahlschutz.html#a83fbcbbf815b837b23ce19819ecf8d14">setRightCode</a>(<span class="keywordtype">long</span> Code_R);</div><div class="line"><a name="l00020"></a><span class="lineno">   20</span>&#160;  <span class="keywordtype">int</span> <a class="code" href="class_diebstahlschutz.html#ab9ce5cdbba83b7f480cd39d6bd828812">getPinGr</a>() <span class="keyword">const</span>;</div><div class="line"><a name="l00021"></a><span class="lineno">   21</span>&#160;  <span class="keywordtype">int</span> <a class="code" href="class_diebstahlschutz.html#a8590eb4e7ef149c73561767083088996">getPinRo</a>() <span class="keyword">const</span>;</div><div class="line"><a name="l00022"></a><span class="lineno">   22</span>&#160;  <span class="keywordtype">bool</span> <a class="code" href="class_diebstahlschutz.html#a8db3ce8cf99f257548b3235ee97fa965">getStatus</a>() <span class="keyword">const</span>;</div><div class="line"><a name="l00023"></a><span class="lineno">   23</span>&#160;  <span class="keywordtype">long</span> <a class="code" href="class_diebstahlschutz.html#a1c9e2f6ef33537208831d0a1e7b0f2a5">getRightCode</a>() <span class="keyword">const</span>;</div><div class="line"><a name="l00024"></a><span class="lineno">   24</span>&#160;  <span class="keywordtype">void</span> <a class="code" href="class_diebstahlschutz.html#a7c689eae58ae282456238e88e6d83acb">schalteLED_Gr</a> ();</div><div class="line"><a name="l00025"></a><span class="lineno">   25</span>&#160;  <span class="keywordtype">void</span> <a class="code" href="class_diebstahlschutz.html#ab90f529ed50a65767f369b80691e7091">schalteLED_Ro</a> ();</div><div class="line"><a name="l00026"></a><span class="lineno">   26</span>&#160;};</div><div class="line"><a name="l00027"></a><span class="lineno">   27</span>&#160;</div><div class="line"><a name="l00028"></a><span class="lineno">   28</span>&#160;</div><div class="line"><a name="l00029"></a><span class="lineno">   29</span>&#160;</div><div class="line"><a name="l00030"></a><span class="lineno">   30</span>&#160;<span class="preprocessor">#endif</span></div><div class="ttc" id="class_diebstahlschutz_html_ad93356f1cfd26f5bb7e40ce0427fd8ef"><div class="ttname"><a href="class_diebstahlschutz.html#ad93356f1cfd26f5bb7e40ce0427fd8ef">Diebstahlschutz::setPinRo</a></div><div class="ttdeci">void setPinRo(int pin_led_Ro)</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:19</div></div>
<div class="ttc" id="class_diebstahlschutz_html_ab90f529ed50a65767f369b80691e7091"><div class="ttname"><a href="class_diebstahlschutz.html#ab90f529ed50a65767f369b80691e7091">Diebstahlschutz::schalteLED_Ro</a></div><div class="ttdeci">void schalteLED_Ro()</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:54</div></div>
<div class="ttc" id="class_diebstahlschutz_html_afe1a686b7a87048f599f1bc4a5ea4760"><div class="ttname"><a href="class_diebstahlschutz.html#afe1a686b7a87048f599f1bc4a5ea4760">Diebstahlschutz::Board</a></div><div class="ttdeci">void Board()</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:10</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a1c9e2f6ef33537208831d0a1e7b0f2a5"><div class="ttname"><a href="class_diebstahlschutz.html#a1c9e2f6ef33537208831d0a1e7b0f2a5">Diebstahlschutz::getRightCode</a></div><div class="ttdeci">long getRightCode() const</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:43</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a83fbcbbf815b837b23ce19819ecf8d14"><div class="ttname"><a href="class_diebstahlschutz.html#a83fbcbbf815b837b23ce19819ecf8d14">Diebstahlschutz::setRightCode</a></div><div class="ttdeci">void setRightCode(long Code_R)</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:27</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a7c689eae58ae282456238e88e6d83acb"><div class="ttname"><a href="class_diebstahlschutz.html#a7c689eae58ae282456238e88e6d83acb">Diebstahlschutz::schalteLED_Gr</a></div><div class="ttdeci">void schalteLED_Gr()</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:47</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a76ee1c78b700162d2862ae4cd6aa84c1"><div class="ttname"><a href="class_diebstahlschutz.html#a76ee1c78b700162d2862ae4cd6aa84c1">Diebstahlschutz::Diebstahlschutz</a></div><div class="ttdeci">Diebstahlschutz()</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:4</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a8db3ce8cf99f257548b3235ee97fa965"><div class="ttname"><a href="class_diebstahlschutz.html#a8db3ce8cf99f257548b3235ee97fa965">Diebstahlschutz::getStatus</a></div><div class="ttdeci">bool getStatus() const</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:39</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a42c2afa4f5a2fb1fe595c06621e987f0"><div class="ttname"><a href="class_diebstahlschutz.html#a42c2afa4f5a2fb1fe595c06621e987f0">Diebstahlschutz::setStatus</a></div><div class="ttdeci">void setStatus(bool system_ZuAuf)</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:23</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a2b152304e7aa9859763be75bf1d29d41"><div class="ttname"><a href="class_diebstahlschutz.html#a2b152304e7aa9859763be75bf1d29d41">Diebstahlschutz::setPinGr</a></div><div class="ttdeci">void setPinGr(int pin_led_Gr)</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:15</div></div>
<div class="ttc" id="class_diebstahlschutz_html"><div class="ttname"><a href="class_diebstahlschutz.html">Diebstahlschutz</a></div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.h:4</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a8590eb4e7ef149c73561767083088996"><div class="ttname"><a href="class_diebstahlschutz.html#a8590eb4e7ef149c73561767083088996">Diebstahlschutz::getPinRo</a></div><div class="ttdeci">int getPinRo() const</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:35</div></div>
<div class="ttc" id="class_diebstahlschutz_html_ab9ce5cdbba83b7f480cd39d6bd828812"><div class="ttname"><a href="class_diebstahlschutz.html#ab9ce5cdbba83b7f480cd39d6bd828812">Diebstahlschutz::getPinGr</a></div><div class="ttdeci">int getPinGr() const</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:31</div></div>
<div class="ttc" id="class_diebstahlschutz_html_a847c906a98c620d2df97e861b45b52f2"><div class="ttname"><a href="class_diebstahlschutz.html#a847c906a98c620d2df97e861b45b52f2">Diebstahlschutz::~Diebstahlschutz</a></div><div class="ttdeci">~Diebstahlschutz()</div><div class="ttdef"><b>Definition:</b> Diebstahlschutz.cpp:8</div></div>
</div><!-- fragment --></div><!-- contents -->
<!-- start footer part -->
<hr class="footer"/><address class="footer"><small>
Erzeugt von &#160;<a href="http://www.doxygen.org/index.html">
<img class="footer" src="doxygen.png" alt="doxygen"/>
</a> 1.8.13
</small></address>
</body>
</html>
