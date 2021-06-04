# Overview
```
├── android
├── assets
│   ├── images
│   └── l10n
├── ios
├── lib
│   ├── components
│   ├── configs
│   ├── core
│   │   ├── classes
│   │   ├── extensions
│   ├── gen
│   ├── models
│   ├── modules
│   │   ├── forgot_password
│   │   │   └── components
│   ├── repositories
│   └── services
├── test
│   ├── fakers
│   ├── helpers
│   │   └── extensions
│   ├── mocks
│   └── modules
│       ├── landing
│       └── login
└── web
```

### Platform Project Directories: 
`ios`, `android`, `web`

They contain native projects so that you can open them with Android Studio or Xcode to build, run or configure it normally like you write the native app.

### Main Source
`lib`

#### componnents
It contains common widgets, which can be reused, such: alert, loading spinner...

#### configs
It contains all configs for the app, such: colors, base URL...

### Assets
`assets`

It contains all app resources, such: images, fonts, localize strings...

### Test
`test`

It contains all test files. Also, the structure inside the `test` directory should match with the `lib` directory structure, excepts `fakers`, `mocks`, `helpers`.

