## Main Path Struct
```
.
├── Android
│   ├── package
│   │   └── [...]
│   └── update
│       └── [...]
└── iOS
    ├── package
    │   └── [...]
    └── update
        └── [...]
```
----------------------------------
## Version Update structure path
```
.
└── <version>
    ├── 1.zip
    ├── 2.zip
    ├── 3.zip
    ├── 4.zip
    ├── 5.zip
    ├── 6.zip
    └── info.json
```
──────────────────────────────
## Package Archives structure path
```
.
└── <version>
    └── <id>
        ├── <id2>
        │   ├── 1.zip
        │   ├── 2.zip
        │   ├── 3.zip
        │   ├── 4.zip
        │   ├── 5.zip
        │   ├── 6.zip
        │   ├── 7.zip
        │   ├── 8.zip
        │   ├── 9.zip
        │   ├── [...].zip
        │   └── info.json
        └── info.json
```
## Important Notes

- `info.json` is an important file which is used by the server to retrieve the file size in order to be communicated to the game client
- Original game developers designed to use the very last zip file to contain the `config/server_info.json` (for updates) and `config/pkg_XXX_YYY.json` (for packages) in order to don't have any issues with not completed downloads.