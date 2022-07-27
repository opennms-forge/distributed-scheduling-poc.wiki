# Overview
* SOLVED: see Solution below
* Spinning up 20,000 "no-op" services is taking on the order of 30 seconds
* Targetting startups of up to 200,000 services
* Spinning up 50,000 "no-op" services is taking on the order of 250 seconds
* Switching to batch deployment (using deployAllAsync() instead of deployAsync())
  * COMPLETED START OF 20000 NO-OP SERVICE INSTANCES IN 8s 370ms
  * COMPLETED START OF 50000 NO-OP SERVICE INSTANCES IN 59s 453ms

# Measurement Steps

* Run the process standalone with strace

      PROJECT_VERSION="$(mvn -Dexec.executable=echo -Dexec.args='${project.version}' --non-recursive -q org.codehaus.mojo:exec-maven-plugin:1.6.0:exec)"
      strace -r -o tmp/e -ff java -Dloader.path=misc -Dpoc.network.stat.enable=true -Dserver.port=8000 -jar ignite-worker/target/ignite-worker-${PROJECT_VERSION}.jar
      curl 'http://localhost:8000/ignite-worker/noop-service?count=20000'

      # Wait for completion
      cat e.* | sed 's,(.*,,' | awk '{ TIME[$2] += $1; NAMES[$2] = $2; } END { for (name in NAMES) { printf("%s = %0.6f\n", name, TIME[name]); } }' | tee SYSCALL_TIMES
      sort -n -k 3 SYSCALL_TIMES

# Key Findings

* Starting 200,000 no-op services
* Testing on local development desktop with 24 vCPU and 32GB RAM, mostly idle
* Measurements are fairly consistent across multiple runs
* Overall startup timing is about 30s on 1 Node
* CPU, Heap and Network usage during startup is notable, but does not appear to be the bottleneck
* Tracing the JVM with VisualVM does not show any significant hotspots in processing
* The strace output from one run shows a total
  * biggest hit on futex() calls at 64s
  * next biggest hit is gettid() at 3.6s
  * Note these are elapsed times
  * Also note these are kernel sys-calls - any user-mode operation of futex() is not included
* 20,000 shot-lived threads were created during the startup
  * Looking at the strace output for these, they may not be adding significant overhead

# Solution

* Ignite Ticket: [https://issues.apache.org/jira/browse/IGNITE-17274](https://issues.apache.org/jira/browse/IGNITE-17274)
* Update to the Ignite sources to eliminate a linear lookup inside a linear loop
* See the Ignite ticket for more details
* End result - startup timing is significantly faster for large numbers of services, and appears to scale linearly