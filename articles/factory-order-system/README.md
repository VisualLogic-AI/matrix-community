# An order system in 9.6 seconds and 0 tokens. Does the order survive a refresh?

The part of a demo video people trust least is the "one moment please" that gets cut. So we left the wait in, at normal speed.

The request was one sentence (typed in Chinese, translated here):

> Customer and order management system. Customers, orders, products, order lines.

We pressed Assemble in Matrix Factory and let the stopwatch run. **9.6 seconds later the first version was there: 40 source files, no errors in the code check, 0 tokens used.**

![Four frames from the real-time recording: waiting, result, entering an order, order details after a refresh](https://raw.githubusercontent.com/VisualLogic-AI/matrix-community/main/articles/factory-order-system/steps-en.png)

Watch the 37-second recording: https://github.com/VisualLogic-AI/matrix-community/blob/main/articles/factory-order-system/factory-order-en.mp4

## Fast is not the same as working

The result screen itself says the app still has to be run and tested. So we deployed it locally and used it:

1. Add a customer, save, refresh the page, search for it. Still there.
2. Add a product, an osmanthus latte at 28 yuan.
3. Record a 56 yuan order for that customer, status "awaiting pickup".
4. Refresh and open the order again. Customer, amount and status all match.

It is not a clickable mockup. The data was stored.

## Why 0 tokens?

Because no AI model was called for this step. Most of an order, customer or inventory system has been built and checked many times before. Factory picks existing modules, combines them, and checks the generated project. Having a model write create, read, update and delete screens from zero every time costs time and money.

Where a model earns its cost is your own rules, such as "list anything under 10 units, biggest shortage first". Those changes do go to an AI model, and they do use tokens.

## Three more systems

| One-sentence request | Server time | With network round trip | Source files | Model calls |
|---|---|---|---|---|
| Inventory | 5.91 s | 8.89 s | 30 | 0 |
| Support tickets | 5.93 s | 8.40 s | 30 | 0 |
| Sales pipeline | 9.07 s | 11.76 s | 37 | 0 |

## What these numbers do not say

- 9.6 seconds is the time to generate the first version. It excludes deployment and testing, and the video marks where deployment was cut.
- 0 tokens covers that first version only.
- Each request was timed once. Network and load will change the result.
- The demo uses sample data and a Chinese interface. Permissions, concurrency and backups still need your own review before production.
- It suits business apps with a familiar structure. Unusual interactions or algorithms still need an AI model and a person.

Try a sentence of your own: https://matrix.hicode.com/?view=factory&utm_source=github&utm_medium=article&utm_campaign=factory_order

If you had one refresh to test a generated app, what would you check first?

---

*Disclosure: We are the team that builds Matrix, the product mentioned here. This article was drafted with AI assistance. The timings are from our own tests in December 2026.*
