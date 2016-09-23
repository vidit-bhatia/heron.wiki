Creating a  mock-stream-manage like this would make our life easier (at least in the early stage) when we develop an alpha version.

The most important thing is keep in mind the structure of a Heron Instance:
Base_instance, Spout_instance and bolt_instance
St_strmgr_client
Metrics_client

A good start point would be the stream manager client:
The stream manager client sends a “register request” to the stream manager who responds with the physical plan (protobuffer message, heron.protp.stmgr_pb2)

If the stream manager client receives “NewInstanceAssigmentMessage” we need to load dynamically (.so?) the class (the stream manager is telling us to load an specific boult/spout. Java does that with multithreading, but for an alpha version single thread seems better.

After that, we will have to create spouts and bolts:

Spout: load user’s spout, initialize(), infinite loop next_tuple, keep coordination with the stream manager client. (Infinite tuple creator)
Bolt: load user’s bolt, initialize(), wait until a tuple arrives, process it, send it back to the stream manager (Even driver)

When we have all the system working, we will have to modify:

Heron_executor: execute a c++ heron instance when a c++ topology is called.
Heron cli: let the user submit c++ topologies.
SchedulerMain/SubmitMain: handle c++ topologies.
