Some game setup examples:

## Song of Swords

Initial phases for Bout orientation declaration and target selection.

```
!phase [
     {
        "name": "Declare Orientations",
        "initVal": 1,
        "reactOnly": 1,
        "reacts": ["😡", "😯", "😷"],
        "dmReacts": ["😡", "😯", "😷"],
        "reactsM": ["NOT Aggressive", "NOT Cautious", "NOT Defensive"], 
        "dmReactsM": ["Aggressive: 1", "Cautious: 2", "Defensive: 3"],
        "reactsD": "please choose: NOT (Aggressive/Cautious/Defensive)",
        "dmReactsD": "please choose:"
    },
    {
        "name": "Target Selection",
        "initVal": 4,
        "initReact": 1
    }
]
```