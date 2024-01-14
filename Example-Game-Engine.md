## Basic example

Here is a basic example of running a basic window with our game engine

```cpp

class S_Renderer : public System {
    public:
        S_Renderer() = default;
        S_Renderer(int w, int h, int fps, std::string wName)
        {
            _screenWidth = w;
            _screenHeight = h;
            _targetFps = fps;
            _windowName = wName;
            InitWindow(_screenWidth, _screenHeight, _windowName.c_str());
            SetTargetFPS(_targetFps);
        };
        ~S_Renderer() = default;

        void render()
        {
            BeginDrawing();
            ClearBackground(RAYWHITE);
            for (auto& entity : _entities) {
                entity->render();
            }
            EndDrawing();
        };
        void update() override;

    private:
        int _screenWidth;
        int _screenHeight;
        int _targetFps;
        std::string _windowName;

        Camera2D _camera;
};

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