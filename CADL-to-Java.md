# Requirement

DPG 1.1 requires CADL as input, if service would like to generate models.

Part of the reason is that CADL supports [versioning](https://github.com/microsoft/cadl/blob/main/packages/versioning/src/versioning.ts).
It is hard to support from OpenAPI, or from OpenAPI generated from CADL.

# CADL

[GitHub](https://github.com/microsoft/cadl/)

[DevOps page](https://dev.azure.com/azure-sdk/internal/_wiki/wikis/internal.wiki/718/Cadl)

# Pipeline from CADL to Java code

AutoRest CLI currently does not support the pipeline from CADL to code generator.
There might be a pipeline integration in future, similar to [cadl-autorest](https://github.com/Azure/cadl-azure/tree/main/packages/cadl-autorest).
But there will be no AutoRest Modeler Four.

Alternatively, we can let AutoRest.Java provide the pipeline, take the CADL file, compile it, generate required intermediate data, and then generate the code.

This is likely not a hard decision, as we can delegate it to a script.

# IPC between Node.js and Java

As CADL compiler is Node.js, and code generator is Java, some kind of IPC is required.

Candidate (brainstorm):
1. IPC supported by CADL package
2. Compile both to binary, e.g. WebAssembly or GraalVM.
3. Java runs JavaScript engine, e.g. J2V8

