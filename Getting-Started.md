# Getting Started

## You need
- Node 22.12 or newer
- Claude Code or Cursor
- A Figma Dev or Full seat

## Install in Claude Code
Type these two lines in the chat:
```
/plugin marketplace add TANISHQBAFNA/resolve
```
```
/plugin install resolve@resolve
```

## Install in Cursor
Type this in the chat, then install **resolve**:
```
/add-plugin https://github.com/TANISHQBAFNA/resolve
```

## Settings
Fill in two settings:
1. Your **Figma token**. Never put the token in a file.
2. The **library file key**, the id in the file link. In `figma.com/design/ACMEUI/Acme` it is `ACMEUI`.

## Or let your AI install it
Paste this into the chat:
> Install Resolve from https://github.com/TANISHQBAFNA/resolve — follow INSTALL-FOR-AI.md

Other tools and by-hand steps are in the repo's [full reference](https://github.com/TANISHQBAFNA/resolve/blob/main/docs/REFERENCE.md).

## First run
```
/design-system https://www.figma.com/design/ACMEUI/Acme
/find payee picker
/check <link to a screen>
```
