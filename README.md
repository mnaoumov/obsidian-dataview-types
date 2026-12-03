# @mnaoumov/obsidian-dataview

[![Buy Me a Coffee](https://img.shields.io/badge/Buy%20Me%20a%20Coffee-ffdd00?logo=buy-me-a-coffee&logoColor=black)](https://www.buymeacoffee.com/mnaoumov) [![npm version](https://img.shields.io/npm/v/@mnaoumov/obsidian-dataview)](https://www.npmjs.com/package/@mnaoumov/obsidian-dataview) [![npm downloads](https://img.shields.io/npm/dm/@mnaoumov/obsidian-dataview)](https://www.npmjs.com/package/@mnaoumov/obsidian-dataview) [![CI](https://img.shields.io/github/actions/workflow/status/mnaoumov/obsidian-dataview-types/ci.yml?branch=main&label=CI)](https://github.com/mnaoumov/obsidian-dataview-types/actions/workflows/ci.yml) [![Coverage: 100%](https://img.shields.io/badge/coverage-100%25-brightgreen)](https://github.com/mnaoumov/obsidian-dataview-types) [![License](https://img.shields.io/github/license/mnaoumov/obsidian-dataview-types)](https://github.com/mnaoumov/obsidian-dataview-types/blob/main/LICENSE) [![Node.js](https://img.shields.io/node/v/@mnaoumov/obsidian-dataview)](https://nodejs.org/) [![Types](https://img.shields.io/npm/types/@mnaoumov/obsidian-dataview)](https://www.npmjs.com/package/@mnaoumov/obsidian-dataview)

Working TypeScript types for the [Dataview](https://github.com/blacksmithgu/obsidian-dataview) plugin's API, plus its `getAPI` / `isPluginEnabled` helpers. It replaces the [`obsidian-dataview`](https://www.npmjs.com/package/obsidian-dataview) npm package, whose declarations do not compile in a consuming project.

## Installation

```bash
npm install @mnaoumov/obsidian-dataview
```

`obsidian` is a peer dependency, and so are the `@codemirror/state`, `@codemirror/view` and `@lezer/common` versions it brings. `@obsidian-typings/obsidian-public-latest` is an optional peer: `typings/obsidian-ex` augments its `PluginsPluginsRecord` with the `Dataview` plugin. Each build of that file augments the matching copy of `obsidian-typings`: the ESM declarations augment its ESM copy, and the CommonJS ones its CommonJS copy. So it takes effect when your program loads `obsidian-typings` in the format your own code is in. A `node16` or `nodenext` ES-module project that lists the package in `compilerOptions.types` loads only the CommonJS copy, so there `app.plugins.plugins.dataview` stays a plain `Plugin`. Load it with an ESM import instead, as the `obsidian-typings` README describes under "Extend with your own typings". `getAPI(app)` is typed the same in every setup.

## Usage

```ts
import type { DataviewApi } from '@mnaoumov/obsidian-dataview';
import type { DataviewInlineApi } from '@mnaoumov/obsidian-dataview/api/inline-api';

import {
  getAPI,
  isPluginEnabled
} from '@mnaoumov/obsidian-dataview';

if (isPluginEnabled(this.app)) {
  const dataviewApi: DataviewApi | undefined = getAPI(this.app);
}
```

The package root exports every type `Dataview`'s own `index` exports, and implements `getAPI` and `isPluginEnabled` the way upstream does. Each of upstream's declaration modules is a subpath of the same name: `obsidian-dataview/lib/api/inline-api` is `@mnaoumov/obsidian-dataview/api/inline-api`. The subpaths carry types only.

### Coming from `@mnaoumov/obsidian-lib`

The types lived in `@mnaoumov/obsidian-lib` and `obsidian-dev-utils` as `@types/dataview/*`. To switch, drop that prefix: `@mnaoumov/obsidian-lib/@types/dataview/api/inline-api` becomes `@mnaoumov/obsidian-dataview/api/inline-api`, and `@mnaoumov/obsidian-lib/@types/dataview` becomes `@mnaoumov/obsidian-dataview`.

That copy had five names a lint autofix renamed: `Fields.$object` and `DefaultFunctions.$object`, `$number`, `$string` and `$any`. `Dataview` exports them without the `$`, and so does this package.

## Tracked upstream version

The declarations track **`Dataview` 0.5.70**, the latest `Dataview` release. They were copied from upstream's 0.5.67 `lib/**/*.d.ts` in August 2024, and the 0.5.68 changes were ported when this package was created. Upstream published 0.5.70 on GitHub only, and there was no 0.5.69 release. The newest `obsidian-dataview` on npm is still 0.5.68. 0.5.70 changed only the body of one internal rendering function, so the 0.5.68 declarations describe 0.5.70 exactly.

## What is fixed against upstream

- **Every import resolves.** Upstream's declarations import each other through bare paths such as `"api/plugin-api"` and `"data-model/value"`. These come from `Dataview`'s own `baseUrl` and were never rewritten for publishing, so no consuming project can resolve them. Here every relative import names its file (`'./plugin-api.d.ts'`), and every import that only brings in types says so.
- **No dependency installs from git.** Upstream's `package.json` takes `@codemirror/language` from a GitHub URL and pulls in about a dozen runtime packages for code a consumer never runs. Here, the dependencies are the packages the declarations name.
- **`typings/obsidian-ex` stops redeclaring Obsidian internals.** Upstream adds `App.appId`, `App.plugins` and `Editor.cm` to `obsidian` itself, and those collide with `obsidian-typings`. Here, the `Dataview` plugin is added to `obsidian-typings`' `PluginsPluginsRecord` instead. The `MetadataCache.trigger` overloads, the `dataview:refresh-views` workspace event and the `window.DataviewAPI` global stay as upstream declares them.
- **`localforage` is declared.** `data-import/persister` uses the `LocalForage` type without importing it.
- **Comment typos** are fixed, a superset of the ones 0.5.68 fixed.

## See also

[My other Obsidian resources](https://mnaoumov.dev/obsidian/)

| Library | Features | How `@mnaoumov/obsidian-dataview` differs |
| --- | --- | --- |
| [`@enveloppe/obsidian-dataview`](https://www.npmjs.com/package/@enveloppe/obsidian-dataview) | A fork of `Dataview` published as a package; its `lib/**/*.d.ts` with relative imports; runtime `getAPI` and `isPluginEnabled`; tracks a 0.5.70 pre-release | Same goal as `@enveloppe/obsidian-dataview`: same declarations and helpers; adds: no dependency installed from git, `obsidian-typings` augmentation instead of redeclared `App` and `Editor` members, a declared `localforage` |
| [`obsidian-dataview`](https://www.npmjs.com/package/obsidian-dataview) | `Dataview`'s own published `lib/**/*.d.ts`; runtime `getAPI` and `isPluginEnabled`; 0.5.68 | Replaces `obsidian-dataview`: same declarations and helpers; adds: imports that resolve in a consuming project, no dependency installed from git, `obsidian-typings` augmentation instead of redeclared `App` and `Editor` members, a declared `localforage` |
| [`obsidian-dev-utils`](https://github.com/mnaoumov/obsidian-dev-utils) (my library) | Retired; carried these declarations as `obsidian-dev-utils/obsidian/@types/dataview`; `obsidian-dev-utils/obsidian/dataview` helpers such as `reloadCurrentFileCache` | Supersedes `obsidian-dev-utils`' copy: same declarations; adds: the five export names a lint autofix had renamed, restored; the 0.5.68 changes; runtime `getAPI` and `isPluginEnabled`; omits: the helper module |

Last searched for similar libraries on 2026-11-26.

## Changelog

All notable changes to this project will be documented in the [CHANGELOG](./CHANGELOG.md).

## Support

<!-- markdownlint-disable MD033 -->

<a href="https://www.buymeacoffee.com/mnaoumov" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="60" width="217"></a>

<!-- markdownlint-enable MD033 -->

### Filing an issue (for AI agents and humans)

Open issues through the [issue forms](https://github.com/mnaoumov/obsidian-dataview-types/issues/new/choose), not as blank issues.

Filing from the CLI or the API (`gh issue create --body`, or an AI agent filing for you) skips the form, and `gh issue create --template` cannot load an issue form. In that case, open the matching form in [`.github/ISSUE_TEMPLATE/`](https://github.com/mnaoumov/obsidian-dataview-types/tree/HEAD/.github/ISSUE_TEMPLATE), copy every field as a `### <label>` heading in the form's order, and fill in each one. Always state the version you used and your operating system.

## License

© [Michael Naumov](https://github.com/mnaoumov/)

The declarations are derived from [Dataview](https://github.com/blacksmithgu/obsidian-dataview), which is also MIT-licensed. Its copyright notice is kept in `LICENSE`.
