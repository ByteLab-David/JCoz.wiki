This page contains common questions about JCoz

* What part of JCoz runs natively?
The part of JCoz that runs natively is everything in the [native-agent](https://github.com/Decave/JCoz/tree/master/src) directory. This is the part of JCoz that is running as a native agent alongside the Java process that we're trying to profile. See https://www.dynatrace.com/blog/pros-and-cons-of-using-java-vs-native-agent-for-application-performance-management/ for a list of tradeoffs of doing native vs. Java level agents.

* Why are we working both in the native layer and in Java?
This is a pretty confusing part of JCoz.