By default, the [APIAggregator](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/api/APIAggregator.java) uses the [SimpleAPICache](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/api/caches/SimpleAPICache.java) Which is a timed based cache, after a set amount of time, an object is deemed outdated, and opon another request, it is thrown out.
You can use your own APICache implementation, or use the [AdvancedAPICache](https://github.com/Devan-Kerman/PoliticsAndJava/blob/master/src/main/java/ai/play/devtech/core/api/caches/AdvancedAPICache.java) and your own evictors or use the pre-made ones in [here](https://github.com/Devan-Kerman/PoliticsAndJava/tree/master/src/main/java/ai/play/devtech/core/api/caches/evictors)
an example use
```java
APIAggregator agg = new APIAggregator("key", new AdvancedAPICache(new MemorySizedEvictor(1024L), new SizedEvictor(5)));
```