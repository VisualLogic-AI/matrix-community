# 189 science problems: a model from scratch vs. a stored program

We took 189 science and engineering problems and stored a solution to each one as a small runnable program. When the same kind of problem comes back, we run the program and no model is called. Then we timed it against a current general-purpose AI model solving each problem from scratch, on 3 fresh inputs per problem:

- **Model from scratch:** median 4 minutes.
- **Stored program:** median 1.8 seconds.
- **Median speedup per problem:** about 158x.
- **Correctness:** the stored programs got all 189 right. The model got 8 wrong. It solved the other 181 too, but took from 1 minute to over an hour.

So the gain is mostly speed, not intelligence. We call it compute storage: do the hard part once, keep it, reuse it.

![Time to solve the same problem: from scratch vs. a stored program](chart-en.png)

## Four of the problems

**What is the smallest compare-exchange network for the median of 25 values?** You meet this in 5x5 median filters, on FPGAs and in SIMD code. Devillard's classic 1998 version uses 99 compare-exchanges. Ours, found by search beforehand, uses 91. Every run re-checks it on all 2^25 zero-one inputs, then prints C code you can paste. From scratch: 57 minutes, and wrong. Stored: 0.5 s.

**How do 16 people play doubles so that every pair partners exactly once and meets as opponents exactly twice?** It takes 15 rounds on 4 courts, with court time shared as evenly as possible. From scratch: 20 minutes. Stored: 0.2 s.

**What is the fewest marks a 138 cm ruler needs to measure every whole length from 1 to 138?** Twenty, counting both ends. Sparse antenna arrays pose the same problem. From scratch: 4 minutes. Stored: 0.1 s.

**When is the next total solar eclipse visible from Beijing?** 2 September 2035, with about a minute and a half of totality. From scratch: 4 minutes. Stored: 0.4 s.

## Is this a fair comparison?

Not entirely, and here is why:

- Some of the search was done ahead of time, and that time is not in the 1.8 seconds. That is the point of storing it, in the way a lookup table beats recomputing.
- The problems were selected. To get in, a program had to be right on all 3 inputs and at least 5x faster, and the model had to be wrong or need more than 60 seconds. If a model answers in a few seconds, there is nothing worth storing.
- Many answers are the best known, not proven optimal. The programs say so.
- Coverage is uneven. Life sciences has 4 problems; coding and communications have 1 each.
- A different model or prompt would give different times.

## When is storing worth it?

In our experience, when the same kind of question keeps coming back, when you need the answer immediately, or when the device running it has no model at all. For a one-off question, just ask the model.

A lot of AI usage today is repeated reasoning: the same report, the same approval flow, the same admin panel, thought through from zero each time. Working out which parts repeat is often more useful than switching to a bigger model.

## What you can try today

The 189 programs are still internal and not open to users yet. These are the test results.

What you can try is Matrix Factory, which applies the same idea to business apps: type one sentence and it assembles an app from existing modules. For "build an inventory management system" the server took 5.91 seconds (8.89 with the network round trip) and produced 30 files, with no model calls for the first version. Later changes to your own rules do use AI and do cost tokens, and you should review and test anything before you ship it.

Try it: https://matrix.hicode.com/?view=factory&utm_source=github&utm_medium=article&utm_campaign=compute_storage

What do you keep recomputing, or re-asking a model, that should have been stored long ago? Leave it in the comments and we will add a few to the next round.

---

*Disclosure: We are the team that builds Matrix, the product mentioned here. This article was drafted with AI assistance. The timings are from our own internal tests in December 2026.*
