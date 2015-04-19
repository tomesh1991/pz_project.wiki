




<header>
    <div class="content-wrapper">
        <div class="float-left">
            <h1>ASP.NET Web API - przykładowe URI</h1>
        </div>
    </div>
</header>
<div id="body">
    <section class="featured">
        <div class="content-wrapper">
            <h2>Introduction</h2>
            <p>
                Provide a general description of your APIs here.
            </p>
        </div>
    </section>
    <section class="content-wrapper main-content clear-fix">
<h2 id="Users">Users</h2>
<table class="help-page-table">
    <thead>
        <tr><th>API</th><th>Description</th></tr>
    </thead>
    <tbody>
        <tr>
            <td class="api-name"><a href="/Help/Api/GET-api-Users">GET api/Users</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
        <tr>
            <td class="api-name"><a href="/Help/Api/GET-api-Users-id">GET api/Users/{id}</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
        <tr>
            <td class="api-name"><a href="/Help/Api/PUT-api-Users-id">PUT api/Users/{id}</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
        <tr>
            <td class="api-name"><a href="/Help/Api/POST-api-Users">POST api/Users</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
        <tr>
            <td class="api-name"><a href="/Help/Api/DELETE-api-Users-id">DELETE api/Users/{id}</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
    </tbody>
</table><h2 id="Hosts">Hosts</h2>
<table class="help-page-table">
    <thead>
        <tr><th>API</th><th>Description</th></tr>
    </thead>
    <tbody>
        <tr>
            <td class="api-name"><a href="/Help/Api/GET-api-Hosts">GET api/Hosts</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
        <tr>
            <td class="api-name"><a href="/Help/Api/GET-api-Hosts-id">GET api/Hosts/{id}</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
        <tr>
            <td class="api-name"><a href="/Help/Api/PUT-api-Hosts-id">PUT api/Hosts/{id}</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
        <tr>
            <td class="api-name"><a href="/Help/Api/POST-api-Hosts">POST api/Hosts</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
        <tr>
            <td class="api-name"><a href="/Help/Api/DELETE-api-Hosts-id">DELETE api/Hosts/{id}</a></td>
            <td class="api-documentation">
                <p>No documentation available.</p>
            </td>
        </tr>
    </tbody>
</table>    </section>
</div>


 ---------------------------------------------


 <div class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="">Application name</a>
            </div>
            <div class="navbar-collapse collapse">
                <ul class="nav navbar-nav">
                </ul>
            </div>
        </div>
    </div>

    <div class="container body-content">
        


<div id="body">
    <section class="featured">
        <div class="content-wrapper">
            <p>
                <a href="/Help">Help Page Home</a>
            </p>
        </div>
    </section>
    <section class="content-wrapper main-content clear-fix">
        
<h1>GET api/Users</h1>
<div>
        <p>No documentation available.</p>


        <h2>Response Information</h2> 
        <h3>Response body formats</h3>

<div>
        <h4 class="sample-header">application/json, text/json</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
[
  {
    &quot;id&quot;: 1,
    &quot;login&quot;: &quot;sample string 2&quot;,
    &quot;password&quot;: &quot;sample string 3&quot;,
    &quot;mail&quot;: &quot;sample string 4&quot;,
    &quot;superuser&quot;: 5,
    &quot;status&quot;: &quot;sample string 6&quot;
  },
  {
    &quot;id&quot;: 1,
    &quot;login&quot;: &quot;sample string 2&quot;,
    &quot;password&quot;: &quot;sample string 3&quot;,
    &quot;mail&quot;: &quot;sample string 4&quot;,
    &quot;superuser&quot;: 5,
    &quot;status&quot;: &quot;sample string 6&quot;
  },
  {
    &quot;id&quot;: 1,
    &quot;login&quot;: &quot;sample string 2&quot;,
    &quot;password&quot;: &quot;sample string 3&quot;,
    &quot;mail&quot;: &quot;sample string 4&quot;,
    &quot;superuser&quot;: 5,
    &quot;status&quot;: &quot;sample string 6&quot;
  }
]
</pre>
        </div>
        <h4 class="sample-header">application/xml, text/xml</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
&lt;ArrayOfUsers xmlns:i=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; xmlns=&quot;http://schemas.datacontract.org/2004/07/PzProj.Models&quot;&gt;
  &lt;Users&gt;
    &lt;id&gt;1&lt;/id&gt;
    &lt;login&gt;sample string 2&lt;/login&gt;
    &lt;mail&gt;sample string 4&lt;/mail&gt;
    &lt;password&gt;sample string 3&lt;/password&gt;
    &lt;status&gt;sample string 6&lt;/status&gt;
    &lt;superuser&gt;5&lt;/superuser&gt;
  &lt;/Users&gt;
  &lt;Users&gt;
    &lt;id&gt;1&lt;/id&gt;
    &lt;login&gt;sample string 2&lt;/login&gt;
    &lt;mail&gt;sample string 4&lt;/mail&gt;
    &lt;password&gt;sample string 3&lt;/password&gt;
    &lt;status&gt;sample string 6&lt;/status&gt;
    &lt;superuser&gt;5&lt;/superuser&gt;
  &lt;/Users&gt;
  &lt;Users&gt;
    &lt;id&gt;1&lt;/id&gt;
    &lt;login&gt;sample string 2&lt;/login&gt;
    &lt;mail&gt;sample string 4&lt;/mail&gt;
    &lt;password&gt;sample string 3&lt;/password&gt;
    &lt;status&gt;sample string 6&lt;/status&gt;
    &lt;superuser&gt;5&lt;/superuser&gt;
  &lt;/Users&gt;
&lt;/ArrayOfUsers&gt;
</pre>
        </div>
</div></div>
    </section>
</div>


  
------------------------------------------------------   

 <div class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="">Application name</a>
            </div>
            <div class="navbar-collapse collapse">
                <ul class="nav navbar-nav">
                </ul>
            </div>
        </div>
    </div>

    <div class="container body-content">
        


<div id="body">
    <section class="featured">
        <div class="content-wrapper">
            <p>
                <a href="/Help">Help Page Home</a>
            </p>
        </div>
    </section>
    <section class="content-wrapper main-content clear-fix">
        
<h1>PUT api/Users/{id}</h1>
<div>
        <p>No documentation available.</p>

        <h2>Request Information</h2>
            <h3>Parameters</h3>
<table class="help-page-table">
    <thead>
    <tr><th>Name</th><th>Description</th><th>Additional information</th></tr>
    </thead>
    <tbody>
            <tr>
                <td class="parameter-name"><b>id</b></td>
                <td class="parameter-documentation"><pre>No documentation available.</pre></td>
                <td class="parameter-source">
                            <p>Define this parameter in the request <b>URI</b>.</p>
                </td>
            </tr>
            <tr>
                <td class="parameter-name"><b>users</b></td>
                <td class="parameter-documentation"><pre>No documentation available.</pre></td>
                <td class="parameter-source">
                            <p>Define this parameter in the request <b>body</b>.</p>
                </td>
            </tr>
    </tbody>
</table>            <h3>Request body formats</h3>

<div>
        <h4 class="sample-header">application/json, text/json</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
{
  &quot;id&quot;: 1,
  &quot;login&quot;: &quot;sample string 2&quot;,
  &quot;password&quot;: &quot;sample string 3&quot;,
  &quot;mail&quot;: &quot;sample string 4&quot;,
  &quot;superuser&quot;: 5,
  &quot;status&quot;: &quot;sample string 6&quot;
}
</pre>
        </div>
        <h4 class="sample-header">application/xml, text/xml</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
&lt;Users xmlns:i=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; xmlns=&quot;http://schemas.datacontract.org/2004/07/PzProj.Models&quot;&gt;
  &lt;id&gt;1&lt;/id&gt;
  &lt;login&gt;sample string 2&lt;/login&gt;
  &lt;mail&gt;sample string 4&lt;/mail&gt;
  &lt;password&gt;sample string 3&lt;/password&gt;
  &lt;status&gt;sample string 6&lt;/status&gt;
  &lt;superuser&gt;5&lt;/superuser&gt;
&lt;/Users&gt;
</pre>
        </div>
        <h4 class="sample-header">application/x-www-form-urlencoded</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
    <div class="warning-message-container">
        <p>Failed to generate the sample for media type &#39;application/x-www-form-urlencoded&#39;. Cannot use formatter &#39;JQueryMvcFormUrlEncodedFormatter&#39; to write type &#39;Users&#39;.</p>
    </div>

        </div>
</div>
        <h2>Response Information</h2> 
        <h3>Response body formats</h3>

<div>
        <h4 class="sample-header">application/json, text/json, application/xml, text/xml</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
                    <p>Sample not available.</p>

        </div>
</div></div>
    </section>
</div>

----------------------------------------------------

 <div class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="">Application name</a>
            </div>
            <div class="navbar-collapse collapse">
                <ul class="nav navbar-nav">
                </ul>
            </div>
        </div>
    </div>

    <div class="container body-content">
        


<div id="body">
    <section class="featured">
        <div class="content-wrapper">
            <p>
                <a href="/Help">Help Page Home</a>
            </p>
        </div>
    </section>
    <section class="content-wrapper main-content clear-fix">
        
<h1>POST api/Users</h1>
<div>
        <p>No documentation available.</p>

        <h2>Request Information</h2>
            <h3>Parameters</h3>
<table class="help-page-table">
    <thead>
    <tr><th>Name</th><th>Description</th><th>Additional information</th></tr>
    </thead>
    <tbody>
            <tr>
                <td class="parameter-name"><b>users</b></td>
                <td class="parameter-documentation"><pre>No documentation available.</pre></td>
                <td class="parameter-source">
                            <p>Define this parameter in the request <b>body</b>.</p>
                </td>
            </tr>
    </tbody>
</table>            <h3>Request body formats</h3>

<div>
        <h4 class="sample-header">application/json, text/json</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
{
  &quot;id&quot;: 1,
  &quot;login&quot;: &quot;sample string 2&quot;,
  &quot;password&quot;: &quot;sample string 3&quot;,
  &quot;mail&quot;: &quot;sample string 4&quot;,
  &quot;superuser&quot;: 5,
  &quot;status&quot;: &quot;sample string 6&quot;
}
</pre>
        </div>
        <h4 class="sample-header">application/xml, text/xml</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
&lt;Users xmlns:i=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; xmlns=&quot;http://schemas.datacontract.org/2004/07/PzProj.Models&quot;&gt;
  &lt;id&gt;1&lt;/id&gt;
  &lt;login&gt;sample string 2&lt;/login&gt;
  &lt;mail&gt;sample string 4&lt;/mail&gt;
  &lt;password&gt;sample string 3&lt;/password&gt;
  &lt;status&gt;sample string 6&lt;/status&gt;
  &lt;superuser&gt;5&lt;/superuser&gt;
&lt;/Users&gt;
</pre>
        </div>
        <h4 class="sample-header">application/x-www-form-urlencoded</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
    <div class="warning-message-container">
        <p>Failed to generate the sample for media type &#39;application/x-www-form-urlencoded&#39;. Cannot use formatter &#39;JQueryMvcFormUrlEncodedFormatter&#39; to write type &#39;Users&#39;.</p>
    </div>

        </div>
</div>
        <h2>Response Information</h2> 
        <h3>Response body formats</h3>

<div>
        <h4 class="sample-header">application/json, text/json, application/xml, text/xml</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
                    <p>Sample not available.</p>

        </div>
</div></div>
    </section>
</div>


---------------------------------------------------------


 <div class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="">Application name</a>
            </div>
            <div class="navbar-collapse collapse">
                <ul class="nav navbar-nav">
                </ul>
            </div>
        </div>
    </div>

    <div class="container body-content">
        


<div id="body">
    <section class="featured">
        <div class="content-wrapper">
            <p>
                <a href="/Help">Help Page Home</a>
            </p>
        </div>
    </section>
    <section class="content-wrapper main-content clear-fix">
        
<h1>GET api/Hosts</h1>
<div>
        <p>No documentation available.</p>


        <h2>Response Information</h2> 
        <h3>Response body formats</h3>

<div>
        <h4 class="sample-header">application/json, text/json</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
[
  {
    &quot;id&quot;: 1,
    &quot;name&quot;: &quot;sample string 2&quot;,
    &quot;ip_addr&quot;: &quot;sample string 3&quot;,
    &quot;status&quot;: &quot;sample string 4&quot;
  },
  {
    &quot;id&quot;: 1,
    &quot;name&quot;: &quot;sample string 2&quot;,
    &quot;ip_addr&quot;: &quot;sample string 3&quot;,
    &quot;status&quot;: &quot;sample string 4&quot;
  },
  {
    &quot;id&quot;: 1,
    &quot;name&quot;: &quot;sample string 2&quot;,
    &quot;ip_addr&quot;: &quot;sample string 3&quot;,
    &quot;status&quot;: &quot;sample string 4&quot;
  }
]
</pre>
        </div>
        <h4 class="sample-header">application/xml, text/xml</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
&lt;ArrayOfHosts xmlns:i=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; xmlns=&quot;http://schemas.datacontract.org/2004/07/PzProj.Models&quot;&gt;
  &lt;Hosts&gt;
    &lt;id&gt;1&lt;/id&gt;
    &lt;ip_addr&gt;sample string 3&lt;/ip_addr&gt;
    &lt;name&gt;sample string 2&lt;/name&gt;
    &lt;status&gt;sample string 4&lt;/status&gt;
  &lt;/Hosts&gt;
  &lt;Hosts&gt;
    &lt;id&gt;1&lt;/id&gt;
    &lt;ip_addr&gt;sample string 3&lt;/ip_addr&gt;
    &lt;name&gt;sample string 2&lt;/name&gt;
    &lt;status&gt;sample string 4&lt;/status&gt;
  &lt;/Hosts&gt;
  &lt;Hosts&gt;
    &lt;id&gt;1&lt;/id&gt;
    &lt;ip_addr&gt;sample string 3&lt;/ip_addr&gt;
    &lt;name&gt;sample string 2&lt;/name&gt;
    &lt;status&gt;sample string 4&lt;/status&gt;
  &lt;/Hosts&gt;
&lt;/ArrayOfHosts&gt;
</pre>
        </div>
</div></div>
    </section>
</div>


--------------------------------------


 <div class="navbar navbar-inverse navbar-fixed-top">
        <div class="container">
            <div class="navbar-header">
                <button type="button" class="navbar-toggle" data-toggle="collapse" data-target=".navbar-collapse">
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                    <span class="icon-bar"></span>
                </button>
                <a class="navbar-brand" href="">Application name</a>
            </div>
            <div class="navbar-collapse collapse">
                <ul class="nav navbar-nav">
                </ul>
            </div>
        </div>
    </div>

    <div class="container body-content">
        


<div id="body">
    <section class="featured">
        <div class="content-wrapper">
            <p>
                <a href="/Help">Help Page Home</a>
            </p>
        </div>
    </section>
    <section class="content-wrapper main-content clear-fix">
        
<h1>POST api/Hosts</h1>
<div>
        <p>No documentation available.</p>

        <h2>Request Information</h2>
            <h3>Parameters</h3>
<table class="help-page-table">
    <thead>
    <tr><th>Name</th><th>Description</th><th>Additional information</th></tr>
    </thead>
    <tbody>
            <tr>
                <td class="parameter-name"><b>hosts</b></td>
                <td class="parameter-documentation"><pre>No documentation available.</pre></td>
                <td class="parameter-source">
                            <p>Define this parameter in the request <b>body</b>.</p>
                </td>
            </tr>
    </tbody>
</table>            <h3>Request body formats</h3>

<div>
        <h4 class="sample-header">application/json, text/json</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
{
  &quot;id&quot;: 1,
  &quot;name&quot;: &quot;sample string 2&quot;,
  &quot;ip_addr&quot;: &quot;sample string 3&quot;,
  &quot;status&quot;: &quot;sample string 4&quot;
}
</pre>
        </div>
        <h4 class="sample-header">application/xml, text/xml</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
<pre class="wrapped">
&lt;Hosts xmlns:i=&quot;http://www.w3.org/2001/XMLSchema-instance&quot; xmlns=&quot;http://schemas.datacontract.org/2004/07/PzProj.Models&quot;&gt;
  &lt;id&gt;1&lt;/id&gt;
  &lt;ip_addr&gt;sample string 3&lt;/ip_addr&gt;
  &lt;name&gt;sample string 2&lt;/name&gt;
  &lt;status&gt;sample string 4&lt;/status&gt;
&lt;/Hosts&gt;
</pre>
        </div>
        <h4 class="sample-header">application/x-www-form-urlencoded</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
    <div class="warning-message-container">
        <p>Failed to generate the sample for media type &#39;application/x-www-form-urlencoded&#39;. Cannot use formatter &#39;JQueryMvcFormUrlEncodedFormatter&#39; to write type &#39;Hosts&#39;.</p>
    </div>

        </div>
</div>
        <h2>Response Information</h2> 
        <h3>Response body formats</h3>

<div>
        <h4 class="sample-header">application/json, text/json, application/xml, text/xml</h4>
        <div class="sample-content">
            <span><b>Sample:</b></span>
                    <p>Sample not available.</p>

        </div>
</div></div>
    </section>
</div>