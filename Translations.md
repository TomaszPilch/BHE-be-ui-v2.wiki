# Translation support

Default translations are in `/public/static/defaultLocales`, this folder contains default namespaces and texts for initial functionality and default modules.

## Custom translations (ui app)

If you want enable custom translations, you must have:
1. install `@bheui/server-functions`
1. custom `server.js`
1. there you place `processLocale()` after `prepare()` from nextJS (`const processLocale = require('@bheui/server-functions/lib/locale/process-locale')`)
1. and that's all
1. locales are downloaded when app starts (running server required)

## Server app
1. install `@bhe/core-modules` min version `1.2.1`
1. in the root of the app, create folder `locales`
1. `locales` folder contains folders that's symbolize languages (`cs`, `en`)
1. `cs`, `en` folders contains `.json` files => namespaces
