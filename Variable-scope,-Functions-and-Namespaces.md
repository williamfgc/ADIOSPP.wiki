<ol><li><strong>Local scope variables and function arguments:</strong> first letter must be lower case.<ul><li><pre style="border :0"><code><font color="magenta">int</font> <strong>rank</strong>  = 0;</code></pre></li><li><pre style="border :0"><code><font color="magenta">double</font> <strong>length</strong> = 10.5;</code></pre></li></ul></li><li><strong>Variable declaration:</strong> declare variables right when they are needed, not at the beginning (<em>e.g.</em> avoid Fortran style).  <ul><li><code>Don't</code><ul><li><pre style="border :0"><code><font color="magenta">int</font> rank;
<font color="grey"> // ...Many lines of code </font>
rank = SomeIntFunction( );</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border :0"><code><font color="magenta">int</font> rank = SomeIntFunction( );</code></pre></li></ul></li></ul></li><li><strong>Functions:</strong> start with an upper case letter.<ul><li><pre style="border :0"><code><font color="magenta">void</font> <strong>Transform</strong>( <font color="magenta">int </font>myNumber );</code></pre></li><li><pre style="border :0"><code><font color="green">std::string</font> <strong>GetStreamName</strong>( <font color="magenta">const </font><font color="green">Stream</font>&amp; stream );</code></pre></li></ul></li><li><strong>Lambda functions:</strong> use hungarian notation with prefix <strong>lf_</strong> in the function name:<ul><li><pre style="border :0"><code><font color="magenta">auto</font> <strong>lf_SetValue</strong> = [ ](<font color="magenta">const double </font>value )
{
...
};
</code></pre> </li></ul></li><li><strong>adios namespace:</strong> all code must be enclosed in the namespace adios.<ul><li><code>Don't</code><ul><li><pre style="border :0"><code><font color="magenta">class</font> Derived : <font color="magenta">public</font> Base 
{ 
...
};
</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border :0"><code><font color="magenta">namespace adios</font>
{

<font color="magenta">class</font> Derived : <font color="magenta">public</font> Base 
{ 
...
};

} <font color="gray"> // end namespace adios </font>
</code></pre></li></ul></li></ul></li><li><strong>using namespace:</strong> avoid the &quot;<font color="magenta">using namespace</font> foo&quot; clause, instead use the namespace explicitly. This prevents name conflict and allows identifying the function/variable source. Use the namespace adios in all developed code.<ul><li>Exception: fixed size integers in ADIOSTypes.h (<em>e.g.</em> <font color="green">uint_64_t </font>), no need for the namespace std::</li><li><code>Don't</code><ul><li><pre style="border :0"><code><font color="magenta">using namespace</font> std;
...
<font color="green">cout</font> &lt;&lt; &quot;My message here\n&quot;;</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border :0"><code>std::<font color="green">cout</font> &lt;&lt; &quot;My message here\n&quot;;</code></pre></li></ul></li></ul></li><li><font color="magenta"><strong>auto</strong></font> <strong>keyword</strong>: it must not interfere with understanding the logic of the code (don't abuse its use). <ul><li><code>Don't</code>: replace primitive or STL types<ul><li><pre style="border :0"><code><font color="magenta">auto</font> rank = 1; <font color="grey">  // not obvious, could be short, int, unsigned int </font>
<font color="magenta">auto</font> height = 2.5; <font color="grey">  //not obvious, could be float or double</font>
<font color="magenta">auto</font>&amp; weights = myClass.m_Weights;<font color="grey"> // not obvious, type of m_Weights not known</font>
</code></pre></li></ul></li><li><code>Do</code>: use primitive or STL types for clarity, rules for <font color="magenta">const</font> and references &amp; apply. Use <font color="magenta">auto</font> for iterators.<ul><li><pre style="border :0"><code><font color="magenta">const unsigned int</font> rank = 1;
<font color="magenta">double</font> height = 2.5;
<font color="green">std::vector</font>&amp; weights = myClass.m_Weights;
<font color="magenta">auto</font> itMap = myMap.find(&quot;myName&quot;); <font color="grey">  // OK, the STL find function returns an iterator </font>
</code></pre></li></ul></li></ul></li><li><strong>Passing variables:</strong> Always pass by value primitives ( <font color="magenta">const int</font>, <font color="magenta">double</font> ), short <font color="green">std::string</font> (&lt;= 15 characters), and STL iterators if a copy is needed. The latter doesn't apply when the original value needs to be changed beyond the scope of a function. For larger objects, pass by reference ( <font color="green">ADIOS</font><strong>&amp;</strong> adios, <font color="green">std::vector</font>&lt;<font color="green">std::string</font>&gt;<strong>&amp;</strong> names ). These rules also apply to the <font color="magenta">auto</font> keyword.</li></ol>