| ID | Testcase                                   | Testcase Description                                                   | Requirement ID |
|----|--------------------------------------------|------------------------------------------------------------------------|----------------|
| 1  | testAddMoreThanThree                       | Add 4 different recipes to a coffee maker                              | UC_2           |
| 2  | testAddDuplicate                           | Add a duplicate recipe to a coffee maker                               | UC_2           |
| 3  | testDeleteRecipe                           | Delete a valid recipe from a coffee maker                              | UC_3           |
| 4  | testEditRecipe                             | Edit a valid recipe                                                    | UC_4           |
| 5  | testAddInventory                           | Add inventory with well-formed quantities                              | UC_5           |
| 6  | testAddInventoryException                  | Add inventory with malformed quantities                                | UC_5           |
| 7  | testCheckInventory                         | Check an inventory before and after add some quantities                | UC_6           |
| 8  | testMakeCoffee                             | Make a coffee with a valid recipe and paying more than the coffee cost | UC_7           |
| 9  | testPurchaseBeverageWhenNotEnoughInventory | Purchase a coffee that not enough inventory                            | UC_7           |
| 10 | testPurchaseBeverageWithNotEnoughMoney     | Purchase a coffee with not enough money                                | UC_7           |