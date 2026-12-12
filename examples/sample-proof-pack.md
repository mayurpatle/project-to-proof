# Proof pack: Orders (sample)

> Made from a tiny, deliberately flawed sample project. The user is "Dev One", it is a personal project, and the target is a junior backend role. Nothing was built or run.

## 1. Project in 30 seconds
Orders is a small Spring Boot API for placing orders and listing a customer's orders. Placing an order reserves stock and saves the order in one transactional method. I wrote the API, the order-loading change and the transaction handling, and a teammate added caching.

## 2. Resume bullets
Only two points are strong enough, so there are two bullets.

> Changed order listing to load each order's items in the same repository query, using a JPA entity graph. [ASK: what problem did you see, and did you measure it?]

Proof: `src/main/java/demo/orders/OrderRepository.java:8`, `085c1e9` · Ownership: git author

> Made stock reservation and order saving share one transaction, and added a unit test for the order of the two steps.

Proof: `src/main/java/demo/orders/OrderService.java:23`, `src/test/java/demo/orders/OrderServiceTest.java:8`, `168d737` · Ownership: git author

## 3. Interview stories

**Keeping stock and orders consistent**
- **Situation:** Placing an order reserves stock, then saves the order (`OrderService.java:25`, `OrderService.java:26`). Without a shared transaction, a failed save could leave stock reserved.
- **Task:** [ASK: did this really fail, or did you spot the risk?]
- **Action:** I put `@Transactional` on `place` and wrote a Mockito test that checks stock is reserved before the order is saved (`168d737`).
- **Result:** Both steps now run in one transaction. The test checks call order, not rollback. [ASK: did you ever test a failed save?]

## 4. Questions they will ask
1. **What problem does `@EntityGraph` solve here?** It loads `items` with the orders instead of one extra query per order when items are lazy (`OrderRepository.java:8`). *Follow-up:* what happens if you add paging?
2. **Why is `place` transactional?** Two writes must succeed or fail together (`OrderService.java:23`). *Follow-up:* which exceptions roll back by default?
3. **Does your test prove it is atomic?** No. It uses mocks, so no real transaction runs (`OrderServiceTest.java:10`). *Follow-up:* how would you test it?
4. **What if two people buy the last item?** The transaction alone may not prevent overselling. It depends on how `reserve` works, and that code is not in the repo. *Follow-up:* optimistic or pessimistic locking?
5. **When does the order cache go stale?** `forCustomer` is cached (`OrderService.java:18`), and `place` does not clear it. *Follow-up:* where would you evict?
6. **Is caching switched on?** There is no `@EnableCaching` in the repo. *Follow-up:* how would you notice?
7. **Why accept and return the entity directly?** The controller does both (`OrderController.java:14`, `OrderController.java:17`). *Follow-up:* what could a client set that it should not?
8. **Where is input checked?** There is no `@Valid` on the request body (`OrderController.java:17`). *Follow-up:* what happens with a negative quantity?

## 5. Weak spots
- **The test is unlikely to compile as committed.** `pom.xml` has no test dependency, and the `Order` and `StockRepository` classes are missing from the repo. Fix this before sharing the project.
- **The cache can return old orders.** Nothing evicts it after `place`. A teammate added it, so say that, then explain the fix.
- **Entities are exposed and not validated.** Say you would add request and response DTOs with validation.

## 6. LinkedIn post
A passing test can check the wrong thing.

In my order API, placing an order does two things: reserve stock, then save the order. If the save fails, the stock should not stay reserved. So I put both steps in one transaction.

I also wrote a test. It checks that stock is reserved before the order is saved.

Looking at it again, that test says nothing about rollback. It uses mocks, so no database and no real transaction are involved. I could delete `@Transactional` and the test would not notice.

The test is still useful, because it protects the order of the steps. It just does not prove the two steps succeed or fail together.

That would take an integration test that makes the save fail, then checks that the stock went back.

A useful question for any test: if I removed the line it is meant to protect, would it fail?

How do you test rollback in your projects?

## 7. Claims left out
- **"Improved performance by 80%"** (`README.md:2`): there is no benchmark in the repo.
- **"Added caching"** (`3898c6d`): this is Dev Two's commit.
- **"Fully tested"** (`168d737` message): there is one test method, and it was not run.
