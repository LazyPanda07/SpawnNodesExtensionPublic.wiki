# Adding Custom Hotkeys
* Go to Project Settings -> Plugins -> Spawn Nodes Extension
* Click `Add element`
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/3201134e-5522-4548-85a3-83aedfa12996)
* Fill custom hotkey element  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/ea45c2cd-1e3b-4aad-af5f-18b266856f22)
* Restart Editor

## Notes
Class Path formed as /Script/{Module name}.{Class name}:{Function name}

## Example
Create custom hotkey for `Multi Box Trace For Objects` function  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/7d62b5d1-c7fe-4d84-b68b-c4f4574f3ee5)

* Find function in [docs.unrealengine.com](https://docs.unrealengine.com/5.3/en-US/API/Runtime/Engine/Kismet/UKismetSystemLibrary/BoxTraceMultiForObjects/)  
![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/10e804ba-3cca-46af-9452-121be8dec6d3)
* {Module name} = `Engine`
* {Class name} = `KismetSystemLibrary`
* {Function name} = `BoxTraceMultiForObjects`

![image](https://github.com/LazyPanda07/SpawnNodesExtensionPublic/assets/40473939/5df8ebeb-0e9e-4ae7-9ce8-daa02cb02efd)
