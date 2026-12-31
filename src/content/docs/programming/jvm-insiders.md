---
title: "JVM Insiders"
---


JVM is what and why java is executable on any device. 
Once an application is compiled and converted to byte code, that byte code can be run on any device that has a JVM.  



JVM helps in executing the byte code by converting it into machine code while managing memory. 


![ChatGPT_Image_Jul_27_2026_12_03_23_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/abdd5fd7-0f2c-459b-a8fc-2aaa2c6414bd/ChatGPT_Image_Jul_27_2026_12_03_23_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665HGEFG44%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044425Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQDFJd%2BfAmZkeFklTVBHMGo7T55y%2F7x%2BKbqd%2B6jXfoDJ9wIgEF50oUH%2FeO%2FDp5s1c%2B65L3%2FEJLi37WFUEwP6o8%2BtLykqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ8dBBHnawMGhFlWdirrAxRNbBMbmglnpFdAaYIQ%2FNIuZQzgr%2Bm2w1BcgoZhm1i8DHAECdI4R0d%2BKhuclNzYyxPjjCrnAttS2GO2tFn3MvrIMdqCukJOFtaNntTTn60pAPSP3uZmVIBr9R%2BYQQTpFBEdMOKkWg74VEcBGKSnn%2FTjfmQZ7IZG%2BNxQ6oqBBDTA7lbMxemB17mbi6OAKr1dQB0dS1A%2FX0c5YW91M9RpmKP2uT3GdPmTbhq252Ukc5oPQ1GwrmNa0FACFuCZUrgYE3pBBcEFlH6509ymLXKKVczgEkJ7u5g0nsQu%2BQD6euDpt1pSZBjpdJzk2s%2BdL317duVKnEezX65xlsArSrCpZnrD4gzNThzss0T65hmuvkKALGcGvlt2RA52o8YUGM9xnXDHU3THqkHNrJs3EWZD1uAxT74ZLeX6dUx%2BYwe1cDXbFt8TyokZkj%2F22kpK5EqrOJctUb4FXY1ygb7blgeohUeMqjHYYoED1MZ6dvkhu844qLDURlS%2FqHpZheSuobPrYkoPjoPQwleYh8tO4n6829VmeErvaG49Rbv91NsJytsCXJv3KIpJQLwdKwZFljMPTHHsa5mJ0W6KQr65YzxqVT%2F4muW4Xtr5e91tZtpb3Ng2iZOciCNxjsHJ7B9%2Fg0Q%2F1rMKeadj74OBUHAfMO2f1tkGOpYB%2FX3KwDe6r%2B6fRDAEQ%2BFRReV7DsYsTI9YCZGW1Lr7MpjyVbhqkkkLApNvVzZaQQj6XfUQ9rbAxaVJrXHTfeLxxRQEjdgiV7meaQlWmY2NOAtRt%2FadB2DH0WXDKQh2qXT1UCdMJ%2FEQ8UxfHfiCLq2KmLmmmsqoVsH3tgQqteVLIOIgzg5jadDPVbwHdHSgJb4r6uz%2F44QF&X-Amz-Signature=d80163e97d4addb984a9d52c920baa9e58d1d726d291bbd31d70d8c747303fb2&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b6570e4124028e0b&x-notion-source=api)


JVM has 3 main subsystems:


![ChatGPT_Image_Jul_27_2026_12_09_46_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/45ce1727-e4f5-4277-aa01-9c2b63a6c572/ChatGPT_Image_Jul_27_2026_12_09_46_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665HGEFG44%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044425Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQDFJd%2BfAmZkeFklTVBHMGo7T55y%2F7x%2BKbqd%2B6jXfoDJ9wIgEF50oUH%2FeO%2FDp5s1c%2B65L3%2FEJLi37WFUEwP6o8%2BtLykqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ8dBBHnawMGhFlWdirrAxRNbBMbmglnpFdAaYIQ%2FNIuZQzgr%2Bm2w1BcgoZhm1i8DHAECdI4R0d%2BKhuclNzYyxPjjCrnAttS2GO2tFn3MvrIMdqCukJOFtaNntTTn60pAPSP3uZmVIBr9R%2BYQQTpFBEdMOKkWg74VEcBGKSnn%2FTjfmQZ7IZG%2BNxQ6oqBBDTA7lbMxemB17mbi6OAKr1dQB0dS1A%2FX0c5YW91M9RpmKP2uT3GdPmTbhq252Ukc5oPQ1GwrmNa0FACFuCZUrgYE3pBBcEFlH6509ymLXKKVczgEkJ7u5g0nsQu%2BQD6euDpt1pSZBjpdJzk2s%2BdL317duVKnEezX65xlsArSrCpZnrD4gzNThzss0T65hmuvkKALGcGvlt2RA52o8YUGM9xnXDHU3THqkHNrJs3EWZD1uAxT74ZLeX6dUx%2BYwe1cDXbFt8TyokZkj%2F22kpK5EqrOJctUb4FXY1ygb7blgeohUeMqjHYYoED1MZ6dvkhu844qLDURlS%2FqHpZheSuobPrYkoPjoPQwleYh8tO4n6829VmeErvaG49Rbv91NsJytsCXJv3KIpJQLwdKwZFljMPTHHsa5mJ0W6KQr65YzxqVT%2F4muW4Xtr5e91tZtpb3Ng2iZOciCNxjsHJ7B9%2Fg0Q%2F1rMKeadj74OBUHAfMO2f1tkGOpYB%2FX3KwDe6r%2B6fRDAEQ%2BFRReV7DsYsTI9YCZGW1Lr7MpjyVbhqkkkLApNvVzZaQQj6XfUQ9rbAxaVJrXHTfeLxxRQEjdgiV7meaQlWmY2NOAtRt%2FadB2DH0WXDKQh2qXT1UCdMJ%2FEQ8UxfHfiCLq2KmLmmmsqoVsH3tgQqteVLIOIgzg5jadDPVbwHdHSgJb4r6uz%2F44QF&X-Amz-Signature=e20440140af269acbe6ff8d7f5caf8a469628c7502cc6b1949310a01d30ba841&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=7ebff7aadf95374d&x-notion-source=api)

1. Class loader subsystem
2. Execution engine
3. Runtime Data area

# Class loader 


The **Class Loader Subsystem** is the unsung hero of the JVM. Before your code can execute, or before memory can be allocated on the Heap and Stack, the Class Loader has to find your `.class` files, bring them into memory, and make sure they are safe to run.


It doesn't just load everything all at once when your app starts; it loads classes **dynamically, on-demand** (lazy loading) the exact moment they are referenced in the code.


The Class Loader Subsystem does its job in three sequential phases: **Loading**, **Linking**, and **Initialization**.


## **Phase 1: Loading (The Hierarchy)**


The JVM utilizes three built-in Class Loaders. They operate in a strict hierarchy using the **Delegation Principle**: when a class needs to be loaded, a child class loader always asks its parent first before attempting to find it itself.

1. **Bootstrap Class Loader:** The ultimate parent. It's written in native code (like C/C++) and loads core Java API classes (like `java.lang.String` or `java.util.ArrayList`) from the base runtime modules.
2. **Platform Class Loader (formerly Extension):** The middle child. It loads platform-specific extensions and oversight packages defined by the modular runtime.
3. **Application (System) Class Loader:** Your local neighborhood loader. It looks at your application's `CLASSPATH` or module path to load the classes _you_ wrote, as well as any third-party libraries (dependencies) you imported.

### How Delegation Works:


If your code references a class called `User`, the **Application Class Loader** receives the request. Instead of looking for it, it delegates it up to the **Platform Class Loader**, which delegates it to the **Bootstrap Class Loader**.

- Bootstrap looks in the core library. Can't find it? It passes the request _down_ to Platform.
- Platform looks. Can't find it? It passes it _down_ to Application.
- Application looks at your project files, finds `User.class`, and loads it. If even Application can't find it, you get the infamous `ClassNotFoundException`.

## Phase 2: Linking


Once a file is found and read into memory, it must undergo **Linking**, which consists of three distinct steps:

- **Verification 🛡️:** This is a crucial security step. The JVM inspects the binary data of the `.class` file to ensure it structurally conforms to the Java Language Specification. It checks that the code won't corrupt memory, corrupt the stack, or perform illegal operations. This ensures that even if someone maliciously tampered with the bytecode after compilation, the JVM catches it before execution.
- **Preparation 🗄️:** The JVM allocates memory for any **static fields** (class-level variables) defined in the class and initializes them to their _default values_ (e.g., `0` for ints, `false` for booleans, `null` for object references). _Note: It does not execute your custom assignment values yet!_
- **Resolution 🔗:** The JVM replaces symbolic references in the bytecode (like a method string name referring to another class) with direct memory references pointing to the actual data structures in the JVM's Method Area.

## Phase 3: Initialization


This is the final phase where the class is prepared for actual deployment. The JVM executes the class's **static initializers** and assigns the actual, explicit values you defined in your code to the static variables.


For example, if you wrote:


Java


```plain text
public static int maxConnections = 50;
```

- During **Preparation** (Phase 2), `maxConnections` is allocated memory and given a default value of `0`.
- During **Initialization** (Phase 3), the JVM actually executes the assignment, changing `maxConnections` from `0` to `50`.

# Execution Engine


When your Java bytecode (`.class` file) is loaded into memory, the Execution Engine is responsible for actually running the instructions. To give you the best balance of startup speed and performance, it uses a smart multi-tool approach:

- **The Interpreter** **🗣️:** The moment your program starts, the interpreter begins reading the bytecode line-by-line and converting it into machine code. It starts instantly, but executing code line-by-line can become slow for large programs.
- **The JIT (Just-In-Time) Compiler** **⚡:** As the interpreter runs, a profiler monitors the code to find "hot spots"—sections of code (like loops or frequently called methods) that run over and over again. The JIT compiler takes these hot spots and compiles the _entire_ section directly into native machine code at once. The next time that code is needed, it runs at blistering speed.  
A little more about JIT :

    [link_to_page](https://www.notion.so/3aa0ab25-6204-8007-80db-f10d940d71e7)

- **The Garbage Collector (GC)** **🧹:** In languages like C or C++, developers have to manually allocate and free up computer memory. In the JVM, the Garbage Collector automatically tracks objects in memory. When it detects that your program no longer needs an object, it sweeps it away to free up space, preventing your program from crashing due to memory leaks. We will see garbage collection in depth in /pag

    [link_to_page](https://www.notion.so/3aa0ab25-6204-80ee-ba25-f29123dbe9cd)


To see how this works in practice, imagine you have a program that calculates a user's monthly bank statement. It contains a loop that runs 10,000 times to process individual transactions.


> 💡 Based on how the Execution Engine operates, how do you think the JVM would handle that specific transaction loop differently than a piece of code that only runs once when the app starts?   
>   
> The Interpreter actually starts executing those iterations line-by-line initially. But as soon as the JIT compiler notices, "Hey, this loop is a hot spot!" it steps in, compiles the entire loop into native machine code, and caches it. From that moment on, the interpreter is bypassed for that loop, and the CPU runs the ultra-fast compiled machine code directly for the remaining iterations.


# Runtime Data Areas :


# 1. Shared Memory (All Threads Access This)


## 🏰 The Heap


![ChatGPT_Image_Jul_27_2026_12_44_07_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/96609066-9b68-44f2-a62f-0ea042ad8a3c/ChatGPT_Image_Jul_27_2026_12_44_07_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB4665HGEFG44%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T044425Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEC8aCXVzLXdlc3QtMiJHMEUCIQDFJd%2BfAmZkeFklTVBHMGo7T55y%2F7x%2BKbqd%2B6jXfoDJ9wIgEF50oUH%2FeO%2FDp5s1c%2B65L3%2FEJLi37WFUEwP6o8%2BtLykqlwQI9%2F%2F%2F%2F%2F%2F%2F%2F%2F%2F%2FARAAGgw2Mzc0MjMxODM4MDUiDJ8dBBHnawMGhFlWdirrAxRNbBMbmglnpFdAaYIQ%2FNIuZQzgr%2Bm2w1BcgoZhm1i8DHAECdI4R0d%2BKhuclNzYyxPjjCrnAttS2GO2tFn3MvrIMdqCukJOFtaNntTTn60pAPSP3uZmVIBr9R%2BYQQTpFBEdMOKkWg74VEcBGKSnn%2FTjfmQZ7IZG%2BNxQ6oqBBDTA7lbMxemB17mbi6OAKr1dQB0dS1A%2FX0c5YW91M9RpmKP2uT3GdPmTbhq252Ukc5oPQ1GwrmNa0FACFuCZUrgYE3pBBcEFlH6509ymLXKKVczgEkJ7u5g0nsQu%2BQD6euDpt1pSZBjpdJzk2s%2BdL317duVKnEezX65xlsArSrCpZnrD4gzNThzss0T65hmuvkKALGcGvlt2RA52o8YUGM9xnXDHU3THqkHNrJs3EWZD1uAxT74ZLeX6dUx%2BYwe1cDXbFt8TyokZkj%2F22kpK5EqrOJctUb4FXY1ygb7blgeohUeMqjHYYoED1MZ6dvkhu844qLDURlS%2FqHpZheSuobPrYkoPjoPQwleYh8tO4n6829VmeErvaG49Rbv91NsJytsCXJv3KIpJQLwdKwZFljMPTHHsa5mJ0W6KQr65YzxqVT%2F4muW4Xtr5e91tZtpb3Ng2iZOciCNxjsHJ7B9%2Fg0Q%2F1rMKeadj74OBUHAfMO2f1tkGOpYB%2FX3KwDe6r%2B6fRDAEQ%2BFRReV7DsYsTI9YCZGW1Lr7MpjyVbhqkkkLApNvVzZaQQj6XfUQ9rbAxaVJrXHTfeLxxRQEjdgiV7meaQlWmY2NOAtRt%2FadB2DH0WXDKQh2qXT1UCdMJ%2FEQ8UxfHfiCLq2KmLmmmsqoVsH3tgQqteVLIOIgzg5jadDPVbwHdHSgJb4r6uz%2F44QF&X-Amz-Signature=87a56dc875b566a735776c17c7c185a07e993270967be4aa8329bddaac29efee&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=2333b56bbf85f31b&x-notion-source=api)


The JVM Heap is a single, large memory pool divided into two main dynamic regions:
• 🐣 **Young Generation**: The nursery where new objects are born.
• 🌳 **Old Generation**: The long-term storage for surviving objects.



**🚀 2. Fast Track: Eden Space & Bump Pointers**
Every time you call `new Foo()`, the object lands in the **Eden Space** (inside the Young Gen).
Instead of searching for free memory like standard C `malloc`, Java uses a **Bump Pointer**. It simply advances a pointer forward in memory to allocate space—a blazing-fast $O(1)$ operation!


**💡 3. The Core Rule: Weak Generational Hypothesis**
Java’s entire memory strategy relies on one key empirical observation: **Most objects die almost immediately after creation.**
Think of local method variables, HTTP request context, or temporary string concatenations—they become useless milliseconds after execution.



**🧹 4. The GC Execution Pipeline**
To manage these two spaces, the JVM uses two distinct cleaning routines:


    1. **Minor GC (Young Gen)** ⚡
        ◦ Triggers when Eden fills up.
        ◦ Causes a brief, harmless Stop-The-World (STW) pause.
        ◦ Scans Eden and wipes away dead objects instantly.
    2. **Promotion** 📈
        ◦ Objects that survive multiple Minor GCs are moved to the **Old Generation**.
    3. **Major GC (Old Gen)** 🐢
        ◦ Scans the much larger Old Generation space.
        ◦ Causes long, noticeable pauses (**p99 latency spikes**).


**🎯 The Golden Goal for Developers**
Write code so temporary objects are reclaimed during **Minor GC**, preventing them from ever reaching the **Old Generation**.


## 📚 Metaspace _(Native Memory)_

- **What it is:** The **architectural blueprint library** of your application.
- **How it works:** It stores class definitions, bytecode, constant pools, and method metadata.
- **Key Detail:** Unlike the old "PermGen" (pre-Java 8), Metaspace lives in native OS memory—not inside the Heap (`Xmx`). It expands dynamically based on OS RAM, but heavy reflection or dynamic proxy creation (Spring, Hibernate) can still trigger `OutOfMemoryError: Metaspace` if class loading isn't managed well.

# 2. Per-Thread Private Memory (Isolated to Each Thread)


## 🥞 The JVM Stack

- **What it is:** The private execution scratchpad assigned to _every single thread_.
- **How it works:** Every time a method is called, a **Stack Frame** is pushed onto the top of the stack. A frame contains:
    1. **Local Variables:** Primitive values (`int x = 5`) or reference pointers pointing to objects on the Heap.
    2. **Operand Stack:** The mini computational workspace where bytecode instructions execute math and logic operations.
    3. **Constant Pool Reference:** Quick lookup links to the class metadata in Metaspace.
- **When it pops:** Once a method returns, its frame is immediately popped off and destroyed.
- **The Failure:** If you write an infinite recursive loop, frames keep piling up until you run out of stack space ➔ `StackOverflowError`.

## 📍 The PC (Program Counter) Register

- **What it is:** A lightweight bookmark for the thread.
- **How it works:** It holds the memory address of the exact bytecode instruction the thread is currently executing.
- **Why it matters:** When the CPU switches between threads (context switching), the PC Register remembers where the thread was interrupted so it can resume right where it left off. _(For native C/C++ methods, the PC pointer is undefined/null)._

## The Practical Connection 


Here is how all four interact during a simple line of code:


Java


```plain text
public void createUser(){
    User u = new User();
}
```

1. **Metaspace** holds the class blueprint for `User`.
2. **JVM Stack** pushes a frame for `createUser()` and reserves space for the local variable pointer `u`.
3. **Heap** allocates the memory for `new User()` in the Young Gen (Eden).
4. **PC Register** moves step-by-step through the instructions to execute this creation.
