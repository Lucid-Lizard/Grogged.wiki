# Entity-Component-System Framework Documentation

This documentation provides an overview of the Entity-Component-System (ECS) framework implemented in the provided code. The framework consists of several core components: `EntityManager`, `Prefab`, `SystemBase`, `SystemManager`, and `ECSCoordinator`. These components are designed to manage entities, components, and systems in a modular and extensible manner.

---

## Table of Contents

1. [EntityManager](#entitymanager)
2. [Prefab](#prefab)
3. [SystemBase](#systembase)
4. [SystemManager](#systemmanager)
5. [ECSCoordinator](#ecscoordinator)
6. [Usage Example](#usage-example)

---

## EntityManager

The `EntityManager` class handles the creation of entities and the management of their components.

### Methods
- **`int CreateEntity<T>()`**  
  Creates a new entity using a specified `Prefab`.  
  **Parameters:**  
  - `T`: The type of `Prefab` created.  
  **Returns:**  
  - `int`: The unique ID of the created entity.

- **`void AddComponent<T>(int entityId, T component)`**  
  Adds a component of type `T` to a specified entity.  
  **Parameters:**  
  - `entityId`: The ID of the entity.  
  - `component`: The component instance to add.

- **`void RemoveComponent<T>(int entityId)`**  
  Removes a component of type `T` from a specified entity.  
  **Parameters:**  
  - `entityId`: The ID of the entity.

- **`T GetComponent<T>(int entityId)`**  
  Retrieves a component of type `T` from a specified entity.  
  **Parameters:**  
  - `entityId`: The ID of the entity.  
  **Returns:**  
  - `T`: The component instance, or `null` if not found.

- **`IEnumerable<(int entityId, T component)> GetAllComponents<T>()`**  
  Retrieves all components of type `T` across all entities.  
  **Returns:**  
  - `IEnumerable<(int entityId, T component)>`: A collection of entity-component pairs.

---

## Prefab

The `Prefab` class is an abstract base class used to define reusable entity configurations.

### Methods
- **`abstract void Configure(EntityManager entityManager, int entityId)`**  
  Defines the components and initial configuration for an entity.  
  **Parameters:**  
  - `entityManager`: The `EntityManager` instance.  
  - `entityId`: The ID of the entity to configure.

---

## SystemBase

The `SystemBase` class is an abstract base class for systems that operate on entities and their components.

### Methods
- **`abstract void Update(EntityManager componentManager, float deltaTime)`**  
  Performs system-specific updates on components.  
  **Parameters:**  
  - `componentManager`: The `EntityManager` instance.  
  - `deltaTime`: The time elapsed since the last update.

---

## SystemManager

The `SystemManager` class manages a collection of systems and updates them.

### Methods
- **`void AddSystem(SystemBase system)`**  
  Adds a system to the manager.  
  **Parameters:**  
  - `system`: The system to add.

- **`void Update(EntityManager componentManager, float deltaTime)`**  
  Updates all managed systems.  
  **Parameters:**  
  - `componentManager`: The `EntityManager` instance.  
  - `deltaTime`: The time elapsed since the last update.

---

## ECSCoordinator

The `ECSCoordinator` class acts as a high-level coordinator for the ECS framework.

### Properties
- **`EntityManager _EntityManager`**  
  Provides access to the `EntityManager`.

- **`SystemManager _SystemManager`**  
  Provides access to the `SystemManager`.

### Methods
- **`void Update(float deltaTime)`**  
  Updates all systems in the `SystemManager`.  
  **Parameters:**  
  - `deltaTime`: The time elapsed since the last update.

---

## Usage Example

### Defining a Prefab
```csharp
public class PlayerPrefab : Prefab
{
    public override void Configure(EntityManager entityManager, int entityId)
    {
        entityManager.AddComponent(entityId, new PositionComponent { X = 0, Y = 0 });
        entityManager.AddComponent(entityId, new HealthComponent { Health = 100 });
    }
}
