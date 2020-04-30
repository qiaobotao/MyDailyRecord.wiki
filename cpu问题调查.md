# CPU标高问题

## 1、信息

```base
时间：2020-04-23 10:42
机器：11.17.190.34
```

## 2、机器信息

![1587609956015](C:\Users\zhaoguangfu\AppData\Roaming\Typora\typora-user-images\1587609956015.png)

## 3、线程信息

### 647340

```java
"consumer_bl_fed_js_bill_jmq911_1587549556734" daemon prio=10 tid=0x00007f03a400e000 nid=0x9e0ac waiting on condition [0x00007f02173f1000]
   java.lang.Thread.State: WAITING (parking)
	at sun.misc.Unsafe.park(Native Method)
	- parking to wait for  <0x00000007f0f75ba0> (a org.elasticsearch.common.util.concurrent.BaseFuture$Sync)
	at java.util.concurrent.locks.LockSupport.park(LockSupport.java:186)
	at java.util.concurrent.locks.AbstractQueuedSynchronizer.parkAndCheckInterrupt(AbstractQueuedSynchronizer.java:834)
	at java.util.concurrent.locks.AbstractQueuedSynchronizer.doAcquireSharedInterruptibly(AbstractQueuedSynchronizer.java:994)
	at java.util.concurrent.locks.AbstractQueuedSynchronizer.acquireSharedInterruptibly(AbstractQueuedSynchronizer.java:1303)
	at org.elasticsearch.common.util.concurrent.BaseFuture$Sync.get(BaseFuture.java:280)
	at org.elasticsearch.common.util.concurrent.BaseFuture.get(BaseFuture.java:120)
	at org.elasticsearch.action.support.AdapterActionFuture.actionGet(AdapterActionFuture.java:42)
	at com.jd.kc.es.support.service.impl.EsServiceImpl.queryMappingList(EsServiceImpl.java:230)
	at com.jd.blink.datacenter.app.query.soa.service.impl.BlinkMappingServiceImpl.findsBlinkMappingBySort(BlinkMappingServiceImpl.java:80)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.selectAndSuppledBillInfo(IDataCenterQueryLiquidateServiceImpl.java:296)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.getBlinkBillExcelPage(IDataCenterQueryLiquidateServiceImpl.java:997)
	at com.jd.blink.admin.console.service.fed.export.bill.service.IBlinkBillExportFlowServiceImpl.queryDataList(IBlinkBillExportFlowServiceImpl.java:74)
	at com.jd.blink.fed.sdk.BlinkExportExecutorService.execute(BlinkExportExecutorService.java:34)
	at com.jd.blink.admin.console.service.fed.export.bill.jmq.BlinkBillFedExportConsumer.onMessage(BlinkBillFedExportConsumer.java:49)
	at com.jd.kc.mq.support.listener.AbstractMessageListener.onMessage(AbstractMessageListener.java:48)
	at com.jd.jmq.client.consumer.TopicConsumer$1.call(TopicConsumer.java:846)
	at com.jd.jmq.client.consumer.TopicConsumer$1.call(TopicConsumer.java:802)
	at com.jd.jmq.client.consumer.ConsumerRetryLoop.execute(ConsumerRetryLoop.java:33)
	at com.jd.jmq.client.consumer.TopicConsumer.dispatchMessages(TopicConsumer.java:802)
	at com.jd.jmq.client.consumer.TopicConsumer$TopicMessageDispatcher.dispatch(TopicConsumer.java:975)
	at com.jd.jmq.client.consumer.GroupConsumer.pull(GroupConsumer.java:348)
	at com.jd.jmq.client.consumer.GroupConsumer$QueueConsumer.run(GroupConsumer.java:592)
	at java.lang.Thread.run(Thread.java:745)
```

### 325091

```java
"consumer_bl_fed_js_bill_jmq828_1587609332587" daemon prio=10 tid=0x00007f03a4024800 nid=0x4f5e3 runnable [0x00007f011b6b4000]
   java.lang.Thread.State: RUNNABLE
	at java.lang.Class.getInterfaces(Native Method)
	at java.beans.Introspector.internalFindMethod(Introspector.java:1344)
	at java.beans.Introspector.findMethod(Introspector.java:1381)
	at java.beans.PropertyDescriptor.<init>(PropertyDescriptor.java:116)
	at java.beans.PropertyDescriptor.<init>(PropertyDescriptor.java:70)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:118)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:125)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:105)
	at com.jd.kc.es.support.domain.EsContext.<init>(EsContext.java:29)
	at com.jd.kc.es.support.service.impl.EsServiceImpl.queryMappingList(EsServiceImpl.java:254)
	at com.jd.blink.datacenter.app.query.soa.service.impl.BlinkMappingServiceImpl.getInvoiceInfoByBusinessCode(BlinkMappingServiceImpl.java:372)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.selectAndSuppledBillInfo(IDataCenterQueryLiquidateServiceImpl.java:320)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.getBlinkBillExcelPage(IDataCenterQueryLiquidateServiceImpl.java:997)
	at com.jd.blink.admin.console.service.fed.export.bill.service.IBlinkBillExportFlowServiceImpl.queryDataList(IBlinkBillExportFlowServiceImpl.java:74)
	at com.jd.blink.fed.sdk.BlinkExportExecutorService.execute(BlinkExportExecutorService.java:34)
	at com.jd.blink.admin.console.service.fed.export.bill.jmq.BlinkBillFedExportConsumer.onMessage(BlinkBillFedExportConsumer.java:49)
	at com.jd.kc.mq.support.listener.AbstractMessageListener.onMessage(AbstractMessageListener.java:48)
	at com.jd.jmq.client.consumer.TopicConsumer$1.call(TopicConsumer.java:846)
	at com.jd.jmq.client.consumer.TopicConsumer$1.call(TopicConsumer.java:802)
	at com.jd.jmq.client.consumer.ConsumerRetryLoop.execute(ConsumerRetryLoop.java:33)
	at com.jd.jmq.client.consumer.TopicConsumer.dispatchMessages(TopicConsumer.java:802)
	at com.jd.jmq.client.consumer.TopicConsumer$TopicMessageDispatcher.dispatch(TopicConsumer.java:975)
	at com.jd.jmq.client.consumer.GroupConsumer.pull(GroupConsumer.java:348)
	at com.jd.jmq.client.consumer.GroupConsumer$QueueConsumer.run(GroupConsumer.java:592)
	at java.lang.Thread.run(Thread.java:745)
```

### 325902

```java
"consumer_bl_fed_js_bill_jmq828_1587609512683" daemon prio=10 tid=0x00007f03a4029800 nid=0x4f90e runnable [0x00007f01246c4000]
   java.lang.Thread.State: RUNNABLE
	at java.lang.Class.getInterfaces(Native Method)
	at java.beans.Introspector.internalFindMethod(Introspector.java:1344)
	at java.beans.Introspector.findMethod(Introspector.java:1381)
	at java.beans.PropertyDescriptor.<init>(PropertyDescriptor.java:116)
	at java.beans.PropertyDescriptor.<init>(PropertyDescriptor.java:70)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:118)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:125)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:105)
	at com.jd.kc.es.support.domain.EsContext.<init>(EsContext.java:29)
	at com.jd.kc.es.support.service.impl.EsServiceImpl.queryMappingList(EsServiceImpl.java:254)
	at com.jd.blink.datacenter.app.query.soa.service.impl.BlinkMappingServiceImpl.getInvoiceInfoByBusinessCode(BlinkMappingServiceImpl.java:389)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.selectAndSuppledBillInfo(IDataCenterQueryLiquidateServiceImpl.java:320)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.getBlinkBillExcelPage(IDataCenterQueryLiquidateServiceImpl.java:997)
	at com.jd.blink.admin.console.service.fed.export.bill.service.IBlinkBillExportFlowServiceImpl.queryDataList(IBlinkBillExportFlowServiceImpl.java:74)
	at com.jd.blink.fed.sdk.BlinkExportExecutorService.execute(BlinkExportExecutorService.java:34)
	at com.jd.blink.admin.console.service.fed.export.bill.jmq.BlinkBillFedExportConsumer.onMessage(BlinkBillFedExportConsumer.java:49)
	at com.jd.kc.mq.support.listener.AbstractMessageListener.onMessage(AbstractMessageListener.java:48)
	at com.jd.jmq.client.consumer.TopicConsumer$1.call(TopicConsumer.java:846)
	at com.jd.jmq.client.consumer.TopicConsumer$1.call(TopicConsumer.java:802)
	at com.jd.jmq.client.consumer.ConsumerRetryLoop.execute(ConsumerRetryLoop.java:33)
	at com.jd.jmq.client.consumer.TopicConsumer.dispatchMessages(TopicConsumer.java:802)
	at com.jd.jmq.client.consumer.TopicConsumer$TopicMessageDispatcher.dispatch(TopicConsumer.java:975)
	at com.jd.jmq.client.consumer.GroupConsumer.pull(GroupConsumer.java:348)
	at com.jd.jmq.client.consumer.GroupConsumer$QueueConsumer.run(GroupConsumer.java:592)
	at java.lang.Thread.run(Thread.java:745)
```

### 325089

```java
"consumer_bl_fed_js_bill_jmq916_1587609332529" daemon prio=10 tid=0x00007f03a4021800 nid=0x4f5e1 waiting on condition [0x00007f011bbb9000]
   java.lang.Thread.State: WAITING (parking)
	at sun.misc.Unsafe.park(Native Method)
	- parking to wait for  <0x00000007f573da28> (a org.elasticsearch.common.util.concurrent.BaseFuture$Sync)
	at java.util.concurrent.locks.LockSupport.park(LockSupport.java:186)
	at java.util.concurrent.locks.AbstractQueuedSynchronizer.parkAndCheckInterrupt(AbstractQueuedSynchronizer.java:834)
	at java.util.concurrent.locks.AbstractQueuedSynchronizer.doAcquireSharedInterruptibly(AbstractQueuedSynchronizer.java:994)
	at java.util.concurrent.locks.AbstractQueuedSynchronizer.acquireSharedInterruptibly(AbstractQueuedSynchronizer.java:1303)
	at org.elasticsearch.common.util.concurrent.BaseFuture$Sync.get(BaseFuture.java:280)
	at org.elasticsearch.common.util.concurrent.BaseFuture.get(BaseFuture.java:120)
	at org.elasticsearch.action.support.AdapterActionFuture.actionGet(AdapterActionFuture.java:42)
	at com.jd.kc.es.support.service.impl.EsServiceImpl.queryMappingList(EsServiceImpl.java:260)
	at com.jd.blink.datacenter.app.query.soa.service.impl.BlinkMappingServiceImpl.getInvoiceInfoByBusinessCode(BlinkMappingServiceImpl.java:389)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.selectAndSuppledBillInfo(IDataCenterQueryLiquidateServiceImpl.java:320)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.getBlinkBillExcelPage(IDataCenterQueryLiquidateServiceImpl.java:997)
	at com.jd.blink.admin.console.service.fed.export.bill.service.IBlinkBillExportFlowServiceImpl.queryDataList(IBlinkBillExportFlowServiceImpl.java:74)
	at com.jd.blink.fed.sdk.BlinkExportExecutorService.execute(BlinkExportExecutorService.java:34)
	at com.jd.blink.admin.console.service.fed.export.bill.jmq.BlinkBillFedExportConsumer.onMessage(BlinkBillFedExportConsumer.java:49)
	at com.jd.kc.mq.support.listener.AbstractMessageListener.onMessage(AbstractMessageListener.java:48)
	at com.jd.jmq.client.consumer.TopicConsumer$1.call(TopicConsumer.java:846)
	at com.jd.jmq.client.consumer.TopicConsumer$1.call(TopicConsumer.java:802)
	at com.jd.jmq.client.consumer.ConsumerRetryLoop.execute(ConsumerRetryLoop.java:33)
	at com.jd.jmq.client.consumer.TopicConsumer.dispatchMessages(TopicConsumer.java:802)
	at com.jd.jmq.client.consumer.TopicConsumer$TopicMessageDispatcher.dispatch(TopicConsumer.java:975)
	at com.jd.jmq.client.consumer.GroupConsumer.pull(GroupConsumer.java:348)
	at com.jd.jmq.client.consumer.GroupConsumer$QueueConsumer.run(GroupConsumer.java:592)
	at java.lang.Thread.run(Thread.java:745)
```

### 325032

```java
"pool-3-thread-2006" prio=10 tid=0x00007f068c002800 nid=0x4f5a8 runnable [0x00007f011f3f1000]
   java.lang.Thread.State: RUNNABLE
	at java.lang.Class.getInterfaces(Native Method)
	at java.beans.Introspector.internalFindMethod(Introspector.java:1344)
	at java.beans.Introspector.findMethod(Introspector.java:1381)
	at java.beans.PropertyDescriptor.<init>(PropertyDescriptor.java:116)
	at java.beans.PropertyDescriptor.<init>(PropertyDescriptor.java:70)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:118)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:125)
	at com.jd.kc.es.support.utils.ReflectUtils.getFieldsValueMap(ReflectUtils.java:105)
	at com.jd.kc.es.support.domain.EsContext.<init>(EsContext.java:29)
	at com.jd.kc.es.support.service.impl.EsServiceImpl.queryMappingList(EsServiceImpl.java:254)
	at com.jd.blink.datacenter.app.query.soa.service.impl.BlinkMappingServiceImpl.getInvoiceInfoByBusinessCode(BlinkMappingServiceImpl.java:372)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.selectAndSuppledBillInfo(IDataCenterQueryLiquidateServiceImpl.java:320)
	at com.jd.blink.datacenter.app.query.soa.service.sdk.impl.IDataCenterQueryLiquidateServiceImpl.getBlinkLiquidationBillPage(IDataCenterQueryLiquidateServiceImpl.java:133)
	at com.jd.blink.admin.console.client.impl.BlinkLiquidateClientImpl$1.call(BlinkLiquidateClientImpl.java:97)
	at com.jd.blink.admin.console.client.impl.BlinkLiquidateClientImpl$1.call(BlinkLiquidateClientImpl.java:93)
	at java.util.concurrent.FutureTask.run(FutureTask.java:262)
	at com.alibaba.mtc.MtContextRunnable.run(MtContextRunnable.java:46)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1145)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
	at java.lang.Thread.run(Thread.java:745)
```

### 325030

```java
"pool-3-thread-2004" prio=10 tid=0x00007f0690001000 nid=0x4f5a6 waiting on condition [0x00007f0124315000]
   java.lang.Thread.State: TIMED_WAITING (parking)
	at sun.misc.Unsafe.park(Native Method)
	- parking to wait for  <0x0000000782e59458> (a java.util.concurrent.SynchronousQueue$TransferStack)
	at java.util.concurrent.locks.LockSupport.parkNanos(LockSupport.java:226)
	at java.util.concurrent.SynchronousQueue$TransferStack.awaitFulfill(SynchronousQueue.java:460)
	at java.util.concurrent.SynchronousQueue$TransferStack.transfer(SynchronousQueue.java:359)
	at java.util.concurrent.SynchronousQueue.poll(SynchronousQueue.java:942)
	at java.util.concurrent.ThreadPoolExecutor.getTask(ThreadPoolExecutor.java:1068)
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1130)
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:615)
	at java.lang.Thread.run(Thread.java:745)
```

