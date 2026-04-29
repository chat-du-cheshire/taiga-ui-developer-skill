---
name: taiga-ui-developer
description: Use when building Angular UI with Taiga UI component library. Trigger when creating components, forms, layouts, tables, charts, or mobile views using Taiga UI, or when importing Tui* symbols, configuring TuiRoot/provideTaiga, or troubleshooting Taiga UI compilation errors.
---

# Taiga UI Developer Guidelines

1. Always check the **Import Map** before writing any import statement. Wrong package imports are the #1 cause of compilation errors. Read [import-map.md](references/import-map.md)

2. When generating code, use `ChangeDetectionStrategy.OnPush` on all components. Do NOT copy `@demo/emulate/*` imports from demo code.

3. Once you finish generating code, run `ng build` to ensure there are no build errors. Fix all errors before proceeding.

4. Use Taiga UI CDK types (`TuiDay`, `TuiMonth`, `TuiTime`, etc.) for date/time values, not native `Date` or plain numbers.

5. No arrow functions in template expressions. Move logic to component class as getters or methods.

## Project Setup

When setting up a new project with Taiga UI or adding Taiga UI to an existing project, consult the setup guide:

- **Installation, styles, assets, TuiRoot, provideTaiga**: Read [getting-started.md](references/getting-started.md)

## Code Generation Rules

Before returning ANY generated component code, verify all items in the checklist:

- **Checklist and common mistakes**: Read [checklist.md](references/checklist.md)

## Import Map

The import map is **critical** for correct code generation. Always check which package exports each `Tui*` symbol before writing imports.

- **Full import map for all packages** (`@taiga-ui/core`, `kit`, `cdk`, `layout`, addons): Read [import-map.md](references/import-map.md)

## Core Components

When working with fundamental UI elements from `@taiga-ui/core`:

- **Button, Icon, Link, Loader, Label, Title, Notification, Textfield, Input, Checkbox, Radio, Slider, Scrollbar, Cell, DataList, Calendar, Carousel, Expand, Error, SpinButton**: Read [core-components.md](references/core-components.md)

## Kit Components - Form Inputs

When building forms with specialized input components from `@taiga-ui/kit`:

- **ComboBox, Select, MultiSelect, InputChip, InputColor, InputDate, InputDateMulti, InputDateRange, InputDateTime, InputFiles, InputInline, InputMonth, InputMonthRange, InputNumber, InputPhone, InputPhoneInternational, InputPin, InputRange, InputSlider, InputTime, InputYear, Textarea**: Read [kit-form-inputs.md](references/kit-form-inputs.md)

## Kit Components - Data Display

When displaying data, status, or content with `@taiga-ui/kit` components:

- **Accordion, Avatar, Badge, BadgeNotification, BadgedContent, Block, Breadcrumbs, Chip, Comment, Compass, Copy, Counter, ItemsWithMore, Like, LineClamp, Message, Pin, Preview, ProgressBar, ProgressCircle, Pulse, Push, Rating, Status, Stepper, Timeline, Toast, Tooltip**: Read [kit-data-display.md](references/kit-data-display.md)

## Kit Components - Navigation and Layout Helpers

When building navigation, filtering, and interactive list patterns:

- **Tabs, Pager, Pagination, Segmented, Tree, Drawer, ActionBar, Filter, Confirm, RadioList, Range, Switch, ShrinkWrap**: Read [kit-navigation.md](references/kit-navigation.md)

## Layout Components

When building page layouts, cards, headers, navigation shells, and search with `@taiga-ui/layout`:

- **AppBar, BlockDetails, BlockStatus, CardLarge, CardMedium, CardCollapsed, CardRow, DynamicHeader, ElasticContainer, FloatingContainer, Form, Header, InputSearch, ItemGroup, List, Navigation, PdfViewer, Search, Slides, Surface**: Read [layout-components.md](references/layout-components.md)

## Charts

When adding data visualizations from `@taiga-ui/addon-charts`:

- **ArcChart, Axes, Bar, BarChart, BarSet, ChartHint, LegendItem, LineChart, LineDaysChart, PieChart, RingChart**: Read [charts.md](references/charts.md)

## Commerce

When working with payment, currency, and money-related features from `@taiga-ui/addon-commerce`:

- **InputCard, InputCardGroup, ThumbnailCard, Amount pipe, Currency pipe, FormatCard pipe**: Read [commerce.md](references/commerce.md)

## Mobile

When building mobile-specific experiences from `@taiga-ui/addon-mobile`:

- **BottomSheet, MobileCalendar, MobileCalendarDropdown, PullToRefresh, SheetDialog, SwipeActions, TabBar, DropdownMobile, DropdownSheet, ElasticSticky, ResponsiveDialog, Ripple, Touchable**: Read [mobile.md](references/mobile.md)

## Table

When building data tables from `@taiga-ui/addon-table`:

- **Table, TableFilters, TablePagination, Reorder**: Read [table.md](references/table.md)

## Directives

When using Taiga UI directives for behavior, appearance, dropdowns, hints, and DOM utilities:

- **Appearance, Dropdown, DropdownContext, DropdownHover, DropdownOpen, DropdownSelection, Hint, HintDescribe, HintManual, HintPointer, Theme, ActiveZone, Animated, AutoFocus, CopyProcessor, DateFormat, Element, Fade, FluidTypography, Highlight, HoveredChange, Media, NumberFormat, Pan, Present, ProgressSegmented, Resizer, Ripple, Sensitive, Shimmer, Skeleton, Swipe, Touchable, Truncate, Validator, ValueChanges, Zoom**: Read [directives.md](references/directives.md)

## Pipes

When using Taiga UI pipes for data transformation in templates:

- **Amount, Currency, Decimal, Emails, Filter, FilterByInput, Flag, FormatCard, FormatNumber, HideSelected, Initials, Mapper, Obfuscate, SortCountries, Stringify, StringifyContent, AutoColor**: Read [pipes.md](references/pipes.md)

## Utils and Tokens

When using utility functions and injection tokens:

- **DOM utils, format utils, Math utils, Miscellaneous utils, Tokens (TUI_DARK_MODE, breakpoints, dialogs, etc.)**: Read [utils-tokens.md](references/utils-tokens.md)

## Customization

When customizing Taiga UI appearance, theming, i18n, or viewport behavior:

- **Appearances, Internationalization (i18n), Portals, CSS Variables, Viewport**: Read [customization.md](references/customization.md)
