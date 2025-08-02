# The Complete RuState Guide for Junior Rust Engineers

*A comprehensive onboarding guide for understanding and contributing to the RuState state machine and actor framework*

## Table of Contents

1. [Introduction](#introduction)
2. [Prerequisites and Setup](#prerequisites-and-setup)
3. [Rust Fundamentals You Need to Know](#rust-fundamentals-you-need-to-know)
4. [Understanding Asynchronous Programming](#understanding-asynchronous-programming)
5. [Concurrency vs Parallelism in Rust](#concurrency-vs-parallelism-in-rust)
6. [The Actor Model Explained](#the-actor-model-explained)
7. [State Machine Theory and Applications](#state-machine-theory-and-applications)
8. [RuState Architecture Overview](#rustate-architecture-overview)
9. [Core Components Deep Dive](#core-components-deep-dive)
10. [Your First RuState Program](#your-first-rustate-program)
11. [Building Complex State Machines](#building-complex-state-machines)
12. [Actor System and Communication](#actor-system-and-communication)
13. [Cross-Crate Integration Patterns](#cross-crate-integration-patterns)
14. [Testing Strategies](#testing-strategies)
15. [Performance Considerations](#performance-considerations)
16. [Error Handling Best Practices](#error-handling-best-practices)
17. [Common Patterns and Anti-Patterns](#common-patterns-and-anti-patterns)
18. [Troubleshooting Guide](#troubleshooting-guide)
19. [Contributing to RuState](#contributing-to-rustate)
20. [Resources and Further Reading](#resources-and-further-reading)

---

## Introduction

Welcome to the comprehensive guide for RuState, a powerful Rust library for building type-safe state machines and actor-based concurrent systems. This guide is specifically designed for junior Rust engineers who are new to:

- Advanced Rust concepts
- Asynchronous programming
- Concurrency and parallelism
- State machine design
- Actor model architectures

### What is RuState?

RuState is a state machine and statechart library inspired by [XState](https://xstate.js.org/), but built from the ground up for Rust. It combines:

- **Type-safe state management** - Catch state-related bugs at compile time
- **Actor-based concurrency** - Build scalable, fault-tolerant systems
- **Hierarchical state machines** - Model complex behaviors naturally
- **Cross-crate integration** - Build modular applications across multiple crates
- **Async/await support** - Modern Rust concurrency primitives

### Why State Machines and Actors?

Before diving into RuState, it's important to understand why these patterns matter:

**State Machines** help you:
- Model complex business logic clearly
- Prevent invalid state transitions
- Make your code more predictable and testable
- Handle edge cases systematically

**Actors** help you:
- Build concurrent systems without data races
- Isolate failures and recover gracefully
- Scale your application across multiple threads/cores
- Simplify complex synchronization logic

### How to Use This Guide

This guide is structured to build your knowledge progressively:

1. **Foundation chapters (3-7)** - Essential concepts you need to understand
2. **RuState specifics (8-12)** - How RuState implements these concepts
3. **Advanced topics (13-18)** - Production-ready patterns and practices
4. **Contribution guide (19)** - How to help improve RuState

Each section includes:
- Conceptual explanations with analogies
- Code examples you can run
- Exercises to test your understanding
- Common pitfalls and how to avoid them

---

## Prerequisites and Setup

### Required Knowledge

To get the most out of this guide, you should be familiar with:

- Basic Rust syntax (variables, functions, structs, enums)
- The concept of ownership and borrowing (we'll review this)
- How to use Cargo to build and run Rust projects

If you're completely new to Rust, consider working through [The Rust Book](https://doc.rust-lang.org/book/) first.

### Development Environment Setup

1. **Install Rust and Cargo** (if you haven't already):
   ```bash
   curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
   source ~/.cargo/env
   ```

2. **Clone the RuState repository**:
   ```bash
   git clone https://github.com/jun784/rustate.git
   cd rustate
   ```

3. **Build the project**:
   ```bash
   cd apps/rustate
   cargo build
   ```

4. **Run the tests** to ensure everything works:
   ```bash
   cargo test
   ```

5. **Install useful development tools**:
   ```bash
   # Code formatter
   rustup component add rustfmt
   
   # Linter
   rustup component add clippy
   
   # Documentation generator
   cargo install cargo-doc
   ```

### Project Structure Overview

```
rustate/
├── apps/
│   ├── rustate/          # Core state machine library
│   ├── editor/           # Web-based visual editor (WIP)
│   └── agent/            # Agent logic implementation
├── docs/                 # Documentation files
├── README.md            # Project overview
└── COMPREHENSIVE_GUIDE.md # This guide!
```

---

## Rust Fundamentals You Need to Know

Before diving into RuState's advanced features, let's review essential Rust concepts that are used extensively throughout the codebase.

### Ownership and Borrowing Refresher

Rust's ownership system is fundamental to understanding how RuState manages state safely across concurrent actors.

#### Ownership Rules

1. Each value in Rust has a single owner
2. When the owner goes out of scope, the value is dropped
3. There can only be one owner at a time

```rust
fn ownership_example() {
    let s1 = String::from("hello");  // s1 owns the string
    let s2 = s1;                     // Ownership moves to s2
    // println!("{}", s1);           // Error! s1 no longer owns the value
    println!("{}", s2);              // OK
}
```

#### Borrowing and References

Instead of transferring ownership, you can borrow values:

```rust
fn borrowing_example() {
    let s1 = String::from("hello");
    let len = calculate_length(&s1);  // Borrow s1
    println!("The length of '{}' is {}.", s1, len);  // s1 still valid
}

fn calculate_length(s: &String) -> usize {  // s is a reference
    s.len()
}  // s goes out of scope, but it doesn't drop the value (it doesn't own it)
```

#### Mutable References

You can borrow mutably to modify values:

```rust
fn mutable_borrowing() {
    let mut s = String::from("hello");
    change(&mut s);
    println!("{}", s);  // Prints "hello, world"
}

fn change(some_string: &mut String) {
    some_string.push_str(", world");
}
```

**Key Insight for RuState**: Actors need to own their state to ensure thread safety. When actors communicate, they typically send owned values or use smart pointers like `Arc<T>`.

### Lifetimes and Generic Types

RuState uses lifetimes and generics extensively to ensure type safety and memory safety.

#### Lifetime Annotations

Lifetimes ensure that references are valid for as long as needed:

```rust
// This function signature tells Rust that both input references
// and the return reference should have the same lifetime
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() {
        x
    } else {
        y
    }
}
```

#### Generic Types

Generics allow you to write flexible, reusable code:

```rust
// A generic struct that can hold any type T
struct Container<T> {
    value: T,
}

impl<T> Container<T> {
    fn new(value: T) -> Self {
        Container { value }
    }
    
    fn get(&self) -> &T {
        &self.value
    }
}

// Usage
let int_container = Container::new(42);
let string_container = Container::new("hello".to_string());
```

**Key Insight for RuState**: The core traits like `Actor` are generic, allowing you to define your own state, event, and context types while maintaining type safety.

### Traits and Trait Objects

Traits define shared behavior across different types.

#### Defining and Implementing Traits

```rust
// Define a trait
trait Drawable {
    fn draw(&self);
}

// Implement the trait for different types
struct Circle {
    radius: f64,
}

impl Drawable for Circle {
    fn draw(&self) {
        println!("Drawing a circle with radius {}", self.radius);
    }
}

struct Rectangle {
    width: f64,
    height: f64,
}

impl Drawable for Rectangle {
    fn draw(&self) {
        println!("Drawing a {}x{} rectangle", self.width, self.height);
    }
}
```

#### Trait Objects for Dynamic Dispatch

```rust
// Using trait objects to store different types that implement Drawable
fn draw_shapes(shapes: Vec<Box<dyn Drawable>>) {
    for shape in shapes {
        shape.draw();
    }
}

// Usage
let shapes: Vec<Box<dyn Drawable>> = vec![
    Box::new(Circle { radius: 5.0 }),
    Box::new(Rectangle { width: 10.0, height: 5.0 }),
];
draw_shapes(shapes);
```

**Key Insight for RuState**: The `Actor` trait allows different actor implementations to be treated uniformly by the actor system.

### Error Handling with Result and Option

Rust uses `Result` and `Option` types for error handling instead of exceptions.

#### Option for Nullable Values

```rust
fn divide(numerator: f64, denominator: f64) -> Option<f64> {
    if denominator == 0.0 {
        None
    } else {
        Some(numerator / denominator)
    }
}

// Pattern matching on Option
match divide(10.0, 2.0) {
    Some(result) => println!("Result: {}", result),
    None => println!("Cannot divide by zero!"),
}

// Using Option methods
let result = divide(10.0, 2.0).unwrap_or(0.0);
```

#### Result for Error Handling

```rust
use std::fs::File;
use std::io::Error;

fn read_file(filename: &str) -> Result<File, Error> {
    File::open(filename)
}

// Pattern matching on Result
match read_file("example.txt") {
    Ok(file) => println!("File opened successfully"),
    Err(error) => println!("Failed to open file: {}", error),
}

// Using the ? operator for early returns
fn read_and_process() -> Result<String, Error> {
    let mut file = File::open("example.txt")?;  // Returns early if error
    // Process file...
    Ok("processed content".to_string())
}
```

**Key Insight for RuState**: State transitions and actor operations can fail, so RuState extensively uses `Result` types to handle these errors gracefully.

### Smart Pointers

Smart pointers provide additional capabilities beyond regular references.

#### Box<T> for Heap Allocation

```rust
// Store a value on the heap
let boxed_value = Box::new(42);
println!("Boxed value: {}", boxed_value);

// Useful for recursive types
enum List {
    Cons(i32, Box<List>),
    Nil,
}
```

#### Rc<T> for Reference Counting

```rust
use std::rc::Rc;

let shared_value = Rc::new(42);
let reference1 = Rc::clone(&shared_value);
let reference2 = Rc::clone(&shared_value);

println!("Reference count: {}", Rc::strong_count(&shared_value));  // 3
```

#### Arc<T> for Thread-Safe Reference Counting

```rust
use std::sync::Arc;
use std::thread;

let shared_data = Arc::new(vec![1, 2, 3, 4, 5]);

let handles: Vec<_> = (0..3).map(|i| {
    let data = Arc::clone(&shared_data);
    thread::spawn(move || {
        println!("Thread {} sees data: {:?}", i, data);
    })
}).collect();

for handle in handles {
    handle.join().unwrap();
}
```

**Key Insight for RuState**: Actors often need to share data safely across threads. `Arc<T>` enables this, and when combined with `Mutex<T>` or `RwLock<T>`, provides thread-safe mutable access.

### Pattern Matching and Destructuring

Pattern matching is essential for working with RuState's enum-based event and state systems.

#### Basic Pattern Matching

```rust
enum Event {
    Click { x: i32, y: i32 },
    KeyPress(char),
    Quit,
}

fn handle_event(event: Event) {
    match event {
        Event::Click { x, y } => {
            println!("Clicked at ({}, {})", x, y);
        }
        Event::KeyPress(key) => {
            println!("Key pressed: {}", key);
        }
        Event::Quit => {
            println!("Quitting application");
        }
    }
}
```

#### Pattern Guards and Advanced Matching

```rust
fn categorize_number(x: i32) -> &'static str {
    match x {
        n if n < 0 => "negative",
        0 => "zero",
        1..=10 => "small positive",
        11..=100 => "medium positive",
        _ => "large positive",
    }
}
```

#### Destructuring in Function Parameters

```rust
struct Point {
    x: i32,
    y: i32,
}

// Destructure directly in the parameter
fn print_coordinates(&Point { x, y }: &Point) {
    println!("Coordinates: ({}, {})", x, y);
}
```

**Key Insight for RuState**: Pattern matching is heavily used to handle different event types and state transitions in a type-safe manner.

---


## Understanding Asynchronous Programming

Asynchronous programming is central to RuState's actor system. Let's build your understanding from the ground up.

### What is Asynchronous Programming?

Imagine you're cooking a complex meal:

- **Synchronous approach**: You complete each step one at a time. While the pasta is boiling (10 minutes), you just stand there waiting before starting the sauce.

- **Asynchronous approach**: You start the pasta boiling, then immediately begin preparing the sauce. When the pasta is done, you handle it. You're doing multiple things concurrently without wasting time.

In programming terms, asynchronous code allows your program to start a task, move on to other work, and come back to handle the result when it's ready.

### The Problem with Synchronous Code

```rust
use std::thread;
use std::time::Duration;

fn synchronous_example() {
    println!("Starting task 1");
    thread::sleep(Duration::from_secs(2));  // Simulate slow work
    println!("Task 1 completed");
    
    println!("Starting task 2");
    thread::sleep(Duration::from_secs(2));  // Simulate slow work
    println!("Task 2 completed");
    
    // Total time: 4 seconds
}
```

This code takes 4 seconds total because each task must complete before the next one starts.

### The Async/Await Solution

```rust
use tokio::time::{sleep, Duration};

async fn async_example() {
    let task1 = async {
        println!("Starting task 1");
        sleep(Duration::from_secs(2)).await;
        println!("Task 1 completed");
    };
    
    let task2 = async {
        println!("Starting task 2");
        sleep(Duration::from_secs(2)).await;
        println!("Task 2 completed");
    };
    
    // Run both tasks concurrently
    tokio::join!(task1, task2);
    // Total time: 2 seconds (tasks run concurrently)
}
```

### Understanding Futures

In Rust, an `async` function returns a `Future` - a value that represents a computation that will complete in the future.

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

// A simple custom future that counts down
struct Countdown {
    count: usize,
}

impl Future for Countdown {
    type Output = String;
    
    fn poll(mut self: Pin<&mut Self>, _cx: &mut Context<'_>) -> Poll<Self::Output> {
        if self.count == 0 {
            Poll::Ready("Countdown finished!".to_string())
        } else {
            self.count -= 1;
            Poll::Pending  // Not ready yet, try again later
        }
    }
}
```

**Key Concept**: Futures are lazy - they don't do anything until you `.await` them or run them on an executor.

### Async/Await in RuState Context

RuState uses async programming for:

1. **Non-blocking actor message processing**: Actors can handle messages without blocking other actors
2. **Concurrent state transitions**: Multiple state machines can run simultaneously
3. **I/O operations**: Network requests, file operations, etc., don't block the entire system
4. **Timeouts and delays**: State machines can implement time-based transitions

Here's a preview of how this looks in RuState:

```rust
use rustate::{Actor, ActorError};
use async_trait::async_trait;

struct MyActor {
    state: String,
}

#[async_trait]
impl Actor for MyActor {
    type State = String;
    type Context = ();
    type Event = String;
    type StateId = String;
    type Output = ();
    
    // This method is async - it won't block other actors
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        // Simulate some async work (like a database query)
        tokio::time::sleep(Duration::from_millis(10)).await;
        
        // Update state based on event
        self.state = format!("Processed: {}", event);
        
        Ok(())
    }
    
    // ... other required methods
}
```

---

## Concurrency vs Parallelism in Rust

Understanding the difference between concurrency and parallelism is crucial for working with RuState effectively.

### Concurrency vs Parallelism: The Key Distinction

**Concurrency** is about dealing with multiple things at once. **Parallelism** is about doing multiple things at once.

#### Concurrency: The Restaurant Analogy

Imagine a single waiter in a restaurant:
- Takes order from table 1
- Goes to kitchen, starts cooking
- While food cooks, takes order from table 2
- Checks on table 1's food
- Serves table 1
- Goes back to cook for table 2

The waiter is handling multiple tables *concurrently* but isn't literally doing multiple things *simultaneously* - they're rapidly switching between tasks.

#### Parallelism: The Kitchen Analogy

Now imagine multiple cooks in the kitchen:
- Cook 1 prepares appetizers
- Cook 2 prepares main courses  
- Cook 3 prepares desserts
- All working *simultaneously* on different dishes

This is true parallelism - multiple workers doing different tasks at exactly the same time.

### Thread Safety and Shared State

When working with concurrent code, you need to ensure thread safety.

#### Solution 1: Mutex for Shared Mutable State

```rust
use std::sync::{Arc, Mutex};
use std::thread;

fn safe_shared_state_mutex() {
    let counter = Arc::new(Mutex::new(0));
    let mut handles = vec![];
    
    for _ in 0..10 {
        let counter = Arc::clone(&counter);
        let handle = thread::spawn(move || {
            for _ in 0..1000 {
                let mut num = counter.lock().unwrap();
                *num += 1;
            }
        });
        handles.push(handle);
    }
    
    for handle in handles {
        handle.join().unwrap();
    }
    
    println!("Final count: {}", *counter.lock().unwrap());
}
```

#### Solution 2: Channels for Message Passing

```rust
use std::sync::mpsc;
use std::thread;

fn message_passing_approach() {
    let (tx, rx) = mpsc::channel();
    
    // Spawn worker threads
    for i in 0..3 {
        let tx = tx.clone();
        thread::spawn(move || {
            for j in 0..5 {
                tx.send(format!("Message {} from thread {}", j, i)).unwrap();
                thread::sleep(Duration::from_millis(100));
            }
        });
    }
    
    // Drop the original sender so rx.recv() will eventually return Err
    drop(tx);
    
    // Receive messages
    for received in rx {
        println!("Got: {}", received);
    }
}
```

**Key Insight for RuState**: The actor model eliminates most concurrency pitfalls by design. Actors don't share mutable state, so race conditions and deadlocks are much less common.

---

## The Actor Model Explained

The Actor model is a conceptual framework for building concurrent, distributed systems. RuState implements this model to provide safe, scalable concurrency.

### What is an Actor?

An actor is an independent computational entity that:

1. **Has its own state** - No other actor can directly access this state
2. **Processes messages sequentially** - One message at a time, eliminating race conditions
3. **Can send messages to other actors** - Communication happens via message passing
4. **Can create new actors** - Dynamic system composition
5. **Can change its behavior** - In response to messages (this is where state machines come in)

### Key Benefits of the Actor Model

1. **No Data Races**: Each actor owns its state exclusively
2. **No Deadlocks**: Actors don't hold locks; they process messages sequentially
3. **Fault Isolation**: If one actor fails, others continue working
4. **Scalability**: Actors can be distributed across machines
5. **Simplicity**: No need to think about locks, mutexes, or synchronization

### Actor Lifecycle in RuState

Let's trace through how actors work in RuState:

#### 1. Actor Creation

```rust
use rustate::{Actor, ActorError, ActorSystem};
use async_trait::async_trait;
use serde::{Serialize, Deserialize};

#[derive(Debug, Clone, Serialize, Deserialize)]
enum CounterEvent {
    Increment,
    Decrement,
    GetValue,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
struct CounterState {
    value: i32,
}

struct CounterActor {
    state: CounterState,
}

#[async_trait]
impl Actor for CounterActor {
    type State = CounterState;
    type Context = ();
    type Event = CounterEvent;
    type StateId = String;
    type Output = ();
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        match event {
            CounterEvent::Increment => {
                self.state.value += 1;
                println!("Counter incremented to {}", self.state.value);
            }
            CounterEvent::Decrement => {
                self.state.value -= 1;
                println!("Counter decremented to {}", self.state.value);
            }
            CounterEvent::GetValue => {
                println!("Current counter value: {}", self.state.value);
            }
        }
        Ok(())
    }
    
    // ... implement other required methods
}
```

### Why Actors Work Well with State Machines

Actors and state machines are a natural combination:

1. **State Isolation**: The actor owns the state machine's state
2. **Event Processing**: Messages become state machine events
3. **Behavior Changes**: State transitions change how the actor responds to messages
4. **Asynchronous Actions**: State machine actions can be async operations

```rust
// An actor that contains a state machine
struct StateMachineActor {
    machine: Machine<MyContext, MyEvent, MyState>,
}

#[async_trait]
impl Actor for StateMachineActor {
    async fn receive(&mut self, event: MyEvent) -> Result<(), ActorError> {
        // Forward the message to the state machine
        match self.machine.send(event) {
            Ok(_) => Ok(()),
            Err(e) => Err(ActorError::ProcessingFailed(e.to_string())),
        }
    }
}
```

This combination gives you:
- **Concurrent state machines**: Multiple state machines running simultaneously
- **Safe state management**: No race conditions or inconsistent states
- **Event-driven architecture**: Clean separation between events and state logic
- **Fault tolerance**: State machine failures don't crash other components

---

## State Machine Theory and Applications

State machines are a fundamental concept in computer science that help model systems with well-defined states and transitions. Understanding state machine theory is crucial for effectively using RuState.

### What is a State Machine?

A state machine (also called a finite state machine or FSM) is a mathematical model that describes a system that can exist in one of a finite number of states, and can transition between states based on inputs (events).

#### Real-World Examples

**Traffic Light**:
- States: Red, Yellow, Green
- Events: Timer expires
- Transitions: Red → Green → Yellow → Red

**Door Lock**:
- States: Locked, Unlocked
- Events: Key turn, Button press
- Transitions: Locked ↔ Unlocked

**TCP Connection**:
- States: Closed, Listen, SynSent, Established, etc.
- Events: SYN packet, ACK packet, FIN packet
- Transitions: Complex protocol-defined rules

### Basic State Machine Components

#### 1. States

States represent the different conditions your system can be in:

```rust
#[derive(Debug, Clone, PartialEq, Eq)]
enum TrafficLightState {
    Red,
    Yellow, 
    Green,
}
```

#### 2. Events

Events are things that happen to your system:

```rust
#[derive(Debug, Clone)]
enum TrafficLightEvent {
    TimerExpired,
    EmergencyStop,
    PowerOn,
}
```

#### 3. Transitions

Transitions define how events cause state changes:

```rust
fn handle_traffic_light_event(
    current_state: TrafficLightState, 
    event: TrafficLightEvent
) -> TrafficLightState {
    match (current_state, event) {
        (TrafficLightState::Red, TrafficLightEvent::TimerExpired) => TrafficLightState::Green,
        (TrafficLightState::Green, TrafficLightEvent::TimerExpired) => TrafficLightState::Yellow,
        (TrafficLightState::Yellow, TrafficLightEvent::TimerExpired) => TrafficLightState::Red,
        (_, TrafficLightEvent::EmergencyStop) => TrafficLightState::Red,
        (TrafficLightState::Red, TrafficLightEvent::PowerOn) => TrafficLightState::Red,
        // No transition for other combinations - stay in current state
        (state, _) => state,
    }
}
```

### State Machine Benefits

#### 1. Explicit State Management

Without state machines, state is often implicit and scattered:

```rust
// BAD: Implicit state management
struct FileProcessor {
    file_handle: Option<File>,
    is_processing: bool,
    has_errors: bool,
    bytes_processed: usize,
}
```

With state machines, state is explicit and controlled:

```rust
// GOOD: Explicit state management
#[derive(Debug, Clone, PartialEq, Eq)]
enum FileProcessorState {
    Idle,
    Processing { bytes_processed: usize },
    Error { message: String },
    Completed,
}

struct FileProcessor {
    state: FileProcessorState,
    file_handle: Option<File>,
}
```

#### 2. Preventing Invalid Transitions

State machines make impossible states unrepresentable:

```rust
// With state machines:
#[derive(Debug, Clone, PartialEq, Eq)]
enum OrderState {
    Created { order_id: String },
    Paid { order_id: String },
    Shipped { order_id: String, tracking_number: String },
    Delivered { order_id: String, delivery_date: DateTime<Utc> },
    Cancelled { order_id: String, reason: String },
}

// Now invalid states are impossible to represent!
```

#### 3. Testability

State machines are highly testable because they're deterministic:

```rust
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_traffic_light_normal_flow() {
        let mut state = TrafficLightState::Red;
        
        state = handle_traffic_light_event(state, TrafficLightEvent::TimerExpired);
        assert_eq!(state, TrafficLightState::Green);
        
        state = handle_traffic_light_event(state, TrafficLightEvent::TimerExpired);
        assert_eq!(state, TrafficLightState::Yellow);
        
        state = handle_traffic_light_event(state, TrafficLightEvent::TimerExpired);
        assert_eq!(state, TrafficLightState::Red);
    }
}
```

---


## RuState Architecture Overview

Now that we've covered the foundational concepts, let's explore how RuState implements and combines these ideas into a cohesive framework.

### High-Level Architecture

RuState consists of several interconnected components:

```
┌─────────────────────────────────────────────────────────────┐
│                    RuState Framework                        │
├─────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────────┐  │
│  │ Actor System│  │   Machine   │  │  Integration        │  │
│  │             │  │             │  │                     │  │
│  │ • ActorRef  │  │ • States    │  │ • Event Forwarding │  │
│  │ • Spawn     │  │ • Events    │  │ • Context Sharing   │  │
│  │ • System    │  │ • Actions   │  │ • Hierarchical      │  │
│  └─────────────┘  │ • Guards    │  └─────────────────────┘  │
│                   │ • Context   │                           │
│                   └─────────────┘                           │
├─────────────────────────────────────────────────────────────┤
│                    Core Traits                              │
│                                                             │
│  Actor • StateTrait • EventTrait • ActionTrait • GuardTrait │
├─────────────────────────────────────────────────────────────┤
│                  Foundation Layer                           │
│                                                             │
│      Tokio • Serde • Async-trait • Futures                 │
└─────────────────────────────────────────────────────────────┘
```

### Core Design Principles

#### 1. Type Safety First

Every component in RuState is strongly typed:

```rust
// Define your domain types
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
enum MyState {
    Idle,
    Processing,
    Completed,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
enum MyEvent {
    Start,
    Progress(u32),
    Finish,
}

#[derive(Debug, Clone, Default, Serialize, Deserialize)]
struct MyContext {
    progress: u32,
    start_time: Option<std::time::Instant>,
}

// RuState ensures type safety throughout
let machine: Machine<MyContext, MyEvent, MyState> = MachineBuilder::new("my-machine")
    // ... configuration
    .build()
    .unwrap();
```

#### 2. Async by Default

All operations in RuState are async, allowing for non-blocking execution:

```rust
#[async_trait]
impl Actor for MyActor {
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        // Can perform async operations without blocking other actors
        let data = database.fetch_data().await?;
        self.process(data).await?;
        Ok(())
    }
}
```

#### 3. Message Passing Architecture

Actors communicate only through messages, eliminating shared state issues:

```rust
// Actors never share mutable state directly
struct ActorA { state: StateA }
struct ActorB { state: StateB }

// They communicate via messages
actor_a_ref.send(MessageToA::UpdateData(data)).await?;
actor_b_ref.send(MessageToB::ProcessResult(result)).await?;
```

#### 4. Composability

Components can be combined and nested:

```rust
// Machines can contain other machines
struct ParentMachine {
    child_machines: Vec<ChildMachine>,
    coordination_state: CoordinationState,
}

// Actors can manage multiple machines
struct OrchestratorActor {
    workflow_machine: WorkflowMachine,
    monitoring_machine: MonitoringMachine,
}
```

### Component Deep Dive

#### Actor System - The Foundation

The `ActorSystem` is the root component that manages actor lifecycle:

```rust
use rustate::{ActorSystem, spawn};

#[tokio::main]
async fn main() {
    // Create the actor system
    let system = ActorSystem::new("my-application");
    
    // Spawn actors
    let counter_ref = system.spawn(CounterActor::new(), 100);
    let processor_ref = system.spawn(ProcessorActor::new(), 200);
    
    // Actors run independently and concurrently
    counter_ref.send(CounterEvent::Increment).await.unwrap();
    processor_ref.send(ProcessorEvent::Process(data)).await.unwrap();
    
    // System manages cleanup when dropped
}
```

Key responsibilities:
- **Actor spawning**: Creates new actors and assigns them unique IDs
- **Mailbox management**: Provides buffered message queues for each actor
- **Lifecycle management**: Handles actor startup, shutdown, and cleanup
- **Resource coordination**: Manages system-wide resources and configuration

#### State Machine - The Behavior Engine

The `Machine` component implements the state machine logic:

```rust
use rustate::{Machine, MachineBuilder, State, Transition, Action};

// Build a state machine declaratively
let machine = MachineBuilder::new("order-processor")
    // Define states
    .state(State::new("created"))
    .state(State::new("paid"))
    .state(State::new("shipped"))
    .state(State::new("delivered"))
    
    // Set initial state
    .initial("created")
    
    // Define transitions
    .transition(Transition::new("created", "pay", "paid"))
    .transition(Transition::new("paid", "ship", "shipped"))
    .transition(Transition::new("shipped", "deliver", "delivered"))
    
    // Add actions (side effects)
    .on_entry("paid", Action::new("send-confirmation-email", ActionType::Entry, |ctx, evt| {
        // Send confirmation email
    }))
    .on_exit("shipped", Action::new("update-tracking", ActionType::Exit, |ctx, evt| {
        // Update tracking information
    }))
    
    .build()
    .unwrap();
```

Key features:
- **Declarative configuration**: Build machines using a fluent API
- **Type-safe events**: Only valid events can trigger transitions
- **Context management**: Extended state that persists across transitions
- **Action execution**: Side effects that run during transitions
- **Guard conditions**: Logic that controls when transitions can occur

#### Integration Patterns - Cross-Component Communication

RuState provides several patterns for integrating multiple components:

##### Event Forwarding

```rust
use rustate::integration::event_forwarding::SharedMachineRef;

// Machine A forwards events to Machine B
let machine_a = MachineBuilder::new("parent")
    .on_entry("processing", Action::new("forward-to-child", ActionType::Entry, {
        let child_ref = shared_machine_b.clone();
        move |ctx, evt| {
            child_ref.send_event("child-process").unwrap();
        }
    }))
    .build()?;
```

##### Context Sharing

```rust
use rustate::integration::context_sharing::SharedContext;

// Multiple machines share context data
let shared_context = SharedContext::new();

// Machine A updates shared data
shared_context.set("status", "processing")?;

// Machine B reads shared data
if let Some(status) = shared_context.get::<String>("status") {
    println!("Current status: {}", status);
}
```

##### Hierarchical Composition

```rust
use rustate::integration::hierarchical::{ChildMachine, DefaultChildMachine};

// Parent machine manages child machines
struct ParentActor {
    parent_machine: ParentMachine,
    child_machines: Vec<Box<dyn ChildMachine>>,
}

impl ParentActor {
    async fn coordinate_children(&mut self) {
        for child in &mut self.child_machines {
            if child.is_in_final_state() {
                self.parent_machine.send("child-completed").unwrap();
            }
        }
    }
}
```

### Data Flow Architecture

Understanding how data flows through RuState helps you design effective systems:

```
External Event
      │
      ▼
┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│   ActorRef  │───▶│  Mailbox    │───▶│   Actor     │
└─────────────┘    └─────────────┘    └─────────────┘
                                              │
                                              ▼
                                    ┌─────────────┐
                                    │   Machine   │
                                    └─────────────┘
                                              │
                                              ▼
                         ┌─────────────┬─────────────┬─────────────┐
                         │   Guards    │ Transitions │   Actions   │
                         └─────────────┴─────────────┴─────────────┘
                                              │
                                              ▼
                                    ┌─────────────┐
                                    │  New State  │
                                    └─────────────┘
                                              │
                                              ▼
                                    ┌─────────────┐
                                    │ Side Effects│
                                    └─────────────┘
```

1. **External Event**: Something happens (user input, timer, network message)
2. **ActorRef**: External code sends a message to an actor
3. **Mailbox**: Message is queued for processing
4. **Actor**: Processes the message when ready
5. **Machine**: Actor delegates to its state machine
6. **Guards**: Check if transition is allowed
7. **Transitions**: Change state if guard conditions pass
8. **Actions**: Execute side effects (logging, notifications, etc.)
9. **New State**: Machine transitions to new state
10. **Side Effects**: Actions complete, potentially triggering more events

### Memory Management and Performance

RuState is designed for efficiency and safety:

#### Zero-Copy Message Passing

```rust
// Messages are moved, not copied
struct LargeData {
    buffer: Vec<u8>,  // Could be millions of bytes
}

// This transfers ownership efficiently
actor_ref.send(ProcessEvent::HandleData(large_data)).await?;
// large_data is no longer accessible here - no copy was made
```

#### Reference Counting for Shared Data

```rust
use std::sync::Arc;

// Share read-only data efficiently
let shared_config = Arc::new(ApplicationConfig::load());

// Multiple actors can access the same config
let actor1_ref = system.spawn(Actor1::new(shared_config.clone()), 100);
let actor2_ref = system.spawn(Actor2::new(shared_config.clone()), 100);
// Only one copy of config exists in memory
```

#### Backpressure and Flow Control

```rust
// Bounded mailboxes prevent memory exhaustion
let actor_ref = system.spawn(worker_actor, 1000);  // Max 1000 pending messages

// Send will block/fail when mailbox is full
match actor_ref.try_send(message) {
    Ok(()) => println!("Message sent"),
    Err(e) => println!("Mailbox full: {}", e),
}
```

### Error Handling Strategy

RuState provides multiple levels of error handling:

#### Actor-Level Errors

```rust
#[async_trait]
impl Actor for MyActor {
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        match event {
            Event::Process(data) => {
                self.process(data).await
                    .map_err(|e| ActorError::ProcessingFailed(e.to_string()))
            }
            Event::Stop => {
                Err(ActorError::Stopped)  // Signal actor should stop
            }
        }
    }
}
```

#### Machine-Level Errors

```rust
// Guards can prevent invalid transitions
let guard = Guard::new("sufficient-funds", |ctx, evt| {
    match evt {
        Event::Purchase { amount } => ctx.balance >= *amount,
        _ => true,
    }
});

// Actions can handle errors gracefully
let action = Action::new("charge-card", ActionType::Transition, |ctx, evt| {
    if let Err(e) = charge_credit_card(ctx.card_info) {
        // Log error but don't fail transition
        log::error!("Card charge failed: {}", e);
        ctx.set("payment_failed", true)?;
    }
    Ok(())
});
```

#### System-Level Recovery

```rust
// Actors can be supervised and restarted
struct SupervisorActor {
    child_refs: HashMap<ActorId, ActorRef<ChildEvent>>,
}

impl SupervisorActor {
    async fn handle_child_failure(&mut self, failed_id: ActorId) {
        // Remove failed actor
        self.child_refs.remove(&failed_id);
        
        // Spawn replacement
        let new_actor = ChildActor::new();
        let new_ref = self.system.spawn(new_actor, 100);
        self.child_refs.insert(failed_id, new_ref);
        
        log::info!("Restarted failed actor {}", failed_id);
    }
}
```

This architecture provides a solid foundation for building complex, concurrent applications while maintaining safety and performance. In the next sections, we'll dive deeper into each component and see how to use them effectively.

---

## Core Components Deep Dive

Let's explore each major component of RuState in detail, with practical examples and best practices.

### The Actor Trait

The `Actor` trait is the foundation of RuState's concurrency model. Let's examine each method and its purpose:

```rust
#[async_trait]
pub trait Actor: Send + Sync + 'static {
    type State: Send + Sync + Clone + Debug + Serialize + for<'de> Deserialize<'de>;
    type Context: Send + Sync + Clone + Default + Debug + Serialize + for<'de> Deserialize<'de>;
    type Event: Send + Sync + Debug + Serialize + for<'de> Deserialize<'de>;
    type StateId: Send + Sync + Clone + Hash + Eq + Debug + Display;
    type Output: Send + Sync + Clone + Debug + Serialize + for<'de> Deserialize<'de>;

    /// Returns the initial state of the actor
    fn initial_state(&self) -> Self::State;
    
    /// Returns the initial context
    fn initial_context(&self) -> Self::Context;
    
    /// Process an incoming event
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError>;
    
    /// Get current state for inspection
    fn current_state(&self) -> &Self::State;
    
    /// Check if actor is in a final state
    fn is_final(&self) -> bool;
    
    /// Get the output when in final state
    fn output(&self) -> Option<Self::Output>;
}
```

#### Building Your First Actor

Let's build a comprehensive example - a file processing actor:

```rust
use rustate::{Actor, ActorError};
use async_trait::async_trait;
use serde::{Serialize, Deserialize};
use std::path::PathBuf;
use tokio::fs;

#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
enum FileProcessorState {
    Idle,
    Reading { path: PathBuf },
    Processing { content: String },
    Writing { output_path: PathBuf, content: String },
    Completed { bytes_processed: usize },
    Error { message: String },
}

#[derive(Debug, Clone, Default, Serialize, Deserialize)]
struct FileProcessorContext {
    total_files_processed: usize,
    processing_start_time: Option<std::time::SystemTime>,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
enum FileProcessorEvent {
    ProcessFile { input: PathBuf, output: PathBuf },
    Reset,
    GetStats,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
struct FileProcessorOutput {
    files_processed: usize,
    total_time: std::time::Duration,
}

struct FileProcessorActor {
    state: FileProcessorState,
    context: FileProcessorContext,
}

impl FileProcessorActor {
    fn new() -> Self {
        Self {
            state: FileProcessorState::Idle,
            context: FileProcessorContext::default(),
        }
    }
    
    async fn process_content(&self, content: String) -> String {
        // Simulate processing - convert to uppercase and add metadata
        tokio::time::sleep(std::time::Duration::from_millis(100)).await;
        format!("PROCESSED: {}\nProcessed at: {:?}", content, std::time::SystemTime::now())
    }
}

#[async_trait]
impl Actor for FileProcessorActor {
    type State = FileProcessorState;
    type Context = FileProcessorContext;
    type Event = FileProcessorEvent;
    type StateId = String;
    type Output = FileProcessorOutput;
    
    fn initial_state(&self) -> Self::State {
        FileProcessorState::Idle
    }
    
    fn initial_context(&self) -> Self::Context {
        FileProcessorContext::default()
    }
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        println!("FileProcessor in state {:?} received event {:?}", self.state, event);
        
        match (&self.state, event) {
            // Can start processing from Idle state
            (FileProcessorState::Idle, FileProcessorEvent::ProcessFile { input, output }) => {
                self.context.processing_start_time = Some(std::time::SystemTime::now());
                self.state = FileProcessorState::Reading { path: input.clone() };
                
                // Actually read the file
                match fs::read_to_string(&input).await {
                    Ok(content) => {
                        self.state = FileProcessorState::Processing { content: content.clone() };
                        
                        // Process the content
                        let processed = self.process_content(content).await;
                        self.state = FileProcessorState::Writing { 
                            output_path: output.clone(), 
                            content: processed.clone() 
                        };
                        
                        // Write the result
                        match fs::write(&output, processed).await {
                            Ok(_) => {
                                self.context.total_files_processed += 1;
                                self.state = FileProcessorState::Completed { 
                                    bytes_processed: processed.len() 
                                };
                                println!("Successfully processed file: {:?} -> {:?}", input, output);
                            }
                            Err(e) => {
                                self.state = FileProcessorState::Error { 
                                    message: format!("Write error: {}", e) 
                                };
                            }
                        }
                    }
                    Err(e) => {
                        self.state = FileProcessorState::Error { 
                            message: format!("Read error: {}", e) 
                        };
                    }
                }
            }
            
            // Can reset from any state
            (_, FileProcessorEvent::Reset) => {
                self.state = FileProcessorState::Idle;
                self.context = FileProcessorContext::default();
                println!("FileProcessor reset");
            }
            
            // Can get stats from any state
            (_, FileProcessorEvent::GetStats) => {
                println!("Files processed: {}", self.context.total_files_processed);
                if let Some(start_time) = self.context.processing_start_time {
                    if let Ok(elapsed) = start_time.elapsed() {
                        println!("Processing time: {:?}", elapsed);
                    }
                }
            }
            
            // Invalid transitions
            _ => {
                return Err(ActorError::UnexpectedEvent);
            }
        }
        
        Ok(())
    }
    
    fn current_state(&self) -> &Self::State {
        &self.state
    }
    
    fn is_final(&self) -> bool {
        matches!(self.state, FileProcessorState::Completed { .. } | FileProcessorState::Error { .. })
    }
    
    fn output(&self) -> Option<Self::Output> {
        if let FileProcessorState::Completed { .. } = self.state {
            self.context.processing_start_time.and_then(|start| {
                start.elapsed().ok().map(|duration| FileProcessorOutput {
                    files_processed: self.context.total_files_processed,
                    total_time: duration,
                })
            })
        } else {
            None
        }
    }
}
```

#### Using the Actor

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    use rustate::{ActorSystem};
    use std::path::PathBuf;
    
    // Create actor system
    let system = ActorSystem::new("file-processing-system");
    
    // Create and spawn the actor
    let processor = FileProcessorActor::new();
    let processor_ref = system.spawn(processor, 100);
    
    // Create test input file
    tokio::fs::write("input.txt", "Hello, RuState!").await?;
    
    // Send processing request
    processor_ref.send(FileProcessorEvent::ProcessFile {
        input: PathBuf::from("input.txt"),
        output: PathBuf::from("output.txt"),
    }).await?;
    
    // Wait a bit for processing
    tokio::time::sleep(std::time::Duration::from_millis(200)).await;
    
    // Get stats
    processor_ref.send(FileProcessorEvent::GetStats).await?;
    
    // Check the output file was created
    let output_content = tokio::fs::read_to_string("output.txt").await?;
    println!("Output file content:\n{}", output_content);
    
    // Cleanup
    tokio::fs::remove_file("input.txt").await?;
    tokio::fs::remove_file("output.txt").await?;
    
    Ok(())
}
```

### Machine Builder - Declarative State Machine Construction

The `MachineBuilder` provides a fluent API for constructing state machines:

```rust
use rustate::{MachineBuilder, State, Transition, Action, Guard, ActionType};

// Build a comprehensive order processing machine
let order_machine = MachineBuilder::new("order-processor")
    // Define all possible states
    .state(State::new("cart"))
    .state(State::new("checkout"))
    .state(State::new("payment_processing"))
    .state(State::new("payment_failed"))
    .state(State::new("confirmed"))
    .state(State::new("shipped"))
    .state(State::new("delivered"))
    .state(State::new("cancelled"))
    
    // Set the initial state
    .initial("cart")
    
    // Define transitions between states
    .transition(Transition::new("cart", "checkout", "checkout"))
    .transition(Transition::new("checkout", "process_payment", "payment_processing"))
    .transition(Transition::new("payment_processing", "payment_success", "confirmed"))
    .transition(Transition::new("payment_processing", "payment_failed", "payment_failed"))
    .transition(Transition::new("payment_failed", "retry_payment", "payment_processing"))
    .transition(Transition::new("confirmed", "ship", "shipped"))
    .transition(Transition::new("shipped", "deliver", "delivered"))
    
    // Cancellation is possible from most states
    .transition(Transition::new("cart", "cancel", "cancelled"))
    .transition(Transition::new("checkout", "cancel", "cancelled"))
    .transition(Transition::new("payment_failed", "cancel", "cancelled"))
    
    // Add guards to control transitions
    .guard("process_payment", Guard::new("has_payment_method", |ctx, _evt| {
        ctx.get::<String>("payment_method").is_some()
    }))
    .guard("ship", Guard::new("address_provided", |ctx, _evt| {
        ctx.get::<String>("shipping_address").is_some()
    }))
    
    // Add actions for side effects
    .on_entry("payment_processing", Action::new(
        "start_payment",
        ActionType::Entry,
        |ctx, _evt| {
            println!("Starting payment processing...");
            ctx.set("payment_started_at", std::time::SystemTime::now())?;
            Ok(())
        }
    ))
    
    .on_entry("confirmed", Action::new(
        "send_confirmation",
        ActionType::Entry,
        |ctx, _evt| {
            if let Some(email) = ctx.get::<String>("customer_email") {
                println!("Sending confirmation email to: {}", email);
                // In real code, this would be an async email service call
            }
            Ok(())
        }
    ))
    
    .on_entry("shipped", Action::new(
        "generate_tracking",
        ActionType::Entry,
        |ctx, _evt| {
            let tracking_number = format!("TRK{}", rand::random::<u32>());
            ctx.set("tracking_number", tracking_number.clone())?;
            println!("Generated tracking number: {}", tracking_number);
            Ok(())
        }
    ))
    
    .on_exit("cart", Action::new(
        "finalize_cart",
        ActionType::Exit,
        |ctx, _evt| {
            println!("Finalizing cart contents...");
            ctx.set("cart_finalized_at", std::time::SystemTime::now())?;
            Ok(())
        }
    ))
    
    .build()?;
```

### Context - Extended State Management

The context holds data that persists across state transitions and can influence behavior:

```rust
use rustate::Context;
use serde_json::json;

// Context usage example
let mut ctx = Context::new();

// Set various types of data
ctx.set("customer_id", 12345u32)?;
ctx.set("customer_email", "customer@example.com".to_string())?;
ctx.set("cart_items", vec!["item1", "item2", "item3"])?;
ctx.set("total_amount", 99.99f64)?;

// Complex data structures
ctx.set("shipping_address", json!({
    "street": "123 Main St",
    "city": "Anytown",
    "state": "CA",
    "zip": "12345"
}))?;

// Retrieve data with type safety
let customer_id: u32 = ctx.get("customer_id").unwrap_or(0);
let email: String = ctx.get("customer_email").unwrap_or_default();

// Check if data exists
if ctx.contains("payment_method") {
    println!("Payment method is set");
}

// Remove data
ctx.remove("temporary_data");

// Iterate over all data
for (key, value) in ctx.iter() {
    println!("{}: {:?}", key, value);
}
```

### Events and Event Traits

Events drive state machine transitions and can carry data:

```rust
use rustate::{Event, EventTrait, IntoEvent};
use serde::{Serialize, Deserialize};

// Define domain events
#[derive(Debug, Clone, Serialize, Deserialize)]
enum OrderEvent {
    AddItem { product_id: String, quantity: u32 },
    RemoveItem { product_id: String },
    Checkout { payment_method: String },
    ProcessPayment,
    PaymentSuccess { transaction_id: String },
    PaymentFailed { error_code: String, retry_after: Option<u64> },
    Ship { carrier: String },
    Deliver { signature: String },
    Cancel { reason: String },
}

// Implement EventTrait for custom behavior
impl EventTrait for OrderEvent {
    fn event_type(&self) -> &str {
        match self {
            OrderEvent::AddItem { .. } => "ADD_ITEM",
            OrderEvent::RemoveItem { .. } => "REMOVE_ITEM",
            OrderEvent::Checkout { .. } => "CHECKOUT",
            OrderEvent::ProcessPayment => "PROCESS_PAYMENT",
            OrderEvent::PaymentSuccess { .. } => "PAYMENT_SUCCESS",
            OrderEvent::PaymentFailed { .. } => "PAYMENT_FAILED",
            OrderEvent::Ship { .. } => "SHIP",
            OrderEvent::Deliver { .. } => "DELIVER",
            OrderEvent::Cancel { .. } => "CANCEL",
        }
    }
    
    fn payload(&self) -> Option<&serde_json::Value> {
        // For events with complex data, you might serialize them
        None // Simplified for this example
    }
    
    fn name(&self) -> &str {
        self.event_type()
    }
}

// Implement IntoEvent for convenient conversion
impl IntoEvent for OrderEvent {
    fn into_event(self) -> Event {
        Event::new(self.event_type(), Some(serde_json::to_value(self).unwrap()))
    }
}

// Usage in actions and guards
fn handle_add_item_event(ctx: &mut Context, event: &OrderEvent) -> Result<(), Box<dyn std::error::Error>> {
    if let OrderEvent::AddItem { product_id, quantity } = event {
        // Get current cart
        let mut cart: Vec<serde_json::Value> = ctx.get("cart_items").unwrap_or_default();
        
        // Add the item
        cart.push(json!({
            "product_id": product_id,
            "quantity": quantity,
            "added_at": std::time::SystemTime::now()
        }));
        
        // Update cart in context
        ctx.set("cart_items", cart)?;
        
        println!("Added {} x {} to cart", quantity, product_id);
    }
    Ok(())
}
```

### Actions - Side Effects and Business Logic

Actions execute business logic during state transitions:

```rust
use rustate::{Action, ActionType};

// Entry action - runs when entering a state
let validate_cart_action = Action::new(
    "validate_cart",
    ActionType::Entry,
    |ctx, _evt| {
        let cart_items: Vec<serde_json::Value> = ctx.get("cart_items").unwrap_or_default();
        
        if cart_items.is_empty() {
            return Err("Cannot checkout with empty cart".into());
        }
        
        // Validate each item
        let mut total = 0.0;
        for item in &cart_items {
            if let Some(price) = item.get("price").and_then(|p| p.as_f64()) {
                if let Some(quantity) = item.get("quantity").and_then(|q| q.as_u64()) {
                    total += price * quantity as f64;
                }
            }
        }
        
        ctx.set("cart_total", total)?;
        ctx.set("cart_validated_at", std::time::SystemTime::now())?;
        
        println!("Cart validated. Total: ${:.2}", total);
        Ok(())
    }
);

// Transition action - runs during state transition
let process_payment_action = Action::new(
    "process_payment",
    ActionType::Transition,
    |ctx, evt| {
        // Extract payment details from context
        let payment_method: String = ctx.get("payment_method").unwrap_or_default();
        let amount: f64 = ctx.get("cart_total").unwrap_or(0.0);
        
        println!("Processing payment of ${:.2} via {}", amount, payment_method);
        
        // Simulate payment processing
        ctx.set("payment_processing_started", std::time::SystemTime::now())?;
        ctx.set("payment_status", "processing")?;
        
        // In real code, this would call a payment service
        // For demo, we'll randomly succeed or fail
        let success = rand::random::<f64>() > 0.3; // 70% success rate
        
        if success {
            let transaction_id = format!("txn_{}", rand::random::<u32>());
            ctx.set("transaction_id", transaction_id.clone())?;
            ctx.set("payment_status", "completed")?;
            println!("Payment successful. Transaction ID: {}", transaction_id);
        } else {
            ctx.set("payment_status", "failed")?;
            ctx.set("payment_error", "Insufficient funds")?;
            println!("Payment failed: Insufficient funds");
        }
        
        Ok(())
    }
);

// Exit action - runs when leaving a state
let cleanup_payment_action = Action::new(
    "cleanup_payment",
    ActionType::Exit,
    |ctx, _evt| {
        // Clear sensitive payment data when leaving payment processing state
        ctx.remove("payment_processing_temp_data");
        ctx.set("payment_processing_completed", std::time::SystemTime::now())?;
        
        println!("Payment processing cleanup completed");
        Ok(())
    }
);

// Async action example (when you need to perform I/O)
let send_notification_action = Action::new(
    "send_notification",
    ActionType::Entry,
    |ctx, _evt| {
        // In a real async action, you might:
        // - Send HTTP requests
        // - Write to databases
        // - Send emails
        // - Update external services
        
        if let Some(customer_email) = ctx.get::<String>("customer_email") {
            println!("Sending notification to: {}", customer_email);
            
            // Simulate async work
            // Note: Actions in RuState are currently sync, but you can spawn
            // async tasks or use channels to communicate with async components
            
            ctx.set("notification_sent_at", std::time::SystemTime::now())?;
        }
        
        Ok(())
    }
);
```

### Guards - Conditional Logic

Guards control whether transitions are allowed to occur:

```rust
use rustate::Guard;

// Simple boolean guard
let has_items_guard = Guard::new("has_items", |ctx, _evt| {
    let cart_items: Vec<serde_json::Value> = ctx.get("cart_items").unwrap_or_default();
    !cart_items.is_empty()
});

// Guard with event data
let valid_payment_guard = Guard::new("valid_payment", |ctx, evt| {
    // Check if payment method is provided
    let has_payment_method = ctx.get::<String>("payment_method").is_some();
    
    // Check if amount is reasonable
    let amount: f64 = ctx.get("cart_total").unwrap_or(0.0);
    let amount_valid = amount > 0.0 && amount < 10000.0; // Max $10k
    
    // Check customer verification if amount is high
    let customer_verified = if amount > 1000.0 {
        ctx.get::<bool>("customer_verified").unwrap_or(false)
    } else {
        true // Don't require verification for small amounts
    };
    
    has_payment_method && amount_valid && customer_verified
});

// Time-based guard
let business_hours_guard = Guard::new("business_hours", |_ctx, _evt| {
    use chrono::{Utc, Timelike};
    let now = Utc::now();
    let hour = now.hour();
    
    // Only allow processing during business hours (9 AM - 5 PM UTC)
    hour >= 9 && hour < 17
});

// Complex conditional guard
let retry_allowed_guard = Guard::new("retry_allowed", |ctx, evt| {
    // Get retry count
    let retry_count: u32 = ctx.get("retry_count").unwrap_or(0);
    let max_retries = 3;
    
    // Check if we haven't exceeded max retries
    if retry_count >= max_retries {
        return false;
    }
    
    // Check if enough time has passed since last attempt
    if let Some(last_attempt) = ctx.get::<std::time::SystemTime>("last_payment_attempt") {
        if let Ok(elapsed) = last_attempt.elapsed() {
            // Require at least 30 seconds between attempts
            return elapsed.as_secs() >= 30;
        }
    }
    
    true
});

// Using guards in machine builder
let machine_with_guards = MachineBuilder::new("guarded-machine")
    .state(State::new("cart"))
    .state(State::new("checkout"))
    .state(State::new("payment"))
    
    .transition(Transition::new("cart", "checkout", "checkout"))
    .transition(Transition::new("checkout", "pay", "payment"))
    
    // Apply guards to specific transitions
    .guard("checkout", has_items_guard)
    .guard("pay", valid_payment_guard)
    .guard("pay", business_hours_guard)
    
    .build()?;
```

This comprehensive overview of RuState's core components provides the foundation for building complex, reliable state machines. In the next section, we'll put these components together to build complete applications.

---


## Your First RuState Program

Let's build a complete RuState application step by step. We'll create a simple task management system that demonstrates all the key concepts.

### Project Setup

First, create a new Rust project and add RuState as a dependency:

```bash
cargo new rustate_tutorial
cd rustate_tutorial
```

Add to your `Cargo.toml`:

```toml
[dependencies]
rustate = { path = "../../apps/rustate" }  # Adjust path as needed
tokio = { version = "1", features = ["full"] }
serde = { version = "1.0", features = ["derive"] }
serde_json = "1.0"
uuid = { version = "1.0", features = ["v4"] }
chrono = { version = "0.4", features = ["serde"] }
```

### Step 1: Define Your Domain

Start by defining the core types for your task management system:

```rust
// src/main.rs
use rustate::{Actor, ActorError, ActorSystem, Machine, MachineBuilder};
use rustate::{State, Transition, Action, Guard, ActionType, Context};
use async_trait::async_trait;
use serde::{Serialize, Deserialize};
use std::collections::HashMap;
use uuid::Uuid;
use chrono::{DateTime, Utc};

// Define the possible states of a task
#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
enum TaskState {
    Created,
    InProgress,
    Blocked,
    Completed,
    Cancelled,
}

impl std::fmt::Display for TaskState {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        write!(f, "{:?}", self)
    }
}

// Define events that can happen to tasks
#[derive(Debug, Clone, Serialize, Deserialize)]
enum TaskEvent {
    Start,
    Block { reason: String },
    Unblock,
    Complete,
    Cancel { reason: String },
    UpdateDescription { new_description: String },
    AssignTo { assignee: String },
}

// Define the task context (extended state)
#[derive(Debug, Clone, Default, Serialize, Deserialize)]
struct TaskContext {
    id: Option<Uuid>,
    title: String,
    description: String,
    assignee: Option<String>,
    created_at: Option<DateTime<Utc>>,
    started_at: Option<DateTime<Utc>>,
    completed_at: Option<DateTime<Utc>>,
    blocked_reason: Option<String>,
    cancel_reason: Option<String>,
}

// Define the output when task reaches final state
#[derive(Debug, Clone, Serialize, Deserialize)]
struct TaskOutput {
    task_id: Uuid,
    final_state: TaskState,
    duration: Option<chrono::Duration>,
    summary: String,
}
```

### Step 2: Build the State Machine

Create a function to build the task state machine:

```rust
fn build_task_machine() -> Result<Machine<TaskContext, TaskEvent, TaskState>, Box<dyn std::error::Error>> {
    use rustate::{Event, EventTrait, IntoEvent};
    
    let machine = MachineBuilder::new("task-manager")
        // Define all possible states
        .state(State::new("Created"))
        .state(State::new("InProgress"))
        .state(State::new("Blocked"))
        .state(State::new("Completed"))
        .state(State::new("Cancelled"))
        
        // Set initial state
        .initial("Created")
        
        // Define transitions
        .transition(Transition::new("Created", "Start", "InProgress"))
        .transition(Transition::new("InProgress", "Block", "Blocked"))
        .transition(Transition::new("Blocked", "Unblock", "InProgress"))
        .transition(Transition::new("InProgress", "Complete", "Completed"))
        
        // Cancellation is possible from any non-final state
        .transition(Transition::new("Created", "Cancel", "Cancelled"))
        .transition(Transition::new("InProgress", "Cancel", "Cancelled"))
        .transition(Transition::new("Blocked", "Cancel", "Cancelled"))
        
        // Add guards to control transitions
        .guard("Start", Guard::new("has_assignee", |ctx, _evt| {
            ctx.get::<String>("assignee").is_some()
        }))
        
        .guard("Complete", Guard::new("has_description", |ctx, _evt| {
            let desc: String = ctx.get("description").unwrap_or_default();
            !desc.trim().is_empty()
        }))
        
        // Add actions for side effects
        .on_entry("Created", Action::new(
            "initialize_task",
            ActionType::Entry,
            |ctx, _evt| {
                let task_id = Uuid::new_v4();
                let now = Utc::now();
                
                ctx.set("id", task_id)?;
                ctx.set("created_at", now)?;
                
                println!("📝 Task created with ID: {}", task_id);
                Ok(())
            }
        ))
        
        .on_entry("InProgress", Action::new(
            "start_task",
            ActionType::Entry,
            |ctx, _evt| {
                let now = Utc::now();
                ctx.set("started_at", now)?;
                
                if let Some(assignee) = ctx.get::<String>("assignee") {
                    println!("🚀 Task started by: {}", assignee);
                } else {
                    println!("🚀 Task started");
                }
                Ok(())
            }
        ))
        
        .on_entry("Blocked", Action::new(
            "log_block",
            ActionType::Entry,
            |ctx, evt| {
                if let TaskEvent::Block { reason } = evt {
                    ctx.set("blocked_reason", reason.clone())?;
                    println!("🚫 Task blocked: {}", reason);
                }
                Ok(())
            }
        ))
        
        .on_entry("Completed", Action::new(
            "complete_task",
            ActionType::Entry,
            |ctx, _evt| {
                let now = Utc::now();
                ctx.set("completed_at", now)?;
                
                // Calculate duration if we have start time
                if let Some(started_at) = ctx.get::<DateTime<Utc>>("started_at") {
                    let duration = now - started_at;
                    ctx.set("duration", duration)?;
                    println!("✅ Task completed in {} minutes", duration.num_minutes());
                } else {
                    println!("✅ Task completed");
                }
                Ok(())
            }
        ))
        
        .on_entry("Cancelled", Action::new(
            "cancel_task",
            ActionType::Entry,
            |ctx, evt| {
                if let TaskEvent::Cancel { reason } = evt {
                    ctx.set("cancel_reason", reason.clone())?;
                    println!("❌ Task cancelled: {}", reason);
                }
                Ok(())
            }
        ))
        
        // Add transition actions for updates
        .on_transition("UpdateDescription", Action::new(
            "update_description",
            ActionType::Transition,
            |ctx, evt| {
                if let TaskEvent::UpdateDescription { new_description } = evt {
                    ctx.set("description", new_description.clone())?;
                    println!("📝 Description updated: {}", new_description);
                }
                Ok(())
            }
        ))
        
        .on_transition("AssignTo", Action::new(
            "assign_task",
            ActionType::Transition,
            |ctx, evt| {
                if let TaskEvent::AssignTo { assignee } = evt {
                    ctx.set("assignee", assignee.clone())?;
                    println!("👤 Task assigned to: {}", assignee);
                }
                Ok(())
            }
        ))
        
        .build()?;
    
    Ok(machine)
}
```

### Step 3: Create the Task Actor

Now create an actor that manages a single task using the state machine:

```rust
struct TaskActor {
    machine: Machine<TaskContext, TaskEvent, TaskState>,
}

impl TaskActor {
    fn new(title: String) -> Result<Self, Box<dyn std::error::Error>> {
        let mut machine = build_task_machine()?;
        
        // Initialize the context with task title
        let mut context = TaskContext::default();
        context.title = title;
        machine.set_context(context);
        
        Ok(Self { machine })
    }
}

#[async_trait]
impl Actor for TaskActor {
    type State = TaskState;
    type Context = TaskContext;
    type Event = TaskEvent;
    type StateId = String;
    type Output = TaskOutput;
    
    fn initial_state(&self) -> Self::State {
        TaskState::Created
    }
    
    fn initial_context(&self) -> Self::Context {
        TaskContext::default()
    }
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        println!("TaskActor received event: {:?}", event);
        
        // Handle events that don't cause state transitions
        match &event {
            TaskEvent::UpdateDescription { .. } | TaskEvent::AssignTo { .. } => {
                // These events can happen in any state and don't cause transitions
                self.machine.handle_event(event)
                    .map_err(|e| ActorError::ProcessingFailed(e.to_string()))?;
                return Ok(());
            }
            _ => {}
        }
        
        // Handle state-changing events
        match self.machine.send_event(event) {
            Ok(_) => {
                println!("Task is now in state: {:?}", self.machine.current_state());
                Ok(())
            }
            Err(e) => {
                println!("Failed to process event: {}", e);
                Err(ActorError::ProcessingFailed(e.to_string()))
            }
        }
    }
    
    fn current_state(&self) -> &Self::State {
        self.machine.current_state()
    }
    
    fn is_final(&self) -> bool {
        matches!(
            self.machine.current_state(),
            TaskState::Completed | TaskState::Cancelled
        )
    }
    
    fn output(&self) -> Option<Self::Output> {
        if self.is_final() {
            let context = self.machine.context();
            let task_id = context.get::<Uuid>("id")?;
            let final_state = self.machine.current_state().clone();
            
            let duration = if let (Some(started), Some(completed)) = (
                context.get::<DateTime<Utc>>("started_at"),
                context.get::<DateTime<Utc>>("completed_at")
            ) {
                Some(completed - started)
            } else {
                None
            };
            
            let summary = match final_state {
                TaskState::Completed => format!("Task '{}' completed successfully", context.title),
                TaskState::Cancelled => {
                    let reason = context.get::<String>("cancel_reason").unwrap_or_default();
                    format!("Task '{}' cancelled: {}", context.title, reason)
                }
                _ => format!("Task '{}' in final state: {:?}", context.title, final_state),
            };
            
            Some(TaskOutput {
                task_id,
                final_state,
                duration,
                summary,
            })
        } else {
            None
        }
    }
}
```

### Step 4: Create a Task Manager Actor

Create a higher-level actor that manages multiple tasks:

```rust
use std::collections::HashMap;

struct TaskManagerActor {
    tasks: HashMap<Uuid, rustate::ActorRef<TaskEvent>>,
    task_count: usize,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
enum ManagerEvent {
    CreateTask { title: String },
    AssignTask { task_id: Uuid, assignee: String },
    StartTask { task_id: Uuid },
    CompleteTask { task_id: Uuid },
    CancelTask { task_id: Uuid, reason: String },
    ListTasks,
    GetTaskStatus { task_id: Uuid },
}

impl TaskManagerActor {
    fn new() -> Self {
        Self {
            tasks: HashMap::new(),
            task_count: 0,
        }
    }
}

#[async_trait]
impl Actor for TaskManagerActor {
    type State = String;
    type Context = ();
    type Event = ManagerEvent;
    type StateId = String;
    type Output = ();
    
    fn initial_state(&self) -> Self::State {
        "Running".to_string()
    }
    
    fn initial_context(&self) -> Self::Context {
        ()
    }
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        match event {
            ManagerEvent::CreateTask { title } => {
                // Create new task actor
                match TaskActor::new(title.clone()) {
                    Ok(task_actor) => {
                        // In a real implementation, you'd get the actor system reference
                        // For this example, we'll simulate it
                        self.task_count += 1;
                        println!("📋 Created task: '{}' (Total tasks: {})", title, self.task_count);
                    }
                    Err(e) => {
                        println!("Failed to create task: {}", e);
                        return Err(ActorError::ProcessingFailed(e.to_string()));
                    }
                }
            }
            
            ManagerEvent::ListTasks => {
                println!("📋 Total tasks managed: {}", self.task_count);
                println!("📋 Active task actors: {}", self.tasks.len());
            }
            
            ManagerEvent::GetTaskStatus { task_id } => {
                if self.tasks.contains_key(&task_id) {
                    println!("Task {} is being managed", task_id);
                } else {
                    println!("Task {} not found", task_id);
                }
            }
            
            // For other events, we'd forward them to the appropriate task actor
            _ => {
                println!("Manager received event: {:?}", event);
            }
        }
        
        Ok(())
    }
    
    fn current_state(&self) -> &Self::State {
        &"Running".to_string()
    }
    
    fn is_final(&self) -> bool {
        false
    }
    
    fn output(&self) -> Option<Self::Output> {
        None
    }
}
```

### Step 5: Put It All Together

Now let's create the main function that demonstrates the complete system:

```rust
#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    println!("🚀 Starting RuState Task Management System\n");
    
    // Create the actor system
    let system = ActorSystem::new("task-management-system");
    
    // Create and spawn the task manager
    let manager = TaskManagerActor::new();
    let manager_ref = system.spawn(manager, 100);
    
    // Create a sample task
    let task1 = TaskActor::new("Implement user authentication".to_string())?;
    let task1_ref = system.spawn(task1, 100);
    
    let task2 = TaskActor::new("Write documentation".to_string())?;
    let task2_ref = system.spawn(task2, 100);
    
    // Demonstrate the task lifecycle
    println!("=== Task 1 Lifecycle ===");
    
    // Assign the task
    task1_ref.send(TaskEvent::AssignTo {
        assignee: "Alice".to_string()
    }).await?;
    
    // Add description
    task1_ref.send(TaskEvent::UpdateDescription {
        new_description: "Implement JWT-based authentication system".to_string()
    }).await?;
    
    // Start the task
    task1_ref.send(TaskEvent::Start).await?;
    
    // Simulate some work time
    tokio::time::sleep(std::time::Duration::from_millis(100)).await;
    
    // Block the task
    task1_ref.send(TaskEvent::Block {
        reason: "Waiting for security review".to_string()
    }).await?;
    
    // Unblock and continue
    tokio::time::sleep(std::time::Duration::from_millis(50)).await;
    task1_ref.send(TaskEvent::Unblock).await?;
    
    // Complete the task
    tokio::time::sleep(std::time::Duration::from_millis(100)).await;
    task1_ref.send(TaskEvent::Complete).await?;
    
    println!("\n=== Task 2 Lifecycle ===");
    
    // Demonstrate cancellation
    task2_ref.send(TaskEvent::AssignTo {
        assignee: "Bob".to_string()
    }).await?;
    
    task2_ref.send(TaskEvent::UpdateDescription {
        new_description: "Write comprehensive user guide".to_string()
    }).await?;
    
    task2_ref.send(TaskEvent::Start).await?;
    
    // Cancel the task
    tokio::time::sleep(std::time::Duration::from_millis(50)).await;
    task2_ref.send(TaskEvent::Cancel {
        reason: "Requirements changed".to_string()
    }).await?;
    
    // Demonstrate manager functionality
    println!("\n=== Manager Operations ===");
    manager_ref.send(ManagerEvent::CreateTask {
        title: "Design new UI".to_string()
    }).await?;
    
    manager_ref.send(ManagerEvent::ListTasks).await?;
    
    // Give actors time to process all messages
    tokio::time::sleep(std::time::Duration::from_millis(200)).await;
    
    println!("\n✨ Task Management System Demo Complete!");
    
    Ok(())
}
```

### Step 6: Run Your Program

Run your program to see the complete task management system in action:

```bash
cargo run
```

You should see output like:

```
🚀 Starting RuState Task Management System

=== Task 1 Lifecycle ===
📝 Task created with ID: 550e8400-e29b-41d4-a716-446655440000
👤 Task assigned to: Alice
📝 Description updated: Implement JWT-based authentication system
TaskActor received event: Start
🚀 Task started by: Alice
Task is now in state: InProgress
TaskActor received event: Block
🚫 Task blocked: Waiting for security review
Task is now in state: Blocked
TaskActor received event: Unblock
Task is now in state: InProgress
TaskActor received event: Complete
✅ Task completed in 2 minutes
Task is now in state: Completed

=== Task 2 Lifecycle ===
📝 Task created with ID: 6ba7b810-9dad-11d1-80b4-00c04fd430c8
👤 Task assigned to: Bob
📝 Description updated: Write comprehensive user guide
TaskActor received event: Start
🚀 Task started by: Bob
Task is now in state: InProgress
TaskActor received event: Cancel
❌ Task cancelled: Requirements changed
Task is now in state: Cancelled

=== Manager Operations ===
📋 Created task: 'Design new UI' (Total tasks: 1)
📋 Total tasks managed: 1
📋 Active task actors: 0

✨ Task Management System Demo Complete!
```

### What You've Learned

This tutorial demonstrates several key RuState concepts:

1. **Type-Safe State Machines**: States, events, and context are all strongly typed
2. **Actor-Based Concurrency**: Multiple tasks run independently without interfering
3. **Event-Driven Architecture**: All changes happen through well-defined events
4. **Guardrails**: Guards prevent invalid state transitions
5. **Side Effects**: Actions provide hooks for business logic and logging
6. **Hierarchical Design**: Task manager coordinates multiple task actors
7. **Async Processing**: All operations are non-blocking

### Next Steps

Try extending this example:

1. **Add persistence**: Save task state to a database
2. **Add networking**: Accept tasks via HTTP API
3. **Add more states**: Add "Review", "Testing", "Deployed" states
4. **Add time tracking**: Implement detailed time tracking
5. **Add notifications**: Send email/Slack notifications on state changes
6. **Add hierarchical tasks**: Implement subtasks and dependencies

This foundation will serve you well as you build more complex RuState applications!

---

## Building Complex State Machines

Now that you understand the basics, let's explore advanced state machine patterns and how to handle complex business logic.

### Hierarchical State Machines

Real-world applications often have nested behaviors. For example, a media player has overall states (Stopped, Playing, Paused) but when Playing, it might have sub-states (Normal, FastForward, Rewind).

```rust
use rustate::{MachineBuilder, State, Transition, Action, Guard, ActionType};
use serde::{Serialize, Deserialize};

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
enum MediaPlayerState {
    Stopped,
    Playing(PlaybackMode),
    Paused,
    Error { code: u32 },
}

#[derive(Debug, Clone, PartialEq, Eq, Hash, Serialize, Deserialize)]
enum PlaybackMode {
    Normal,
    FastForward,
    Rewind,
    Shuffle,
}

#[derive(Debug, Clone, Serialize, Deserialize)]
enum MediaEvent {
    Play,
    Pause,
    Stop,
    FastForward,
    Rewind,
    NormalSpeed,
    ToggleShuffle,
    LoadFile { path: String },
    Error { code: u32, message: String },
    SeekTo { position: u64 },
}

#[derive(Debug, Clone, Default, Serialize, Deserialize)]
struct MediaContext {
    current_file: Option<String>,
    position: u64,        // Current position in milliseconds
    duration: u64,        // Total duration in milliseconds
    volume: f32,          // 0.0 to 1.0
    playlist: Vec<String>,
    current_track: usize,
    shuffle_enabled: bool,
    error_message: Option<String>,
}

impl std::fmt::Display for MediaPlayerState {
    fn fmt(&self, f: &mut std::fmt::Formatter<'_>) -> std::fmt::Result {
        match self {
            MediaPlayerState::Stopped => write!(f, "Stopped"),
            MediaPlayerState::Playing(mode) => write!(f, "Playing({:?})", mode),
            MediaPlayerState::Paused => write!(f, "Paused"),
            MediaPlayerState::Error { code } => write!(f, "Error({})", code),
        }
    }
}

fn build_media_player_machine() -> Result<Machine<MediaContext, MediaEvent, MediaPlayerState>, Box<dyn std::error::Error>> {
    let machine = MachineBuilder::new("media-player")
        // Define main states
        .state(State::new("Stopped"))
        .state(State::new("Playing"))
        .state(State::new("Paused"))
        .state(State::new("Error"))
        
        .initial("Stopped")
        
        // Main state transitions
        .transition(Transition::new("Stopped", "Play", "Playing"))
        .transition(Transition::new("Playing", "Pause", "Paused"))
        .transition(Transition::new("Paused", "Play", "Playing"))
        .transition(Transition::new("Playing", "Stop", "Stopped"))
        .transition(Transition::new("Paused", "Stop", "Stopped"))
        
        // Error handling
        .transition(Transition::new("*", "Error", "Error"))  // From any state
        .transition(Transition::new("Error", "Stop", "Stopped"))
        
        // Guards for valid operations
        .guard("Play", Guard::new("has_media", |ctx, _evt| {
            ctx.get::<String>("current_file").is_some()
        }))
        
        // Actions for state changes
        .on_entry("Playing", Action::new(
            "start_playback",
            ActionType::Entry,
            |ctx, _evt| {
                println!("🎵 Starting playback");
                if let Some(file) = ctx.get::<String>("current_file") {
                    println!("   Playing: {}", file);
                }
                
                // Initialize playback mode if not set
                if ctx.get::<PlaybackMode>("playback_mode").is_none() {
                    ctx.set("playback_mode", PlaybackMode::Normal)?;
                }
                
                Ok(())
            }
        ))
        
        .on_entry("Paused", Action::new(
            "pause_playback", 
            ActionType::Entry,
            |ctx, _evt| {
                println!("⏸️ Playback paused at position: {}ms", 
                        ctx.get::<u64>("position").unwrap_or(0));
                Ok(())
            }
        ))
        
        .on_entry("Stopped", Action::new(
            "stop_playback",
            ActionType::Entry,
            |ctx, _evt| {
                println!("⏹️ Playback stopped");
                ctx.set("position", 0u64)?;
                Ok(())
            }
        ))
        
        .on_entry("Error", Action::new(
            "handle_error",
            ActionType::Entry,
            |ctx, evt| {
                if let MediaEvent::Error { code, message } = evt {
                    ctx.set("error_code", *code)?;
                    ctx.set("error_message", message.clone())?;
                    println!("❌ Media player error {}: {}", code, message);
                }
                Ok(())
            }
        ))
        
        // Handle sub-state transitions for playback modes
        .on_transition("FastForward", Action::new(
            "set_fast_forward",
            ActionType::Transition,
            |ctx, _evt| {
                ctx.set("playback_mode", PlaybackMode::FastForward)?;
                println!("⏩ Fast forward mode");
                Ok(())
            }
        ))
        
        .on_transition("Rewind", Action::new(
            "set_rewind",
            ActionType::Transition,
            |ctx, _evt| {
                ctx.set("playback_mode", PlaybackMode::Rewind)?;
                println!("⏪ Rewind mode");
                Ok(())
            }
        ))
        
        .on_transition("NormalSpeed", Action::new(
            "set_normal_speed",
            ActionType::Transition,
            |ctx, _evt| {
                ctx.set("playback_mode", PlaybackMode::Normal)?;
                println!("▶️ Normal playback speed");
                Ok(())
            }
        ))
        
        .on_transition("ToggleShuffle", Action::new(
            "toggle_shuffle",
            ActionType::Transition,
            |ctx, _evt| {
                let current_shuffle = ctx.get::<bool>("shuffle_enabled").unwrap_or(false);
                let new_shuffle = !current_shuffle;
                ctx.set("shuffle_enabled", new_shuffle)?;
                
                if new_shuffle {
                    ctx.set("playback_mode", PlaybackMode::Shuffle)?;
                    println!("🔀 Shuffle enabled");
                } else {
                    ctx.set("playback_mode", PlaybackMode::Normal)?;
                    println!("🔁 Shuffle disabled");
                }
                Ok(())
            }
        ))
        
        .on_transition("LoadFile", Action::new(
            "load_media_file",
            ActionType::Transition,
            |ctx, evt| {
                if let MediaEvent::LoadFile { path } = evt {
                    // Simulate loading file metadata
                    ctx.set("current_file", path.clone())?;
                    ctx.set("duration", 180000u64)?; // 3 minutes
                    ctx.set("position", 0u64)?;
                    
                    println!("📁 Loaded media file: {}", path);
                    println!("   Duration: 3:00");
                }
                Ok(())
            }
        ))
        
        .on_transition("SeekTo", Action::new(
            "seek_position",
            ActionType::Transition,
            |ctx, evt| {
                if let MediaEvent::SeekTo { position } = evt {
                    let duration = ctx.get::<u64>("duration").unwrap_or(0);
                    let new_position = (*position).min(duration);
                    
                    ctx.set("position", new_position)?;
                    
                    let mins = new_position / 60000;
                    let secs = (new_position % 60000) / 1000;
                    println!("⏭️ Seeked to position: {}:{:02}", mins, secs);
                }
                Ok(())
            }
        ))
        
        .build()?;
    
    Ok(machine)
}
```

### Using the Hierarchical Media Player

```rust
struct MediaPlayerActor {
    machine: Machine<MediaContext, MediaEvent, MediaPlayerState>,
}

impl MediaPlayerActor {
    fn new() -> Result<Self, Box<dyn std::error::Error>> {
        let machine = build_media_player_machine()?;
        Ok(Self { machine })
    }
}

#[async_trait]
impl Actor for MediaPlayerActor {
    type State = MediaPlayerState;
    type Context = MediaContext;
    type Event = MediaEvent;
    type StateId = String;
    type Output = ();
    
    fn initial_state(&self) -> Self::State {
        MediaPlayerState::Stopped
    }
    
    fn initial_context(&self) -> Self::Context {
        MediaContext::default()
    }
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        // Handle playback mode changes within Playing state
        if let MediaPlayerState::Playing(_) = self.machine.current_state() {
            match &event {
                MediaEvent::FastForward | MediaEvent::Rewind | 
                MediaEvent::NormalSpeed | MediaEvent::ToggleShuffle => {
                    // These events change sub-state but don't cause main state transitions
                    self.machine.handle_event(event)
                        .map_err(|e| ActorError::ProcessingFailed(e.to_string()))?;
                    return Ok(());
                }
                _ => {}
            }
        }
        
        // Handle events that don't cause state transitions
        match &event {
            MediaEvent::LoadFile { .. } | MediaEvent::SeekTo { .. } => {
                self.machine.handle_event(event)
                    .map_err(|e| ActorError::ProcessingFailed(e.to_string()))?;
                return Ok(());
            }
            _ => {}
        }
        
        // Handle main state transitions
        match self.machine.send_event(event) {
            Ok(_) => {
                println!("Media player state: {}", self.machine.current_state());
                Ok(())
            }
            Err(e) => {
                // Send error event to transition to error state
                let _ = self.machine.send_event(MediaEvent::Error {
                    code: 500,
                    message: e.to_string(),
                });
                Err(ActorError::ProcessingFailed(e.to_string()))
            }
        }
    }
    
    fn current_state(&self) -> &Self::State {
        self.machine.current_state()
    }
    
    fn is_final(&self) -> bool {
        matches!(self.machine.current_state(), MediaPlayerState::Error { .. })
    }
    
    fn output(&self) -> Option<Self::Output> {
        None
    }
}

// Demo usage
#[tokio::main]
async fn demo_media_player() -> Result<(), Box<dyn std::error::Error>> {
    let system = ActorSystem::new("media-system");
    
    let player = MediaPlayerActor::new()?;
    let player_ref = system.spawn(player, 100);
    
    // Load a file
    player_ref.send(MediaEvent::LoadFile {
        path: "song.mp3".to_string()
    }).await?;
    
    // Start playing
    player_ref.send(MediaEvent::Play).await?;
    
    // Change playback modes
    tokio::time::sleep(std::time::Duration::from_millis(50)).await;
    player_ref.send(MediaEvent::FastForward).await?;
    
    tokio::time::sleep(std::time::Duration::from_millis(50)).await;
    player_ref.send(MediaEvent::NormalSpeed).await?;
    
    // Seek to a position
    player_ref.send(MediaEvent::SeekTo { position: 90000 }).await?; // 1:30
    
    // Enable shuffle
    player_ref.send(MediaEvent::ToggleShuffle).await?;
    
    // Pause and resume
    player_ref.send(MediaEvent::Pause).await?;
    tokio::time::sleep(std::time::Duration::from_millis(50)).await;
    player_ref.send(MediaEvent::Play).await?;
    
    // Stop
    player_ref.send(MediaEvent::Stop).await?;
    
    tokio::time::sleep(std::time::Duration::from_millis(100)).await;
    
    Ok(())
}
```

This example demonstrates:
- **Hierarchical states**: Playing state has sub-states for different playback modes
- **Complex context management**: Multiple pieces of state tracked simultaneously
- **Event routing**: Different events cause different types of state changes
- **Error handling**: Graceful error state transitions
- **Real-world modeling**: Closely matches how actual media players work

The hierarchical approach makes it easier to reason about complex behaviors while keeping the code organized and maintainable.

---


## Actor System and Communication

Understanding how actors communicate and coordinate is crucial for building scalable RuState applications.

### Actor References and Message Passing

Actor references (`ActorRef`) are the primary way to communicate with actors:

```rust
use rustate::{ActorSystem, ActorRef, Actor, ActorError};
use tokio::sync::oneshot;

// Request-Response pattern implementation
#[derive(Debug, Clone)]
enum BankAccountEvent {
    Deposit(f64),
    Withdraw(f64),
    GetBalance(oneshot::Sender<f64>),
    Transfer { to: ActorRef<BankAccountEvent>, amount: f64 },
}

struct BankAccountActor {
    balance: f64,
    account_id: String,
}

impl BankAccountActor {
    fn new(account_id: String, initial_balance: f64) -> Self {
        Self {
            balance: initial_balance,
            account_id,
        }
    }
}

#[async_trait]
impl Actor for BankAccountActor {
    type State = f64;
    type Context = ();
    type Event = BankAccountEvent;
    type StateId = String;
    type Output = ();
    
    // ... implementation details ...
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        match event {
            BankAccountEvent::Deposit(amount) => {
                if amount > 0.0 {
                    self.balance += amount;
                    println!("Account {}: Deposited ${:.2}, Balance: ${:.2}", 
                            self.account_id, amount, self.balance);
                } else {
                    return Err(ActorError::ProcessingFailed("Invalid deposit amount".to_string()));
                }
            }
            
            BankAccountEvent::Withdraw(amount) => {
                if amount > 0.0 && amount <= self.balance {
                    self.balance -= amount;
                    println!("Account {}: Withdrew ${:.2}, Balance: ${:.2}", 
                            self.account_id, amount, self.balance);
                } else {
                    return Err(ActorError::ProcessingFailed("Insufficient funds or invalid amount".to_string()));
                }
            }
            
            BankAccountEvent::GetBalance(reply) => {
                let _ = reply.send(self.balance);
            }
            
            BankAccountEvent::Transfer { to, amount } => {
                if amount > 0.0 && amount <= self.balance {
                    self.balance -= amount;
                    // Send deposit to target account
                    if let Err(_) = to.send(BankAccountEvent::Deposit(amount)).await {
                        // If transfer fails, refund
                        self.balance += amount;
                        return Err(ActorError::ProcessingFailed("Transfer failed".to_string()));
                    }
                    println!("Account {}: Transferred ${:.2}, Balance: ${:.2}", 
                            self.account_id, amount, self.balance);
                } else {
                    return Err(ActorError::ProcessingFailed("Insufficient funds for transfer".to_string()));
                }
            }
        }
        Ok(())
    }
    
    // ... other required methods ...
}
```

### Actor Supervision and Fault Tolerance

Implement supervision patterns for robust systems:

```rust
use std::collections::HashMap;
use uuid::Uuid;

#[derive(Debug, Clone)]
enum SupervisorEvent {
    SpawnWorker { worker_id: String },
    WorkerFailed { worker_id: String, error: String },
    StopWorker { worker_id: String },
    GetWorkerCount(oneshot::Sender<usize>),
}

#[derive(Debug, Clone)]
enum WorkerEvent {
    DoWork { task_id: String },
    Stop,
}

struct WorkerActor {
    worker_id: String,
    tasks_completed: usize,
    supervisor: ActorRef<SupervisorEvent>,
}

#[async_trait]
impl Actor for WorkerActor {
    type State = String;
    type Context = ();
    type Event = WorkerEvent;
    type StateId = String;
    type Output = ();
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        match event {
            WorkerEvent::DoWork { task_id } => {
                println!("Worker {} processing task: {}", self.worker_id, task_id);
                
                // Simulate work that might fail
                if rand::random::<f64>() < 0.1 { // 10% failure rate
                    let error = format!("Task {} failed in worker {}", task_id, self.worker_id);
                    
                    // Notify supervisor of failure
                    let _ = self.supervisor.send(SupervisorEvent::WorkerFailed {
                        worker_id: self.worker_id.clone(),
                        error: error.clone(),
                    }).await;
                    
                    return Err(ActorError::ProcessingFailed(error));
                }
                
                self.tasks_completed += 1;
                println!("Worker {} completed task {} (total: {})", 
                        self.worker_id, task_id, self.tasks_completed);
            }
            
            WorkerEvent::Stop => {
                println!("Worker {} stopping gracefully", self.worker_id);
                return Err(ActorError::Stopped);
            }
        }
        Ok(())
    }
    
    // ... other required methods ...
}

struct SupervisorActor {
    workers: HashMap<String, ActorRef<WorkerEvent>>,
    system: ActorSystem,
    max_workers: usize,
    restart_count: HashMap<String, usize>,
}

impl SupervisorActor {
    fn new(system: ActorSystem, max_workers: usize) -> Self {
        Self {
            workers: HashMap::new(),
            system,
            max_workers,
            restart_count: HashMap::new(),
        }
    }
    
    async fn spawn_worker(&mut self, worker_id: String, supervisor_ref: ActorRef<SupervisorEvent>) -> Result<(), ActorError> {
        if self.workers.len() >= self.max_workers {
            return Err(ActorError::ProcessingFailed("Maximum workers reached".to_string()));
        }
        
        let worker = WorkerActor {
            worker_id: worker_id.clone(),
            tasks_completed: 0,
            supervisor: supervisor_ref,
        };
        
        let worker_ref = self.system.spawn(worker, 100);
        self.workers.insert(worker_id.clone(), worker_ref);
        
        println!("Supervisor: Spawned worker {}", worker_id);
        Ok(())
    }
    
    async fn handle_worker_failure(&mut self, worker_id: String, supervisor_ref: ActorRef<SupervisorEvent>) -> Result<(), ActorError> {
        // Remove failed worker
        self.workers.remove(&worker_id);
        
        // Track restart attempts
        let restart_count = self.restart_count.entry(worker_id.clone()).or_insert(0);
        *restart_count += 1;
        
        const MAX_RESTARTS: usize = 3;
        
        if *restart_count <= MAX_RESTARTS {
            println!("Supervisor: Restarting worker {} (attempt {})", worker_id, restart_count);
            self.spawn_worker(worker_id, supervisor_ref).await?;
        } else {
            println!("Supervisor: Worker {} exceeded max restarts, not restarting", worker_id);
        }
        
        Ok(())
    }
}

#[async_trait]
impl Actor for SupervisorActor {
    type State = String;
    type Context = ();
    type Event = SupervisorEvent;
    type StateId = String;
    type Output = ();
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        match event {
            SupervisorEvent::SpawnWorker { worker_id } => {
                // We need to get a reference to ourselves to pass to workers
                // In a real implementation, this would be handled by the system
                // For now, we'll create a dummy reference
                let supervisor_ref = /* get self reference somehow */;
                self.spawn_worker(worker_id, supervisor_ref).await?;
            }
            
            SupervisorEvent::WorkerFailed { worker_id, error } => {
                println!("Supervisor: Worker {} failed: {}", worker_id, error);
                // Handle the failure and potentially restart
                let supervisor_ref = /* get self reference somehow */;
                self.handle_worker_failure(worker_id, supervisor_ref).await?;
            }
            
            SupervisorEvent::StopWorker { worker_id } => {
                if let Some(worker_ref) = self.workers.remove(&worker_id) {
                    let _ = worker_ref.send(WorkerEvent::Stop).await;
                    println!("Supervisor: Stopped worker {}", worker_id);
                }
            }
            
            SupervisorEvent::GetWorkerCount(reply) => {
                let _ = reply.send(self.workers.len());
            }
        }
        Ok(())
    }
    
    // ... other required methods ...
}
```

---

## Cross-Crate Integration Patterns

RuState provides several patterns for integrating state machines across different crates and modules.

### Event Forwarding Pattern

Share events between machines in different crates:

```rust
// In a shared crate (e.g., `common`)
pub use rustate::integration::event_forwarding::SharedMachineRef;

#[derive(Debug, Clone, Serialize, Deserialize)]
pub enum SystemEvent {
    UserAction(String),
    SystemStatus(String),
    Error(String),
}

// In crate A (e.g., `ui`)
use common::{SharedMachineRef, SystemEvent};

struct UIActor {
    backend_machine: SharedMachineRef<SystemEvent>,
}

impl UIActor {
    async fn handle_user_click(&mut self, button: &str) -> Result<(), ActorError> {
        // Forward user action to backend
        self.backend_machine.send_event(SystemEvent::UserAction(button.to_string()))?;
        Ok(())
    }
}

// In crate B (e.g., `backend`)
struct BackendActor {
    ui_machine: SharedMachineRef<SystemEvent>,
}

impl BackendActor {
    async fn process_request(&mut self, request: &str) -> Result<(), ActorError> {
        // Process the request
        let result = self.handle_request(request).await;
        
        // Notify UI of result
        match result {
            Ok(status) => {
                self.ui_machine.send_event(SystemEvent::SystemStatus(status))?;
            }
            Err(error) => {
                self.ui_machine.send_event(SystemEvent::Error(error.to_string()))?;
            }
        }
        
        Ok(())
    }
}
```

### Context Sharing Pattern

Share state between machines using shared context:

```rust
use rustate::integration::context_sharing::SharedContext;

// Shared configuration and state
#[derive(Debug, Clone, Serialize, Deserialize)]
struct ApplicationConfig {
    database_url: String,
    api_key: String,
    debug_mode: bool,
    max_connections: usize,
}

// Create shared context
let shared_context = SharedContext::new();

// Initialize with configuration
shared_context.set("config", ApplicationConfig {
    database_url: "postgresql://localhost/myapp".to_string(),
    api_key: "secret-key".to_string(),
    debug_mode: true,
    max_connections: 10,
})?;

// In different actors/machines
struct DatabaseActor {
    shared_context: SharedContext,
}

impl DatabaseActor {
    async fn connect(&self) -> Result<(), ActorError> {
        let config: ApplicationConfig = self.shared_context
            .get("config")
            .ok_or_else(|| ActorError::ProcessingFailed("No config found".to_string()))?;
        
        println!("Connecting to database: {}", config.database_url);
        
        // Update connection status
        self.shared_context.set("db_connected", true)?;
        self.shared_context.set("connection_count", 1usize)?;
        
        Ok(())
    }
}

struct APIActor {
    shared_context: SharedContext,
}

impl APIActor {
    async fn make_request(&self) -> Result<(), ActorError> {
        // Check if database is connected
        let db_connected = self.shared_context.get::<bool>("db_connected").unwrap_or(false);
        if !db_connected {
            return Err(ActorError::ProcessingFailed("Database not connected".to_string()));
        }
        
        // Get configuration
        let config: ApplicationConfig = self.shared_context
            .get("config")
            .ok_or_else(|| ActorError::ProcessingFailed("No config found".to_string()))?;
        
        println!("Making API request with key: {}...", &config.api_key[..5]);
        
        Ok(())
    }
}
```

### Hierarchical Integration Pattern

Create parent-child relationships between machines:

```rust
use rustate::integration::hierarchical::{ChildMachine, DefaultChildMachine};

// Define child machine trait
trait OrderProcessingChild: Send + Sync {
    async fn process_order(&mut self, order_id: &str) -> Result<String, Box<dyn std::error::Error>>;
    fn is_complete(&self) -> bool;
    fn get_status(&self) -> String;
}

// Implement specific child machines
struct PaymentProcessor {
    processed_orders: Vec<String>,
}

#[async_trait]
impl OrderProcessingChild for PaymentProcessor {
    async fn process_order(&mut self, order_id: &str) -> Result<String, Box<dyn std::error::Error>> {
        println!("Processing payment for order: {}", order_id);
        
        // Simulate payment processing
        tokio::time::sleep(std::time::Duration::from_millis(100)).await;
        
        if rand::random::<f64>() > 0.1 { // 90% success rate
            self.processed_orders.push(order_id.to_string());
            Ok(format!("Payment processed for order {}", order_id))
        } else {
            Err("Payment failed".into())
        }
    }
    
    fn is_complete(&self) -> bool {
        true // Payment is always immediate
    }
    
    fn get_status(&self) -> String {
        format!("Processed {} payments", self.processed_orders.len())
    }
}

struct ShippingProcessor {
    shipped_orders: Vec<String>,
    in_progress: Vec<String>,
}

#[async_trait]
impl OrderProcessingChild for ShippingProcessor {
    async fn process_order(&mut self, order_id: &str) -> Result<String, Box<dyn std::error::Error>> {
        println!("Starting shipping for order: {}", order_id);
        
        self.in_progress.push(order_id.to_string());
        
        // Simulate shipping process (longer)
        tokio::time::sleep(std::time::Duration::from_millis(200)).await;
        
        // Move from in_progress to shipped
        if let Some(pos) = self.in_progress.iter().position(|x| x == order_id) {
            self.in_progress.remove(pos);
            self.shipped_orders.push(order_id.to_string());
        }
        
        Ok(format!("Order {} shipped", order_id))
    }
    
    fn is_complete(&self) -> bool {
        self.in_progress.is_empty()
    }
    
    fn get_status(&self) -> String {
        format!("Shipped: {}, In progress: {}", 
               self.shipped_orders.len(), self.in_progress.len())
    }
}

// Parent machine coordinates children
struct OrderProcessorActor {
    payment_processor: PaymentProcessor,
    shipping_processor: ShippingProcessor,
    orders_pending: Vec<String>,
}

#[derive(Debug, Clone)]
enum OrderProcessorEvent {
    NewOrder(String),
    CheckStatus,
    ProcessPending,
}

impl OrderProcessorActor {
    fn new() -> Self {
        Self {
            payment_processor: PaymentProcessor { processed_orders: Vec::new() },
            shipping_processor: ShippingProcessor { 
                shipped_orders: Vec::new(), 
                in_progress: Vec::new() 
            },
            orders_pending: Vec::new(),
        }
    }
    
    async fn process_order(&mut self, order_id: String) -> Result<(), ActorError> {
        println!("Processing order: {}", order_id);
        
        // Step 1: Process payment
        match self.payment_processor.process_order(&order_id).await {
            Ok(result) => {
                println!("✓ {}", result);
                
                // Step 2: Process shipping
                match self.shipping_processor.process_order(&order_id).await {
                    Ok(result) => {
                        println!("✓ {}", result);
                    }
                    Err(e) => {
                        println!("✗ Shipping failed for order {}: {}", order_id, e);
                        return Err(ActorError::ProcessingFailed(e.to_string()));
                    }
                }
            }
            Err(e) => {
                println!("✗ Payment failed for order {}: {}", order_id, e);
                return Err(ActorError::ProcessingFailed(e.to_string()));
            }
        }
        
        Ok(())
    }
}

#[async_trait]
impl Actor for OrderProcessorActor {
    type State = String;
    type Context = ();
    type Event = OrderProcessorEvent;
    type StateId = String;
    type Output = ();
    
    async fn receive(&mut self, event: Self::Event) -> Result<(), ActorError> {
        match event {
            OrderProcessorEvent::NewOrder(order_id) => {
                self.orders_pending.push(order_id);
                println!("Added order to queue. Pending: {}", self.orders_pending.len());
            }
            
            OrderProcessorEvent::ProcessPending => {
                while let Some(order_id) = self.orders_pending.pop() {
                    self.process_order(order_id).await?;
                }
            }
            
            OrderProcessorEvent::CheckStatus => {
                println!("Order Processor Status:");
                println!("  Payment: {}", self.payment_processor.get_status());
                println!("  Shipping: {}", self.shipping_processor.get_status());
                println!("  Pending orders: {}", self.orders_pending.len());
            }
        }
        Ok(())
    }
    
    // ... other required methods ...
}
```

---

## Testing Strategies

Comprehensive testing is crucial for reliable state machine applications.

### Unit Testing State Transitions

```rust
#[cfg(test)]
mod tests {
    use super::*;
    use tokio::time::{sleep, Duration};
    
    #[tokio::test]
    async fn test_task_lifecycle() {
        let mut task = TaskActor::new("Test task".to_string()).unwrap();
        
        // Test initial state
        assert_eq!(task.current_state(), &TaskState::Created);
        
        // Test assignment
        task.receive(TaskEvent::AssignTo {
            assignee: "Alice".to_string()
        }).await.unwrap();
        
        // Test starting (should work with assignee)
        task.receive(TaskEvent::Start).await.unwrap();
        assert_eq!(task.current_state(), &TaskState::InProgress);
        
        // Test completion
        task.receive(TaskEvent::UpdateDescription {
            new_description: "Test description".to_string()
        }).await.unwrap();
        
        task.receive(TaskEvent::Complete).await.unwrap();
        assert_eq!(task.current_state(), &TaskState::Completed);
        assert!(task.is_final());
    }
    
    #[tokio::test]
    async fn test_invalid_transitions() {
        let mut task = TaskActor::new("Test task".to_string()).unwrap();
        
        // Try to start without assignee (should fail due to guard)
        let result = task.receive(TaskEvent::Start).await;
        assert!(result.is_err());
        assert_eq!(task.current_state(), &TaskState::Created);
        
        // Try to complete without description (should fail due to guard)
        task.receive(TaskEvent::AssignTo {
            assignee: "Alice".to_string()
        }).await.unwrap();
        
        task.receive(TaskEvent::Start).await.unwrap();
        
        let result = task.receive(TaskEvent::Complete).await;
        assert!(result.is_err());
        assert_eq!(task.current_state(), &TaskState::InProgress);
    }
}
```

### Integration Testing with Multiple Actors

```rust
#[cfg(test)]
mod integration_tests {
    use super::*;
    use tokio::time::{sleep, Duration, timeout};
    
    #[tokio::test]
    async fn test_bank_transfer_integration() {
        let system = ActorSystem::new("test-bank-system");
        
        // Create two bank accounts
        let account1 = BankAccountActor::new("ACC001".to_string(), 1000.0);
        let account2 = BankAccountActor::new("ACC002".to_string(), 500.0);
        
        let acc1_ref = system.spawn(account1, 100);
        let acc2_ref = system.spawn(account2, 100);
        
        // Test transfer from account1 to account2
        acc1_ref.send(BankAccountEvent::Transfer {
            to: acc2_ref.clone(),
            amount: 200.0,
        }).await.unwrap();
        
        // Wait for processing
        sleep(Duration::from_millis(50)).await;
        
        // Check balances using ask pattern
        let (tx1, rx1) = oneshot::channel();
        acc1_ref.send(BankAccountEvent::GetBalance(tx1)).await.unwrap();
        let balance1 = timeout(Duration::from_millis(100), rx1).await.unwrap().unwrap();
        assert_eq!(balance1, 800.0);
        
        let (tx2, rx2) = oneshot::channel();
        acc2_ref.send(BankAccountEvent::GetBalance(tx2)).await.unwrap();
        let balance2 = timeout(Duration::from_millis(100), rx2).await.unwrap().unwrap();
        assert_eq!(balance2, 700.0);
    }
    
    #[tokio::test]
    async fn test_supervisor_resilience() {
        let system = ActorSystem::new("test-supervisor-system");
        
        let supervisor = SupervisorActor::new(system.clone(), 5);
        let supervisor_ref = system.spawn(supervisor, 100);
        
        // Spawn some workers
        for i in 0..3 {
            supervisor_ref.send(SupervisorEvent::SpawnWorker {
                worker_id: format!("worker-{}", i)
            }).await.unwrap();
        }
        
        sleep(Duration::from_millis(50)).await;
        
        // Check worker count
        let (tx, rx) = oneshot::channel();
        supervisor_ref.send(SupervisorEvent::GetWorkerCount(tx)).await.unwrap();
        let worker_count = timeout(Duration::from_millis(100), rx).await.unwrap().unwrap();
        assert_eq!(worker_count, 3);
        
        // Simulate worker failure
        supervisor_ref.send(SupervisorEvent::WorkerFailed {
            worker_id: "worker-1".to_string(),
            error: "Simulated failure".to_string(),
        }).await.unwrap();
        
        sleep(Duration::from_millis(100)).await;
        
        // Worker should be restarted, so count should still be 3
        let (tx, rx) = oneshot::channel();
        supervisor_ref.send(SupervisorEvent::GetWorkerCount(tx)).await.unwrap();
        let worker_count = timeout(Duration::from_millis(100), rx).await.unwrap().unwrap();
        assert_eq!(worker_count, 3);
    }
}
```

### Property-Based Testing

```rust
#[cfg(test)]
mod property_tests {
    use super::*;
    use proptest::prelude::*;
    
    proptest! {
        #[test]
        fn test_bank_account_balance_never_negative(
            initial_balance in 0.0f64..10000.0,
            operations in prop::collection::vec(
                prop::oneof![
                    (0.0f64..1000.0).prop_map(BankAccountEvent::Deposit),
                    (0.0f64..1000.0).prop_map(BankAccountEvent::Withdraw),
                ], 
                0..20
            )
        ) {
            let rt = tokio::runtime::Runtime::new().unwrap();
            rt.block_on(async {
                let mut account = BankAccountActor::new("TEST".to_string(), initial_balance);
                
                for operation in operations {
                    let _ = account.receive(operation).await; // Ignore errors
                }
                
                // Balance should never be negative
                assert!(account.balance >= 0.0);
            });
        }
        
        #[test]
        fn test_task_state_transitions_are_valid(
            events in prop::collection::vec(
                prop::oneof![
                    Just(TaskEvent::Start),
                    Just(TaskEvent::Complete),
                    Just(TaskEvent::Cancel { reason: "test".to_string() }),
                    prop::string(".*", 1..50).prop_map(|s| TaskEvent::AssignTo { assignee: s }),
                ], 
                0..10
            )
        ) {
            let rt = tokio::runtime::Runtime::new().unwrap();
            rt.block_on(async {
                let mut task = TaskActor::new("Test".to_string()).unwrap();
                
                for event in events {
                    let _ = task.receive(event).await; // Ignore errors
                    
                    // Verify state is always valid
                    match task.current_state() {
                        TaskState::Created | TaskState::InProgress | 
                        TaskState::Blocked | TaskState::Completed | 
                        TaskState::Cancelled => {
                            // All states are valid
                        }
                    }
                }
            });
        }
    }
}
```

---

## Performance Considerations

### Memory Management

RuState is designed for efficiency, but understanding memory patterns helps optimize performance:

```rust
// Efficient message passing - avoid cloning large data
#[derive(Debug)]
enum EfficientEvent {
    ProcessData(Arc<Vec<u8>>),  // Shared ownership
    ProcessOwnedData(Vec<u8>),  // Move ownership
    ProcessRef(String),         // Small data can be cloned
}

// Use channels for backpressure
let (tx, rx) = tokio::sync::mpsc::channel(1000); // Bounded channel

// Monitor memory usage
struct MemoryMonitor {
    allocated_bytes: Arc<AtomicUsize>,
}

impl MemoryMonitor {
    fn track_allocation(&self, size: usize) {
        self.allocated_bytes.fetch_add(size, Ordering::Relaxed);
    }
    
    fn get_usage(&self) -> usize {
        self.allocated_bytes.load(Ordering::Relaxed)
    }
}
```

### Concurrency Optimization

```rust
// Use appropriate actor count for your workload
const CPU_CORES: usize = num_cpus::get();
let optimal_actors = CPU_CORES * 2; // Rule of thumb for I/O bound work

// Batch processing for high-throughput scenarios
#[derive(Debug)]
enum BatchEvent {
    ProcessBatch(Vec<WorkItem>),
    ProcessSingle(WorkItem),
}

struct BatchProcessor {
    batch_size: usize,
    current_batch: Vec<WorkItem>,
}

impl BatchProcessor {
    async fn maybe_process_batch(&mut self) -> Result<(), ActorError> {
        if self.current_batch.len() >= self.batch_size {
            let batch = std::mem::take(&mut self.current_batch);
            self.process_batch(batch).await?;
        }
        Ok(())
    }
}
```

---

## Error Handling Best Practices

### Structured Error Types

```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum ApplicationError {
    #[error("Database connection failed: {0}")]
    DatabaseError(String),
    
    #[error("Invalid input: {field} must be {requirement}")]
    ValidationError { field: String, requirement: String },
    
    #[error("Operation timeout after {seconds} seconds")]
    TimeoutError { seconds: u64 },
    
    #[error("State machine error: {0}")]
    StateMachineError(#[from] rustate::StateError),
    
    #[error("Actor communication error: {0}")]
    ActorError(#[from] rustate::ActorError),
}

// Convert to ActorError for use in actors
impl From<ApplicationError> for ActorError {
    fn from(err: ApplicationError) -> Self {
        ActorError::ProcessingFailed(err.to_string())
    }
}
```

### Circuit Breaker Pattern

```rust
#[derive(Debug, Clone)]
enum CircuitState {
    Closed,   // Normal operation
    Open,     // Failing fast
    HalfOpen, // Testing if service recovered
}

struct CircuitBreaker {
    state: CircuitState,
    failure_count: usize,
    failure_threshold: usize,
    timeout_duration: Duration,
    last_failure_time: Option<Instant>,
}

impl CircuitBreaker {
    async fn call<F, T, E>(&mut self, operation: F) -> Result<T, E>
    where
        F: Future<Output = Result<T, E>>,
    {
        match self.state {
            CircuitState::Open => {
                if self.should_attempt_reset() {
                    self.state = CircuitState::HalfOpen;
                } else {
                    return Err(/* circuit open error */);
                }
            }
            _ => {}
        }
        
        match operation.await {
            Ok(result) => {
                self.on_success();
                Ok(result)
            }
            Err(error) => {
                self.on_failure();
                Err(error)
            }
        }
    }
}
```

---

## Common Patterns and Anti-Patterns

### ✅ Good Patterns

**1. Clear State Modeling**
```rust
// GOOD: States represent business concepts clearly
enum OrderState {
    Draft,
    AwaitingPayment { payment_method: PaymentMethod },
    PaymentProcessing { transaction_id: String },
    Confirmed { confirmation_number: String },
    Shipped { tracking_number: String },
    Delivered { delivery_date: DateTime<Utc> },
    Cancelled { reason: String },
}
```

**2. Granular Events**
```rust
// GOOD: Events are specific and carry necessary data
enum OrderEvent {
    AddItem { product_id: String, quantity: u32 },
    RemoveItem { product_id: String },
    UpdateQuantity { product_id: String, new_quantity: u32 },
    ApplyDiscount { code: String },
    SelectPaymentMethod { method: PaymentMethod },
    SubmitOrder,
    ConfirmPayment { transaction_id: String },
    // ... etc
}
```

**3. Immutable Messages**
```rust
// GOOD: Messages are immutable and self-contained
#[derive(Debug, Clone, Serialize, Deserialize)]
struct OrderCreated {
    order_id: Uuid,
    customer_id: Uuid,
    items: Vec<OrderItem>,
    total_amount: Decimal,
    created_at: DateTime<Utc>,
}
```

### ❌ Anti-Patterns to Avoid

**1. God States**
```rust
// BAD: One state trying to handle too many responsibilities
enum BadOrderState {
    Processing {
        stage: ProcessingStage,
        payment_status: PaymentStatus,
        shipping_status: ShippingStatus,
        inventory_status: InventoryStatus,
        // ... too many concerns
    },
}
```

**2. Overly Generic Events**
```rust
// BAD: Events that are too generic
enum BadEvent {
    Update(HashMap<String, serde_json::Value>), // What are we updating?
    Process(String),                             // Process what?
    HandleData(Vec<u8>),                        // What kind of data?
}
```

**3. Shared Mutable State**
```rust
// BAD: Sharing mutable state between actors
struct BadActor {
    shared_data: Arc<Mutex<HashMap<String, String>>>, // Defeats the purpose of actors
}
```

---

## Troubleshooting Guide

### Common Issues and Solutions

**1. Actor Not Receiving Messages**
```rust
// Problem: Messages sent but actor doesn't process them
// Solution: Check mailbox size and actor lifecycle

// Check if actor is still running
if let Err(e) = actor_ref.send(message).await {
    eprintln!("Failed to send message: {}", e);
    // Actor might have stopped or mailbox is full
}

// Use bounded channels with appropriate buffer sizes
let actor_ref = system.spawn(actor, 1000); // Increase buffer size
```

**2. State Machine Transition Failures**
```rust
// Problem: Events not causing expected state transitions
// Solution: Add logging to guards and actions

let debug_guard = Guard::new("debug_guard", |ctx, evt| {
    let result = /* your guard logic */;
    println!("Guard evaluation: {:?} + {:?} = {}", ctx, evt, result);
    result
});
```

**3. Deadlocks in Complex Systems**
```rust
// Problem: Actors waiting for each other
// Solution: Avoid circular dependencies and use timeouts

// Use timeout for operations that might hang
match timeout(Duration::from_secs(5), actor_ref.send(message)).await {
    Ok(Ok(())) => println!("Message sent successfully"),
    Ok(Err(e)) => eprintln!("Send failed: {}", e),
    Err(_) => eprintln!("Send timed out"),
}
```

**4. Memory Leaks**
```rust
// Problem: Memory usage keeps growing
// Solution: Monitor actor lifecycle and clean up resources

struct MonitoredActor {
    cleanup_handles: Vec<tokio::task::JoinHandle<()>>,
}

impl Drop for MonitoredActor {
    fn drop(&mut self) {
        for handle in &self.cleanup_handles {
            handle.abort();
        }
    }
}
```

---

## Contributing to RuState

### Setting Up Development Environment

```bash
# Clone the repository
git clone https://github.com/jun784/rustate.git
cd rustate

# Install dependencies
cd apps/rustate
cargo build

# Run tests
cargo test

# Run clippy for linting
cargo clippy

# Format code
cargo fmt
```

### Code Style Guidelines

1. **Use descriptive names** for states, events, and actions
2. **Keep functions small** and focused on single responsibilities
3. **Add comprehensive tests** for new features
4. **Document public APIs** with rustdoc comments
5. **Follow Rust naming conventions** (snake_case for functions, PascalCase for types)

### Pull Request Process

1. **Fork the repository** and create a feature branch
2. **Write tests** for your changes
3. **Ensure all tests pass** and code is formatted
4. **Add documentation** for new features
5. **Submit pull request** with clear description

---

## Resources and Further Reading

### Essential Resources

- **RuState Documentation**: [GitHub Repository](https://github.com/jun784/rustate)
- **The Rust Book**: https://doc.rust-lang.org/book/
- **Async Programming in Rust**: https://rust-lang.github.io/async-book/
- **XState Documentation**: https://xstate.js.org/docs/ (inspiration for RuState)

### Advanced Topics

- **Actor Model Papers**: Carl Hewitt's original papers on the Actor model
- **State Machine Design**: "Constructing the User Interface with Statecharts" by Ian Horrocks
- **Concurrent Programming**: "Programming Rust" by Jim Blandy and Jason Orendorff

### Community

- **Rust Users Forum**: https://users.rust-lang.org/
- **Rust Discord**: https://discord.gg/rust-lang
- **RuState Issues**: Submit bugs and feature requests on GitHub

---

## Conclusion

Congratulations! You've completed the comprehensive guide to RuState. You now have a solid foundation in:

- **Rust fundamentals** needed for RuState development
- **Asynchronous programming** concepts and patterns
- **Actor model** architecture and benefits
- **State machine theory** and practical applications
- **RuState-specific** components and patterns
- **Building real applications** with RuState
- **Testing and debugging** techniques
- **Performance optimization** strategies

### Next Steps

1. **Build a project** using the patterns you've learned
2. **Contribute to RuState** by fixing bugs or adding features
3. **Share your experience** with the Rust community
4. **Explore advanced topics** like distributed state machines
5. **Stay updated** with RuState development

The journey of mastering RuState and state machine design is ongoing. Keep practicing, experimenting, and building. The patterns and concepts you've learned here will serve you well in building robust, scalable concurrent applications.

Happy coding! 🦀✨

