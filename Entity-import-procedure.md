## Importing BSP Files

After importing BSP files into your project, you may notice that instead of actual models (props), there are floating crosses visible, as shown in the image below:

![BSP Import Placeholder Image](https://github.com/REDxEYE/SourceIO/assets/17544576/b0f87aea-d9c8-4345-b767-b17fc6979dff)

These floating crosses represent entity placeholders.

## Interacting with Entity Placeholders

By selecting one or several of these placeholders, a new tool panel will appear on the right tool shelf, named "SourceIO", as depicted in the following image:

![SourceIO Tool Panel Image](https://github.com/REDxEYE/SourceIO/assets/17544576/b7dce133-7f41-4a84-baac-d0ed34226478)

Within this panel, you can view various properties of the entity placeholders. For static props, there typically isn't any notable data to look at. However, you can adjust the entity model import options within the "Entity loading" section before clicking "Load Entity" to import the actual models. Be aware that loading may take some time, especially if multiple entities are selected, as shown here:

![Entity Loading Options Image](https://github.com/REDxEYE/SourceIO/assets/17544576/b635e68b-3faa-4cdc-9379-9ab7658b0e0c)

## Entity Loading Options

The "Entity loading" block offers several options:

- **Use BVLG**: Enables the use of custom BVLG shader nodes designed to mimic the TF2/HL2 aesthetic. Note that these nodes are compatible only with EEVEE and might require adjustments for optimal performance in certain scenarios. Disabling this option will default to standard Blender nodes for an approximate PBR conversion of Source materials.

- **Use Instances**: Opt for Blender collection instances to optimize scene performance and reduce lag/memory consumption. Disabling this will result in real geometry being placed for each entity, with an additional option appearing:

  - **Replace entity**: When enabled, the newly loaded model will replace the placeholder entity. If disabled, the new model will be parented to the entity object, maintaining the placeholder in the scene structure.

By clearly structuring the information and providing direct explanations for each step and option, users should find it easier to understand how to work with BSP imports and manage entity placeholders within their projects.