This initializer creates an instance of the `BottomSheet` struct with the given content and header view.

You should use the `BottomSheetAnchor` elements with no custom key inside the content to define stops for the bottom sheet (the bottom sheet will stop at the height needed to make the anchor just visible).

This sheet uses the default `BottomSheetDefaultActionKey` key for its anchors, so it may clash with other `BottomSheet` instances if you're using more than one.

To avoid the clash you should use the `init(title:key:content:)` initializer, providing a custom key to uniquely identify the anchors belonging to this `BottomSheet` instance. You must then pass the same key to all the `BottomSheetAnchor` elements used within this sheet.

[`init(_:content:)`](#initContent) is a simpler version of this initializer if you don't need a custom header and can afford to simply pass a title string to `BottomSheet` to be used for the header.

#### Signature:

```swift
init(content: () -> MainContent, header: () -> HeaderContent)
```

#### Params:

- **content**: The main content of the sheet
- **header**: The view to be displayed in the header section of the sheet

#### Example:

```swift
BottomSheet {
    Text("This is the content of the sheet")
        .frame(width: 100, height: 100)
    BottomSheetAnchor()
    Text("This text comes below the anchor")
        .frame(width: 100, height: 100)
} header: {
  	Text("This is my custom header")
  			.font(.largeTitle)
  			.fontWeight(.black)
}
```