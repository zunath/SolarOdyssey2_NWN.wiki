**Overview**

Loot tables are a way to spawn items randomly through various activities in the module. 

**Adding Loot Tables **

1.) Create a new row in the LootTables table.
- LootTableID - The unique ID key for the loot table. This will be the number you use any time you want to reference the loot table.
- Name - A name to assign to the loot table. This is used internally only - players do not see this.

2.) Create a new row in the LootTableItems table.
- LootTableID - This should match the LootTableID you entered in the LootTables table.
- Resref - The item resref that has a chance to spawn in the loot table.
- MaxQuantity - The maximum number of items of this type that will spawn. A random amount is selected if value is greater than 1.
- Weight - This is the weighted chance that the item will appear. To be clear - this has nothing to do with the item's in-game weight value. The higher the weight compared to other items in the table, the higher chance it has to appear.
- IsActive - If set to 1, it will be a part of the loot table. Otherwise it will be ignored. Useful for temporarily disabling items from spawning.

Repeat step 2 for each item you want to have a chance of appearing in the loot table. It's OK to have a single item too.

3.) Link the loot table to the feature. Usually this is done by changing local variables on a placeable but it depends on what you're doing. Refer to specific pages (E.G Forage) on how to use the loot table you just created.
