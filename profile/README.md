# Blackcube

Blackcube CMS is an open source CMS for developers, written in PHP. It is in its third generation — Yii 1.1 (2014),
Yii2 (2020), Yii3 (2026). Its front office is also ported to Node.js (NestJS) and to Rust (axum): such a site is
administered with the PHP admin panel. The building blocks the CMS is made of are published on their own and are
usable without it.

To try it, start from a starter: [Yii3](https://github.com/blackcubeio/starter),
[Slim](https://github.com/blackcubeio/slim-starter), [Laravel](https://github.com/blackcubeio/laravel-starter),
[NestJS](https://github.com/blackcubeio/nestjs-starter) or [axum](https://github.com/blackcubeio/rust-starter).

Website: [blackcube.io](https://www.blackcube.io)

## In short

- **Your application, your HTML.** The CMS stores and administers the content. It resolves a URL to a content and
  calls a handler the developer writes: no theme, no template engine, no generated HTML. A handler is ordinary code
  of the framework — a PSR-15 handler, a NestJS method, an axum function —, to which the CMS adds one attribute (PHP),
  one decorator (NestJS) or one extractor (axum).
- **The ports are tested against the PHP.** The Node.js and Rust ports are for the front office only: the content
  is administered with the PHP admin panel, and they read the database it writes. Their tests replay what the PHP
  measured on that database — the same rows, the same answers —, and the measurements are in the repositories
  ([rust-dcore](https://github.com/blackcubeio/rust-dcore/tree/main/tests/support),
  [nodejs-dcore](https://github.com/blackcubeio/nodejs-dcore/tree/main/tests/support/fixtures),
  [rust-hazeltree](https://github.com/blackcubeio/rust-hazeltree/tree/main/tests/support)).
- **A tree without recursive queries.** Contents and tags are stored with Hazeltree, nested sets keyed by rational
  numbers: a branch, the ancestors or the siblings of a node are read with one query, and a move renumbers the
  following siblings and their descendants, where the node leaves and where it arrives — never the parents.
- **Properties described by JSON Schema, not by attribute tables.** The schema describes the properties of a content
  and validates them, and the admin panel builds its forms from it. The values are stored in one JSON column of the
  row, and are read, written and queried by name.
- **A class for the admin panel, a class for the visitors.** A model reads every row; its entity
  (`Models\Content`, `Entities\Content`) reads only what is publishable: active, within its dates, and, in a tree,
  under ancestors that are too.
- **Each page in HTML and in Markdown.** The routing serves `robots.txt`, `sitemap.xml`, `llms.txt`, `llms-full.txt`
  and the Markdown version of each page, announced by a `Link` header; meta tags, Open Graph and JSON-LD come from
  the content. What `llms.txt` lists is composed in the admin panel.
- **Administered by people and by agents.** The admin panel, in PHP, has roles, permissions and passkey login; the
  MCP server lets an AI agent create and edit content under the same permissions.
- **A REST route served on Socket.IO.** The same code answers on both; the channel is the path template
  (`get:/items/:id`), one per route whatever the number of resources.
- **Documentation written for LLMs.** Each package ships a `llm-doc/` folder whose statements point to the lines of
  `src/` that prove them.

## Blackcube CMS

The core, the routing, the admin panel, the GraphQL API and the MCP server are written in PHP. Node.js and Rust have
the front office only: a NestJS or an axum site reads the same database, and its content is administered with the PHP
admin panel.

| | PHP | Node.js | Rust |
|---|---|---|---|
| Core: models, tree, SEO | [dcore](https://github.com/blackcubeio/dcore) | [nodejs-dcore](https://github.com/blackcubeio/nodejs-dcore) | [rust-dcore](https://github.com/blackcubeio/rust-dcore) |
| Routing of a content to its handler | [ssr](https://github.com/blackcubeio/ssr) | [nodejs-ssr](https://github.com/blackcubeio/nodejs-ssr) | [rust-ssr](https://github.com/blackcubeio/rust-ssr) |
| Framework binding | Yii3, Slim and Laravel, in ssr | [nestjs-cms](https://github.com/blackcubeio/nestjs-cms) | [axum-cms](https://github.com/blackcubeio/axum-cms) |
| Admin panel | [dboard](https://github.com/blackcubeio/dboard), [dboard-bridge](https://github.com/blackcubeio/dboard-bridge) for Slim and Laravel | | |
| GraphQL API | [graphql](https://github.com/blackcubeio/graphql) | | |
| MCP server | [mcp](https://github.com/blackcubeio/mcp) | | |
| Starter | [Yii3](https://github.com/blackcubeio/starter), [Slim](https://github.com/blackcubeio/slim-starter), [Laravel](https://github.com/blackcubeio/laravel-starter) | [NestJS](https://github.com/blackcubeio/nestjs-starter) | [axum](https://github.com/blackcubeio/rust-starter) |

## REST routes on Socket.IO

A REST route written once is served on Socket.IO too, by the same code: same guards, same middlewares, same answers.
The channel is the path template (`get:/items/:id`), so there is one channel per route, whatever the number of
resources.

| | |
|---|---|
| [nestjs-socketio-rest](https://github.com/blackcubeio/nestjs-socketio-rest) | the bridge for NestJS |
| [axum-socketio-rest](https://github.com/blackcubeio/axum-socketio-rest) | the bridge for axum |
| [aurelia-api](https://github.com/blackcubeio/aurelia-api) | the Aurelia 2 client: one call, sent over HTTP or over Socket.IO |

## Building blocks

The same block in each technology, with the same behaviour.

| | PHP | Node.js | Rust |
|---|---|---|---|
| File provider: filesystems under aliases, local or S3, images | [fileprovider](https://github.com/blackcubeio/fileprovider) | [nodejs-fileprovider](https://github.com/blackcubeio/nodejs-fileprovider) | [rust-fileprovider](https://github.com/blackcubeio/rust-fileprovider) |
| Uploads by chunks (Resumable.js, server side) | [resumable](https://github.com/blackcubeio/resumable) | [nodejs-resumablejs](https://github.com/blackcubeio/nodejs-resumablejs), [nestjs-resumablejs](https://github.com/blackcubeio/nestjs-resumablejs) | [rust-resumable](https://github.com/blackcubeio/rust-resumable), [axum-resumablejs](https://github.com/blackcubeio/axum-resumablejs) |
| Proof of work captcha | [lockbot](https://github.com/blackcubeio/lockbot) | [nestjs-lockbot](https://github.com/blackcubeio/nestjs-lockbot) | [rust-lockbot](https://github.com/blackcubeio/rust-lockbot) |
| Passkeys (WebAuthn) | [webauthn](https://github.com/blackcubeio/webauthn) | [nestjs-webauthn](https://github.com/blackcubeio/nestjs-webauthn) | [axum-webauthn](https://github.com/blackcubeio/axum-webauthn) |
| One-time passwords (TOTP, RFC 6238) | [totp](https://github.com/blackcubeio/totp) | [nodejs-totp](https://github.com/blackcubeio/nodejs-totp) | [rust-totp](https://github.com/blackcubeio/rust-totp) |
| Active record: scopes, Elastic, Hazeltree | [active-record](https://github.com/blackcubeio/active-record) | [nodejs-active-record](https://github.com/blackcubeio/nodejs-active-record), [nestjs-active-record](https://github.com/blackcubeio/nestjs-active-record) | [rust-hazeltree](https://github.com/blackcubeio/rust-hazeltree) (Hazeltree only) |
| The values PHP gives, in another language | | [nodejs-php-compat](https://github.com/blackcubeio/nodejs-php-compat) | [rust-php-compat](https://github.com/blackcubeio/rust-php-compat) |

Node.js only: [nodejs-query](https://github.com/blackcubeio/nodejs-query) (query builder for MySQL and MariaDB),
[nestjs-mailjet](https://github.com/blackcubeio/nestjs-mailjet) (templated mail through Mailjet).

## Front end: Aurelia 2

| | |
|---|---|
| [aurelia-kit](https://github.com/blackcubeio/aurelia-kit) | custom attributes and services driven by the Bleet PHP widgets |
| [aurelia-api](https://github.com/blackcubeio/aurelia-api) | request builder, codecs, HTTP and Socket.IO transports |
| [aurelia-lockbot](https://github.com/blackcubeio/aurelia-lockbot), [nodejs-lockbot](https://github.com/blackcubeio/nodejs-lockbot) | the captcha in the browser, with and without Aurelia |
| [aurelia-webauthn](https://github.com/blackcubeio/aurelia-webauthn) | passkey enrolment and sign-in |
| [aurelia-bridge-resumablejs](https://github.com/blackcubeio/aurelia-bridge-resumablejs), [aurelia-bridge-quill](https://github.com/blackcubeio/aurelia-bridge-quill), [aurelia-bridge-jsoneditor](https://github.com/blackcubeio/aurelia-bridge-jsoneditor), [aurelia-bridge-prismjs](https://github.com/blackcubeio/aurelia-bridge-prismjs) | bridges to Resumable.js, Quill, JSONEditor and Prism |

## PHP toolbox for Yii3

| | |
|---|---|
| [bleet](https://github.com/blackcubeio/bleet) | UI kit: PHP widgets and their Aurelia 2 components |
| [bridge-form](https://github.com/blackcubeio/bridge-form), [bridge-form-model](https://github.com/blackcubeio/bridge-form-model) | form fields in native HTML, and the bridge between a form model and an active record |
| [html](https://github.com/blackcubeio/html), [icons](https://github.com/blackcubeio/icons), [assets](https://github.com/blackcubeio/assets) | HTML tags, icon sets, asset bundles on Vite and Webpack manifests |
| [handler](https://github.com/blackcubeio/handler) | PSR-15 handler abstractions and pipeline |
| [oauth2](https://github.com/blackcubeio/oauth2) | OAuth2 and JWT toolbox |
| [injector](https://github.com/blackcubeio/injector), [magic-compose](https://github.com/blackcubeio/magic-compose), [proxy-middleware](https://github.com/blackcubeio/proxy-middleware) | container accessor, magic methods by attributes, trusted hosts with CIDR ranges |

## History

Blackcube CMS has followed the Yii framework through its three generations, with the same author throughout.

| Published | Framework | Repositories |
|---|---|---|
| 2014 | Yii 1.1, under the name Sweelix | [sweelix-yii1](https://github.com/pgaultier/sweelix-yii1), [admin-core](https://github.com/pgaultier/sweelix-yii1-admin-core), [admin-structure](https://github.com/pgaultier/sweelix-yii1-admin-structure), [admin-cloud](https://github.com/pgaultier/sweelix-yii1-admin-cloud), [admin-users](https://github.com/pgaultier/sweelix-yii1-admin-users) |
| 2020 | Yii2 | [core](https://github.com/blackcubeio/core), [admin](https://github.com/blackcubeio/admin) |
| 2026 | Yii3 | [dcore](https://github.com/blackcubeio/dcore), [dboard](https://github.com/blackcubeio/dboard) |

Each generation was ported to the next framework, and two aims have not changed.

- **Separation of concerns.** The data, the routing and the admin panel are separate packages: an application takes
  the ones it needs, and its front office stays its own code.
- **Reusable blocks.** What the CMS needs and an application may need too — files, images, uploads, authentication —
  is published as a package of its own, usable without the CMS.

The Yii2 generation had 55 published versions between 2020 and 2025. The front office of the Yii3 one is also ported
to Node.js and to Rust.

## Conventions

- Packages are published on [Packagist](https://packagist.org/packages/blackcube/),
  [npm](https://www.npmjs.com/org/blackcube) and [crates.io](https://crates.io/search?q=blackcube). A published
  version is a tag of its repository.
- Each package ships its documentation: `docs/` for developers, `llm-doc/` for LLMs.
- Versions are `X.Y.Z`: `Z` fixes, `Y` adds without breaking, `X` may break.
- `main` holds the published code, `devel` the next version.
- License: BSD-3-Clause.
