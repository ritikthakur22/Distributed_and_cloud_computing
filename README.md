<div align="center">

# ☁️ Distributed and Cloud Computing (`ENCT 411`)

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Java RMI](https://img.shields.io/badge/Java_RMI-Remote_Method_Invocation-007396?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab_1-Completed-2ea44f?style=for-the-badge)

**Lab implementations for Distributed and Cloud Computing (`ENCT 411`)**

</div>

---

## 🧪 Lab 1: Implementation of Java RMI

A client–server **Calculator** application built with **Java Remote Method Invocation (RMI)**, demonstrating how a client invokes methods on a remote object running in another JVM over TCP/IP.

### ✨ Features
- ➕ **Addition** (`add(a, b)`)
- ➖ **Subtraction** (`subtract(a, b)`)
- ✖️ **Multiplication** (`multiply(a, b)`)
- ➗ **Division** (`divide(a, b)`) with zero-division `RemoteException` handling

---

### 📁 Project Structure

```text
Distributed_and_cloud_computing/
└── lab1/
    ├── RmiServerIntf.java   # Remote interface extending java.rmi.Remote
    ├── RmiServer.java       # Server implementation & RMI Registry (port 1099)
    ├── RmiClient.java       # Client lookup & remote method invocation
    └── Ouput 1.png          # Execution output screenshot
```

---

### ⚙️ How It Works

1. **`RmiServerIntf`** defines the remote contract (`add`, `subtract`, `multiply`, `divide`), with every method declaring `throws RemoteException`.
2. **`RmiServer`** extends `UnicastRemoteObject`, starts the RMI Registry on port `1099` via `LocateRegistry.createRegistry(1099)`, and binds the service as `//localhost/CalculatorService`.
3. **`RmiClient`** looks up `//localhost/CalculatorService` using `Naming.lookup(...)` to obtain a stub, reads two integers from the user, and invokes the remote methods.

---

### 🚀 Compile & Run

```bash
# 1. Navigate to lab1 and compile
cd lab1
javac *.java
```

**Terminal 1 — Start the RMI Server:**
```bash
java RmiServer
```

**Terminal 2 — Run the RMI Client:**
```bash
java RmiClient
```

---

### 📸 Output

![Lab 1 Output](lab1/Ouput%201.png)

---

### 💬 Discussion

Java RMI enables distributed objects to communicate seamlessly across separate JVMs using a **stub–skeleton** architecture. In this lab, `LocateRegistry.createRegistry(1099)` starts an embedded RMI registry on port `1099`, eliminating the need to run `rmiregistry` separately. The server binds the remote `CalculatorService` object, and the client retrieves a remote reference (stub) via `Naming.lookup(...)`. When the client invokes methods like `add(a, b)` or `divide(a, b)`, RMI transparently handles parameter marshaling, network transport over TCP/IP, and unmarshaling of return values or `RemoteException`s (such as division by zero).

---

### 📚 What I Learned

- **Remote Interfaces:** How to define a remote contract by extending `java.rmi.Remote` and declaring `RemoteException` on all remote methods.
- **Exporting Remote Objects:** Extending `UnicastRemoteObject` to make server objects reachable over the network.
- **RMI Registry & Naming:** Creating an RMI registry on port `1099` and binding/looking up services with `Naming.rebind()` and `Naming.lookup()`.
- **Distributed Error Handling:** Propagating server-side errors (e.g., dividing by zero) back to the client cleanly using `RemoteException`.
- **Port & Compilation Management:** Ensuring Java filenames match `public` class/interface names exactly and resolving port `1099` conflicts when restarting the server.

---

### ✅ Conclusion

The Java RMI Calculator application was successfully implemented, compiled, and executed. The client communicated with the remote server over `localhost:1099` and accurately performed addition, subtraction, multiplication, and division, demonstrating the core principles of distributed object computing in Java.
