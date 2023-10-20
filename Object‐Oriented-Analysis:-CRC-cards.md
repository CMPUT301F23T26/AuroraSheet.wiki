copy and paste these tab| | |les in markdown and add more rows as needed
| MainActivity |  |
|----------------------|-----------------------|
| -A common page in running the app | -Item   |
| -Display list of inventory items | -ItemsList    |
| -Represent a correct number of items on screen. | -ItemActivity  |
| -If filters or tags are active, limits the items shown on the itemsList | -ActiveFilters |
| -Allow scrolling  |  |


| ItemsList |  |
|----------------------|-----------------------|
| -Represents a different full inventory for each user | -Item  |
| -Accepts new items, allows old ones to be stored and edited or deleted | -User  |
|  | -MainActivity  |

| ItemActivity |  |
|----------------------|-----------------------|
| -Shows an Item and allows editing   | -Item   |
| -Sends an Item to the data structure that stores the item | -Tag   |
| -If adding an item, initialise all fields to empty |-SelectPhotoSource |
| -If editing an item, correctly copy all its information | |
| -Provide a button to delete an item | |
| -Provide a button to delete a picture associated with an item | |
| -Display the picture associated with an item, if it exists | |
| -If editing an item, correctly copy all its information when first displaying it | |

| Item |  |
|----------------------|-----------------------|
| -Container for [item name, price, amount, notes] | -ItemActivity    |
| -Remembers itself as a unique item | -ItemsList   |
| -Wishlist: be able to function even if a new column/infoslot is added |     |

| SelectPhotoSource |  |
|----------------------|-----------------------|
| -Displays fragment for choosing how to upload a photo | -ItemActivity    |
| | -Item|
| | -CameraActivity    |

| CameraActivity    |  |
|----------------------|-----------------------|
| -Take photo for photo upload | -ItemActivity    |
| -if the operating system provides a photo selection menu, use that | -Item |
| -camera might be provided by the operating system | -SelectPhotoSource |
| -todo: barcode scanning. does this take a picture or a live camera feed? ||

| Tag |  |
|----------------------|-----------------------|
| -To be applied to one or more items | -Item    |
| -be a marker for filtering | -ItemActivity    |
| -has a colour for its display |  |

| UserList | |
|----------------------|-----------------------|
| -A data structure for keeping track of existing and new users | -UserSelectionFragment  |
|  |  |


| User |  |
|----------------------|-----------------------|
| -Shows which is the active user of the app | -UserSelectionFragment  |
| -can be switched | -Picture? |
| -decides which inventory is being used |    |
| -may have a picture |    |

| UserSelectionFragment |  |
|----------------------|-----------------------|
| -Displaying the user data like the identifier | -User  |
| -List known users with a name and picture | -LoginFragment |
| -Provide a means for selecting another user | -UserList |
| -Provide a means for adding a new user |  |
| -Is there a picture for each user? |  |

| LoginFragment |  |
|----------------------|-----------------------|
| -(Securely?) allow a user to log in, with a username (and password?) | -UserSelectionFragment |
| -Contains the menu for creating a new user, with all its attributes. Maybe this goes into a different fragment. | -UserList |
| -May be obsolete if there is no need for a user to be locked? |  |

| FilterFragment | |
|----------------------|-----------------------|
| -As of our current draft, displays three ways of filtering at once | -ActiveFilters |
| -Accept comma-separated keywords to search| |
| -Text fields to accept a before date and after date | |
| -Enables a reset to a default no-filter state ||

| ActiveFilters | |
|----------------------|-----------------------|
| -Tells which filters are currently active | -MainActivity |
| -Includes tags and the other text fields | -Tag |
| -Tells when tag filters are activated or not | -FilterFragment |


| (unnamed) | |
|----------------------|-----------------------|
| -handle selection of tags? | |
