V 2.4 (VersionCode 27)
----------------------
* Started redesigning the Add New Call and Edit Call screens to look more polished
  * Only the ANC screen has been worked on so far - EC will follow, as it is a clone of EC basically
  * Changed 'home up' arrow to an 'X' to signify cancelling the action
  * Changed the overflow menu to display 'Save'. Clicking it will initiate the 'Save' action
  * Removed the 'Cancel' and 'Save' buttons from the bottom of the screen
  * Widened the text fields and assigned them icons
  * Added a View with an ImageView to the contact's photo can be displayed and saved with the call
    * The Java code for this doesn't quite work yet - it crashes when retrieving the photo, so until I can figure this out it is commented out. Please feel free to submit a fix!