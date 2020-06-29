This initializer creates an instance of the `BottomSheet` struct with the given title string, key and content.

Use this initializer to ensure multiple bottom sheets and their anchors don't clash. The key provided in this initializer be also provided in the initializers on all `BottomSheetAnchor` elements this view should use when calculating its stops.

If you'd like to customize the appearance of the header, use the sibling [`init(key:content:header:)`](#initKeyContentHeader) initializer.

#### Signature:
```swift
init(_ title: String, key: KeyType.Type, content: () -> MainContent)
```
#### Params:
- **title**: The title to be displayed in the header of the sheet
- **key**: The key to uniquely identify the anchors belonging to this sheet content (excluding the title)
- **content**: The main content of the sheet

#### Example:
```swift
struct MyKeyType: BottomSheetAnchorKey { }

BottomSheet("This is my sheet", key: MyKeyType.self) {
    Text("This is the content of the sheet")
        .frame(width: 100, height: 100)
    BottomSheetAnchor(key: MyKeyType.self)
    Text("This text comes below the anchor")
        .frame(width: 100, height: 100)
}
```