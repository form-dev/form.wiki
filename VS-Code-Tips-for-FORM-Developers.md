Since [Visual Studio Code (VS Code)](https://code.visualstudio.com/) is [used by many people](https://survey.stackoverflow.co/2025/technology#most-popular-technologies-dev-envs), it would be helpful to introduce some useful configuration tips (i.e., [workspace settings](https://code.visualstudio.com/docs/getstarted/settings#_workspace-settings) in `.vscode/*.json`; [Example](https://gist.github.com/tueda/f938bdf6f09d210ee0d27bcdb9ab10fa)) for VS Code here.

For simplicity, we assume a Linux environment, the local repository is cloned from [your fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo):
```bash
git clone git@github.com:YOUR_GITHUB_USER_NAME/form.git
cd form
git remote add upstream https://github.com/form-dev/form.git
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

You can update your local remote-tracking references, prune stale remote-tracking branches, and fetch tags from all configured remotes by running the following command:
```bash
git fetch --all --prune --tags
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

The FORM source code utilizes [folding](https://code.visualstudio.com/docs/editor/codebasics#_folding) extensively with the fold markers `#[` and `#]`. A fold (in the [stedi editor](https://www.nikhef.nl/~form/maindir/others/stedi/stedi.html)) is defined by two marker lines:
```
???#[LABEL:
...
???#]LABEL:
```
The first three characters are arbitrary. The substring from `#` through `:` must be identical in both lines, except that the opening line uses `[` and the closing line uses `]`. A closed fold is encoded by a trailing space on the closing fold line.

Unfortunately, as of April 2024, VS Code [does not support folding based on custom markers](https://github.com/Microsoft/vscode/issues/36002). This is implemented, for example, by the following extension:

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

`.vscode/settings.json`:
```json
{
    "C_Cpp.default.includePath": [
        "${workspaceFolder}/build",
        "${workspaceFolder}/build/sources",
        "${workspaceFolder}/extern/zstd/zlibWrapper"
    ],
    "C_Cpp.default.defines": [
        "_POSIX_C_SOURCE=200809L",
        "HAVE_CONFIG_H"
    ]
}
```

`.vscode/c_cpp_properties.json`:
```json
{
    "configurations": [
        {
            "name": "form"
        },
        {
            "name": "vorm",
            "defines": [
                "${default}",
                "DEBUGGING"
            ]
        },
        {
            "name": "tform",
            "defines": [
                "${default}",
                "WITHPTHREADS"
            ]
        },
        {
            "name": "tvorm",
            "defines": [
                "${default}",
                "WITHPTHREADS",
                "DEBUGGING"
            ]
        },
        {
            "name": "parform",
            "defines": [
                "${default}",
                "WITHMPI",
                "PF_WITHGETENV",
                "PF_WITHLOG"
            ]
        },
        {
            "name": "parvorm",
            "defines": [
                "${default}",
                "PF_WITHGETENV",
                "PF_WITHLOG",
                "DEBUGGING"
            ]
        }
    ],
    "version": 4,
    "enableConfigurationSquiggles": true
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
    "cSpell.maxNumberOfProblems": 1000,
    "cSpell.enabledFileTypes": {
        "automake": true,
        "c": true,
        "cpp": true,
        "form": true,
        "github-actions-workflow": true,
        "json": true,
        "m4": true,
        "markdown": true,
        "ruby": true,
        "yaml": true
    }
}
```

`.vscode/cspell.json`:
```json
{
    "version": "0.2",
    "language": "en-GB",
    "allowCompoundWords": true,
    "words": [
        "__cplusplus",
        "AddCoef",
        "AGMFUNCTION",
        "ARGTOARG",
        "ARLTOARL",
        "ATENDOFMODULE",
        "autoreconf",
        "auxjjm",
        "auxjm",
        "auxr_",
        "BHEAD",
        "boomlijst",
        "BUCKETTOBERELEASED",
        "BUILTINDOLLARS",
        "CanCommu",
        "CBUF",
        "CDELETE",
        "CDELTA",
        "CDOLLAR",
        "CDUBIOUS",
        "CEXPRESSION",
        "CFLAGS",
        "CFUN",
        "CFUNCTION",
        "chainin",
        "CINDEX",
        "Civita",
        "clearcbuf",
        "ClearfFloat",
        "CNUMBER",
        "Cnumlhs",
        "COEFFI",
        "color",
        "compactify",
        "CompCoef",
        "ComprTop",
        "CPPFLAGS",
        "cprocedureExtension",
        "CSYMBOL",
        "CXXFLAGS",
        "daemonization",
        "ddterms",
        "DEDUPARG",
        "DESY",
        "DetCommu",
        "DICT_DOSPECIALS",
        "DICT_INDOLLARS",
        "DICT_NOTINDOLLARS",
        "DISTHOOK_VERSION",
        "DO_UFFLE",
        "DoArgPlode",
        "DoesCommu",
        "DoIfydef",
        "DoinParallel",
        "DOLARGUMENT",
        "DOLINDEX",
        "DOLNUMBER",
        "DOLOOP",
        "dolooplevel",
        "doloopnest",
        "DOLSUBTERM",
        "DOLUNDEFINED",
        "DOLWILDARGS",
        "DOLZERO",
        "DonotinParallel",
        "DOONEEXPRESSION",
        "DoShtuffle",
        "DOTPBIT",
        "DROPGEXPRESSION",
        "DROPHGEXPRESSION",
        "DROPHLEXPRESSION",
        "DUBIOUSV",
        "DUMFUN",
        "dumnumflag",
        "DUMPINTERMS",
        "DUMPTOPARALLEL",
        "ebufnum",
        "EESYMBOL",
        "EMPTYININDEX",
        "EMSYMBOL",
        "enddo",
        "ENDOFINPUT",
        "Eside",
        "EXCHN",
        "EXECUTINGIF",
        "FindrNumber",
        "finishcbuf",
        "finishuf",
        "fpcompressed",
        "fpincompressed",
        "FROMBRAC",
        "FUNTOFUN",
        "GAMMAI",
        "GETCOEF",
        "gextrasymbols",
        "GFIVE",
        "gfunpowers",
        "ggextrasymbols",
        "ggnumextrasym",
        "GMINUS",
        "gnumelements",
        "gnumextrasym",
        "GPLUS",
        "GRCC_MAXFLINES",
        "GRCC_MAXMPARTICLES",
        "GRCC_MAXMPARTICLES2",
        "GRCC_MAXPSLIST",
        "GRCC_OPT_Outgrf",
        "GRCC_OPT_SymmFinal",
        "GRCC_OPT_SymmInitial",
        "GRCC_QGRAF_OPT_CYCLI",
        "GRCC_QGRAF_OPT_NOSIGMA",
        "GRCC_QGRAF_OPT_NOSNAIL",
        "GRCC_QGRAF_OPT_NOTADPOLE",
        "GRCC",
        "grccmodel",
        "greedymaxperc",
        "HAAKJE",
        "HIDE_UNDOC_MEMBERS",
        "HIDEGEXPRESSION",
        "hparallelflag",
        "HTOZARG",
        "identityofthreads",
        "IFDOLLAR",
        "IFDOLLAREXTRA",
        "IFISFACTORIZED",
        "ifnomatch",
        "indi1",
        "indi2",
        "INDTOIND",
        "INDTOSUB",
        "inicbufs",
        "inictable",
        "iniwranf",
        "inparallelflag",
        "inprimelist",
        "INTOHIDEGEXPRESSION",
        "iranf",
        "ISCOMPRESSED",
        "ISFACTORIZED",
        "ISFORTRAN90",
        "ISGEPOS",
        "ISGEPOSINC",
        "ISLYNDON",
        "ISLYNDONR",
        "ISNOTFORTRAN90",
        "ISNOTZEROPOS",
        "ISPOSPOS",
        "ISUNMODIFIED",
        "ISZERO",
        "Kaneko",
        "KEYWORDV",
        "LDFLAGS",
        "LEVICIVITA",
        "lhdollarerror",
        "lhdollarflag",
        "LHSIDE",
        "LHSIDEX",
        "lijst",
        "listofavailables",
        "LNFUNCTION",
        "LPARENTHESIS",
        "LRPARENTHESES",
        "m4_bregexp",
        "m4_esyscmd_s",
        "m4_esyscmd",
        "m4_ifndef",
        "Mathematica",
        "MATHEMATICAMODE",
        "MAXENAME",
        "MAXFLEVELS",
        "MAXFPATCHES",
        "MAXIF",
        "MAXINNAMETREE",
        "MAXNCPLG",
        "maxnlegs",
        "MAXNUMBEROFNONCOMTERMS",
        "MAXWILDC",
        "MCTS",
        "mctsconstant",
        "mctsdecaymode",
        "MCTSEXPANDTREE",
        "mctsnumexpand",
        "mctsnumkeep",
        "mctsnumrepeat",
        "mctstimelimit",
        "MINIMUMNUMBEROFTERMS",
        "Misha",
        "mnumlhs",
        "mnumrhs",
        "Moebius",
        "moebiustable",
        "moebiustablesize",
        "mparallelflag",
        "mpfaux_",
        "mpfdelta1",
        "MPFR",
        "mpftab1",
        "mpftab2",
        "mpiexec",
        "mpirun",
        "Mully",
        "ncmod",
        "NCOPY",
        "NCOPYB",
        "NCOPYI",
        "ncouplings",
        "NestPoin",
        "Nikhef",
        "nindices",
        "ninterms",
        "nlegs",
        "NOFUNPOWERS",
        "NOINVERSES",
        "NOLYNDON",
        "NOPARALLEL",
        "NoScrat2",
        "NOSNAILS",
        "NOTADPOLES",
        "numberofindexblocks",
        "numberofsortbots",
        "numberofterms",
        "numberofthreads",
        "numberofthreadslock",
        "numberofworkers",
        "numdollars",
        "numdum",
        "NUMFACS",
        "numfunnies",
        "numinprimelist",
        "numlegs",
        "numrbufs",
        "NUMTOIND",
        "NUMTOSYM",
        "numxsymbol",
        "nvertices",
        "NwildC",
        "O_CSEGREEDY",
        "O_FORWARDORBACKWARD",
        "oldcbuf",
        "oldnumpotmoddollars",
        "Olduflags",
        "OMPI_SKIP_MPICXX",
        "ONEPI",
        "onfile",
        "Opteron",
        "optimtimes",
        "outtohide",
        "parvorm",
        "PERMP",
        "PFORTRANMODE",
        "PoinFill",
        "PRENOACTION",
        "PRETYPEDO",
        "PRETYPEIF",
        "PRINTLFILE",
        "PRINTON",
        "pthreads",
        "PVFUNV",
        "PVFUNWP",
        "QGRAF",
        "RaisPow",
        "rbufs",
        "RCYCLESYMMETRIC",
        "ReadijObject",
        "REDLENG",
        "reken",
        "ResizeNCWORD",
        "RHSIDE",
        "RLONG",
        "RPARENTHESIS",
        "RunDedup",
        "RWLOCKR",
        "RWLOCKW",
        "ScratSize",
        "setexterntopo",
        "setinterntopo",
        "setOutgrf",
        "SETTONUM",
        "SFHSIZE",
        "SHcombi",
        "SHcombisize",
        "SIZEFACS",
        "SKIPGEXPRESSION",
        "SKIPUNHIDEGEXPRESSION",
        "SmallEsize",
        "SMAXFPATCHES",
        "SNUMBER",
        "SSORTIOSIZE",
        "stuffle",
        "SUMF1",
        "SUMF2",
        "SUMMEDIND",
        "SYMTONUM",
        "SYMTOSUB",
        "SYMTOSYM",
        "TCONJUGATE",
        "TDELTA",
        "TDIVIDE",
        "TDOLLAR",
        "TDUBIOUS",
        "TENDOFIT",
        "Tentukov",
        "Tentyukov",
        "TFORM",
        "TFUN",
        "TFUNCLOSE",
        "TFUNCTION",
        "TFUNOPEN",
        "TGENINDEX",
        "ThreadScratOutSize",
        "TINDEX",
        "TMINUS",
        "TMULTIPLY",
        "TNUMBER",
        "TOBEFACTORED",
        "TOBEUNFACTORED",
        "TOLONG",
        "TOLYNDON",
        "TOLYNDONR",
        "TOPO",
        "topofavailables",
        "TOPOLYNOMIALFLAG",
        "TORAT",
        "totalnumberofthreads",
        "totnum",
        "TPLUS",
        "TPOWER",
        "TRACEN",
        "TraceNgen",
        "TransEname",
        "TSETDOL",
        "TSGAMMA",
        "TSYMBOL",
        "TVECTOR",
        "tvorm",
        "TWILDARG",
        "TYPEDETCURDUM",
        "TYPEDOLOOP",
        "TYPEENDDOLOOP",
        "TYPEFPRINT",
        "TYPEIF",
        "TYPEINEXPRESSION",
        "TYPEISFUN",
        "TYPEISMYSTERY",
        "TYPEISSUB",
        "TYPESTUFFLE",
        "TYPETOPOLYNOMIAL",
        "TYPETORAT",
        "TYPETOSPECTATOR",
        "unfactorize",
        "UNHIDEGEXPRESSION",
        "UNHIDELEXPRESSION",
        "UNRWLOCK",
        "UWORD",
        "V2Ileg",
        "VARTYPEROOTOFUNITY",
        "VECTBIT",
        "VECTOMIN",
        "VECTOSUB",
        "VECTOVEC",
        "Vermaseren",
        "vorm",
        "VORTRANMODE",
        "WCOPY",
        "WITHMPI",
        "WITHONEPI",
        "WITHZSTD",
        "wranf",
        "wranfcall",
        "wranfia",
        "wranfnpair1",
        "wranfnpair2",
        "wranfseed",
        "WriteUnfinString",
        "wsizeof",
        "xsymbol",
        "zbufnum",
        "Zeuthen",
        "ziobuffer",
        "ziosize",
        "zsparray",
        "zstd",
        "ZTOHARG",
    ],
    "overrides": [
        {
            "filename": "sources/grcc.cc",
            "words": [
                "addArtic",
                "adjmat",
                "aelegs",
                "agraph",
                "agrcount",
                "aparticle",
                "argag",
                "argemg",
                "argmg",
                "articuls",
                "bicol",
                "bicount",
                "bidef",
                "bidef",
                "biinitE",
                "bilow",
                "bipart",
                "bisearchME",
                "blksp",
                "blkstk",
                "blkstkptr",
                "blkt",
                "cdeg",
                "cDiag",
                "cgen",
                "chkMomConsv",
                "cldeg",
                "clmat",
                "clnum",
                "clord",
                "clst",
                "cltyp",
                "CLWIGHTD",
                "CLWIGHTO",
                "cmaxd",
                "cmaxdeg",
                "cmind",
                "cnlist",
                "cple",
                "cplgcp",
                "cplglg",
                "cplgnvl",
                "cplgvl",
                "csav",
                "ctloop",
                "ctyp",
                "curcl",
                "defaultv",
                "dega",
                "eclass",
                "econn",
                "edgen",
                "EDGEPORDER",
                "edlg",
                "edtype",
                "edup",
                "edupv",
                "egraph",
                "egrph",
                "emom",
                "endmg",
                "eplist",
                "erearg",
                "esize",
                "esum",
                "esym",
                "extj",
                "extk",
                "extMomConsv",
                "exto",
                "fgcnt",
                "freelg",
                "iinp",
                "ilegs",
                "ilst",
                "intrct",
                "itlist",
                "jdir",
                "jgho",
                "jmaj",
                "klow",
                "lastlg",
                "lastv",
                "lmom",
                "loopm",
                "lsum",
                "mclss",
                "mdlfn",
                "mdlfp",
                "mgraph",
                "minopi2p",
                "modl",
                "momdir",
                "momj",
                "momk",
                "momset",
                "mopi",
                "multp",
                "mwopi",
                "mwsum",
                "mxdeg",
                "nadj2ptv",
                "nAOPI",
                "nart",
                "narticuls",
                "nartps",
                "nbacked",
                "nblksp",
                "nbridges",
                "nccl",
                "nclist",
                "nclss",
                "ncouple",
                "ncplgcp",
                "nctopic",
                "ndart",
                "ndcl",
                "ndeg",
                "ndtyp",
                "ndtype",
                "neblocks",
                "neclass",
                "nedg",
                "NEWOUTPY",
                "nextn",
                "nextot",
                "nfin",
                "ngelem",
                "ngen",
                "ngho",
                "ngraphs",
                "ngrp",
                "nilst",
                "nini",
                "ninitl",
                "nleg",
                "nlgs",
                "nlpopic",
                "nmaj",
                "nmedges",
                "nmgraphs",
                "nMOPI",
                "nnod",
                "nnods",
                "noden",
                "nopi",
                "nopic",
                "nopicomp",
                "nopis",
                "nopisp",
                "npall",
                "nplistn",
                "nplst",
                "npuass",
                "nqgopt",
                "nrlist",
                "nsym",
                "nucl",
                "nvrt",
                "nvtx",
                "opicomp",
                "opics",
                "opiext",
                "opiloop",
                "opisp",
                "opistk",
                "opistkptr",
                "opit",
                "optn",
                "outag",
                "outgrf",
                "outgrfp",
                "outgrpp",
                "outmg",
                "pdass",
                "permg",
                "pgtypenames",
                "pinp",
                "plistc",
                "plistn",
                "plst",
                "pnclass",
                "prlevel",
                "prmsg",
                "proct0",
                "proct1",
                "prtcl",
                "ptcl",
                "ptypec",
                "ptypen",
                "puass",
                "qgopt",
                "qgref",
                "reord",
                "reordLeg",
                "savc0",
                "savc1",
                "sdeg",
                "sgho",
                "sortb",
                "sorti",
                "sprc",
                "sptbl",
                "subtrSet",
                "tcpl0",
                "tnvl",
                "totalc",
                "vclss",
                "vdeg",
                "vextlp",
                "wAOPI",
                "wgraphs",
                "wMOPI",
                "wopi",
                "wscon",
                "wsopi",
            ]
        },
        {
            "filename": "sources/grcc.h",
            "words": [
                "addArtic",
                "adjmat",
                "aelegs",
                "agraph",
                "agrcount",
                "aparticle",
                "argag",
                "argemg",
                "argmg",
                "articuls",
                "awopi",
                "awsum",
                "bicol",
                "bicount",
                "bidef",
                "biinitE",
                "bilow",
                "bipart",
                "bisearchME",
                "blksp",
                "blkstk",
                "blkstkptr",
                "cdeg",
                "cDiag",
                "cgen",
                "chkMomConsv",
                "cldeg",
                "clexl",
                "clmat",
                "clnum",
                "clord",
                "clst",
                "cmaxd",
                "cmaxdeg",
                "cmind",
                "cnlist",
                "cplgcp",
                "cplglg",
                "cplgnvl",
                "cplgvl",
                "csav",
                "ctloop",
                "ctyp",
                "curcl",
                "dega",
                "eblk",
                "eclass",
                "econn",
                "edgen",
                "edtype",
                "egraph",
                "egrph",
                "emom",
                "endmg",
                "esym",
                "extMomConsv",
                "extn",
                "freelg",
                "grccparam.h",
                "iinp",
                "ilst",
                "intrct",
                "klow",
                "lastlg",
                "lastv",
                "lmom",
                "loopm",
                "mgraph",
                "modl",
                "momdir",
                "momset",
                "mopi",
                "multp",
                "mwopi",
                "mwsum",
                "mxdeg",
                "nadj2ptv",
                "nagraphs",
                "nAOPI",
                "nart",
                "narticuls",
                "nartps",
                "nbacked",
                "nblksp",
                "nbridges",
                "nclist",
                "nclss",
                "ncouple",
                "ncplgcp",
                "nctopic",
                "ndcl",
                "ndtp",
                "ndtype",
                "neblocks",
                "neclass",
                "nedg",
                "nelm",
                "nextot",
                "nfin",
                "ngen",
                "ngraphs",
                "nilst",
                "ninitl",
                "nlgs",
                "nlpopic",
                "nmedges",
                "nmgraphs",
                "nMOPI",
                "nnod",
                "nnods",
                "noden",
                "nopi",
                "nopic",
                "nopicomp",
                "nopisp",
                "nplst",
                "npuass",
                "nqgopt",
                "nsym",
                "opicomp",
                "opics",
                "opiext",
                "opiloop",
                "opisp",
                "opistk",
                "opistkptr",
                "optn",
                "outag",
                "outgrf",
                "outgrfp",
                "outgrpp",
                "outmg",
                "pdass",
                "permg",
                "pinp",
                "plst",
                "pnclass",
                "ptcl",
                "puass",
                "qgopt",
                "qgref",
                "reord",
                "reordLeg",
                "sdeg",
                "sprc",
                "sptbl",
                "totalc",
                "wAOPI",
                "wgraphs",
                "wMOPI",
                "wopi",
                "wscon",
                "wsopi",
            ]
        },
        {
            "filename": "sources/grccparam.h",
            "words": [
                "agraph",
                "cdeg",
                "cldeg",
                "clnum",
                "cltyp",
                "cmaxd",
                "cmind",
                "coupl",
                "cple",
                "ctyp",
                "defaultv",
                "eind",
                "finaln",
                "initlc",
                "initln",
                "intrct",
                "mgraph",
                "ncouple",
                "ninitl",
                "nplistn",
                "plistc",
                "plistn",
                "ptcl",
                "ptypec",
                "ptypen",
                "sind",
            ]
        }
    ]
}
```

Use the following command to list all words not recognised by cspell:
```bash
npx -y cspell --words-only --exclude extern $(git ls-files) | sort | uniq -c | sort -nr
```
