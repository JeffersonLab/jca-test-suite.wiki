
## Connection closed by remote host
### Description
The CAServer may throw this exception.  It appears to occur more frequently the higher the load on the server.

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