=History=
[https://en.wikipedia.org/wiki/Java_version_history Versions]

{|
! Version !! Date !! Content !!
|-
| 1 || 1996|| first stable  || 
|-
| 2 || 1998|| collection || 
|-
| 5 || 2004 || annotation, generic, for on collection, streams, interface methods || 
|-
| 8 || 2014 || lambda || 
|-
|}

= JDK =

== Alternate ==
Select JDK to run on Linux sudo update-alternatives --config java

== install ==
Use SDK manager

== setup ==
=== compiler===
Ensure PATH and JAVA_HOME have been set up correctly: 
<pre>
javac -version
javac 10.0.1
</pre>

=== runner ===
Ensure PATH and JAVA_HOME have been set up correctly.
<pre>
java -version
Java version "10.0.1" 2018-04-17
Java(TM) SE Runtime Environment 18.3 (build 10.0.1+10)
Java HotSpot(TM) 64-Bit Server VM 18.3 (build 10.0.1+10, mixed mode)
</pre>


= runner (java) =

== Pass classpath ==
<code>java -cp <CLASSPATH_VALUE></code>

== Pass values==
<code>java -D>PARAMETER_NAME>=<PARAMETER_VALUE></code><br/>
Example with encoding: <code>java -Dfile.encoding=UTF-8</code>



