<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Class: StructType</h1>
<section>
<header>
<h2>
StructType
</h2>
</header>
<article>
<div class="container-overview">
<dt>
<h4 class="name" id="StructType"><span class="type-signature"></span>new StructType<span class="signature">(fields)</span><span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>For a StructType object, one or multiple StructFields can be extracted by names. If multiple StructFields are extracted, a StructType object will be returned. If a provided name does not have a matching field, it will be ignored.</p>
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
<td class="name"><code>fields</code></td>
<td class="type">
<span class="param-type">StructField[]</span>
</td>
<td class="description last"><p>The name of this field.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L15">lineno 15</a>
</li>
</ul></dd>
</dl>
</dd>
</div>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="add"><span class="type-signature"></span>add<span class="signature">(name, dataType, nullable, metadata)</span><span class="type-signature"> &rarr; {<a href="StructType.html">StructType</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Creates a new StructType by adding a new nullable field with no metadata.</p>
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
|
<span class="param-type"><a href="StructField.html">StructField</a></span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>dataType</code></td>
<td class="type">
<span class="param-type">DataType</span>
|
<span class="param-type">string</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>nullable</code></td>
<td class="type">
<span class="param-type">boolean</span>
</td>
<td class="description last"><p>optional defaults true, nullable field</p></td>
</tr>
<tr>
<td class="name"><code>metadata</code></td>
<td class="type">
<span class="param-type">Metadata</span>
</td>
<td class="description last"><p>Optional defaults to null, specifying metadata</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L55">lineno 55</a>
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
<h4 class="name" id="apply"><span class="type-signature"></span>apply<span class="signature">(field)</span><span class="type-signature"> &rarr; {<a href="StructField.html">StructField</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Extracts a StructField of the given name or index.</p>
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
<td class="name"><code>field</code></td>
<td class="type">
<span class="param-type">integer</span>
|
<span class="param-type">string</span>
</td>
<td class="description last"><p>index or name</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L85">lineno 85</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="StructField.html">StructField</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="defaultSize"><span class="type-signature"></span>defaultSize<span class="signature">()</span><span class="type-signature"> &rarr; {integer}</span></h4>
</dt>
<dd>
<div class="description">
<p>The default size of a value of the StructType is the total default sizes of all field types.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L102">lineno 102</a>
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
<h4 class="name" id="fieldIndex"><span class="type-signature"></span>fieldIndex<span class="signature">(name)</span><span class="type-signature"> &rarr; {integer}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns index of a given field</p>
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
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L116">lineno 116</a>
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
<h4 class="name" id="fieldNames"><span class="type-signature"></span>fieldNames<span class="signature">()</span><span class="type-signature"> &rarr; {string[]}</span></h4>
</dt>
<dd>
<div class="description">
<p>Returns all field names in an array.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L129">lineno 129</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">string[]</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="fields"><span class="type-signature"></span>fields<span class="signature">()</span><span class="type-signature"> &rarr; {StructField[]}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L142">lineno 142</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">StructField[]</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="length"><span class="type-signature"></span>length<span class="signature">()</span><span class="type-signature"> &rarr; {integer}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L158">lineno 158</a>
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
<h4 class="name" id="printTreeString"><span class="type-signature"></span>printTreeString<span class="signature">()</span><span class="type-signature"> &rarr; {void}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L169">lineno 169</a>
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
<h4 class="name" id="simpleString"><span class="type-signature"></span>simpleString<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L180">lineno 180</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Readable string representation for the type.</p>
</div>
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
<h4 class="name" id="treeString"><span class="type-signature"></span>treeString<span class="signature">()</span><span class="type-signature"> &rarr; {string}</span></h4>
</dt>
<dd>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js">sql/StructType.js</a>
<span>, </span>
<a href="https://github.com/EclairJS/eclairjs-nashorn/blob/master/sql/StructType.js#L191">lineno 191</a>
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
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>