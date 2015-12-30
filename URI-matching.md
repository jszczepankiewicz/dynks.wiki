### Introduction

Essential element request processing by cache filter is declared region matching. This is done by asserting region uri to pattern declared in dynks configuration. Currently dynks is using functionally very limited but for most cases enough matcher (`dynks.URIMatcher`). It's good question why not rely on default java regexp implementation and get much more options. Well this is about performance and heap usage. JVM implementation of regexp is very inefficient in two ways:

* jvm regexp matching is relatively slow
* every time matching is done jvm allocates relatively big amount of heap-memory (contributing to gc overhead)

Example: assuming we want to match URI in form: `/api/v1/bestsellers/{D}` where D represents integer number. For 10000000 repetitions average matching using simplified method (dynks built-in) is 64ns whereas using jvm regexp (`java.util.regex.Pattern`) with pre-compiled Pattern - 511 ns. This is almost **10 times slower** (measured on JDK8 & [Intel i7-4790k](http://www.cpu-world.com/CPUs/Core_i7/Intel-Core%20i7-4790K.html)). Additionally using dynks matching does not allocate heap (including TLAB). Everything is handled using ultra lightweight stack allocation. 

### Supported parameters of matching
Currently built-in dynks matcher (`dynks.URIMatcher`) supports only two substitutions:

* `{D}` represents non-empty integer number
* `{S}` represents non-empty string without numeric characters (a-Z)

For more details please go to: `dynks.URIMatcherTest.java`