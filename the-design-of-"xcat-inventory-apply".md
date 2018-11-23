## the workflow of `xcat-inventory apply`
1. backup current cluster inventory in xCAT DB

2. generate the inventory difference(mark as dict1) between the importing inventory file and xCAT DB with function `StructureDiff().diff(d1, d2, self.isall)` , the difference result will be classified with difference type,see https://github.com/seperman/deepdiff

3. restructure dict1 to new dict (mark as dict2) structure: `root[<object type>][<object>][<difference type>][<difference path>]`  

4. generate the scan order list (mark as orderlist) , list of objects to process, each element is `<objtype>.<objname>`, should consider the order of object types, the dependency among objects, such as service nodes. compute nodes. the structure should be `[[objects to process in stage1], [objects to process in stage2],[objects to process in stage3],...]`

5. generate action plan according to the orderlist in step #4.

   (1) scan dict2 according to the order based on <object type>: policy->site->passwd->route->network->zone->osimage->node

   (2) for each object difference, generate action sequence according to the **action composer plugin** of the object

   (3) a final action plan file(`*.ap`) will be generated after the iteration in step #4, the content of action plan file(*.ap) file is the xCAT commands list to  finish the cluster provision

6. import the new cluster inventory to xCAT DB

5. action plan execution

   (1) convert the action plan file(*.ap) to action file(*.a) with `cmd:` and `check:` in testcase format and `stop:yes`

   (2) invoke the action file(*.a) with xcatttest

   (3) the result of each command will be checked and logger with xcattest  

6. rollback the backup inventory file if any fatal error in step #5

## the **action composer plugins** 

   1. the **action composer plugin** provides a extensible plugin to generate relevant action plan entries according to the inventory difference for each object difference

   2. each inventory object type has a composer plugin

   3. a composer plugin exposes 3 interface functions: 

      `on_add`: actions for newly added object

      `on_update`: actions for updates of object attributes 

      `on_remove`: actions for removal of object

   4. the arguments of the interface functions:

      `objtype`: the type of inventory object

      `objname`: the name of inventory object

      `origdict`: the original object inventory dict

      `newdict`: the new object inventory dict

      `diffpath`: the key path of the difference, such as `node.node1.engines.netboot_engine.engine_info`
 
  5. return value of interface functions:
       string of actions

##  example:
