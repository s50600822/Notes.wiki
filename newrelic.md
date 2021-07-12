```
SELECT max(value) from SpringBootSample where metricName='reactorNettyConnectionProviderTotalConnections' SINCE 1 days ago TIMESERIES 30 minutes


SELECT max(value) from SpringBootSample where metricName = 'reactorNettyConnectionProviderIdleConnections'OR metricName='reactorNettyConnectionProviderTotalConnections' SINCE 1 days ago FACET metricName TIMESERIES 5 minutes


SELECT max(value) from SpringBootSample where 
metricName = 'reactorNettyConnectionProviderIdleConnections' OR 
metricName = 'reactorNettyConnectionProviderTotalConnections' OR
metricName = 'reactorNettyConnectionProviderPendingConnections' OR
metricName = 'reactorNettyConnectionProviderActiveConnections'
SINCE 1 hours ago FACET metricName TIMESERIES 5 minutes
```
SELECT count(*) FROM SpringBootSample WHERE metricName like 'reactor%' FACET metricName SINCE 1 week ago LIMIT MAX
SELECT * FROM SpringBootSample WHERE metricName = 'reactorNettyConnectionProviderTotalConnections'  SINCE 1 week ago

SELECT * FROM SpringBootSample WHERE metricName like 'reactorNetty%' and metricType='GAUGE' SINCE 1 week ago


```
METRIC NAME
COUNT
reactorNettyConnectionProviderTotalConnections
49.9 k
reactorNettyConnectionProviderActiveConnections
49.9 k
reactorNettyConnectionProviderIdleConnections
49.9 k
reactorNettyConnectionProviderPendingConnections
49.9 k
reactorNettyHttpClientDataSent
3.8 k
reactorNettyHttpClientDataReceived
3.78 k
reactorNettyHttpClientAddressResolver
2.97 k
reactorNettyHttpClientTlsHandshakeTime
2.84 k
reactorNettyBytebufAllocatorHeapArenas
2.17 k
reactorNettyBytebufAllocatorNormalCacheSize
2.17 k
reactorNettyBytebufAllocatorDirectArenas
2.17 k
reactorNettyBytebufAllocatorThreadlocalCaches
2.17 k
```



https://docs.newrelic.com/docs/apis/rest-api-v2/basic-functions/api-overload-protection-handling-429-errors/


```
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.buffer.memory.used
jvm.buffer.memory.used
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.states
2021-07-12 04:50:04.940 DEBUG 67722 --- [ctor-http-nio-6] r.netty.transport.TransportConnector     : [id:7a26348a] Connecting to [dev-2155582.okta.com/44.234.52.12:443].
2021-07-12 04:50:04.940 DEBUG 67722 --- [ctor-http-nio-8] r.netty.transport.TransportConnector     : [id:e36e3d47] Connecting to [dev-2155582.okta.com/44.234.52.12:443].
2021-07-12 04:50:04.940 DEBUG 67722 --- [ctor-http-nio-7] r.netty.transport.TransportConnector     : [id:1892f5f8] Connecting to [dev-2155582.okta.com/44.234.52.12:443].
jvm.threads.states
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.committed
jvm.memory.committed
class io.micrometer.core.instrument.MeterRegistry$1 ---> process.uptime
process.uptime
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.used
jvm.memory.used
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.states
jvm.threads.states
class io.micrometer.core.instrument.step.StepTimer ---> jvm.gc.pause
jvm.gc.pause
class io.micrometer.core.instrument.step.StepDistributionSummary ---> reactor.netty.http.client.data.received
reactor.netty.http.client.data.received
class io.micrometer.core.instrument.internal.DefaultGauge ---> system.load.average.1m
system.load.average.1m
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.connection.provider.total.connections
reactor.netty.connection.provider.total.connections
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.committed
jvm.memory.committed
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.used
jvm.memory.used
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.committed
jvm.memory.committed
class io.micrometer.core.instrument.step.StepCounter ---> logback.events
logback.events
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.bytebuf.allocator.used.direct.memory
reactor.netty.bytebuf.allocator.used.direct.memory
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.max
jvm.memory.max
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.bytebuf.allocator.small.cache.size
reactor.netty.bytebuf.allocator.small.cache.size
class io.micrometer.core.instrument.step.StepTimer ---> reactor.netty.http.client.address.resolver
reactor.netty.http.client.address.resolver
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.buffer.total.capacity
jvm.buffer.total.capacity
class io.micrometer.core.instrument.step.StepTimer ---> jvm.gc.pause
jvm.gc.pause
class io.micrometer.core.instrument.internal.DefaultGauge ---> system.cpu.usage
system.cpu.usage
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.live
jvm.threads.live
class io.micrometer.core.instrument.step.StepFunctionCounter ---> jvm.classes.unloaded
jvm.classes.unloaded
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.committed
jvm.memory.committed
class io.micrometer.core.instrument.step.StepTimer ---> reactor.netty.http.client.tls.handshake.time
reactor.netty.http.client.tls.handshake.time
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.used
jvm.memory.used
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.classes.loaded
jvm.classes.loaded
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.peak
jvm.threads.peak
class io.micrometer.core.instrument.step.StepDistributionSummary ---> reactor.netty.http.client.data.sent
reactor.netty.http.client.data.sent
class io.micrometer.core.instrument.step.StepTimer ---> reactor.netty.http.client.connect.time
reactor.netty.http.client.connect.time
class io.micrometer.core.instrument.step.StepTimer ---> http.client.requests
http.client.requests
class io.micrometer.core.instrument.step.StepCounter ---> logback.events
logback.events
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.used
jvm.memory.used
class io.micrometer.core.instrument.step.StepDistributionSummary ---> reactor.netty.http.client.data.received
reactor.netty.http.client.data.received
class io.micrometer.core.instrument.step.StepCounter ---> logback.events
logback.events
class io.micrometer.core.instrument.step.StepCounter ---> jvm.gc.memory.promoted
jvm.gc.memory.promoted
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.max
jvm.memory.max
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.states
jvm.threads.states
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.max
jvm.memory.max
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.buffer.count
jvm.buffer.count
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.max
jvm.memory.max
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.bytebuf.allocator.normal.cache.size
reactor.netty.bytebuf.allocator.normal.cache.size
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.used
jvm.memory.used
class io.micrometer.core.instrument.step.StepCounter ---> jvm.gc.memory.allocated
jvm.gc.memory.allocated
class io.micrometer.core.instrument.step.StepCounter ---> logback.events
logback.events
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.buffer.total.capacity
jvm.buffer.total.capacity
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.gc.max.data.size
jvm.gc.max.data.size
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.bytebuf.allocator.heap.arenas
reactor.netty.bytebuf.allocator.heap.arenas
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.bytebuf.allocator.direct.arenas
reactor.netty.bytebuf.allocator.direct.arenas
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.connection.provider.active.connections
reactor.netty.connection.provider.active.connections
class io.micrometer.core.instrument.internal.DefaultGauge ---> system.cpu.count
system.cpu.count
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.connection.provider.idle.connections
reactor.netty.connection.provider.idle.connections
class io.micrometer.core.instrument.MeterRegistry$1 ---> process.start.time
process.start.time
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.buffer.count
jvm.buffer.count
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.buffer.memory.used
jvm.buffer.memory.used
class io.micrometer.core.instrument.step.StepTimer ---> reactor.netty.http.client.response.time
reactor.netty.http.client.response.time
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.used
jvm.memory.used
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.connection.provider.pending.connections
reactor.netty.connection.provider.pending.connections
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.committed
jvm.memory.committed
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.daemon
jvm.threads.daemon
class io.micrometer.core.instrument.internal.DefaultGauge ---> process.files.max
process.files.max
class io.micrometer.core.instrument.step.StepTimer ---> reactor.netty.http.client.data.received.time
reactor.netty.http.client.data.received.time
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.states
jvm.threads.states
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.bytebuf.allocator.threadlocal.caches
reactor.netty.bytebuf.allocator.threadlocal.caches
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.states
jvm.threads.states
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.committed
jvm.memory.committed
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.max
jvm.memory.max
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.threads.states
jvm.threads.states
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.memory.max
jvm.memory.max
class io.micrometer.core.instrument.step.StepTimer ---> reactor.netty.http.client.data.sent.time
reactor.netty.http.client.data.sent.time
class io.micrometer.core.instrument.internal.DefaultGauge ---> process.files.open
process.files.open
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.bytebuf.allocator.chunk.size
reactor.netty.bytebuf.allocator.chunk.size
class io.micrometer.core.instrument.internal.DefaultGauge ---> jvm.gc.live.data.size
jvm.gc.live.data.size
class io.micrometer.core.instrument.step.StepCounter ---> logback.events
logback.events
class io.micrometer.core.instrument.step.StepDistributionSummary ---> reactor.netty.http.client.data.sent
reactor.netty.http.client.data.sent
class io.micrometer.core.instrument.internal.DefaultGauge ---> reactor.netty.bytebuf.allocator.used.heap.memory
reactor.netty.bytebuf.allocator.used.heap.memory
class io.micrometer.core.instrument.internal.DefaultGauge ---> process.cpu.usage
process.cpu.usage

```