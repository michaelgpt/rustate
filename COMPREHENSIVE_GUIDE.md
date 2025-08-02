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

