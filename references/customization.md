# customization/Appearances
- **Package**: `null`
- **Type**: null

### Usage Examples

#### Imitate material

**Template:**
```html
<tui-textfield>
<label tuiLabel>Input example</label>
<input minlength="5" tuiInput [(ngModel)]="value" />
</tui-textfield>
<label tuiLabel class="tui-space_vertical-4" >
<input size="s" tuiCheckbox type="checkbox" [(ngModel)]="checkbox" />
<small>Checkbox example</small>
</label>
<button tuiButton type="button" > Submit </button>
```
**TypeScript:**
```ts
import {
    ChangeDetectionStrategy,
    Component,
    signal,
    ViewEncapsulation,
} from '@angular/core';
import {FormsModule} from '@angular/forms';
import {
    TuiButton,
    tuiButtonOptionsProvider,
    TuiCheckbox,
    tuiCheckboxOptionsProvider,
    TuiInput,
    tuiTextfieldOptionsProvider,
} from '@taiga-ui/core';

@Component({
    selector: 'tui-wrapper-example-1',
    imports: [FormsModule, TuiButton, TuiCheckbox, TuiInput],
    templateUrl: './index.html',
    styleUrl: './index.less',
    encapsulation: ViewEncapsulation.None,
    changeDetection: ChangeDetectionStrategy.OnPush,
    providers: [
        tuiButtonOptionsProvider({appearance: 'material-button', size: 's'}),
        tuiCheckboxOptionsProvider({appearance: () => 'material-checkbox'}),
        tuiTextfieldOptionsProvider({
            appearance: signal('material-textfield'),
            cleaner: signal(false),
        }),
    ],
})
export class TuiWrapperExample1 {
    protected value = '';
    protected checkbox = false;
}
```
**LESS:**
```less
@import '@taiga-ui/styles/utils';

tui-wrapper-example-1 {
    --tui-background-accent-1: #6200ee;
    --tui-background-accent-1-hover: #6e14ef;
    --tui-background-accent-1-pressed: #6e14ef;
    --tui-text-primary-on-accent-1: #fff;
}

[tuiAppearance][data-appearance='material-textfield'] {
    .transition(~'background, box-shadow');

    background: #f5f5f5;
    outline: none;
    color: rgba(0, 0, 0, 0.87);
    border-radius: 0.25rem 0.25rem 0 0;
    box-shadow: inset 0 -1px #8e8e8e;

    .appearance-hover({
        background: #ececec;
        box-shadow: inset 0 -1px #1f1f1f;
    });

    .appearance-focus({
        background: #dcdcdc;
        box-shadow: inset 0 -2px var(--tui-background-accent-1) !important;

        ~ label {
            --tui-text-primary: var(--tui-background-accent-1);
        }
    });

    &:invalid {
        --tui-background-accent-1: #b00020;

        box-shadow: inset 0 -1px var(--tui-background-accent-1) !important;

        ~ label {
            --tui-text-primary: #b00020 !important;
        }
    }
}

[tuiButton][tuiAppearance][data-appearance='material-button'] {
    .transition(all);

    border-radius: 0.25rem;
    background: var(--tui-background-accent-1);
    color: var(--tui-text-primary-on-accent-1);
    outline: none;
    text-transform: uppercase;
    font-weight: bold;
    box-shadow:
        0 0.1875rem 0.0625rem -0.125rem rgba(0, 0, 0, 0.2),
        0 0.125rem 0.125rem 0 rgba(0, 0, 0, 0.0014),
        0 0.0625rem 0.3125rem 0 rgba(0, 0, 0, 0.12);

    .appearance-hover({
        background: var(--tui-background-accent-1-hover);
        box-shadow: 0 0.125rem 0.25rem -0.0625rem rgba(0, 0, 0, 0.2), 0rem 0.25rem 0.3125rem 0rem rgba(0, 0, 0, 0.14),
        0rem 0.0625rem 0.625rem 0rem rgba(0, 0, 0, 0.12);
    });

    .appearance-active({
        background: var(--tui-background-accent-1-pressed);
        box-shadow: 0 0.3125rem 0.3125rem -0.1875rem rgba(0, 0, 0, 0.2),
        0rem 0.5rem 0.625rem 0.0625rem rgba(0, 0, 0, 0.14), 0rem 0.1875rem 0.875rem 0.125rem rgba(0, 0, 0, 0.12);
    });

    .appearance-focus({
        background: #883df2;
    });
}

[tuiAppearance][data-appearance='material-checkbox'] {
    color: var(--tui-text-primary-on-accent-1);
    border-radius: 0.125rem;
    border: 0.125rem solid rgba(0, 0, 0, 0.54);
    outline: none;

    &::after {
        .transition(all);

        content: '';
        position: absolute;
        inset: -0.625rem;
        border-radius: 100%;
        background: #000;
        opacity: 0;
        transform: scale(0);
    }

    .appearance-hover({
        &:after {
            opacity: 0.05;
            transform: none;
        }
    });

    .appearance-active({
        &:after {
            opacity: 0.1;
            transform: none;
        }
    });

    .appearance-focus({
        &:after {
            opacity: 0.1;
            transform: none;
        }
    });

    &:checked {
        background: var(--tui-background-accent-1);
        border-color: transparent;
    }
}
```


### TypeScript

```ts
import {ClipboardModule} from '@angular/cdk/clipboard';
import {Component, ViewEncapsulation} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {DemoRoute} from '@demo/routes';
import {TuiDemo} from '@demo/utils';
import {TuiLink} from '@taiga-ui/core';

import {TuiWrapperExample1} from './examples/1';

@Component({
    imports: [ClipboardModule, TuiDemo, TuiLink, TuiWrapperExample1],
    templateUrl: './index.html',
    encapsulation: ViewEncapsulation.None,
    changeDetection,
})
export default class Page {
    protected readonly example1 = {
        HTML: import('./examples/1/index.html'),
        LESS: import('./examples/1/index.less'),
        TypeScript: import('./examples/1/index.ts?raw', {with: {loader: 'text'}}),
    };

    protected readonly mixins = [
        '.appearance-hover(@ruleset)',
        '.appearance-active(@ruleset)',
        '.appearance-disabled(@ruleset)',
        '.appearance-focus(@ruleset)',
    ];

    protected readonly routes = DemoRoute;
}
```

---

# customization/Internationalization (i18n)
- **Package**: `null`
- **Type**: null

### Usage Examples

#### Language Switcher

**Template:**
```html
<button appearance="secondary-grayscale" size="s" tuiButton tuiButtonSelect tuiChevron type="button" [(ngModel)]="language" (ngModelChange)="switcher.setLanguage($event)" > {{ language }} <tui-data-list-wrapper *tuiDropdown [items]="languages" />
</button>
```
**TypeScript:**
```ts
import {Component, inject} from '@angular/core';
import {FormsModule} from '@angular/forms';
import {changeDetection} from '@demo/emulate/change-detection';
import {TuiButton, TuiDropdown} from '@taiga-ui/core';
import {TuiLanguageSwitcherService} from '@taiga-ui/i18n';
import {TuiButtonSelect, TuiChevron, TuiDataListWrapper} from '@taiga-ui/kit';

@Component({
    selector: 'tui-i18n-example-1',
    imports: [
        FormsModule,
        TuiButton,
        TuiButtonSelect,
        TuiChevron,
        TuiDataListWrapper,
        TuiDropdown,
    ],
    templateUrl: './index.html',
    styleUrl: './index.less',
    changeDetection,
})
export class TuiI18nExample1 {
    protected readonly switcher = inject(TuiLanguageSwitcherService);
    protected language = this.switcher.language;
    protected readonly languages = [
        'arabic',
        'belarusian',
        'chinese',
        'dutch',
        'english',
        'french',
        'german',
        'hebrew',
        'italian',
        'japanese',
        'kazakh',
        'korean',
        'lithuanian',
        'malay',
        'polish',
        'portuguese',
        'russian',
        'spanish',
        'turkish',
        'ukrainian',
        'vietnamese',
    ];
}
```
**LESS:**
```less
[tuiButton],
tui-data-list-wrapper {
    text-transform: capitalize;
}
```


### TypeScript

```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {TuiDemo} from '@demo/utils';
import {TuiTablePagination} from '@taiga-ui/addon-table';
import {TuiLink} from '@taiga-ui/core';
import {TuiAccordion} from '@taiga-ui/kit';

import {TuiI18nExample1} from './examples/1';

@Component({
    imports: [TuiAccordion, TuiDemo, TuiI18nExample1, TuiLink, TuiTablePagination],
    templateUrl: './index.html',
    changeDetection,
})
export default class Page {
    protected example = {
        base: import('./base.md'),
        dynamic: import('./dynamic.md'),
        esbuild: import('./esbuild.md'),
        custom: import('./custom.md'),
    };

    protected readonly example1 = {
        TypeScript: import('./examples/1/index.ts?raw', {with: {loader: 'text'}}),
        HTML: import('./examples/1/index.html'),
        LESS: import('./examples/1/index.less'),
    };
}
```

---

# customization/Portals
- **Package**: `null`
- **Type**: null
You can easily create your custom portals by extending our abstract classes and put your own portal-host on any layer

### Usage Examples

#### Custom portals

**Template:**
```html
<button iconStart="@tui.plus" size="s" tuiButton type="button" (click)="addTemplate(someTemplate)" > Add </button>
<button appearance="secondary" iconStart="@tui.trash" size="s" tuiButton type="button" class="tui-space_left-3" (click)="removeTemplate()" > Remove </button>
<ng-template #someTemplate>
<div class="template">
<div class="greeting"> Hello Taiga UI <tui-icon icon="@tui.heart" class="icon" />
</div>
</div>
</ng-template>
```
**TypeScript:**
```ts
import {Component, type EmbeddedViewRef, inject, type TemplateRef} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {TuiButton, TuiIcon} from '@taiga-ui/core';

import {CustomPortalService} from './service';

@Component({
    selector: 'tui-portals-example-1',
    imports: [TuiButton, TuiIcon],
    templateUrl: './index.html',
    styleUrl: './index.less',
    changeDetection,
})
export class TuiPortalsExample1 {
    private readonly customPortalService = inject(CustomPortalService);

    protected templates: Array<EmbeddedViewRef<unknown>> = [];

    protected addTemplate(template: TemplateRef<unknown>): void {
        this.templates.push(this.customPortalService.add(template));
    }

    protected removeTemplate(): void {
        this.templates.pop()?.destroy();
    }
}
```
**LESS:**
```less
@import '@taiga-ui/styles/utils';

.wrapper {
    display: flex;
    align-items: center;
}

.template {
    box-shadow: var(--tui-shadow-small);
    padding: 0.5rem;
    margin: 0.5rem;
    border-radius: 0.25rem;
    animation: tuiFadeIn var(--tui-duration) var(--tui-duration);
    animation-fill-mode: backwards;
    background: var(--tui-chart-categorical-01);
    font: var(--tui-typography-body-m);
}

.icon {
    color: var(--tui-chart-categorical-10);
}
```


### TypeScript

```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {TuiDemo} from '@demo/utils';

import {TuiPortalsExample1} from './examples/1';

@Component({
    imports: [TuiDemo, TuiPortalsExample1],
    templateUrl: './index.html',
    changeDetection,
})
export default class Page {
    protected host = import('./examples/setup/create-host.md');
    protected service = import('./examples/setup/create-service.md');
    protected insert = import('./examples/setup/insert-host.md');

    protected readonly example1 = {
        TypeScript: import('./examples/1/index.ts?raw', {with: {loader: 'text'}}),
        HTML: import('./examples/1/index.html'),
        LESS: import('./examples/1/index.less'),
        'portal.ts': import('./examples/1/portal.ts?raw', {with: {loader: 'text'}}),
        'service.ts': import('./examples/1/service.ts?raw', {with: {loader: 'text'}}),
    };
}
```

---

# customization/Variables
- **Package**: `null`
- **Type**: null

### Usage Examples

#### Override example

**Template:**
```html
<div appearance="floating" tuiCardLarge >
<tui-textfield>
<input tuiInput [(ngModel)]="value" />
<label tuiLabel>Input example</label>
</tui-textfield>
<label tuiLabel>
<input tuiCheckbox type="checkbox" [(ngModel)]="checkbox" /> Checkbox example </label>
</div>
```
**TypeScript:**
```ts
import {Component} from '@angular/core';
import {FormsModule} from '@angular/forms';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {TuiCheckbox, TuiInput, TuiLabel} from '@taiga-ui/core';
import {TuiCardLarge} from '@taiga-ui/layout';

@Component({
    selector: 'tui-variables-example-1',
    imports: [FormsModule, TuiCardLarge, TuiCheckbox, TuiInput, TuiLabel],
    templateUrl: './index.html',
    styleUrl: './index.less',
    encapsulation,
    changeDetection,
})
export class TuiVariablesExample1 {
    protected value = '';
    protected checkbox = true;
}
```
**LESS:**
```less
:host {
    --tui-typography-family-text: 'Comic Sans MS', cursive;
    --tui-typography-body-m: bold 1rem/1.5rem var(--tui-typography-family-text);
    --tui-typography-body-s: normal 0.5rem/1.25rem var(--tui-typography-family-text);
    --tui-background-accent-1: #c86dd7;
    --tui-background-accent-1-hover: #a456b1;
    --tui-background-accent-1-pressed: #7f3b8a;
    --tui-text-primary-on-accent-1: #fff;
    --tui-radius-s: 0;
    --tui-radius-m: 0.25rem;
    --tui-height-l: 4.375rem;
}
```


### TypeScript

```ts
import {ClipboardModule} from '@angular/cdk/clipboard';
import {KeyValuePipe} from '@angular/common';
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {DemoRoute} from '@demo/routes';
import {TuiDemo} from '@demo/utils';
import {TuiLink} from '@taiga-ui/core';

import {TuiVariablesExample1} from './examples/1';

@Component({
    imports: [ClipboardModule, KeyValuePipe, TuiDemo, TuiLink, TuiVariablesExample1],
    templateUrl: './index.html',
    changeDetection,
})
export default class Page {
    protected readonly example1 = {
        HTML: import('./examples/1/index.html'),
        LESS: import('./examples/1/index.less'),
    };

    protected readonly vars: Record<string, string> = {
        '--tui-typography-family-display': 'font for headings',
        '--tui-typography-family-text': 'font for text',
        '--tui-radius-xs': 'border radius for smallest items (i.e. small checkbox)',
        '--tui-radius-s': 'border radius for small elements (i.e. tags)',
        '--tui-radius-m': 'default border radius',
        '--tui-radius-l': 'border radius for containers (i.e. island, accordion)',
        '--tui-height-xs': 'smallest elements height (i.e. small button, badges)',
        '--tui-height-s': 'small elements height (i.e. small inputs)',
        '--tui-height-m': 'default elements height (i.e. inputs, buttons)',
        '--tui-height-l': 'large elements height (i.e. inputs, buttons)',
        '--tui-padding-s': 'padding for inputs with size "s"',
        '--tui-padding-m': 'padding for inputs with size "m"',
        '--tui-padding-l': 'padding for inputs with size "l"',
        '--tui-disabled-opacity': 'amount of transparency for disabled elements',
    };

    protected readonly routes = DemoRoute;
}
```

---

# customization/Viewport
- **Package**: `CORE`
- **Type**: customization
TUI_VIEWPORT - define the area relative to which the position constraints will be calculated. Also you can use tuiAsViewport helper instead of token.

### Usage Examples

#### Dropdown

**Template:**
```html
<div class="dropdowns">
<div tuiDropdown="1" tuiDropdownHover class="t1" ></div>
<div tuiDropdown="3" tuiDropdownHover class="t2" ></div>
<div tuiDropdown="2" tuiDropdownHover class="t3" ></div>
<div tuiDropdown="4" tuiDropdownHover class="t4" ></div>
</div>
```
**TypeScript:**
```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {tuiInjectElement} from '@taiga-ui/cdk';
import {tuiAsViewport, TuiDropdown, TuiRectAccessor} from '@taiga-ui/core';

@Component({
    imports: [TuiDropdown],
    templateUrl: './index.html',
    styleUrl: './index.less',
    encapsulation,
    changeDetection,
    providers: [tuiAsViewport(Example)],
})
export default class Example extends TuiRectAccessor {
    private readonly el = tuiInjectElement();

    public readonly type = 'viewport';

    public getClientRect(): DOMRect {
        return this.el.getBoundingClientRect();
    }
}
```
**LESS:**
```less
@import '@taiga-ui/styles/utils';

.dropdowns {
    position: relative;
    display: block;
    block-size: 18.75rem;
    inline-size: 50%;
    resize: both;
    overflow: hidden;
    outline: 0.125rem dotted var(--tui-border-normal);

    @media @tui-tablet {
        inline-size: 100%;
    }
}

.t1,
.t2,
.t3,
.t4 {
    position: absolute;
    inline-size: 3.125rem;
    block-size: 3.125rem;
    background: var(--tui-background-accent-1);
}

.t1 {
    inset-block-start: 0.625rem;
    inset-inline-start: 0.625rem;
}

.t2 {
    inset-block-start: 0.625rem;
    inset-inline-end: 0.625rem;
}

.t3 {
    inset-inline-end: 0.625rem;
    inset-block-end: 0.625rem;
}

.t4 {
    inset-inline-start: 0.625rem;
    inset-block-end: 0.625rem;
}

.t-centered-axis-xy {
    .center-all();
}

.t-direction {
    inline-size: max-content;
    margin-block-end: 1rem;
}
```

#### Dropdown and custom portal

**Template:**
```html
<portal-host class="dropdowns">
<div tuiDropdownHover class="t1" [tuiDropdown]="dropdown" ></div>
<div tuiDropdownHover class="t2" [tuiDropdown]="dropdown" ></div>
<div tuiDropdownHover class="t3" [tuiDropdown]="dropdown" ></div>
<div tuiDropdownHover class="t4" [tuiDropdown]="dropdown" ></div>
</portal-host>
<ng-template #dropdown>
<p> Lorem Ipsum is simply dummy text of the printing and typesetting industry. Lorem Ipsum has been the industry's standard dummy text ever since the 1500s, when an unknown printer took a galley of type and scrambled it to make a type specimen book. It has survived not only five centuries, but also the leap into electronic typesetting, remaining essentially unchanged. It was popularised in the 1960s with the release of Letraset sheets containing Lorem Ipsum passages, and more recently with desktop publishing software like Aldus PageMaker including versions of Lorem Ipsum. </p>
</ng-template>
```
**TypeScript:**
```ts
import {ChangeDetectionStrategy, Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {
    tuiInjectElement,
    TuiPortals,
    TuiPortalService,
    tuiProvide,
    TuiVCR,
} from '@taiga-ui/cdk';
import {
    tuiAsViewport,
    TuiDropdown,
    TuiPopupService,
    type TuiRectAccessor,
} from '@taiga-ui/core';

@Component({
    selector: 'portal-host',
    imports: [TuiVCR],
    template: `
        <ng-content />
        <ng-container tuiVCR />
    `,
    changeDetection: ChangeDetectionStrategy.OnPush,
    providers: [tuiProvide(TuiPortalService, TuiPopupService), tuiAsViewport(PortalHost)],
})
class PortalHost extends TuiPortals implements TuiRectAccessor {
    private readonly el = tuiInjectElement();

    public readonly type = 'viewport';

    public getClientRect(): DOMRect {
        return this.el.getBoundingClientRect();
    }
}

@Component({
    imports: [PortalHost, TuiDropdown],
    templateUrl: './index.html',
    styleUrl: '../1/index.less',
    encapsulation,
    changeDetection,
    providers: [TuiPopupService],
})
export default class Example {}
```

#### Hint

**Template:**
```html
<tui-segmented class="t-direction"> @for (direction of directions; track direction) { <label>
<input name="radio" type="radio" [value]="direction" [(ngModel)]="selected" /> {{ direction }} </label> } </tui-segmented>
<portal-host class="dropdowns">
<button tuiButton type="button" class="t-centered-axis-xy" [tuiHint]="template" [tuiHintDirection]="selected" [tuiHintManual]="hintShown" (click)="toggleHint()" > Hint </button>
</portal-host>
<ng-template #template> Use <a appearance="action-grayscale" tuiLink tuiTheme="dark" class="link" > Hint </a>
</ng-template>
```
**TypeScript:**
```ts
import {ChangeDetectionStrategy, Component} from '@angular/core';
import {FormsModule} from '@angular/forms';
import {changeDetection} from '@demo/emulate/change-detection';
import {encapsulation} from '@demo/emulate/encapsulation';
import {tuiInjectElement} from '@taiga-ui/cdk';
import {
    tuiAsViewport,
    TuiButton,
    TuiHint,
    type TuiHintDirection,
    TuiLink,
    type TuiRectAccessor,
} from '@taiga-ui/core';
import {TuiSegmented} from '@taiga-ui/kit';

@Component({
    selector: 'portal-host',
    template: '<ng-content />',
    changeDetection: ChangeDetectionStrategy.OnPush,
    providers: [tuiAsViewport(PortalHost)],
})
class PortalHost implements TuiRectAccessor {
    private readonly el = tuiInjectElement();

    public readonly type = 'viewport';

    public getClientRect(): DOMRect {
        return this.el.getBoundingClientRect();
    }
}

@Component({
    imports: [FormsModule, PortalHost, TuiButton, TuiHint, TuiLink, TuiSegmented],
    templateUrl: './index.html',
    styleUrl: '../1/index.less',
    encapsulation,
    changeDetection,
})
export default class Example {
    protected hintShown = false;

    protected directions: TuiHintDirection[] = ['top', 'start', 'end', 'bottom'];

    protected selected = this.directions[0]!;

    protected toggleHint(): void {
        this.hintShown = !this.hintShown;
    }
}
```


### TypeScript

```ts
import {Component} from '@angular/core';
import {changeDetection} from '@demo/emulate/change-detection';
import {TuiDemo} from '@demo/utils';

@Component({
    imports: [TuiDemo],
    templateUrl: './index.html',
    changeDetection,
})
export default class Page {
    protected readonly providers = import('./examples/import/providers.md');

    protected examples = ['Dropdown', 'Dropdown and custom portal', 'Hint'];
}
```
