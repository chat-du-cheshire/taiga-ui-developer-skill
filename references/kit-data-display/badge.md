# components/Badge
- **Package**: `KIT`
- **Type**: components
Component for displaying text, pictures and icons.

### Example

```html
<p> @if (contentType === 'with icon') { <span iconStart="@tui.check" tuiBadge [appearance]="appearance" [size]="size" >
<div tuiFade>Taiga UI</div>
</span> } @if (contentType === 'text') { <span tuiBadge [appearance]="appearance" [size]="size" > Taiga UI </span> } @if (contentType === 'image') { <img alt="market" src="assets/images/avatar.jpg" tuiBadge [appearance]="appearance" [size]="size" /> } </p>
```

### API - Inputs

| Property | Type | Description |
|----------|-----|----------|
| [size] | `TuiSizeL` | Size |
| [appearance] | `TuiStatus` | Appearance |

### Usage Examples

#### Basic

**Template:**
```html
<div tuiBadge>Default</div>
<div appearance="primary" tuiBadge > Primary </div>
<div appearance="accent" tuiBadge > Accent </div>
<div appearance="positive" tuiBadge tuiStatus > Success </div>
<div appearance="negative" tuiBadge tuiStatus > Error </div>
<div appearance="warning" tuiBadge tuiStatus > Warning </div>
<div appearance="warning" tuiBadge > Warning </div>
<div appearance="neutral" tuiBadge > Neutral </div>
<div appearance="info" tuiBadge > Info </div>
<p>Custom status</p>
<div tuiBadge tuiStatus="var(--tui-chart-categorical-09)" [style.background]="'var(--tui-chart-categorical-01)'" > Custom </div>
<p>Use CSS for support colors</p> @for (_ of '-'.repeat(20); track $index) { <div tuiBadge [style.background]="`var(--tui-chart-categorical-${$index.toString().padStart(2, '0')})`" > Taiga </div> } <p>Sizes</p>
<div appearance="positive" size="xl" tuiBadge tuiStatus > Success </div>
<div appearance="positive" size="l" tuiBadge tuiStatus > Success </div>
<div appearance="positive" size="m" tuiBadge tuiStatus > Success </div>
<div appearance="positive" size="s" tuiBadge tuiStatus > Success </div>
```
**TypeScript:**
```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {TuiBadge, TuiStatus} from '@taiga-ui/kit';

@Component({
    imports: [TuiBadge, TuiStatus],
    templateUrl: './index.html',
    styleUrl: './index.less',
    encapsulation,
    changeDetection,
})
export default class Example {}
```
**LESS:**
```less
[tuiBadge] {
    margin: 0.5rem;
}
```

#### Sizes

**Template:**
```html
<div appearance="primary" size="xl" tuiBadge > x-large </div>
<div appearance="primary" size="l" tuiBadge class="tui-space_left-1" > large </div>
<div appearance="primary" size="m" tuiBadge class="tui-space_left-1" > medium </div>
<div appearance="primary" size="s" tuiBadge class="tui-space_left-1" > small </div>
```
**TypeScript:**
```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {TuiBadge} from '@taiga-ui/kit';

@Component({
    imports: [TuiBadge],
    templateUrl: './index.html',
    encapsulation,
    changeDetection,
})
export default class Example {}
```

#### Content type (mobile platform)

**Template:**
```html
<div tuiPlatform="ios">
<h4 class="tui-space_vertical-1">Value with icon</h4>
<div appearance="primary" iconStart="@tui.box" size="xl" tuiBadge > x-large </div>
<div appearance="primary" iconStart="@tui.box" size="l" tuiBadge class="tui-space_left-1" > large </div>
<div appearance="primary" iconStart="@tui.box" size="m" tuiBadge class="tui-space_left-1" > medium </div>
<div appearance="primary" iconStart="@tui.box" size="s" tuiBadge class="tui-space_left-1" > small </div>
</div>
<div tuiPlatform="ios">
<h4 class="tui-space_top-3 tui-space_bottom-1">Icon only</h4>
<tui-icon appearance="accent" iconStart="@tui.box" size="xl" tuiBadge />
<tui-icon appearance="accent" iconStart="@tui.box" size="l" tuiBadge class="tui-space_left-1" />
<tui-icon appearance="accent" iconStart="@tui.box" size="m" tuiBadge class="tui-space_left-1" />
<tui-icon appearance="accent" iconStart="@tui.box" size="s" tuiBadge class="tui-space_left-1" />
</div>
<div tuiPlatform="ios">
<h4 class="tui-space_top-3 tui-space_bottom-1">Image</h4>
<img alt="market" size="xl" src="assets/images/avatar.jpg" tuiBadge />
<img alt="market" size="l" src="assets/images/avatar.jpg" tuiBadge class="tui-space_left-1" />
<img alt="market" size="m" src="assets/images/avatar.jpg" tuiBadge class="tui-space_left-1" />
<img alt="market" size="s" src="assets/images/avatar.jpg" tuiBadge class="tui-space_left-1" />
</div>
```
**TypeScript:**
```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {TuiPlatform} from '@taiga-ui/cdk';
import {TuiBadge} from '@taiga-ui/kit';

@Component({
    imports: [TuiBadge, TuiPlatform],
    templateUrl: './index.html',
    styleUrl: './index.less',
    encapsulation,
    changeDetection,
})
export default class Example {}
```
**LESS:**
```less
:host {
    display: block;
    min-inline-size: 18rem;
}
```

#### Long value

**Template:**
```html
<div appearance="primary" size="xl" tuiBadge class="badge" >
<div tuiFade>Very long value in badge</div>
</div>
<div appearance="accent" iconStart="@tui.box" size="l" tuiBadge class="badge tui-space_top-3" >
<div class="t-ellipsis">Very long value in badge</div>
</div>
```
**TypeScript:**
```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {TuiBadge, TuiFade} from '@taiga-ui/kit';

@Component({
    imports: [TuiBadge, TuiFade],
    templateUrl: './index.html',
    styleUrl: './index.less',
    encapsulation,
    changeDetection,
})
export default class Example {}
```
**LESS:**
```less
.badge {
    max-inline-size: 10rem;
}

.t-ellipsis {
    overflow: hidden;
    text-overflow: ellipsis;
}
```

#### Customization

**Template:**
```html
<div appearance="custom" iconStart="@tui.lock" size="xl" tuiBadge class="custom-1" > 10 000 000 $ </div>
<div appearance="custom" size="xl" tuiBadge class="custom-2 tui-space_left-3" > Taiga </div>
```
**TypeScript:**
```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {TuiBadge} from '@taiga-ui/kit';

@Component({
    imports: [TuiBadge],
    templateUrl: './index.html',
    styleUrl: './index.less',
    encapsulation,
    changeDetection,
})
export default class Example {}
```
**LESS:**
```less
@import '@taiga-ui/styles/utils.less';

.custom-1 {
    .gradient(#0094cf, #24c0ff);

    box-shadow: var(--tui-shadow-small);
}

.custom-2 {
    .gradient(#c86dd7, #3023ae);
}
```

#### Options with DI

**Template:**
```html
<div tuiBadge>10 000 000 $</div>
```
**TypeScript:**
```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {TuiBadge, tuiBadgeOptionsProvider} from '@taiga-ui/kit';

@Component({
    imports: [TuiBadge],
    templateUrl: './index.html',
    encapsulation,
    changeDetection,
    providers: [tuiBadgeOptionsProvider({appearance: 'primary'})],
})
export default class Example {}
```


### TypeScript

```ts
import {Component} from '@angular/core';
import {FormsModule} from '@angular/forms';
import {changeDetection} from '@demo/emulate/change-detection';
import {TuiDemo} from '@demo/utils';
import {type TuiSizeS, type TuiSizeXL} from '@taiga-ui/core';
import {TuiBadge, TuiFade, TuiRadioList} from '@taiga-ui/kit';

@Component({
    imports: [FormsModule, TuiBadge, TuiDemo, TuiFade, TuiRadioList],
    templateUrl: './index.html',
    changeDetection,
})
export default class Page {
    protected readonly appearanceVariants = [
        '',
        'accent',
        'primary',
        'custom',
        'positive',
        'negative',
        'warning',
        'info',
        'neutral',
    ];

    protected appearance = this.appearanceVariants[0]!;

    protected readonly sizeVariants: ReadonlyArray<TuiSizeS | TuiSizeXL> = [
        's',
        'm',
        'l',
        'xl',
    ];

    protected size = this.sizeVariants[1]!;

    protected contentTypeVariants = ['text', 'with icon', 'image'];
    protected contentType = this.contentTypeVariants[0]!;

    protected readonly examples = [
        'Basic',
        'Sizes',
        'Content type (mobile platform)',
        'Long value',
        'Customization',
        'Options with DI',
    ];
}
```
