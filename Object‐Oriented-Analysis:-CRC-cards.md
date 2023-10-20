copy and paste these tables in markdown and add more rows as needed
| MainActivity |  |
|----------------------|-----------------------|
| -Display list of inventory items | -ItemsList    |
| -A common page in running the app | -Item   |
| -Allow scrolling  | -ItemActivity |

| ItemsList |  |
|----------------------|-----------------------|
| -Represents a different full inventory for each user | -Item  |
| - | -User  |
| - | -MainActivity  |

| ItemActivity |  |
|----------------------|-----------------------|
| -Shows an Item and allows editing   | -Item   |
| -Sends an Item to the data structure that stores the item | -Tag   |
| -If adding an item, initialise all fields to empty |-PhotoFragment |
| -If editing an item, correctly copy all its information | |
| -Provide a button to delete an item | |
| -Provide a button to delete a picture associated with an item | |
| -Display the picture associated with an item, if it exists | |
| -If editing an item, correctly copy all its information | |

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
| -Shows which is the active user of the app | -UserSelectionFragment  |
| -can be switched |    |
| -decides which inventory is being used |    |

| UserSelectionFragment |  |
|----------------------|-----------------------|
| -Displaying the user data | -User   |
| List known users with a name and picture | -LoginFragment|
| Provide a means for selecting another user | -UserList |
| Provide a means for adding a new user |  |
| Provide a means for selecting another user |  |

| LoginFragment |  |
|----------------------|-----------------------|
| (Securely?) allow a user to log in, with a username (and password?) | -UserSelectionFragment |
| Contains the menu for creating a new user, with all its attributes. Maybe this goes into a different fragment. | -UserList |
| May be obsolete if there is no need for a user to be locked? |  |

| FilterFragment |
|----------------------|-----------------------|
| | |