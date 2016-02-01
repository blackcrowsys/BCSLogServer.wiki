# BCS Log Server
**BCS Log Server** is an application used to manage application logs. It is part of the **_BCSLogCentral suite_**. See the README for more details on how to use it. It is released into the public domain under GNU Version 3 license.

## History
Originally, this was released in 2007 as a C-compiled application using [POSIX Pthreads](https://en.wikipedia.org/wiki/POSIX_Threads) and used low-level C API for specific databases (MySQL, PostgrSQL and Oracle were only supported). This was proprietary code and sold to end clients.

There were couple of issues with this:

1. You required a different binary for different databases and different OSes (Linux, Solaris SPARC and Solaris Intel were supported).
2. Each database had it's own C API. Although wrapper API could be used to reduce the complexity of supporting different database API, nevertheless, it required considerable work, especially with certain databases.
3. If an client did not use one of supported database, then another set of binaries had to be produced.
4. There were no common database connection pool management API in C, and this had to be developed for each supported database.


Moving over to Java and using HikariCP and Hibernate, this has simplified the development of BCSLogServer considerably. The performance of the application is still comparable to that of the C software.

By releasing this under a GNU license, we hope that more users will use this software.


## Current Status
This is in beta version, but fast moving over to production quality.

## Contributing to source code
We are always looking for good Java developers who can assist with further development of BCSLogServer. If you would like to contribute to the source code, please send an e-mail to ramindur.singh@blackcrowsys.com.

## Future Plans
The following are planned in future releases:
### Version 1
1. Further enhancements to existing code base, including unit testing of individual components.
2. Adding service scripts to start up servers for Linux and Solaris platforms.
3. Adding additional components, such as reading contents of a file, including 'tailing' a file, and sending it to the database.
4. Start-up scripts to run the software manually.
5. BCSLogGUI, a client based application that allows users to examine the logs - this will have it's own Git repository.

### Version 2
1. Intelligent agents that can identify security threats in real-time.
2. Agents that can pull relevant information from logs.
3. Agents that can be configured to look for specific information.

These agents will run in a separate application server.
