### Alpha 1.0 Guide

This is the guide for gamemasters (by default assigned to those that set up the Fecht), for configuring the phases to suit any given game system/game situation. 

To set up a single phase, you can use the `!phase {}` command. TO set up multiple phases, you can set up the `!phase []` command where within the `[]` array, you can set any combination of settings for each phase `{}`. Whatever you supply in the contents after `!phase` is a JSON-decodable string and must be valid JSON. 

Here are the listed parameters for each phase `{}` and their formats

```
            name: {
                type: String,
                trim: true,
                default: ""
            },
            reactOnly: {
                type: Number
            },
            reacts: [{
                type: String,
                trim: true,
                default: ""
            }],
            initVal: {
                type: Number,
                default: 0
            },
            initSingle: {
                type: Boolean,
                default: false
            },
            dmReacts: [{
                type: String,
                trim: true,
                default: ""
            }],
            reactsM: [{
                type: String,
                trim: true,
                default: ""
            }],
            dmReactsM: [{
                type: String,
                trim: true,
                default: ""
            }],
            reactsD: [{
                type: String,
                trim: true,
                default: ""
            }],
            dmReactsD: [{
                type: String,
                trim: true,
                default: ""
            }],
            floatUseCharInitInt: {
                type: Boolean,
                default: false
            },
            initReact: {
                type: Number,
                default: 0
            },
            initIncludeZero: {
                type: Boolean,
                default: false
            },
            initSort: {
                type: Number,
                default: 0
            },
            initTeam: {
                type: Number,
                default: 0
            },
            resolveSort: {  
                type: Number,
                default: 0
            }
```


