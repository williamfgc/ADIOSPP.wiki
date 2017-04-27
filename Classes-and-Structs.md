<ol><li><strong>Naming:</strong> Classes will be initialized with an upper case letter, example: ( ADIOS, NETCDF, PHDF5, Transform, Transport, etc. ).    <ul><li><code>Don't</code><ul><li><pre style="border: 0;"><code><font color="magenta">class</font> filedescriptor : <font color="green">public</font> transport
{...</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border: 0;"><code><font color="magenta">class</font> FileDescriptor : <font color="green">public</font> Transport
{...</code></pre></li></ul></li></ul></li><li><strong>Members:</strong> Class member variables will use hungarian notation &quot;m_&quot; prefix followed an upper case letter: m_XMLConfig, m_Shape.  This method enables easy autocomplete of members in many editors. While member functions will have the same rules as regular functions (<em>e.g.</em> start with an upper case letter). <ul><li><code>Don't</code><ul><li><pre style="border: 0;"><code><font color="magenta">class</font> Transport
{ 
<font color="magenta">public:</font>
    <font color="green">std::string</font> Name;
</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border: 0;"><code><font color="magenta">class</font> Transport
{ 
<font color="magenta">public:</font>
    <font color="green">std::string</font> m_Name;
</code></pre></li></ul></li></ul></li><li><strong>Structs:</strong> reserve structs for public member variables only, Structs should not have member functions, inheritance or private members. Structs will be initialized with an upper case letter  and member variables won't use hungarian notation as classes. <ul><li><code>Don't</code><ul><li><pre style="border: 0;"><code><font color="magenta">struct</font> Attribute
{ 
<font color="magenta">public:</font>
    <font color="green">std::string</font> m_Name;
    <font color="green">std::string</font> m_Type;
    <font color="green">std::string</font> m_Value;
    <font color="magenta">void</font> SetName( <font color="magenta">const</font> <font color="green">std::string</font> name ); // Use a class instead
}
</code></pre></li></ul></li><li><code>Do</code><ul><li><pre style="border: 0;"><code><font color="magenta">struct</font> Attribute
{ 
    <font color="green">std::string</font> Name;
    <font color="green">std::string</font> Type;
    <font color="green">std::string</font> Value;
}
</code></pre></li></ul></li></ul></li><li><strong>Class Header and Source Files:</strong> Only allow one header and one source file per class ( <em>e.g.</em> class Transport in Transport.h and Transport.cpp), do not define several classes in the same file. Structs are always define in one header file, ( <em>e.g.</em> Attribute in Attribute.h )</li></ol>