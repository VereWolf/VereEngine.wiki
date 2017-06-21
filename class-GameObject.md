It is derived from GameBaseObject. And It is base object in world space. It work with world and local transform. Local is absolute transform and world are relative transform from master object. World and Local feature is good for moving on/in moving master object.(planet, space ship, float ship, orbit)

**Issues:**

I am not sure if it good way for calc of deltaTime from last call of the object by double GameObject::Tick() method.
