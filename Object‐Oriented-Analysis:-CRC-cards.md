copy and paste these tables in markdown and add more rows as needed
| MainActivity |  |
|----------------------|-----------------------|
| -Display list of inventory items | -CustomArrayAdapter    |
|    | -Item   |
|    | -ItemActivity |

| CustomArrayAdapter |  |
|----------------------|-----------------------|
| -making a custom list | -Item  |

| ItemActivity |  |
|----------------------|-----------------------|
| -Shows an Item and allows editing   | -Item   |
| -Sends an Item to the data structure that stores the item | -Tag   |

| Item |  |
|----------------------|-----------------------|
| -Container for [item name, price, amount, notes] | -ItemActivity    |
| -Remembers itself as a unique item | -CustomArrayAdapter    |
| -Wishlist: be able to function even if a new column/infoslot is added |     |

| PhotoFragment |  |
|----------------------|-----------------------|
| -Displays fragment for choosing how to upload a photo| -ItemActivity    |
| | -Item|
| | -CameraActivity    |

| CameraActivity    |  |
|----------------------|-----------------------|
| -Take photo for photo upload| -ItemActivity    |
| -able to scan barcode | -Item|


| Tag |  |
|----------------------|-----------------------|
| -To be applied to one or more items | -Item    |
| -be a marker for filtering | -ItemActivity    |
| -has a colour for its display |  |

| User |  |
|----------------------|-----------------------|
| -Shows which is the active user of the app | -UserFragment  |
| -can be switched |    |

| UserFragment |  |
|----------------------|-----------------------|
| -Displaying the user data | -User   |
