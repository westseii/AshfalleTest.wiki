`TypeScript
import { LootTable, LootPool, ArtistryPool } from "./loot/LootTable.js";

(function main(): void {
  try {
    // set default game settings if the file does not exist
    const gameSettings = setDefaultGameSettings();

    if (gameSettings !== null) {
      // const itemCloth = equipment.armor.cloth(gameSettings.lootOptions);
      // const itemRandom = randomEquipment(gameSettings.lootOptions);

      const lootTable = new LootTable();

      const lootPoolCommon = new LootPool("Common Loot", [], 10);
      const lootPoolRare = new LootPool("Rare Loot", [], 1);
      const artistryPool = new ArtistryPool("Randomized Loot", [], 100);

      lootTable.addLootPool(lootPoolCommon, lootPoolRare, artistryPool);

      const droppedItems = lootTable.rollMultiple(3);
    } else {
      console.error(chalk.red("Game settings is null"));
    }

    //
  } catch (err) {
    if (err instanceof Error) {
      console.error(chalk.red(err.stack));
    } else {
      console.error(chalk.red(err));
    }
  }
})();
`