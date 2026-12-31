---
title: What would a programming language look like if we designed it for AI?
description: How many of the decisions we've made over the years around programming language design would we make again today?
date: 2026-12-31
original:
---

I came across [Blood](https://github.com/anomalyco/blood) recently, a new programming language from Anomaly, the company behind OpenCode.

Having spent a bit of time looking into it with AI, it turns out there are quite a few people developing programming languages with the express aim of making it easier for AI to write software.

## Who are we designing programming languages for?

Much of the evolution of programming languages has been about making life easier for developers. Abstracting away some of the complexities of the underlying hardware, making code easier to read and maintain, reducing the amount of boilerplate we have to write, managing memory for us etc.

Take garbage collection as an example.

We've been quite happy in a number of languages to accept some additional memory consumption and runtime overhead in return for developers largely being able to forget about memory management.

Rust takes a different approach. It places considerably more responsibility on the developer to think about ownership and the lifetime of data, with the compiler checking that they've got it right. There's a learning curve associated with that and it can be quite frustrating at times, particularly when you're first getting to grips with it.

If an AI agent is writing the majority of the code, how much of that friction do we still care about??

There's obviously still a cost associated with the agent getting it wrong, going back to the compiler and having another go. We're also likely to want to understand what it's written at some point.

But the balance of those trade-offs probably changes quite considerably.

## Blood

Blood's quite an interesting example of this.

It's a general-purpose language which compiles to native code and WebAssembly, has compile-time memory management, no garbage collector and doesn't require explicit lifetime annotations.

There's quite a bit of Rust in there from a syntax perspective, along with some ideas that'll be familiar to anyone who's used Effect in TypeScript.

One of the things they've spent a considerable amount of time on is the speed of the feedback loop.

[They report](https://github.com/anomalyco/blood#readme) being able to check a single line change to a compiler function in their own 3.6 million line codebase in around 200ms. The test runner can also work out which tests couldn't have been affected by a change and skip them.

If you're working with coding agents you'll likely have sat watching one repeatedly make a change, compile, run some tests, read the output, make another change and go round again.

Even relatively small improvements to the time that takes are going to add up quite quickly, particularly if you've got a number of agents working in parallel.

Blood also has refinement types, which allow you to put constraints on the values a type can hold.

```blood
type Month = u8 where self >= 1 && self <= 12
```

So if an agent writes some code that passes 13 into a function expecting a month, the compiler can tell it immediately that it's got it wrong. For values coming from an external source there's a corresponding runtime check.

You can achieve much the same thing in a number of existing languages with a bit of additional code. Having a conventional way of expressing it in the language itself means an agent can reasonably expect to encounter the same pattern wherever it's working.

There's a similar approach to dependency injection. Functions declare the services they depend on and you can substitute implementations of those services when testing. Filesystems, clocks, network access and the like.

It's very early days though. The authors are quite open about there being [gaps in the ownership checker](https://github.com/anomalyco/blood/blob/dev/.github/SECURITY.md) which currently allow some unsafe programs to compile. There's also no commitment to backwards compatibility before 1.0.

## What else is out there?

I was quite surprised by the number of other languages being developed in this space, and how differently they're approaching it.

These are a few of the ones that came up.

<div class="comparison" role="region" aria-label="Programming language comparison" tabindex="0" markdown="1">

| Language | What's interesting about it | Potential downsides |
|---|---|---|
| [Blood](https://github.com/anomalyco/blood) | Native performance, fast compiler feedback, ownership and integrated testing | Very early in its development, with some known memory safety issues |
| [MoonBit](https://www.moonbitlang.com/) | An AI-native development toolchain with support for native code, JavaScript and WebAssembly | Still a relatively small ecosystem compared with the more established languages |
| [AILANG](https://github.com/sunholo-data/ailang) | Purely functional, with explicit side effects and support for formal verification | Quite a departure from how a lot of developers are used to writing software |
| [Kōdo](https://github.com/rfunix/kodo) | Tracks AI authorship, confidence and human review, with the compiler able to enforce review policies | Relies in part on how accurately an agent can assess its own work |
| [Quodlang](https://github.com/quod-lang/quodlang) | Uses a theorem prover to check implementations against contracts and generates Python, C# and Rust | Someone still has to get the contracts right, and proving them can be quite involved |
| [Promise](https://github.com/promise-language/promise) | Makes ownership, mutability and error handling explicit to reduce ambiguity for agents | Some fairly unfamiliar syntax and a young compiler |
| [Fluxon](https://github.com/fluxon-lang/fluxon) | Designed to minimise token usage and the number of ways an agent can express the same thing | Currently interpreted, and some of the benefits for agents may come at the expense of human readability |
| [Intent](https://github.com/lhaig/intent) | Contract-first development with multiple compilation targets | Another layer to understand when something goes wrong in the generated application |

</div>

Some of these are fairly experimental projects. I've been looking at what they're trying to achieve and how they're going about it. I've not tried building anything substantial in them.

## How much choice do we actually want?

There's an interesting assumption behind a few of these languages that giving a developer lots of different ways of achieving the same thing is potentially quite unhelpful when that developer is an AI.

Think about the amount of time we've spent agreeing coding standards, project structures, preferred libraries, approaches to error handling etc. Then writing that all down in README files, contributing guides and more recently AGENTS.md and CLAUDE.md files.

Quite a bit of what we're doing with coding agents at the moment is providing additional context to narrow down the choices available to them.

If there's only one conventional way of doing something in a language, how much of that context do we still need to provide?

There's a cost to all of this context. It uses tokens, takes up space in the context window and gives the agent more instructions to reconcile with whatever else it's been asked to do.

Equally, there's a fairly obvious advantage to using a language like Python or TypeScript given how much code the models have already seen written in those languages.

I'd be interested to see how much of that advantage you can offset through the design of a language and its tooling.

## What are we going to be reviewing?

[Quodlang](https://github.com/quod-lang/quodlang) is probably worth a look in its own right.

The idea is that you describe what a piece of code should do through a contract and use a theorem prover to establish whether the implementation satisfies that contract.

As a fairly trivial example, imagine we're making a change to the way we calculate refunds.

We might specify that a refund can never be negative, that it can't exceed the amount originally paid and that the total of any previous refunds plus the new one can't exceed that amount either.

An agent writes the implementation and we can check whether those conditions hold across the range of inputs the contract allows.

Now imagine we've subsequently agreed that under certain circumstances we'll also refund the original delivery charge.

Depending on how we've defined the amount originally paid, we may well have just invalidated one of our original assumptions.

Someone needs to make a decision about that. There's every possibility the original implementation was doing exactly what we'd asked it to do.

I wonder how much of our time in future we'll spend reviewing changes to those contracts. Particularly if the tooling can show us which existing behaviours would change as a result of a proposed amendment.

There's something quite appealing about being able to have that conversation with someone who understands the business rules but wouldn't ordinarily get involved in a code review.

There's also a fairly obvious problem if we ask the same agent to interpret an ambiguous requirement, write the contract, implement it and verify that the two agree.

## Do we even need a new language?

Quite a few of the ideas being explored here have been around for years. Design by contract, formal verification, property-based testing, effect systems, ownership etc.

Some have had fairly limited adoption in mainstream application development, presumably in part because of the additional effort involved in using them.

AI potentially changes the economics of that.

If writing and maintaining a formal specification for a piece of business logic previously took considerably longer than writing the implementation, it was likely quite difficult to justify for a lot of applications.

If an agent can do much of that work, perhaps we'll revisit some of those decisions.

The other option of course is that the languages we're already using adopt some of these ideas, or we build the tooling around them. Quodlang being able to generate Rust, Python and C# is quite interesting in that respect. You could potentially apply that approach to a relatively small part of an existing application.

I quite like the direction this is heading in. We've spent a lot of time over the last few years looking at how we can improve the models and the agents that work with our existing development tools. It seems fairly reasonable to look at what we'd change about those tools given who's now using them.

How far do we take that though?

If we get to the point where we're rarely writing the implementation ourselves, how important is it that the underlying language is one we'd choose to write by hand?

And how much does that answer change at 3am when something's gone wrong in production and we're trying to work out why??

Keen to hear people's thoughts.
