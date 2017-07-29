This page contains common questions about JCoz.

* **What part of JCoz runs natively?**
The part of JCoz that runs natively is everything in the [native-agent](https://github.com/Decave/JCoz/tree/master/src) directory. This is the part of JCoz that is running as a native agent alongside the Java process that we're trying to profile.

* **Why do we need a native agent? Why can't we just use a Java agent?**
There are several reasons for this, but the main one is that using a Java agent prevents us from setting options we need to correctly profile the process (TODO: Remember what options these were). In addition, getting stack traces with as little overhead as possible, and whenever we need (i.e. not at a safe point), is only possible if we have a native agent and use the undocumented `GetAsyncCallTrace` JVM function. See https://www.dynatrace.com/blog/pros-and-cons-of-using-java-vs-native-agent-for-application-performance-management/ for a list of tradeoffs of doing native vs. Java agents.

* **Why do we need Java services as part of our stack? Why not just use the native agent for everything?**
This is how JCoz was originally designed. We decided to add Java services to improve the experience for the end user and give us a more flexible architecture for extending JCoz in the future (i.e. allowing profiling of distributed Java applications). By splitting JCoz into separate components, we have a clear separation of concerns between performing the causal profiling of a process, communicating with and configuring that process, and consuming the results by the end user.

* **What interface are we using on the native layer to perform the profiling?**
We use the [Java Virtual Machine Tool Interface (JVMTI)](https://docs.oracle.com/javase/7/docs/platform/jvmti/jvmti.html) library. This allows us to do a lot of interesting things, including listen for when threads are killed and spawned, map currently running bytecode instructions to source file and line information, set breakpoints, get stacktraces, and more.

* **Why do we use the extremely complicated and undocumented `AsyncGetCallTrace` function instead of the standard stack trace function(s) exposed by JVMTI (e.g. `GetAllStackTraces`)?**
Unfortunately, the JVM uses a very inefficient methodology called safepointing to find points during which it can return stack traces for threads. Basically, the JVM uses a memory barrier to bring all threads to a stop, gets the stacks for all of the threads, and then lets them keep going. This introduces a lot of overhead that completely kills the accuracy of JCoz. We instead use the async-signal-safe `AsyncGetCallTrace` function, which allows threads to get their stack frames even in a signal handler. There are some issues with this, including the fact that sometimes it says "I'm not able to give that to you" because it's executing in a signal handler, but it works almost all of the time and has much better accuracy than the JVMTI stack trace functions.