# Azure Function 
Azure Functions are built on top of the [App Service](./App-Service) infrastructure. 

linked projects
- https://github.com/davidkhala/fn-node-snippet

# Durable Functions
Stateful functions
- A context will be passed through the function to track prior activity.

# Dev
- Use VSCode
  - https://learn.microsoft.com/en-us/azure/azure-functions/functions-develop-vs-code?tabs=node-v4%2Cpython-v2%2Cisolated-process%2Cquick-create&pivots=programming-language-csharp
  - Install [Azure Functions extension for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=ms-azuretools.vscode-azurefunctions)
  - optional: for local debug, we need [Azure Functions Core Tools](https://github.com/Azure/azure-functions-core-tools?tab=readme-ov-file#installing) 
    - Azure Functions Core Tools is a cli called `func` 
# FAQ
Q: how to write data to function returning result? 
  - [use `context.res`](https://docs.microsoft.com/en-us/azure/azure-functions/functions-bindings-http-webhook-trigger?tabs=in-process%2Cfunctionsv2&pivots=programming-language-javascript)
  - Use the HTTP output binding to **can only** respond to the HTTP request sender (HTTP trigger). This binding is not designed for TimeTrigger
Q: Does Azure function have node_module support?
  - [Under preview](https://docs.microsoft.com/en-us/azure/azure-functions/functions-reference-node?tabs=v2-v3-v4-export%2Cv2-v3-v4-done%2Cv2%2Cv2-log-custom-telemetry%2Cv2-accessing-request-and-response%2Cwindows-setting-the-node-version#ecmascript-modules)
  - If you code in portal editor, there is no way to change filename `index.js` -> `index.mjs`, or delete any files. 
  - If you code in VSCode, you will see Files are marked as Read-only. you can only append to that storage. You cannot even delete those files belonging to deleted functions

  ![image](https://user-images.githubusercontent.com/7227589/169660662-9f344328-0e9b-4f6b-8029-1ac595350805.png)
- Solution 1: link to your github repository during provision
- Solution 2: use container image as source 