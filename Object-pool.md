Object pool is done in the most simple way that allows you to instantiate a prefab or a scene object (dupe it with pool).
The system creates a new pool for every new object.
ObjectPool has 2 pool lists
Custom - you put there your prefab and specify max number of copies and a keyword - a shortcut you can use in code to quickly create something.

Simple usage
 1. Get a reference to the prefab you want to instantiate
 2. call **.InstantiateFromPool** on it, providing position and rotation

```csharp
 GameObject prefab = (GameObject) Resources.Load("SomePrefab");
 prefab.InstantiateFromPool(transform.position, transform.rotation);
```

When needed call **.Release**


Another example

```csharp
GameObject prefab = (GameObject) Resources.Load("SomePrefab");
 GameObject pooledGO = prefab.InstantiateFromPool(transform.position, transform.rotation);

... do something

pooledGO.Release();
```