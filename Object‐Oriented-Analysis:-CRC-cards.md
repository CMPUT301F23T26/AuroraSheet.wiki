copy and paste these tables in markdown and add more rows as needed
| Item |  |
|----------------------|-----------------------|
| -Container for [item name, price, amount, notes] | -ItemActivity    |
| -Remembers itself as a unique item | -CustomArrayAdapter    |
| -Wishlist: be able to function even if a new column/infoslot is added |     |

| Tag |  |
|----------------------|-----------------------|
| -To be applied to one or more items | -Item    |
| -be a marker for filtering | -ItemActivity    |
| -has a colour for its display |  |

| User |  |
|----------------------|-----------------------|
| -Shows which is the active user of the app | -UserFragment  |
| -can be switched |    |

| CustomArrayAdapter |  |
|----------------------|-----------------------|
| -making a custom list | -Item  |


| MainActivity |  |
|----------------------|-----------------------|
| -Display list of inventory items | -CustomArrayAdapter    |
|    | -Item   |
|    | -ItemActivity |

| ItemActivity |  |
|----------------------|-----------------------|
| -Shows an Item and allows editing. (what about adding?)  | -Item   |
| -Sends an Item to the data structure that stores the item | -Tag   |

| UserFragment |  |
|----------------------|-----------------------|
| -Displaying the user data | -User   |
