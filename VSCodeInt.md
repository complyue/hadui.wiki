## VSCode Integration

Setup your [VSCode](https://code.visualstudio.com) with
[HIE](https://github.com/haskell/haskell-ide-engine)

Create under the project root `.vscode/tasks.json` with following contents:

```json
{
  "version": "2.0.0",
  "presentation": {
    "reveal": "always",
    "panel": "new"
  },
  "tasks": [
    {
      "group": {
        "kind": "build",
        "isDefault": true
      },
      "label": "hadui-dev",
      "type": "shell",
      "command": "cd ${workspaceRoot}; stack build --exec hadui-dev"
    }
  ]
}
```

Press `F7` (macOS) or `Ctrl+Shift+B` (Linux) to start `hadui-dev` for the project

![hadui-vscode](https://user-images.githubusercontent.com/15646573/67378020-26c96b00-f5b9-11e9-9780-302db88ff50d.png)

## Debugging with VSCode

coming sooner than later ...
