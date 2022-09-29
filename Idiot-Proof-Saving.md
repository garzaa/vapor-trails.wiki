this is a design doc for ME.

## Save
- serializable class
- dict of objects

AND THAT IS IT. make everything else a persistent object. even the game flags

## SavedObject
#### GetProperty
1. use the same as GetProperty<T> but try with a cast conversion
2. then catch any error and use `typeof(T).Equals(key.GetType())`

#### Save Hooks
- OnPreSave
- OnPostSave


## InstantSavedObject: SavedObject
this would be...speedrun timer, instant game flags?
- OnDestroy (called when unloaded)