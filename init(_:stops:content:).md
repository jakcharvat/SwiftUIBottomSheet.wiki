This initializer creates an instance of the `BottomSheet` struct with the given title string, stops and content.

Use this initializer if you don't want to leave calculating the stop positions up to the `BottomSheet` and rather want to provide point-based values yourself. The stops represent the content heights the sheet should snap to and are specified in points from the top of the main content (excluding the title).

If you'd like to customize the appearance of the header, use the sibling [`init(stops:content:header:)`](#initStopsContentHeader) initializer.

#### Signature:
```swift
init(_ title: String, stops: [CGFloat], content: () -> MainContent)
```
#### Params:
- **title**: The title to be displayed in the header of the sheet
- **stops**: The content heights the sheet should snap to and are specified in points from the top of the main content (excluding the title)
- **content**: The main content of the sheet

#### Example:
```swift
BottomSheet("This is my sheet", stops: [10, 20]) {
    Text("This is the content of the sheet")
        .frame(width: 100, height: 100)
}
```