# utils/DOM utils
- **Package**: `CDK`
- **Type**: components/utils

### How to Use (Import)

```ts
import {isElementAtPoint} from '@taiga-ui/cdk';

//...
isAtPoint = isElementAtPoint(element, point.x, point.y);
//...
```

### TypeScript

```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {TuiDemo} from '@demo/utils';
import {TuiLink} from '@taiga-ui/core';

@Component({
    imports: [TuiDemo, TuiLink],
    templateUrl: './index.html',
    styleUrl: './index.less',
    changeDetection,
})
export default class Page {
    protected readonly component = import('./examples/import/import.md');
}
```

### LESS

```less
@import '@taiga-ui/styles/utils';

.description-header {
    font: var(--tui-typography-body-l);
    font-weight: bold;
    line-height: 2.875rem;
    block-size: 2.1875rem;
}
```
