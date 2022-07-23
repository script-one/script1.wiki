# Script1 Compiler

Script1 translator s1 will compile *.s1 into *.ll file for LLVM, and use the LLVM backend to compile *.ll into execution file.   

## s1

```
$ s1 sample.s1 -o samole.js   // output JavaScript
$ deno run sample.js          // run sample.js

$ s1 sample.s1 -o sample.py    // output python
$ python sample.py             // run sample.py

$ s1 sample.s1 -o sample.dart // output dart
$ dart run sample.dart        // run sample.dart

$ s1 sample.s1 -o sample.ll  // output LLVM IR
$ lli sample.ll              // run LLVM IR
$ llc sample.ll              // output sample.s (assembly) 
$ gcc sample.s -o sample     // assemble sample.s into sample exe file 
```

## AST

In order to support multiple compile target language, s1 will store AST (Abstract Syntax Tree) in the memory for code generation.

## Reference

* https://llvm.org/docs/
    * https://llvm.org/docs/GarbageCollection.html
* https://stackoverflow.com/questions/9148890/how-to-make-clang-compile-to-llvm-ir
* https://www.baeldung.com/jvm-epsilon-gc-garbage-collector

