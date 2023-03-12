# Adding a Custom View in the Explorer Sidebar: A Guide
## Creating the basic view
We need to start by provisionning for the view in the package.json file

``` json
  "contributes": {
    "views": {
      "explorer": [
        {
          "type": "webview",
          "id": "aquariumView",
          "name": "VS Code Aquarium"
        }
      ]
    }
  }
```

Here, we add a view in the explorer side bar of type webview, with the id aquariumView, and the title VS Code Aquarium.
This will create an empty section in the explorer side bar titled VS Code Aquarium. We can then add elements to this side bar through the extension.ts script.

![example](https://github.com/Perla-Al-Haddad/vs-code-aquarium/blob/main/docs/images/vs-code-aquarium_basic_view.PNG)

## Adding the custom HTML

We will need to pass the view Id and the webview provider to the `registerWebviewViewProvider`

``` typescript
vscode.window.registerWebviewViewProvider(
	AquariumWebviewViewProvider.viewId,
	webviewViewProvider
)
```

A basic webview provider would look like the following:

``` typescript
var webviewViewProvider = {
	resolveWebviewView: function(thisWebview, thisWebviewContext, thisToken){
		thisWebviewView.webview.options = { enableScripts:true }
		thisWebviewView.webview.html = "<!doctype><html>[etc etc]";
	}
};
```

We must include a `resolveWebviewView` that sets the `options` and the `html` of the webview. 

