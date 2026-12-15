---
title: "Server-side rendering: how to guarantee a complete API"
---

## Server-side rendering: how to guarantee a complete API

A complete API is the guarantee that the backend can be used without its frontend.
Whatever a person can do by clicking in the UI, a script, a CLI tool, a CI job or a middleware can do as well.
For an application that lives in a larger system, this is not a nice-to-have: it is what makes it automatable.

In this post I assume that the API itself is well designed (REST, gRPC, GraphQL, the choice does not matter here).
The question is a different one: how do you make sure it is *complete*, and stays complete?

### With a single page application, you get it for free

With a single page application (SPA), the UI runs in the browser and has no other way to reach the backend than the API.
Every list, every filter, every button goes through an API call.

![A single page application is one API client among others](/images/2026-12-13-ssr-spa.svg)

The UI is just one client among others.
If something can be done in the UI, it can be done from an integration, because the UI had to use the same API to do it.
Completeness is not a matter of discipline, it is a consequence of the architecture.

### With server-side rendering, you don't

Server-side rendering (SSR) is back in fashion, for good reasons: fast first page, little JavaScript, simple deployment.
With frameworks like Quarkus with Qute and Renarde, Spring with Thymeleaf, Rails, Django or Laravel, the code that builds the HTML runs inside the backend.

And that is the problem.
The code creating the pages *can* access everything: the database, the repositories, the internal services.
Nothing forces it to go through the API.
Remember the PHP applications of the 90s, with SQL queries in the middle of the HTML?
Modern frameworks are much cleaner, but the shortcut is still one import away.

![With server-side rendering, the pages reach the data directly, next to an API that is written separately](/images/2026-12-13-ssr-classic.svg)

The write side has the same issue.
The endpoints an SSR application needs are the ones that receive HTML forms: a form-encoded body, a redirect after the post, an HTML error page.
They work for a browser, but they are not an API that an integration wants to call.

So the API is written next to the UI, as a separate feature.
On day one, both show the same things.
Then a column is added to a page because a user asked for it, and nobody adds it to the API because nobody asked.
A filter is written in the page controller, then a second time, slightly differently, in the API.
Six months later, the honest answer to "can I do this from the API?" is "partly, look at the UI".

### Option 1: a common service layer

The classic answer is layering.
The API layer and the SSR layer are two thin layers on top of a common service layer, and neither of them touches the database directly.

![Option 1: the API layer and the SSR layer both call a common service layer](/images/2026-12-13-ssr-service-layer.svg)

This already helps a lot: the business logic is written once, and the pages cannot drift into "SQL in the template" any more.

But it does not guarantee a complete API.
The service layer is complete, the API layer on top of it does not have to be.
The mapping to transport objects, the filters exposed as parameters, the pagination, the error handling: all of this is written twice, once for the pages and once for the API.
A new feature can still be wired to the pages only.
It is better, but completeness is still a matter of discipline.

### Option 2: the SSR layer is a client of the API layer

The stronger answer is to remove the choice: **the SSR layer may only call the API layer.**
Not the service layer, not the repositories: the same API layer an external client calls.

![Option 2: the SSR layer calls the API layer from inside the application, without network](/images/2026-12-13-ssr-api-client.svg)

Because both layers live in the same application, this call does not need HTTP.
The page controller calls the API implementation directly, as a method call: no network, no serialization, no client stub.
In most frameworks, an API resource or a gRPC service is a managed bean like any other, so it can be injected where the pages need it.

Now the SSR layer is in the same position as the SPA: it is one client of the API among others.
If a page shows something, the API returns it.
If a page needs a new column, the API gets a new field, reviewed like any other API change.
Completeness is back to being a consequence of the architecture.

### What option 2 forces you to do

The rule has consequences, and most of them are good ones, because they come early, when they are cheap:

* **Every page starts in the contract.** A new screen or a new column is an API change first. The API grows at the speed of the real needs of the UI.
* **Pagination from the first day.** An in-process call has no size limit, but a client over the network has one. Lists that can grow have to be paged in the API, and since the pages use the same paging, it is tested every time someone clicks "next".
* **Domain values, not UI values.** The API returns ids, statuses and timestamps; the pages build their own links and labels. Otherwise the rule produces a "backend for this frontend", not an API.
* **The documentation of the API is the documentation of the pages.** One place to explain what a value means, for the UI developer and for the integrator.
* **Authorization in one place.** It belongs on the API implementation, not in the transport. Watch out: an in-process call skips what is attached to the HTTP or gRPC transport (filters, interceptors), so checks have to live where both paths go through.

And a few things stay outside of the rule:

* **File downloads and streaming stay plain HTTP.** Their URLs are often linked from outside anyway.
* **Only what the UI needs.** The API is not designed "in case"; a call is added when a page or a known integration needs it.
* **Write actions follow the same rule.** The HTML form posts to the page controller, which calls the API. If an action exists only in the UI for a while, it is a known gap, not an accident.

The cost is the mapping between the domain and the transport objects of the API, even for pages that never leave the server.
In my experience, this is small compared to the database queries, and it is work a real API needs anyway.

### The takeaway

With a single page application, the API is complete because the UI cannot cheat.
With server-side rendering, the UI can cheat, so you have to take the possibility away.

A common service layer is a good start, but it only shares the logic.
Making the SSR layer a client of the API layer, called from inside the application without HTTP, shares the contract as well.
It works the same with REST and gRPC, and I would expect it to work with GraphQL too.

---

_✨ This article was drafted with the assistance of an AI assistant and has been thoroughly reviewed, edited, and enriched by me to ensure accuracy and originality._
