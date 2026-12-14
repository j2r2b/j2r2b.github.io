---
title: "Code first or design first: the API debate in the age of AI"
---

## Code first or design first: the API debate in the age of AI

For years, choosing between *code first* and *design first* for an API was mostly a question of how much pain you were ready to accept, and when.
With AI coding assistants, the cost of that pain has moved.
Not in the way I expected: AI does not make code generators obsolete, it makes them more valuable.

I will use REST, OpenAPI and Java/Quarkus as the running example, but the same question applies to gRPC (protobuf) or GraphQL (schema).

### Two ways to build an API

#### Code first

You write the server code and the contract is derived from it.
In the Java world this means JAX-RS resources plus annotations, and a library such as [SmallRye OpenAPI](https://github.com/smallrye/smallrye-open-api) (the [MicroProfile OpenAPI](https://j2r2b.github.io/2018/09/15/microprofile-open-api-impl.html) implementation used by Quarkus) scans them and produces the `openapi.yaml` at build time.

```java
@Path("/courses")
public class CourseResource {

    @GET
    @Path("/{id}")
    @Operation(summary = "Get a course by id")
    public Course get(@PathParam("id") Long id) {
        return Course.findById(id);
    }
}
```

The contract is an *output*. Its quality depends on the discipline the team puts into annotations and Javadoc.

![Code first: the OpenAPI document is derived from the server code](/images/2026-10-25-code-first.svg)

#### Design first

You write the contract first (an OpenAPI document, a `.proto` file, a GraphQL schema), you review it, and the code follows.
Usually a generator produces the interfaces and the model classes, and you implement them.

The contract is an *input*. It is the reviewed source of truth, shared with the consumers before a single line of server code exists.

![Design first: client and server code are generated from the OpenAPI document](/images/2026-10-25-design-first.svg)

### Why code first felt so fast

Look again at the snippet above: `Course` is a JPA entity, returned as-is by the REST endpoint.
One class serves as database mapping *and* as API payload.
That is the real reason code first produced results so quickly: there was no mapping layer at all.

It is also a well-known bad practice.
The day you rename a column, split a table or add a lazy relationship, the change leaks into your public API.
Clients break, or worse, you stop evolving the database because "the API depends on it".
API DTOs and persistence entities have different lifecycles, they should be different classes.

Design first made this separation unavoidable.
The generator produces its own `CourseDto`, its own `CoursesApi` interface, and you have to write the glue: mapping DTOs to entities, adapting to the shape the generator imposes, fighting templates when regeneration overwrites something.
Doing the right thing was simply more work, and the tooling made it feel like the tool's fault.

The gRPC ecosystem is an interesting counter-example.
There, design first is the norm and nobody expects a protobuf message to be a JPA entity.
Generated types are accepted as *transport types*, and mapping at the edge is just part of the job.

### What changes with AI

The tedious parts of design first are exactly the parts AI is good at:

* **Writing the contract.** Describing an API in plain language and getting a first OpenAPI draft takes minutes. Hand-writing YAML was a real barrier (I once wrote about [using Java instead of YAML](https://j2r2b.github.io/2020/07/16/openapi-with-java-instead-of-yaml.html) to avoid it); it is much lower now.
* **Writing the mapping layer.** DTO ↔ entity mappers, MapStruct configurations, conversion tests: boilerplate that an assistant produces reliably.
* **Adapting to the generated code.** Implementing a generated interface is no longer annoying when you don't type it yourself.

At the same time, the contract becomes more important, not less:

* It is the most compact, high-signal description of the system. Reviewing a 200-line OpenAPI diff is far easier than reviewing the 2000 lines of code an agent produced.
* It is the best *prompt* you can give an agent that implements the server, writes a client, or exposes the API as a tool.

So the historical argument "code first is faster" mostly disappears, while the arguments for design first (review, consumer collaboration, API evolution) remain.

### Deterministic generators still matter

A tempting shortcut is: "give the OpenAPI file to the AI and let it write everything, no generator needed".
I think this is a mistake.

An LLM is not deterministic.
Ask twice, you get two slightly different implementations.
Nothing guarantees that a field is not silently renamed, that an enum keeps all its values, or that a nullable property stays nullable.
For the boundary between your system and the outside world, "probably correct" is not good enough.

A code generator, on the other hand, gives the same output for the same input, every time.
That is exactly the property you want for the transport layer.

The split I find convincing:

* **Deterministic generation for the contract layer**: interfaces and DTOs, generated from the OpenAPI document, for example with [quarkus-openapi-generator](https://github.com/quarkiverse/quarkus-openapi-generator) (or `protoc` for gRPC). Never edited by hand, never edited by AI.
* **AI for everything around it**: drafting and evolving the contract, the mapping layer, the business logic, the tests.
* **A mechanical check in CI**: let SmallRye OpenAPI produce the contract from the running code, and compare it with the reviewed one using a tool such as [oasdiff](https://github.com/oasdiff/oasdiff). Any unexpected difference fails the build.

The generator removes the risk of drift where it matters, the diff catches what slips through, and AI absorbs the boilerplate that used to make design first painful.

### The takeaway

Code first was fast because it skipped a layer that a well-evolving API needs anyway.
AI makes writing that layer cheap, which removes the main argument against design first.
But AI is not a replacement for deterministic tooling: the contract stays the source of truth, generators keep the boundary exact, and AI fills in everything else.

Code first still has its place for internal endpoints where the code *is* the design.
For anything consumed by other teams or other companies, design first is now the better default.

---

_✨ This article was drafted with the assistance of an AI assistant and has been thoroughly reviewed, edited, and enriched by me to ensure accuracy and originality._
