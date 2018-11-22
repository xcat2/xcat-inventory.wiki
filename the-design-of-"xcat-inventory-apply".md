the workflow of `xcat-inventory apply`: 

1. generate the inventory difference(mark as dict1) between the importing inventory file and xCAT DB with function `StructureDiff().diff(d1, d2, self.isall)` , the difference result will be classified with difference type,see https://github.com/seperman/deepdiff

2. generate action plan according to the inventory difference in step #1.

   (1) restructure dict1 to new dict (mark as dict2) structure: `root[<object type>][<object>][<object difference>]`  

   (3) scan dict2 according to the order based on <object type>: policy->site->passwd->route->network->zone->osimage->node

   (4) for each object difference, generate action sequence according to the **action composer plugin** of the object

   (5) a final action plan file(`*.ap`) will be generated after the iteration in step #4, the content of action plan file(*.ap) file is the xCAT commands list to  finish the cluster provision


3. action plan execution

   (1) convert the action plan file(*.ap) to action file(*.a) with `cmd:` and `check:` in testcase format and `stop:yes`

   (2) invoke the action file(*.a) with xcatttest

   (3) the result of each command will be checked and logger with xcattest  
