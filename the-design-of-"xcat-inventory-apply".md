the behavior of `xcat-inventory apply`: 

1. generate the inventory difference between the importing inventory file and xCAT DB with function `StructureDiff().diff(d1, d2, self.isall)` , the difference result will be classified with difference type, such as "added", "deleted", "updated", see https://github.com/seperman/deepdiff

2. generate action plan according to the inventory difference in step #1.

   (1) generating the inventory difference dict(mark as dict1)

   (2) convert dict1 based on object type, new dict (mark as dict2) structure: `root[<object type>][<object>][<object difference>]`  

   (3) the order(order1) to process dict2 according to <object type>: policy->site->passwd->route->network->zone->osimage->node

   (4) scan dict2 with order1 and generate action sequence:

       policy: import only  

       site: import only

       passwd: import only 

       route: 

3. action plan execution