<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: RDD</h1>
<section>
<header>
<h2>
RDD
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="RDD"><span class="type-signature"></span>new RDD<span class="signature">()</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>A Resilient Distributed Dataset (RDD), the basic abstraction in Spark. Represents an immutable,
partitioned collection of elements that can be operated on in parallel.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L27">lineno 27</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="cache"><span class="type-signature"></span>cache<span class="signature">()</span><span class="type-signature"> &rarr; {<a href="RDD.html">RDD</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Persist this RDD with the default storage level (<code>MEMORY_ONLY</code>).</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L35">lineno 35</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="RDD.html">RDD</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="collect"><span class="type-signature"></span>collect<span class="signature">()</span><span class="type-signature"> &rarr; {Array}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return an array that contains all of the elements in this RDD.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L43">lineno 43</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="count"><span class="type-signature"></span>count<span class="signature">()</span><span class="type-signature"> &rarr; {integer}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return the number of elements in the RDD.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L61">lineno 61</a>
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
<h4 class="name" id="filter"><span class="type-signature"></span>filter<span class="signature">(func)</span><span class="type-signature"> &rarr; {<a href="RDD.html">RDD</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a new RDD containing only the elements that satisfy a predicate.</p>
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
<td class="name"><code>func</code></td>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L70">lineno 70</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="RDD.html">RDD</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="flatMap"><span class="type-signature"></span>flatMap<span class="signature">(func)</span><span class="type-signature"> &rarr; {<a href="RDD.html">RDD</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a new RDD by first applying a function to all elements of this RDD, and then flattening the results.</p>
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
<td class="name"><code>func</code></td>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L83">lineno 83</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="RDD.html">RDD</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="map"><span class="type-signature"></span>map<span class="signature">(func)</span><span class="type-signature"> &rarr; {<a href="RDD.html">RDD</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a new RDD by applying a function to all elements of this RDD.</p>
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
<td class="name"><code>func</code></td>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L99">lineno 99</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="RDD.html">RDD</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="mapToPair"><span class="type-signature"></span>mapToPair<span class="signature">(func)</span><span class="type-signature"> &rarr; {<a href="RDD.html">RDD</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a new RDD by applying a function to all elements of this RDD.</p>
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
<td class="name"><code>func</code></td>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L112">lineno 112</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="RDD.html">RDD</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="reduceByKey"><span class="type-signature"></span>reduceByKey<span class="signature">(func)</span><span class="type-signature"> &rarr; {<a href="RDD.html">RDD</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Reduces the elements of this RDD using the specified function.</p>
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
<td class="name"><code>func</code></td>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L128">lineno 128</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="RDD.html">RDD</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="sortByKey"><span class="type-signature"></span>sortByKey<span class="signature">(sascending)</span><span class="type-signature"> &rarr; {<a href="RDD.html">RDD</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return this RDD sorted by the given key function.</p>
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
<td class="name"><code>sascending</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L141">lineno 141</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="RDD.html">RDD</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="take"><span class="type-signature"></span>take<span class="signature">(num)</span><span class="type-signature"> &rarr; {Array}</span></h4>
</dt>
<dd>
<div class="description">
<p>Take the first num elements of the RDD.</p>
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
<td class="name"><code>num</code></td>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js">RDD.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/RDD.js#L152">lineno 152</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>