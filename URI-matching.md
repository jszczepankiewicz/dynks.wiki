### Introduction

Essential element request processing by cache filter is declared region matching. This is done by asserting region uri to pattern declared in dynks configuration. Currently dynks is using very limited but still enough for most rest uris. It's good question why not relying on default java regexp implementation and get much more options. Well this is about perfomance and heap usage. JVM implementation of regexp is very inneficient in two ways:

* jvm regexp matching is relatively slow
* every time matching is done jvm allocates relatively big amount of memory

Example: assuming we want to mach URI in form: `/api/v1/bestsellers/{D}` where D represents integer number. For 10000000 repetitions average matching using simplified method (dynks built-in) is 64ns whereas using jvm regexp (`java.util.regex.Pattern`) with precompiled Pattern - 511 ns. This is almost 10 times slower (measured on JDK8 & i7-4790k). Additionally using dynks matching does not allocate heap (including TLAB). Everything is handled using ultra lightweight stack allocation. 

### Supported parameters of matching
Currently built-in dynks matcher (`dynks.URIMatcher`) supports only two substitutions:

* `{D}` represents non-empty integer number
* `{S}` represents non-empty string without numeric characters (a-Z)

For more details please go to: `dynks.URIMatcherTest.java`