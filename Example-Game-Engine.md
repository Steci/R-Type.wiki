## Basic example

Here is a basic example of running a basic window with our game engine

```cpp
int main(void)
{
    printf("Game started\n");

    // The system manager is used to store and update systems.
    SystemManager manager;
    // We initialize a sparse array of entities
    SparseArray<IEntity> entities;

    manager.addSystem<S_Renderer>(entities);
    // You can add systems in the manager here.

    while (true) {
        // Your game code goes here.
        manager.update();
    }
}
```