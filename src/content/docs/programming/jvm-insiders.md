---
title: "JVM Insiders"
---


JVM is what and why java is executable on any device. 
Once an application is compiled and converted to byte code, that byte code can be run on any device that has a JVM.  



JVM helps in executing the byte code by converting it into machine code while managing memory. 


![ChatGPT_Image_Jul_27_2026_12_03_23_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/abdd5fd7-0f2c-459b-a8fc-2aaa2c6414bd/ChatGPT_Image_Jul_27_2026_12_03_23_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TWZYAVVF%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T230419Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEYaCXVzLXdlc3QtMiJHMEUCIBx%2Byw9rX9zOAZldANYlXhj8h2FzJlQfUeJnOOyaY6m0AiEAqcsAo4bZ%2F01TItc91gaUSZPORMHTTrXS%2FlLpxr%2FNZlYqjgQIDxAAGgw2Mzc0MjMxODM4MDUiDNBneCtpKOAPGL1TeSrrAybxTaXrF5ns9gFK6ei%2BhZzZYbJBL2wXWn2X81dQohX7ornwMy0C7iqT%2F84LHSaEKBSEjjZGVsfbYDLCwqVDc6ykMHluYrSVF%2BZpOj0USGDCEta1bVlKuBW9YrUOTiR7gYCcTPVxPJ8KanM5Jg2Ih8SN5RnXYb3Uigq8wKDIvMVFR3I%2FJBl8GhoaV%2FEMOaNwODKe27Nth0jgcFwjRomIyecWkFbRXii7oc%2BU8JAf0aLRQCGm3GC9jnJprzfmHuBtXUllPsTdcHDZnm1OQZZhA6nnSR9zxmwksFBlc7Sm2UCki7lwPLKpPPZv3pvN5n7TR%2Fwv0S6wjsimoK8ekRt6TfBP0r%2BcFSJZvU%2BNz2tf%2B4YmCYyKAigl9XW6cBFtRUXBTGDQYhaWX2pgx1TCrMwkC4Qt0Dao1hvbV03y7CBp7Sud5fhS8IDiPX6bsWC2BJtvKGMNVeobX00IhgD7zPZbj8PtllsKfK126pSREapFoawzN4dFuiY2KFt6z6kMzN7iY13K3bGi1pSqb5hGte8vmkuWWoKkMRbUT%2FXPYMS4Dg5pGz3uPz047b1bysN1XpwaKWm9%2BuzPJd78F5fTi5VCV00nwSqgGtSAg3viFbiorkq1nk5MnKGxsooVKYA1Y3fF18tEOtWy%2FtQciojKMO6i29kGOpYB5WanTaoXUK28LOJuHGANbHSZbxb6DT4Y94zmNgUGleVrrym6Jtcax4y2QZKyo0QfRyRS2NDUur8JTjx31t40sdo%2BTQd7f99nf63qJYs2g6MTLKTf4c7DhSUkCQLuDQHUMzZrs7eXxbC4Vs0bG%2FsWSeqZESfJcLVGSSvnoz5Rcg2QDmBW5Qcg00tJaJiI3YSFQ9mzczc3&X-Amz-Signature=15e8fdc45ebdfb8322b22576f02f35bff1065dacfa6d29a0765524b440125eef&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=b6de2c9b2ae70d3e&x-notion-source=api)


JVM has 3 main subsystems:


![ChatGPT_Image_Jul_27_2026_12_09_46_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/45ce1727-e4f5-4277-aa01-9c2b63a6c572/ChatGPT_Image_Jul_27_2026_12_09_46_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TWZYAVVF%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T230419Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEYaCXVzLXdlc3QtMiJHMEUCIBx%2Byw9rX9zOAZldANYlXhj8h2FzJlQfUeJnOOyaY6m0AiEAqcsAo4bZ%2F01TItc91gaUSZPORMHTTrXS%2FlLpxr%2FNZlYqjgQIDxAAGgw2Mzc0MjMxODM4MDUiDNBneCtpKOAPGL1TeSrrAybxTaXrF5ns9gFK6ei%2BhZzZYbJBL2wXWn2X81dQohX7ornwMy0C7iqT%2F84LHSaEKBSEjjZGVsfbYDLCwqVDc6ykMHluYrSVF%2BZpOj0USGDCEta1bVlKuBW9YrUOTiR7gYCcTPVxPJ8KanM5Jg2Ih8SN5RnXYb3Uigq8wKDIvMVFR3I%2FJBl8GhoaV%2FEMOaNwODKe27Nth0jgcFwjRomIyecWkFbRXii7oc%2BU8JAf0aLRQCGm3GC9jnJprzfmHuBtXUllPsTdcHDZnm1OQZZhA6nnSR9zxmwksFBlc7Sm2UCki7lwPLKpPPZv3pvN5n7TR%2Fwv0S6wjsimoK8ekRt6TfBP0r%2BcFSJZvU%2BNz2tf%2B4YmCYyKAigl9XW6cBFtRUXBTGDQYhaWX2pgx1TCrMwkC4Qt0Dao1hvbV03y7CBp7Sud5fhS8IDiPX6bsWC2BJtvKGMNVeobX00IhgD7zPZbj8PtllsKfK126pSREapFoawzN4dFuiY2KFt6z6kMzN7iY13K3bGi1pSqb5hGte8vmkuWWoKkMRbUT%2FXPYMS4Dg5pGz3uPz047b1bysN1XpwaKWm9%2BuzPJd78F5fTi5VCV00nwSqgGtSAg3viFbiorkq1nk5MnKGxsooVKYA1Y3fF18tEOtWy%2FtQciojKMO6i29kGOpYB5WanTaoXUK28LOJuHGANbHSZbxb6DT4Y94zmNgUGleVrrym6Jtcax4y2QZKyo0QfRyRS2NDUur8JTjx31t40sdo%2BTQd7f99nf63qJYs2g6MTLKTf4c7DhSUkCQLuDQHUMzZrs7eXxbC4Vs0bG%2FsWSeqZESfJcLVGSSvnoz5Rcg2QDmBW5Qcg00tJaJiI3YSFQ9mzczc3&X-Amz-Signature=9855eca5d71d1ee3114f9b7390a65e0781eefac9228a6b3ae48191220c2991de&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=adcc71b709ce77d1&x-notion-source=api)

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


![ChatGPT_Image_Jul_27_2026_12_44_07_PM.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/dcd998d6-74fa-4953-9828-ede9147d94e1/96609066-9b68-44f2-a62f-0ea042ad8a3c/ChatGPT_Image_Jul_27_2026_12_44_07_PM.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=ASIAZI2LB466TWZYAVVF%2F20261231%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20261231T230419Z&X-Amz-Expires=3600&X-Amz-Security-Token=IQoJb3JpZ2luX2VjEEYaCXVzLXdlc3QtMiJHMEUCIBx%2Byw9rX9zOAZldANYlXhj8h2FzJlQfUeJnOOyaY6m0AiEAqcsAo4bZ%2F01TItc91gaUSZPORMHTTrXS%2FlLpxr%2FNZlYqjgQIDxAAGgw2Mzc0MjMxODM4MDUiDNBneCtpKOAPGL1TeSrrAybxTaXrF5ns9gFK6ei%2BhZzZYbJBL2wXWn2X81dQohX7ornwMy0C7iqT%2F84LHSaEKBSEjjZGVsfbYDLCwqVDc6ykMHluYrSVF%2BZpOj0USGDCEta1bVlKuBW9YrUOTiR7gYCcTPVxPJ8KanM5Jg2Ih8SN5RnXYb3Uigq8wKDIvMVFR3I%2FJBl8GhoaV%2FEMOaNwODKe27Nth0jgcFwjRomIyecWkFbRXii7oc%2BU8JAf0aLRQCGm3GC9jnJprzfmHuBtXUllPsTdcHDZnm1OQZZhA6nnSR9zxmwksFBlc7Sm2UCki7lwPLKpPPZv3pvN5n7TR%2Fwv0S6wjsimoK8ekRt6TfBP0r%2BcFSJZvU%2BNz2tf%2B4YmCYyKAigl9XW6cBFtRUXBTGDQYhaWX2pgx1TCrMwkC4Qt0Dao1hvbV03y7CBp7Sud5fhS8IDiPX6bsWC2BJtvKGMNVeobX00IhgD7zPZbj8PtllsKfK126pSREapFoawzN4dFuiY2KFt6z6kMzN7iY13K3bGi1pSqb5hGte8vmkuWWoKkMRbUT%2FXPYMS4Dg5pGz3uPz047b1bysN1XpwaKWm9%2BuzPJd78F5fTi5VCV00nwSqgGtSAg3viFbiorkq1nk5MnKGxsooVKYA1Y3fF18tEOtWy%2FtQciojKMO6i29kGOpYB5WanTaoXUK28LOJuHGANbHSZbxb6DT4Y94zmNgUGleVrrym6Jtcax4y2QZKyo0QfRyRS2NDUur8JTjx31t40sdo%2BTQd7f99nf63qJYs2g6MTLKTf4c7DhSUkCQLuDQHUMzZrs7eXxbC4Vs0bG%2FsWSeqZESfJcLVGSSvnoz5Rcg2QDmBW5Qcg00tJaJiI3YSFQ9mzczc3&X-Amz-Signature=424331c6cbdd14e984dafb9cafd16b662d96caef0b5273b5d5d6b12774388c5a&X-Amz-SignedHeaders=host&x-amz-checksum-mode=ENABLED&x-id=GetObject&x-notion-signing-id=ee5af8cdf1a63cd9&x-notion-source=api)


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
