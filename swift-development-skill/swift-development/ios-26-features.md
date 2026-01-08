# iOS 26 Features

iOS 26 unifies Apple platform versioning and introduces on-device AI inference.

## Use on-device AI for text generation

`LanguageModelSession`

Apple's ~3B parameter model with zero API costs, offline support, ~50ms latency.

```swift
import FoundationModels

let session = LanguageModelSession()
let response = try await session.respond(to: "Summarize this article in three bullet points")
print(response.content)
```

## Generate structured output from AI

`@Generable`

Type-safe structured responses from the language model.

```swift
@Generable
struct MovieRecommendation {
    var title: String
    var genre: String
    var yearReleased: Int
    var rating: Double
}

let recommendation: MovieRecommendation = try await session.respond(
    to: "Recommend a classic science fiction film"
)
```

## Create AI tools for agentic workflows

`Tool` protocol

Enables function calling from the language model.

```swift
struct WeatherTool: Tool {
    static let description = "Fetches current weather for a location"

    struct Arguments: Codable {
        let city: String
    }

    func call(arguments: Arguments) async throws -> String {
        let weather = await WeatherService.fetch(city: arguments.city)
        return "Current temperature in \(arguments.city): \(weather.temperature)°F"
    }
}
```

## Apply Liquid Glass styling

Standard components automatically adopt Liquid Glass when compiled with iOS 26 SDK.

```swift
Button("Save Location") { saveLocation() }
    .buttonStyle(.borderedProminent)
    .tint(.pink)
// Automatically renders with glassy, translucent appearance
```

## Control toolbar glass visibility

`.toolbarGlassBackgroundEffectVisibility(_:)`

Explicitly control glass background on navigation elements.

```swift
NavigationStack {
    ContentView()
        .toolbarGlassBackgroundEffectVisibility(.visible)
}
```

## Use Observable in UIKit without manual invalidation

`updateProperties()`

UIKit automatically tracks `@Observable` objects.

```swift
@Observable class ViewModel {
    var title: String = ""
    var isLoading: Bool = false
}

class DetailViewController: UIViewController {
    var viewModel: ViewModel!

    override func updateProperties() {  // NEW lifecycle method
        super.updateProperties()
        titleLabel.text = viewModel.title
        spinner.alpha = viewModel.isLoading ? 1 : 0
        // No setNeedsLayout() required
    }
}
```

## Animate Observable changes without manual layout

`.flushUpdates`

UIKit applies pending updates automatically during animation.

```swift
UIView.animate(withDuration: 0.3, options: [.flushUpdates]) {
    viewModel.isExpanded = true
    // UIKit automatically applies pending updates
}
```

## UIScene lifecycle is required

Apps built with iOS 26 SDK must use UIScene lifecycle. Apps using only `UIApplicationDelegate` without scenes will fail to launch.

## Query user medications

`HKUserAnnotatedMedicationQuery`

HealthKit exposes medication data with appropriate permissions.

```swift
let query = HKUserAnnotatedMedicationQuery(predicate: nil, sortDescriptors: nil) {
    query, medications, error in
    for medication in medications ?? [] {
        print(medication.medicationName)
    }
}
healthStore.execute(query)
```

## New frameworks

- **PaperKit**: Drawing and markup capabilities from Notes/Journal
- **GeoToolbox**: `PlaceDescriptor` for rich location data; geocoding moved from Core Location to MapKit
- **SwiftUI**: Rich text editing in `TextEditor`, 3D charts, `@IncrementalState` for efficient list updates
