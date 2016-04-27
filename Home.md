**Welcome to the TheChouhanBlog !**

***

**How to run ant in debug mode?**

open terminal/command line
cd to the directory where build.xml exists
ant -debug

To run in verbose mode

ant -v

or

ant -verbose

To enable logging on build.xml using record

<record name="/output/build.log" loglevel="verbose" action="start"/>

To enable diagnosting

ant -diagnostics


