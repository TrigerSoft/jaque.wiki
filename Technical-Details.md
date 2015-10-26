#### How is it implemented?

* JaQue gets lambda's .class file, then uses [ASM](http://asm.ow2.org/) to read it and build the corresponding Expression Tree. ASM accepts a visitor that is visited with all the method (lambda) instructions. JVM has a stack based semantics, defined [here](http://docs.oracle.com/javase/specs/jvms/se7/html/jvms-2.html#jvms-2.6.2) and explained [here](https://markfaction.wordpress.com/2012/07/15/stack-based-vs-register-based-virtual-machine-architecture-and-the-dalvik-vm/). While ASM visits instructions, JaQue creates the corresponding expressions and pushes them on the internal expression stack, much like what logically happens had the method was really invoked. When the visiting ends, the internal stack has just one expression, which is the parse result!

* There is one complication, at runtime only one branch of a conditional expression is taken. JaQue must create an expression including all the branches. So JaQue has several stacks for both branches of any conditional expression, which are combined when both branches are evaluated. These points are well known due to [structural constraints](http://docs.oracle.com/javase/specs/jvms/se7/html/jvms-4.html#jvms-4.9.2) imposed on the Java Byte Code.

#### How is the performance?

* The library was measured under heavy stress in real application. It's impact was not noticeable. It should be said the resulting Expression is cached, so in most practical cases it's returned immediately.

* As explained above, JaQue does not perform any semantic analysis. Rather it leverages Java compiler and verifier to do the heavy logic. In fact it works similarly to the JVM native instructions emitter, taking advantage of the same Java Byte Code properties.

#### Memory issues, resource deallocation?

* The expression cache uses WeakReferences to prevent any leaks.