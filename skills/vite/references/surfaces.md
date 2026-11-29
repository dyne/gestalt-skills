# Apply design feedback to a route

Start with the route and what its visitor came to do. A surface can **Persuade**
(decide and act), **Operate** (complete a task), **Read** (understand something),
or **Experience** (explore the work itself). A product landing page may Persuade
while its docs index serves Read. These terms describe visitor goals. Vite's
`--mode` selects build-time configuration.

Use the project's brief, current UI, and existing components to interpret the
request. If `$impeccable` is in use, reuse its product context, design direction,
and matching surface brief. Vite can apply the same vocabulary independently.
Dev server, HMR, library, and build configuration tasks can proceed directly
through the core or advanced Vite workflow.

| Design request | Where to act and what to check |
| --- | --- |
| **Shape** a new surface or **critique** an existing one | Identify the visitor's task and the route, component, or theme slot that owns it. For a plan or review, return the proposed change or finding before implementation. |
| **Distill**, **clarify**, or **polish** a page | Edit the owning template, copy, or scoped styles. For a refinement, keep the existing visual identity and behavior. On VitePress, check that a home-page style still leaves guide headings and navigation readable. |
| **Adapt** a layout | Adjust the component's layout at the width where it breaks. Check the same task at narrow and wide widths, including keyboard access when navigation collapses. |
| **Extract** shared tokens or components | Move repeated values to the existing theme or shared source module. A landing page and docs built separately can consume the same tokens while each build emits assets under its own base. |
| **Audit** or **optimize** a slow route | Audit the built route for the reported symptom. To optimize, trace a costly image, font, or script request to its source import and compare the same route under the same conditions after the change. For slow HMR or builds, measure the dev server or build instead. |

When both skills are active, use one production preview at the deployment base.
In the same desktop and mobile inspection, check the intended visitor action
alongside asset requests, navigation, and any hydration errors. Reuse those
observations for both workflows. Batch visual fixes and confirm once if needed.
