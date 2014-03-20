# A Concurrent Compacting Garbage Collector for the Java Virtual Machine

Last summer Intel released the Haswell processors, that implements
Hardware Transactional Memory, a concept to optimistically coordinate
concurrent threads. With the arrival of many-core processor chips,
with hundreds of cores, this will be one on the hottest techniques to
allow for parallelization of programs.

In the computer architecture group at Chalmers we have developed read
barriers that help together with the transactional memory to allow
speculative relocation of objects in memory fully concurrently.

In this project we want to improve the Java Virtual Machine Hotspot to
execute more phases of the garbage collection fully concurrently. In
particular the goal is to make compacting concurrent to program
execution.

The milestones in this projects are:
* compile your own JVM from the open source
* test its performance with standard benchmarks (Dacapo/Inspec)
* add read barriers to the JVM to get an estimate on the performance impact
* add code to understand how likely it is that speculative object
relocations are successful
* develop a concept to handle non-relocatable objects
* implement a truly concurrent compactor

optional milestones/subproject are
* add the read barriers to the JustInTime compiler
* visualize the memory usage of the benchmarks, make a video about how
memory is used
* verification tools to ensure correctness

Ideally you have coded before in C/C++ or at least in another
non-functional language. A basic understanding of (virtual) machine
code is helpful, too.

This projects will be executed in an industry like fashion, with real
world infrastructure code, so it is not a play example. We have also
contacts to Oracle in Stockholm, where the development team of the
hotspot GC is located. So this project will be hands on for agile
methods, reading and understanding code as well as coding yourself. If
successful, the code we develop, might be included in future releases
of the JDK and in this case your code would run on millions devices
both on desktops as well as on android phones.

You will get a good understanding how virtual machines work, in
particular garbage collection and you will work with the newest
hardware technology.

We will have standup meeting at least every second day at the
Johanneberg campus during the sprints. Mar 31st to Apr 8th there will
be no (guided) standups.