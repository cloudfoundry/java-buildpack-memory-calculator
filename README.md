# Java Buildpack Memory Calculator

The Java Buildpack Memory Calculator calculates a holistic JVM memory configuration with the goal of ensuring that applications perform well while not exceeding a container's memory limit and being recycled.

In order to perform this calculation, the Memory Calculator requires the following input:
* `--total-memory`: total memory available to the application, typically expressed with size classification (`B`, `K`, `M`, `G`, `T`)
* `--loaded-class-count`: the number of classes that will be loaded when the application is running
* `--thread-count`: the number of user threads
* `--jvm-options`: JVM Options, typically `JAVA_OPTS`
* `--head-room`: percentage of total memory available which will be left unallocated to cover JVM overhead

`--version` prints the version and exits. Release binaries report the release version, for example `4.3.0`, and a build from source reports its module version or `dev`.

The experimental, optional `--xms-equals-xmx` flag sets the initial heap size (`-Xms`) equal to the effective maximum heap size (`-Xmx`), whether calculated or explicitly configured. It defaults to `false`, preserving existing behavior. An explicit `-Xms` in `--jvm-options` takes precedence and is not included in the output. JVM options may be separated by spaces, tabs, or newlines. When enabled, an initial heap greater than the emitted maximum heap produces an error; calculated maximum heaps are truncated to whole KiB, while explicitly configured maximum heaps retain their exact byte values. This experimental option may change or be removed based on feedback.

```sh
java-buildpack-memory-calculator --total-memory=1G --loaded-class-count=10000 --thread-count=250 --xms-equals-xmx
```

Setting the initial heap equal to the maximum heap avoids heap growth but can increase initial committed memory, reduce opportunities for platform memory overcommit, and affect memory-based autoscaling. It also prevents collectors such as ZGC from returning unused heap memory below that minimum. Compare latency, GC pauses, CPU, and container memory under representative workloads before enabling it in production. It does not add to the calculated memory budget: the initial heap is part of the maximum heap. For use through the Java buildpack, the buildpack must forward this option to the calculator.

Committed is not the same as resident: the JVM reserves and commits the initial heap, but the operating system only assigns physical pages when they are first touched. Memory measured by the platform, for example the usage shown by `cf app`, counts resident pages. So with `-Xms` equal to `-Xmx` the reported usage grows as the application and the garbage collector touch the heap, and can stay well below the maximum heap for applications with little live data. Adding `-XX:+AlwaysPreTouch` to `--jvm-options` touches every page of the initial heap at JVM startup, so the whole heap is resident immediately, which can lengthen startup. Measured on a real Cloud Foundry with a 1G application (`-Xmx400056K -Xms400056K`), `cf app` showed 508M with `-XX:+AlwaysPreTouch` and 266.8M without it.

The Memory Calculator prints the calculated JVM configuration flags (_excluding_ any that the user has specified in `--jvm-options`).  If a valid configuration cannot be calculated (e.g. more memory must be allocated than is available), an error is printed and a non-zero exit code is returned.  In order to **override** a calculated value, users should pass any of the standard JVM configuration flags into `--jvm-options`.  The calculation will take these as fixed values and adjust the non-fixed values accordingly.

## Install  

```sh
$ go install github.com/cloudfoundry/java-buildpack-memory-calculator/v4@latest
```

## Algorithm

The following algorithm is used to generate the holistic JVM memory configuration:

1. `Headroom amount` is calculated as `total memory * (head room / 100)`.
1. If `-XX:MaxDirectMemorySize` is configured it is used for the amount of direct memory.  If not configured, `10M` (in the absence of any reasonable heuristic) is used.
1. If `-XX:MaxMetaspaceSize` is configured it is used for the amount of metaspace.  If not configured, then the value is calculated as `(5800B * loaded class count) + 14000000b`.
1. If `-XX:ReservedCodeCacheSize` is configured it is used for the amount of reserved code cache.  If not configured, `240M` (the JVM default) is used.
1. If `-Xss` is configured it is used for the size of each thread stack.  If not configured, `1M` (the JVM default) is used.
1. If `-Xmx` is configured it is used for the size of the heap.  If not configured, then the value is calculated as
 
   ```
   total memory - (headroom amount + direct memory + metaspace + reserved code cache + (thread stack * thread count))
   ```

Broadly, this means that for a constant application (same number of classes), the non-heap overhead is a fixed value.  Any changes to the total memory will be directly reflected in the size of the heap.  Adjustments to the non-heap memory configuration (e.g. stack size, reserved code cache) _can_ result in larger heap sizes, but can also have negative runtime side effects that must be taken into account.

For example, with a 1G memory limit, you have a heap size of `1G - (0 headroom + 10M direct + X metaspace + 240M + 250 threads * 1M thread memory)` which means you have `heap space = 524M - X metaspace`. Metaspace is often around 100M for a typical Spring Boot app, so in that situation it leaves us with around 424M of heap space. If you shift your memory limit to 768M then you end up with `heap space = 268M - X metaspace` or 168M with a typical Spring Boot app (100M metaspace). As you can see, when the memory limit goes below 1G, the formula used by the memory calculator prioritizes the non-heap space and heap space suffers. 

Every application is different, but for best results, it is recommended that when running with a memory limit below 1G the user apply some manual adjustments to the memory limits. For example, you can lower the thread stack size, the number of threads, or the reserved code cache size. This will allow you to save more room for the heap. Just be aware that each of these tunings has a trade-off for your application in terms of scalability (threads) or performance (code cache), and this is why the memory calculator prioritizes these settings over the heap. As a human, you need to test/evaluate the trade-offs for a given application and decide what works best for the application.

### Compressed class space size

According to the [HotSpot GC Tuning Guide][h]:

> The MaxMetaspaceSize applies to the sum of the committed compressed class space and the space for the other class metadata.

Therefore the memory calculator does not set the compressed class space size (`-XX:CompressedClassSpaceSize`) since the memory for the compressed class space is bounded by the maximum metaspace size (`-XX:MaxMetaspaceSize`).

[h]: https://docs.oracle.com/javase/8/docs/technotes/guides/vm/gctuning/considerations.html

## Releasing
See [RELEASE_NOTES.md](RELEASE_NOTES.md) for what changed in each release and [docs/RELEASE.md](docs/RELEASE.md) for how to cut a release.

## License
The Java Buildpack Memory Calculator is Open Source software released under the [Apache 2.0 license][a].

[a]: http://www.apache.org/licenses/LICENSE-2.0.html
