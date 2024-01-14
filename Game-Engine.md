Our Game Engine architecture is based on the [ECS architecture](https://en.wikipedia.org/wiki/Entity_component_system)

An ECS comprises entities composed from components of data, with systems which operate on entities components. These Entities are then ruled by Systems which make up the game world's rules.

## Components

Our components all inherit from the following struct : 

```cpp
struct Component {
    virtual ~Component() = default;
};
```

They are then defined as the following example : 

```cpp
struct C_Health : public Component {
    int _health;
    C_Health(int health) {
        _health = health;
    }
    ~C_Health() = default;
};
```

Additionnaly you will need to add `serialize` and `deserilaze` methods for network communication. If we take the previous component, these methods would make the component look like this :

```cpp
struct C_Health : public Component {
    int _health; /**< The amount of health. */
    C_Health(int health) {
        _health = health;
    }
    ~C_Health() = default;
    std::vector<char> serializeToVector() const {
        return std::vector<char>(reinterpret_cast<const char*>(&_health), reinterpret_cast<const char*>(&_health) + sizeof(_health));
    }
    void deserializeFromVector(const std::vector<char>& data) {
        std::memcpy(&_health, data.data(), sizeof(_health));
    }
};
```


## Entities

As said previously, entities are objects composed of `Components`, and represent objects in the game world that can be interracted with.
In our Game Engine, the entities are set up in the following way :

All entities origin from the `Entity` abstract, which itself inherits from the `IEntity` interface. Entities are then set up game-side to allow for developers to create their own game entities. 
