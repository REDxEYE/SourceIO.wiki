After importing BSP you may see that there are no models(props), but instead, there are some floating crosses like in the image below
![image](https://github.com/REDxEYE/SourceIO/assets/17544576/b0f87aea-d9c8-4345-b767-b17fc6979dff)
Those are so-called entity placeholders, if you select one or a few of them new tool panel will appear in the right tool shelf called "SourceIO", like in the image below
![image](https://github.com/REDxEYE/SourceIO/assets/17544576/b7dce133-7f41-4a84-baac-d0ed34226478)
In this panel, you can see entity props, in the case of static props there is no interesting data. You can change some entity model import options in the "Entity loading" block and then click "Load Entity". It may take a while if you select a lot of these entity things.
![image](https://github.com/REDxEYE/SourceIO/assets/17544576/b635e68b-3faa-4cdc-9379-9ab7658b0e0c)
Now what are the options in "Entity loading" block?
* Use BVLG - enables custom BVLG shader nodes that try to replicate the TF2/HL2 look. They only work in EEVEE and may require some tweaking to work in some cases. Disabling it would use standard blender nodes to approximately convert source materials to PBR.
* Use Instances - uses blender collection instances to optimize the scene and reduce lag/memory usage. Disabling it would place real geometry on each entity, and also new option would appear.
 * Replace entity - if enabled newly loaded model would replace entity, otherwise new model will be parented to entity object