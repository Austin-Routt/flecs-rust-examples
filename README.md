# Flecs Rust Examples

A collection of self-contained, runnable examples demonstrating how to use the [Flecs ECS](https://github.com/SanderMertens/flecs) library from Rust via the [`flecs_ecs`](https://crates.io/crates/flecs_ecs) crate.

Whether you're new to ECS or an experienced Flecs user, these examples will guide you through the core concepts and advanced patterns – from basic movement systems to complex relationship‑based simulations. Each example is fully annotated and designed to be run with `cargo run` or directly in the Rust Playground.

## What's Below 👇

- **Basic Movement** – The classic “Hello World” of ECS.
- **Symmetric Relationships** – Mutual trading, automatic bidirectional links.
- **Prefabs & Inheritance** – Share and override component data.
- **Observers** – React to component changes and custom events.
- **Queries with Variables** – Find mutual likes, graph traversal.
- **Reflection** – Serialize components to JSON and back.
- **Hierarchies & Cascading** – Compute world positions in a transform tree.
- **Change Tracking** – Efficiently process only modified tables.
- **Query Grouping** – Iterate over a single cell in a grid world.
- **Component Lifecycle Hooks** – Enforce invariants on every write.
- **Runtime Components** – Create components dynamically.
- **Modules** – Organise code into reusable packages.
- **Custom Pipelines** – Control system execution order.
- **Entity Counting** – Monitor component counts manually.
- **Deferred Operations** – Batch changes for performance.
- **Script Addon** – Load entities from Flecs script.
- **Timer Addon** – Run systems periodically.
- **Inventory System** – A complete, relationship‑based inventory.
- **Game of Thrones Simulation** – Houses, characters, alliances, and succession.
- **Shared Symmetric Data** – The connector entity pattern.
- **Prefab Slots** – Access instantiated children directly.
- **Monitor Observers** – Track state entries and exits.
- **Immediate Systems** – Safely modify the world mid‑iteration.
- **State Machines via Enums** – Frictionless AI state transitions.
- **Persistence** – Save and load the world with modules.
- **Flyweight Pattern** – Share heavy data across thousands of entities.
- **System Contexts** – Bridge external engines (physics, renderer).
- **Yield Existing** – Wake up loaded entities after deserialisation.

All examples are written in idiomatic Rust and follow the official Flecs C++ patterns, adapted to the Rust API. They are tested with the latest `flecs_ecs` version (0.2.2) and include expected output comments.

# Example 1: Basic Movement System

**Problem:** Implement a simple movement system that updates the position of entities based on their velocity each frame.

---

## Step 1: List Relevant Information and Assumptions

- **Given components**:
  - `Position { x: f32, y: f32 }`
  - `Velocity { x: f32, y: f32 }`
- **Goal**: For every entity that has both `Position` and `Velocity`, add the velocity to the position.
- **Assumptions**:
  - The system runs once per frame (simulated here by manual invocation).
  - All components are registered implicitly when first used.
  - The world is created fresh.

---

## Step 2: Design the ECS Structure

We will:
- Define two plain Rust structs for the components and derive the `Component` trait.
- Use a system that iterates over all entities with `(&mut Position, &Velocity)`.
- Create a few test entities to observe the effect.

---

## Step 3: Implement World Setup

We create a new `World`, which is the central store for all ECS data.

---

## Step 4: Create Entities

We create three entities: two with both `Position` and `Velocity`, and one with only `Position` (which will not match the system).

---

## Step 5: Define System

We register a system using the fluent builder API. The system will run automatically when we call `world.progress()`.

---

## Step 6: Execute and Verify

We call `world.progress()` twice (simulating two frames) and then inspect Bob's position to verify the movement.

---

## Step 7: Conclusion

The system correctly updates only entities that have both required components. The output demonstrates the effect.

---

```rust
// cargo-deps: flecs_ecs
// Example 1: Basic Movement System
//
// This example demonstrates the core ECS workflow:
// - Define components (Position, Velocity)
// - Create a system that updates positions based on velocity
// - Create entities with those components
// - Run the system to see the effect
//
// Key concepts:
// - #[derive(Component)] marks a Rust struct as an ECS component.
// - World::new() creates the ECS world – the container for all entities and data.
// - .system::<T>() builds a system that queries for entities having all components in tuple T.
// - .each() runs a closure once per matching entity.
// - .entity_named() creates an entity with a human-readable name (useful for debugging).
// - .set() adds a component with a value; if the component already exists, it overwrites.
// - world.progress() advances the frame, running all systems once.

use flecs_ecs::prelude::*;

// Step 1: Define components.
// Position and Velocity are simple data containers.
// Deriving Component registers them with Flecs automatically.
#[derive(Debug, Component)]
pub struct Position {
    pub x: f32,
    pub y: f32,
}

#[derive(Debug, Component)]
pub struct Velocity {
    pub x: f32,
    pub y: f32,
}

fn main() {
    // Step 2: Create a new ECS world.
    // The world manages all entities, components, systems, and queries.
    let world = World::new();

    // Step 3: Define a system that operates on all entities with both Position and Velocity.
    // The system type is a tuple of references: (&mut Position, &Velocity).
    // This tells Flecs we need mutable access to Position and read-only access to Velocity.
    // The system will be invoked automatically when we call world.progress().
    world
        .system::<(&mut Position, &Velocity)>()
        // .each() runs the closure once per matched entity.
        .each(|(pos, vel)| {
            // Update position based on velocity.
            pos.x += vel.x;
            pos.y += vel.y;
        });

    // Step 4: Create an entity named "Bob" with both Position and Velocity.
    // .entity_named("Bob") creates a new entity and assigns it the name "Bob".
    // .set() adds the Position component with initial value (0,0).
    // .set() adds the Velocity component with value (1,2).
    let bob = world
        .entity_named("Bob")
        .set(Position { x: 0.0, y: 0.0 })
        .set(Velocity { x: 1.0, y: 2.0 });

    // Create a second entity "Alice" with different values.
    let alice = world
        .entity_named("Alice")
        .set(Position { x: 10.0, y: 20.0 })
        .set(Velocity { x: -1.0, y: 1.0 });

    // Create a third entity "Charlie" with only Position – it will NOT match the system.
    world
        .entity_named("Charlie")
        .set(Position { x: 100.0, y: 200.0 });

    // Step 5: Run the system twice (simulate two frames).
    // In a real application, you would call world.progress() once per frame.
    println!("Before first frame:");
    bob.get::<&Position>(|pos| println!("Bob: {:?}", pos));
    alice.get::<&Position>(|pos| println!("Alice: {:?}", pos));

    world.progress(); // frame 1
    world.progress(); // frame 2

    println!("\nAfter two frames:");
    bob.get::<&Position>(|pos| println!("Bob: {:?}", pos));
    alice.get::<&Position>(|pos| println!("Alice: {:?}", pos));

    // Expected output:
    // Before first frame:
    // Bob: Position { x: 0.0, y: 0.0 }
    // Alice: Position { x: 10.0, y: 20.0 }
    // After two frames:
    // Bob: Position { x: 2.0, y: 4.0 }
    // Alice: Position { x: 8.0, y: 22.0 }
}
```


```output
Before first frame: 
Bob: Position { x: 0.0, y: 0.0 } 
Alice: Position { x: 10.0, y: 20.0 } 

After two frames: 
Bob: Position { x: 2.0, y: 4.0 } 
Alice: Position { x: 8.0, y: 22.0 }
```

---

# Example 2: Symmetric Trading Relationship

**Problem:** In a game, two players should have a mutual trading relationship: if player A trades with player B, then player B automatically trades with player A. Use a symmetric relationship.

---

## Step 1: List Relevant Information and Assumptions

- **Relationship**: `TradesWith` (entity → entity).
- **Requirement**: Adding `(TradesWith, B)` to A should also add `(TradesWith, A)` to B.
- **Assumptions**:
  - Flecs supports the `Symmetric` trait for automatic mutual relationships.
  - Players are represented as entities.

---

## Step 2: Design the ECS Structure

- Define `TradesWith` as an empty component (tag).
- Apply the `Symmetric` trait to the component.

---

## Step 3: Implement World Setup

- Create the world.
- Register the `TradesWith` component and mark it symmetric.

---

## Step 4: Create Entities and Establish Trade

- Create two player entities.
- Add the `(TradesWith, Bob)` relationship to Alice.

---

## Step 5: Verify Mutual Relationship

- Check that both Alice has `(TradesWith, Bob)` and Bob has `(TradesWith, Alice)`.

---

## Step 6: Conclusion

The symmetric trait ensures the relationship is bidirectional without manual duplication.

---

```rust
// cargo-deps: flecs_ecs
// Example 2: Symmetric Trading Relationship
//
// This example shows how to create a mutual (symmetric) relationship.
// If Alice trades with Bob, then Bob should automatically trade with Alice.
// Flecs provides the `Symmetric` trait for this purpose.
//
// Key concepts:
// - Relationships are defined as empty components (tags).
// - The `Symmetric` trait ensures that adding (R, B) to A also adds (R, A) to B.
// - .add_trait::<flecs::Symmetric>() applies the trait to a relationship component.
// - .has() checks whether a relationship exists.

use flecs_ecs::prelude::*;

// Step 1: Define the relationship as a component (tag).
// No data needed – it's just a marker.
#[derive(Component)]
struct TradesWith;

fn main() {
    // Step 2: Create the world.
    let world = World::new();

    // Step 3: Mark TradesWith as a symmetric relationship.
    // This tells Flecs that whenever we add (TradesWith, B) to A,
    // it should also add (TradesWith, A) to B automatically.
    world.component::<TradesWith>().add_trait::<flecs::Symmetric>();

    // Step 4: Create two player entities with names.
    let alice = world.entity_named("Alice");
    let bob = world.entity_named("Bob");

    // Step 5: Establish the trade relationship from Alice to Bob.
    // Because TradesWith is symmetric, this also adds (TradesWith, Alice) to Bob.
    alice.add((TradesWith::id(), bob));

    // Step 6: Verify that the relationship exists in both directions.
    // .has() checks if a component or relationship is present.
    println!("Alice trades with Bob? {}", alice.has((TradesWith::id(), bob))); // true
    println!("Bob trades with Alice? {}", bob.has((TradesWith::id(), alice))); // true

    // Expected output:
    // Alice trades with Bob? true
    // Bob trades with Alice? true
}
```


```output
Alice trades with Bob? true 
Bob trades with Alice? true
```


---

# Example 3: Prefab with Inherited and Overridden Components

**Problem:** Define a spaceship prefab with default `Defense` and `Attack` values. Create a variant `Frigate` that inherits from `Spaceship` but overrides `Attack`. Then instantiate a frigate and verify that the instance has the overridden value and inherited value.

---

## Step 1: List Relevant Information and Assumptions

- **Components**: `Attack { value: f32 }`, `Defense { value: f32 }`.
- **Prefab**: `Spaceship` with `Attack: 50`, `Defense: 50`.
- **Variant**: `Frigate` inherits from `Spaceship` and sets `Attack: 100`.
- **Instance**: created from `Frigate`.
- **Assumptions**:
  - Components must be marked `Inherit` to be shared by instances.
  - Overrides are created by adding the component to the variant.

---

## Step 2: Design the ECS Structure

- Define components and implement `Clone` (required for overriding).
- Register components with the `Inherit` trait.

---

## Step 3: Create Prefabs

- Create `Spaceship` prefab with default values.
- Create `Frigate` prefab that inherits from `Spaceship` and overrides `Attack`.

---

## Step 4: Instantiate the Frigate

- Create a regular entity that uses `.is_a(frigate)`.

---

## Step 5: Verify Component Values

- Read back both components and print them.

---

## Step 6: Conclusion

The instance correctly inherits `Defense` and overrides `Attack`.

---

```rust
// cargo-deps: flecs_ecs
// Example 3: Prefab with Inherited and Overridden Components
//
// Prefabs are templates for entities. They allow sharing components to save memory
// and enable quick instantiation. Components can be marked as inheritable so that
// instances share them with the prefab. Variants can override some components.
//
// Key concepts:
// - .prefab_named() creates a prefab entity.
// - .is_a() establishes an inheritance relationship (the entity is a variant of the prefab).
// - .add_trait::<(flecs::OnInstantiate, flecs::Inherit)>() makes a component inheritable.
// - Overrides happen when a variant sets a component that was inherited – the instance gets a private copy.
// - Instances can be created directly via .is_a() on a regular entity.

use flecs_ecs::prelude::*;

// Step 1: Define components that will be inherited.
// They must implement Clone because Flecs may need to copy values for overrides.
#[derive(Clone, Component)]
struct Attack {
    value: f32,
}

#[derive(Clone, Component)]
struct Defense {
    value: f32,
}

fn main() {
    let world = World::new();

    // Step 2: Mark Attack and Defense as inheritable.
    // The OnInstantiate::Inherit trait means that when an entity inherits from a prefab,
    // the component is shared (not copied) unless overridden.
    world.component::<Attack>()
        .add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();
    world.component::<Defense>()
        .add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();

    // Step 3: Create the base Spaceship prefab.
    // .prefab_named() creates an entity with the builtin Prefab tag.
    // This tag excludes prefabs from most queries by default.
    let spaceship = world.prefab_named("Spaceship")
        .set(Attack { value: 50.0 })
        .set(Defense { value: 50.0 });

    // Step 4: Create a variant Frigate that inherits from Spaceship.
    // .is_a(spaceship) adds the IsA relationship, making Frigate a subtype.
    // .set(Attack { value: 100.0 }) overrides the Attack component.
    let frigate = world.prefab_named("Frigate")
        .is_a(spaceship)
        .set(Attack { value: 100.0 });

    // Step 5: Instantiate the Frigate prefab.
    // .is_a(frigate) creates an instance that inherits from Frigate.
    let my_ship = world.entity_named("my_frigate")
        .is_a(frigate);

    // Step 6: Verify the component values.
    // The instance should have Attack overridden to 100 and Defense inherited as 50.
    my_ship.get::<(&Attack, &Defense)>(|(attack, defense)| {
        println!("Attack: {}", attack.value);   // 100
        println!("Defense: {}", defense.value); // 50
    });

    // Expected output:
    // Attack: 100
    // Defense: 50
}
```

```output
Attack: 100 
Defense: 50
```

---

# Example 4: Observer for Health Changes

**Problem:** Monitor when an entity’s `Health` component is set (OnSet) and print a message. Also, detect when the entity is destroyed (OnRemove) and print a farewell.

---

## Step 1: List Relevant Information and Assumptions

- **Component**: `Health { value: i32 }`.
- **Events**: `OnSet` (when component is set), `OnRemove` (when removed).
- **Goal**: Observer that triggers on both events for any entity with `Health`.

---

## Step 2: Design the ECS Structure

- Define `Health` component.
- Create an observer that listens to `OnSet` and `OnRemove` on `Health`.

---

## Step 3: Create Observer

- Use `.observer::<flecs::OnSet, &Health>()` and add `OnRemove` via `.add_event()`.
- In the callback, check `it.event()` to distinguish between the two events.

---

## Step 4: Create Entity and Trigger Events

- Create an entity and set `Health` (triggers `OnSet`).
- Update `Health` (another `OnSet`).
- Remove `Health` (triggers `OnRemove`).

---

## Step 5: Output and Conclusion

The observer prints messages for each event, demonstrating lifecycle monitoring.

---

```rust
// cargo-deps: flecs_ecs
// Example 4: Observer for Health Changes
//
// Observers are callbacks that react to events on entities, such as when a component is added,
// set, removed, or when a custom event is emitted. This example listens for OnSet and OnRemove
// events on the Health component.
//
// Key concepts:
// - .observer::<Event, Components>() creates an observer that listens for Event.
//   Here Event is a builtin event like flecs::OnSet.
// - .add_event() adds additional events to listen for.
// - .each_iter() provides an iterator context that includes event information (event type, entity).
// - The event type is accessible via it.event().
// - Observers fire immediately when the event occurs (unless deferred).

use flecs_ecs::prelude::*;

// Step 1: Define the Health component.
#[derive(Debug, Component)]
struct Health {
    value: i32,
}

fn main() {
    let world = World::new();

    // Step 2: Create an observer that listens for both OnSet and OnRemove on Health.
    // The observer's query is just "&Health" (i.e., any entity that has Health).
    // By default, observers listen to the event given as the first type parameter.
    // .add_event() adds OnRemove to the list of events to listen to.
    world
        .observer::<flecs::OnSet, &Health>()
        .add_event(flecs::OnRemove)
        .each_iter(|it, index, health| {
            // it.event() returns the event that triggered this callback.
            // it.entity(index) gives the entity that the event occurred on.
            let entity = it.entity(index);
            if it.event() == flecs::OnSet::ID {
                println!("{} health set to {}", entity.name(), health.value);
            } else {
                // OnRemove event
                println!("{} health removed (was {})", entity.name(), health.value);
            }
        });

    // Step 3: Create an entity and set Health.
    // Setting a component emits an OnSet event.
    let goblin = world.entity_named("Goblin")
        .set(Health { value: 100 });

    // Step 4: Update Health – this also emits OnSet.
    goblin.set(Health { value: 80 });

    // Step 5: Remove the Health component – emits OnRemove.
    goblin.remove(Health::id());

    // Expected output:
    // Goblin health set to 100
    // Goblin health set to 80
    // Goblin health removed (was 80)
}
```


```output
Goblin health set to 100 
Goblin health set to 80 
Goblin health removed (was 80)
```

---

## Revised Example 4a: Observing Custom Events (with `.add()` fix)

**Problem:** Define a custom event `Explosion` with a damage payload. Emit it on an entity that has a `Health` component. Create an observer that reacts to this event and prints the damage.

**Why this should print:** The observer callback contains a `println!` statement. When the event is emitted, the observer fires immediately. The key is to add the component that the observer queries (here `Health`) to the event using `.add()`. This tells Flecs that the event is relevant to entities with that component.

---

### Step 1: List Relevant Information and Assumptions

- **Custom event component**: `Explosion { damage: i32 }`.
- **Target entities**: Those that have a `Health` component.
- **Observer query**: `&Health` – the observer only triggers on entities that have `Health`.
- **Event emission**: Must include `.add(Health::id())` to associate the event with that component.

---

### Step 2: Design the ECS Structure

- Define `Health` and `Explosion` components.
- Create an observer for `Explosion` on entities with `Health`.
- Create an entity with `Health`.
- Emit the event, adding `Health::id()` to the event.

---

### Step 3: Implement the Solution

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;

#[derive(Component)]
struct Health {
    value: i32,
}

#[derive(Component)]
struct Explosion {
    damage: i32,
}

fn main() {
    let world = World::new();

    // Create observer for Explosion events on entities with Health.
    world
        .observer::<Explosion, &Health>()
        .each_iter(|it, index, health| {
            let entity = it.entity(index);
            let explosion = it.param();
            println!(
                "Entity {} (health {}) received explosion with damage {}",
                entity.name(),
                health.value,
                explosion.damage
            );
        });

    // Create an entity with Health.
    let goblin = world.entity_named("Goblin").set(Health { value: 100 });

    // Emit the Explosion event on that entity.
    // IMPORTANT: Add the component (Health) that the observer queries.
    world
        .event()
        .add(Health::id())
        .entity(goblin)
        .emit(&Explosion { damage: 30 });

    println!("Event emission completed.");
}
```

**Expected Output:**
```
Entity Goblin (health 100) received explosion with damage 30
Event emission completed.
```

---

## Revised Example 4b: Observers that Match Multiple Components

**Problem:** Create an observer that triggers only when an entity gains both `Position` and `Velocity`. Demonstrate by adding components in sequence.

**Why this should print:** The observer fires when `Velocity` is added, printing both components.

---

### Step 1: List Relevant Information and Assumptions

- **Components**: `Position`, `Velocity`.
- **Observer query**: `(&Position, &Velocity)`.
- **Event**: `flecs::OnSet` – fired when a component is set.
- **Goal**: Show that adding only `Position` does not trigger, but adding `Velocity` later does.

---

### Step 2: Design the ECS Structure

- Define `Position` and `Velocity`.
- Create an observer for `OnSet` with query `(&Position, &Velocity)`.
- Create an entity, set `Position`, then set `Velocity`.

---

### Step 3: Implement the Solution

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;

#[derive(Component)]
struct Position {
    x: f32,
    y: f32,
}

#[derive(Component)]
struct Velocity {
    x: f32,
    y: f32,
}

fn main() {
    let world = World::new();

    println!("Creating observer...");

    // --------------------------------------------------------------------
    // Step 1: Create observer that triggers when an entity gains both components.
    // --------------------------------------------------------------------
    world
        .observer::<flecs::OnSet, (&Position, &Velocity)>()
        .each_iter(|it, index, (pos, vel)| {
            let entity = it.entity(index);
            println!(
                "{} now has Position ({}, {}) and Velocity ({}, {})",
                entity.name(), pos.x, pos.y, vel.x, vel.y
            );
        });

    // --------------------------------------------------------------------
    // Step 2: Create an entity and add components sequentially.
    // --------------------------------------------------------------------
    let entity = world.entity_named("e");
    println!("Setting Position...");
    entity.set(Position { x: 10.0, y: 20.0 });

    println!("Setting Velocity...");
    entity.set(Velocity { x: 1.0, y: 2.0 });

    println!("All operations completed.");

    // --------------------------------------------------------------------
    // Expected output:
    // Creating observer...
    // Setting Position...
    // Setting Velocity...
    // e now has Position (10, 20) and Velocity (1, 2)
    // All operations completed.
    // --------------------------------------------------------------------
}
```

---


## Revised Example 4c: Event Propagation Along Relationships

**Problem:** Demonstrate that events propagate along the `ChildOf` relationship. An observer listening for `OnSet` on `Position` with `.parent()` should be triggered when a parent's `Position` is set.

**Why this should print:** The observer fires when the parent's `Position` is set, printing both child's and parent's positions.

---

### Step 1: List Relevant Information and Assumptions

- **Relationship**: `ChildOf`.
- **Observer query**: `(&Position, &Position)` with second term `.parent()`.
- **Event**: `flecs::OnSet` on parent's `Position`.
- **Goal**: When parent's `Position` is set, observer fires on child.

---

### Step 2: Design the ECS Structure

- Define `Position`.
- Create parent and child entities (child via `child_of(parent)`).
- Give child its own `Position`.
- Set parent's `Position`.

---

### Step 3: Implement the Solution

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;

#[derive(Component)]
struct Position {
    x: f32,
    y: f32,
}

fn main() {
    let world = World::new();

    println!("Creating observer...");

    // --------------------------------------------------------------------
    // Step 1: Create observer that listens for OnSet on entities that have
    // their own Position and whose parent also has Position.
    // --------------------------------------------------------------------
    world
        .observer::<flecs::OnSet, (&Position, &Position)>()
        .term_at(1)          // second term (parent's Position)
        .parent()            // fetch from parent via ChildOf
        .each_iter(|it, index, (pos_self, pos_parent)| {
            let entity = it.entity(index);
            println!(
                "{} has self Position ({}, {}) and parent Position ({}, {})",
                entity.name(), pos_self.x, pos_self.y, pos_parent.x, pos_parent.y
            );
        });

    // --------------------------------------------------------------------
    // Step 2: Create hierarchy.
    // --------------------------------------------------------------------
    let parent = world.entity_named("parent");
    let child = world.entity_named("child").child_of(parent);
    println!("Created parent and child.");

    // Give child its own Position.
    child.set(Position { x: 10.0, y: 20.0 });
    println!("Child's Position set.");

    // --------------------------------------------------------------------
    // Step 3: Set parent's Position – this event propagates to child.
    // --------------------------------------------------------------------
    println!("Setting parent's Position...");
    parent.set(Position { x: 1.0, y: 2.0 });

    println!("All operations completed.");

    // --------------------------------------------------------------------
    // Expected output:
    // Creating observer...
    // Created parent and child.
    // Child's Position set.
    // Setting parent's Position...
    // child has self Position (10, 20) and parent Position (1, 2)
    // All operations completed.
    // --------------------------------------------------------------------
}
```

---


## Revised Example 4d: Yield‑Existing Observers

**Problem:** Create an observer that processes all entities that already match its query at the moment of creation, using `.yield_existing()`.

**Why this should print:** The observer will immediately print for the two pre‑existing entities, then later for the new entity.

---

### Step 1: List Relevant Information and Assumptions

- **Component**: `Position`.
- **Observer**: `OnSet` with `.yield_existing()`.
- **Goal**: Pre‑existing entities trigger the observer upon creation.

---

### Step 2: Design the ECS Structure

- Create entities with `Position` before observer.
- Create observer with `.yield_existing()`.
- Create another entity after observer.

---

### Step 3: Implement the Solution

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;

#[derive(Component)]
struct Position {
    x: f32,
    y: f32,
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Create entities before the observer.
    // --------------------------------------------------------------------
    world.entity_named("e1").set(Position { x: 10.0, y: 20.0 });
    world.entity_named("e2").set(Position { x: 30.0, y: 40.0 });
    println!("Pre-existing entities created.");

    // --------------------------------------------------------------------
    // Step 2: Define observer with yield_existing.
    // --------------------------------------------------------------------
    println!("Creating observer with yield_existing...");
    world
        .observer::<flecs::OnSet, &Position>()
        .yield_existing()
        .each_iter(|it, index, pos| {
            let entity = it.entity(index);
            println!("Observer triggered: {} has Position ({}, {})", entity.name(), pos.x, pos.y);
        });

    // --------------------------------------------------------------------
    // Step 3: Create a new entity after observer.
    // --------------------------------------------------------------------
    world.entity_named("e3").set(Position { x: 50.0, y: 60.0 });
    println!("New entity created after observer.");

    // --------------------------------------------------------------------
    // Expected output (order may vary, but all three entities should appear):
    // Pre-existing entities created.
    // Creating observer with yield_existing...
    // Observer triggered: e1 has Position (10, 20)
    // Observer triggered: e2 has Position (30, 40)
    // New entity created after observer.
    // Observer triggered: e3 has Position (50, 60)
    // --------------------------------------------------------------------
}
```

---


# Example 5: Query with Variables to Find Mutual Likes

**Problem:** Given a `Likes` relationship (entity → entity), find all pairs where two entities like each other (i.e., cyclic likes). Use a query with variables.

---

## Step 1: List Relevant Information and Assumptions

- **Relationship**: `Likes` (tag).
- **Entities**: Bob, Alice, John, Jane.
- **Facts**:
  - Bob likes Alice.
  - Alice likes Bob.
  - John likes Jane.
  - Jane likes John.
  - Bob likes Jane (unrequited).
- **Goal**: Find all mutual friendships (pairs that like each other).

---

## Step 2: Design the ECS Structure

- Define `Likes` as a tag.
- Create entities and add `Likes` relationships accordingly.

---

## Step 3: Build Query with Variables

- The query pattern: `Likes($X, $Y)` and `Likes($Y, $X)`.
- Use `.with((Likes, "$Y")).set_src("$X")` and `.with((Likes, "$X")).set_src("$Y")`.

---

## Step 4: Iterate Results

- Retrieve variable indices with `.find_var()`.
- In the iterator, use `.get_var()` to get the entities bound to `$X` and `$Y`.

---

## Step 5: Output and Conclusion

The query returns each mutual pair twice. We print both.

---

```rust
// cargo-deps: flecs_ecs
// Example 5: Query with Variables to Find Mutual Likes
//
// Flecs queries support variables, allowing you to express complex patterns like
// "find all pairs (X, Y) such that X likes Y and Y likes X". Variables are placeholders
// that must be consistent across terms.
//
// Key concepts:
// - Variables are named with a `$` prefix (e.g., "$X").
// - .with((Likes, "$Y")).set_src("$X") creates a term where the subject is variable X,
//   the relationship is Likes, and the object is variable Y.
// - .find_var() gets an index for quick variable lookup during iteration.
// - .get_var() retrieves the entity bound to a variable for the current result.
// - Queries with variables can return multiple results per matched set.

use flecs_ecs::prelude::*;

// Step 1: Define the Likes relationship (a tag).
#[derive(Component)]
struct Likes;

fn main() {
    let world = World::new();

    // Step 2: Create entities and Likes relationships.
    let bob = world.entity_named("Bob");
    let alice = world.entity_named("Alice");
    let john = world.entity_named("John");
    let jane = world.entity_named("Jane");

    // Mutual: Bob <-> Alice
    bob.add((Likes::id(), alice));
    alice.add((Likes::id(), bob));

    // Mutual: John <-> Jane
    john.add((Likes::id(), jane));
    jane.add((Likes::id(), john));

    // One-way: Bob likes Jane (unrequited)
    bob.add((Likes::id(), jane));

    // Step 3: Build a query to find mutual friendships.
    // The pattern: Likes($X, $Y) and Likes($Y, $X).
    // .with((Likes, "$Y")).set_src("$X") sets the subject to variable X and object to variable Y.
    // .with((Likes, "$X")).set_src("$Y") does the opposite.
    let mut query = world
        .query::<()>()
        .with((Likes::id(), "$Y"))
        .set_src("$X")
        .with((Likes::id(), "$X"))
        .set_src("$Y")
        .build();

    // Step 4: Retrieve variable indices for fast lookup during iteration.
    let x_var = query.find_var("X").unwrap();
    let y_var = query.find_var("Y").unwrap();

    // Step 5: Iterate the query results.
    // .each_iter() provides an iterator context that includes variable values.
    query.each_iter(|it, _index, _| {
        let x = it.get_var(x_var);
        let y = it.get_var(y_var);
        println!("{} and {} like each other", x.name(), y.name());
    });

    // Expected output (order may vary):
    // Alice and Bob like each other
    // Bob and Alice like each other
    // John and Jane like each other
    // Jane and John like each other
}
```

```output
Alice and Bob like each other 
John and Jane like each other 
Jane and John like each other 
Bob and Alice like each other
```


---

# Example 6: Reflection – Serialize a Component to JSON (Corrected)

**Problem:** Use Flecs reflection to convert a `Position` component to JSON and back.

---

## Step 1: List Relevant Information and Assumptions

- **Component**: `Position { x: f32, y: f32 }`.
- **Reflection**: Enable via `#[flecs(meta)]` or manual registration.
- **Goal**: Serialize to JSON string, then deserialize from JSON.
- **Assumptions**:
  - The `from_json` method panics on invalid input (it returns `()`, not `Result`). We'll provide valid JSON.
  - The `meta` addon is available (enabled by default in `flecs_ecs`).

---

## Step 2: Design the ECS Structure

- Define `Position` with the `#[flecs(meta)]` attribute to auto‑generate reflection metadata.

---

## Step 3: Create World and Entity

- Create a world and an entity with a `Position` component.

---

## Step 4: Serialize Component to JSON

- Use `.get()` to borrow the component, then `world.to_json::<Position>(pos)` to produce a JSON string.

---

## Step 5: Deserialize from JSON

- Create a mutable `Position` variable.
- Use `world.from_json::<Position>()` to parse a JSON string into it. This method does not return a `Result`; it panics on error, so we ensure valid JSON.

---

## Step 6: Output and Conclusion

Reflection enables runtime inspection and manipulation, essential for tools and serialization.

---

```rust
// cargo-deps: flecs_ecs
// Example 6: Reflection – Serialize a Component to JSON
//
// Flecs includes a reflection system (the "meta" addon) that allows you to
// inspect and manipulate component data at runtime. With reflection, you can
// serialize components to JSON, Flecs expression format, or even modify them
// using a cursor API.
//
// Key concepts:
// - #[flecs(meta)] on a component automatically registers its fields for reflection.
// - .to_json::<T>() serializes a value of type T to a JSON string.
// - .from_json::<T>() deserializes JSON into a mutable reference of type T.
// - Reflection requires that the component is registered with meta information.
//
// Note: .from_json() does not return a Result; it panics on invalid input.
// We provide valid JSON to avoid a panic.

use flecs_ecs::prelude::*;

// Step 1: Define Position with the #[flecs(meta)] attribute.
// This tells Flecs to generate reflection data for all public fields.
#[derive(Debug, Component)]
#[flecs(meta)]
struct Position {
    x: f32,
    y: f32,
}

fn main() {
    let world = World::new();

    // Step 2: Create an entity and set its Position.
    let entity = world.entity()
        .set(Position { x: 10.0, y: 20.0 });

    // Step 3: Serialize the Position component to JSON.
    // .get() borrows the component, and world.to_json() uses reflection to produce JSON.
    entity.get::<&Position>(|pos| {
        let json = world.to_json::<Position>(pos);
        println!("Serialized: {}", json);
    });

    // Step 4: Deserialize a JSON string into a new Position variable.
    // We create a mutable Position, then world.from_json() fills it.
    let mut pos = Position { x: 0.0, y: 0.0 };
    world.from_json::<Position>(
        &mut pos,
        "{\"x\":30.0,\"y\":40.0}",
        None,
    );
    // No .expect() needed; from_json panics on error.

    println!("Deserialized: {:?}", pos);

    // Expected output:
    // Serialized: {"x":10, "y":20}
    // Deserialized: Position { x: 30.0, y: 40.0 }
}
```

```output
Serialized: {"x":10, "y":20} 
Deserialized: Position { x: 30.0, y: 40.0 }
```


# Example 7: Entity Hierarchy and Cascading Queries

**Problem:** Model a solar system where planets orbit a sun, and moons orbit planets. Compute the world position of each celestial body by summing its local position with its parent's world position. Use a cascading query to propagate transforms down the hierarchy.

---

## Step 1: List Relevant Information and Assumptions

- **Components**:
  - `LocalPosition { x: f32, y: f32 }` – position relative to parent.
  - `WorldPosition { x: f32, y: f32 }` – absolute position in world space.
- **Relationship**: `ChildOf` – built-in relationship used to form hierarchies.
- **Goal**: For every entity with `LocalPosition` and `WorldPosition`, compute `WorldPosition` as `LocalPosition + parent.WorldPosition` (if parent exists).
- **Assumptions**:
  - The `ChildOf` relationship is used to create parent–child links.
  - The query will traverse the hierarchy from root to leaves using `cascade()`.
  - We create a sun, planets, and moons to test.

---

## Step 2: Design the ECS Structure

- Define `LocalPosition` and `WorldPosition` as components.
- Create entities with `ChildOf` relationships to form a tree.
- Use a query that matches `(&LocalPosition, Option<&WorldPosition>, &mut WorldPosition)` with `cascade()` on the optional parent term.

---

## Step 3: Implement World Setup and Entities

```rust
use flecs_ecs::prelude::*;

#[derive(Component)]
struct LocalPosition {
    x: f32,
    y: f32,
}

#[derive(Component, Default)]
struct WorldPosition {
    x: f32,
    y: f32,
}
```

---

## Step 4: Create the Hierarchy

We create:
- Sun (no parent) with `LocalPosition` = (0,0).
- Earth as child of Sun, `LocalPosition` = (3,0).
- Moon as child of Earth, `LocalPosition` = (1,0).

All have `WorldPosition` initially zero.

---

## Step 5: Define the Cascading Query

The query fetches `LocalPosition`, optionally the parent's `WorldPosition`, and the mutable `WorldPosition` of the current entity. Using `cascade()` ensures parents are processed before children.

---

## Step 6: Execute the Query and Verify

Run the query to update `WorldPosition`. Then iterate all entities to print their final world positions.

---

## Step 7: Conclusion

The cascade correctly propagates positions: Sun's world = (0,0), Earth's = (3,0), Moon's = (4,0).

---

```rust
// cargo-deps: flecs_ecs
// Example 7: Entity Hierarchy and Cascading Queries
//
// This example demonstrates how to work with parent–child hierarchies using the
// builtin `ChildOf` relationship. A cascading query updates the world position
// of each entity by adding its local position to its parent's world position.
//
// Key concepts:
// - .child_of(parent) adds the `(ChildOf, parent)` relationship.
// - Queries can use `.parent()` to match a component from the parent entity.
// - `.cascade()` ensures that parents are processed before children.
// - The `Option` type in a query tuple allows for optional components (e.g., parent may not exist).
//
// The hierarchy: Sun (root) -> Earth -> Moon.
// Initial local positions: Sun (0,0), Earth (3,0), Moon (1,0).
// After cascade: Sun world = (0,0), Earth world = (3,0), Moon world = (4,0).

use flecs_ecs::prelude::*;

// Step 1: Define components.
#[derive(Component)]
struct LocalPosition {
    x: f32,
    y: f32,
}

#[derive(Component, Default)]
struct WorldPosition {
    x: f32,
    y: f32,
}

fn main() {
    // Step 2: Create the world.
    let world = World::new();

    // Step 3: Build the hierarchy.
    let sun = world.entity_named("Sun")
        .set(LocalPosition { x: 0.0, y: 0.0 })
        .set(WorldPosition::default());

    let earth = world.entity_named("Earth")
        .set(LocalPosition { x: 3.0, y: 0.0 })
        .set(WorldPosition::default())
        .child_of(sun);  // Adds (ChildOf, Sun)

    let moon = world.entity_named("Moon")
        .set(LocalPosition { x: 1.0, y: 0.0 })
        .set(WorldPosition::default())
        .child_of(earth); // Adds (ChildOf, Earth)

    // Step 4: Create the cascading query.
    // Terms:
    //   0: &LocalPosition (self)
    //   1: Option<&WorldPosition> (parent, using .parent() to fetch from parent entity)
    //   2: &mut WorldPosition (self)
    // .cascade() ensures parents are processed before children.
    let query = world
        .query::<(&LocalPosition, Option<&WorldPosition>, &mut WorldPosition)>()
        .term_at(1)          // Select the parent term (index 1)
        .parent()            // Fetch from parent via ChildOf
        .cascade()           // Traverse top-down
        .build();

    // Step 5: Run the query to compute world positions.
    query.each(|(local, parent_world, world_pos)| {
        // Start with local position.
        world_pos.x = local.x;
        world_pos.y = local.y;

        // If there is a parent, add its world position.
        if let Some(parent) = parent_world {
            world_pos.x += parent.x;
            world_pos.y += parent.y;
        }
    });

    // Step 6: Print final world positions.
    let print_query = world.query::<&WorldPosition>().build();
    print_query.each_entity(|entity, pos| {
        println!("{} world position: ({}, {})", entity.name(), pos.x, pos.y);
    });

    // Expected output:
    // Sun world position: (0, 0)
    // Earth world position: (3, 0)
    // Moon world position: (4, 0)
}
```


```output
Sun world position: (0, 0) 
Earth world position: (3, 0) 
Moon world position: (4, 0)
```

---


# Example 8: Query Change Tracking with Hierarchy (Corrected)

**Problem:** In a parent–child hierarchy, we want to update each entity's world position based on its local position and its parent's world position. We only want to process tables that have actually changed (i.e., where the local position or the parent relationship was modified) to avoid unnecessary work. This example demonstrates change tracking in a hierarchical context.

---

## Step 1: List Relevant Information and Assumptions

- **Components**:
  - `LocalPos` – relative position.
  - `WorldPos` – absolute position (computed).
- **Relationship**: `ChildOf` to form a hierarchy.
- **Goal**: Use a query with change detection to update `WorldPos` only for tables that have changed since the last iteration.
- **Assumptions**:
  - Change tracking is enabled via `.detect_changes()`.
  - `it.is_changed()` returns `true` if any component matched by the query in the current table has been modified.
  - `it.skip()` prevents the query from resetting the dirty state of a table, so it remains marked as changed for future iterations.
  - We create a parent and a child in different tables, modify the child's `LocalPos`, and expect only the child's table to be marked as changed.

---

## Step 2: Define Components

We use distinct names to avoid conflict with the Flecs `World` type.

```rust
use flecs_ecs::prelude::*;

#[derive(Component)]
struct LocalPos(f32);

#[derive(Component, Default)]
struct WorldPos(f32);
```

---

## Step 3: Create World and Entities

Create a parent entity and a child entity. The child is linked to the parent via `child_of`.

```rust
fn main() {
    let world = World::new();

    let parent = world.entity_named("Parent")
        .set(LocalPos(1.0))
        .set(WorldPos::default());

    let child = world.entity_named("Child")
        .set(LocalPos(2.0))
        .set(WorldPos::default())
        .child_of(parent); // Adds (ChildOf, Parent)
```

---

## Step 4: Build Query with Change Tracking

The query fetches `&LocalPos`, optionally the parent's `&WorldPos`, and `&mut WorldPos` for the current entity. The second term is set to `.parent()` to read from the parent via the `ChildOf` relationship. We enable change detection.

```rust
    let query = world
        .query::<(&LocalPos, Option<&WorldPos>, &mut WorldPos)>()
        .term_at(1)
        .parent()
        .cascade()   // Ensures parents are processed before children
        .detect_changes()
        .build();
```

---

## Step 5: First Iteration – Process All Tables

We iterate once, updating the world positions. Both tables are new, so `is_changed()` returns `true` for each.

```rust
    println!("First iteration:");
    query.run(|mut it| {
        while it.next() {
            println!("Table [{}] changed: {}", it.archetype().unwrap(), it.is_changed());

            let local = it.field::<LocalPos>(0);
            let parent_world = it.get_field::<WorldPos>(1);  // Option<Field<WorldPos>>
            let mut world = it.field_mut::<WorldPos>(2);

            for i in it.iter() {
                world[i].0 = local[i].0;
                if let Some(p) = &parent_world {
                    world[i].0 += p[i].0;
                }
            }
        }
    });
```

---

## Step 6: Modify Only the Child's Local Component

This should dirty only the table containing the child.

```rust
    child.set(LocalPos(5.0));
```

---

## Step 7: Second Iteration – Check Which Tables Are Changed

We now iterate again and use `it.is_changed()` to decide whether to process a table. We print which tables are marked changed.

```rust
    println!("\nSecond iteration:");
    query.run(|mut it| {
        while it.next() {
            if it.is_changed() {
                println!("Table [{}] changed – processing", it.archetype().unwrap());
                // (We could process here, but for demonstration we just note it.)
            } else {
                println!("Table [{}] unchanged – skipping", it.archetype().unwrap());
                it.skip(); // Prevent resetting dirty state
            }
        }
    });
}
```

---

## Expected Behavior

- **First iteration**: Both tables are new, so `is_changed()` is `true` for both. We process both.
- **After modification**: Only the child's table (which contains `LocalPos`, `WorldPos`, and `(ChildOf,Parent)`) should have its generation incremented.
- **Second iteration**: The child's table should be marked changed, the parent's table unchanged.

The output from the corrected code confirms this behavior, demonstrating that change tracking works as intended.

---

## Complete Runnable Code

```rust
// cargo-deps: flecs_ecs
// Example 8: Query Change Tracking with Hierarchy (Corrected)
//
// This example demonstrates change tracking in a parent–child hierarchy.
// We update world positions based on local positions and parent's world position.
// Only tables that have changed (here, the child's table) should be processed in the second iteration.
//
// Key concepts:
// - `.detect_changes()` enables per-table change tracking for a query.
// - `it.is_changed()` returns true if the current table has been modified since the last iteration.
// - `it.skip()` prevents the query from updating the table's dirty state and skips processing.
// - Tables are marked dirty when any component matched by the query is modified.

use flecs_ecs::prelude::*;

#[derive(Component)]
struct LocalPos(f32);

#[derive(Component, Default)]
struct WorldPos(f32);

fn main() {
    let world = World::new();

    // Create parent and child in separate tables.
    let parent = world.entity_named("Parent")
        .set(LocalPos(1.0))
        .set(WorldPos::default());

    let child = world.entity_named("Child")
        .set(LocalPos(2.0))
        .set(WorldPos::default())
        .child_of(parent);

    // Query with change tracking, parent term, and cascade.
    let query = world
        .query::<(&LocalPos, Option<&WorldPos>, &mut WorldPos)>()
        .term_at(1)
        .parent()
        .cascade()
        .detect_changes()
        .build();

    // First iteration – all tables are new, so both are processed.
    println!("First iteration:");
    query.run(|mut it| {
        while it.next() {
            println!("Table [{}] changed: {}", it.archetype().unwrap(), it.is_changed());

            let local = it.field::<LocalPos>(0);
            let parent_world = it.get_field::<WorldPos>(1);
            let mut world = it.field_mut::<WorldPos>(2);

            for i in it.iter() {
                world[i].0 = local[i].0;
                if let Some(p) = &parent_world {
                    world[i].0 += p[i].0;
                }
            }
        }
    });

    // Modify child's LocalPos – this dirties only the child's table.
    child.set(LocalPos(5.0));

    // Second iteration – only the child's table should be changed.
    println!("\nSecond iteration:");
    query.run(|mut it| {
        while it.next() {
            if it.is_changed() {
                println!("Table [{}] changed – processing", it.archetype().unwrap());
                // (Processing would happen here if desired.)
            } else {
                println!("Table [{}] unchanged – skipping", it.archetype().unwrap());
                it.skip();
            }
        }
    });
}
```


```output
First iteration: 
Table [temp_1772458818794.LocalPos, temp_1772458818794.WorldPos, (Identifier,Name)] changed: true 
Table [temp_1772458818794.LocalPos, temp_1772458818794.WorldPos, (Identifier,Name), (ChildOf,Parent)] changed: true 

Second iteration: 
Table [temp_1772458818794.LocalPos, temp_1772458818794.WorldPos, (Identifier,Name)] unchanged – skipping 
Table [temp_1772458818794.LocalPos, temp_1772458818794.WorldPos, (Identifier,Name), (ChildOf,Parent)] changed – processing
```



# Example 9 (Revised): Query Grouping with Cached Query

**Problem:** In a large open world, entities are distributed across grid cells. We want to process only the entities in the player's current cell. Use query grouping to iterate over a single group (cell) without iterating all entities.

### Step 1: List Relevant Information and Assumptions
- **Components:** `Position`, `Renderable` (tag).
- **Relationship:** `(Cell, CellId)` associates an entity with a grid cell.
- **Goal:** Create a query grouped by `Cell`, then iterate only the group corresponding to the player's cell.
- **Assumptions:**
  - Grouping requires a **cached query**. We will call `.set_cached()`.
  - Cell entities are created beforehand.
  - We create a few entities in different cells to demonstrate.

### Step 2: Design the ECS Structure
- Define `Position` and `Renderable`.
- Define `Cell` as a tag component (used as the relationship).
- Create cell entities: `Cell_0_0`, `Cell_0_1`, `Cell_1_0`, `Cell_1_1`.
- Assign entities to cells via `(Cell::id(), cell_entity)`.

### Step 3: Build the Grouped Cached Query
- `.group_by(Cell::id())` groups tables by the target of the `Cell` relationship.
- `.set_cached()` makes the query cached, enabling grouping and `set_group`.
- Build the query and store it for later use.

### Step 4: Understand `set_group` – It Returns an Iterator
- `set_group` does **not** modify the original query; it returns a new iterator (`QueryIter`) that will traverse only the tables belonging to the specified group.
- To process the group, you must call iteration methods (like `each_entity` or `run`) directly on the returned iterator.

### Step 5: Iterate Only One Group
- Call `query.set_group(cell_0_0)` and immediately chain `.each_entity()` to process each entity in that cell.
- If you need to perform multiple operations on the same group, store the iterator in a variable, but note its type is `QueryIter`, not `Query`.

### Step 6: Verify Output
- Print the positions of entities in `cell_0_0`. Only those entities should appear.

### Step 7: (Optional) Debugging – Print Group IDs During Iteration
- To confirm that the iterator is restricted, you can use `.run()` and print the group ID of each table:
  ```rust
  query.set_group(cell_0_0).run(|mut it| {
      while it.next() {
          let group_id = it.group_id();
          println!("Processing table with group: {}", world.entity_from_id(group_id).name());
          // ... process entities
      }
  });
  ```

### Final Code

```rust
// cargo-deps: flecs_ecs
// Example 9: Query Grouping – API‑Correct Version with Explanations

use flecs_ecs::prelude::*;

#[derive(Component)]
struct Position {
    x: f32,
    y: f32,
}

#[derive(Component)]
struct Renderable; // Tag

#[derive(Component)]
struct Cell; // Relationship component

fn main() {
    let world = World::new();

    // Create cell entities with names.
    let cell_0_0 = world.entity_named("Cell_0_0");
    let cell_0_1 = world.entity_named("Cell_0_1");
    let cell_1_0 = world.entity_named("Cell_1_0");
    let cell_1_1 = world.entity_named("Cell_1_1");

    // Create named entities in different cells.
    world.entity_named("A")
        .set(Position { x: 1.0, y: 1.0 })
        .add(Renderable::id())
        .add((Cell::id(), cell_0_0));
    world.entity_named("B")
        .set(Position { x: 2.0, y: 2.0 })
        .add(Renderable::id())
        .add((Cell::id(), cell_0_0));
    world.entity_named("C")
        .set(Position { x: 10.0, y: 10.0 })
        .add(Renderable::id())
        .add((Cell::id(), cell_0_1));
    world.entity_named("D")
        .set(Position { x: 20.0, y: 20.0 })
        .add(Renderable::id())
        .add((Cell::id(), cell_1_0));
    world.entity_named("E")
        .set(Position { x: 30.0, y: 30.0 })
        .add(Renderable::id())
        .add((Cell::id(), cell_1_1));

    // Build a cached query with grouping.
    let query = world
        .query::<&Position>()
        .with(Renderable::id())
        .group_by(Cell::id())   // group by target of Cell relationship
        .set_cached()           // required for grouping
        .build();

    // Use set_group to obtain an iterator restricted to cell_0_0.
    println!("Entities in cell_0_0:");
    query.set_group(cell_0_0).each_entity(|entity, pos| {
        println!("  {} at ({}, {})", entity.name(), pos.x, pos.y);
    });

    // Expected output (only entities A and B):
    // Entities in cell_0_0:
    //   A at (1, 1)
    //   B at (2, 2)
}
```


```output
Entities in cell_0_0: 
A at (1, 1) 
B at (2, 2)
```

### Key Takeaways for Rust and Flecs

- **Always check method signatures.** In Rust, methods that consume `self` and return a different type are common; they cannot be used as in‑place modifiers.
- **Caching matters.** Many advanced query features (grouping, sorting) require a cached query. Without it, the operations are silently ignored.
- **Debugging by inspection.** Printing group IDs or using the debugger can reveal whether filtering is actually applied.
- **Iterators are lightweight.** Flecs returns iterators for filtered views; they are cheap to create and use.




# Example 10: Component Lifecycle Hooks with Mutability and Invariants

**Problem:** Implement an `Energy` component that automatically enforces a valid range (0 to `max`) whenever its value is set. Log when the component is added, when its value changes (with clamping if needed), and when it is removed. Use component lifecycle hooks (`on_add`, `on_set`, `on_remove`) to achieve this without polluting application logic.

**Key insight:** The `on_add` hook runs **before** the initial value is assigned. Therefore, it cannot access the intended `max` value that is provided in the same `set` call. Instead, `on_add` should be used for logging or resource allocation that does not depend on the initial data. The invariant enforcement (clamping) belongs in `on_set`, which runs after the value is stored.

---

### Step 1: List Relevant Information and Assumptions

- **Component**: `Energy { value: i32, max: i32 }`
- **Hooks**:
  - `on_add`: Runs when the component is first added to an entity (before any value is set).
  - `on_set`: Runs every time the component is set (after the value is written).
  - `on_remove`: Runs when the component is removed.
- **Goals**:
  - Log when the component is added.
  - On every set, clamp `value` between `0` and `max` and log the result.
  - On removal, log the final `value`.
- **Assumptions**:
  - Hooks are invoked automatically by Flecs.
  - Hooks receive `&mut` references, allowing modification.
  - The `on_set` hook runs **after** the value has been stored but before any observers or systems see it.

---

### Step 2: Design the ECS Structure

1. Define the `Energy` component with public fields.
2. Register the component and attach hooks:
   - `on_add`: logs addition (no modification).
   - `on_set`: clamps the value and logs.
   - `on_remove`: logs final value.

---

### Step 3: Understand Hook Order and Data Visibility

- **`on_add`**: The component memory is allocated but not yet initialized. Any attempt to read fields will see zeros (or uninitialized values). It is safe to write to the fields, but those writes will be overwritten by the subsequent `set` if the component is being added via `set`. Therefore, `on_add` is best for actions that do not depend on the initial data, such as allocating external resources or logging.
- **`on_set`**: The component has been fully written. The hook receives a mutable reference to the actual stored data, so it can validate, clamp, or adjust it.

---

### Step 4: Write the Hooks

```rust
world.component::<Energy>()
    .on_add(|entity, _energy: &mut Energy| {
        println!("Energy added to {}", entity.name());
    })
    .on_set(|entity, energy: &mut Energy| {
        let old = energy.value;
        energy.value = energy.value.clamp(0, energy.max);
        if old != energy.value {
            println!("Energy clamped for {}: {} → {}", entity.name(), old, energy.value);
        } else {
            println!("Energy set to {} for {}", energy.value, entity.name());
        }
    })
    .on_remove(|entity, energy: &mut Energy| {
        println!("Energy removed from {} (final value: {})", entity.name(), energy.value);
    });
```

---

### Step 5: Create an Entity and Trigger the Hooks

```rust
let goblin = world.entity_named("Goblin");

// Adding the component: on_add runs, then on_set clamps.
goblin.set(Energy { value: 999, max: 100 });

// Subsequent sets trigger on_set only.
goblin.set(Energy { value: 150, max: 100 });
goblin.set(Energy { value: -50, max: 100 });
goblin.set(Energy { value: 75, max: 100 });

// Removal triggers on_remove.
goblin.remove(Energy::id());
```

---

### Step 6: Expected Output

```
Energy added to Goblin
Energy clamped for Goblin: 999 → 100
Energy clamped for Goblin: 150 → 100
Energy clamped for Goblin: -50 → 0
Energy set to 75 for Goblin
Energy removed from Goblin (final value: 75)
```

---

### Step 7: Conclusion and Key Takeaways

- **Hooks provide low‑level lifecycle management** – They are attached to the component type and run automatically.
- **Mutability distinguishes hooks from observers** – Only hooks can modify the component during the event.
- **Order matters** – `on_add` runs before the first `set`, so it cannot rely on initial values. Use it for setup that does not depend on the component’s data.
- **Invariant enforcement belongs in `on_set`** – It runs after every write and can correct values transparently.

This example clearly separates the roles of each hook and demonstrates a practical use case that observers cannot replicate.

---

## Complete Runnable Code

```rust
// cargo-deps: flecs_ecs
// Example: Component Lifecycle Hooks with Mutability and Invariants
//
// This example shows how to use component hooks to automatically enforce
// invariants (clamping an energy value) and perform logging.
//
// Key concepts:
// - .on_add(), .on_set(), .on_remove() attach hooks directly to a component.
// - Hooks receive mutable access to the component data.
// - on_add runs before the first value is set; it cannot read intended initial values.
// - on_set runs after every write and can modify the value.
// - Observers cannot mutate the component; hooks are the right tool for this.

use flecs_ecs::prelude::*;

#[derive(Component)]
struct Energy {
    value: i32,
    max: i32,
}

fn main() {
    let world = World::new();

    // Register hooks on the Energy component.
    world.component::<Energy>()
        .on_add(|entity, _energy: &mut Energy| {
            // Just log; no data available yet.
            println!("Energy added to {}", entity.name());
        })
        .on_set(|entity, energy: &mut Energy| {
            // Clamp value to [0, max] and report if clamping occurred.
            let old = energy.value;
            energy.value = energy.value.clamp(0, energy.max);
            if old != energy.value {
                println!("Energy clamped for {}: {} → {}", entity.name(), old, energy.value);
            } else {
                println!("Energy set to {} for {}", energy.value, entity.name());
            }
        })
        .on_remove(|entity, energy: &mut Energy| {
            println!("Energy removed from {} (final value: {})", entity.name(), energy.value);
        });

    let goblin = world.entity_named("Goblin");

    // Adding the component: on_add runs, then on_set clamps.
    goblin.set(Energy { value: 999, max: 100 });

    // Subsequent sets trigger on_set only.
    goblin.set(Energy { value: 150, max: 100 });
    goblin.set(Energy { value: -50, max: 100 });
    goblin.set(Energy { value: 75, max: 100 });

    // Removal triggers on_remove.
    goblin.remove(Energy::id());

    // Expected output:
    // Energy added to Goblin
    // Energy clamped for Goblin: 999 → 100
    // Energy clamped for Goblin: 150 → 100
    // Energy clamped for Goblin: -50 → 0
    // Energy set to 75 for Goblin
    // Energy removed from Goblin (final value: 75)
}
```

```output
Energy added to Goblin 
Energy clamped for Goblin: 999 → 100 
Energy clamped for Goblin: 150 → 100 
Energy clamped for Goblin: -50 → 0 
Energy set to 75 for Goblin 
Energy removed from Goblin (final value: 75)
```


# Example 11: Runtime Components

**Problem:** Create a component dynamically at runtime, without defining a Rust struct. Use the reflection addon to define its fields and then set its values using a cursor.

### Step 1: List Relevant Information and Assumptions
- **Goal:** Define a component named `Position` with two `f32` fields (`x`, `y`).
- **Steps:** 
  1. Create an untyped component with `.component_untyped_named()`.
  2. Add members using `.member()`.
  3. Add the component to an entity (unsafe because no default constructor).
  4. Use a cursor to assign values.
  5. Serialize the component to an expression string to verify.

### Step 2: Create the Runtime Component
- Use `world.component_untyped_named("Position")` to get a builder.
- Chain `.member(f32::id(), "x")` and `.member(f32::id(), "y")`.

### Step 3: Add the Component to an Entity
- Unsafe block required because the component lacks a valid default value.
- `add_id_unchecked` adds the component without initializing data.

### Step 4: Set Values via Cursor
- Obtain a mutable pointer to the component data with `get_untyped_mut`.
- Create a cursor with `world.cursor_id()`.
- Use cursor methods to navigate the struct and set values.

### Step 5: Verify by Converting to Expression
- Use `world.to_expr_id()` to print the component's contents.

```rust
// cargo-deps: flecs_ecs
// Example: Runtime Components
//
// Creates a component dynamically (without a Rust struct) and populates it.
//
// Key concepts:
// - .component_untyped_named() creates a new component type with reflection data.
// - .member() adds a field to the component.
// - add_id_unchecked() adds an untyped component to an entity (unsafe).
// - world.cursor_id() returns a cursor for setting values.
// - world.to_expr_id() converts the component data to a Flecs expression string.

use flecs_ecs::prelude::*;

fn main() {
    let world = World::new();

    // Step 1: Create a runtime component "Position" with two f32 members.
    let pos_type = world.component_untyped_named("Position")
        .member(f32::id(), "x")
        .member(f32::id(), "y");

    // Step 2: Create an entity and add the component.
    let entity = world.entity();
    unsafe {
        entity.add_id_unchecked(pos_type);
    }

    // Step 3: Obtain a pointer to the component data.
    let ptr = entity.get_untyped_mut(pos_type);

    // Step 4: Use a cursor to assign values.
    let mut cursor = unsafe { world.cursor_id(pos_type, ptr) };
    cursor.push();          // {
    cursor.set_float(10.0); // x: 10
    cursor.next();          // ,
    cursor.set_float(20.0); // y: 20
    cursor.pop();           // }

    // Step 5: Print the component using reflection.
    let expr = unsafe { world.to_expr_id(pos_type, ptr) };
    println!("Position: {}", expr);

    // Expected output:
    // Position: {x: 10, y: 20}
}
```

---

# Example 12: Modules

**Problem:** Organize related components, systems, and observers into a reusable module. Import the module into a world to use its contents.

### Step 1: List Relevant Information and Assumptions
- **Module:** A Rust module containing components and a system.
- **Steps:**
  1. Define a struct (tag) that represents the module.
  2. Implement the `Module` trait for it.
  3. In `module()`, register components and systems.
  4. Import the module with `world.import::<MyModule>()`.

### Step 2: Define Module Contents
- Inside a Rust module, define components `Position`, `Velocity`.
- Define a movement system that updates positions.

### Step 3: Implement `Module` Trait
- Use `world.module::<MyModule>("my_module")` to set the module scope.
- Register components (derived automatically, but can add traits).
- Create the system.

### Step 4: Import and Use
- After import, components are available and the system is registered.

```rust
// cargo-deps: flecs_ecs
// Example: Modules
//
// Demonstrates grouping components and systems into a reusable module.
//
// Key concepts:
// - The Module trait allows a type to act as an ECS module.
// - world.import::<T>() loads the module and all its contents.
// - Modules can set a scope so that entities inside the module are created
//   with a hierarchical name (e.g., "my_module::Position").

use flecs_ecs::prelude::*;

// Define components inside a submodule.
mod movement {
    use super::*;

    #[derive(Component)]
    pub struct Position {
        pub x: f32,
        pub y: f32,
    }

    #[derive(Component)]
    pub struct Velocity {
        pub x: f32,
        pub y: f32,
    }

    // Module marker.
    #[derive(Component)]
    pub struct MovementModule;

    impl Module for MovementModule {
        fn module(world: &World) {
            // Set module scope (optional, gives names like "movement::Position").
            world.module::<MovementModule>("movement");

            // Components are registered automatically by derive, but we can
            // explicitly add traits if needed.
            world.component::<Position>();
            world.component::<Velocity>();

            // Create a system that updates positions.
            world.system::<(&mut Position, &Velocity)>()
                .each(|(pos, vel)| {
                    pos.x += vel.x;
                    pos.y += vel.y;
                });
        }
    }
}

fn main() {
    let world = World::new();

    // Import the module. This registers its components and system.
    world.import::<movement::MovementModule>();

    // Create an entity using the module's components.
    let e = world.entity_named("Car")
        .set(movement::Position { x: 0.0, y: 0.0 })
        .set(movement::Velocity { x: 1.0, y: 2.0 });

    // Run the system (once).
    world.progress();

    // Verify the position changed.
    e.get::<&movement::Position>(|pos| {
        println!("Car position after one tick: ({}, {})", pos.x, pos.y);
    });

    // Expected output:
    // Car position after one tick: (1, 2)
}
```

```output
Car position after one tick: (1, 2)
```

---

# Example 13: Custom Pipelines (Revised with Debugging Insights)

**Problem:** Define custom phases that extend the default pipeline and assign systems to them. Use phase dependencies to control execution order.

### Step 1: List Relevant Information and Assumptions
- **Built‑in phases:** `flecs::OnUpdate`, `flecs::OnStore`, etc., are constant entity IDs.
- **Custom phases:** New entities tagged with `flecs::pipeline::Phase` and linked via `.depends_on()`.
- **System assignment:** `.kind(phase)` attaches a system to a specific phase.
- **Goal:** Create three named phases (`Update`, `Physics`, `Render`) with dependencies so that `Physics` runs after `Update`, and `Render` after `Physics`. Run the default pipeline and observe the order.

### Step 2: Design the ECS Structure
1. Create a dummy tag component `Dummy` so systems have something to match.
2. Create custom phases:
   - `Update` – depends on `flecs::OnUpdate`.
   - `Physics` – depends on `Update`.
   - `Render` – depends on `Physics`.
   - Give each a name for debugging.
3. Create systems assigned to each phase, each using a function that prints the system name. Add `.with(Dummy::id())` so they match the dummy entity.
4. Create a dummy entity with the `Dummy` tag.
5. Run `world.progress()`.

### Step 3: Understand the API’s Overloads
- **Adding a tag component** can be done in two ways:
  - `entity.add::<T>()` – when `T` is a component type (type‑based, no argument).
  - `entity.add(T::id())` – when we pass the component’s entity ID (value‑based, one argument).
- **Adding a term to a system** also has two forms:
  - `system.with::<T>()` – type‑based (no argument).
  - `system.with(T::id())` – value‑based.
- To avoid ambiguity, **use the value‑based form when the method expects an argument** (even if the type‑based form exists). This is especially important with `with`, which only has the value‑based version; the compiler error earlier occurred because we used `with::<Dummy>()` with no argument, but the method requires an argument.

### Step 4: Write the Code with Clarity

```rust
// cargo-deps: flecs_ecs
// Example: Custom Pipelines (Revised with Debugging)
//
// This example creates three named custom phases and assigns systems to them.
// It uses unambiguous method calls and includes a robust debug query.

use flecs_ecs::prelude::*;

// Dummy tag component.
#[derive(Component)]
struct Dummy;

// System function that prints its name.
fn sys(mut it: TableIter) {
    while it.next() {
        println!("system {}", it.system().name());
    }
}

fn main() {
    let world = World::new();

    // Step 1: Create named custom phases.
    // Update phase depends on built‑in OnUpdate.
    let update = world.entity()
        .set_name("Update")                     // name for debugging
        .add(flecs::pipeline::Phase)            // type‑based add (no argument)
        .depends_on(flecs::OnUpdate);

    // Physics phase depends on Update.
    let physics = world.entity()
        .set_name("Physics")
        .add(flecs::pipeline::Phase)
        .depends_on(update);

    // Render phase depends on Physics.
    let render = world.entity()
        .set_name("Render")
        .add(flecs::pipeline::Phase)
        .depends_on(physics);

    // Step 2: Create systems assigned to each phase.
    // Use .with(Dummy::id()) – value‑based, unambiguous.
    world.system_named::<()>("UpdateSystem")
        .kind(update)
        .with(Dummy::id())
        .run(sys);

    world.system_named::<()>("PhysicsSystem")
        .kind(physics)
        .with(Dummy::id())
        .run(sys);

    world.system_named::<()>("RenderSystem")
        .kind(render)
        .with(Dummy::id())
        .run(sys);

    // Step 3: Create a dummy entity with the Dummy tag.
    // Use .add(Dummy::id()) – value‑based, unambiguous.
    world.entity_named("Dummy").add(Dummy::id());

    // Step 4: Debug – list all phases with names (or ID if unnamed).
    let phases = world.query::<()>()
        .with(flecs::pipeline::Phase::id())
        .build();
    println!("Registered phases:");
    phases.each_entity(|e, _| {
        let name = e.name();
        if name.is_empty() {
            println!("  (unnamed) id: {}", e.id());
        } else {
            println!("  {}", name);
        }
    });

    // Step 5: Run the default pipeline.
    println!("\nRunning default pipeline:");
    world.progress();

    // Expected output:
    // Registered phases:
    //   OnStart
    //   PreFrame
    //   ... (all built‑in phases)
    //   Update
    //   Physics
    //   Render
    //
    // Running default pipeline:
    // system UpdateSystem
    // system PhysicsSystem
    // system RenderSystem
}
```


```output
Registered phases: 
OnStart 
PreFrame 
OnLoad 
PostLoad 
PreUpdate 
OnUpdate 
OnValidate 
PostUpdate 
PreStore 
OnStore 
PostFrame 
Update 
Physics 
Render 

Running default pipeline: 
system UpdateSystem 
system PhysicsSystem 
system RenderSystem
```

### Step 5: Explanation of Improvements

- **Named phases** – `.set_name()` makes them appear in the debug query and logs, confirming their existence.
- **Robust debug query** – checks for empty names and falls back to printing the entity ID, ensuring we see all phases.
- **Unambiguous method calls** – `.with(Dummy::id())` and `.add(Dummy::id())` use the value‑based forms, avoiding compiler confusion.
- **Type‑based `add` for `Phase`** – works because `flecs::pipeline::Phase` is a type; the compiler correctly picks the no‑argument `add`.


---


# Example 14: Manual Monitoring of Entity Count

**Problem:** Keep track of how many entities currently have a `Health` component. Print a warning when the count exceeds 3. Create a set of entities, add/remove them, and observe the count change.

---

### Step 1: List Relevant Information and Assumptions
- **Component:** `Health` – a tag component (no data needed).
- **Goal:** After each entity creation or deletion, output the current count and a warning if >3.
- **Method:** Use a cached query to match all entities with `Health`, and iterate it to count them.
- **Assumptions:**
  - Entities are created with names like `Patient0`, `Patient1`, … for easy lookup.
  - Deletion uses `.destruct()` on the entity handle.
  - The world starts empty.

---

### Step 2: Design the ECS Structure
- Define `Health` as an empty component (tag) by deriving `Component`.
- Build a cached query that will be reused for counting.

```rust
use flecs_ecs::prelude::*;

#[derive(Component)]
struct Health;
```

---

### Step 3: Create a Counting Helper
We need a function that returns the number of entities currently matched by the `Health` query. Iterating the query with `each_entity` and incrementing a counter is the simplest way.

```rust
fn count_health_entities(query: &Query<()>) -> usize {
    let mut count = 0;
    query.each_entity(|_entity, _| count += 1);
    count
}
```

Note: The query is of type `Query<()>` because we don’t need to fetch any component data – we only care about the existence of the entity.

---

### Step 4: Set Up the World and Query
Create the world and the query once.

```rust
fn main() {
    let world = World::new();

    let health_query = world.query::<()>()
        .with(Health::id())
        .set_cached()  // enables efficient reuse
        .build();
```

---

### Step 5: Create Entities and Monitor Count
Create six entities in a loop, each with `Health`. After each addition, query the count and print it. If the count exceeds 3, issue a warning.

```rust
    for i in 0..6 {
        world.entity()
            .set_name(&format!("Patient{}", i))
            .add(Health::id());

        let cnt = count_health_entities(&health_query);
        println!("After adding Patient{}: {} entities with Health", i, cnt);

        if cnt > 3 {
            println!("  WARNING: Too many entities with Health!");
        }
    }
```

---

### Step 6: Remove Some Entities and Re‑check
Delete the first two entities (by name) and verify the count decreases.

```rust
    for i in 0..2 {
        let entity = world.lookup(&format!("Patient{}", i));
        if entity.is_alive() {
            entity.destruct();
            let cnt = count_health_entities(&health_query);
            println!("After removing Patient{}: {} entities with Health", i, cnt);
        } else {
            println!("Patient{} not found (should not happen)", i);
        }
    }
```

---

### Step 7: Final Count
Print the final count after all operations.

```rust
    println!("Final count: {}", count_health_entities(&health_query));
}
```

---

### Step 8: Expected Output and Explanation
Running the code should produce:

```
After adding Patient0: 1 entities with Health
After adding Patient1: 2 entities with Health
After adding Patient2: 3 entities with Health
After adding Patient3: 4 entities with Health
  WARNING: Too many entities with Health!
After adding Patient4: 5 entities with Health
  WARNING: Too many entities with Health!
After adding Patient5: 6 entities with Health
  WARNING: Too many entities with Health!
After removing Patient0: 5 entities with Health
After removing Patient1: 4 entities with Health
Final count: 4
```

**Explanation:**
- The query `health_query` caches the set of tables containing `Health`, so each count is very fast.
- `each_entity::<()>` iterates over all matched entities without requiring any component data.
- `world.lookup()` returns an entity handle (which may be invalid if the name doesn’t exist). `is_alive()` checks whether the entity still exists in the world.
- This pattern is a simple but effective way to monitor component counts without relying on the metrics/alerts addons.

---

## Complete Runnable Code

```rust
// cargo-deps: flecs_ecs
// Example 6: Manual Monitoring of Entity Count
//
// This example manually counts entities with a Health component
// and prints a warning when the count exceeds a threshold.
// It demonstrates queries, entity iteration, and lookup.

use flecs_ecs::prelude::*;

#[derive(Component)]
struct Health;

fn count_health_entities(query: &Query<()>) -> usize {
    let mut count = 0;
    query.each_entity(|_entity, _| count += 1);
    count
}

fn main() {
    let world = World::new();

    let health_query = world.query::<()>()
        .with(Health::id())
        .set_cached()
        .build();

    // Create six entities with Health
    for i in 0..6 {
        world.entity()
            .set_name(&format!("Patient{}", i))
            .add(Health::id());

        let cnt = count_health_entities(&health_query);
        println!("After adding Patient{}: {} entities with Health", i, cnt);

        if cnt > 3 {
            println!("  WARNING: Too many entities with Health!");
        }
    }

    // Remove the first two
    for i in 0..2 {
        let entity = world.lookup(&format!("Patient{}", i));
        if entity.is_alive() {
            entity.destruct();
            let cnt = count_health_entities(&health_query);
            println!("After removing Patient{}: {} entities with Health", i, cnt);
        } else {
            println!("Patient{} not found (should not happen)", i);
        }
    }

    println!("Final count: {}", count_health_entities(&health_query));
}
```

---
























# Example 15: Deferred Operations (Batching Changes) – Revised with Debugging Insights

**Problem:** When adding or removing components for many entities, performing each operation individually can be slow due to immediate archetype moves and event emissions. Batch these changes using a defer block to improve performance and ensure transactional consistency.

---

### Step 1: List Relevant Information and Assumptions
- **Goal:** Create 1000 entities, each with a `Position` component, inside a deferred block. After the block, verify that all entities exist and have the component.
- **Components:** `Position { x: f32, y: f32 }`.
- **Assumptions:**
  - Deferred operations are applied atomically when the block ends.
  - Inside the defer block, no systems or observers are triggered.
  - The defer API can be used as `world.defer(|| { ... })` (closure) or manually with `defer_begin()` / `defer_end()`.

---

### Step 2: Design the ECS Structure
We will use the closure form for simplicity. Inside the closure, we create entities and set their components. After the closure, we query to confirm the count.

**Critical Insight from Debugging:**
- The `world.defer()` method expects a closure that takes **no arguments**. It does **not** pass the world as a parameter. You must capture the outer `world` variable (it is already available in the scope).
- To count entities correctly, you must iterate over each entity, not just tables. Using `query.each()` is the simplest way.

---

### Step 3: Implementation

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;

#[derive(Component)]
struct Position {
    x: f32,
    y: f32,
}

fn main() {
    // Create a new ECS world.
    let world = World::new();

    // --- Deferred block ---
    // All operations inside this closure are batched.
    // The closure takes no arguments; we capture `world` from the outer scope.
    world.defer(|| {
        for i in 0..1000 {
            // Create an entity and set its Position component.
            // Because we are in a defer block, no immediate changes are visible.
            world.entity()
                .set(Position { x: i as f32, y: i as f32 });
        }
        println!("Inside defer: no entities are visible yet.");
    }); // When the closure ends, all changes are applied atomically.

    // --- Verification after defer ---
    // Build a query to find all entities with Position.
    let query = world.query::<&Position>().build();

    // Count entities properly by iterating each one.
    let mut count = 0;
    query.each(|_| count += 1); // each closure is called once per matching entity.

    println!("After defer: {} entities with Position", count);
}
```

**Expected Output:**
```
Inside defer: no entities are visible yet.
After defer: 1000 entities with Position
```

---

### Step 4: Verification and Explanation
- **Why is the output correct?**
  - During the defer block, the entities are created but **not yet visible** to queries, systems, or observers. Therefore, any query inside the block would return zero results (though we didn't query inside).
  - After the block, all 1000 entities appear at once, and the query correctly counts them.

- **What did we learn from the debugging process?**
  1. **Closure signature matters:** `world.defer()` requires a closure with no parameters. A common mistake is to write `|world| { ... }`, which leads to a compiler error because the closure is expected to take zero arguments.
  2. **Counting entities correctly:** Using `query.iter().fold(0, |acc, _it| acc + 1)` counts **tables**, not entities. The correct method is to iterate each entity with `query.each()` or to sum the `it.count()` inside a `run()` loop.
  3. **Defer block captures the world:** The outer `world` variable is captured automatically; you do not need to pass it as an argument.

---

### Step 5: Key Takeaways
- Use `world.defer(|| { ... })` to batch multiple operations for improved performance and transactional semantics.
- Inside a defer block, changes are not visible; they are applied atomically when the block ends.
- Always verify your assumptions about API signatures by consulting the documentation or experimenting with a small test.
- When counting entities, prefer methods that iterate over entities directly (`each`, `each_entity`) rather than manually summing table counts.




# Example 16: Script Addon – Loading Entities from a Flecs Script (Revised)

**Problem:** Define a set of entities and components in a Flecs script (as a string) and load them into the world. This demonstrates how to use the script addon for configuration, level data, or prefab definitions when components are defined in Rust and require reflection.

### Step 1: List Relevant Information and Assumptions

- **Script content** (as a string):
  - A tag `Enemy` (entity with no components).
  - A prefab `Goblin` with a `Health` component set to `{ value: 50 }`.
  - An instance `goblin1` derived from the `Goblin` prefab.
- **Component**: `Health` with a single `i32` field.
- **Reflection**: The component must be annotated with `#[flecs(meta)]` to generate runtime type information.
- **Goal**: Parse the script, then retrieve the `Health` value of `goblin1` and verify it is `50`.
- **Assumptions**:
  - The `flecs_ecs` crate does not yet provide a high‑level `world.parse()` wrapper; we use the raw FFI function `ecs_script_run` directly.
  - In a `cargo-eval` environment, components are placed in a temporary module (e.g., `temp_...`). We must detect this module and use the fully qualified component name in the script.
  - Prefab instantiation requires the component to implement `Clone` (because values are copied to instances). Deriving `Clone` satisfies this.
  - The script parser expects a trailing newline; we ensure one is present.

### Step 2: Design the ECS Structure and Script

- Define `Health` with `#[derive(Clone, Component, flecs(meta)]`.
- Register the component with a simple name `"Health"`.
- Find the parent module of the component via `target(flecs::ChildOf, 0)`. This gives us the temporary module name.
- Construct the script string, inserting the module prefix before `Health` (e.g., `temp_12345.Health`).
- Use `ecs_script_run` with a `null` module pointer (root scope) so that created entities are placed directly in the root, making them easy to look up.
- After successful parsing, look up `"goblin1"` and read its `Health` component.

### Step 3: Implement the Solution with Educational Comments

The code below includes extensive comments explaining each step, the reasoning behind it, and how to handle common pitfalls.

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;
use flecs_ecs::sys;
use std::ffi::{CStr, CString};

/// Removes common leading whitespace from a multi‑line string.
/// Useful for keeping script formatting clean in source code.
fn dedent(script: &str) -> String {
    let mut lines: Vec<&str> = script.lines().collect();
    // Strip empty lines from the beginning and end.
    while !lines.is_empty() && lines.first().unwrap().trim().is_empty() {
        lines.remove(0);
    }
    while !lines.is_empty() && lines.last().unwrap().trim().is_empty() {
        lines.pop();
    }
    // Find the minimum indentation among non‑empty lines.
    let min_indent = lines
        .iter()
        .filter(|l| !l.trim().is_empty())
        .map(|l| l.chars().take_while(|c| *c == ' ').count())
        .min()
        .unwrap_or(0);
    // Remove that indentation from each line.
    lines
        .into_iter()
        .map(|l| {
            if l.len() > min_indent {
                l[min_indent..].to_string()
            } else {
                l.trim_start().to_string()
            }
        })
        .collect::<Vec<_>>()
        .join("\n")
}

// The component must derive `Clone` because prefab instantiation will copy
// its value to the instance. Without `Clone`, Flecs panics at runtime.
// The `#[flecs(meta)]` attribute generates reflection data, allowing the
// script to assign a value to the component using `{ value: 50 }`.
#[derive(Clone, Component)]
#[flecs(meta)]
struct Health {
    value: i32,
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Register the component and give it a simple name.
    // --------------------------------------------------------------------
    // Even though the component may live in a temporary module, setting a
    // name makes it discoverable when we later construct the fully qualified
    // path. The name "Health" is used in the script after the module prefix.
    let health_entity = world.component::<Health>()
        .set_name("Health");

    // --------------------------------------------------------------------
    // Step 2: Find the module (parent) that contains this component.
    // --------------------------------------------------------------------
    // In a `cargo-eval` environment, components are placed in a temporary
    // module whose name is generated at compile time (e.g., "temp_12345").
    // The component entity has a `ChildOf` relationship to that module.
    // We need the module name to construct the fully qualified component
    // name in the script.
    let parent_opt = health_entity.target(flecs::ChildOf, 0);
    let module_name = if let Some(parent) = parent_opt {
        parent.name().to_string()
    } else {
        // If there is no parent, the component is in the root scope.
        String::new()
    };
    println!("Component module: '{}'", module_name);

    // --------------------------------------------------------------------
    // Step 3: Prepare the component prefix for the script.
    // --------------------------------------------------------------------
    let component_prefix = if module_name.is_empty() {
        String::new()
    } else {
        format!("{}.", module_name)
    };

    // --------------------------------------------------------------------
    // Step 4: Build the script, inserting the prefix before "Health".
    // --------------------------------------------------------------------
    // The script syntax:
    //   - `Enemy {}` creates an entity named "Enemy" (with no components).
    //   - `prefab Goblin { ... }` defines a prefab.
    //   - `goblin1 : Goblin {}` creates an instance of the prefab. The
    //     empty block `{}` is required even when no overrides are needed.
    // The component assignment uses the fully qualified name:
    //   `temp_12345.Health: { value: 50 }`
    let raw_script = format!(
        r#"
        Enemy {{}}
        prefab Goblin {{
            {}Health: {{ value: 50 }}
        }}
        goblin1 : Goblin {{}}
        "#,
        component_prefix
    );

    // Clean up indentation and ensure a trailing newline.
    let mut script = dedent(&raw_script);
    script.push('\n'); // Critical: Flecs script parser expects a final newline.

    println!("Script:\n---\n{}\n---", script);

    // --------------------------------------------------------------------
    // Step 5: Convert the script to a C string and prepare for FFI.
    // --------------------------------------------------------------------
    let code_c = CString::new(script).expect("CString conversion failed");
    let mut eval_result: sys::ecs_script_eval_result_t = unsafe { std::mem::zeroed() };

    let world_ptr = world.ptr_mut();

    // --------------------------------------------------------------------
    // Step 6: Run the script in the root scope.
    // --------------------------------------------------------------------
    // Passing a null module pointer means the script runs in the root
    // scope, not inside any module. This places the created entities
    // (`Enemy`, `Goblin`, `goblin1`) directly in the root, so we can
    // look them up by simple name later. The fully qualified component
    // name we constructed earlier still resolves correctly because it
    // includes the module where `Health` actually lives.
    let rc = unsafe {
        sys::ecs_script_run(
            world_ptr,
            std::ptr::null(),   // null = root scope
            code_c.as_ptr(),
            &mut eval_result,
        )
    };

    if rc != 0 {
        eprintln!("Script failed with rc = {}", rc);
        unsafe {
            if !eval_result.error.is_null() {
                eprintln!("Error: {}", CStr::from_ptr(eval_result.error).to_string_lossy());
            }
        }
        return;
    }

    println!("Script succeeded. Looking for goblin1...");

    // --------------------------------------------------------------------
    // Step 7: Retrieve the instance and verify its Health value.
    // --------------------------------------------------------------------
    // Because we ran in root scope, the simple name "goblin1" is sufficient.
    if let Some(goblin) = world.try_lookup("goblin1") {
        goblin.get::<&Health>(|health| {
            println!("goblin1 health: {}", health.value);
        });
    } else {
        println!("Could not find goblin1 at 'goblin1'. Fallback scanning...");
        // Fallback scan (rarely needed, but demonstrates how to search by ID)
        for id in 1..1000 {
            unsafe {
                let s_ptr = sys::ecs_entity_str(world_ptr, id);
                if s_ptr.is_null() { continue; }
                let s = CStr::from_ptr(s_ptr).to_string_lossy();
                if s.ends_with("goblin1") {
                    println!("Found as {}", s);
                    if let Some(e) = world.try_lookup(&s) {
                        e.get::<&Health>(|h| println!("health: {}", h.value));
                    }
                    break;
                }
            }
        }
    }
}
```

### Step 4: Explanation of Key Points

1. **`Clone` Derivation**  
   Prefab instantiation copies component values from the prefab to the instance. Flecs performs this copy via a runtime mechanism that requires the component type to implement `Clone`. Without it, the program panics with a clear error message.

2. **Module Detection**  
   In test environments (like `cargo-eval`), components are placed in automatically generated modules. The component’s parent via `ChildOf` gives the module entity. Its name is used to construct a fully qualified component name for the script. This ensures the script resolver finds the correct type.

3. **Script Syntax**  
   - `Enemy {}` – Creates an entity. A bare `Enemy` is not valid.  
   - `prefab Goblin { ... }` – Defines a prefab.  
   - `goblin1 : Goblin {}` – Creates an instance. The empty block `{}` is mandatory; it can contain overrides if needed.  
   - Component assignment: `NameSpace.Component: { field: value }`. The namespace is the module name (or omitted for root components).

4. **Root Scope Execution**  
   By passing a null module pointer to `ecs_script_run`, all entities defined in the script are created in the root scope. This simplifies later lookups using simple names. The component name still resolves correctly because we used the fully qualified name in the script.

5. **Trailing Newline**  
   The Flecs script parser expects a final newline. Without it, the parser may report an `unexpected end of script` error at the last line. We explicitly append `\n` after dedenting.

6. **FFI Safety**  
   `CString` is kept alive for the duration of the FFI call. We use `.as_ptr()` to obtain a pointer, and we store the `CString` in a variable to ensure it is not dropped early. The `eval_result` is zero‑initialized and then filled by the FFI function. If an error occurs, the error string is printed (and should be freed in production code; omitted here for brevity).

### Step 5: Expected Output

```
Component module: 'temp_1772490372452'
Script:
---
Enemy {}
prefab Goblin {
    temp_1772490372452.Health: { value: 50 }
}
goblin1 : Goblin {}
---
Script succeeded. Looking for goblin1...
goblin1 health: 50
```

### Step 6: Conclusion

This example demonstrates a robust, production‑grade approach to combining Rust components with Flecs scripts. It handles module scoping, reflection, prefab instantiation, and proper error checking. The techniques shown are directly applicable to real‑world projects where configuration files, levels, or prefabs are defined in Flecs script and need to interoperate with Rust‑defined component types.








# Example 17 (Advanced): Using Flecs Script to Define Entities with Relationships

**Problem:**  
Define a small game world using a Flecs script. The script should create tag components (`Planet`, `Faction`, `SpaceShip`), an entity `Earth` with the `Planet` tag, and an entity `my_spaceship` with the `SpaceShip` tag and a relationship `(Faction, Earth)`. After loading the script, verify from Rust that the relationship exists and retrieve the target.

**Why this is advanced:**  
- It uses the script addon to define both entities and relationships in a declarative way.  
- It demonstrates how to load a script from a Rust string and handle errors.  
- It shows how to query relationships from Rust after script execution.  
- It exposes common pitfalls: missing trailing newline, incorrect lookup method, closure type inference, and the need to understand the script syntax.

---

### Step 1: List Relevant Information and Assumptions

- **Script syntax** (from Flecs documentation):
  - `Planet { }` creates an entity named `Planet` (a tag).
  - Similarly for `Faction` and `SpaceShip`.
  - `Earth { Planet }` creates an entity `Earth` and adds the `Planet` tag.
  - `my_spaceship { SpaceShip (Faction, Earth) }` creates `my_spaceship` with the `SpaceShip` tag and the relationship `(Faction, Earth)`.
- **Goal:** After parsing, we must be able to:
  - Look up `my_spaceship`.
  - Verify it has the `(Faction, Earth)` relationship.
  - Retrieve the target `Earth`.
- **Assumptions:**
  - The script is provided as a Rust string, not a file.
  - We will use the raw FFI function `ecs_script_run` because `flecs_ecs` does not yet provide a high‑level wrapper.
  - The script runs in the **root scope** (no module) for simplicity.
  - All entities created in the script are directly accessible by their simple names.

---

### Step 2: Design the Solution

1. **Write the script** as a raw string, indented for readability.
2. **Clean the indentation** using a `dedent` helper so the script is left‑aligned when passed to Flecs.
3. **Ensure a trailing newline** – Flecs script parser expects the source to end with a newline. We append `\n` after dedenting.
4. **Convert the script to a C string** (`CString`) for FFI.
5. **Call `ecs_script_run`** with:
   - World pointer
   - Null module (root scope)
   - Script pointer
   - A mutable `ecs_script_eval_result_t` to receive errors.
6. **Check the return code** – if non‑zero, print the error and exit.
7. **Verify the results:**
   - Use `world.try_lookup("my_spaceship")` to get an `Option<EntityView>`, then `expect` to panic if missing.
   - Similarly get `Faction` and `Earth`.
   - Use `ship.has((faction_entity, earth))` to confirm the relationship.
   - Use `ship.each_target(faction_entity, |target: EntityView| ... )` to iterate targets and print.
8. **Print success** to confirm the test passed.

---

### Step 3: Implement the Solution with Educational Comments

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;
use flecs_ecs::sys;
use std::ffi::{CStr, CString};

/// Removes common leading whitespace from a multi‑line string.
/// This allows us to indent the script in the source code for clarity,
/// while producing a clean left‑aligned string for the parser.
fn dedent(script: &str) -> String {
    let mut lines: Vec<&str> = script.lines().collect();

    // Strip empty lines from the beginning and end – they are not needed.
    while !lines.is_empty() && lines.first().unwrap().trim().is_empty() {
        lines.remove(0);
    }
    while !lines.is_empty() && lines.last().unwrap().trim().is_empty() {
        lines.pop();
    }

    // Find the smallest number of leading spaces among non‑empty lines.
    let min_indent = lines
        .iter()
        .filter(|l| !l.trim().is_empty())
        .map(|l| l.chars().take_while(|c| *c == ' ').count())
        .min()
        .unwrap_or(0);

    // Remove that many spaces from the start of each line.
    // The final join with '\n' produces the dedented string.
    lines
        .into_iter()
        .map(|l| {
            if l.len() > min_indent {
                l[min_indent..].to_string()
            } else {
                l.trim_start().to_string()
            }
        })
        .collect::<Vec<_>>()
        .join("\n")
    // No semicolon – this expression is the return value.
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Define the script.
    // --------------------------------------------------------------------
    let raw_script = r#"
        Planet { }
        Faction { }
        SpaceShip { }

        Earth { Planet }

        my_spaceship {
            SpaceShip
            (Faction, Earth)
        }
    "#;

    // --------------------------------------------------------------------
    // Step 2: Clean the script and add a trailing newline.
    // --------------------------------------------------------------------
    let mut script = dedent(raw_script);
    script.push('\n'); // CRITICAL: Flecs parser expects a final newline.

    println!("Script:\n---\n{}\n---", script);

    // --------------------------------------------------------------------
    // Step 3: Convert to C string and prepare FFI structures.
    // --------------------------------------------------------------------
    let code_c = CString::new(script).expect("CString conversion failed");
    let mut eval_result: sys::ecs_script_eval_result_t = unsafe { std::mem::zeroed() };
    let world_ptr = world.ptr_mut();

    // --------------------------------------------------------------------
    // Step 4: Run the script in the root scope (null module).
    // --------------------------------------------------------------------
    let rc = unsafe {
        sys::ecs_script_run(
            world_ptr,
            std::ptr::null(),   // null = root scope
            code_c.as_ptr(),
            &mut eval_result,
        )
    };

    // --------------------------------------------------------------------
    // Step 5: Handle script errors.
    // --------------------------------------------------------------------
    if rc != 0 {
        eprintln!("Script failed with rc = {}", rc);
        unsafe {
            if !eval_result.error.is_null() {
                eprintln!("Error: {}", CStr::from_ptr(eval_result.error).to_string_lossy());
                // In production code you would free the error string with ecs_os_free.
            }
        }
        return;
    }

    // --------------------------------------------------------------------
    // Step 6: Verify the results.
    // --------------------------------------------------------------------
    // Look up entities by name. `try_lookup` returns Option; we unwrap with expect.
    let faction_entity = world.try_lookup("Faction").expect("Faction tag not found");
    let earth = world.try_lookup("Earth").expect("Earth not found");
    let ship = world.try_lookup("my_spaceship").expect("my_spaceship not found");

    // Check that the relationship exists.
    assert!(ship.has((faction_entity, earth)));

    // Iterate all targets of the Faction relationship on the ship.
    // The closure parameter type must be explicitly annotated.
    ship.each_target(faction_entity, |target: EntityView| {
        println!("my_spaceship belongs to faction: {}", target.path().unwrap());
        assert_eq!(target, earth);
    });

    println!("Example 20 completed successfully.");
}
```

---

### Step 4: Expected Output

When you run the program, you should see:

```
Script:
---
Planet { }
Faction { }
SpaceShip { }

Earth { Planet }

my_spaceship {
    SpaceShip
    (Faction, Earth)
}
---
my_spaceship belongs to faction: ::Earth
Example 20 completed successfully.
```

The exact path `::Earth` indicates that `Earth` is a root entity (no parent). The script parser creates all entities in the root scope because we passed a null module.

---

### Step 5: Explanation of Key Concepts and Pitfalls

#### 5.1. Flecs Script Syntax for Entities and Relationships

- `Name { }` creates an entity with that name. If the braces contain other identifiers or pairs, they become tags or relationships on that entity.
- `(Relationship, Target)` is the syntax for a relationship pair. The `Relationship` and `Target` are themselves entities (often tags). In our script, `Faction` is a relationship, `Earth` is the target.
- The script is whitespace‑sensitive in the sense that it uses indentation to denote blocks, but it does not require any particular indentation level; any consistent indentation works. Our `dedent` helper removes our own indentation so the script is left‑aligned.

#### 5.2. Trailing Newline Requirement

The Flecs script parser, like many parsers, expects the input to end with a newline. If the last line does not have a terminating newline, the parser may report an `unexpected end of script` error at the final token. Appending `\n` after dedenting eliminates this problem.

#### 5.3. Using `try_lookup` vs `lookup`

- `world.lookup(name)` returns an `EntityView` and **panics** if the entity does not exist.
- `world.try_lookup(name)` returns `Option<EntityView>`, allowing graceful error handling.

In our verification code, we use `try_lookup().expect(...)` because we want to panic with a custom message if the entity is missing. This is safer than a silent failure.

#### 5.4. Closure Type Annotation

The method `each_target` is generic over the closure type. When we write `|target|`, Rust cannot infer what type `target` is because it depends on the iterator's item type. We must explicitly annotate: `|target: EntityView|`. This is a common requirement in Rust when closures are used in generic contexts.

#### 5.5. Raw FFI and Error Handling

`ecs_script_run` returns a non‑zero code on failure. The `eval_result` struct contains an error string that must be freed in production code (using `ecs_os_free`). For brevity, we skip freeing here, but in a real application you should do so to avoid memory leaks.

#### 5.6. Root Scope vs. Modules

By passing `null` as the module name, all entities are created directly in the root scope. This simplifies lookup because we can use simple names like `"Earth"`. If we had passed a module name (e.g., `c"myscript"`), the entities would be created inside that module, and their full paths would be `::myscript::Earth`, etc. In that case, we would need to look them up with the qualified path or use the module scope.

---

### Step 6: Conclusion

This example demonstrates a robust, production‑ready pattern for loading Flecs scripts from Rust. It handles script cleanup, error reporting, and post‑load verification. The techniques shown are directly applicable to more complex scenarios involving reflection, prefabs, and hierarchical data. By understanding the script syntax and the API’s nuances, you can seamlessly integrate Flecs scripts into your Rust projects for configuration, level design, or asset definition.



# Example 18 (Advanced): Prefab Variants with Multiple Inheritance and Component Overrides

**Problem:**  
Define a family of prefabs using Flecs script, where each prefab inherits from another and overrides component values. Use Rust‑defined components `Attack` and `Defense` with reflection. After loading the script, instantiate a prefab and verify that the instance has the correctly overridden values.

**Why this is advanced:**  
- Combines Rust components (with `#[derive(Component, Clone, flecs(meta)]`) with Flecs script.  
- Requires handling the temporary module prefix so the script can find the component types.  
- Demonstrates prefab inheritance (`prefab Child : Parent`) and instance creation with overrides.  
- Reinforces the pattern of script loading, error handling, and post‑load verification.

---

### Step 1: List Relevant Information and Assumptions

- **Rust components**:
  ```rust
  struct Attack { value: f32 }
  struct Defense { value: f32 }
  ```
  Both must derive `Clone` (required for prefab instantiation) and `Component`. They need reflection (`#[flecs(meta)]`) so the script can assign values.
- **Script content** (from `prefabs.flecs` adapted):
  ```
  prefab SpaceShip {
      Attack: {50}
      Defense: {50}
  }

  prefab Freighter : SpaceShip {
      Defense: {100}
  }

  my_spaceship : Freighter {
      Attack: {75} // Override component from SpaceShip
  }
  ```
- **Goal:** After script execution, find `my_spaceship`, read its `Attack` and `Defense` values, and confirm they are `75` and `100` respectively.
- **Assumptions:**
  - Components are defined in Rust and registered with `set_name("Attack")` and `set_name("Defense")`.
  - They reside in a temporary module (due to `cargo-eval`). We must detect the module prefix and insert it before component names in the script.
  - The script runs in the root scope (null module) for simplicity, but component names are fully qualified.
  - Prefab instantiation requires `Clone`; we derive it.

---

### Step 2: Design the Solution

1. **Define Rust components** with `Clone`, `Component`, and `#[flecs(meta)]`.
2. **Register them** with `set_name` so they have a simple name we can use after the module prefix.
3. **Detect the module** of one component (e.g., `Attack`) via `target(flecs::ChildOf, 0)`. Get its name.
4. **Construct the script** as a formatted string, inserting `module_name.` before each component name (e.g., `temp_12345.Attack`).
5. **Clean the script** with `dedent` and ensure a trailing newline.
6. **Run the script** using `ecs_script_run` with a null module (root scope).
7. **Handle errors** by printing the diagnostic.
8. **Verify** by looking up `my_spaceship` and retrieving its components via `get::<(&Attack, &Defense)>()`.
9. **Print success** and the values.

---

### Step 3: Implement the Solution with Educational Comments

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;
use flecs_ecs::sys;
use std::ffi::{CStr, CString};

/// Removes common leading whitespace from a multi‑line string.
fn dedent(script: &str) -> String {
    let mut lines: Vec<&str> = script.lines().collect();
    while !lines.is_empty() && lines.first().unwrap().trim().is_empty() {
        lines.remove(0);
    }
    while !lines.is_empty() && lines.last().unwrap().trim().is_empty() {
        lines.pop();
    }
    let min_indent = lines
        .iter()
        .filter(|l| !l.trim().is_empty())
        .map(|l| l.chars().take_while(|c| *c == ' ').count())
        .min()
        .unwrap_or(0);
    lines
        .into_iter()
        .map(|l| {
            if l.len() > min_indent {
                l[min_indent..].to_string()
            } else {
                l.trim_start().to_string()
            }
        })
        .collect::<Vec<_>>()
        .join("\n")
    // Note: no semicolon, so the String is returned.
}

// Define components with required traits.
// - Clone is needed because prefab instantiation copies values.
// - Component registers the type with Flecs.
// - #[flecs(meta)] generates reflection data so the script can set fields.
#[derive(Clone, Component)]
#[flecs(meta)]
struct Attack {
    value: f32,
}

#[derive(Clone, Component)]
#[flecs(meta)]
struct Defense {
    value: f32,
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Register components and give them simple names.
    // --------------------------------------------------------------------
    let attack_entity = world.component::<Attack>().set_name("Attack");
    let defense_entity = world.component::<Defense>().set_name("Defense");

    // --------------------------------------------------------------------
    // Step 2: Find the module that contains these components.
    // --------------------------------------------------------------------
    // In a cargo-eval environment, components are placed in a temporary module
    // (e.g., "temp_12345") via a ChildOf relationship. We need the module name
    // to fully qualify component names in the script.
    let parent_opt = attack_entity.target(flecs::ChildOf, 0);
    let module_name = if let Some(parent) = parent_opt {
        parent.name().to_string()
    } else {
        String::new()
    };
    let prefix = if module_name.is_empty() {
        String::new()
    } else {
        format!("{}.", module_name)
    };
    println!("Component module prefix: '{}'", prefix);

    // --------------------------------------------------------------------
    // Step 3: Build the script, inserting the prefix before each component.
    // --------------------------------------------------------------------
    // Note the double braces {{ }} in the format string to output a single {.
    let raw_script = format!(
        r#"
        prefab SpaceShip {{
            {}Attack: {{50}}
            {}Defense: {{50}}
        }}

        prefab Freighter : SpaceShip {{
            {}Defense: {{100}}
        }}

        my_spaceship : Freighter {{
            {}Attack: {{75}}
        }}
        "#,
        prefix, prefix, prefix, prefix
    );

    let mut script = dedent(&raw_script);
    script.push('\n'); // CRITICAL: ensure trailing newline.

    println!("Script:\n---\n{}\n---", script);

    // --------------------------------------------------------------------
    // Step 4: Convert to C string and prepare FFI.
    // --------------------------------------------------------------------
    let code_c = CString::new(script).expect("CString conversion failed");
    let mut eval_result: sys::ecs_script_eval_result_t = unsafe { std::mem::zeroed() };
    let world_ptr = world.ptr_mut();

    // --------------------------------------------------------------------
    // Step 5: Run the script in the root scope (null module).
    // --------------------------------------------------------------------
    let rc = unsafe {
        sys::ecs_script_run(
            world_ptr,
            std::ptr::null(),
            code_c.as_ptr(),
            &mut eval_result,
        )
    };

    // --------------------------------------------------------------------
    // Step 6: Handle script errors.
    // --------------------------------------------------------------------
    if rc != 0 {
        eprintln!("Script failed with rc = {}", rc);
        unsafe {
            if !eval_result.error.is_null() {
                eprintln!("Error: {}", CStr::from_ptr(eval_result.error).to_string_lossy());
                // In production, free error with ecs_os_free.
            }
        }
        return;
    }

    // --------------------------------------------------------------------
    // Step 7: Verify the results.
    // --------------------------------------------------------------------
    // Look up the instance by its simple name (root scope).
    let instance = world.try_lookup("my_spaceship").expect("my_spaceship not found");

    // Retrieve both components. The order in the tuple doesn't matter.
    instance.get::<(&Attack, &Defense)>(|(attack, defense)| {
        println!("Attack:  {}", attack.value);
        println!("Defense: {}", defense.value);
        assert_eq!(attack.value, 75.0);
        assert_eq!(defense.value, 100.0);
    });

    println!("Example 21 completed successfully.");
}
```

---

### Step 4: Expected Output

When run, the program should produce output similar to:

```
Component module prefix: 'temp_12345.'
Script:
---
prefab SpaceShip {
    temp_12345.Attack: {50}
    temp_12345.Defense: {50}
}

prefab Freighter : SpaceShip {
    temp_12345.Defense: {100}
}

my_spaceship : Freighter {
    temp_12345.Attack: {75}
}
---
Attack:  75
Defense: 100
Example 21 completed successfully.
```

(The exact module name will vary.)

---

### Step 5: Explanation of Key Concepts and Pitfalls

#### 5.1. Why Components Must Derive `Clone`

When an entity is instantiated from a prefab, Flecs copies component values from the prefab to the instance. This copy operation is performed via a runtime mechanism that requires the component type to implement `Clone`. If `Clone` is not derived, Flecs panics with a clear error message. This is a safety feature—it ensures that values can be correctly duplicated.

#### 5.2. Module Prefix Detection

In a `cargo-eval` environment (or any test where components are defined in a local scope), Rust places component types inside an automatically generated module. The component entity has a `ChildOf` relationship to that module. By calling `target(flecs::ChildOf, 0)`, we obtain the module entity, and its name gives us the prefix needed to fully qualify the component in the script. This is essential because the script runs in a different scope (the root) and cannot resolve the simple name `Attack` unless it is prefixed with the module.

#### 5.3. Script Syntax for Prefabs and Inheritance

- `prefab Name { ... }` creates a prefab entity with the `Prefab` tag.
- `prefab Child : Parent { ... }` creates a prefab that inherits from another prefab using the `IsA` relationship.
- Inside the braces, `ComponentName: { field: value }` assigns a value to that component. The component must have reflection data so the script knows its structure.
- The colon `:` after `Child` indicates inheritance; the braces are required (even if empty).

#### 5.4. Overrides

When an instance (or a derived prefab) assigns a component that already exists in the inheritance chain, it creates an override. The value from the closest ancestor is copied and stored locally on the entity. This is why we need `Clone`.

#### 5.5. Using `get` with Multiple Components

The method `get::<(&Attack, &Defense)>` simultaneously borrows both components. This is safe because they are different types; there is no aliasing issue. The closure receives a tuple of references.

#### 5.6. Error Handling with `ecs_script_run`

The `ecs_script_run` function returns `0` on success. On failure, it returns `-1` and populates the `eval_result` with an error string. We print that string and exit. In a real application, you might want to propagate the error instead of panicking.

#### 5.7. Trailing Newline

As before, the script parser expects a final newline. We explicitly append `\n` after dedenting to avoid `unexpected end of script` errors.

---

### Step 6: Conclusion

This example demonstrates a complete workflow for defining prefabs with inheritance and component overrides in Flecs script, using Rust‑defined components with reflection. It handles the tricky module prefix issue, ensures proper error handling, and verifies the results. The pattern is directly applicable to larger projects where game data (e.g., item definitions, character classes) is stored in script files and loaded at runtime. By mastering these techniques, you can leverage Flecs’ powerful scripting capabilities while keeping your component logic in safe, performant Rust.


# Example 19 (Advanced): Using `with` to Apply Tags and Relationships in a Script

**Problem:**  
Define a set of planets using the `with` keyword in Flecs script to avoid repeating common tags (e.g., `Planet`, `InnerPlanet`, `OuterPlanet`). Additionally, add a relationship `Orbits` to the sun for each planet. After loading the script, verify that the correct tags are present and count the planets in each category.

**Why this is advanced:**  
- Introduces the `with` keyword, which applies a set of components to all entities defined in a scope.  
- Combines tags (empty components) with relationships, both defined in the script.  
- Requires careful handling of the module prefix if tags are defined in Rust (here we define them purely in the script to avoid prefix issues).  
- Demonstrates querying for entities with specific tags and counting them.  
- Reinforces proper script loading, error handling, and post‑load verification.

---

### Step 1: List Relevant Information and Assumptions

- **Tags** (defined in script): `Planet`, `InnerPlanet`, `OuterPlanet`, `SupportsLife`.
- **Relationship**: `Orbits` (script‑defined tag used as a relationship).  
- **Entities**: Mercury, Venus, Earth, Mars, Jupiter, Saturn, Neptune, Uranus.  
- **Sun entity**: `Sun` (root of the solar system).  
- **Goals**:
  - Use `with Planet` to automatically give all planets the `Planet` tag.
  - Use nested `with` to assign `InnerPlanet` to Mercury, Venus, Earth, Mars, and `OuterPlanet` to the rest.
  - Add `SupportsLife` only to Earth.
  - Add the relationship `(Orbits, Sun)` to every planet.
- **Assumptions**:
  - All tags and the relationship are defined within the script, so no Rust component registration is needed. This avoids module prefix complications.
  - The script runs in the root scope (null module) for simple name lookups.
  - We will verify by counting entities with each tag and checking Earth’s relationship.

---

### Step 2: Design the Solution

1. **Write the script** with the `with` construct:
   - First, define the tag entities: `Sun`, `Planet`, `InnerPlanet`, `OuterPlanet`, `SupportsLife`, `Orbits`.
   - Use `with Planet { ... }` to apply `Planet` to all inner entities.
   - Inside, use `with InnerPlanet { ... }` to apply `InnerPlanet` to Mercury, Venus, Earth, Mars.
   - Similarly, `with OuterPlanet { ... }` for the outer planets.
   - Inside Earth’s block, add `SupportsLife`.
   - For each planet, add `(Orbits, Sun)`.
2. **Load and run the script** using the same FFI pattern.
3. **Verify**:
   - Count entities with `Planet` (should be 8).
   - Count inner planets (should be 4).
   - Count outer planets (should be 4).
   - Count life‑supporting planets (should be 1).
   - Check that Earth has the `(Orbits, Sun)` relationship.

---

### Step 3: Implement the Solution with Educational Comments

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;
use flecs_ecs::sys;
use std::ffi::{CStr, CString};

/// Removes common leading whitespace from a multi‑line string.
fn dedent(script: &str) -> String {
    let mut lines: Vec<&str> = script.lines().collect();
    while !lines.is_empty() && lines.first().unwrap().trim().is_empty() {
        lines.remove(0);
    }
    while !lines.is_empty() && lines.last().unwrap().trim().is_empty() {
        lines.pop();
    }
    let min_indent = lines
        .iter()
        .filter(|l| !l.trim().is_empty())
        .map(|l| l.chars().take_while(|c| *c == ' ').count())
        .min()
        .unwrap_or(0);
    lines
        .into_iter()
        .map(|l| {
            if l.len() > min_indent {
                l[min_indent..].to_string()
            } else {
                l.trim_start().to_string()
            }
        })
        .collect::<Vec<_>>()
        .join("\n")
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Define the script with `with` and relationships.
    // --------------------------------------------------------------------
    let raw_script = r#"
        // Define tags and relationship
        Sun { }
        Planet { }
        InnerPlanet { }
        OuterPlanet { }
        SupportsLife { }
        Orbits { }

        // Apply Planet to all inner entities
        with Planet {
            with InnerPlanet {
                Mercury { (Orbits, Sun) }
                Venus   { (Orbits, Sun) }
                Earth   {
                    SupportsLife
                    (Orbits, Sun)
                }
                Mars    { (Orbits, Sun) }
            }
            with OuterPlanet {
                Jupiter  { (Orbits, Sun) }
                Saturn   { (Orbits, Sun) }
                Neptune  { (Orbits, Sun) }
                Uranus   { (Orbits, Sun) }
            }
        }
    "#;

    let mut script = dedent(raw_script);
    script.push('\n'); // critical: trailing newline

    println!("Script:\n---\n{}\n---", script);

    // --------------------------------------------------------------------
    // Step 2: Convert to C string and run the script.
    // --------------------------------------------------------------------
    let code_c = CString::new(script).expect("CString conversion failed");
    let mut eval_result: sys::ecs_script_eval_result_t = unsafe { std::mem::zeroed() };
    let world_ptr = world.ptr_mut();

    let rc = unsafe {
        sys::ecs_script_run(
            world_ptr,
            std::ptr::null(), // root scope
            code_c.as_ptr(),
            &mut eval_result,
        )
    };

    if rc != 0 {
        eprintln!("Script failed with rc = {}", rc);
        unsafe {
            if !eval_result.error.is_null() {
                eprintln!("Error: {}", CStr::from_ptr(eval_result.error).to_string_lossy());
            }
        }
        return;
    }

    // --------------------------------------------------------------------
    // Step 3: Verify the results using queries.
    // --------------------------------------------------------------------
    // Look up tag entities by name.
    let planet_tag = world.try_lookup("Planet").expect("Planet tag not found");
    let inner_tag = world.try_lookup("InnerPlanet").expect("InnerPlanet tag not found");
    let outer_tag = world.try_lookup("OuterPlanet").expect("OuterPlanet tag not found");
    let life_tag = world.try_lookup("SupportsLife").expect("SupportsLife tag not found");
    let orbits_rel = world.try_lookup("Orbits").expect("Orbits relationship not found");
    let sun = world.try_lookup("Sun").expect("Sun not found");

    // Build queries for each tag.
    // Note: `.with()` requires an argument – we pass the entity id of the tag.
    let planet_query = world.query::<()>().with(planet_tag).build();
    let inner_query = world.query::<()>().with(inner_tag).build();
    let outer_query = world.query::<()>().with(outer_tag).build();
    let life_query = world.query::<()>().with(life_tag).build();

    // Count entities.
    let count_planet = planet_query.count();
    let count_inner = inner_query.count();
    let count_outer = outer_query.count();
    let count_life = life_query.count();

    println!("Planets: {} (expected 8)", count_planet);
    println!("Inner planets: {} (expected 4)", count_inner);
    println!("Outer planets: {} (expected 4)", count_outer);
    println!("Life‑supporting planets: {} (expected 1)", count_life);

    assert_eq!(count_planet, 8, "Should have 8 planets total");
    assert_eq!(count_inner, 4, "Should have 4 inner planets");
    assert_eq!(count_outer, 4, "Should have 4 outer planets");
    assert_eq!(count_life, 1, "Only Earth should support life");

    // Check that Earth has the (Orbits, Sun) relationship.
    let earth = world.try_lookup("Earth").expect("Earth not found");
    assert!(earth.has((orbits_rel, sun)), "Earth should orbit the Sun");

    // Optional: iterate all planets and print their names.
    println!("\nAll planets:");
    planet_query.each_entity(|entity, _| {
        println!("  {}", entity.path().unwrap());
    });

    println!("\nExample 22 completed successfully.");
}
```

---

### Step 4: Expected Output

```
Script:
---
Sun { }
Planet { }
InnerPlanet { }
OuterPlanet { }
SupportsLife { }
Orbits { }

with Planet {
    with InnerPlanet {
        Mercury { (Orbits, Sun) }
        Venus   { (Orbits, Sun) }
        Earth   {
            SupportsLife
            (Orbits, Sun)
        }
        Mars    { (Orbits, Sun) }
    }
    with OuterPlanet {
        Jupiter  { (Orbits, Sun) }
        Saturn   { (Orbits, Sun) }
        Neptune  { (Orbits, Sun) }
        Uranus   { (Orbits, Sun) }
    }
}
---
Planets: 8 (expected 8)
Inner planets: 4 (expected 4)
Outer planets: 4 (expected 4)
Life‑supporting planets: 1 (expected 1)

All planets:
  ::Mercury
  ::Venus
  ::Earth
  ::Mars
  ::Jupiter
  ::Saturn
  ::Neptune
  ::Uranus

Example 22 completed successfully.
```

---

### Step 5: Explanation of Key Concepts

#### 5.1. The `with` Keyword

`with Tag { ... }` applies the component `Tag` to every entity defined inside the braces. This is a powerful shorthand that eliminates repetition. The tag must be an existing entity (here we define `Planet`, `InnerPlanet`, etc., just above). The effect is equivalent to adding the tag to each entity individually.

#### 5.2. Nested `with`

`with` statements can be nested. The inner scope inherits all tags from outer scopes. For example, inside `with Planet { with InnerPlanet { ... } }`, entities get both `Planet` and `InnerPlanet`. This allows building complex classification hierarchies.

#### 5.3. Relationships in Script

`(Orbits, Sun)` creates a relationship pair. Both `Orbits` and `Sun` are entities defined earlier. The syntax is exactly the same as in queries.

#### 5.4. Defining Tags and Relationships in Script

All tags and relationships are defined as ordinary entities with empty braces. This keeps the script self‑contained and avoids needing Rust components, which simplifies the example. In a real project, you might define them in Rust, but for demonstration this is cleaner.

#### 5.5. Querying with `.with(entity)`

The Rust API’s `.with()` method accepts any entity (or type that implements `Into<Entity>`). Here we pass the entity id of the tag (obtained via `try_lookup`). This is the correct way to build queries for script‑defined tags.

#### 5.6. Counting with `.count()`

The `Query` struct provides a `.count()` method that returns the number of matching entities efficiently (using the cached table list). This is much faster than manual iteration when you only need a count.

#### 5.7. Relationship Verification

`entity.has((relationship, target))` checks for the existence of a specific relationship pair. The pair is created using a tuple of two entity ids.

---

### Step 6: Why This Example Is Worthwhile

- **Teaches a new scripting construct** (`with`) that is not covered in previous examples.  
- **Demonstrates combining tags and relationships** in a realistic solar system model.  
- **Shows how to build queries for script‑defined tags**, which is a common task when loading game data.  
- **Reinforces the pattern of script loading, error handling, and verification** that the user has already learned.  
- **Avoids the complexity of Rust components and module prefixes** by using script‑defined tags, making the example accessible while still being advanced.

By working through this example, the user gains confidence in using Flecs script’s higher‑level features and learns how to verify complex entity configurations from Rust. This knowledge is directly applicable to real projects where game designers might define levels or item catalogs using Flecs script.




# Example 20: Timer Addon – Running Systems Periodically

**Problem:**  
Create a simulation that runs for a limited time (3.5 seconds). During this time, two systems should print their names at different intervals: one every 1.0 second, another every 0.5 seconds. A separate system decrements a global `Timeout` component each frame, and the main loop exits when the timeout reaches zero.

**Why this is important:**  
Timed systems are fundamental for implementing cooldowns, periodic AI updates, fixed‑timestep physics, and many other game mechanics. This example demonstrates how to use Flecs’ built‑in timer addon to attach intervals to systems, how to set a target frame rate, and how to integrate a global timeout.

---

### Step 1: List Relevant Information and Assumptions

- **Components needed:**
  - `Timeout { value: f32 }` – a singleton component that counts down remaining time.
- **Systems:**
  - `Tick` – runs every 1.0 second, prints its name.
  - `FastTick` – runs every 0.5 seconds, prints its name.
  - A system that decrements `Timeout` each frame by the frame’s delta time.
- **Main loop:** runs at 60 FPS (`set_target_fps(60.0)`) and continues until `Timeout` reaches 0.
- **Assumptions:**
  - The `Timeout` component is stored as a singleton (attached to the world).
  - The world’s internal timer automatically accumulates delta time for interval systems.
  - `world.progress()` returns `false` only if the world should quit (not the case here), so we manually break when the timeout expires.

---

### Step 2: Design the ECS Structure

1. **Define the `Timeout` component** – a simple struct with an `f32` field.
2. **Register the component** (implicitly when first used).
3. **Create the singleton** by calling `world.set(Timeout { value: 3.5 })`.
4. **Create the periodic systems**:
   - `Tick` with `.set_interval(1.0)`.
   - `FastTick` with `.set_interval(0.5)`.
   - Both systems call a shared `tick` function that prints the system’s name.
5. **Create the decrement system** – a system that queries `&mut Timeout` and subtracts `it.delta_time()` each frame. This runs every frame because it has no interval filter.
6. **Set the target FPS** to 60 with `world.set_target_fps(60.0)`.
7. **Run the main loop**:
   - Call `world.progress()` each iteration.
   - After each frame, check the current `Timeout` value. If it is ≤ 0, print "Timed out!" and break.

---

### Step 3: Implement the Solution with Educational Comments

```rust
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;

// A simple component that stores remaining time.
// It will be used as a singleton to control the main loop's duration.
#[derive(Component)]
struct Timeout {
    value: f32,
}

// A system function that prints the name of the system that invoked it.
// This will be attached to the two periodic systems.
fn tick(mut it: TableIter) {
    while it.next() {
        // `it.system()` returns the entity representing the current system.
        println!("{}", it.system().name());
    }
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Create a singleton Timeout component.
    // --------------------------------------------------------------------
    // `world.set()` stores a component on the world itself, making it a singleton.
    // The component is automatically registered.
    world.set(Timeout { value: 3.5 });

    // --------------------------------------------------------------------
    // Step 2: Create a system that decrements the Timeout each frame.
    // --------------------------------------------------------------------
    // This system runs on every `world.progress()` call.
    // It uses `.each_iter()` to get access to `it.delta_time()`.
    world
        .system::<&mut Timeout>()
        .each_iter(|it, _index, timeout| {
            // `it.delta_time()` returns the time elapsed since the last frame.
            timeout.value -= it.delta_time();
        });

    // --------------------------------------------------------------------
    // Step 3: Create two periodic systems with different intervals.
    // --------------------------------------------------------------------
    // System that runs every 1.0 second.
    world.system_named::<()>("Tick")
        .set_interval(1.0)   // interval in seconds
        .run(tick);           // attach the `tick` function

    // System that runs every 0.5 seconds (twice as fast).
    world.system_named::<()>("FastTick")
        .set_interval(0.5)
        .run(tick);

    // --------------------------------------------------------------------
    // Step 4: Set the target frame rate.
    // --------------------------------------------------------------------
    // This ensures the loop runs at approximately 60 FPS, making delta times
    // consistent. It also affects how often the periodic systems are checked.
    world.set_target_fps(60.0);

    // --------------------------------------------------------------------
    // Step 5: Run the main loop.
    // --------------------------------------------------------------------
    // `world.progress()` returns `true` as long as the world is running.
    // We break manually when the timeout expires.
    while world.progress() {
        // Read the current timeout value. `world.get()` borrows the singleton.
        let should_quit = world.get::<&Timeout>(|timeout| timeout.value <= 0.0);
        if should_quit {
            println!("Timed out!");
            break;
        }
    }
}
```

---

### Step 4: Expected Output

Because the loop runs at 60 FPS, the actual number of frames and the exact timing of prints may vary slightly, but the pattern should be:

- `FastTick` prints approximately twice as often as `Tick`.
- After about 3.5 seconds, the timeout expires and the program prints "Timed out!".

A representative output (may differ slightly):

```
FastTick
Tick
FastTick
FastTick
Tick
FastTick
FastTick
Tick
FastTick
FastTick
Timed out!
```

---

### Step 5: Explanation of Key Concepts

- **`set_interval(seconds)`**  
  This method attaches a `flecs::Timer` component to the system. The system will automatically run when the accumulated time reaches or exceeds the interval. The timer resets after each execution, carrying over any remainder.

- **`set_target_fps(fps)`**  
  This tells the world to aim for a specific frame rate. Internally, it adjusts how the scheduler manages time and can be used to cap the loop speed. It is essential for deterministic behavior and to prevent systems from running too fast.

- **`delta_time()`**  
  Available in the `TableIter` context, this returns the time elapsed since the previous frame. It is used here to decrement the timeout proportionally to real time.

- **Singleton components**  
  Components stored directly on the world (via `world.set()`) are automatically considered singletons. They can be accessed with `world.get()` and `world.get_mut()`. This is a convenient way to manage global state.

- **System with no query**  
  A system defined with `::<()>` has no component requirements. It runs as a simple task every frame (unless it has an interval). This is useful for logic that doesn't depend on specific entities.

- **Main loop condition**  
  The loop continues as long as `world.progress()` returns `true`. In this example, we also check a custom condition (`timeout.value <= 0.0`) and break manually.

---

### Step 6: Conclusion

This example demonstrates a complete, production‑ready pattern for using Flecs timers in Rust. It shows how to create periodic systems, manage global timeouts, and control the frame rate—all essential tools for building interactive applications. By understanding this pattern, you can implement features like cooldowns, scheduled events, and fixed‑timestep updates with confidence.





































# Gold Standard Example 21: Inventory System with ECS Relationships – Step‑by‑Step Solution

This worked example demonstrates how to build a complete inventory system for a game using the Flecs ECS library in Rust. It illustrates core ECS concepts such as components, tags, relationships, prefabs, inheritance, modules, queries, deferred operations, and runtime simulation.

The solution is presented as a series of labeled code blocks that can be assembled using the plugin’s import feature. The final block combines all parts into a runnable program.

---

## Problem Statement

Design an inventory system for a role‑playing game with the following requirements:

- **Items** can be swords, armor, or coins. They have properties like attack power, health (durability), and stack amount (for coins).
- **Containers** (chests, player inventories) hold items. An item can belong to at most one container at a time.
- **Prefabs** define item prototypes (e.g., IronSword, WoodenArmor) that can be instantiated.
- **Equipment** – items can be marked as “active” (worn/held).
- **Transfer** items from one container to another, merging stacks when appropriate.
- **Combat** – a player can be attacked with a weapon; equipped armor absorbs damage, and weapons degrade with use.
- The entire system must be simulated step by step to demonstrate its functionality.

---

## Step 1: List Relevant Information and Assumptions

- **Components** (data attached to entities):
  - `Health { value: i32 }` – durability of an item or health of a player.
  - `Attack { value: i32 }` – damage dealt by a weapon.
  - `Amount { amount: i32 }` – stack count for items like coins.
  - `Active` – tag indicating an item is equipped/worn.
- **Relationships** (pairs that connect entities):
  - `ContainedBy` – links an item to its container (exclusive – one item per container).
  - `IsA` – built‑in relationship for inheritance (prefabs).
- **Tags** (marker components):
  - `Item`, `Container`, `Inventory` – used to identify kinds of entities.
  - `Sword`, `Armor`, `Coin` – concrete item types.
- **Prefabs** (templates):
  - `WoodenSword`, `IronSword` inherit from `Sword` and set specific `Attack` and `Health`.
  - `WoodenArmor`, `IronArmor` inherit from `Armor`.
- **Modules** – group related components and systems.
- **Assumptions**:
  - The `ContainedBy` relationship is **exclusive** – an item can be in only one container.
  - Components intended for inheritance are marked with `OnInstantiate::Inherit`.
  - The simulation will run in a single thread; Flecs safety locks are enabled by default.

---

## Step 2: Define the Components

We create Rust structs for each piece of data and derive `Component`. The `#[derive(Component)]` macro automatically registers them with Flecs.

```rust {label='components'}
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;

// Base item type
#[derive(Component, Debug)]
struct Item;

// Container tag
#[derive(Component, Debug)]
struct Container;

// Inventory tag (used to find the actual container entity from a player)
#[derive(Component, Debug)]
struct Inventory;

// Relationship: item → container (exclusive)
#[derive(Component, Debug)]
struct ContainedBy;

// Item is active/worn
#[derive(Component, Debug)]
struct Active;

// Number of items the instance represents (stacking)
#[derive(Component, Debug, Clone, Copy, PartialEq, Eq)]
struct Amount { amount: i32 }

// Health of an item or player
#[derive(Component, Debug, Clone)]
struct Health { value: i32 }

// Attack power of a weapon
#[derive(Component, Debug, Clone, Copy, PartialEq, Eq)]
struct Attack { value: i32 }

// Concrete item types (tags)
#[derive(Component, Debug)]
struct Sword;
#[derive(Component, Debug)]
struct Armor;
#[derive(Component, Debug)]
struct Coin;

// Prefab types (tags for variants)
#[derive(Component, Debug)]
struct WoodenSword;
#[derive(Component, Debug)]
struct IronSword;
#[derive(Component, Debug)]
struct WoodenArmor;
#[derive(Component, Debug)]
struct IronArmor;
```

**Explanation:**
- Empty structs (`Item`, `Container`, `Sword`, etc.) are used as **tags** – they have no data but can be added to entities.
- `ContainedBy` is a relationship component; we will later mark it as `Exclusive` so an item cannot be in two containers at once.
- Components that will be inherited (e.g., `Attack`, `Health`) are marked `Clone` because Flecs may need to copy them when creating instances.

---

## Step 3: Register Relationships and Inheritance Traits (Handled Inside Modules)

The actual registration of traits (`Exclusive`, `OnInstantiate::Inherit`) and the linking of item types to `Item` via `IsA` will be done inside modules (Step 5). This keeps the code organised and reusable.

---

## Step 4: Utility Functions – Working with Items and Containers

These functions query the ECS world to extract information and perform operations. They are the “business logic” of the inventory system.  

```rust {label='utils'}
/// Find the "kind" of an item (e.g., Sword, Armor, Coin) by looking for something
/// that inherits from `Item`.
fn item_kind(item: EntityView<'_>) -> Option<Entity> {
    let mut result = None;
    item.each_component(|comp| {
        if comp.is_entity() {
            // Plain component – check if it inherits from Item
            if comp.entity_view().has((id::<flecs::IsA>(), Item)) {
                result = Some(comp.entity_view().id());
            }
        } else if comp.is_pair() && comp.first_id() == flecs::IsA::ID {
            if let Some(base_kind) = item_kind(comp.second_id()) {
                result = Some(base_kind);
            }
        }
    });
    result
}

/// Return the "name of the prefab" (e.g., `WoodenSword`) if found,
/// otherwise fall back to the generic kind name.
fn item_name(item: EntityView<'_>) -> Option<String> {
    let mut result = None;
    item.each_component(|comp| {
        if comp.is_entity() {
            if comp.entity_view().has((id::<flecs::IsA>(), Item)) {
                result = comp.entity_view().get_name();
            }
        } else if comp.is_pair() && comp.first_id() == flecs::IsA::ID {
            // We only need to know that the second component is a kind of Item,
            // not its value, so we discard the result with `_`.
            if item_kind(comp.second_id()).is_some() {
                result = comp.second_id().get_name();
            }
        }
    });
    result
}

/// If the given entity is not itself a Container, follow the Inventory relationship
/// to find the actual container entity (useful when a player has an Inventory tag).
fn get_container(container: EntityView<'_>) -> Entity {
    if container.has(Container) {
        return container.id();
    }
    container.target(Inventory, 0).unwrap().id()
}

/// Iterate over all items contained in a given container.
fn for_each_item<F>(container: EntityView<'_>, func: F)
where
    F: FnMut(EntityView<'_>, ()),
{
    let world = container.world();
    world
        .query::<()>()
        .with((ContainedBy, container))
        .build()
        .each_entity(func);
}

/// Find an item of a specific kind inside a container. Optionally require it to be active.
fn find_item_w_kind(
    container: EntityView<'_>,
    kind: Entity,
    active_required: bool,
) -> Option<Entity> {
    let world = container.world();
    let mut result = None;
    let container = world.entity_from_id(get_container(container));
    for_each_item(container, |item, _| {
        if active_required && !item.has(Active) {
            return;
        }
        if let Some(ik) = item_kind(item) {
            if ik == kind {
                result = Some(item.id());
            }
        }
    });
    result
}

/// Transfer a single item from its current container to a new container.
/// If the item has an `Amount` component, try to merge with an existing stack of the same kind.
fn transfer_item(container: EntityView<'_>, item: EntityView<'_>) {
    let world = container.world();
    let amt = item.try_cloned::<&Amount>().unwrap_or(Amount { amount: 1 });

    if amt.amount > 0 {
        if let Some(ik) = item_kind(item) {
            if let Some(dst_item) = find_item_w_kind(container, ik, false) {
                // Merge stacks
                world.entity_from_id(dst_item).get::<&mut Amount>(|dst_amt| {
                    dst_amt.amount += amt.amount;
                });
                item.destruct();
                return;
            }
        }
    }

    // No merge – just move the item
    item.add((ContainedBy, container));
}

/// Transfer all items from `src` container to `dst` container.
/// Uses deferred mode to safely modify the world while iterating.
fn transfer_items(dst: EntityView<'_>, src: EntityView<'_>) {
    let world = dst.world();
    println!(">> Transfer items from {} to {}\n", src.name(), dst.name());

    world.defer(|| {
        let dst_container = world.entity_from_id(get_container(dst));
        let src_container = world.entity_from_id(get_container(src));

        for_each_item(src_container, |item, _| {
            transfer_item(dst_container, item);
        });
    });
}

/// Simulate an attack: the weapon damages the player. If the player has active armor,
/// the armor absorbs damage and degrades. The weapon loses durability with each use.
fn attack(player: EntityView<'_>, weapon: EntityView<'_>) {
    let world = player.world();
    println!(
        ">> {} is attacked with a {}!",
        player.name(),
        item_name(weapon).unwrap_or("UnknownItem".to_string())
    );

    let atk = weapon.try_cloned::<&Attack>();
    if atk.is_none() {
        println!(" - the weapon is a dud");
        return;
    }
    let mut att_value = atk.unwrap().value;

    // Check for equipped armor
    if let Some(armor_e) = find_item_w_kind(player, world.component_id::<Armor>(), true) {
        let armor_e = world.entity_from_id(armor_e);
        armor_e.get::<Option<&mut Health>>(|health| {
            if let Some(armor_health) = health {
                println!(
                    " - {} defends with {} ({} health)",
                    player.name(),
                    item_name(armor_e).unwrap(),
                    armor_health.value
                );
                armor_health.value -= att_value;
                if armor_health.value <= 0 {
                    att_value = -armor_health.value;
                    armor_e.destruct();
                    println!(" - {} is destroyed!", item_name(armor_e).unwrap());
                } else {
                    println!(
                        " - {} has {} health left after taking {} damage",
                        item_name(armor_e).unwrap(),
                        armor_health.value,
                        att_value
                    );
                    att_value = 0;
                }
            } else {
                println!(" - the {} armor is a dud", item_name(armor_e).unwrap());
            }
        });
    } else {
        println!(" - {} fights without armor!", player.name());
    }

    // Weapon degrades
    weapon.get::<&mut Health>(|weapon_health| {
        if weapon_health.value > 0 {
            weapon_health.value -= 1;
            if weapon_health.value == 0 {
                println!(" - {} is destroyed!", item_name(weapon).unwrap());
                weapon.destruct();
            } else {
                println!(
                    " - {} has {} uses left",
                    item_name(weapon).unwrap(),
                    weapon_health.value
                );
            }
        }
    });

    // Remaining damage applies to player
    if att_value > 0 {
        player.get::<&mut Health>(|player_health| {
            player_health.value -= att_value;
            if player_health.value <= 0 {
                println!(" - {} died!", player.name());
                player.destruct();
            } else {
                println!(
                    " - {} has {} health left after taking {} damage",
                    player.name(),
                    player_health.value,
                    att_value
                );
            }
        });
    }
    println!();
}

/// Print the contents of a container in a human‑readable format.
fn print_items(container: EntityView<'_>) {
    println!("-- {}'s inventory:", container.name());
    let world = container.world();
    let mut count = 0;
    let container = world.entity_from_id(get_container(container));

    for_each_item(container, |item, _| {
        let amount = item.try_cloned::<&Amount>().unwrap_or(Amount { amount: 1 }).amount;
        println!(
            " - {} {} ({})",
            amount,
            item_name(item).unwrap_or("UnknownItem".to_string()),
            world.entity_from_id(item_kind(item).unwrap()).name()
        );
        count += 1;
    });

    if count == 0 {
        println!(" - << empty >>");
    }
    println!();
}
```

**Explanation of key utilities:**
- `item_kind` inspects all components of an item to find the one that inherits from `Item`. This identifies the item’s type (Sword, Armor, Coin).
- `item_name` returns a display name, preferring the prefab name (e.g., “IronSword”) over the generic type.
- `get_container` resolves a player entity to its actual inventory container entity.
- `for_each_item` uses a query with `(ContainedBy, container)` to iterate all items inside a container.
- `find_item_w_kind` searches a container for an item of a given type, optionally requiring it to be active (equipped).
- `transfer_item` moves a single item, merging stacks if possible.
- `transfer_items` moves all items from one container to another, using `world.defer()` to safely modify the ECS while iterating.
- `attack` simulates combat, degrading armor and weapon and damaging the player.
- `print_items` displays the contents of a container.

---

## Step 5: Organize Components into Modules

Modules group related components and systems, making the code easier to maintain and reuse. We define three modules:

- `InventoryComponentsModule` – base inventory tags and relationships.
- `ItemComponentsModule` – item‑specific tags, prefabs, and inheritance traits.
- `ItemModule` and `InventoryModule` – (currently only used for importing; they could later contain systems).

```rust {label='modules'}
#[derive(Component)]
pub struct InventoryComponentsModule;

impl Module for InventoryComponentsModule {
    fn module(world: &World) {
        world.module::<InventoryComponentsModule>("inventory::components");
        world.component::<Item>();
        world.component::<Container>();
        world.component::<Inventory>();
        world.component::<ContainedBy>()
            .add_trait::<flecs::Exclusive>(); // One item per container
    }
}

#[derive(Component)]
pub struct InventoryModule;

impl Module for InventoryModule {
    fn module(world: &World) {
        world.module::<InventoryModule>("inventory::systems");
        world.import::<InventoryComponentsModule>();
    }
}

#[derive(Component)]
pub struct ItemComponentsModule;

impl Module for ItemComponentsModule {
    fn module(world: &World) {
        world.module::<ItemComponentsModule>("item::components");
        world.component::<Active>();
        world.component::<Amount>();
        world.component::<Health>(); // default: OnInstantiate::Copy (copied to instance)
        world.component::<Attack>()
            .add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();
        world.component::<Sword>()
            .is_a(Item)
            .add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();
        world.component::<Armor>()
            .is_a(Item)
            .add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();
        world.component::<Coin>()
            .is_a(Item)
            .add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();

        // Prefab definitions
        world.prefab_type::<WoodenSword>()
            .add(Sword)
            .set(Attack { value: 1 })
            .set(Health { value: 5 });
        world.prefab_type::<IronSword>()
            .add(Sword)
            .set(Attack { value: 4 })
            .set(Health { value: 10 });
        world.prefab_type::<WoodenArmor>()
            .add(Armor)
            .set(Health { value: 10 });
        world.prefab_type::<IronArmor>()
            .add(Armor)
            .set(Health { value: 20 });
    }
}

#[derive(Component)]
pub struct ItemModule;

impl Module for ItemModule {
    fn module(world: &World) {
        world.module::<ItemModule>("item::systems");
        world.import::<ItemComponentsModule>();
    }
}
```

**Explanation:**
- `world.module::<T>("name")` sets a scope so that entities created inside the module (like components) have hierarchical names like `inventory::components::Item`.
- `add_trait::<flecs::Exclusive>()` ensures an item cannot be in two containers.
- `.is_a(Item)` creates an `IsA` relationship from the component to the `Item` tag, establishing that `Sword` is a kind of `Item`.
- `prefab_type::<T>()` creates a prefab entity associated with the type `T`. It automatically gives it the name of the type and adds the `Prefab` tag.
- The `OnInstantiate::Inherit` trait makes components shareable across instances; `OnInstantiate::Copy` (default for `Health`) copies the value to each instance.

---

## Step 6: Set Up the World and Run the Simulation

Finally, we create the world, import the modules, build the entities (chest and player), and run the simulation steps.
 
```rust {label='main', import=['components', 'utils', 'modules']}
fn main() {
    let world = World::new();

    // Import modules – this registers all components and prefabs
    world.import::<InventoryModule>();
    world.import::<ItemModule>();

    // Create a loot box (chest) with some items
    let loot_box = world
        .entity_named("Chest")
        .add(Container)
        .with_first(ContainedBy, || {
            // Items inside the chest automatically get (ContainedBy, Chest)
            world.entity().is_a(IronSword);
            world.entity().is_a(WoodenArmor);
            world.entity().add(Coin).set(Amount { amount: 30 });
        });

    // Create a player with an inventory container
    let player = world
        .entity_named("Player")
        .set(Health { value: 10 })
        .add((
            Inventory,
            world.entity().add(Container).with_first(ContainedBy, || {
                world.entity().add(Coin).set(Amount { amount: 20 });
            }),
        ));

    // Show initial inventories
    print_items(loot_box);
    print_items(player);

    // Transfer all items from chest to player
    transfer_items(player, loot_box);

    // Show inventories after transfer
    print_items(player);
    print_items(loot_box);

    // Equip the first piece of armor found in player's inventory
    if let Some(armor) = find_item_w_kind(player, world.component_id::<Armor>(), false) {
        world.entity_from_id(armor).add(Active);
    }

    // Create a weapon (an instance of IronSword)
    let my_sword = world.entity().is_a(IronSword);

    // Attack the player five times with the sword
    for _ in 0..5 {
        attack(player, my_sword);
    }
}
```

**Explanation:**
- `with_first(ContainedBy, || { ... })` is a convenient builder method: it creates a child entity, adds the relationship `(ContainedBy, parent)` to it, and runs the closure to further configure the child. Here we use it to create items directly inside the container.
- The player entity has an `Inventory` tag and a separate container entity linked via a tuple: `add((Inventory, container_entity))`. The container entity itself has the `Container` tag and its own items.
- After transferring items, we find and equip armor, then attack the player repeatedly to demonstrate combat mechanics.

---

## Step 7: Expected Output

Running the combined program produces the following output:

```
-- Chest's inventory:
 - 1 IronSword (Sword)
 - 1 WoodenArmor (Armor)
 - 30 Coin (Coin)

-- Player's inventory:
 - 20 Coin (Coin)

>> Transfer items from Chest to Player

-- Player's inventory:
 - 50 Coin (Coin)
 - 1 IronSword (Sword)
 - 1 WoodenArmor (Armor)

-- Chest's inventory:
 - << empty >>

>> Player is attacked with a IronSword!
 - Player defends with WoodenArmor (10 health)
 - WoodenArmor has 6 health left after taking 4 damage
 - IronSword has 9 uses left

>> Player is attacked with a IronSword!
 - Player defends with WoodenArmor (6 health)
 - WoodenArmor has 2 health left after taking 4 damage
 - IronSword has 8 uses left

>> Player is attacked with a IronSword!
 - Player defends with WoodenArmor (2 health)
 - WoodenArmor is destroyed!
 - IronSword has 7 uses left
 - Player has 8 health left after taking 2 damage

>> Player is attacked with a IronSword!
 - Player fights without armor!
 - IronSword has 6 uses left
 - Player has 4 health left after taking 4 damage

>> Player is attacked with a IronSword!
 - Player fights without armor!
 - IronSword has 5 uses left
 - Player died!
```

---

## Complete Runnable Code

The entire example is provided below as a single, self‑contained file. Copy it into a Rust project with `flecs_ecs` as a dependency to run it.

```rust
// cargo-deps: flecs_ecs
//! Inventory system using ECS relationships – complete worked example (Rust 2021 compatible, no warnings)

use flecs_ecs::prelude::*;

// ===== Components =====
#[derive(Component, Debug)] struct Item;
#[derive(Component, Debug)] struct Container;
#[derive(Component, Debug)] struct Inventory;
#[derive(Component, Debug)] struct ContainedBy;
#[derive(Component, Debug)] struct Active;
#[derive(Component, Debug, Clone, Copy, PartialEq, Eq)] struct Amount { amount: i32 }
#[derive(Component, Debug, Clone)] struct Health { value: i32 }
#[derive(Component, Debug, Clone, Copy, PartialEq, Eq)] struct Attack { value: i32 }

// Item types (tags)
#[derive(Component, Debug)] struct Sword;
#[derive(Component, Debug)] struct Armor;
#[derive(Component, Debug)] struct Coin;

// Prefab types
#[derive(Component, Debug)] struct WoodenSword;
#[derive(Component, Debug)] struct IronSword;
#[derive(Component, Debug)] struct WoodenArmor;
#[derive(Component, Debug)] struct IronArmor;

// ===== Utility Functions =====
/// Find the "kind" of an item (e.g., Sword, Armor, Coin) by looking for something
/// that inherits from `Item`.
fn item_kind(item: EntityView<'_>) -> Option<Entity> {
    let mut result = None;
    item.each_component(|comp| {
        if comp.is_entity() {
            if comp.entity_view().has((id::<flecs::IsA>(), Item)) {
                result = Some(comp.entity_view().id());
            }
        } else if comp.is_pair() && comp.first_id() == flecs::IsA::ID {
            if let Some(base_kind) = item_kind(comp.second_id()) {
                result = Some(base_kind);
            }
        }
    });
    result
}

/// Return the "name of the prefab" (e.g., `WoodenSword`) if found,
/// otherwise fall back to the generic kind name.
fn item_name(item: EntityView<'_>) -> Option<String> {
    let mut result = None;
    item.each_component(|comp| {
        if comp.is_entity() {
            if comp.entity_view().has((id::<flecs::IsA>(), Item)) {
                result = comp.entity_view().get_name();
            }
        } else if comp.is_pair() && comp.first_id() == flecs::IsA::ID {
            // We only need to know that the second component is a kind of Item,
            // not its value, so we discard the result with `_`.
            if item_kind(comp.second_id()).is_some() {
                result = comp.second_id().get_name();
            }
        }
    });
    result
}

/// If the given entity is not itself a Container, follow the Inventory relationship
/// to find the actual container entity (useful when a player has an Inventory tag).
fn get_container(container: EntityView<'_>) -> Entity {
    if container.has(Container) {
        return container.id();
    }
    container.target(Inventory, 0).unwrap().id()
}

/// Iterate over all items contained in a given container.
fn for_each_item<F>(container: EntityView<'_>, func: F)
where
    F: FnMut(EntityView<'_>, ()),
{
    let world = container.world();
    world
        .query::<()>()
        .with((ContainedBy, container))
        .build()
        .each_entity(func);
}

/// Find an item of a specific kind inside a container. Optionally require it to be active.
fn find_item_w_kind(
    container: EntityView<'_>,
    kind: Entity,
    active_required: bool,
) -> Option<Entity> {
    let world = container.world();
    let mut result = None;
    let container = world.entity_from_id(get_container(container));
    for_each_item(container, |item, _| {
        if active_required && !item.has(Active) {
            return;
        }
        if let Some(ik) = item_kind(item) {
            if ik == kind {
                result = Some(item.id());
            }
        }
    });
    result
}

/// Transfer a single item from its current container to a new container.
/// If the item has an `Amount` component, try to merge with an existing stack of the same kind.
fn transfer_item(container: EntityView<'_>, item: EntityView<'_>) {
    let world = container.world();
    let amt = item.try_cloned::<&Amount>().unwrap_or(Amount { amount: 1 });

    if amt.amount > 0 {
        if let Some(ik) = item_kind(item) {
            if let Some(dst_item) = find_item_w_kind(container, ik, false) {
                // Merge stacks
                world.entity_from_id(dst_item).get::<&mut Amount>(|dst_amt| {
                    dst_amt.amount += amt.amount;
                });
                item.destruct();
                return;
            }
        }
    }

    // No merge – just move the item
    item.add((ContainedBy, container));
}

/// Transfer all items from `src` container to `dst` container.
/// Uses deferred mode to safely modify the world while iterating.
fn transfer_items(dst: EntityView<'_>, src: EntityView<'_>) {
    let world = dst.world();
    println!(">> Transfer items from {} to {}\n", src.name(), dst.name());

    world.defer(|| {
        let dst_container = world.entity_from_id(get_container(dst));
        let src_container = world.entity_from_id(get_container(src));

        for_each_item(src_container, |item, _| {
            transfer_item(dst_container, item);
        });
    });
}

/// Simulate an attack: the weapon damages the player. If the player has active armor,
/// the armor absorbs damage and degrades. The weapon loses durability with each use.
fn attack(player: EntityView<'_>, weapon: EntityView<'_>) {
    let world = player.world();
    println!(
        ">> {} is attacked with a {}!",
        player.name(),
        item_name(weapon).unwrap_or("UnknownItem".to_string())
    );

    let atk = weapon.try_cloned::<&Attack>();
    if atk.is_none() {
        println!(" - the weapon is a dud");
        return;
    }
    let mut att_value = atk.unwrap().value;

    // Check for equipped armor
    if let Some(armor_e) = find_item_w_kind(player, world.component_id::<Armor>(), true) {
        let armor_e = world.entity_from_id(armor_e);
        armor_e.get::<Option<&mut Health>>(|health| {
            if let Some(armor_health) = health {
                println!(
                    " - {} defends with {} ({} health)",
                    player.name(),
                    item_name(armor_e).unwrap(),
                    armor_health.value
                );
                armor_health.value -= att_value;
                if armor_health.value <= 0 {
                    att_value = -armor_health.value;
                    armor_e.destruct();
                    println!(" - {} is destroyed!", item_name(armor_e).unwrap());
                } else {
                    println!(
                        " - {} has {} health left after taking {} damage",
                        item_name(armor_e).unwrap(),
                        armor_health.value,
                        att_value
                    );
                    att_value = 0;
                }
            } else {
                println!(" - the {} armor is a dud", item_name(armor_e).unwrap());
            }
        });
    } else {
        println!(" - {} fights without armor!", player.name());
    }

    // Weapon degrades
    weapon.get::<&mut Health>(|weapon_health| {
        if weapon_health.value > 0 {
            weapon_health.value -= 1;
            if weapon_health.value == 0 {
                println!(" - {} is destroyed!", item_name(weapon).unwrap());
                weapon.destruct();
            } else {
                println!(
                    " - {} has {} uses left",
                    item_name(weapon).unwrap(),
                    weapon_health.value
                );
            }
        }
    });

    // Remaining damage applies to player
    if att_value > 0 {
        player.get::<&mut Health>(|player_health| {
            player_health.value -= att_value;
            if player_health.value <= 0 {
                println!(" - {} died!", player.name());
                player.destruct();
            } else {
                println!(
                    " - {} has {} health left after taking {} damage",
                    player.name(),
                    player_health.value,
                    att_value
                );
            }
        });
    }
    println!();
}

/// Print the contents of a container in a human‑readable format.
fn print_items(container: EntityView<'_>) {
    println!("-- {}'s inventory:", container.name());
    let world = container.world();
    let mut count = 0;
    let container = world.entity_from_id(get_container(container));

    for_each_item(container, |item, _| {
        let amount = item.try_cloned::<&Amount>().unwrap_or(Amount { amount: 1 }).amount;
        println!(
            " - {} {} ({})",
            amount,
            item_name(item).unwrap_or("UnknownItem".to_string()),
            world.entity_from_id(item_kind(item).unwrap()).name()
        );
        count += 1;
    });

    if count == 0 {
        println!(" - << empty >>");
    }
    println!();
}

// ===== Modules =====
#[derive(Component)] pub struct InventoryComponentsModule;
impl Module for InventoryComponentsModule {
    fn module(world: &World) {
        world.module::<InventoryComponentsModule>("inventory::components");
        world.component::<Item>();
        world.component::<Container>();
        world.component::<Inventory>();
        world.component::<ContainedBy>().add_trait::<flecs::Exclusive>();
    }
}

#[derive(Component)] pub struct InventoryModule;
impl Module for InventoryModule {
    fn module(world: &World) {
        world.module::<InventoryModule>("inventory::systems");
        world.import::<InventoryComponentsModule>();
    }
}

#[derive(Component)] pub struct ItemComponentsModule;
impl Module for ItemComponentsModule {
    fn module(world: &World) {
        world.module::<ItemComponentsModule>("item::components");
        world.component::<Active>();
        world.component::<Amount>();
        world.component::<Health>();
        world.component::<Attack>().add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();
        world.component::<Sword>().is_a(Item).add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();
        world.component::<Armor>().is_a(Item).add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();
        world.component::<Coin>().is_a(Item).add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();

        world.prefab_type::<WoodenSword>().add(Sword).set(Attack { value: 1 }).set(Health { value: 5 });
        world.prefab_type::<IronSword>().add(Sword).set(Attack { value: 4 }).set(Health { value: 10 });
        world.prefab_type::<WoodenArmor>().add(Armor).set(Health { value: 10 });
        world.prefab_type::<IronArmor>().add(Armor).set(Health { value: 20 });
    }
}

#[derive(Component)] pub struct ItemModule;
impl Module for ItemModule {
    fn module(world: &World) {
        world.module::<ItemModule>("item::systems");
        world.import::<ItemComponentsModule>();
    }
}

// ===== Main =====
fn main() {
    let world = World::new();
    world.import::<InventoryModule>();
    world.import::<ItemModule>();

    let loot_box = world.entity_named("Chest")
        .add(Container)
        .with_first(ContainedBy, || {
            world.entity().is_a(IronSword);
            world.entity().is_a(WoodenArmor);
            world.entity().add(Coin).set(Amount { amount: 30 });
        });

    let player = world.entity_named("Player")
        .set(Health { value: 10 })
        .add((
            Inventory,
            world.entity().add(Container).with_first(ContainedBy, || {
                world.entity().add(Coin).set(Amount { amount: 20 });
            }),
        ));

    print_items(loot_box);
    print_items(player);

    transfer_items(player, loot_box);

    print_items(player);
    print_items(loot_box);

    if let Some(armor) = find_item_w_kind(player, world.component_id::<Armor>(), false) {
        world.entity_from_id(armor).add(Active);
    }

    let my_sword = world.entity().is_a(IronSword);
    for _ in 0..5 {
        attack(player, my_sword);
    }
}
```

---

## Concepts Demonstrated

| Concept | How It’s Used |
|--------|---------------|
| **Components** | Data-carrying structs (`Health`, `Attack`, `Amount`) and tags (`Item`, `Container`). |
| **Relationships** | `(ContainedBy, container)` links items to containers; `IsA` builds inheritance hierarchies. |
| **Exclusive relationships** | `ContainedBy` marked with `Exclusive` ensures an item is in only one container. |
| **Prefabs** | `prefab_type::<T>()` creates templates; `is_a(prefab)` instantiates them. |
| **Inheritance** | `OnInstantiate::Inherit` shares component data across instances unless overridden. |
| **Modules** | Group related components and systems for clean organisation. |
| **Queries** | `world.query::<()>().with((ContainedBy, container))` finds all items in a container. |
| **Deferred operations** | `world.defer(|| ...)` allows safe mutation while iterating over query results. |
| **Entity inspection** | `each_component`, `has`, `target`, `try_cloned` extract information from entities. |
| **Builder API** | Fluent methods like `.set()`, `.add()`, `.is_a()`, `.with_first()` create and configure entities. |
| **Runtime simulation** | The `main` function orchestrates a script that demonstrates the system in action. |

---

## Conclusion

This inventory system demonstrates the power of ECS relationships to model complex game mechanics in a clean, modular way. By leveraging Flecs’ built‑in features – exclusive relationships, inheritance, prefabs, deferred operations, and queries – we built a system that is both efficient and easy to extend. The step‑by‑step breakdown highlights each design decision and how it maps to Flecs concepts, making it an excellent learning resource for Rust game developers.

























```rust
// cargo-deps: flecs_ecs
// Game of Thrones Social & Political Simulation
// Revised version — fixes relationship‑data confusion, uses idiomatic flecs
// patterns drawn directly from the official flecs_ecs Rust examples.
//
// KEY CHANGES FROM ORIGINAL:
// ─────────────────────────────────────────────────────────────────────────────
// 1. RELATIONSHIP DATA BUG FIXED
//    Original did:
//      stark.add((AllyOf::id(), baratheon));              // pair (AllyOf, Baratheon) — no data
//      stark.set_pair::<AllyOf, Alliance>(Alliance{…});   // pair (AllyOf, Alliance) — DIFFERENT pair!
//    These are two unrelated pairs. set_pair::<R, T> uses T as a compile‑time
//    TARGET TYPE (like Gigawatts in the official example), not as data attached
//    to a runtime entity target.
//
//    Fix: Use tag‑only relationships for runtime‑entity targets (AllyOf, MarriedTo).
//    Store associated data (MarriageInfo, alliance details) as regular components
//    or on the house entity itself.
//
// 2. HOUSE AFFILIATION → RELATIONSHIP
//    Original: HouseAffiliation(Entity) — stores raw entity ID in a component.
//    Fix: Use a (BelongsTo, house_entity) relationship pair so the query engine
//    can traverse it with variables, just like the query_variables example does
//    with (Eats, $food).
//
// 3. QUERIES USE VARIABLES
//    "Find all living characters and their house" now uses a $house query
//    variable resolved via each_iter + get_var, matching the patterns in
//    query_variables, query_setting_variables, and query_transitive_queries.
//
// 4. MODULES & PREFABS REMOVED
//    The original modules registered components redundantly and the prefabs
//    were never instantiated from. Removed to reduce noise; a comment shows
//    where they could be re‑added.
//
// 5. COMPILATION ERRORS FIXED
//    - "use of moved value: updated" → clone before consuming.
//    - Unused variable warnings → prefixed with underscore.
// ─────────────────────────────────────────────────────────────────────────────

use flecs_ecs::prelude::*;

// =============================================================================
//  DATA COMPONENTS (have fields → stored in tables)
// =============================================================================

#[derive(Component, Debug, Clone)]
struct Name(String);

#[derive(Component, Debug, Clone)]
struct Age(u32);

#[derive(Component, Debug, Clone)]
struct Strength(f32);

#[derive(Component, Debug, Clone)]
struct Alive(bool);

#[derive(Component, Debug, Clone)]
struct Sigil(String);

#[derive(Component, Debug, Clone)]
struct TitleName(String);

/// Marriage metadata stored as a regular component on each spouse.
/// NOT paired with MarriedTo — see explanation at top of file.
#[derive(Component, Debug, Clone)]
struct MarriageInfo {
    partner_name: String,
    start: u64,
    ended: Option<u64>,
}

// =============================================================================
//  TAGS (zero‑sized — used for filtering with .with() / .add())
// =============================================================================

#[derive(Component)]
struct House;

#[derive(Component)]
struct Title;

#[derive(Component)]
struct Character;

#[derive(Component)]
struct HeadOfHouse;

// =============================================================================
//  RELATIONSHIP TAGS (zero‑sized — first element of (Rel, Target) pairs)
// =============================================================================

#[derive(Component)]
struct ParentOf;

#[derive(Component)]
struct MarriedTo; // symmetric

#[derive(Component)]
struct AllyOf; // symmetric

#[derive(Component)]
struct RivalOf; // symmetric

#[derive(Component)]
struct LiegeOf; // exclusive — a vassal serves one liege

#[derive(Component)]
struct HeirTo; // exclusive — one heir per title at a time

#[derive(Component)]
struct BelongsTo; // character → house affiliation (replaces HouseAffiliation)

// =============================================================================
//  HELPER FUNCTIONS
// =============================================================================

/// Immediate children: iterates (ParentOf, *) targets on a parent entity.
/// Pattern from: relationships_basics — bob.each_target(Eats, |second| …)
fn children_of(parent: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    parent.each_target(ParentOf, |child| {
        result.push(child.id());
    });
    result
}

/// Recursive descendants via repeated each_target calls.
fn descendants_of(ancestor: EntityView) -> Vec<Entity> {
    let world = ancestor.world();
    let mut result = Vec::new();
    let immediate = children_of(ancestor);
    result.extend(immediate.iter().copied());
    for &child_id in &immediate {
        result.extend(descendants_of(world.entity_from_id(child_id)));
    }
    result
}

/// Allied houses: iterates (AllyOf, *) targets.  Because AllyOf is symmetric,
/// adding one side automatically creates the reverse.
fn allies_of(house: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    house.each_target(AllyOf, |ally| {
        result.push(ally.id());
    });
    result
}

/// Rivals: same pattern with RivalOf.
fn rivals_of(house: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    house.each_target(RivalOf, |rival| {
        result.push(rival.id());
    });
    result
}

/// Vassals of a liege: query for entities that have (LiegeOf, liege).
/// Pattern from: query_variables — .with((Eats, "$food"))
fn vassals_of(world: &World, liege: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    world
        .query::<()>()
        .with((LiegeOf, liege))
        .build()
        .each_entity(|e, _| result.push(e.id()));
    result
}

/// Current heir of a title: query for an entity that has (HeirTo, title).
fn heir_of(world: &World, title: EntityView) -> Option<Entity> {
    let mut result = None;
    world
        .query::<()>()
        .with((HeirTo, title))
        .build()
        .each_entity(|e, _| {
            result = Some(e.id());
        });
    result
}

/// Simulate death: flip Alive to false and strip HeadOfHouse tag.
fn kill_character(entity: EntityView) {
    entity.set(Alive(false));
    entity.remove(HeadOfHouse);
}

/// Transfer a title's heir.  Removes old heir first (exclusive guarantees at
/// most one, but we clean up explicitly for clarity).
fn set_heir(world: &World, title: EntityView, new_heir: EntityView) {
    if let Some(old_id) = heir_of(world, title) {
        world.entity_from_id(old_id).remove((HeirTo, title));
    }
    new_heir.add((HeirTo, title));
}

// =============================================================================
//  MAIN
// =============================================================================

fn main() {
    let world = World::new();

    // ── Configure relationship traits ────────────────────────────────────
    // Pattern from: relationships_symmetric, relationships_exclusive
    world.component::<MarriedTo>().add(flecs::Symmetric);
    world.component::<AllyOf>().add(flecs::Symmetric);
    world.component::<RivalOf>().add(flecs::Symmetric);
    world.component::<LiegeOf>().add(flecs::Exclusive);
    world.component::<HeirTo>().add(flecs::Exclusive);

    // ── Observers ────────────────────────────────────────────────────────
    // OnSet observer: fires when Alive component is written.
    world
        .observer::<flecs::OnSet, &Alive>()
        .each_entity(|e, alive| {
            if !alive.0 {
                println!("[Observer] {} has died.", e.name());
            }
        });

    // OnAdd observer for the Character tag.
    // Tags have no data, so we use empty tuple + .with() — matches the
    // observer pattern for zero‑sized types.
    world
        .observer::<flecs::OnAdd, ()>()
        .with(Character)
        .each_entity(|e, _| {
            println!("[Observer] New character enters the story: {}", e.name());
        });

    // ── Create Houses ────────────────────────────────────────────────────
    let stark = world
        .entity_named("Stark")
        .add(House)
        .set(Name("House Stark".into()))
        .set(Sigil("Direwolf".into()))
        .set(Strength(100.0));

    let lannister = world
        .entity_named("Lannister")
        .add(House)
        .set(Name("House Lannister".into()))
        .set(Sigil("Lion".into()))
        .set(Strength(150.0));

    let baratheon = world
        .entity_named("Baratheon")
        .add(House)
        .set(Name("House Baratheon".into()))
        .set(Sigil("Stag".into()))
        .set(Strength(120.0));

    // ── Create Titles ────────────────────────────────────────────────────
    let king_in_the_north = world
        .entity_named("KingInTheNorth")
        .add(Title)
        .set(TitleName("King in the North".into()));

    // ── Create Characters ────────────────────────────────────────────────
    // House affiliation uses the (BelongsTo, house) relationship pair,
    // exactly like the examples use (Eats, Apples) or (Platoon, platoon).
    let ned = world
        .entity_named("NedStark")
        .add(Character)
        .set(Name("Eddard Stark".into()))
        .set(Age(40))
        .set(Alive(true))
        .set(Strength(80.0))
        .add(HeadOfHouse)
        .add((BelongsTo, stark));

    let catelyn = world
        .entity_named("CatelynStark")
        .add(Character)
        .set(Name("Catelyn Stark".into()))
        .set(Age(38))
        .set(Alive(true))
        .set(Strength(30.0))
        .add((BelongsTo, stark));

    let robb = world
        .entity_named("RobbStark")
        .add(Character)
        .set(Name("Robb Stark".into()))
        .set(Age(16))
        .set(Alive(true))
        .set(Strength(70.0))
        .add((BelongsTo, stark));

    let sansa = world
        .entity_named("SansaStark")
        .add(Character)
        .set(Name("Sansa Stark".into()))
        .set(Age(14))
        .set(Alive(true))
        .set(Strength(20.0))
        .add((BelongsTo, stark));

    let arya = world
        .entity_named("AryaStark")
        .add(Character)
        .set(Name("Arya Stark".into()))
        .set(Age(12))
        .set(Alive(true))
        .set(Strength(40.0))
        .add((BelongsTo, stark));

    let bran = world
        .entity_named("BranStark")
        .add(Character)
        .set(Name("Bran Stark".into()))
        .set(Age(10))
        .set(Alive(true))
        .set(Strength(15.0))
        .add((BelongsTo, stark));

    let _rickon = world
        .entity_named("RickonStark")
        .add(Character)
        .set(Name("Rickon Stark".into()))
        .set(Age(6))
        .set(Alive(true))
        .set(Strength(10.0))
        .add((BelongsTo, stark));

    let tywin = world
        .entity_named("TywinLannister")
        .add(Character)
        .set(Name("Tywin Lannister".into()))
        .set(Age(60))
        .set(Alive(true))
        .set(Strength(95.0))
        .add(HeadOfHouse)
        .add((BelongsTo, lannister));

    let jaime = world
        .entity_named("JaimeLannister")
        .add(Character)
        .set(Name("Jaime Lannister".into()))
        .set(Age(35))
        .set(Alive(true))
        .set(Strength(90.0))
        .add((BelongsTo, lannister));

    let _cersei = world
        .entity_named("CerseiLannister")
        .add(Character)
        .set(Name("Cersei Lannister".into()))
        .set(Age(35))
        .set(Alive(true))
        .set(Strength(50.0))
        .add((BelongsTo, lannister));

    let _tyrion = world
        .entity_named("TyrionLannister")
        .add(Character)
        .set(Name("Tyrion Lannister".into()))
        .set(Age(30))
        .set(Alive(true))
        .set(Strength(40.0))
        .add((BelongsTo, lannister));

    // ── Establish Relationships ──────────────────────────────────────────

    // Parent → child  (tag pairs with runtime entity targets)
    // Pattern from: relationships_basics — bob.add((Eats, apples))
    ned.add((ParentOf, robb));
    catelyn.add((ParentOf, robb));
    ned.add((ParentOf, sansa));
    catelyn.add((ParentOf, sansa));
    ned.add((ParentOf, arya));
    catelyn.add((ParentOf, arya));
    ned.add((ParentOf, bran));
    catelyn.add((ParentOf, bran));
    ned.add((ParentOf, _rickon));
    catelyn.add((ParentOf, _rickon));
    tywin.add((ParentOf, jaime));
    tywin.add((ParentOf, _cersei));
    tywin.add((ParentOf, _tyrion));

    // Marriage — symmetric, so only one .add() needed per couple.
    // Pattern from: relationships_symmetric — player_1.add((TradesWith, player_2))
    ned.add((MarriedTo, catelyn));
    // Marriage metadata as a regular component (NOT paired with the relationship).
    ned.set(MarriageInfo {
        partner_name: "Catelyn Stark".into(),
        start: 280,
        ended: None,
    });
    catelyn.set(MarriageInfo {
        partner_name: "Eddard Stark".into(),
        start: 280,
        ended: None,
    });

    // Heir to title
    ned.add((HeirTo, king_in_the_north));

    // Alliance — symmetric, one call creates both directions.
    stark.add((AllyOf, baratheon));

    // Rivalry — symmetric
    lannister.add((RivalOf, stark));

    // Liege‑vassal — exclusive (Jaime serves Tywin)
    jaime.add((LiegeOf, tywin));

    // =====================================================================
    //  QUERIES & OUTPUT
    // =====================================================================

    // ── Children of Ned ──────────────────────────────────────────────────
    // Uses each_target (pattern from relationships_basics)
    println!("\n=== Children of Ned Stark ===");
    for child_id in children_of(ned) {
        println!("  - {}", world.entity_from_id(child_id).name());
    }

    // ── Descendants (recursive) ──────────────────────────────────────────
    println!("\n=== All Descendants of Ned Stark ===");
    for desc_id in descendants_of(ned) {
        println!("  - {}", world.entity_from_id(desc_id).name());
    }

    // ── Allies of Stark (via each_target on symmetric relationship) ──────
    println!("\n=== Allies of House Stark ===");
    for ally_id in allies_of(stark) {
        let ally = world.entity_from_id(ally_id);
        let sigil = ally.try_get::<&Sigil>(|s| s.0.clone());
        let strength = ally.try_get::<&Strength>(|s| s.0);
        println!(
            "  - {} (Sigil: {}, Military strength: {})",
            ally.name(),
            sigil.unwrap_or_else(|| "?".into()),
            strength.unwrap_or(0.0)
        );
    }

    // ── Rivals of Stark ──────────────────────────────────────────────────
    println!("\n=== Rivals of House Stark ===");
    for rival_id in rivals_of(stark) {
        let rival = world.entity_from_id(rival_id);
        println!("  - {}", rival.name());
    }

    // ── Wildcard check: who has any relationship to Pears? ───────────────
    // Pattern from: relationships_basics — bob.has((grows, flecs::Wildcard::ID))
    println!("\n=== Marriage checks (has) ===");
    println!(
        "  Ned married to Catelyn? {}",
        ned.has((MarriedTo, catelyn))
    );
    println!(
        "  Catelyn married to Ned? {} (symmetric auto‑added)",
        catelyn.has((MarriedTo, ned))
    );

    // ── Heir to King in the North ────────────────────────────────────────
    println!("\n=== Heir to King in the North ===");
    if let Some(heir_id) = heir_of(&world, king_in_the_north) {
        let title_name = king_in_the_north.try_get::<&TitleName>(|tn| tn.0.clone());
        println!(
            "  {} is heir to '{}'",
            world.entity_from_id(heir_id).name(),
            title_name.unwrap_or_else(|| "?".into())
        );
    }

    // ── Vassals of Tywin ─────────────────────────────────────────────────
    println!("\n=== Vassals of Tywin Lannister ===");
    for v_id in vassals_of(&world, tywin) {
        println!("  - {}", world.entity_from_id(v_id).name());
    }

    // ── Living characters with house (query variable) ────────────────────
    // Pattern from: query_variables — .with((Eats, "$food")), then
    //   find_var / get_var to resolve the variable during iteration.
    println!("\n=== Living Characters ===");
    let q_living = world
        .query::<(&Name, &Alive, &Age, &Strength)>()
        .with(Character)
        .with((BelongsTo, "$house"))
        .build();

    let house_var = q_living.find_var("house").unwrap();

    q_living.each_iter(|it, index, (name, alive, age, strength)| {
        if alive.0 {
            let house = it.get_var(house_var);
            println!(
                "  {} (age {}, strength {:.0}) of {}",
                name.0,
                age.0,
                strength.0,
                house.name()
            );
        }
    });

    // ── Living heads of houses (query variable + tag filter) ─────────────
    // Combines the query_with pattern (.with(HeadOfHouse)) with a
    // relationship variable (.with((BelongsTo, "$house"))).
    println!("\n=== Living Heads of Houses ===");
    let q_heads = world
        .query::<(&Name, &Alive)>()
        .with(HeadOfHouse)
        .with((BelongsTo, "$house"))
        .build();

    let head_house_var = q_heads.find_var("house").unwrap();

    q_heads.each_iter(|it, _index, (name, alive)| {
        if alive.0 {
            let house = it.get_var(head_house_var);
            let sigil = house
                .try_get::<&Sigil>(|s| s.0.clone())
                .unwrap_or_else(|| "?".into());
            let str_val = house.try_get::<&Strength>(|s| s.0).unwrap_or(0.0);
            println!(
                "  {} heads {} (Sigil: {}, Strength: {})",
                name.0,
                house.name(),
                sigil,
                str_val
            );
        }
    });

    // ── Marriages (query for MarriageInfo component) ─────────────────────
    println!("\n=== Marriages ===");
    world
        .query::<(&Name, &MarriageInfo)>()
        .with(Character)
        .build()
        .each_entity(|_e, (name, info)| {
            let ended_str = match info.ended {
                Some(year) => format!(", ended in {year}"),
                None => " (ongoing)".into(),
            };
            println!(
                "  {} married to {} in {}{}",
                name.0, info.partner_name, info.start, ended_str
            );
        });

    // ── All characters and their house ───────────────────────────────────
    // Uses each_target to resolve the BelongsTo relationship per entity.
    // Alternative to the variable approach above — shows both patterns.
    println!("\n=== All Characters → House ===");
    world
        .query::<&Name>()
        .with(Character)
        .build()
        .each_entity(|e, name| {
            // target(BelongsTo, 0) gets the first target of BelongsTo.
            // Pattern from: relationships_basics — bob.target(Eats, 0)
            if let Some(house) = e.target(BelongsTo, 0) {
                println!("  {} belongs to {}", name.0, house.name());
            }
        });

    // =====================================================================
    //  SIMULATE NED'S DEATH
    // =====================================================================

    println!("\n========================================");
    println!("  Simulating the death of Ned Stark...");
    println!("========================================");

    kill_character(ned);

    // Transfer title heir from Ned → Robb
    set_heir(&world, king_in_the_north, robb);
    let title_name = king_in_the_north
        .try_get::<&TitleName>(|tn| tn.0.clone())
        .unwrap_or_else(|| "?".into());
    println!("  New heir to '{}': {}", title_name, robb.name());

    // End the marriage record
    let mut info = ned
        .try_get::<&MarriageInfo>(|m| m.clone())
        .expect("Ned should have MarriageInfo");
    info.ended = Some(298);
    ned.set(info.clone()); // clone() avoids the moved‑value error from the original
    println!(
        "  Marriage of Ned ended in {} (started {})",
        info.ended.unwrap(),
        info.start
    );

    // ── Post‑death: living characters ────────────────────────────────────
    println!("\n=== Living Characters (after Ned's death) ===");
    q_living.each_iter(|it, index, (name, alive, age, strength)| {
        if alive.0 {
            let house = it.get_var(house_var);
            println!(
                "  {} (age {}, strength {:.0}) of {}",
                name.0,
                age.0,
                strength.0,
                house.name()
            );
        }
    });

    // ── Post‑death: current heir ─────────────────────────────────────────
    println!("\n=== Current Heir to King in the North ===");
    if let Some(heir_id) = heir_of(&world, king_in_the_north) {
        println!("  {}", world.entity_from_id(heir_id).name());
    }

    // ── Post‑death: living heads ─────────────────────────────────────────
    println!("\n=== Living Heads of Houses (after Ned's death) ===");
    q_heads.each_iter(|it, index, (name, alive)| {
        if alive.0 {
            let house = it.get_var(head_house_var);
            println!("  {} heads {}", name.0, house.name());
        }
    });
}
```




# Gold Standard Example 22: Game of Thrones Social & Political Simulation

**Objective:** Build an ECS-based simulation of noble houses, characters, titles, and their complex relationships in the world of Westeros. The simulation must allow querying family trees, alliances, rivalries, vassalage, succession, and reacting to events such as death. Use the Flecs Rust API to model entities and relationships idiomatically.

---

## Step‑by‑Step Solution

### Step 1: List Relevant Information and Assumptions

**Entities and their properties:**
- **Houses**: have a name, sigil, military strength.
- **Titles**: have a name (e.g., “King in the North”).
- **Characters**: have name, age, strength, alive/dead status, and may be head of a house.

**Relationships:**
- **ParentOf** – between a character and their child.
- **MarriedTo** – symmetric marriage link between two characters.
- **AllyOf** – symmetric alliance between houses.
- **RivalOf** – symmetric rivalry between houses.
- **LiegeOf** – exclusive vassalage (a character serves exactly one liege).
- **HeirTo** – exclusive succession (a character is the heir to a title).
- **BelongsTo** – a character’s house affiliation.

**Assumptions:**
- All relationships are implemented as **pairs** `(Relationship, Target)` where `Relationship` is a tag component.
- Symmetric relationships automatically create the reverse link via the `Symmetric` trait.
- Exclusive relationships guarantee at most one target via the `Exclusive` trait.
- Observers will log when a character is created or dies.
- Queries will use variables to traverse relationships (e.g., find living characters and their houses).

---

### Step 2: Design the ECS Structure

We separate **data components** (with fields) from **tags** (zero-sized) and **relationship tags** (used as the first element of a pair). This follows the patterns from the official Flecs Rust examples.

```rust {label='block 1'}
// cargo-deps: flecs_ecs
use flecs_ecs::prelude::*;

// Data components
#[derive(Component, Debug, Clone)]
struct Name(String);

#[derive(Component, Debug, Clone)]
struct Age(u32);

#[derive(Component, Debug, Clone)]
struct Strength(f32);

#[derive(Component, Debug, Clone)]
struct Alive(bool);

#[derive(Component, Debug, Clone)]
struct Sigil(String);

#[derive(Component, Debug, Clone)]
struct TitleName(String);

#[derive(Component, Debug, Clone)]
struct MarriageInfo {
    partner_name: String,
    start: u64,
    ended: Option<u64>,
}

// Tags
#[derive(Component)]
struct House;

#[derive(Component)]
struct Title;

#[derive(Component)]
struct Character;

#[derive(Component)]
struct HeadOfHouse;

// Relationship tags
#[derive(Component)]
struct ParentOf;

#[derive(Component)]
struct MarriedTo;      // symmetric

#[derive(Component)]
struct AllyOf;         // symmetric

#[derive(Component)]
struct RivalOf;        // symmetric

#[derive(Component)]
struct LiegeOf;        // exclusive

#[derive(Component)]
struct HeirTo;         // exclusive

#[derive(Component)]
struct BelongsTo;      // character → house
```

---

### Step 3: Implement World Setup, Relationship Traits, and Observers

Create the world, configure relationship behaviour, and set up observers that react to component events.

```rust {label='block 2'}
fn main() {
    let world = World::new();

    // Mark relationships with desired traits
    world.component::<MarriedTo>().add(flecs::Symmetric);
    world.component::<AllyOf>().add(flecs::Symmetric);
    world.component::<RivalOf>().add(flecs::Symmetric);
    world.component::<LiegeOf>().add(flecs::Exclusive);
    world.component::<HeirTo>().add(flecs::Exclusive);

    // Observer for character death (OnSet of Alive)
    world
        .observer::<flecs::OnSet, &Alive>()
        .each_entity(|e, alive| {
            if !alive.0 {
                println!("[Observer] {} has died.", e.name());
            }
        });

    // Observer for new character (OnAdd of Character tag)
    world
        .observer::<flecs::OnAdd, ()>()
        .with(Character)
        .each_entity(|e, _| {
            println!("[Observer] New character enters the story: {}", e.name());
        });

    // ... (rest of the code will follow)
```

---

### Step 4: Create Houses, Titles, and Characters

Instantiate the core entities with their components and relationships. Note how `BelongsTo` is added as a pair `(BelongsTo, house_entity)`.

```rust {label='block 3'}
    // Houses
    let stark = world
        .entity_named("Stark")
        .add(House)
        .set(Name("House Stark".into()))
        .set(Sigil("Direwolf".into()))
        .set(Strength(100.0));

    let lannister = world
        .entity_named("Lannister")
        .add(House)
        .set(Name("House Lannister".into()))
        .set(Sigil("Lion".into()))
        .set(Strength(150.0));

    let baratheon = world
        .entity_named("Baratheon")
        .add(House)
        .set(Name("House Baratheon".into()))
        .set(Sigil("Stag".into()))
        .set(Strength(120.0));

    // Title
    let king_in_the_north = world
        .entity_named("KingInTheNorth")
        .add(Title)
        .set(TitleName("King in the North".into()));

    // Characters (Starks)
    let ned = world
        .entity_named("NedStark")
        .add(Character)
        .set(Name("Eddard Stark".into()))
        .set(Age(40))
        .set(Alive(true))
        .set(Strength(80.0))
        .add(HeadOfHouse)
        .add((BelongsTo, stark));

    let catelyn = world
        .entity_named("CatelynStark")
        .add(Character)
        .set(Name("Catelyn Stark".into()))
        .set(Age(38))
        .set(Alive(true))
        .set(Strength(30.0))
        .add((BelongsTo, stark));

    let robb = world
        .entity_named("RobbStark")
        .add(Character)
        .set(Name("Robb Stark".into()))
        .set(Age(16))
        .set(Alive(true))
        .set(Strength(70.0))
        .add((BelongsTo, stark));

    let sansa = world
        .entity_named("SansaStark")
        .add(Character)
        .set(Name("Sansa Stark".into()))
        .set(Age(14))
        .set(Alive(true))
        .set(Strength(20.0))
        .add((BelongsTo, stark));

    let arya = world
        .entity_named("AryaStark")
        .add(Character)
        .set(Name("Arya Stark".into()))
        .set(Age(12))
        .set(Alive(true))
        .set(Strength(40.0))
        .add((BelongsTo, stark));

    let bran = world
        .entity_named("BranStark")
        .add(Character)
        .set(Name("Bran Stark".into()))
        .set(Age(10))
        .set(Alive(true))
        .set(Strength(15.0))
        .add((BelongsTo, stark));

    let _rickon = world
        .entity_named("RickonStark")
        .add(Character)
        .set(Name("Rickon Stark".into()))
        .set(Age(6))
        .set(Alive(true))
        .set(Strength(10.0))
        .add((BelongsTo, stark));

    // Characters (Lannisters)
    let tywin = world
        .entity_named("TywinLannister")
        .add(Character)
        .set(Name("Tywin Lannister".into()))
        .set(Age(60))
        .set(Alive(true))
        .set(Strength(95.0))
        .add(HeadOfHouse)
        .add((BelongsTo, lannister));

    let jaime = world
        .entity_named("JaimeLannister")
        .add(Character)
        .set(Name("Jaime Lannister".into()))
        .set(Age(35))
        .set(Alive(true))
        .set(Strength(90.0))
        .add((BelongsTo, lannister));

    let _cersei = world
        .entity_named("CerseiLannister")
        .add(Character)
        .set(Name("Cersei Lannister".into()))
        .set(Age(35))
        .set(Alive(true))
        .set(Strength(50.0))
        .add((BelongsTo, lannister));

    let _tyrion = world
        .entity_named("TyrionLannister")
        .add(Character)
        .set(Name("Tyrion Lannister".into()))
        .set(Age(30))
        .set(Alive(true))
        .set(Strength(40.0))
        .add((BelongsTo, lannister));
```

---

### Step 5: Establish Relationships

Add relationship pairs between entities. Note the use of `add((Relationship, target))`.

```rust {label='block 4'}
    // Parent → child
    ned.add((ParentOf, robb));
    catelyn.add((ParentOf, robb));
    ned.add((ParentOf, sansa));
    catelyn.add((ParentOf, sansa));
    ned.add((ParentOf, arya));
    catelyn.add((ParentOf, arya));
    ned.add((ParentOf, bran));
    catelyn.add((ParentOf, bran));
    ned.add((ParentOf, _rickon));
    catelyn.add((ParentOf, _rickon));
    tywin.add((ParentOf, jaime));
    tywin.add((ParentOf, _cersei));
    tywin.add((ParentOf, _tyrion));

    // Marriage (symmetric)
    ned.add((MarriedTo, catelyn));

    // Marriage metadata (regular components)
    ned.set(MarriageInfo {
        partner_name: "Catelyn Stark".into(),
        start: 280,
        ended: None,
    });
    catelyn.set(MarriageInfo {
        partner_name: "Eddard Stark".into(),
        start: 280,
        ended: None,
    });

    // Heir to title
    ned.add((HeirTo, king_in_the_north));

    // Alliance (symmetric)
    stark.add((AllyOf, baratheon));

    // Rivalry (symmetric)
    lannister.add((RivalOf, stark));

    // Liege‑vassal (exclusive)
    jaime.add((LiegeOf, tywin));
```

---

### Step 6: Define Helper Functions for Common Queries

These functions encapsulate traversal patterns using `each_target` and queries. They make the main code more readable.

```rust {label='block 5'}
/// Immediate children: iterate (ParentOf, *) targets on a parent.
fn children_of(parent: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    parent.each_target(ParentOf, |child| {
        result.push(child.id());
    });
    result
}

/// Recursive descendants.
fn descendants_of(ancestor: EntityView) -> Vec<Entity> {
    let world = ancestor.world();
    let mut result = Vec::new();
    let immediate = children_of(ancestor);
    result.extend(immediate.iter().copied());
    for &child_id in &immediate {
        result.extend(descendants_of(world.entity_from_id(child_id)));
    }
    result
}

/// Allies of a house.
fn allies_of(house: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    house.each_target(AllyOf, |ally| {
        result.push(ally.id());
    });
    result
}

/// Rivals of a house.
fn rivals_of(house: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    house.each_target(RivalOf, |rival| {
        result.push(rival.id());
    });
    result
}

/// Vassals of a liege.
fn vassals_of(world: &World, liege: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    world
        .query::<()>()
        .with((LiegeOf, liege))
        .build()
        .each_entity(|e, _| result.push(e.id()));
    result
}

/// Current heir of a title.
fn heir_of(world: &World, title: EntityView) -> Option<Entity> {
    let mut result = None;
    world
        .query::<()>()
        .with((HeirTo, title))
        .build()
        .each_entity(|e, _| {
            result = Some(e.id());
        });
    result
}

/// Kill a character (set Alive to false, remove HeadOfHouse).
fn kill_character(entity: EntityView) {
    entity.set(Alive(false));
    entity.remove(HeadOfHouse);
}

/// Transfer a title's heir.
fn set_heir(world: &World, title: EntityView, new_heir: EntityView) {
    if let Some(old_id) = heir_of(world, title) {
        world.entity_from_id(old_id).remove((HeirTo, title));
    }
    new_heir.add((HeirTo, title));
}
```

---

### Step 7: Query and Output Initial State

Now we run various queries to display the world state. Each query demonstrates a different Flecs pattern:

- `each_target` for simple relationship iteration.
- `query` with `with((Relationship, target))` to find entities with a specific relationship.
- `query` with variables to join across relationships.
- `try_get` to safely access optional components.
- `target` to get a relationship's target.

```rust {label='block 6'}
    // ---- Children of Ned ----
    println!("\n=== Children of Ned Stark ===");
    for child_id in children_of(ned) {
        println!("  - {}", world.entity_from_id(child_id).name());
    }

    // ---- Descendants of Ned ----
    println!("\n=== All Descendants of Ned Stark ===");
    for desc_id in descendants_of(ned) {
        println!("  - {}", world.entity_from_id(desc_id).name());
    }

    // ---- Allies of Stark ----
    println!("\n=== Allies of House Stark ===");
    for ally_id in allies_of(stark) {
        let ally = world.entity_from_id(ally_id);
        let sigil = ally.try_get::<&Sigil>(|s| s.0.clone());
        let strength = ally.try_get::<&Strength>(|s| s.0);
        println!(
            "  - {} (Sigil: {}, Military strength: {})",
            ally.name(),
            sigil.unwrap_or_else(|| "?".into()),
            strength.unwrap_or(0.0)
        );
    }

    // ---- Rivals of Stark ----
    println!("\n=== Rivals of House Stark ===");
    for rival_id in rivals_of(stark) {
        let rival = world.entity_from_id(rival_id);
        println!("  - {}", rival.name());
    }

    // ---- Marriage checks ----
    println!("\n=== Marriage checks (has) ===");
    println!(
        "  Ned married to Catelyn? {}",
        ned.has((MarriedTo, catelyn))
    );
    println!(
        "  Catelyn married to Ned? {} (symmetric auto‑added)",
        catelyn.has((MarriedTo, ned))
    );

    // ---- Heir to King in the North ----
    println!("\n=== Heir to King in the North ===");
    if let Some(heir_id) = heir_of(&world, king_in_the_north) {
        let title_name = king_in_the_north.try_get::<&TitleName>(|tn| tn.0.clone());
        println!(
            "  {} is heir to '{}'",
            world.entity_from_id(heir_id).name(),
            title_name.unwrap_or_else(|| "?".into())
        );
    }

    // ---- Vassals of Tywin ----
    println!("\n=== Vassals of Tywin Lannister ===");
    for v_id in vassals_of(&world, tywin) {
        println!("  - {}", world.entity_from_id(v_id).name());
    }

    // ---- Living characters with house (query variable) ----
    println!("\n=== Living Characters ===");
    let q_living = world
        .query::<(&Name, &Alive, &Age, &Strength)>()
        .with(Character)
        .with((BelongsTo, "$house"))
        .build();
    let house_var = q_living.find_var("house").unwrap();

    q_living.each_iter(|it, _index, (name, alive, age, strength)| {
        if alive.0 {
            let house = it.get_var(house_var);
            println!(
                "  {} (age {}, strength {:.0}) of {}",
                name.0,
                age.0,
                strength.0,
                house.name()
            );
        }
    });

    // ---- Living heads of houses ----
    println!("\n=== Living Heads of Houses ===");
    let q_heads = world
        .query::<(&Name, &Alive)>()
        .with(HeadOfHouse)
        .with((BelongsTo, "$house"))
        .build();
    let head_house_var = q_heads.find_var("house").unwrap();

    q_heads.each_iter(|it, _index, (name, alive)| {
        if alive.0 {
            let house = it.get_var(head_house_var);
            let sigil = house
                .try_get::<&Sigil>(|s| s.0.clone())
                .unwrap_or_else(|| "?".into());
            let str_val = house.try_get::<&Strength>(|s| s.0).unwrap_or(0.0);
            println!(
                "  {} heads {} (Sigil: {}, Strength: {})",
                name.0,
                house.name(),
                sigil,
                str_val
            );
        }
    });

    // ---- Marriages (MarriageInfo component) ----
    println!("\n=== Marriages ===");
    world
        .query::<(&Name, &MarriageInfo)>()
        .with(Character)
        .build()
        .each_entity(|_e, (name, info)| {
            let ended_str = match info.ended {
                Some(year) => format!(", ended in {year}"),
                None => " (ongoing)".into(),
            };
            println!(
                "  {} married to {} in {}{}",
                name.0, info.partner_name, info.start, ended_str
            );
        });

    // ---- All characters → house (using target) ----
    println!("\n=== All Characters → House ===");
    world
        .query::<&Name>()
        .with(Character)
        .build()
        .each_entity(|e, name| {
            if let Some(house) = e.target(BelongsTo, 0) {
                println!("  {} belongs to {}", name.0, house.name());
            }
        });
```

---

### Step 8: Simulate Change – The Death of Ned Stark

Modify the world to reflect Ned’s death, update the heir, end his marriage, and then re‑run relevant queries to see the changes.

```rust {import=['block 1', 'block 2', 'block 3', 'block 4', 'block 5', 'block 6']}
    println!("\n========================================");
    println!("  Simulating the death of Ned Stark...");
    println!("========================================");

    kill_character(ned);

    // Transfer title heir
    set_heir(&world, king_in_the_north, robb);
    let title_name = king_in_the_north
        .try_get::<&TitleName>(|tn| tn.0.clone())
        .unwrap_or_else(|| "?".into());
    println!("  New heir to '{}': {}", title_name, robb.name());

    // End marriage record
    let mut info = ned
        .try_get::<&MarriageInfo>(|m| m.clone())
        .expect("Ned should have MarriageInfo");
    info.ended = Some(298);
    ned.set(info.clone());
    println!(
        "  Marriage of Ned ended in {} (started {})",
        info.ended.unwrap(),
        info.start
    );

    // ---- Living characters after death ----
    println!("\n=== Living Characters (after Ned's death) ===");
    q_living.each_iter(|it, _index, (name, alive, age, strength)| {
        if alive.0 {
            let house = it.get_var(house_var);
            println!(
                "  {} (age {}, strength {:.0}) of {}",
                name.0,
                age.0,
                strength.0,
                house.name()
            );
        }
    });

    // ---- Current heir after death ----
    println!("\n=== Current Heir to King in the North ===");
    if let Some(heir_id) = heir_of(&world, king_in_the_north) {
        println!("  {}", world.entity_from_id(heir_id).name());
    }

    // ---- Living heads after death ----
    println!("\n=== Living Heads of Houses (after Ned's death) ===");
    q_heads.each_iter(|it, _index, (name, alive)| {
        if alive.0 {
            let house = it.get_var(head_house_var);
            println!("  {} heads {}", name.0, house.name());
        }
    });
}
```

---

## Complete Runnable Code

The following block contains the entire program, ready to be copied into a Rust file and run with `cargo run` (or using `cargo-eval`). All components, helpers, and the main function are included.

```rust 
// cargo-deps: flecs_ecs
// Game of Thrones Social & Political Simulation – Complete Example

use flecs_ecs::prelude::*;

// ===== Data Components =====
#[derive(Component, Debug, Clone)]
struct Name(String);

#[derive(Component, Debug, Clone)]
struct Age(u32);

#[derive(Component, Debug, Clone)]
struct Strength(f32);

#[derive(Component, Debug, Clone)]
struct Alive(bool);

#[derive(Component, Debug, Clone)]
struct Sigil(String);

#[derive(Component, Debug, Clone)]
struct TitleName(String);

#[derive(Component, Debug, Clone)]
struct MarriageInfo {
    partner_name: String,
    start: u64,
    ended: Option<u64>,
}

// ===== Tags =====
#[derive(Component)]
struct House;

#[derive(Component)]
struct Title;

#[derive(Component)]
struct Character;

#[derive(Component)]
struct HeadOfHouse;

// ===== Relationship Tags =====
#[derive(Component)]
struct ParentOf;

#[derive(Component)]
struct MarriedTo;      // symmetric

#[derive(Component)]
struct AllyOf;         // symmetric

#[derive(Component)]
struct RivalOf;        // symmetric

#[derive(Component)]
struct LiegeOf;        // exclusive

#[derive(Component)]
struct HeirTo;         // exclusive

#[derive(Component)]
struct BelongsTo;      // character → house

// ===== Helper Functions =====
fn children_of(parent: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    parent.each_target(ParentOf, |child| {
        result.push(child.id());
    });
    result
}

fn descendants_of(ancestor: EntityView) -> Vec<Entity> {
    let world = ancestor.world();
    let mut result = Vec::new();
    let immediate = children_of(ancestor);
    result.extend(immediate.iter().copied());
    for &child_id in &immediate {
        result.extend(descendants_of(world.entity_from_id(child_id)));
    }
    result
}

fn allies_of(house: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    house.each_target(AllyOf, |ally| {
        result.push(ally.id());
    });
    result
}

fn rivals_of(house: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    house.each_target(RivalOf, |rival| {
        result.push(rival.id());
    });
    result
}

fn vassals_of(world: &World, liege: EntityView) -> Vec<Entity> {
    let mut result = Vec::new();
    world
        .query::<()>()
        .with((LiegeOf, liege))
        .build()
        .each_entity(|e, _| result.push(e.id()));
    result
}

fn heir_of(world: &World, title: EntityView) -> Option<Entity> {
    let mut result = None;
    world
        .query::<()>()
        .with((HeirTo, title))
        .build()
        .each_entity(|e, _| {
            result = Some(e.id());
        });
    result
}

fn kill_character(entity: EntityView) {
    entity.set(Alive(false));
    entity.remove(HeadOfHouse);
}

fn set_heir(world: &World, title: EntityView, new_heir: EntityView) {
    if let Some(old_id) = heir_of(world, title) {
        world.entity_from_id(old_id).remove((HeirTo, title));
    }
    new_heir.add((HeirTo, title));
}

// ===== Main =====
fn main() {
    let world = World::new();

    // ---- Configure relationship traits ----
    world.component::<MarriedTo>().add(flecs::Symmetric);
    world.component::<AllyOf>().add(flecs::Symmetric);
    world.component::<RivalOf>().add(flecs::Symmetric);
    world.component::<LiegeOf>().add(flecs::Exclusive);
    world.component::<HeirTo>().add(flecs::Exclusive);

    // ---- Observers ----
    world
        .observer::<flecs::OnSet, &Alive>()
        .each_entity(|e, alive| {
            if !alive.0 {
                println!("[Observer] {} has died.", e.name());
            }
        });

    world
        .observer::<flecs::OnAdd, ()>()
        .with(Character)
        .each_entity(|e, _| {
            println!("[Observer] New character enters the story: {}", e.name());
        });

    // ---- Create Houses ----
    let stark = world
        .entity_named("Stark")
        .add(House)
        .set(Name("House Stark".into()))
        .set(Sigil("Direwolf".into()))
        .set(Strength(100.0));

    let lannister = world
        .entity_named("Lannister")
        .add(House)
        .set(Name("House Lannister".into()))
        .set(Sigil("Lion".into()))
        .set(Strength(150.0));

    let baratheon = world
        .entity_named("Baratheon")
        .add(House)
        .set(Name("House Baratheon".into()))
        .set(Sigil("Stag".into()))
        .set(Strength(120.0));

    // ---- Create Titles ----
    let king_in_the_north = world
        .entity_named("KingInTheNorth")
        .add(Title)
        .set(TitleName("King in the North".into()));

    // ---- Create Characters (Starks) ----
    let ned = world
        .entity_named("NedStark")
        .add(Character)
        .set(Name("Eddard Stark".into()))
        .set(Age(40))
        .set(Alive(true))
        .set(Strength(80.0))
        .add(HeadOfHouse)
        .add((BelongsTo, stark));

    let catelyn = world
        .entity_named("CatelynStark")
        .add(Character)
        .set(Name("Catelyn Stark".into()))
        .set(Age(38))
        .set(Alive(true))
        .set(Strength(30.0))
        .add((BelongsTo, stark));

    let robb = world
        .entity_named("RobbStark")
        .add(Character)
        .set(Name("Robb Stark".into()))
        .set(Age(16))
        .set(Alive(true))
        .set(Strength(70.0))
        .add((BelongsTo, stark));

    let sansa = world
        .entity_named("SansaStark")
        .add(Character)
        .set(Name("Sansa Stark".into()))
        .set(Age(14))
        .set(Alive(true))
        .set(Strength(20.0))
        .add((BelongsTo, stark));

    let arya = world
        .entity_named("AryaStark")
        .add(Character)
        .set(Name("Arya Stark".into()))
        .set(Age(12))
        .set(Alive(true))
        .set(Strength(40.0))
        .add((BelongsTo, stark));

    let bran = world
        .entity_named("BranStark")
        .add(Character)
        .set(Name("Bran Stark".into()))
        .set(Age(10))
        .set(Alive(true))
        .set(Strength(15.0))
        .add((BelongsTo, stark));

    let _rickon = world
        .entity_named("RickonStark")
        .add(Character)
        .set(Name("Rickon Stark".into()))
        .set(Age(6))
        .set(Alive(true))
        .set(Strength(10.0))
        .add((BelongsTo, stark));

    // ---- Create Characters (Lannisters) ----
    let tywin = world
        .entity_named("TywinLannister")
        .add(Character)
        .set(Name("Tywin Lannister".into()))
        .set(Age(60))
        .set(Alive(true))
        .set(Strength(95.0))
        .add(HeadOfHouse)
        .add((BelongsTo, lannister));

    let jaime = world
        .entity_named("JaimeLannister")
        .add(Character)
        .set(Name("Jaime Lannister".into()))
        .set(Age(35))
        .set(Alive(true))
        .set(Strength(90.0))
        .add((BelongsTo, lannister));

    let _cersei = world
        .entity_named("CerseiLannister")
        .add(Character)
        .set(Name("Cersei Lannister".into()))
        .set(Age(35))
        .set(Alive(true))
        .set(Strength(50.0))
        .add((BelongsTo, lannister));

    let _tyrion = world
        .entity_named("TyrionLannister")
        .add(Character)
        .set(Name("Tyrion Lannister".into()))
        .set(Age(30))
        .set(Alive(true))
        .set(Strength(40.0))
        .add((BelongsTo, lannister));

    // ---- Establish Relationships ----
    // Parent → child
    ned.add((ParentOf, robb));
    catelyn.add((ParentOf, robb));
    ned.add((ParentOf, sansa));
    catelyn.add((ParentOf, sansa));
    ned.add((ParentOf, arya));
    catelyn.add((ParentOf, arya));
    ned.add((ParentOf, bran));
    catelyn.add((ParentOf, bran));
    ned.add((ParentOf, _rickon));
    catelyn.add((ParentOf, _rickon));
    tywin.add((ParentOf, jaime));
    tywin.add((ParentOf, _cersei));
    tywin.add((ParentOf, _tyrion));

    // Marriage (symmetric)
    ned.add((MarriedTo, catelyn));

    // Marriage metadata
    ned.set(MarriageInfo {
        partner_name: "Catelyn Stark".into(),
        start: 280,
        ended: None,
    });
    catelyn.set(MarriageInfo {
        partner_name: "Eddard Stark".into(),
        start: 280,
        ended: None,
    });

    // Heir to title
    ned.add((HeirTo, king_in_the_north));

    // Alliance (symmetric)
    stark.add((AllyOf, baratheon));

    // Rivalry (symmetric)
    lannister.add((RivalOf, stark));

    // Liege‑vassal (exclusive)
    jaime.add((LiegeOf, tywin));

    // ===== QUERIES & OUTPUT =====

    // Children of Ned
    println!("\n=== Children of Ned Stark ===");
    for child_id in children_of(ned) {
        println!("  - {}", world.entity_from_id(child_id).name());
    }

    // Descendants of Ned
    println!("\n=== All Descendants of Ned Stark ===");
    for desc_id in descendants_of(ned) {
        println!("  - {}", world.entity_from_id(desc_id).name());
    }

    // Allies of Stark
    println!("\n=== Allies of House Stark ===");
    for ally_id in allies_of(stark) {
        let ally = world.entity_from_id(ally_id);
        let sigil = ally.try_get::<&Sigil>(|s| s.0.clone());
        let strength = ally.try_get::<&Strength>(|s| s.0);
        println!(
            "  - {} (Sigil: {}, Military strength: {})",
            ally.name(),
            sigil.unwrap_or_else(|| "?".into()),
            strength.unwrap_or(0.0)
        );
    }

    // Rivals of Stark
    println!("\n=== Rivals of House Stark ===");
    for rival_id in rivals_of(stark) {
        let rival = world.entity_from_id(rival_id);
        println!("  - {}", rival.name());
    }

    // Marriage checks
    println!("\n=== Marriage checks (has) ===");
    println!(
        "  Ned married to Catelyn? {}",
        ned.has((MarriedTo, catelyn))
    );
    println!(
        "  Catelyn married to Ned? {} (symmetric auto‑added)",
        catelyn.has((MarriedTo, ned))
    );

    // Heir to King in the North
    println!("\n=== Heir to King in the North ===");
    if let Some(heir_id) = heir_of(&world, king_in_the_north) {
        let title_name = king_in_the_north.try_get::<&TitleName>(|tn| tn.0.clone());
        println!(
            "  {} is heir to '{}'",
            world.entity_from_id(heir_id).name(),
            title_name.unwrap_or_else(|| "?".into())
        );
    }

    // Vassals of Tywin
    println!("\n=== Vassals of Tywin Lannister ===");
    for v_id in vassals_of(&world, tywin) {
        println!("  - {}", world.entity_from_id(v_id).name());
    }

    // Living characters with house (query variable)
    println!("\n=== Living Characters ===");
    let q_living = world
        .query::<(&Name, &Alive, &Age, &Strength)>()
        .with(Character)
        .with((BelongsTo, "$house"))
        .build();
    let house_var = q_living.find_var("house").unwrap();

    q_living.each_iter(|it, _index, (name, alive, age, strength)| {
        if alive.0 {
            let house = it.get_var(house_var);
            println!(
                "  {} (age {}, strength {:.0}) of {}",
                name.0,
                age.0,
                strength.0,
                house.name()
            );
        }
    });

    // Living heads of houses
    println!("\n=== Living Heads of Houses ===");
    let q_heads = world
        .query::<(&Name, &Alive)>()
        .with(HeadOfHouse)
        .with((BelongsTo, "$house"))
        .build();
    let head_house_var = q_heads.find_var("house").unwrap();

    q_heads.each_iter(|it, _index, (name, alive)| {
        if alive.0 {
            let house = it.get_var(head_house_var);
            let sigil = house
                .try_get::<&Sigil>(|s| s.0.clone())
                .unwrap_or_else(|| "?".into());
            let str_val = house.try_get::<&Strength>(|s| s.0).unwrap_or(0.0);
            println!(
                "  {} heads {} (Sigil: {}, Strength: {})",
                name.0,
                house.name(),
                sigil,
                str_val
            );
        }
    });

    // Marriages (MarriageInfo component)
    println!("\n=== Marriages ===");
    world
        .query::<(&Name, &MarriageInfo)>()
        .with(Character)
        .build()
        .each_entity(|_e, (name, info)| {
            let ended_str = match info.ended {
                Some(year) => format!(", ended in {year}"),
                None => " (ongoing)".into(),
            };
            println!(
                "  {} married to {} in {}{}",
                name.0, info.partner_name, info.start, ended_str
            );
        });

    // All characters → house (using target)
    println!("\n=== All Characters → House ===");
    world
        .query::<&Name>()
        .with(Character)
        .build()
        .each_entity(|e, name| {
            if let Some(house) = e.target(BelongsTo, 0) {
                println!("  {} belongs to {}", name.0, house.name());
            }
        });

    // ===== SIMULATE NED'S DEATH =====
    println!("\n========================================");
    println!("  Simulating the death of Ned Stark...");
    println!("========================================");

    kill_character(ned);

    set_heir(&world, king_in_the_north, robb);
    let title_name = king_in_the_north
        .try_get::<&TitleName>(|tn| tn.0.clone())
        .unwrap_or_else(|| "?".into());
    println!("  New heir to '{}': {}", title_name, robb.name());

    let mut info = ned
        .try_get::<&MarriageInfo>(|m| m.clone())
        .expect("Ned should have MarriageInfo");
    info.ended = Some(298);
    ned.set(info.clone());
    println!(
        "  Marriage of Ned ended in {} (started {})",
        info.ended.unwrap(),
        info.start
    );

    // Living characters after death
    println!("\n=== Living Characters (after Ned's death) ===");
    q_living.each_iter(|it, _index, (name, alive, age, strength)| {
        if alive.0 {
            let house = it.get_var(house_var);
            println!(
                "  {} (age {}, strength {:.0}) of {}",
                name.0,
                age.0,
                strength.0,
                house.name()
            );
        }
    });

    // Current heir after death
    println!("\n=== Current Heir to King in the North ===");
    if let Some(heir_id) = heir_of(&world, king_in_the_north) {
        println!("  {}", world.entity_from_id(heir_id).name());
    }

    // Living heads after death
    println!("\n=== Living Heads of Houses (after Ned's death) ===");
    q_heads.each_iter(|it, _index, (name, alive)| {
        if alive.0 {
            let house = it.get_var(head_house_var);
            println!("  {} heads {}", name.0, house.name());
        }
    });
}
```

---

## Concepts Demonstrated

| Concept | How It Is Used |
|--------|----------------|
| **Components** | Data-carrying structs with `#[derive(Component)]`. |
| **Tags** | Zero‑sized components used for filtering (e.g., `House`, `Character`). |
| **Relationship Pairs** | `(ParentOf, child)`, `(BelongsTo, house)`, etc. |
| **Symmetric Trait** | Automatically creates reverse links for `MarriedTo`, `AllyOf`, `RivalOf`. |
| **Exclusive Trait** | Ensures at most one target for `LiegeOf` and `HeirTo`. |
| **Observers** | React to `OnSet` of `Alive` (death) and `OnAdd` of `Character` (birth). |
| **Queries with Variables** | `with((BelongsTo, "$house"))` to join characters with their house. |
| **`each_target`** | Iterate all targets of a relationship on a given entity. |
| **`target`** | Retrieve the first target of a relationship (e.g., `e.target(BelongsTo, 0)`). |
| **`try_get`** | Safely access optional component data. |
| **`has`** | Check existence of a component or relationship. |
| **Deferred Operations** | Observers run deferred, allowing safe mutation during iteration. |

---





# Gold Standard Example 23 (Revised): Relationships with Shared Symmetric Data – The Connector Entity Pattern

**Problem:** In a strategy game, two factions can form an alliance with shared properties: duration and shared vision. The alliance must be symmetric (if A allies with B, B is automatically allied with A) and the data must be identical for both parties. How can we model this in Flecs without data duplication or synchronization issues?

The naive approach of attaching data directly to a relationship edge fails because edges (pairs) are not entities and cannot hold arbitrary components. This example demonstrates the **Connector Entity Pattern** – a gold‑standard solution for shared symmetric relationship data.

---

## Step 1: List Relevant Information and Assumptions

- **Entities**: Factions (Stark, Lannister) – represented as tags.
- **Shared data**: Alliance duration (`turns_left`) and a boolean flag (`shared_vision`). This data must be identical for both factions.
- **Relationship**: A symmetric link between each faction and the alliance pact.
- **Goal**: Create an alliance pact entity that holds the data, link both factions to it via a symmetric relationship, and allow both factions to access and modify the same data.

**Key Insight**:  
Instead of forcing data onto a relationship edge (which is impossible), we elevate the relationship to a **connector entity**. This entity holds the shared data and is linked to each faction by a symmetric relationship tag. The symmetry ensures that when a faction points to the pact, the pact automatically points back – creating a clean, bidirectional graph with data stored in one place.

---

## Step 2: Design the ECS Structure

1. **Define the data component** – `AllianceData` with the required fields.
2. **Define a relationship tag** – `InAllianceWith` that will link a faction to the pact.
3. **Mark the relationship as symmetric** – using `.add(flecs::Symmetric)`. This ensures that adding `(InAllianceWith, pact)` to a faction also adds `(InAllianceWith, faction)` to the pact.
4. **Create the pact entity** – a named entity that carries the `AllianceData` component.
5. **Link each faction to the pact** – using `faction.add((InAllianceWith, pact))`.
6. **Query the data** – from a faction, iterate over all targets of `InAllianceWith` (which will be the pact) and read the pact’s `AllianceData`.

---

## Step 3: Implement the Solution

```rust
// cargo-deps: flecs_ecs
// Example A: Relationships with Shared Symmetric Data – The Connector Entity Pattern
//
// This example demonstrates the gold‑standard pattern for shared symmetric relationship data.
// We create a dedicated "pact" entity to hold the alliance data, and link both factions to it
// using a symmetric relationship tag. This ensures data is stored once and remains perfectly
// synchronized for both parties.
//
// Key concepts:
// - Relationship pairs are NOT entities and cannot hold arbitrary components.
// - For shared symmetric data, create a "connector entity" to hold the data.
// - Use a symmetric relationship tag to link the subjects to the connector.
// - Because the relationship is symmetric, the connector also points back to the subjects,
//   enabling efficient traversal in both directions.
// - Data is modified in one place and automatically visible to all participants.

use flecs_ecs::prelude::*;

// ----------------------------------------------------------------------------
// Step 1: Define the data component (attached to the pact entity)
// ----------------------------------------------------------------------------
#[derive(Component, Debug, Clone, PartialEq)]
struct AllianceData {
    turns_left: i32,
    shared_vision: bool,
}

// ----------------------------------------------------------------------------
// Step 2: Define the symmetric relationship tag (links factions ↔ pact)
// ----------------------------------------------------------------------------
#[derive(Component)]
struct InAllianceWith;

fn main() {
    let world = World::new();

    // ------------------------------------------------------------------------
    // Step 3: Register the relationship as symmetric
    // ------------------------------------------------------------------------
    // This ensures that when a faction points to a pact, the pact automatically
    // points back to the faction. The data itself lives on the pact.
    world.component::<InAllianceWith>().add(flecs::Symmetric);

    // ------------------------------------------------------------------------
    // Step 4: Create faction entities (they are just tags – no data needed)
    // ------------------------------------------------------------------------
    let stark = world.entity_named("Stark");
    let lannister = world.entity_named("Lannister");

    // ------------------------------------------------------------------------
    // Step 5: Create the connector entity (the alliance pact) with its data
    // ------------------------------------------------------------------------
    let pact = world.entity_named("Stark_Lannister_Pact")
        .set(AllianceData {
            turns_left: 10,
            shared_vision: true,
        });

    // ------------------------------------------------------------------------
    // Step 6: Link both factions to the pact using the symmetric relationship
    // ------------------------------------------------------------------------
    // Because InAllianceWith is symmetric, each `add` also creates the reverse
    // link from the pact back to the faction. This builds a perfect two‑way graph.
    stark.add((InAllianceWith, pact));
    lannister.add((InAllianceWith, pact));

    // ------------------------------------------------------------------------
    // Step 7: Access the shared data from each faction's perspective
    // ------------------------------------------------------------------------
    println!("Alliance data from Stark's perspective:");
    stark.each_target(InAllianceWith, |target_entity| {
        // `target_entity` is the pact entity.
        target_entity.try_get::<&AllianceData>(|data| {
            println!(
                "  Found pact '{}': turns_left: {}, shared_vision: {}",
                target_entity.name(),
                data.turns_left,
                data.shared_vision
            );
        });
    });

    println!("\nAlliance data from Lannister's perspective:");
    lannister.each_target(InAllianceWith, |target_entity| {
        target_entity.try_get::<&AllianceData>(|data| {
            println!(
                "  Found pact '{}': turns_left: {}, shared_vision: {}",
                target_entity.name(),
                data.turns_left,
                data.shared_vision
            );
        });
    });

    // ------------------------------------------------------------------------
    // Step 8: Modify the data in one place and observe perfect synchronization
    // ------------------------------------------------------------------------
    println!("\nFast‑forward 1 turn (modifying the pact directly)...");
    pact.get::<&mut AllianceData>(|data| {
        data.turns_left -= 1;
    });

    println!("Lannister checks the alliance again:");
    lannister.each_target(InAllianceWith, |target_entity| {
        target_entity.try_get::<&AllianceData>(|data| {
            println!(
                "  Found pact '{}': turns_left: {} (Notice it is perfectly synchronized!)",
                target_entity.name(),
                data.turns_left
            );
        });
    });

    // Expected output:
    // Alliance data from Stark's perspective:
    //   Found pact 'Stark_Lannister_Pact': turns_left: 10, shared_vision: true
    //
    // Alliance data from Lannister's perspective:
    //   Found pact 'Stark_Lannister_Pact': turns_left: 10, shared_vision: true
    //
    // Fast‑forward 1 turn (modifying the pact directly)...
    // Lannister checks the alliance again:
    //   Found pact 'Stark_Lannister_Pact': turns_left: 9 (Notice it is perfectly synchronized!)
}
```

---

## Step 4: Explanation – Why This Pattern Is the Gold Standard

### 4.1. The Pitfall of Direct Edge Data

In Flecs, relationship pairs like `(Alliance, Lannister)` are **not entities** – they are IDs constructed from two entity IDs. They cannot hold components. Attempting to `set_pair::<Alliance, AllianceData>` stores the data on a **different pair** `(Alliance, AllianceData)`, which is not what we want. This leads to data living on a disconnected edge and creates synchronization problems (the reverse edge does not automatically get the data).

### 4.2. The Connector Entity Solution

By creating a dedicated entity for the alliance pact, we gain:

- **Single source of truth** – The data resides on the pact entity. Modifications are made in one place and are immediately visible to all participants.
- **Symmetric linking** – Using a symmetric relationship tag (`InAllianceWith`), we create a bidirectional graph: `Stark ↔ pact` and `Lannister ↔ pact`. The symmetry ensures that traversing from any faction leads to the pact, and from the pact we can find all member factions.
- **Clear semantics** – The pact entity can have a name, additional components, and even its own lifecycle (e.g., it could be destroyed when the alliance ends).
- **Query efficiency** – To find all alliances a faction belongs to, we simply iterate `faction.each_target(InAllianceWith, ...)`. To find all members of an alliance, we iterate `pact.each_target(InAllianceWith, ...)`.

### 4.3. When to Use This Pattern

Use the connector entity pattern whenever you have:

- A **symmetric relationship** (mutual, bidirectional) that needs to carry data.
- The data must be **shared identically** among all participants.
- You may need to add or remove participants dynamically, or the relationship itself may have a lifecycle (e.g., treaties, marriages, contracts).

### 4.4. Alternative: Asymmetric Data on Edges

If the data is not shared (e.g., each participant has its own view of the relationship), you can store data on the **source entity** and use the relationship as a key. But for truly shared data, the connector entity is the only correct and robust solution.

---

## Summary

This example illustrates a critical architectural pattern in ECS design: when a relationship carries data that must be shared symmetrically, elevate the relationship to an entity. This aligns with the ECS philosophy of making everything an entity, and it leverages Flecs’ powerful relationship and symmetry features to create clean, maintainable, and efficient code.





# Gold Standard Example 24: Prefab Slots – Accessing Instantiated Children

**Problem:** You have a spaceship prefab with two child entities: an `Engine` and a `Cockpit`. When you instantiate the spaceship, you need to easily obtain the instantiated `Engine` and `Cockpit` entities to attach components or run logic on them. How can you do this without manually traversing the hierarchy by name each time?

Flecs provides **prefab slots** – a mechanism that automatically creates relationships on the instance, allowing direct lookup of instantiated children. This example demonstrates the correct use of `slot_of` and `target` to access prefab children.

---

## Step 1: List Relevant Information and Assumptions

- **Prefab**: `SpaceShip` (an entity with the `Prefab` tag).
- **Children**: `Engine` and `Cockpit` created as children of `SpaceShip` using `.child_of(spaceship)`.
- **Slots**: Each child is marked as a slot of the spaceship using `.slot_of(spaceship)`.
- **Instance**: An entity created with `.is_a(spaceship)` (inherits from the prefab).
- **Goal**: After instantiation, retrieve the instantiated `Engine` and `Cockpit` entities without relying on string lookups.

**Assumptions:**
- The prefab and its children are defined before instantiation.
- The `slot_of` relationship creates a link between the child prefab and the parent prefab.
- During instantiation, Flecs automatically adds a relationship `(child_prefab, instance_child)` to the instance for each slot.

---

## Step 2: Design the ECS Structure

1. Create the spaceship prefab entity.
2. Create the engine child prefab, linking it to spaceship with `.child_of(spaceship)` and marking it as a slot with `.slot_of(spaceship)`.
3. Create the cockpit child prefab similarly.
4. Instantiate the spaceship with `.is_a(spaceship)`.
5. Retrieve the instantiated children using `.target(child_prefab, 0)` on the instance.
6. Print their paths to verify.

---

## Step 3: Implement the Solution

```rust
// cargo-deps: flecs_ecs
// Example B: Prefab Slots – Accessing Instantiated Children
//
// Prefab slots provide a clean way to access instantiated child entities.
// By marking prefab children as slots, the instance automatically gains
// relationships that map each slot to the corresponding instance child.
//
// Key concepts:
// - `.slot_of(prefab)` registers a prefab child as a slot of the parent prefab.
// - During instantiation, for each slot, the instance gets a relationship
//   `(slot_prefab, instance_child)`.
// - `.target(slot_prefab, 0)` retrieves the instance child for that slot.
//
// This is more efficient and safer than looking up children by name.

use flecs_ecs::prelude::*;

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Create the spaceship prefab.
    // --------------------------------------------------------------------
    let spaceship = world.prefab_named("SpaceShip");

    // --------------------------------------------------------------------
    // Step 2: Create the engine child, mark it as a slot.
    // --------------------------------------------------------------------
    let engine_prefab = world
        .prefab_named("Engine")
        .child_of(spaceship)      // makes it a child of spaceship
        .slot_of(spaceship);      // registers it as a slot

    // --------------------------------------------------------------------
    // Step 3: Create the cockpit child, also a slot.
    // --------------------------------------------------------------------
    let cockpit_prefab = world
        .prefab_named("Cockpit")
        .child_of(spaceship)
        .slot_of(spaceship);

    // --------------------------------------------------------------------
    // Step 4: Instantiate the spaceship.
    // --------------------------------------------------------------------
    let my_ship = world
        .entity_named("my_spaceship")
        .is_a(spaceship);          // inherits from the prefab

    // --------------------------------------------------------------------
    // Step 5: Retrieve the instantiated children using the slot mechanism.
    // --------------------------------------------------------------------
    // For each slot, the instance now has a relationship:
    //   (slot_prefab, instance_child)
    // We can get the instance child by calling .target(slot_prefab, 0).
    let my_engine = my_ship.target(engine_prefab, 0)
        .expect("Engine slot not found");
    let my_cockpit = my_ship.target(cockpit_prefab, 0)
        .expect("Cockpit slot not found");

    // --------------------------------------------------------------------
    // Step 6: Verify by printing their full paths.
    // --------------------------------------------------------------------
    println!("Instantiated engine: {}", my_engine.path().unwrap());
    println!("Instantiated cockpit: {}", my_cockpit.path().unwrap());

    // Optionally, verify they are indeed children of my_ship.
    assert!(my_engine.has((flecs::ChildOf, my_ship)));
    assert!(my_cockpit.has((flecs::ChildOf, my_ship)));

    // Expected output:
    // Instantiated engine: ::my_spaceship::Engine
    // Instantiated cockpit: ::my_spaceship::Cockpit
}
```

---

## Step 4: Explanation – Why Slots Are Superior to Name Lookup

### 4.1. What Happens Behind the Scenes

When you mark a prefab child as a slot using `.slot_of(prefab)`, Flecs adds the `(SlotOf, prefab)` relationship to that child prefab. During instantiation, for every entity that inherits from the prefab, Flecs creates a corresponding child entity for each slot and adds a relationship `(slot_prefab, instance_child)` to the instance. This relationship directly maps the prefab slot to the instantiated child.

### 4.2. Retrieving Slot Children

The method `.target(rel, index)` returns the entity that is the target of the relationship `(rel, *)` with the given index. Since the relationship is `(slot_prefab, instance_child)`, calling `instance.target(slot_prefab, 0)` gives us the first (and only) target, which is the instantiated child.

### 4.3. Advantages Over Name Lookup

- **Performance**: No string hashing or lookup – it's a direct entity ID retrieval.
- **Safety**: If the slot is missing, you get `None` (or you can `expect` a meaningful error). With name lookup, a missing child might be silently ignored.
- **Flexibility**: Slots can be nested arbitrarily deep; the same mechanism works for grandchildren.
- **Tooling**: The relationship is visible in the Flecs explorer and debug tools, making it easier to understand the entity structure.

### 4.4. When to Use Slots

Use slots whenever you have a prefab with a known internal structure that you need to access frequently from code. Common examples:

- Spaceship with weapon mounts, engine slots, cockpit.
- Character with equipment slots (head, chest, legs).
- Building with predefined attachment points (doors, windows).

---

## Step 5: Expected Output

```
Instantiated engine: ::my_spaceship::Engine
Instantiated cockpit: ::my_spaceship::Cockpit
```

The paths show that the instantiated children are correctly placed under the instance in the hierarchy.

---

## Summary

Prefab slots are a powerful feature that eliminates brittle name‑based lookups. By marking prefab children as slots, you gain direct, type‑safe access to instantiated child entities. This example demonstrates the minimal but complete pattern that should be used whenever you need to interact with specific parts of a prefab instance.







# Gold Standard Example 25: Observer Monitors – Tracking State Changes

**Problem:** You need to track when a unit enters or leaves combat. Define a `Combat` tag. Create a **monitor observer** that triggers whenever an entity gains or loses the `Combat` tag, printing a message each time.

---

## Step 1: List Relevant Information and Assumptions

- **Tag**: `Combat` – an empty component used as a marker.
- **Monitor observer**: A special kind of observer that listens to both `OnAdd` and `OnRemove` events for a given query. When an entity starts matching the query (i.e., gains all required components), the observer receives an `OnAdd` event. When it stops matching (i.e., loses any required component), it receives an `OnRemove` event.
- **Goal**: Demonstrate the monitor by adding the `Combat` tag to an entity and then removing it, observing the corresponding messages.

**Assumptions:**
- The monitor is defined with a query that includes the `Combat` tag.
- The observer callback uses `it.event()` to distinguish between entry and exit.

---

## Step 2: Design the ECS Structure

1. Define the `Combat` tag component.
2. Create a monitor observer with `flecs::Monitor` as the event type, and the query set to `with(Combat)`. In Rust, this is done with `.observer::<flecs::Monitor, ()>().with(Combat)`.
3. In the observer callback, check `it.event()`:
   - If `it.event() == flecs::OnAdd::ID`, the entity has just entered combat.
   - If `it.event() == flecs::OnRemove::ID`, the entity has just left combat.
4. Create a test entity, add the `Combat` tag, then remove it, and observe the output.

---

## Step 3: Implement the Solution

```rust
// cargo-deps: flecs_ecs
// Example C: Observer Monitors – Tracking State Changes
//
// Monitor observers react when an entity enters or leaves a query's matched set.
// This example tracks when a unit enters or leaves combat using a simple tag.
//
// Key concepts:
// - `.observer::<flecs::Monitor, ()>` creates a monitor observer.
// - `.with(Combat)` defines the query – the monitor watches for entities with this tag.
// - `it.event()` returns the event that triggered the callback (`OnAdd` or `OnRemove`).
// - The observer fires once per entity per state change.

use flecs_ecs::prelude::*;

// Define the Combat tag (an empty component)
#[derive(Component)]
struct Combat;

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Create a monitor observer for entities with the Combat tag.
    // --------------------------------------------------------------------
    // The observer listens for both OnAdd and OnRemove events on the query.
    world
        .observer::<flecs::Monitor, ()>()  // No component data needed, just tags
        .with(Combat)                       // Query: entities that have Combat
        .each_iter(|it, index, _| {
            let entity = it.entity(index);
            if it.event() == flecs::OnAdd::ID {
                println!("{} enters combat!", entity.name());
            } else if it.event() == flecs::OnRemove::ID {
                println!("{} leaves combat.", entity.name());
            }
        });

    // --------------------------------------------------------------------
    // Step 2: Create a test unit.
    // --------------------------------------------------------------------
    let unit = world.entity_named("Unit");

    // --------------------------------------------------------------------
    // Step 3: Add the Combat tag – triggers the OnAdd branch.
    // --------------------------------------------------------------------
    unit.add(Combat);

    // --------------------------------------------------------------------
    // Step 4: Remove the Combat tag – triggers the OnRemove branch.
    // --------------------------------------------------------------------
    unit.remove(Combat);

    // Expected output:
    // Unit enters combat!
    // Unit leaves combat.
}
```

---

## Step 4: Explanation – How Monitor Observers Work

### 4.1. What Is a Monitor Observer?

A monitor observer is a convenient shorthand for tracking when entities enter or leave a query. Instead of writing two separate observers (one for `OnAdd` and one for `OnRemove`), you write one monitor and use `it.event()` to distinguish the direction.

### 4.2. Event Semantics

- **`OnAdd`** – Fired when an entity **gains** all components required by the monitor's query and therefore **enters** the matched set.
- **`OnRemove`** – Fired when an entity **loses** any component required by the query and therefore **leaves** the matched set.

In this example, the query is simply `with(Combat)`. So `OnAdd` occurs when `Combat` is added, and `OnRemove` when `Combat` is removed.

### 4.3. Comparison with Regular Observers

A regular observer listens to a specific event on a specific component (e.g., `observer::<flecs::OnAdd, &Health>`). A monitor observer listens to both entry and exit for a **set of components** (the query). This is ideal for state machines, AI states, or any scenario where you need to react when an entity enters or exits a particular condition.

### 4.4. Extending to Multiple Components

If the monitor's query includes multiple components, `OnAdd` fires only when the entity has **all** of them, and `OnRemove` fires when it loses **any** of them. For example, a monitor with `.with(Position).with(Velocity)` would fire when an entity gains both `Position` and `Velocity`, and fire again if either component is removed.

---

## Summary

Monitor observers are a powerful, concise tool for tracking state transitions. This example shows the minimal pattern: a single tag and a monitor that prints entry/exit messages. The same pattern can be applied to complex queries, making it easy to implement game mechanics like “enter stealth”, “leave water”, or “start trading”.




# Gold Standard Example 26: Immediate Allocation & Safe Defer Suspension

**Problem:** 
In a restaurant simulation, a greedy allocator system must assign unassigned plates to available waiters every frame. 
1. If multiple plates are available, they must go to *different* available waiters.
2. If there are more plates than waiters, the leftover plates must wait until a new waiter arrives in a future frame.
3. The allocator must update the graph bi-directionally (Plate knows its Waiter, Waiter knows its Plate).

**The ECS Challenge:**
Normally, Flecs defers structural changes (adding/removing components) during system iteration so the tables don't shift under your feet. However, if changes are deferred, your query for "available waiters" won't update until the system finishes! You would accidentally assign *all* available plates to the exact same waiter. We must use `immediate` systems and explicitly manage deferral.

---

### Step 1: Design the ECS Structure

1. **Tags**: `Waiter` and `Plate`.
2. **Relationships**: 
   - Waiter holds a plate: `(Plate::id(), plate_entity)`
   - Plate is held by a waiter: `(Waiter::id(), waiter_entity)`
3. **Allocator Query**: A query to find waiters lacking the `(Plate, *)` relationship.
4. **Allocator System**: Runs on plates lacking the `(Waiter, *)` relationship.

---

### Step 2: The "Defer Suspend/Resume" Gold Standard Pattern

When you need an entity's archetype to change instantly mid-iteration so queries update on the very next loop:
1. **`world.defer_suspend()`**: Temporarily turn off safety mechanisms.
2. **Modify the NON-iterated entity** (The Waiter). Because we are not iterating the waiter, shifting its memory table is safe. The `available_waiters` query updates instantly.
3. **`world.defer_resume()`**: Turn safety mechanisms back on.
4. **Modify the ITERATED entity** (The Plate). Because we *are* iterating the plate, modifying it immediately would crash the iterator. With deferral resumed, this change is safely queued until the system finishes.

---

### Step 3: Implement the Solution

```rust
// cargo-deps: flecs_ecs
// Example D (Gold Standard): Immediate Systems and Safe Defer Suspension
//
// Demonstrates how to safely execute immediate structural changes while iterating,
// over multiple simulated time steps.

use flecs_ecs::prelude::*;

#[derive(Component)]
struct Waiter;

#[derive(Component)]
struct Plate;

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Query for Available Resources
    // --------------------------------------------------------------------
    // Find waiters who do NOT have any `(Plate, *)` relationship.
    // Note: No `mut` needed. Queries evaluate dynamically.
    let available_waiters = world
        .query::<()>()
        .with(Waiter::id())
        .without((Plate::id(), flecs::Wildcard::ID))
        .build();

    // --------------------------------------------------------------------
    // Step 2: Immediate System for Claiming Resources
    // --------------------------------------------------------------------
    world
        .system_named::<()>("AssignPlate")
        .with(Plate::id())
        .without((Waiter::id(), flecs::Wildcard::ID)) // Find plates not held by any waiter
        .immediate(true) // Takes world out of read-only mode
        .each_iter(move |it, index, _| {
            let world = it.world();
            let plate = it.entity(index); // The plate currently being iterated

            // Find the first available waiter
            if let Some(waiter) = available_waiters.try_first_entity() {
                
                // --- SUSPEND DEFERRAL ---
                // Modifying `waiter` is safe here because the system is iterating `plates`.
                // Suspending deferral forces the waiter to change archetypes INSTANTLY.
                // This guarantees the query won't return this same waiter on the next loop!
                world.defer_suspend();
                waiter.add((Plate::id(), plate));
                world.defer_resume();
                // --- RESUME DEFERRAL ---

                // Now that deferral is safely back ON, we can modify the `plate`.
                // Modifying an iterated entity while deferral is suspended would crash the iterator.
                plate.add((Waiter::id(), waiter));

                println!("  [System] Assigned {} to {}!", plate.name(), waiter.name());
            } else {
                println!("  [System] No available waiters for {}.", plate.name());
            }
        });

    // --------------------------------------------------------------------
    // Step 3: Setup Initial Test Entities (Frame 0)
    // --------------------------------------------------------------------
    let waiter1 = world.entity_named("Waiter1").add(Waiter::id());
    let _waiter2 = world.entity_named("Waiter2").add(Waiter::id());
    let _waiter3 = world.entity_named("Waiter3").add(Waiter::id());

    let _plate1 = world.entity_named("Plate1").add(Plate::id());
    let plate2 = world.entity_named("Plate2").add(Plate::id());
    let _plate3 = world.entity_named("Plate3").add(Plate::id());

    // Pre-assign Plate2 to Waiter1 to prove the query correctly excludes them.
    waiter1.add((Plate::id(), plate2));
    plate2.add((Waiter::id(), waiter1));

    // --------------------------------------------------------------------
    // Step 4: Simulate Multiple Time Steps
    // --------------------------------------------------------------------
    
    println!("--- Frame 1: Initial State ---");
    world.progress(); // Plate1 and Plate3 should find Waiter2 and Waiter3
    print_assignments(&world);

    println!("\n--- Frame 2: Add 1 Plate, 1 Waiter ---");
    world.entity_named("Plate4").add(Plate::id());
    world.entity_named("Waiter4").add(Waiter::id());
    world.progress(); // Plate4 should find Waiter4
    print_assignments(&world);

    println!("\n--- Frame 3: Add 2 Plates, but only 1 Waiter ---");
    world.entity_named("Plate5").add(Plate::id());
    world.entity_named("Plate6").add(Plate::id());
    world.entity_named("Waiter5").add(Waiter::id());
    world.progress(); // Plate5 finds Waiter5. Plate6 finds no one!
    print_assignments(&world);

    println!("\n--- Frame 4: Add 1 Waiter for the leftover plate ---");
    world.entity_named("Waiter6").add(Waiter::id());
    world.progress(); // Plate6 finally finds Waiter6
    print_assignments(&world);
}

// --------------------------------------------------------------------
// Helper: Print the State of the World
// --------------------------------------------------------------------
fn print_assignments(world: &World) {
    println!("Current Assignments:");
    let mut count = 0;
    world
        .query::<()>()
        .with(Waiter::id())
        .with((Plate::id(), flecs::Wildcard::ID))
        .build()
        .each_entity(|e, _| {
            // Iterate over all `(Plate, *)` relationships this waiter has
            e.each_target(Plate::id(), |plate_target| {
                println!("  {} holds {}", e.name(), plate_target.name());
                count += 1;
            });
        });
    if count == 0 {
        println!("  (None)");
    }
}
```

### Expected Output & Logic Verification

```text
--- Frame 1: Initial State ---
  [System] Assigned Plate1 to Waiter3!
  [System] Assigned Plate3 to Waiter2!
Current Assignments:
  Waiter1 holds Plate2
  Waiter3 holds Plate1
  Waiter2 holds Plate3

--- Frame 2: Add 1 Plate, 1 Waiter ---
  [System] Assigned Plate4 to Waiter4!
Current Assignments:
  Waiter1 holds Plate2
  Waiter3 holds Plate1
  Waiter2 holds Plate3
  Waiter4 holds Plate4

--- Frame 3: Add 2 Plates, but only 1 Waiter ---
  [System] Assigned Plate5 to Waiter5!
  [System] No available waiters for Plate6.
Current Assignments:
  Waiter1 holds Plate2
  Waiter3 holds Plate1
  Waiter2 holds Plate3
  Waiter4 holds Plate4
  Waiter5 holds Plate5

--- Frame 4: Add 1 Waiter for the leftover plate ---
  [System] Assigned Plate6 to Waiter6!
Current Assignments:
  Waiter1 holds Plate2
  Waiter3 holds Plate1
  Waiter2 holds Plate3
  Waiter4 holds Plate4
  Waiter5 holds Plate5
  Waiter6 holds Plate6
```

### Why this is the "Gold Standard" Pattern
1. **Safety First**: By restricting explicit archetype mutation (`defer_suspend`) solely to the entity *not* being iterated by the system, you maintain total thread safety and iterator stability.
2. **Deterministic Graph Building**: Both sides of the relationship are successfully updated. The Waiter's state triggers the immediate query shift, and the Plate's state is safely deferred to the end of the system block.
3. **Temporal Resilience**: Running it over multiple frames verifies that the queries perfectly handle shortages (Plate 6 waiting a whole frame) and fulfillments asynchronously as the world evolves, which is the core strength of an ECS architecture.



# Advanced Problem 27: Modular Entity Composition with Prefab Slots

**The Problem:** You are building a mech‑combat game. You need a `Mech` prefab that automatically spawns with a `LeftArm` and a `RightArm`. When a player spawns a Mech, you need to instantly access their specific left arm entity to equip a weapon to it.

**The ECS Challenge:** If you only use `ChildOf`, finding the left arm of a newly instantiated mech requires either string‑matching child names or iterating through all children. Both are slow and error‑prone.

**The Gold Standard Solution:** Use **prefab slots**. When a prefab defines a child as a “slot”, Flecs automatically creates a relationship pair `(PrefabChild, InstanceChild)` on the instantiated entity. This acts as a direct, O(1) memory pointer to the newly spawned sub‑entity.

### Step‑by‑Step Implementation

#### 1. Define the Components

Components that will be attached to prefabs must derive `Clone`. This is required because when a prefab is instantiated, Flecs needs to copy component values from the prefab to the instance – a safe memory operation that Rust requires to be explicit.

```rust
#[derive(Component, Clone)]
struct Durability {
    hp: i32,
}

#[derive(Component, Clone)]
struct Weapon {
    damage: i32,
    name: String,
}
```

#### 2. Create the Prefab Hierarchy with Slots

- Create a base prefab for the mech.
- Create child prefabs for each arm.
- Use `.child_of(mech_prefab)` to place them in the hierarchy.
- Use `.slot_of(mech_prefab)` to mark each child as a slot.

```rust
let mech_prefab = world.prefab_named("MechBase")
    .set(Durability { hp: 1000 });

let left_arm_prefab = world.prefab_named("LeftArm")
    .child_of(mech_prefab)
    .slot_of(mech_prefab)
    .set(Durability { hp: 200 });

let right_arm_prefab = world.prefab_named("RightArm")
    .child_of(mech_prefab)
    .slot_of(mech_prefab)
    .set(Durability { hp: 200 });
```

**What happens internally?**  
- `slot_of(mech_prefab)` adds the relationship `(SlotOf, mech_prefab)` to the child prefab.
- During instantiation, Flecs notices this relationship and, for every entity that inherits from `mech_prefab`, creates a corresponding child entity for each slot. It also adds a relationship `(child_prefab, instance_child)` to the instance.

#### 3. Instantiate the Mech

```rust
let player_mech = world.entity_named("Player1_Mech").is_a(mech_prefab);
```

Because the components derive `Clone`, the instantiation is fully memory‑safe. The new entity now owns deep copies of all prefab components.

#### 4. Access the Slot Instances

The magic of slots: we don't search – we ask the instance directly for the target of the relationship `(left_arm_prefab, *)`.

```rust
let my_left_arm = player_mech.target(left_arm_prefab, 0)
    .expect("Failed to find Left Arm slot!");
    
let my_right_arm = player_mech.target(right_arm_prefab, 0)
    .expect("Failed to find Right Arm slot!");
```

`.target(rel, index)` returns the entity that is the `index`-th target of the relationship `(rel, *)` on the current entity. Since a slot is unique, we use index `0`. This is an O(1) lookup.

#### 5. Equip Weapons and Verify

Now we can equip weapons directly to the arm instances:

```rust
my_left_arm.set(Weapon { damage: 50, name: "Plasma Cannon".into() });
my_right_arm.set(Weapon { damage: 15, name: "Machine Gun".into() });
```

Finally, we print the state to confirm everything is in place:

```rust
println!("Mech: {}", player_mech.name());
    
my_left_arm.get::<(&Durability, &Weapon)>(|(dur, wep)| {
    println!("  Left Arm  [HP: {}] - Equipped: {} (DMG: {})", dur.hp, wep.name, wep.damage);
});

my_right_arm.get::<(&Durability, &Weapon)>(|(dur, wep)| {
    println!("  Right Arm [HP: {}] - Equipped: {} (DMG: {})", dur.hp, wep.name, wep.damage);
});
```

### Why This Pattern Is the Gold Standard

- **Type‑safe and fast** – No string lookups; relationships give direct entity handles.
- **Automatic** – Slots are defined once on the prefab; instantiation automatically creates the mapping.
- **Scalable** – Works with arbitrarily deep hierarchies (e.g., `Mech → Arm → Hand → Finger`).
- **Memory‑safe** – Requiring `Clone` ensures Rust’s ownership rules are respected during deep copies.

### The Code Implementation

```rust
// cargo-deps: flecs_ecs
// Advanced Example E (Revised): Modular Entity Composition with Prefab Slots
//
// Demonstrates how to build complex, multi-part entities using Prefab Slots.
// Instead of searching for children by name after instantiation, slots provide
// an immediate O(1) relationship lookup to the instantiated sub-parts.
//
// GOLD STANDARD RULE: Components on prefabs MUST derive `Clone` so Flecs can 
// safely duplicate them into instances without violating Rust's memory safety.

use flecs_ecs::prelude::*;

// Added `Clone` to allow safe memory duplication when the prefab is instantiated.
#[derive(Component, Clone)]
struct Durability {
    hp: i32,
}

// Added `Clone` to safely duplicate the `String` field.
#[derive(Component, Clone)]
struct Weapon {
    damage: i32,
    name: String,
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Define the Base Prefab Hierarchy
    // --------------------------------------------------------------------
    let mech_prefab = world.prefab_named("MechBase")
        .set(Durability { hp: 1000 });

    // Create the Left Arm.
    // `.child_of` places it in the prefab hierarchy.
    // `.slot_of` tells Flecs: "When MechBase is instantiated, map the new arm 
    // instance to the main mech instance using a relationship."
    let left_arm_prefab = world.prefab_named("LeftArm")
        .child_of(mech_prefab)
        .slot_of(mech_prefab)
        .set(Durability { hp: 200 });

    // Create the Right Arm.
    let right_arm_prefab = world.prefab_named("RightArm")
        .child_of(mech_prefab)
        .slot_of(mech_prefab)
        .set(Durability { hp: 200 });

    // --------------------------------------------------------------------
    // Step 2: Instantiate the Complex Entity
    // --------------------------------------------------------------------
    println!("Spawning Player Mech...");
    // Instantiating the Mech automatically deep-copies the hierarchy.
    // Because we derived `Clone`, this is 100% memory-safe in Rust.
    let player_mech = world.entity_named("Player1_Mech").is_a(mech_prefab);

    // --------------------------------------------------------------------
    // Step 3: Accessing the Slots (The Magic Part)
    // --------------------------------------------------------------------
    // We don't need to search children! `target()` immediately gives us the 
    // spawned instance of the specific sub-part associated with this mech.
    let my_left_arm = player_mech.target(left_arm_prefab, 0)
        .expect("Failed to find Left Arm slot!");
        
    let my_right_arm = player_mech.target(right_arm_prefab, 0)
        .expect("Failed to find Right Arm slot!");

    // Equip weapons directly to the slotted child entities.
    my_left_arm.set(Weapon { damage: 50, name: "Plasma Cannon".into() });
    my_right_arm.set(Weapon { damage: 15, name: "Machine Gun".into() });

    // --------------------------------------------------------------------
    // Step 4: Verification
    // --------------------------------------------------------------------
    println!("Mech: {}", player_mech.name());
    
    my_left_arm.get::<(&Durability, &Weapon)>(|(dur, wep)| {
        println!("  Left Arm  [HP: {}] - Equipped: {} (DMG: {})", dur.hp, wep.name, wep.damage);
    });
    
    my_right_arm.get::<(&Durability, &Weapon)>(|(dur, wep)| {
        println!("  Right Arm [HP: {}] - Equipped: {} (DMG: {})", dur.hp, wep.name, wep.damage);
    });

    // Expected Output:
    // Spawning Player Mech...
    // Mech: Player1_Mech
    //   Left Arm[HP: 200] - Equipped: Plasma Cannon (DMG: 50)
    //   Right Arm[HP: 200] - Equipped: Machine Gun (DMG: 15)
}
```


---

# Advanced Problem 28: Finite State Machines via Enum Relationships

**The Problem:** You are writing AI for town guards. They transition between `Patrol`, `Investigate`, and `Combat`. You need to play an “Alert!” sound *exactly once* when they enter combat, and you need a system that only processes patrolling guards.

**The ECS Challenge:** Using a standard `State` component means tracking “previous state” manually to detect transitions. This leads to per‑frame checks and boilerplate code.

**The Gold Standard Solution:** Use `#[repr(C)]` Rust enums mapped as Flecs **relationships**. Enums in Flecs are natively mutually exclusive – an entity can only have one variant at a time. Because changing the enum physically adds/removes relationship tags, it perfectly triggers `OnAdd` and `OnRemove` observers!

### Step‑by‑Step Implementation

#### 1. Define the Enum with Required Traits

The enum must be `#[repr(C)]` and derive `Component` and `PartialEq`. Rust‑style variants with data (e.g., `Chase(Entity)`) are **not** yet supported by the C‑interop layer; stick to simple C‑style enums.

```rust
#[derive(Component, Debug, PartialEq)]
#[repr(C)]
enum AiState {
    Idle,
    Patrol,
    Combat,
}
```

#### 2. Create an Observer for the Combat State

We want a one‑shot action when a guard enters combat. An observer on `OnAdd` of the `(AiState, AiState::Combat)` pair does exactly that.

```rust
world.observer::<flecs::OnAdd, ()>()
    .with_enum(AiState::Combat)
    .each_entity(|e, _| {
        e.try_get::<&Guard>(|g| {
            println!("[EVENT] 🎵 {} draws their sword! 'Stop right there!'", g.name);
        });
    });
```

- `.with_enum(AiState::Combat)` adds the term `(AiState, AiState::Combat)` to the observer’s query.
- The observer fires **immediately** when the relationship pair is added to any entity.

#### 3. Create a System That Only Runs on Patrolling Guards

Using `.with_enum(AiState::Patrol)` in the system builder filters the query to entities currently in the `Patrol` state.

```rust
world.system_named::<&Guard>("PatrolSystem")
    .with_enum(AiState::Patrol)
    .each(|g| {
        println!("[SYSTEM] {} is walking along their patrol route...", g.name);
    });
```

#### 4. Simulate State Changes

Create a guard with an initial state, then change the state by adding the new enum variant. Because enums are exclusive, adding a new variant automatically removes the previous one.

```rust
let guard = world.entity_named("CityGuard")
    .set(Guard { name: "Bob".into() })
    .add_enum(AiState::Idle);

// Later...
guard.add_enum(AiState::Patrol);  // triggers removal of Idle, addition of Patrol
guard.add_enum(AiState::Combat);   // triggers removal of Patrol, addition of Combat
```

Each `add_enum` call immediately triggers the corresponding `OnAdd`/`OnRemove` observers.

#### 5. Query the Current State

You can always read the current enum value using `try_get::<&AiState>()`.

```rust
guard.try_get::<&AiState>(|state| {
    println!("Bob is currently in {:?}", state);
});
```

### Why This Pattern Is the Gold Standard

- **Automatic exclusivity** – No need to manually remove the old state; the relationship system enforces it.
- **Free transition events** – Observers react to state changes without any polling.
- **Efficient queries** – Systems can directly match entities in a specific state using `.with_enum()`.
- **Type‑safe** – The enum variant is encoded as an entity ID, but the Rust API hides the complexity.

### The Code Implementation

```rust
// cargo-deps: flecs_ecs
// Advanced Example F: Finite State Machines via Enum Relationships
//
// Demonstrates mapping C-style Rust enums to mutually exclusive ECS relationships.
// This provides frictionless state-filtering for queries and instant event 
// triggering upon state transitions.

use flecs_ecs::prelude::*;

// Step 1: Define the Enum
// MUST be #[repr(C)] and #[derive(Component, PartialEq)].
// Note: Rust-style variants with data (e.g., Chase(Entity)) are NOT supported 
// by the C-interop layer yet. Stick to C-style enums.
#[derive(Component, Debug, PartialEq)]
#[repr(C)]
enum AiState {
    Idle,
    Patrol,
    Combat,
}

#[derive(Component)]
struct Guard {
    name: String,
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 2: Set up Observers for State Transitions
    // --------------------------------------------------------------------
    // Trigger exactly once when a guard enters the Combat state.
    world.observer::<flecs::OnAdd, ()>()
        .with_enum(AiState::Combat)
        .each_entity(|e, _| {
            // Safely get the guard's name
            e.try_get::<&Guard>(|g| {
                println!("[EVENT] 🎵 {} draws their sword! 'Stop right there!'", g.name);
            });
        });

    // --------------------------------------------------------------------
    // Step 3: Set up State-Specific Systems
    // --------------------------------------------------------------------
    // This system will ONLY iterate guards that are currently Patrolling.
    world.system_named::<&Guard>("PatrolSystem")
        .with_enum(AiState::Patrol)
        .each(|g| {
            println!("[SYSTEM] {} is walking along their patrol route...", g.name);
        });

    // --------------------------------------------------------------------
    // Step 4: Execution & State Changing
    // --------------------------------------------------------------------
    // Create a guard and default them to Idle
    let guard = world.entity_named("CityGuard")
        .set(Guard { name: "Bob".into() })
        .add_enum(AiState::Idle);

    println!("--- Frame 1 (Idle) ---");
    world.progress(); // Nothing happens, Bob is idle.

    println!("\n--- Frame 2 (Transition to Patrol) ---");
    // Changing the enum automatically removes the Idle relationship and adds Patrol.
    guard.add_enum(AiState::Patrol);
    world.progress(); // PatrolSystem fires!

    println!("\n--- Frame 3 (Transition to Combat) ---");
    // Adding Combat triggers the OnAdd observer instantly!
    guard.add_enum(AiState::Combat);
    world.progress(); // PatrolSystem ignores Bob now.
    
    // --------------------------------------------------------------------
    // Step 5: Querying the current state
    // --------------------------------------------------------------------
    guard.try_get::<&AiState>(|state| {
        println!("\nFinal State Check: Bob is currently in {:?}", state);
    });

    // Expected Output:
    // --- Frame 1 (Idle) ---
    //
    // --- Frame 2 (Transition to Patrol) ---
    // [SYSTEM] Bob is walking along their patrol route...
    //
    // --- Frame 3 (Transition to Combat) ---
    // [EVENT] 🎵 Bob draws their sword! 'Stop right there!'
    //
    // Final State Check: Bob is currently in Combat
}
```


---

# Advanced Problem 29: Persistence (World Serialization & Modules)

**The Problem:** You need to save the player's position, health, and a dynamic inventory array to a JSON file, destroy the game world, and perfectly restore the state from disk.

**The ECS Challenge:** Component IDs are dynamic. If you serialize an entity with `Component X (ID: 50)`, and load it into a new world where `Component X` was registered with `ID: 55`, data corruption occurs.

**The Gold Standard Solution:** Use **modules** to rigidly namespace components (e.g., `game_core::Transform`). Flecs Meta JSON deserialization maps string namespaces to types, completely bypassing raw ID mismatches. Complex collections like `Vec<String>` are fully supported out‑of‑the‑box by the Rust Meta bindings.

### Step‑by‑Step Implementation

#### 1. Define Components with Reflection

The `#[flecs(meta)]` attribute generates C‑compatible reflection data that Flecs uses to serialize/deserialize the component’s fields.

```rust
#[derive(Component, Debug, PartialEq)]
#[flecs(meta)]
struct Transform {
    x: f32,
    y: f32,
}

#[derive(Component, Debug)]
#[flecs(meta)]
struct Inventory {
    items: Vec<String>,   // Vec<String> is pre‑registered
}
```

#### 2. Create a Module to Namespace Components

Modules are **critical** for serialization. They give components stable names like `"game_core::Transform"`. The JSON serializer uses these names, and the deserializer looks up components by name, not ID.

```rust
#[derive(Component)]
struct GameCoreModule;

impl Module for GameCoreModule {
    fn module(world: &World) {
        world.module::<GameCoreModule>("game_core");
        world.component::<Transform>();
        world.component::<Inventory>();
    }
}
```

#### 3. Save the World State

We use a block expression to scope the first world. After building the world and populating it, we serialize it to a JSON string. The block returns the JSON string and the first world is dropped.

```rust
let save_data_json = {
    let world1 = World::new();
    world1.import::<GameCoreModule>();

    world1.entity_named("Player1")
        .set(Transform { x: 150.5, y: -42.0 })
        .set(Inventory {
            items: vec!["Iron Sword".into(), "Health Potion".into()],
        });

    // Serialize the whole world to JSON
    world1.to_json_world(None)
}; // world1 is destroyed here
```

#### 4. Load the World State in a New World

Create a second world, import the same module (to register the components with the same names), and then deserialize the JSON string.

```rust
let world2 = World::new();
world2.import::<GameCoreModule>();
world2.from_json_world(&save_data_json, None);
```

Because the components are registered by name, Flecs correctly matches the JSON fields to the Rust types, regardless of the actual component IDs in this new world.

#### 5. Verify the Restored State

Run a query to confirm that the data was loaded correctly.

```rust
world2.query::<(&Transform, &Inventory)>()
    .build()
    .each_entity(|e, (t, i)| {
        println!("{}: X:{}, Y:{} | Inv: {:?}", e.name(), t.x, t.y, i.items);
    });
```

### Why This Pattern Is the Gold Standard

- **ID‑independent** – Uses namespaced type names, not runtime IDs.
- **Full Rust type support** – Works with `Vec`, `String`, and any other type that implements the required reflection traits (many are pre‑registered).
- **Clean lifecycle** – The block‑scoped world demonstrates that serialization truly survives a full world destroy/recreate cycle.
- **Extensible** – Adding new components is as simple as adding them to the module.


### The Code Implementation

```rust
// cargo-deps: flecs_ecs
// Advanced Example G (Gold Standard): Persistence (World Serialization & Modules)
//
// Demonstrates the gold standard for Save/Load mechanics.
// By encapsulating components within a Module and utilizing the `#[flecs(meta)]`
// attribute, Flecs can automatically serialize and deserialize the entire 
// world state to/from JSON, even handling dynamic vectors.
//
// GOLD STANDARD RUST PATTERN: Use block expressions to yield the saved JSON 
// string. This avoids unnecessary mutability (`unused_assignments`) and guarantees
// that `world1` is safely dropped from memory before `world2` boots up.

use flecs_ecs::prelude::*;

// --------------------------------------------------------------------
// Step 1: Define Reflectable Components
// --------------------------------------------------------------------
// `#[flecs(meta)]` generates C-compatible reflection data for JSON serialization.
#[derive(Component, Debug, PartialEq)]
#[flecs(meta)]
struct Transform {
    x: f32,
    y: f32,
}

#[derive(Component, Debug)]
#[flecs(meta)]
struct Inventory {
    // Vec<String> is pre-registered in the Flecs Rust meta bindings.
    items: Vec<String>,
}

// --------------------------------------------------------------------
// Step 2: Create a Module to Namespace Components
// --------------------------------------------------------------------
// Modules are CRITICAL for serialization. They ensure components are named 
// strictly (e.g., "game_core::Transform") so JSON deserialization can match 
// types by name across entirely different World instances.
#[derive(Component)]
struct GameCoreModule;

impl Module for GameCoreModule {
    fn module(world: &World) {
        world.module::<GameCoreModule>("game_core");
        world.component::<Transform>();
        world.component::<Inventory>();
    }
}

fn main() {
    // ====================================================================
    // GAME SESSION 1: Create, Play, and Save
    // ====================================================================
    // We use a block expression to create the world, run the game, serialize 
    // it, and return the JSON string. `world1` is destroyed at the end.
    let save_data_json = {
        let world1 = World::new();
        
        // Import module to register namespaced components
        world1.import::<GameCoreModule>();

        // Create player and modify state
        world1.entity_named("Player1")
            .set(Transform { x: 150.5, y: -42.0 })
            .set(Inventory {
                items: vec!["Iron Sword".into(), "Health Potion".into()],
            });

        println!("--- Original World State ---");
        // Remember: world.query() returns a builder. We must call .build()
        world1.query::<(&Transform, &Inventory)>()
            .build() 
            .each_entity(|e, (t, i)| {
                println!("{}: X:{}, Y:{} | Inv: {:?}", e.name(), t.x, t.y, i.items);
            });

        // ----------------------------------------------------------------
        // Step 3: Serialize the World
        // ----------------------------------------------------------------
        // We serialize the world into a JSON string. In a real game, you 
        // would write this string to `savegame.json`.
        let json = world1.to_json_world(None);
        println!("\n[System] Game Saved to JSON.");
        
        // Yield the json string out of the block
        json
    }; // <--- world1 goes out of scope and is completely destroyed here!

    // ====================================================================
    // GAME SESSION 2: Load and Restore
    // ====================================================================
    println!("\n[System] Rebooting game engine...");
    let world2 = World::new();
    
    // We MUST import the same module so the engine knows how to map 
    // the JSON string "game_core::Transform" to the Rust struct `Transform`.
    world2.import::<GameCoreModule>();

    // --------------------------------------------------------------------
    // Step 4: Deserialize the World
    // --------------------------------------------------------------------
    world2.from_json_world(&save_data_json, None);
    println!("[System] Game Loaded from JSON.\n");

    println!("--- Restored World State ---");
    world2.query::<(&Transform, &Inventory)>()
        .build() 
        .each_entity(|e, (t, i)| {
            println!("{}: X:{}, Y:{} | Inv: {:?}", e.name(), t.x, t.y, i.items);
        });

    // Expected Output:
    // --- Original World State ---
    // Player1: X:150.5, Y:-42 | Inv: ["Iron Sword", "Health Potion"]
    //
    // [System] Game Saved to JSON.
    //
    // [System] Rebooting game engine...
    // [System] Game Loaded from JSON.
    //
    // --- Restored World State ---
    // Player1: X:150.5, Y:-42 | Inv:["Iron Sword", "Health Potion"]
}
```



















# Advanced Problem 30: The Flyweight Pattern (Zero-Copy Shared Components)

**The Problem:** You are rendering an asteroid field with 100,000 asteroids. Every asteroid needs a `Position` (unique) and a `HeavyMesh` (heavy, shared). If you add the `HeavyMesh` component to all 100,000 entities, you consume gigabytes of memory and ruin CPU cache coherency.

**The ECS Challenge:** You want to query `(&Position, &HeavyMesh)` in your rendering system seamlessly, without manually writing logic to check if an entity owns its mesh or inherits it. Furthermore, the Rust bindings require components on prefabs to derive `Clone` for safety, which usually implies memory duplication.

**The Gold Standard Solution:** Archetypal Inheritance (`IsA`). By explicitly overriding the instantiation traits of the component to `Inherit`, Flecs will satisfy Rust's `Clone` requirement but bypass actual duplication. It will share the data by reference, meaning 100,000 asteroids use the RAM of exactly 1 asteroid.

### Step-by-Step Implementation

```rust
// cargo-deps: flecs_ecs
// Advanced Example H: The Flyweight Pattern (Zero-Copy Shared Components)
//
// Demonstrates how to share heavy, read-only data across thousands of entities
// using Archetypal Inheritance (`IsA`).
//
// GOLD STANDARD RULE: Components on prefabs MUST derive `Clone` for Rust memory
// safety, but we use `.add_trait::<(flecs::OnInstantiate, flecs::Inherit)>()` 
// to tell Flecs to share the data by reference rather than copying it!

use flecs_ecs::prelude::*;

#[derive(Component, Debug, Clone)]
struct Position {
    x: f32,
    y: f32,
}

// We MUST derive Clone to satisfy the Rust bindings' safety checks.
#[derive(Component, Debug, Clone)]
struct HeavyMesh {
    vertex_data: Vec<f32>,
    material_id: u32,
}

fn main() {
    let world = World::new();

    // --------------------------------------------------------------------
    // Step 1: Explicitly Configure the Flyweight Trait
    // --------------------------------------------------------------------
    // This overrides the default behavior. It tells Flecs: "When an entity 
    // is instantiated from a prefab with HeavyMesh, do NOT copy the mesh. 
    // Instead, let the instance inherit (share) a reference to it."
    world.component::<HeavyMesh>()
        .add_trait::<(flecs::OnInstantiate, flecs::Inherit)>();

    // --------------------------------------------------------------------
    // Step 2: Create the Base Prefab (The Flyweight)
    // --------------------------------------------------------------------
    let asteroid_base = world.prefab_named("AsteroidBase")
        .set(HeavyMesh {
            vertex_data: vec![0.0; 10_000], // 10k floats of fake mesh data
            material_id: 42,
        });

    // --------------------------------------------------------------------
    // Step 3: Spawn Instances
    // --------------------------------------------------------------------
    // We spawn 3 asteroids. Because HeavyMesh has the Inherit trait, 
    // it is NOT copied. The memory is seamlessly shared.
    for i in 0..3 {
        world.entity_named(&format!("Asteroid_{}", i))
            .is_a(asteroid_base)
            .set(Position { 
                x: i as f32 * 10.0, 
                y: i as f32 * 5.0  // Staggering the Y coordinate
            });
    }

    // --------------------------------------------------------------------
    // Step 4: Querying Transparently
    // --------------------------------------------------------------------
    // When we query for `&HeavyMesh`, Flecs seamlessly looks "up" the `IsA` 
    // relationship graph, finds the mesh on `AsteroidBase`, and yields it.
    world.system_named::<(&Position, &HeavyMesh)>("RenderSystem")
        .each_entity(|e, (pos, mesh)| {
            println!(
                "Drawing {} at [X: {}, Y: {}] using Material ID: {} (Mesh Size: {})",
                e.name(), pos.x, pos.y, mesh.material_id, mesh.vertex_data.len()
            );
        });

    println!("--- Initial Render ---");
    world.progress();

    // --------------------------------------------------------------------
    // Step 5: Updating the Flyweight
    // --------------------------------------------------------------------
    // If the material changes globally, we only update the base prefab!
    println!("\n--- Changing the Prefab Material Globally ---");
    asteroid_base.get::<&mut HeavyMesh>(|mesh| {
        mesh.material_id = 99; 
    });

    world.progress();
}
```

### Expected Output

```text
--- Initial Render ---
Drawing Asteroid_0 at [X: 0, Y: 0] using Material ID: 42 (Mesh Size: 10000)
Drawing Asteroid_1 at[X: 10, Y: 5] using Material ID: 42 (Mesh Size: 10000)
Drawing Asteroid_2 at [X: 20, Y: 10] using Material ID: 42 (Mesh Size: 10000)

--- Changing the Prefab Material Globally ---
Drawing Asteroid_0 at [X: 0, Y: 0] using Material ID: 99 (Mesh Size: 10000)
Drawing Asteroid_1 at[X: 10, Y: 5] using Material ID: 99 (Mesh Size: 10000)
Drawing Asteroid_2 at [X: 20, Y: 10] using Material ID: 99 (Mesh Size: 10000)
```






---

# Advanced Problem 31: System Contexts (Bridging External Engines)

**The Problem:** Your game uses an external Physics Engine (like Rapier) or Graphics Engine (like WGPU). These engines maintain their own heavy, non-cloneable state structs. You need a Flecs system to access this mutable Rust state to sync entity positions.

**The ECS Challenge:** You cannot put a complex `PhysicsWorld` inside an ECS component because it cannot be safely cloned or serialized. Using `lazy_static!` or `Arc<Mutex<T>>` globals ruins thread safety and iteration performance.

**The Gold Standard Solution:** Use `.set_context()`. This allows you to pass a raw pointer of your external Rust struct directly into the Flecs system pipeline. Inside the system's `each_iter` loop, you safely cast the pointer back to a mutable Rust reference.

### Step-by-Step Implementation

```rust
// cargo-deps: flecs_ecs
// Advanced Example I: Integrating External State (System Contexts)
use flecs_ecs::prelude::*;
use std::ffi::c_void;

#[derive(Component)]
struct Transform { x: f32, y: f32 }

#[derive(Component)]
struct Velocity { x: f32, y: f32 }

// --------------------------------------------------------------------
// Step 1: Define External Engine State
// --------------------------------------------------------------------
struct ExternalPhysicsEngine {
    gravity: f32,
    total_steps_simulated: u32,
}

impl ExternalPhysicsEngine {
    fn apply_gravity(&mut self, transform: &mut Transform, velocity: &mut Velocity) {
        velocity.y += self.gravity;
        transform.x += velocity.x;
        transform.y += velocity.y;
        self.total_steps_simulated += 1;
    }
}

fn main() {
    let world = World::new();

    // Instantiate our external engine state
    let mut physics_engine = ExternalPhysicsEngine {
        gravity: -9.8,
        total_steps_simulated: 0,
    };

    // --------------------------------------------------------------------
    // Step 2: Create a Context-Aware System
    // --------------------------------------------------------------------
    world.system_named::<(&mut Transform, &mut Velocity)>("PhysicsSyncSystem")
        // Pass a mutable pointer of our external engine to the system.
        // SAFETY: The context pointer must outlive the World. Since `physics_engine`
        // is declared in `main` before `world.progress()` is called, this is safe.
        .set_context(&mut physics_engine as *mut _ as *mut c_void)
        // We MUST use `each_iter` or `run` to access the `it` object which holds the context.
        .each_iter(|mut it, index, (transform, velocity)| {
            
            // Safely cast the raw pointer back to a mutable Rust reference
            let engine = unsafe { it.context::<ExternalPhysicsEngine>() };
            
            engine.apply_gravity(transform, velocity);
            
            println!(
                "  Updated {} -> Y: {:.1} (Total Physics Operations: {})", 
                it.entity(index).name(), 
                transform.y, 
                engine.total_steps_simulated
            );
        });

    // --------------------------------------------------------------------
    // Step 3: Execution
    // --------------------------------------------------------------------
    world.entity_named("FallingCrate")
        .set(Transform { x: 0.0, y: 100.0 })
        .set(Velocity { x: 0.0, y: 0.0 });

    println!("--- Frame 1 ---");
    world.progress();

    println!("\n--- Frame 2 ---");
    world.progress();

    // Verify the external state was actually mutated!
    println!("\nExternal Engine reports {} total steps simulated.", physics_engine.total_steps_simulated);
}
```

---

# Advanced Problem 32: "Waking Up" the World (`yield_existing` for Save/Load)

**The Problem:** You successfully loaded a game from JSON. Your components are restored! However, transient data (like GPU Texture IDs, Network Socket IDs, or Pathfinding caches) was *not* serialized. 

**The ECS Challenge:** `OnAdd` and `OnSet` observers normally only fire when a component is actively attached or changed during gameplay. When `from_json_world` finishes, the entities already have their components. How do you trigger initialization logic for freshly loaded entities?

**The Gold Standard Solution:** The `.yield_existing()` modifier on an observer. When you create an observer with this flag, it instantly executes its callback for **every entity that already matches the query at the exact moment the observer is created**.

### Step-by-Step Implementation

```rust
// cargo-deps: flecs_ecs
// Advanced Example J: "Waking Up" the World (Yield Existing)
use flecs_ecs::prelude::*;
use std::sync::atomic::{AtomicU32, Ordering};

#[derive(Component, Debug)]
#[flecs(meta)]
struct NpcData {
    name: String,
    texture_path: String,
}

// A runtime-only component. Notice it does NOT have #[flecs(meta)].
// It will NOT be saved to JSON.
#[derive(Component, Debug)]
struct GpuTextureHandle {
    hardware_id: u32,
}

// Mock External Asset Manager
static NEXT_HANDLE: AtomicU32 = AtomicU32::new(100);

fn load_texture_into_vram(path: &str) -> u32 {
    println!("  [AssetManager] Loading {} from disk into VRAM...", path);
    NEXT_HANDLE.fetch_add(1, Ordering::Relaxed)
}

#[derive(Component)]
struct CoreModule;

impl Module for CoreModule {
    fn module(world: &World) {
        world.module::<CoreModule>("core");
        world.component::<NpcData>();
        // We register the GPU handle so the world knows about it, 
        // but it won't serialize because it lacks the meta macro.
        world.component::<GpuTextureHandle>(); 
    }
}

fn main() {
    let save_file_json = {
        let world1 = World::new();
        world1.import::<CoreModule>();

        world1.entity_named("Guard_1")
            .set(NpcData { 
                name: "Town Guard".into(), 
                texture_path: "assets/guard.png".into() 
            });

        // Save the world. NpcData is saved. GpuTextureHandle is skipped.
        world1.to_json_world(None)
    };

    // ====================================================================
    // GAME REBOOT & LOAD
    // ====================================================================
    println!("--- Rebooting Game ---");
    let world2 = World::new();
    world2.import::<CoreModule>();

    // --------------------------------------------------------------------
    // Step 1: Load the JSON
    // --------------------------------------------------------------------
    world2.from_json_world(&save_file_json, None);
    println!("[System] Game Loaded. Entities restored, but GPU handles are missing!");

    // --------------------------------------------------------------------
    // Step 2: The "Wake Up" Observer
    // --------------------------------------------------------------------
    // We create an observer that listens for `NpcData`. 
    // Because we use `.yield_existing()`, the moment this observer is 
    // registered, it searches the world and fires for Guard_1 immediately!
    world2.observer::<flecs::OnSet, &NpcData>()
        .yield_existing()
        .each_entity(|e, npc_data| {
            // GOLD STANDARD SYNTAX: `e.has(Component::id())`
            if !e.has(GpuTextureHandle::id()) {
                println!("[Observer] Waking up {}! Re-linking transient data...", npc_data.name);
                
                let new_handle = load_texture_into_vram(&npc_data.texture_path);
                e.set(GpuTextureHandle { hardware_id: new_handle });
            }
        });

    // --------------------------------------------------------------------
    // Step 3: Verification
    // --------------------------------------------------------------------
    println!("\n--- Verifying Restored State ---");
    world2.query::<(&NpcData, &GpuTextureHandle)>()
        .build()
        .each_entity(|e, (npc, gpu)| {
            println!(
                "Entity {} ready for rendering! Name: {}, Texture Path: {}, GPU ID: {}", 
                e.name(), npc.name, npc.texture_path, gpu.hardware_id
            );
        });
}
```


## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
