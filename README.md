# Wealth Map Design System

Reusable SwiftUI design tokens, view styles, and generic UI components for Wealth Map apps.

The package is intentionally small: it ships one Swift Package Manager library product named `DesignSystem`, has no third-party dependencies, and targets iOS 17+.

## Installation

Add the package in Xcode:

1. Open your app project.
2. Select **File > Add Package Dependencies**.
3. Enter the repository URL:

```text
https://github.com/bijuvarghese/wealth-map-design-system.git
```

Or add it to `Package.swift`:

```swift
.package(url: "https://github.com/bijuvarghese/wealth-map-design-system.git", branch: "main")
```

Then add the `DesignSystem` product to your app target and import it where needed:

```swift
import DesignSystem
import SwiftUI
```

## Requirements

- iOS 17+
- Swift tools version 6.0
- SwiftUI

## Quick Start

```swift
import DesignSystem
import SwiftUI

struct DashboardSummaryView: View {
    var body: some View {
        VStack(alignment: .leading, spacing: DesignTokens.Spacing.section) {
            SectionHeader("Portfolio", subtitle: "Updated today") {
                StatusBadge("Healthy", style: .success)
            }

            MetricCard(
                title: "Net Worth",
                value: "$842,150",
                subtitle: "+4.2% this month"
            ) {
                IconBadge(systemImage: "chart.line.uptrend.xyaxis")
            }

            Card {
                VStack(spacing: DesignTokens.Spacing.standard) {
                    MetricRow(
                        title: "Brokerage",
                        value: "$312,400",
                        subtitle: "Taxable investments",
                        tint: DesignTokens.ColorToken.info
                    )

                    MetricRow(
                        title: "Emergency Fund",
                        value: "$24,000",
                        subtitle: "6 months saved",
                        tint: DesignTokens.ColorToken.success
                    )
                }
            }

            ActionButton("Add Account", systemImage: "plus") {
                // Present account connection flow.
            }
        }
        .padding(DesignTokens.Spacing.section)
    }
}
```

## Design Tokens

Use `DesignTokens` instead of hard-coded color, typography, spacing, shape, and elevation values. Tokens are grouped by purpose:

| Token group | Purpose |
| --- | --- |
| `DesignTokens.ColorToken` | Brand, semantic, text, surface, and status colors. |
| `DesignTokens.Typography` | Display, amount, body, caption, widget, and compact fonts. |
| `DesignTokens.Spacing` | Standard spacing values for sections, cards, pills, and inline layout. |
| `DesignTokens.Shape` | Shared corner radii for cards, controls, and compact elements. |
| `DesignTokens.Elevation` | Shared card shadow color, radius, and offsets. |
| `DesignTokens.Icon` | Shared icon sizing, currently including status indicator size. |

Example:

```swift
Text("Available Cash")
    .font(DesignTokens.Typography.headline)
    .foregroundStyle(DesignTokens.ColorToken.textPrimary)
    .padding(DesignTokens.Spacing.standard)
```

## Components

### ActionButton

A full-width prominent SwiftUI button tinted with the Wealth Map brand color.

```swift
ActionButton("Connect Account", systemImage: "link") {
    connectAccount()
}
```

### AmountText

Formats an already-prepared amount string with monospaced digits. Pass `isNegative: true` to use the danger color.

```swift
AmountText("$12,450")
AmountText("-$320", isNegative: true)
AmountText("$842,150", font: DesignTokens.Typography.displayTitle)
```

### Card

A generic material-backed card with shared padding, corner radius, and elevation.

```swift
Card {
    VStack(alignment: .leading) {
        Text("Total Assets")
        AmountText("$910,000")
    }
}
```

Use `contentPadding` when a card needs custom internal spacing:

```swift
Card(contentPadding: EdgeInsets(top: 16, leading: 20, bottom: 16, trailing: 20)) {
    Text("Custom padding")
}
```

### ChartLegend

A compact legend item with a colored dot and caption text.

```swift
HStack {
    ChartLegend("Assets", color: DesignTokens.ColorToken.success)
    ChartLegend("Debt", color: DesignTokens.ColorToken.danger)
}
```

### EmptyState

A centered empty-state block with an SF Symbol, title, message, and optional action content.

```swift
EmptyState(
    title: "No accounts yet",
    message: "Connect an account to start building your wealth map.",
    systemImage: "tray"
) {
    ActionButton("Connect Account", systemImage: "plus") {
        connectAccount()
    }
}
```

Use the simpler initializer when no action is needed:

```swift
EmptyState(title: "Nothing here", message: "Try changing your filters.")
```

### FormCardRow

Wraps form or list row content in standard card padding/background and clears the list row background.

```swift
List {
    FormCardRow {
        Toggle("Include retirement accounts", isOn: $includeRetirement)
    }
}
```

### IconBadge

A 32 x 32 SF Symbol badge with a tinted background.

```swift
IconBadge(systemImage: "banknote", tint: DesignTokens.ColorToken.success)
```

### MetricCard

A card for dashboard-level metrics. It supports an optional subtitle, tint, and accessory view.

```swift
MetricCard(
    title: "Monthly Savings",
    value: "$3,200",
    subtitle: "18% of income",
    tint: DesignTokens.ColorToken.success
) {
    MiniStatBadge(title: "Goal", value: "82%")
}
```

For a simple metric, omit the accessory:

```swift
MetricCard(title: "Debt", value: "$41,000", subtitle: "Down 6%")
```

### MetricRow

A horizontal metric row with a status dot, title, value, optional subtitle, tint, and optional trailing content.

```swift
MetricRow(
    title: "401(k)",
    value: "$185,000",
    subtitle: "Retirement",
    tint: DesignTokens.ColorToken.info
) {
    StatusBadge("On Track", style: .success)
}
```

For a simple row, omit the trailing view:

```swift
MetricRow(title: "Cash", value: "$24,000", subtitle: "Emergency fund")
```

### MiniStatBadge

A small label/value badge for dense dashboard metadata.

```swift
MiniStatBadge(title: "APY", value: "4.25%", tint: DesignTokens.ColorToken.info)
```

### SectionHeader

A section title with optional subtitle and optional trailing content.

```swift
SectionHeader("Accounts", subtitle: "Synced 2 min ago") {
    Button("Edit") {
        editAccounts()
    }
}
```

For a simple section title:

```swift
SectionHeader("Insights")
```

### StatusBadge

A pill badge for compact status labels.

```swift
StatusBadge("Connected")
StatusBadge("On Track", style: .success)
StatusBadge("Review", style: .warning)
StatusBadge("Failed", style: .danger)
```

Built-in styles:

| Style | Suggested use |
| --- | --- |
| `.accent` | Default branded state. |
| `.success` | Healthy, connected, complete, or positive state. |
| `.warning` | Needs attention or incomplete state. |
| `.danger` | Error, failed, negative, or destructive state. |

Create a custom style when needed:

```swift
let pausedStyle = StatusBadgeStyle(
    foreground: .purple,
    background: .purple.opacity(0.12),
    border: .purple.opacity(0.25)
)

StatusBadge("Paused", style: pausedStyle)
```

## View Styles

### cardBackground()

Applies the same material, radius, and shadow used by `Card` to any custom view.

```swift
VStack(alignment: .leading) {
    Text("Custom row")
    Text("Uses shared card styling")
}
.padding(DesignTokens.Spacing.standard)
.cardBackground()
```

## Token Catalog Validation

`TokenCatalogValidation` validates external token catalog JSON before it is used by Wealth Map tooling. It checks for required token categories, required platform mappings, duplicate token names, missing accessibility notes, and sensitive content.

```swift
let report = try TokenCatalogValidation.validateCatalog(data: catalogData)

if report.isValid {
    // Safe to import catalog.
} else {
    print(report.missingCategories)
    print(report.tokensMissingPlatformMappings)
}
```

Expected top-level JSON shape:

```json
{
  "tokens": [
    {
      "name": "brand.primary",
      "category": "brandColor",
      "description": "Primary brand color.",
      "value": "#9E1487",
      "platformValues": {
        "ios": "DesignTokens.ColorToken.brandPrimary",
        "android": "brandPrimary",
        "web": "--color-brand-primary"
      },
      "accessibilityNotes": "Use with sufficient contrast for text."
    }
  ]
}
```

Required categories:

- `brandColor`
- `semanticColor`
- `typography`
- `spacing`
- `shape`
- `elevation`
- `iconSizing`
- `chartStatusColor`
- `motionIntent`

Required platforms:

- `ios`
- `android`
- `web`

## Development

Clone the package and build it locally:

```sh
git clone https://github.com/bijuvarghese/wealth-map-design-system.git
cd wealth-map-design-system
xcodebuild -scheme DesignSystem -destination 'generic/platform=iOS' build
```

This package is iOS-only. A plain `swift build` compiles for the host macOS platform and can fail on SwiftUI availability checks, so use an iOS destination when validating locally.
