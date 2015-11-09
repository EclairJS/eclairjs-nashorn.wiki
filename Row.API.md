<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: Row</h1>
<section>
<header>
<h2>
Row
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="Row"><span class="type-signature"></span>new Row<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Represents one row of output from a relational operator. Allows both generic access by ordinal, which will incur boxing overhead for primitives, as well as native primitive access.
It is invalid to use the native primitive interface to retrieve a value that is null, instead a user must check isNullAt before attempting to retrieve a value that might be null.
To create a new Row, use RowFactory.create()</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L25">lineno 25</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="anyNull"><span class="type-signature"></span>anyNull<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns true if there are any NULL values in this row.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L45">lineno 45</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="apply"><span class="type-signature"></span>apply<span class="signature">(index)</span><span class="type-signature"> &rarr; {object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L57">lineno 57</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="copy"><span class="type-signature"></span>copy<span class="signature">()</span><span class="type-signature"> &rarr; {<a href="Row.html">Row</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Make a copy of the current Row object</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L68">lineno 68</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="Row.html">Row</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="equals"><span class="type-signature"></span>equals<span class="signature">(o)</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>compares object o to this Row object</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>o</code></td>
<td class="type">
<span class="param-type">object</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L80">lineno 80</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="fieldIndex"><span class="type-signature"></span>fieldIndex<span class="signature">(name)</span><span class="type-signature"> &rarr; {integer}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the index of a given field name.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>name</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L91">lineno 91</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">integer</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="get"><span class="type-signature"></span>get<span class="signature">(index)</span><span class="type-signature"> &rarr; {object}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L103">lineno 103</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">object</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getBoolean"><span class="type-signature"></span>getBoolean<span class="signature">(index)</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index as a primitive boolean.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L115">lineno 115</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getByte"><span class="type-signature"></span>getByte<span class="signature">(index)</span><span class="type-signature"> &rarr; {byte}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position idex as a primitive byte.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L127">lineno 127</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">byte</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDate"><span class="type-signature"></span>getDate<span class="signature">(index)</span><span class="type-signature"> &rarr; {Date}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of type as Date.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L139">lineno 139</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Date</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDecimal"><span class="type-signature"></span>getDecimal<span class="signature">(index)</span><span class="type-signature"> &rarr; {decimal}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of type as decimal.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L153">lineno 153</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">decimal</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDouble"><span class="type-signature"></span>getDouble<span class="signature">(index)</span><span class="type-signature"> &rarr; {double}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of type as double.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L165">lineno 165</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">double</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getFloat"><span class="type-signature"></span>getFloat<span class="signature">(index)</span><span class="type-signature"> &rarr; {float}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of type as float.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L177">lineno 177</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">float</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getInt"><span class="type-signature"></span>getInt<span class="signature">(index)</span><span class="type-signature"> &rarr; {integer}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of type as integer.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L189">lineno 189</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">integer</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getLong"><span class="type-signature"></span>getLong<span class="signature">(index)</span><span class="type-signature"> &rarr; {long}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of type as long.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L201">lineno 201</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">long</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getShort"><span class="type-signature"></span>getShort<span class="signature">(index)</span><span class="type-signature"> &rarr; {short}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of type as short.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L213">lineno 213</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">short</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getString"><span class="type-signature"></span>getString<span class="signature">(index)</span><span class="type-signature"> &rarr; {String}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of type as String.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L225">lineno 225</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">String</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getStruct"><span class="type-signature"></span>getStruct<span class="signature">(index)</span><span class="type-signature"> &rarr; {String}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of  struct type as an Row object.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L237">lineno 237</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">String</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getTimestamp"><span class="type-signature"></span>getTimestamp<span class="signature">(index)</span><span class="type-signature"> &rarr; {Date}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns the value at position index of date type as Date.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L249">lineno 249</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Date</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="hashCode"><span class="type-signature"></span>hashCode<span class="signature">()</span><span class="type-signature"> &rarr; {int}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns hash code</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L260">lineno 260</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">int</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isNullAt"><span class="type-signature"></span>isNullAt<span class="signature">(index)</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Checks whether the value at position index is null.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>index</code></td>
<td class="type">
<span class="param-type">integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L271">lineno 271</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="length"><span class="type-signature"></span>length<span class="signature">()</span><span class="type-signature"> &rarr; {integer}</span></h4>
</dt>
<dd>
<div class="description">
<p>Number of elements in the Row.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L282">lineno 282</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">integer</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="mkString"><span class="type-signature"></span>mkString<span class="signature">(Optional, Optional, Required)</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<div class="description">
<p>Displays all elements of this traversable or iterator in a string using start, end, and separator strings.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>Optional</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>separator</p></td>
</tr>
<tr>
<td class="name"><code>Optional</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>start</p></td>
</tr>
<tr>
<td class="name"><code>Required</code></td>
<td class="type">
<span class="param-type">string</span>
</td>
<td class="description last"><p>end, if start specified</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L296">lineno 296</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="schema"><span class="type-signature"></span>schema<span class="signature">()</span><span class="type-signature"> &rarr; {<a href="StructType.html">StructType</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Schema for the row.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L319">lineno 319</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="StructType.html">StructType</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="size"><span class="type-signature"></span>size<span class="signature">()</span><span class="type-signature"> &rarr; {integer}</span></h4>
</dt>
<dd>
<div class="description">
<p>Number of elements in the Row.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js">sql/Row.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/Row.js#L332">lineno 332</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">integer</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>