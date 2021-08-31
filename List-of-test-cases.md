| ID | Testcase                                   | Testcase Description                                                   | Requirement ID |
|----|--------------------------------------------|------------------------------------------------------------------------|----------------|
| 1  | testAddInventory                           | Add inventory with well-formed quantities                              | UC_5           |
| 2  | testAddInventoryException                  | Add inventory with malformed quantities                                | UC_5           |
| 3  | testMakeCoffee                             | Make a coffee with a valid recipe and paying more than the coffee cost | UC_7           |
| 4  | testAddMoreThanThree                       | Add 4 different recipes to a coffee maker                              | UC_2           |
| 5  | testAddDuplicate                           | Add a duplicate recipe to a coffee maker                               | UC_2           |
| 6  | testDeleteRecipe                           | Delete a valid recipe from a coffee maker                              | UC_3           |
| 7  | testEditRecipe                             | Edit a valid recipe                                                    | UC_4           |
| 8  | testCheckInventory                         | Check an inventory before and after add some quantities                | UC_6           |
| 9  | testPurchaseBeverageWhenNotEnoughInventory | Purchase a coffee that not enough inventory                            | UC_7           |
| 10 | testPurchaseBeverageWithNotEnoughMoney     | Purchase a coffee with not enough money                                | UC_7           |