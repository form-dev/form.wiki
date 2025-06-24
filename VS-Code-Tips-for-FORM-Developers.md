Since [Visual Studio Code (VS Code)](https://code.visualstudio.com/) is [used by many people](https://survey.stackoverflow.co/2023/#most-popular-technologies-new-collab-tools), it would be helpful to introduce some useful configuration tips (i.e., [workspace settings](https://code.visualstudio.com/docs/getstarted/settings#_workspace-settings) in `.vscode/*.json`) for VS Code here.

For simplicity, we assume a Linux environment, the local repository is cloned from [your fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo):
```bash
git clone git@github.com:YOUR_GITHUB_USER_NAME/form.git
cd form
git remote add upstream https://github.com/vermaseren/form.git
```
and the build directory (using out-of-source build) is `build`:
```bash
autoreconf -fiv
mkdir -p build
pushd build
../configure --enable-debug
echo '*' >.gitignore
popd
```

The following commands configure Git to ignore the workspace settings:

```bash
mkdir -p .vscode
echo '*' >.vscode/.gitignore
```

# Basic Editor Settings

VS Code's [auto-formatter](https://code.visualstudio.com/docs/editor/codebasics#_formatting) is useful, so you may have it enabled globally. However, because the FORM source code is written in somewhat unique coding style, applying the formatter leads to massive changes that you do not desire. If this is the case, you need to turn it off in your workspace settings. Moreover, whitespaces and end-of-line settings should be adjusted for the FORM source code.

`.vscode/settings.json`:
```json
{
    "editor.defaultFormatter": null,
    "editor.formatOnPaste": false,
    "editor.formatOnSave": false,
    "editor.formatOnType": false,
    "files.eol": "\n",
    "files.insertFinalNewline": true,
    "files.trimTrailingWhitespace": false
}
```

# Folding

The FORM source code utilizes [folding](https://code.visualstudio.com/docs/editor/codebasics#_folding) extensively with the fold markers `#[` and `#]`. Unfortunately, as of April 2024, VS Code [does not support folding based on custom markers](https://github.com/Microsoft/vscode/issues/36002). This is implemented, for example, by the following extension:

- [Explicit Folding](https://marketplace.visualstudio.com/items?itemName=zokugun.explicit-folding) (`zokugun.explicit-folding`)

The configuration is as follows:

`.vscode/settings.json`:
```json
{
    "editor.foldingStrategy": "auto",
    "editor.defaultFoldingRangeProvider": null,

    "[c]": {
        "editor.defaultFoldingRangeProvider": "zokugun.explicit-folding",
        "explicitFolding.rules": [
            {
                "begin": "#[",
                "end": "#]"
            },
            {
                "beginRegex": "#if(?:n?def)?",
                "middleRegex": "#el(?:se|if)",
                "endRegex": "#endif"
            }
        ]
    },

    "[cpp]": {
        "editor.defaultFoldingRangeProvider": "zokugun.explicit-folding",
        "explicitFolding.rules": [
            {
                "begin": "#[",
                "end": "#]"
            },
            {
                "beginRegex": "#if(?:n?def)?",
                "middleRegex": "#el(?:se|if)",
                "endRegex": "#endif"
            }
        ]
    },

    "[form]": {
        "editor.defaultFoldingRangeProvider": "zokugun.explicit-folding",
        "explicitFolding.rules": [
            {
                "begin": "#[",
                "end": "#]"
            }
        ]
    }
}
```

# Whitespaces

Because the FORM source code contains intentional trailing whitespaces in some places, the following plugin to display them can be useful:

- [Trailing Spaces](https://marketplace.visualstudio.com/items?itemName=shardulm94.trailing-spaces) (`shardulm94.trailing-spaces`)

# C/C++

At a minimum, the following extension is needed:

- [C/C++](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools) (`ms-vscode.cpptools`)

However, to avoid seeing the pop-up message

> Do you want to install the recommended 'C/C++ Extension Pack' extension from Microsoft for the C language?

every time you launch VS Code and open a C file for the first time after starting, you may install the following recommended extension:

- [C/C++ Extension Pack](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools-extension-pack) (`ms-vscode.cpptools-extension-pack`)

[Intellisense](https://code.visualstudio.com/docs/editor/intellisense) configuration is as follows. Note that some POSIX symbols require that `_POSIX_C_SOURCE` is properly defined (e.g., [`pthread_rwlock_t`](https://github.com/microsoft/vscode-cpptools/issues/3547)).

`.vscode/c_cpp_properties.json`:
```json
{
    "configurations": [
        {
            "name": "form",
            "includePath": [
                "${workspaceFolder}/build",
                "${workspaceFolder}/build/sources",
                "${workspaceFolder}/extern/zstd/zlibWrapper"
            ],
            "defines": [
                "HAVE_CONFIG_H",
                "_POSIX_C_SOURCE=200809L"
            ]
        },
        {
            "name": "vorm",
            "includePath": [
                "${workspaceFolder}/build",
                "${workspaceFolder}/build/sources",
                "${workspaceFolder}/extern/zstd/zlibWrapper"
            ],
            "defines": [
                "HAVE_CONFIG_H",
                "_POSIX_C_SOURCE=200809L",
                "DEBUGGING"
            ]
        },
        {
            "name": "tform",
            "includePath": [
                "${workspaceFolder}/build",
                "${workspaceFolder}/build/sources",
                "${workspaceFolder}/extern/zstd/zlibWrapper"
            ],
            "defines": [
                "HAVE_CONFIG_H",
                "_POSIX_C_SOURCE=200809L",
                "WITHPTHREADS"
            ]
        },
        {
            "name": "tvorm",
            "includePath": [
                "${workspaceFolder}/build",
                "${workspaceFolder}/build/sources",
                "${workspaceFolder}/extern/zstd/zlibWrapper"
            ],
            "defines": [
                "HAVE_CONFIG_H",
                "_POSIX_C_SOURCE=200809L",
                "WITHPTHREADS",
                "DEBUGGING"
            ]
        },
        {
            "name": "parform",
            "includePath": [
                "${workspaceFolder}/build",
                "${workspaceFolder}/build/sources",
                "${workspaceFolder}/extern/zstd/zlibWrapper"
            ],
            "defines": [
                "HAVE_CONFIG_H",
                "_POSIX_C_SOURCE=200809L",
                "WITHMPI",
                "PF_WITHGETENV",
                "PF_WITHLOG"
            ]
        },
        {
            "name": "parvorm",
            "includePath": [
                "${workspaceFolder}/build",
                "${workspaceFolder}/build/sources",
                "${workspaceFolder}/extern/zstd/zlibWrapper"
            ],
            "defines": [
                "HAVE_CONFIG_H",
                "WITHMPI",
                "PF_WITHGETENV",
                "PF_WITHLOG",
                "DEBUGGING"
            ]
        }
    ],
    "version": 4
}
```

[Debugging](https://code.visualstudio.com/Docs/editor/debugging) configuration with GDB, running `test.frm`, is as follows.

`.vscode/launch.json`:
```json
{
    "version": "0.2.0",
    "configurations": [
        {
            "name": "(gdb) vorm test.frm",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/sources/vorm",
            "args": [
                "test.frm"
            ],
            "cwd": "${workspaceFolder}",
            "environment": [],
            "stopAtEntry": false,
            "externalConsole": false,
            "MIMode": "gdb",
            "preLaunchTask": "make-vorm",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set Disassembly Flavor to Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        },
        {
            "name": "(gdb) tvorm -w4 test.frm",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceFolder}/build/sources/tvorm",
            "args": [
                "-w4",
                "test.frm"
            ],
            "cwd": "${workspaceFolder}",
            "environment": [],
            "stopAtEntry": false,
            "externalConsole": false,
            "MIMode": "gdb",
            "preLaunchTask": "make-tvorm",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                },
                {
                    "description": "Set Disassembly Flavor to Intel",
                    "text": "-gdb-set disassembly-flavor intel",
                    "ignoreFailures": true
                }
            ]
        }
    ]
}
```

`.vscode/tasks.json`:
```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label": "make-vorm",
            "type": "shell",
            "command": "make -j $(nproc) vorm",
            "options": {
                "cwd": "${workspaceFolder}/build/sources"
            },
            "problemMatcher": [
                "$gcc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        },
        {
            "label": "make-tvorm",
            "type": "shell",
            "command": "make -j $(nproc) tvorm",
            "options": {
                "cwd": "${workspaceFolder}/build/sources"
            },
            "problemMatcher": [
                "$gcc"
            ],
            "group": {
                "kind": "build",
                "isDefault": true
            }
        }
    ]
}
```

# FORM

- [FORM Syntax Highlighting](https://marketplace.visualstudio.com/items?itemName=benruijl0774.vscode-form) (`benruijl0774.vscode-form`)

`.vscode/settings.json`:
```json
{
    "files.associations": {
        "*.h": "c"
    }
}
```

# Git

- [GitLens](https://marketplace.visualstudio.com/items?itemName=eamodio.gitlens) (`eamodio.gitlens`)

# GitHub Actions

- [GitHub Actions](https://marketplace.visualstudio.com/items?itemName=GitHub.vscode-github-actions) (`github.vscode-github-actions`)

# Autotools

- [autoconf](https://marketplace.visualstudio.com/items?itemName=maelvalais.autoconf) (`maelvalais.autoconf`)

# Spell Checker

- [Code Spell Checker](https://marketplace.visualstudio.com/items?itemName=streetsidesoftware.code-spell-checker) (`streetsidesoftware.code-spell-checker`)

`.vscode/settings.json`:
```json
{
    "cSpell.allowCompoundWords": true,
    "cSpell.maxNumberOfProblems": 1000,
    "cSpell.enabledFileTypes": {
        "automake": true,
        "c": true,
        "cpp": true,
        "form": true,
        "github-actions-workflow": true,
        "m4": true,
        "ruby": true
    },
    "cSpell.words": [
        "ARGTOARG",
        "BHEAD",
        "boomlijst",
        "CBUF",
        "CDELETE",
        "CDOLLAR",
        "CDUBIOUS",
        "CEXPRESSION",
        "CFLAGS",
        "CFUNCTION",
        "CINDEX",
        "Civita",
        "CNUMBER",
        "compactify",
        "CPPFLAGS",
        "CSYMBOL",
        "CXXFLAGS",
        "daemonization",
        "DOLWILDARGS",
        "DROPGEXPRESSION",
        "DROPHGEXPRESSION",
        "DROPHLEXPRESSION",
        "ENDOFINPUT",
        "EXECUTINGIF",
        "FROMBRAC",
        "FUNTOFUN",
        "GRCC",
        "HAAKJE",
        "HIDEGEXPRESSION",
        "INDTOIND",
        "INDTOSUB",
        "INTOHIDEGEXPRESSION",
        "ISFACTORIZED",
        "ISGEPOSINC",
        "ISNOTZEROPOS",
        "ISUNMODIFIED",
        "ISZERO",
        "LDFLAGS",
        "LEVICIVITA",
        "LHSIDE",
        "lijst",
        "LPARENTHESIS",
        "Mathematica",
        "MAXNCPLG",
        "MCTS",
        "Moebius",
        "MPFR",
        "Mully",
        "NCOPY",
        "NOPARALLEL",
        "PFORTRANMODE",
        "RHSIDE",
        "SETTONUM",
        "SKIPGEXPRESSION",
        "SNUMBER",
        "stuffle",
        "SYMTONUM",
        "SYMTOSUB",
        "SYMTOSYM",
        "TDIVIDE",
        "TDOLLAR",
        "TDUBIOUS",
        "TENDOFIT",
        "Tentyukov",
        "TFORM",
        "TFUN",
        "TFUNCLOSE",
        "TFUNCTION",
        "TFUNOPEN",
        "TINDEX",
        "TMINUS",
        "TMULTIPLY",
        "TNUMBER",
        "TOBEFACTORED",
        "TOBEUNFACTORED",
        "TOLONG",
        "totalnumberofthreads",
        "TPLUS",
        "TPOWER",
        "TSYMBOL",
        "TVECTOR",
        "TYPEIF",
        "unfactorize",
        "UNHIDEGEXPRESSION",
        "UNHIDELEXPRESSION",
        "UWORD",
        "VARTYPEROOTOFUNITY",
        "VECTOMIN",
        "VECTOSUB",
        "VECTOVEC",
        "Vermaseren",
        "WCOPY",
        "WITHMPI"
    ]
}
```