Core of main managing headquarters. Work with GameObject which are base for objects in world.

m_gameObjectsReg is stack for objects which are for new objects as pattern only.

It include method Update for update world in update frame. Method Update take GameObjects from queues, it update Objects and it return to fit queues. Method DrawScene draw scene.

Method GetMainCamera() return main active camera and method SeatMainCamera(Camera * cam) replace current main camera by input camera.