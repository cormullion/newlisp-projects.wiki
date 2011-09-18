### Mycroft - profiling newLISP scripts

Mycroft was my entry in the Christmas 2008 newLISP programming competition. I was the only entrant. I think I won an imaginary T shirt.

It's a newLISP profiler - you can use Mycroft to profile the performance of a single newLISP script. It changes the definition of the *define* command to add profiling information. Obviously this change the actual speed of the script, but it will give you some idea of which functions are called a lot, and the proportion of the total execution time that different functions use.

Use at the command line:

    newlisp mycroft.lsp file-to-profile

or

    mycroft.lsp file-to-profile

if mycroft.lsp is executable. Your script should (exit) when it's finished, so that Mycroft can report.

Here's a typical report:


<style type="text/css" media="screen">
* { margin: 0;
	padding: 0;
	list-style-type: none; }
body {
	font-family: Helvetica, Arial, sans-serif;
	font-size: 11pt;
	color: #222; }
a {
	color: #555;
	text-decoration: none;
	font-weight: bold; }
/* hovering */
a:hover { color: #000; }
a span { display: none; }
a:hover span {
	display: block;
	float: right;
	z-index: 100;
	border: 0px dotted #c0c0c0;
	font-size: 1em;
	color: #282; }
h2, h3, h4 { clear: both; }
h2, h3 {
	border-bottom: 1px solid #555;
	margin-bottom: .9em; }
h3 { padding-top: 1em; }
h4 {
	font-weight: normal;
	font-size: 0.9em;
	color: #900000;
	margin-left: 1em; }
.main {
	float: left;
	clear: left;
	padding: 1em 2em; }
.section {
	float: left;
	clear: left; }
.main .key {
	clear: left;
	float: left;
	display: block;
	width: 220px;
	text-align: left;
	color: #111;
	font-weight: bold;
	font-size: 0.875em; }
.main .value {
	float: left;
	display: block;
	text-align: left;
	color: #222;
	font-weight: normal;
	font-size: 0.875em; }
.chartlist {
	float: left;
	border-top: 1px solid #ccc;
	width: 800px; }
.chartlist li {
	position: relative;
	display: block;
	border-bottom: 1px solid #fff;
	_zoom: 1; }
.chartlist li a {
	display: block;
	padding: 0.4em 4.5em 0.4em 0.5em;
	position: relative;
	z-index: 2; }
/* text at right of bar */
.chartlist .count {
	display: block;
	position: absolute;
	top: 0;
	right: 0;
	margin: 0 0.3em;
	text-align: right;
	color: #333;
	font-weight: bold;
	font-size: 0.875em;
	line-height: 2em;
	z-index: 2; }
/* the bar */
.chartlist .index {
	display: block;
	position: absolute;
	top: 0;
	left: 0;
	height: 100%;
	background: #9f9;
	text-indent: -9999px;
	overflow: hidden;
	line-height: 2em; }
.chartlist li:hover { background: #dddddd; }
p {
	font-size: 0.7 em;
	margin: 1em 0 1em 0;
	color: #444; }
blockquote { margin-left: 2em; }
p span { display: normal; }
pre, code {
	font-family: Monaco, 'Andale Mono', 'Lucida Console', monospace;
	font-size: 10pt;
	/* http://users.tkk.fi/~tkarvine/pre-wrap-css3-mozilla-opera-ie.html */
	/* css-3 */
	/* Mozilla, since 1999 */
	/* Opera 4-6 */
	white-space: -o-pre-wrap;
	/* Opera 7 */
	word-wrap: break-word;
	/* Internet Explorer 5.5+ */ }
.symbol { color: #3300ff; }
.built-in {color: #660044; font-weight: bold; }
.obsolete {color: #ffff00; background: #000;  opacity: 0.5}
.variable { color: #880077; }
.open-paren { color: #777777; }
.close-paren { color: #777777; }
.braced-string {color: #226666; background: #eeffff; opacity: 0.5}
.quoted-string {color: #226666; background: #eeffff;  opacity: 0.5}
.bracketed-string {color: #226666; background: #eeffff;  opacity: 0.5}
.quote { color: #224400; }
.comment {color: #666666; font-family: serif; }
.integer { color: #113366; }
.float { color: #335533; }
.hex { color: #336633; }
.octal { color: #336699; }
span.open-paren1 {
	background-color: #FFF;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren1:hover {
	color: inherit;
	background-color: #6FC;}
span.open-paren2 {
	background-color: inherit;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren2:hover {
	color: inherit;
	background-color: #6C6; }
span.open-paren3 {
	background-color: inherit;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren3:hover {
	color: inherit;
	background-color: #0F0; }
span.open-paren4 {
	background-color: inherit;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren4:hover {
	color: inherit;
	background-color: #3F3; }
span.open-paren5 {
	background-color: inherit;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren5:hover {
	color: inherit;
	background-color: #6F6; }
span.open-paren6 {
	background-color: inherit;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren6:hover {
	color: inherit;
	background-color: #9F9; }
span.open-paren7 {
	background-color: inherit;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren7:hover {
	color: inherit;
	background-color: #9C6; }
span.open-paren8 {
	background-color: inherit;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren8:hover {
	color: inherit;
	background-color: #CF3; }
span.open-paren9 {
	background-color: inherit;
	-webkit-transition: background-color 0.1s linear; }
span.open-paren9:hover {
	color: inherit;
	background-color: #FF6; }
</style>
<div class="main">
<h2><a name="Mycroft: report: run-markdown-test.lsp">Mycroft: report: run-markdown-test.lsp</a></h2>
<p><span class="key">file:</span><span class="value">/Users/me/projects/programming/newlisp-projects/run-markdown-test.lsp</span></p>
<p><span class="key">date:</span><span class="value">Fri Sep 16 11:28:49 2011</span></p>
<p><span class="key">time:</span><span class="value">0.095 seconds</span></p>
<p><span class="key">function calls:</span><span class="value">2769</span></p>
<p><span class="key">operating system:</span><span class="value">OSX</span></p>
<p><span class="key">newLISP version</span><span class="value">10302</span></p>
<p><span class="key">mycroft version</span><span class="value">0.0.1</span></p>
<h3><a name="Contents">Contents</a></h3>
<p><a href="#Timings">Timings</a> <a href="#Calls">Calls</a> <a href="#Symbols">Symbols</a> 
 <a href="#Source">Source</a> <a href="#Trivia">Trivia</a></p>
<div class="section">
<h3><a name="Timings">Timings</a></h3>
<h4><a name=" % of total time in each function"> % of total time in each function</a></h4>
  <ul class="chartlist">
    <li> 
      <a href="#Source">markdown:hash<span>142 calls; (5.1%); average: 271 &#956;s;  total: 38435 &#956;s </span></a>
      <span class="count">40.3%</span>
      <span class="index" style="width: 40.3%">40.3"</span>
    </li>
    <li> 
      <a href="#Source">markdown:unescape-special-chars<span>2 calls; (0.1%); average: 8023 &#956;s;  total: 16046 &#956;s </span></a>
      <span class="count">16.8%</span>
      <span class="index" style="width: 16.8%">16.8"</span>
    </li>
    <li> 
      <a href="#Source">markdown:encode-backslash-escapes<span>305 calls; (11%); average: 25 &#956;s;  total: 7517 &#956;s </span></a>
      <span class="count">7.9%</span>
      <span class="index" style="width: 7.9%">7.9"</span>
    </li>
    <li> 
      <a href="#Source">markdown:line-breaks<span>159 calls; (5.7%); average: 46 &#956;s;  total: 7256 &#956;s </span></a>
      <span class="count">7.6%</span>
      <span class="index" style="width: 7.6%">7.6"</span>
    </li>
    <li> 
      <a href="#Source">markdown:tokenize-html<span>318 calls; (11.5%); average: 16 &#956;s;  total: 4950 &#956;s </span></a>
      <span class="count">5.2%</span>
      <span class="index" style="width: 5.2%">5.2"</span>
    </li>
    <li> 
      <a href="#Source">markdown:detab<span>83 calls; (3%); average: 43 &#956;s;  total: 3560 &#956;s </span></a>
      <span class="count">3.7%</span>
      <span class="index" style="width: 3.7%">3.7"</span>
    </li>
    <li> 
      <a href="#Source">markdown:emphasis<span>159 calls; (5.7%); average: 20 &#956;s;  total: 3170 &#956;s </span></a>
      <span class="count">3.3%</span>
      <span class="index" style="width: 3.3%">3.3"</span>
    </li>
    <li> 
      <a href="#Source">markdown:encode-code<span>135 calls; (4.9%); average: 15 &#956;s;  total: 2005 &#956;s </span></a>
      <span class="count">2.1%</span>
      <span class="index" style="width: 2.1%">2.1"</span>
    </li>
    <li> 
      <a href="#Source">markdown:anchors<span>159 calls; (5.7%); average: 12 &#956;s;  total: 1910 &#956;s </span></a>
      <span class="count">2%</span>
      <span class="index" style="width: 2%">2"</span>
    </li>
    <li> 
      <a href="#Source">markdown:images<span>159 calls; (5.7%); average: 10 &#956;s;  total: 1577 &#956;s </span></a>
      <span class="count">1.7%</span>
      <span class="index" style="width: 1.7%">1.7"</span>
    </li>
    <li> 
      <a href="#Source">markdown:protect<span>4 calls; (0.1%); average: 374 &#956;s;  total: 1496 &#956;s </span></a>
      <span class="count">1.6%</span>
      <span class="index" style="width: 1.6%">1.6"</span>
    </li>
    <li> 
      <a href="#Source">markdown:amps-and-angles<span>168 calls; (6.1%); average: 7 &#956;s;  total: 1194 &#956;s </span></a>
      <span class="count">1.3%</span>
      <span class="index" style="width: 1.3%">1.3"</span>
    </li>
    <li> 
      <a href="#Source">Mycroft:exit<span>2 calls; (0.1%); average: 516 &#956;s;  total: 1031 &#956;s </span></a>
      <span class="count">1.1%</span>
      <span class="index" style="width: 1.1%">1.1"</span>
    </li>
    <li> 
      <a href="#Source">markdown:outdent<span>108 calls; (3.9%); average: 7 &#956;s;  total: 790 &#956;s </span></a>
      <span class="count">0.8%</span>
      <span class="index" style="width: 0.8%">0.8"</span>
    </li>
    <li> 
      <a href="#Source">markdown:code-spans<span>159 calls; (5.7%); average: 4 &#956;s;  total: 609 &#956;s </span></a>
      <span class="count">0.6%</span>
      <span class="index" style="width: 0.6%">0.6"</span>
    </li>
    <li> 
      <a href="#Source">markdown:auto-links<span>159 calls; (5.7%); average: 3 &#956;s;  total: 552 &#956;s </span></a>
      <span class="count">0.6%</span>
      <span class="index" style="width: 0.6%">0.6"</span>
    </li>
    <li> 
      <a href="#Source">markdown:horizontal-rules<span>2 calls; (0.1%); average: 254 &#956;s;  total: 508 &#956;s </span></a>
      <span class="count">0.5%</span>
      <span class="index" style="width: 0.5%">0.5"</span>
    </li>
    <li> 
      <a href="#Source">markdown:escape-special-chars<span>318 calls; (11.5%); average: 1 &#956;s;  total: 423 &#956;s </span></a>
      <span class="count">0.4%</span>
      <span class="index" style="width: 0.4%">0.4"</span>
    </li>
   <li> 
      <a href="#Source">markdown:form-paragraphs<span>2 calls; (0.1%); average: 199 &#956;s;  total: 398 &#956;s </span></a>
      <span class="count">0.4%</span>
      <span class="index" style="width: 0.4%">0.4"</span>
    </li>
    <li> 
      <a href="#Source">markdown:lists<span>29 calls; (1%); average: 13 &#956;s;  total: 386 &#956;s </span></a>
      <span class="count">0.4%</span>
      <span class="index" style="width: 0.4%">0.4"</span>
    </li>
    <li> 
      <a href="#Source">markdown:code-blocks<span>2 calls; (0.1%); average: 186 &#956;s;  total: 371 &#956;s </span></a>
      <span class="count">0.4%</span>
      <span class="index" style="width: 0.4%">0.4"</span>
    </li>
    <li> 
      <a href="#Source">markdown:span-transforms<span>159 calls; (5.7%); average: 2 &#956;s;  total: 260 &#956;s </span></a>
      <span class="count">0.3%</span>
      <span class="index" style="width: 0.3%">0.3"</span>
    </li>
    <li> 
      <a href="#Source">markdown:make-anchor<span>11 calls; (0.4%); average: 18 &#956;s;  total: 196 &#956;s </span></a>
      <span class="count">0.2%</span>
      <span class="index" style="width: 0.2%">0.2"</span>
    </li>
    <li> 
      <a href="#Source">markdown:block-quotes<span>2 calls; (0.1%); average: 76 &#956;s;  total: 152 &#956;s </span></a>
      <span class="count">0.2%</span>
      <span class="index" style="width: 0.2%">0.2"</span>
    </li>
    <li> 
      <a href="#Source">markdown:ustring<span>2 calls; (0.1%); average: 70 &#956;s;  total: 140 &#956;s </span></a>
      <span class="count">0.1%</span>
      <span class="index" style="width: 0.1%">0.1"</span>
    </li>
    <li> 
      <a href="#Source">markdown:process-list-items<span>7 calls; (0.3%); average: 19 &#956;s;  total: 134 &#956;s </span></a>
      <span class="count">0.1%</span>
      <span class="index" style="width: 0.1%">0.1"</span>
    </li>
    <li> 
      <a href="#Source">markdown:strip-link-definitions<span>2 calls; (0.1%); average: 30 &#956;s;  total: 61 &#956;s </span></a>
      <span class="count">0.1%</span>
      <span class="index" style="width: 0.1%">0.1"</span>
    </li>
    <li> 
      <a href="#Source">markdown:headers<span>2 calls; (0.1%); average: 28 &#956;s;  total: 57 &#956;s </span></a>
      <span class="count">0.1%</span>
      <span class="index" style="width: 0.1%">0.1"</span>
    </li>
    <li> 
      <a href="#Source">markdown:cleanup<span>2 calls; (0.1%); average: 28 &#956;s;  total: 57 &#956;s </span></a>
      <span class="count">0.1%</span>
      <span class="index" style="width: 0.1%">0.1"</span>
    </li>
    <li> 
      <a href="#Source">markdown:initialize<span>2 calls; (0.1%); average: 8 &#956;s;  total: 15 &#956;s </span></a>
      <span class="count">0%</span>
      <span class="index" style="width: 0%">0"</span>
    </li>
    <li> 
      <a href="#Source">markdown:build-escape-table<span>2 calls; (0.1%); average: 7 &#956;s;  total: 14 &#956;s </span></a>
      <span class="count">0%</span>
      <span class="index" style="width: 0%">0"</span>
    </li>
    <li> 
      <a href="#Source">markdown:markdown<span>2 calls; (0.1%); average: 4 &#956;s;  total: 9 &#956;s </span></a>
      <span class="count">0%</span>
      <span class="index" style="width: 0%">0"</span>
    </li>

    <li> 
      <a href="#Source">markdown:block-transforms<span>2 calls; (0.1%); average: 3 &#956;s;  total: 6 &#956;s </span></a>
      <span class="count">0%</span>
      <span class="index" style="width: 0%">0"</span>
    </li>

   </ul>
   </div>
   
<div class="section">
  
<h3><a name="Calls">Calls</a></h3>
<h4><a name="the number of times each function was called">the number of times each function was called</a></h4>
  <ul class="chartlist">

    <li> 
      <a href="#Source">markdown:escape-special-chars<span> (11.5%)</span></a>
      <span class="count">318 x</span>
      <span class="index" style="width: 100%">100"</span>
    </li>

    <li> 
      <a href="#Source">markdown:tokenize-html<span> (11.5%)</span></a>
      <span class="count">318 x</span>
      <span class="index" style="width: 100%">100"</span>
    </li>

    <li> 
      <a href="#Source">markdown:encode-backslash-escapes<span> (11%)</span></a>
      <span class="count">305 x</span>
      <span class="index" style="width: 95.91194969%">95.91194969"</span>
    </li>

    <li> 
      <a href="#Source">markdown:amps-and-angles<span> (6.1%)</span></a>
      <span class="count">168 x</span>
      <span class="index" style="width: 52.83018868%">52.83018868"</span>
    </li>

    <li> 
      <a href="#Source">markdown:span-transforms<span> (5.7%)</span></a>
      <span class="count">159 x</span>
      <span class="index" style="width: 50%">50"</span>
    </li>

    <li> 
      <a href="#Source">markdown:auto-links<span> (5.7%)</span></a>
      <span class="count">159 x</span>
      <span class="index" style="width: 50%">50"</span>
    </li>

    <li> 
      <a href="#Source">markdown:code-spans<span> (5.7%)</span></a>
      <span class="count">159 x</span>
      <span class="index" style="width: 50%">50"</span>
    </li>

    <li> 
      <a href="#Source">markdown:images<span> (5.7%)</span></a>
      <span class="count">159 x</span>
      <span class="index" style="width: 50%">50"</span>
    </li>

    <li> 
      <a href="#Source">markdown:anchors<span> (5.7%)</span></a>
      <span class="count">159 x</span>
      <span class="index" style="width: 50%">50"</span>
    </li>

    <li> 
      <a href="#Source">markdown:emphasis<span> (5.7%)</span></a>
      <span class="count">159 x</span>
      <span class="index" style="width: 50%">50"</span>
    </li>

    <li> 
      <a href="#Source">markdown:line-breaks<span> (5.7%)</span></a>
      <span class="count">159 x</span>
      <span class="index" style="width: 50%">50"</span>
    </li>

    <li> 
      <a href="#Source">markdown:hash<span> (5.1%)</span></a>
      <span class="count">142 x</span>
      <span class="index" style="width: 44.65408805%">44.65408805"</span>
    </li>

    <li> 
      <a href="#Source">markdown:encode-code<span> (4.9%)</span></a>
      <span class="count">135 x</span>
      <span class="index" style="width: 42.45283019%">42.45283019"</span>
    </li>

    <li> 
      <a href="#Source">markdown:outdent<span> (3.9%)</span></a>
      <span class="count">108 x</span>
      <span class="index" style="width: 33.96226415%">33.96226415"</span>
    </li>

    <li> 
      <a href="#Source">markdown:detab<span> (3%)</span></a>
      <span class="count">83 x</span>
      <span class="index" style="width: 26.10062893%">26.10062893"</span>
    </li>

    <li> 
      <a href="#Source">markdown:lists<span> (1%)</span></a>
      <span class="count">29 x</span>
      <span class="index" style="width: 9.119496855%">9.119496855"</span>
    </li>

    <li> 
      <a href="#Source">markdown:make-anchor<span> (0.4%)</span></a>
      <span class="count">11 x</span>
      <span class="index" style="width: 3.459119497%">3.459119497"</span>
    </li>

    <li> 
      <a href="#Source">markdown:process-list-items<span> (0.3%)</span></a>
      <span class="count">7 x</span>
      <span class="index" style="width: 2.201257862%">2.201257862"</span>
    </li>

    <li> 
      <a href="#Source">markdown:protect<span> (0.1%)</span></a>
      <span class="count">4 x</span>
      <span class="index" style="width: 1.257861635%">1.257861635"</span>
    </li>

    <li> 
      <a href="#Source">markdown:block-transforms<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:markdown<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:build-escape-table<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:initialize<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:cleanup<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:headers<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:strip-link-definitions<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:ustring<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:block-quotes<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:code-blocks<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:form-paragraphs<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:horizontal-rules<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">Mycroft:exit<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

    <li> 
      <a href="#Source">markdown:unescape-special-chars<span> (0.1%)</span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 0.6289308176%">0.6289308176"</span>
    </li>

   </ul>
   </div>
<div class="section">
<h3><a name="Symbols">Symbols</a></h3>
<h4><a name="the number of occurrences of a symbol in run-markdown-test.lsp">the number of occurrences of a symbol in run-markdown-test.lsp</a></h4>
  <ul class="chartlist">
    <li> 
      <a href="#Source">string<span></span></a>
      <span class="count">3 x</span>
      <span class="index" style="width: 3%">3"</span>
    </li>

    <li> 
      <a href="#Source">env<span></span></a>
      <span class="count">3 x</span>
      <span class="index" style="width: 3%">3"</span>
    </li>

    <li> 
      <a href="#Source">read-file<span></span></a>
      <span class="count">2 x</span>
      <span class="index" style="width: 2%">2"</span>
    </li>

    <li> 
      <a href="#Source">println<span></span></a>
      <span class="count">1 x</span>
      <span class="index" style="width: 1%">1"</span>
    </li>

    <li> 
      <a href="#Source">print<span></span></a>
      <span class="count">1 x</span>
      <span class="index" style="width: 1%">1"</span>
    </li>

    <li> 
      <a href="#Source">markdown<span></span></a>
      <span class="count">1 x</span>
      <span class="index" style="width: 1%">1"</span>
    </li>

    <li> 
      <a href="#Source">load<span></span></a>
      <span class="count">1 x</span>
      <span class="index" style="width: 1%">1"</span>
    </li>

    <li> 
      <a href="#Source">exit<span></span></a>
      <span class="count">1 x</span>
      <span class="index" style="width: 1%">1"</span>
    </li>
   </ul>
   </div>  
<h3><a name="Source">Source</a></h3>
<pre><code><span class="comment">#!/usr/bin/env newlisp</span>

<span class="open-paren1">(<span class="built-in">load</span> <span class="open-paren2">(<span class="built-in">string</span> <span class="open-paren3">(<span class="built-in">env</span> <span class="quoted-string">"HOME"</span>)</span> <span class="braced-string">{/projects/programming/newlisp-projects/markdown.lsp}</span>)</span>)</span>
<span class="open-paren1">(<span class="built-in">println</span> <span class="open-paren2">(<span class="built-in">read-file</span> <span class="open-paren3">(<span class="built-in">string</span> <span class="open-paren4">(<span class="built-in">env</span> <span class="quoted-string">"HOME"</span>)</span> <span class="braced-string">{/projects/programming/newlisp-projects/markdown.lsp}</span>)</span>)</span>)</span>
<span class="open-paren1">(<span class="built-in">print</span> <span class="open-paren2">(<span class="built-in">markdown</span> <span class="open-paren3">(<span class="built-in">read-file</span> <span class="open-paren4">(<span class="built-in">string</span> <span class="open-paren5">(<span class="built-in">env</span> <span class="quoted-string">"HOME"</span>)</span> <span class="braced-string">{/projects/programming/MarkdownTest_1.0.3/Tests/Markdown Documentation - Syntax.text}</span>)</span>)</span>)</span>)</span>
<span class="open-paren1">(<span class="built-in">exit</span>)</span></code></pre>
<h3><a name="Trivia">Trivia</a></h3>
<p><span class="key">user-defined symbols</span><span class="value">1</span></p>
<p><span class="key">built-in primitives</span><span class="value">7</span></p>
<p><span class="key">number of open parentheses</span><span class="value">13</span></p>
<p><span class="key">number of close parentheses</span><span class="value">13</span></p>
<p><span class="key">characters</span><span class="value">353</span></p>
<p><span class="key">whitespace characters</span><span class="value">15 spaces, 7 returns, and 0 tabs</span></p>
<p><span class="key">comments</span><span class="value">22 characters in 1 comment</span></p>
</div>

Last edited: 2011-09-18 14:42:31