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

Note that our engine already includes some basic game components such as `Transform`, `Health` or `Sprite`. These are made to allow a swift process when starting out a prototype and they can be overridden later on.
Additionnaly you will need to add `serialize` and `deserialize` methods for network communication. If we take the previous component, these methods would make the component look like this :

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
Our Systems are to be contained in a `SystemManager` which task is to serve as a storage place for all systems and update all the systems, in our case, the system storage looks like this : `std::vector<ISystem*> _systems;`

In a similar way to entities, systems inherit from the abstract `System`, which itself inherits from the `ISystem` interface.

```cpp
class ISystem {
    public:
        virtual ~ISystem() = default;
        virtual void update() = 0;

    protected:
        std::vector<IEntity*> _entities; /**< The list of entities managed by the system. */
};
```

```cpp
class System : public ISystem {
    public:
        System() = default;
        ~System() = default;
        void update() override = 0;
        void addEntity(IEntity* entity);
        void removeEntity(IEntity* entity);
        void clearEntities() { _entities.clear(); };
};
```

The systems store a list of entities that can then be accessed inside the system's code for manipulation (ex: rendering, moving, updating, etc)

### Rendering

Our game engine allows for custom rendering, tho for our R-Type game we have chosen to use the very practical [raylib](https://www.raylib.com/), other developers might want to use other graphic libraries. All of that is possible because our game-engine allows for custom **Renderers Systems**.

A simple renderer system would look like this :

```cpp
class S_Renderer : public System {
    public:
        S_Renderer() = default;
        S_Renderer(int w, int h, int fps, std::string wName, const std::string& imagePath);
        ~S_Renderer() = default;

        void render();
        void update() override;

    private:
        int _screenWidth;
        int _screenHeight;
        int _targetFps;
        std::string _windowName;
        Camera2D _camera;
};
```
**Note :** This renderer is set up with [raylib](https://www.raylib.com/) elements and is intended to be a raylib renderer.


## Sparse Array

In order to store the game's entities, our game engine contains a Sparse Array feature, an advanced array which allows the developer to store entities without having to care too much about vector manipulation when trying to add & remove elements.
This sparse array is templated, so in theory you can make it store anything you'd like, but in most cases it will be used for Entity storage.
In the `SparseArray` class you will find two vectors, `dense` is the storage of actual elements of the type specified when the Sparse Array is created, and `sparse` is an int vector used to associate indexes to element ids.
```cpp
std::vector<std::shared_ptr<T>> dense; // Stores actual elements
std::vector<int> sparse; // Maps IDs to indices in 'dense'
```
And you can initialize a Sparse Array for entities in the following way
```cpp
SparseArray<IEntity> entities;
```


## Networking

Our game engine allows for network building & multiplayer games.
For the need of the communication of the r-type project we need a way to communicate between client and server that why we create it.

## Architecture
### Client to Server
There is 2 Class sent from Client to Server:
- Connection
- Interaction

Connection is used while the client isn't connected to a game and Interaction is used when he is.

#### Connection
There is 5 variables:
- int _createGame (either 0 if no and 1 if yes) used to know if the client want to create a game
- int _connected (either 0 if no and 1 if yes) variable get from the server used to know that the server have correctly connected the client
- int _JoinGame (either 0 if no and 1 if yes for sending and receive 2 if gameIds are send) used to know if the client want to get the ids of already existing games and if send with a game id (with _gameId)
- int _gameId (a number equal or greater than 0) used to know which server the client want to join, useless if _JoinGame isn't set to 1
- std::vector\<int\> _gameIds (list of numbers equal or greater than 0) variable get from the server that list all games

#### Interaction
There is 3 variables:
- int _movement (from 1 to 4) send which movement is made to the server (1 = UP, 2 = Right, 3 = Down, 4 = Left)
- int _shoot (either 0 if no and 1 if yes) used to know if the client have shoot
- int _quit (either 0 if no and 1 if yes) used to know if the client have disconnect

## Server To Client
There is 2 Class send from Client to Server:
- Connection
- Frame

Connection is used while the client isn't connected to a game and Frame when he is
#### Connection
Read Connection part from the Client to server.

#### Frame
There is 2 variables:
- int _tick (a number equal or greater than 0) send the tick X to the client to know which frame is it
- SparseArray\<IEntity\> a list of every entity in the game

## Developpers
| [<img src="https://github.com/Genex440.png?size=85" width=85><br><sub>Théo Villemer</sub>](https://github.com/Genex440) | [<img src="https://github.com/Steci.png?size=85" width=85><br><sub>Léa Guillemard</sub>](https://github.com/Steci) | [<img src="https://github.com/Chasfory.png?size=85" width=85><br><sub>Laetitia Bousch</sub>](https://github.com/Chasfory) | [<img src="https://github.com/Kapwiing.png?size=85" width=85><br><sub>Guillaume Clément--Boniel-Veyron</sub>](https://github.com/Kapwiing) | [<img src="https://github.com/Lekmax-77.png?size=85" width=85><br><sub>Malek Gatoufi</sub>](https://github.com/Lekmax-77)
| :---: | :---: | :---: | :---: | :---: