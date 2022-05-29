# Cajson Compiler

Our Cajson compiler cj will compile *.cj into *.ll file for LLVM, and use the LLVM backend to compile *.ll into execution file.   

## cj

```
$ cj sample.cj -o samole.js   // output JavaScript
$ deno run sample.js          // run sample.js

$ cj sample.cj -o sample.c    // output C
$ gcc sample.c -o sample      // compile sample.c into sample exe file 

$ cj sample.cj -o sample.dart // output dart
$ dart run sample.dart        // run sample.dart

$ cj sample.cj -o sample.ll  // output LLVM IR
$ lli sample.ll              // run LLVM IR
$ llc sample.ll              // output sample.s (assembly) 
$ gcc sample.s -o sample     // assemble sample.s into sample exe file 
```

## AST

In order to support multiple compile target language, cj will store AST (Abstract Syntax Tree) in the memory for code generation.

## reference

* https://llvm.org/docs/
    * https://llvm.org/docs/GarbageCollection.html
* https://stackoverflow.com/questions/9148890/how-to-make-clang-compile-to-llvm-ir
* https://www.baeldung.com/jvm-epsilon-gc-garbage-collector

