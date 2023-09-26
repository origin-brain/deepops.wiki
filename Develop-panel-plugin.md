We have created a `candlestick1` panel in previous doc, in this doc, let's see some key points in it.


## index.ts

First open `index.ts` in `DATAV_ROOT/ui/src/views/dashboard/plugins/external/panel/candlestick1`, you shoud see below content: 

```js
import { PanelPluginComponents } from "types/plugins/plugin";
import PanelComponent, { mockDataForTestDataDs } from "./Panel";
import PanelEditor from "./Editor";
import OverrideEditor, { OverrideRules, getOverrideTargets } from "./OverrideEditor";

const panelComponents: PanelPluginComponents = {
    panel: PanelComponent,
    editor: PanelEditor,
    overrideEditor: OverrideEditor,
    overrideRules: OverrideRules,
    getOverrideTargets: getOverrideTargets,
    mockDataForTestDataDs: mockDataForTestDataDs
}

export default  panelComponents
```

This file export all the api of `candlestick1` plugin that Datav requires, including: 

- `panel`: the main panel component, used for render this panel
- `editor`: when you open the panel editor, the options pane in the right is rendered with this

<img width="516" alt="image" src="https://github.com/data-observe/datav/assets/7036754/614d901b-06d7-4ffb-977d-a2d639644117">

As show above, this options editor is rendered by our `editor` component, but you should notice that first three sections (`Basic Setting`, `Built-in plugins`, `External plugins`) are common settings, they are not defined in each plugins but in `ui/src/views/dashboard/edit-panel/PanelSettings.tsx`. 

- `overrideEditor`: This defines the **overrides items** in the overrides editor for panel

<img src="https://github.com/data-observe/datav/assets/7036754/6657936c-c2af-4682-8ccb-293fea8d19de" width="500" />

The override editor skeleton is defined in ``ui/src/views/dashboard/edit-panel/PanelOverrides.tsx`

- `overrideRules`:  defines the **overrides rule names** in the overrides editor for panel

<img src="https://github.com/data-observe/datav/assets/7036754/34e1124e-2f29-4b99-a325-5d480e91c7cf" width="500" />

- `getOverrideTargets`: defines the **overrides target names** in the overrides editor for panel

<img src="https://github.com/data-observe/datav/assets/7036754/5bc32f10-8832-40e8-8783-d252a847b8df" width="500" />

- `mockDataForTestDataDs`: provide mock data for TestData datasource, in most cases this should be SeriesData format, including our `candlestick1` panel

<img src="https://github.com/data-observe/datav/assets/7036754/d8e1afe3-9c83-43db-9173-ad57b2981524" width="500" />

## Editor.tsx

### Force panel to rebuild

Sometimes, change an option can not trigger the chart library which panel uses to re-render, so we need a way to rebuild the panel and chart library :

```js
dispatch(PanelForceRebuildEvent + panel.id)
```

### Some editior components

Datav has provide a lot of components for you to use in your own plugins, such as ThresholdEditor, some of them are placed in `ui/src/views/dashboard/plugins/components`, and others are defined at `ui/src/components`, you can search built-in panels for detail usage.

<img width="260" alt="image" src="https://github.com/data-observe/datav/assets/7036754/0f0ef512-08fe-4882-9c22-82679e72776e">

**These components can also be used in OverrideEdtiro.**





