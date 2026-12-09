# Project Sheptective
Tehila Morgan, William Pariseau

A small C and Python game where you choose characters, follow branching conversations, and collect evidence.

## Tools and versions

- Visual Studio Code 1.142.0
- raylib 6.0 (included in the `raylib` folder)


Run `.\C Version` in the VS Code terminal, with the project folder as the current directory so the game can find its dialogue files.

Run Python Version from preferred IDE, with the project folder as the current directory so the game can find its dialogue files. 

## Dialogue and inventory

Dialogue is stored in `DialogueText1.txt` through `DialogueText5.txt`. To award evidence when a dialogue line is reached, add `EVIDENCE:<identifier>` after the three quoted strings on that line. For example:

```text
0 0 1 1 1 "Witness statement.">"Tell me more.">"Goodbye." EVIDENCE:witness_statement
```

Collected evidence is saved in `Inventory.txt`. In the game, choose **Reset Save** and then **Confirm Reset** to clear it.
(Written in assistance with Co-Pilot)
