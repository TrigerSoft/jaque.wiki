#### How is it implemented?

* JaQue gets lambda's .class file, then uses [ASM](http://asm.ow2.org/) to read it and build the corresponding Expression Tree.

#### How is the performance?

* The library was measured under heavy stress in real application. It's impact was not noticeable. It should be said the resulting Expression is cached, so in most practical cases it's returned immediately.

#### Memory issues, resource deallocation?

* The expression cache uses WeakReferences to prevent any leaks.
