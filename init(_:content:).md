This initializer creates an instance of the `BottomSheet` struct with the given title string and content.

You should use the `BottomSheetAnchor` elements with no custom key inside the content to define stops for the bottom sheet (the bottom sheet will stop at the height needed to make the anchor just visible).

This sheet uses the default `BottomSheetDefaultActionKey` key for its anchors, so it may clash with other `BottomSheet` instances if you're using more than one.

To avoid the clash you should use the `init(title:key:content:)` initializer, providing a custom key to uniquely identify the anchors belonging to this `BottomSheet` instance. You must then pass the same key to all the `BottomSheetAnchor` elements used within this sheet.

If you'd like to customize the appearance of the header, use the sibling [`init(content:header:)`](#initContentHeader) initializer.

#### Signature:
```swift
init(_ title: String, content: () -> MainContent)
```
#### Params:
- **title**: The title to be displayed in the header of the sheet
- **content**: The main content of the sheet

#### Example:
```swift
BottomSheet("This is my sheet") {
    Text("This is the content of the sheet")
        .frame(width: 100, height: 100)
    BottomSheetAnchor()
    Text("This text comes below the anchor")
        .frame(width: 100, height: 100)
}
```