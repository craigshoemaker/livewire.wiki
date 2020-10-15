## Setup

- Clone the repository
- Make a copy of *local.settings.example.json* and name the file *local.settings.json* and add the appropriate connection string and key values.
- In the *api* folder, run `npm i` to install dependencies
- In the *ui* folder, run `npm i` to install dependencies

## Running the app

- Open the *api* and *ui* projects in different instances of Visual Studio Code.
- Start the *api* functions app by starting a debugging session
    ![VS Code debugger](vs-code-debug.png)
- Once the *api* project is launched, start the *ui* project by running `npm run serve`
- Run the app in your browser at http://localhost:8080

## Extensions

- [Chrome Dev Tools](https://chrome.google.com/webstore/detail/vuejs-devtools/nhdogjmejiglipccpnnnanhbledajbpd?hl=en)
- [Vue Tooling for VS Code](https://marketplace.visualstudio.com/items?itemName=octref.vetur&WT.mc_id=vuegettingstarted-github-jopapa)
- [VS Code Snippets](https://marketplace.visualstudio.com/items?itemName=sdras.vue-vscode-snippets&WT.mc_id=vuegettingstarted-github-jopapa)