#### How is it implemented?

* JaQue gets lambda's .class file, then uses [ASM](http://asm.ow2.org/) to read it and builds the corresponding Expression Tree.

#### How is the performance?

* ASM library is fast, JaQue's code is too. In addition, the resulting Expression is cached.

#### Memory issues, resource deallocation?

* The expression cache uses WeakReferences to prevent any leaks.
