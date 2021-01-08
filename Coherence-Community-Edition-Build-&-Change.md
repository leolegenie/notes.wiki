This is a very short description about how to build Oracle Coherence Community Edition and how to do changes in the core areas that are not directly visible as Java source. This concerns for example `com.tangosol.coherence.component.util.daemon.queueProcessor.service.grid.partitionedService.PartitionedCache`, which is generated with TDE (Tangosol Development Environment) out of the corresponding CBD files. See also this question [here](https://github.com/oracle/coherence/issues/38).

Normally to build everyhing, after having checked-out the branch/tag you're interested in:

1. Enter the folder '/prj'
2. Run a first `mvn install`

Apart from the "usual" maven/pom targets/phases, this internally also uses ant to trigger the TDE tool to generate Java code out of the CBD files (the CBD files are the "real" source in that case). What is a bit confusing: in /prj/tde you have the ant scripts which trigger the TDE build. The real 'source' of that this triggers against is located, the CBD files, is located /tde though, so directly in the repository root, not in /prj/tde (additionally the different ant scripts in /prj/tde include a 'master-ant' script (build-import.xml) under /prj/ which in turn uses the TDE build tool located in the repository root /tools/...).

So if you now, for example, want to change something in the above mentioned PartitionedCache class you would proceed like this:

1. Start the TDE tool, for example like this: `/tools/tde/bin/tde` (or tde.cmd if using Windows), assure you have Java 8 on the path --> A Java Swing UI should show up.
2. In the Project Menu choose "Open": ![](https://github.com/leolegenie/notes/blob/master/resources/tde/tde1.png) 
3. Select core-net/3.0, then click ok: ![](https://github.com/leolegenie/notes/blob/master/resources/tde/tde2.png).
 If for whatever reason you don't see anything in that dialogue, click on Project Home and make sure this points to /tde (repository root/tde, NOT repository root/prj/tde). --> On the left side you should now have nodes in the Classes and Components tabs.
4. Select the Components tab and navigate to the component you are interested here, in this example: Util/Daemon/QueueProcessor/Service/Grid/PartitionedService/PartitionedCache. Double click on that node. --> On the right hand side some windows should open. ![](https://github.com/leolegenie/notes/blob/master/resources/tde/tde3.png)
5. To modify one of the inner classes, go to the Containment Window, navigate to the (for example) 'Storage' node and select it. In the 'Scripts' Window under methods you would now see all the methods of that class that you can modify.
6. Modify whatever you want to modify, save, and then either re-run the maven tool chain as mentioned above or, on the right hand side, in some empty area do a right-click and select 'Compile'. You can also press F7.

More another time. If you don't see something, try to play with the View menu or the different options when right-clicking on the right hand side.
