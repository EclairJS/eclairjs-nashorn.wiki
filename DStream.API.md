<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: DStream</h1>
<section>
<header>
<h2>
DStream
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="DStream"><span class="type-signature"></span>new DStream<span class="signature">(jDStream)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Represents a Discretized Stream (DStream), the basic abstraction in Spark Streaming, is a continuous sequence of RDDs (of the same type) representing a continuous stream of data.</p>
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
<td class="name"><code>jDStream</code></td>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js">DStream.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js#L27">lineno 27</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="flatMap"><span class="type-signature"></span>flatMap<span class="signature">(func)</span><span class="type-signature"> &rarr; {<a href="DStream.html">DStream</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a new DStream by first applying a function to all elements of this DStream, and then flattening the results.</p>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js">DStream.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js#L40">lineno 40</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="DStream.html">DStream</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="foreachRDD"><span class="type-signature"></span>foreachRDD<span class="signature">(func)</span><span class="type-signature"> &rarr; {void}</span></h4>
</dt>
<dd>
<div class="description">
<p>Apply a function to each RDD in this DStream. This is an output operator, so 'this' DStream will be registered as an output stream and therefore materialized.</p>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js">DStream.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js#L71">lineno 71</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">void</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="map"><span class="type-signature"></span>map<span class="signature">(func)</span><span class="type-signature"> &rarr; {<a href="DStream.html">DStream</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a new RDD by applying a function to all elements of this DStream.</p>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js">DStream.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js#L51">lineno 51</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="DStream.html">DStream</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="print"><span class="type-signature"></span>print<span class="signature">()</span><span class="type-signature"> &rarr; {void}</span></h4>
</dt>
<dd>
<div class="description">
<p>Print the first ten elements of each RDD generated in this DStream. This is an output operator, so this DStream will be registered as an output stream and there materialized.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js">DStream.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js#L81">lineno 81</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">void</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="window"><span class="type-signature"></span>window<span class="signature">(duration)</span><span class="type-signature"> &rarr; {<a href="DStream.html">DStream</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a new DStream in which each RDD contains all the elements in seen in a sliding window of time over this DStream. The new DStream generates RDDs with the same interval as this DStream.</p>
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
<td class="name"><code>duration</code></td>
<td class="type">
</td>
<td class="description last"><p>width of the window; must be a multiple of this DStream's interval.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js">DStream.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/DStream.js#L62">lineno 62</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="DStream.html">DStream</a></span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>