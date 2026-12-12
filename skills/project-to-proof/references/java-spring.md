# Java and Spring Boot guide

Search for these, then open the code. An annotation shows intent, not that the feature works. Check that it is switched on (for example `@EnableCaching` or `@EnableAsync`), that its dependency is in the build file, and that the classes it needs are in the repo.

| Area | Look for | Worth claiming when | Likely questions |
|---|---|---|---|
| Data access | `@EntityGraph`, `join fetch`, `@Query`, `Pageable`, `@BatchSize` | A diff shows a query problem being fixed | What is N+1? Why not EAGER? What happens with a fetch join plus paging? |
| Transactions | `@Transactional`, propagation, isolation, `@Version` | Several writes must succeed together, or a conflict is handled | Why does self-invocation skip the proxy? Which exceptions roll back by default? |
| Concurrency | `@Async`, `CompletableFuture`, executors, locks, virtual threads | There is a bounded pool, or a race condition was fixed | What if the queue is full? How did you test it? |
| Caching | `@Cacheable`, `@CacheEvict`, Redis, Caffeine | There is an expiry or eviction plan | When is the data stale? What if the cache is down? |
| Messaging | `@KafkaListener`, `@RabbitListener`, outbox tables | Retries, duplicates or ordering are handled | At-least-once or exactly-once? What happens to a bad message? |
| Security | `SecurityFilterChain`, JWT filters, `@PreAuthorize`, `PasswordEncoder` | Access rules are more than login | How do you revoke a JWT? Why turn CSRF off? |
| API design | `@RestControllerAdvice`, `@Valid`, DTOs, idempotency keys | Errors and validation are consistent | Why not return entities? PUT or PATCH? |
| Schema | Flyway or Liquibase files, indexes, constraints | A migration or index solves a stated problem | How would you change this table with no downtime? |
| Testing | JUnit, Mockito, Testcontainers, `@DataJpaTest`, `@WebMvcTest` | Tests cover failure cases | Why mock here? What does H2 hide compared with the real database? |
| Operations | Actuator, Micrometer, Dockerfile, CI files | It is configured for a purpose | How would you know it is failing? |

## Explanations that projects often get wrong

- "An atomic SQL `UPDATE` is lock-free." PostgreSQL and MySQL InnoDB lock the row until the transaction ends. The benefit is no gap between check and write.
- "`@Transactional` prevents lost updates." Not at the usual default isolation levels when code reads, changes and saves a value.
- "The exception was caught, so the transaction is fine." If an inner `@Transactional` method joined the outer transaction and threw a runtime exception, the shared transaction is already marked for rollback.
- "The consumer is idempotent." A unique constraint prevents a second row, but may still cause an error and retries. Look for an explicit check.
- "The outbox gives exactly-once delivery." It is at-least-once. Check whether the relay uses one transaction per row or per batch.

## Common weak spots

- Field injection with `@Autowired`
- Entities returned straight from controllers
- `ddl-auto=update` outside local development
- `@Transactional` on private methods or on methods called from the same class
- Catching `Exception` and carrying on
- Unbounded `findAll()`
- `open-in-view` left on, which hides lazy loading
- Tests that only check that the context loads

Check the Java and Spring Boot versions in `pom.xml` or `build.gradle` before writing answers, because defaults and APIs differ between versions.
