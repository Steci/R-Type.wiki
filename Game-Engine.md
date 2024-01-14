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
In our Game Engine, the entities are set up in the following way : Entities hold up a vector of Components that can be accessed and modified to create custom entities such as players, enemies, power-ups, etc.

All entities origin from the `Entity` abstract, which itself inherits from the `IEntity` interface. Entities are then set up game-side to allow for developers to create their own game entities.

For examples, in our R-Type game, the `E_Player` entity in our `Entity.hpp` file looks a little something like this

```cpp
class E_Player : public Entity {
    public:
        E_Player(int position_x, int position_y, float size_x, float size_y);

        void update() override;
        void render() override;

        std::string getType() const override;
        void deserializeFromVector(std::vector<char> data) override;
};
```
And in this `E_Player` entity, the constructor creates required components :

```cpp
E_Player::E_Player(int position_x, int position_y, float size_x, float size_y)
{
    addComponent(std::make_shared<C_Transform>(position_x, position_y, size_x, size_y, 0, 0));
    addComponent(std::make_shared<C_Health>(100));
    addComponent(std::make_shared<C_Hitbox>(33, 17));
    addComponent(std::make_shared<C_Score>());
}
```

## Systems

Systems are the rules of the game's world, for example physics, rendering, weapons, etc. In a similar way to entities, they originate from our `System` abstract class, and this abstract originates from the `ISystem` interface.
Our Systems are to be contained in a `SystemManager` which task is to serve as a storage place for all systems and update all the systems

### Rendering

Our game engine allows for custom rendering, tho for our R-Type game we have chosen to use the very practical [raylib](https://www.raylib.com/), other developers might want to use other graphic libraries. All of that is possible because our game-engine allows for custom **Renderers Systems**

