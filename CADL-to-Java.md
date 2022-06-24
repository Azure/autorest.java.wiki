# Requirement

DPG 1.1 requires CADL as input, if service would like to generate models.

Part of the reason is that CADL supports [versioning](https://github.com/microsoft/cadl/blob/main/packages/versioning/src/versioning.ts).
It is hard to support from OpenAPI, or from OpenAPI generated from CADL.

# CADL

[GitHub](https://github.com/microsoft/cadl/)

Resources:
- [DevOps page](https://dev.azure.com/azure-sdk/internal/_wiki/wikis/internal.wiki/718/Cadl)
- [Data-plane in CADL](https://github.com/Azure/cadl-azure/tree/main/packages/cadl-samples/data-plane)

# Pipeline from CADL to Java code

AutoRest CLI currently does not support the pipeline from CADL to code generator.
There might be a pipeline integration in future, similar to [cadl-autorest](https://github.com/Azure/cadl-azure/tree/main/packages/cadl-autorest).
But there will be no AutoRest Modeler Four.

Alternatively, we can let AutoRest.Java provide the pipeline, take the CADL file, compile it, generate required intermediate data, and then generate the code.

This is likely not an irreversible decision, as we can delegate it to a script to hide the details.

On the other hand, this could be a candidate for cross-language design.

# IPC between Node.js and Java

As CADL compiler is Node.js, and code generator is Java, some kind of IPC is required.

Candidates (brainstorm):
- IPC supported by CADL package
- Compile both to binary, e.g. WebAssembly or GraalVM.
- Java runs JavaScript engine, e.g. J2V8

## Proof of concept

A standard flow without much advanced tech stack would be (which is what Python does),

```mermaid
flowchart LR
  CADL.compiler-->Java.emitter-- yaml -->Codegen-->Java
```

The `yaml` is the intermediate data for communication between CADL compiler and code generator.
It is in the format of internal ClientModel of the code generator.

The `Java.emitter` is a TypeScript library that interact with CADL compiler and output the yaml.

Sample:
- [CADL source](https://github.com/Azure/autorest.java/blob/cadl-integration/cadl-project/main.cadl)
- [Java.emitter](https://github.com/Azure/autorest.java/blob/cadl-integration/cadl-extension)
- [ClientModel in yaml](https://github.com/Azure/autorest.java/blob/cadl-integration/client-model.yaml)
- [Codegen](https://github.com/Azure/autorest.java/blob/cadl-integration/javagen/src/test/java/com/azure/autorest/CadlMain.java#L32-L34)
- [Java code](https://github.com/Azure/autorest.java/tree/cadl-integration/cadl-sample/src/main/java/petstore)

Design and improvements (brainstorm):
- Limit the code of Java.emitter which is in TypeScript, as we are Java developer. But it might still be covering what we had for preprocess module and mapper package in javagen module.
- Should we use YAML or JSON? The difference is that snakeyaml in Java is not easy to use, but YAML supports anchor and reference natively.
- Should we directly aim for ClientModel, or some data format more aligned with CodeModel from Modeler Four.
- Should we generate the essential part of the ClientModel, and let code generator to fill the rest. E.g. only include `ProxyMethod` in YAML, get `ClientMethod` generated from it; only include `ServiceClient` in YAML, get `ClientBuilder` generated from it.
- One difficulty is that the class initialized by snakeyaml is not compatible with existing Builder patten. In PoC the walkaround is many additional [setter methods](https://github.com/Azure/autorest.java/blob/cadl-integration/javagen/src/main/java/com/azure/autorest/model/clientmodel/ClientModel.java#L21-L39).

# Complication of losing CodeModel

The CodeModel from Modeler Four is much easier to analyze and manipulate than what we have now in ClientModel.

And ClientModel has more duplication in its data representation. E.g. data about model could be in `IType`, `ClientModel`, and maybe in other classes that have reference to the model.

A few DPG features, like [selectively generate models for operations](https://github.com/Azure/autorest.java/issues/1521), would require analyzing the operation and the models used in its parameter and response, and then the hierarchy/reference of the models.
We might either put the logic in TypeScript, or make ClientModel easy to analyze.

Alternatively, we can let TypeScript output data similar to CodeModel.
And later, we can evolve it outside the scope of current CodeModel from Modeler Four.