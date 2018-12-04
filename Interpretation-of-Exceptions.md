
# CAServer Exceptions
## Connection closed by remote host
### Description
It appears to occur more frequently the higher the load on the server.

### Stacktrace Example:
````
WARNING: Exception caught when responding to event add request for channel with SID : 347
java.io.IOException: An existing connection was forcibly closed by the remote host
	at sun.nio.ch.SocketDispatcher.write0(Native Method)
	at sun.nio.ch.SocketDispatcher.write(SocketDispatcher.java:51)
	at sun.nio.ch.IOUtil.writeFromNativeBuffer(IOUtil.java:93)
	at sun.nio.ch.IOUtil.write(IOUtil.java:65)
	at sun.nio.ch.SocketChannelImpl.write(SocketChannelImpl.java:471)
	at com.cosylab.epics.caj.cas.CASTransport.send(CASTransport.java:467)
	at com.cosylab.epics.caj.cas.CASTransport.submit(CASTransport.java:653)
	at com.cosylab.epics.caj.impl.requests.AbstractCARequest.submit(AbstractCARequest.java:88)
	at com.cosylab.epics.caj.cas.handlers.EventAddResponse.eventResponse(EventAddResponse.java:174)
	at com.cosylab.epics.caj.cas.CASServerMonitor.run(CASServerMonitor.java:137)
	at com.cosylab.epics.caj.cas.CASTransport.run(CASTransport.java:953)
	at java.lang.Thread.run(Thread.java:748)
````
# CAClient Exceptions
## Connection Timeout
### Description
I believe this is one clue that you've overloaded the resources available.
### Stacktrace Example
````
SEVERE: null
gov.aps.jca.CAException: Failed to initialize reactor.
        at com.cosylab.epics.caj.CAJContext.internalInitialize(CAJContext.java:748)
        at com.cosylab.epics.caj.CAJContext.initialize(CAJContext.java:687)
        at org.jlab.jts.caclient.caj.CAJClient.<init>(CAJClient.java:96)
        at sun.reflect.GeneratedConstructorAccessor1.newInstance(Unknown Source)
        at sun.reflect.DelegatingConstructorAccessorImpl.newInstance(DelegatingConstructorAccessorImpl.java:45)
        at java.lang.reflect.Constructor.newInstance(Constructor.java:423)
        at java.lang.Class.newInstance(Class.java:442)
        at org.jlab.jts.integration.TestCaseRunner.run(TestCaseRunner.java:36)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624)
        at java.lang.Thread.run(Thread.java:748)
Caused by: java.io.IOException: Unable to establish loopback connection
        at sun.nio.ch.PipeImpl$Initializer.run(PipeImpl.java:94)
        at sun.nio.ch.PipeImpl$Initializer.run(PipeImpl.java:61)
        at java.security.AccessController.doPrivileged(Native Method)
        at sun.nio.ch.PipeImpl.<init>(PipeImpl.java:171)
        at sun.nio.ch.SelectorProviderImpl.openPipe(SelectorProviderImpl.java:50)
        at java.nio.channels.Pipe.open(Pipe.java:155)
        at sun.nio.ch.WindowsSelectorImpl.<init>(WindowsSelectorImpl.java:127)
        at sun.nio.ch.WindowsSelectorProvider.openSelector(WindowsSelectorProvider.java:44)
        at java.nio.channels.Selector.open(Selector.java:227)
        at com.cosylab.epics.caj.impl.reactor.Reactor.initialize(Reactor.java:245)
        at com.cosylab.epics.caj.impl.reactor.Reactor.<init>(Reactor.java:235)
        at com.cosylab.epics.caj.CAJContext.internalInitialize(CAJContext.java:709)
        ... 10 more
Caused by: java.net.ConnectException: Connection timed out: connect
        at sun.nio.ch.Net.connect0(Native Method)
        at sun.nio.ch.Net.connect(Net.java:454)
        at sun.nio.ch.Net.connect(Net.java:446)
        at sun.nio.ch.SocketChannelImpl.connect(SocketChannelImpl.java:648)
        at java.nio.channels.SocketChannel.open(SocketChannel.java:189)
        at sun.nio.ch.PipeImpl$Initializer$LoopbackConnector.run(PipeImpl.java:127)
        at sun.nio.ch.PipeImpl$Initializer.run(PipeImpl.java:76)
        ... 21 more
````
