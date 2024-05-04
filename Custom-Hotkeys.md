# Adding Custom Hotkeys
* Go to Project Settings -> Plugins -> Spawn Nodes Extension
* Click `Add element`
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/3201134e-5522-4548-85a3-83aedfa12996)
* Fill custom hotkey element  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/ea45c2cd-1e3b-4aad-af5f-18b266856f22)
* Restart Editor

## Notes
Class Path formed as ```/Script/{Module name}.{Class name}:{Function name}```

## Algorithm
* Create node  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/2b949ba2-cde1-4e3d-b8d8-8b249b14f540)
* Copy node  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/4bc7cdb8-521d-4163-9cb2-b864ae431825)
* Paste in your favourite editor  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/a628c3a2-5f1a-4f5a-8d9f-f0e549f0ba09)
* Now you can form class path from that data
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/d064ae23-457d-4bf5-8fb0-a167d0f0c177)
* Result: ```/Script/JSONExtension.JSONBlueprintsExtensionLibrary:size```

### Notes
If your node hasn't ```FunctionReference``` you can copy ```Class```
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/3a071eed-e0eb-4cbd-8ae5-925ff2ea477f)
* Copy ```Class```
* Result: ```/Script/AsyncBlueprintsExtensionUncooked.K2Node_CreateAsyncTask```

## Example
Create custom hotkey for `Multi Box Trace For Objects` function  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/7d62b5d1-c7fe-4d84-b68b-c4f4574f3ee5)

* Find function in [docs.unrealengine.com](https://docs.unrealengine.com/5.3/en-US/API/Runtime/Engine/Kismet/UKismetSystemLibrary/BoxTraceMultiForObjects/)  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/10e804ba-3cca-46af-9452-121be8dec6d3)
* {Module name} = `Engine`
* {Class name} = `KismetSystemLibrary`
* {Function name} = `BoxTraceMultiForObjects`

![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/5df8ebeb-0e9e-4ae7-9ce8-daa02cb02efd)
