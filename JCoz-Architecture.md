# Overview
JCoz currently has a 3-tier architecture: Client -> RMI Service -> Profiled Java Process.

The basic workflow of a developer trying to profile a Java process is as follows:
1. Spin up the Java process with the JCoz native agent library specified on the command line:
`<INSERT EXAMPLE HERE>`
2. Spin up the RMI service that will facilitate communication between your JCoz client, and the to-be-profiled Java process running with the native agent:
`<INSERT EXAMPLE HERE>`
3. Start your client process:
`<INSERT EXAMPLE HERE>`

Once all of the components of the JCoz system are up and running, we're ready to profile a program. Say you have a Java program `foo` that you're profiling, and you want to see how to increase throughput at line 20 in the file `Transaction.java`. This is a typical use case of a causal profiler: we have some important location in our program where we want to improve throughput (e.g. at the end of a transaction handler in a database engine, just after the "send" portion of a web server, etc). Once you start profiling, the profiling workflow is as follows:

## Step-by-step JCoz Workflow
1. The client initiates an RMI connection to the RMI service that is located on the same host as the Java process we're trying to profile.
2. The RMI service uses the Java Lang [Virtual Machine](https://docs.oracle.com/javase/6/docs/jdk/api/attach/spec/com/sun/tools/attach/VirtualMachine.html) class to get a list of the JVM processes running on the local host.
3. The RMI service sends a list of available Java processes to be profiled back to the client.
4. The client selects a process.
5. The RMI service attaches to the selected VirtualMachine process and creates an MBean Proxy connection to the process to allow for making JNI calls. The RMI service then notifies the client that it's attached to the process.
6. The client configures how it wants to profile the process (e.g. where it wants to set a throughput point, etc) and notifies the RMI service.
7. The RMI service, using JNI calls, configures the selected Java process (e.g. sets the throughput point, etc).
8. The client tells the RMI service to start profiling the selected process.
9. The RMI service, over a JNI call, tells the Java process to start profiling.
10. The Java process runs experiments indefinitely, and sends its experiment results up to the RMI service over JNI calls.
11. The RMI process receives the experiments from the Java process and sends them to the client over the existing RMI connection.
12. The client receives new experiment results over the RMI connection, and saves them. They are also continuously rendered so the user can view the results in real time.
13. At any time the client can reconfigure the current profiler settings (e.g. change throughput point location, timeout thresholds, etc).
14. The client eventually ends profiling or terminates the connection, which ends the profile section.

A slightly higher-level visualization of this workflow is outlined as such:
![JCoz Architecture Diagram](https://github.com/Decave/jcoz_website/blob/master/images/jcoz_architecture.png?raw=true)

## What does this mean?