This initializer creates an instance of the `BottomSheet` struct with the key, content and header view.

Use this initializer to ensure multiple bottom sheets and their anchors don't clash. The key provided in this initializer be also provided in the initializers on all `BottomSheetAnchor` elements this view should use when calculating its stops.

[`init(_:key:content:)`](#initKeyContent) is a simpler version of this initializer if you don't need a custom header and can afford to simply pass a title string to `BottomSheet` to be used for the header.

#### Signature:

```swift
init(key: KeyType.Type, content: () -> MainContent, header: () -> HeaderContent)
```

#### Params:

- **key**: The key to uniquely identify the anchors belonging to this sheet content (excluding the title)
- **content**: The main content of the sheet
- **header**: The view to be displayed in the header section of the sheet

#### Example:

```swift
struct MyKeyType: BottomSheetAnchorKey { }

BottomSheet(key: MyKeyType.self) {
    Text("This is the content of the sheet")
        .frame(width: 100, height: 100)
    BottomSheetAnchor(key: MyKeyType.self)
    Text("This text comes below the anchor")
        .frame(width: 100, height: 100)
} header: {
  	Text("This is my custom header")
  			.font(.largeTitle)
  			.fontWeight(.black)
}
```