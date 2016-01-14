## Customization options 

Customization options list : 

* Show/hide the navigation bar
* Show/hide the campaign name as title in the navigation bar
* Change the title font color 
* Change the navigation bar background color
* Tint the navigation bar buttons color
* Replace the back & action buttons with a bitmap image
* Show/hide the back button (only if the navigation bar is hidden)

## Implementation

Right after you initialized the SDK, you can instantiate a `BWebviewOptions` object and set your customization options by calling the Box static method `setWebviewOptions`

**Integration example**

```
Box.initialize(this, "1234abcd");

BWebviewOptions option = new BWebviewOptions();
option.setNavigationBarHidden(false);
option.setNavigationBarTitleVisible(true);
option.setNavigationBarBackgroundColor(Color.WHITE);
option.setNavigationBarTitleColor(Color.DKGRAY);
option.setNavigationBarButtonsColor(Color.DKGRAY);
option.setNavigationBarOpacity(0.8f);

Box.setWebviewOptions(option);

```