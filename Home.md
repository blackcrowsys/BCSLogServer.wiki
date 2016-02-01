# BCS Log Server
**BCS Log Server** is an application used to manage application logs. It is part of the **_BCSLogCentral suite_**. See the README for more details on how to use it. It is released into the public domain under GNU Version 3 license.

## History
Originally, this was released in 2007 as a C-compiled application using [POSIX Pthreads](https://en.wikipedia.org/wiki/POSIX_Threads) and use the C API for specific databases (MySQL, postreSQL and Oracle were only supported). This was proprietary code and sold to end clients.

There were couple of issues with this:

1. Your required a different binary for different databases that each had it's own non-compatible API. Although wrapper API could be used to reduce the complexity of supporting different database API, nevertheless, it required considerable work, especially with certain, but not mentioned, databases.
2. If an client did not use one of supported database, then another set of binaries had to be produced.
3. There were no common database connection pool management API in C, and this had to be developed for each supported database.
4. You had to produce binaries specific to Linux, Solaris SPARC and Solaris Intel OSes.

Moving over to Java and using HikariCP and Hibernate, this has simplified the development of BCSLogServer considerably. The performance of the application is still comparable to that of the C software.


## Current Status
This is in beta version, but fast moving over to production quality.

## Contributing to source code
We are always looking for good Java developers who can assist with further development of BCSLogServer. If you would like to contribute to the source code, please send an e-mail to ramindur.singh@blackcrowsys.com.