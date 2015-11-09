<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: StructField</h1>
<section>
<header>
<h2>
StructField
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="StructField"><span class="type-signature"></span>new StructField<span class="signature">(name, dataType, nullable, metadata)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>A field inside a StructType.</p>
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
<td class="description last"><p>The name of this field.</p></td>
</tr>
<tr>
<td class="name"><code>dataType</code></td>
<td class="type">
<span class="param-type">DataType</span>
</td>
<td class="description last"><p>The data type of this field.</p></td>
</tr>
<tr>
<td class="name"><code>nullable</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"><p>Indicates if values of this field can be null values.</p></td>
</tr>
<tr>
<td class="name"><code>metadata</code></td>
<td class="type">
<span class="param-type">Metadata</span>
</td>
<td class="description last"><p>The metadata of this field. The metadata should be preserved during transformation if the content of the column is not modified, e.g, in selection.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js">sql/StructField.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js#L9">lineno 9</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="dataType"><span class="type-signature"></span>dataType<span class="signature">()</span><span class="type-signature"> &rarr; {DataType}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js">sql/StructField.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js#L40">lineno 40</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">DataType</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="metadata"><span class="type-signature"></span>metadata<span class="signature">()</span><span class="type-signature"> &rarr; {Metadata}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js">sql/StructField.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js#L47">lineno 47</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Metadata</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="name"><span class="type-signature"></span>name<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js">sql/StructField.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js#L54">lineno 54</a>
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
<h4 class="name" id="nullable"><span class="type-signature"></span>nullable<span class="signature">()</span><span class="type-signature"> &rarr; {boolean}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js">sql/StructField.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructField.js#L61">lineno 61</a>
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
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>