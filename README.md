# 🔧 Configurable Logging and Debugging System Using C Preprocessor Directives

## 📌 Overview

This project demonstrates the **design and implementation of a configurable logging and debugging system using C preprocessor directives**.

The system allows developers to enable or disable different logging levels during compilation using preprocessor directives such as `#define`, `#ifdef`, `#ifndef`, `#if`, `#else`, and `#endif`.

This approach is especially useful in **Embedded C and firmware development**, where debugging messages may be required during development but can be disabled in the final production build.

---

## 🎯 Objectives

* Implement a configurable logging system using C.
* Understand and apply C preprocessor directives.
* Enable or disable debugging messages at compile time.
* Support multiple logging levels.
* Reduce unnecessary logging code in production builds.
* Improve debugging and maintainability of C programs.

---

## 🛠️ Technologies Used

* **Language:** C
* **Concepts:** C Preprocessor, Macros, Conditional Compilation
* **Compiler:** GCC
* **Platform:** Linux / Ubuntu

---

## 🔑 Preprocessor Directives Used

The project uses:

```c
#define
#undef
#ifdef
#ifndef
#if
#else
#endif
```

These directives control which logging features are included during compilation.

---

## 📊 Logging Levels

| Log Level | Purpose                                        |
| --------- | ---------------------------------------------- |
| `DEBUG`   | Detailed information useful during development |
| `INFO`    | General information about program execution    |
| `WARNING` | Indicates a possible problem                   |
| `ERROR`   | Indicates an error or failure                  |

---

## ⚙️ How It Works

Logging macros are conditionally compiled depending on the configuration.

Example:

```c
#define DEBUG

#ifdef DEBUG
#define LOG_DEBUG(msg) printf("[DEBUG] %s\n", msg)
#else
#define LOG_DEBUG(msg)
#endif
```

### When DEBUG is enabled

```text
[DEBUG] System initialized
```

### When DEBUG is disabled

The debug statement is removed during **preprocessing**, so it does not generate unnecessary logging code in the final build.

---

## 💻 Example Configuration

Debug mode can be enabled in the source code:

```c
#define DEBUG
```

It can also be enabled during compilation:

```bash
gcc -DDEBUG main.c -o main
```

Run the program:

```bash
./main
```

---

## 📁 Project Structure

```text
Configurable-Logging-System/
│
├── main.c
├── logging.h
├── README.md
└── output/
```

---

## 🚀 Compilation

Clone the repository:

```bash
git clone <your-repository-url>
```

Move into the project directory:

```bash
cd Configurable-Logging-System
```

Compile:

```bash
gcc main.c -o main
```

Run:

```bash
./main
```

To enable debug logging:

```bash
gcc -DDEBUG main.c -o main
./main
```

---

## 🔍 Key Features

* ✅ Compile-time logging configuration
* ✅ Multiple logging levels
* ✅ Simple macro-based implementation
* ✅ Easy to enable or disable debugging
* ✅ No changes required to application logic
* ✅ Suitable for Embedded C applications
* ✅ Helps reduce unnecessary debug output

---

## 🌐 Applications

This concept can be used in:

* Embedded Systems
* Microcontroller Firmware
* Device Drivers
* IoT Devices
* Automotive Systems
* Real-Time Embedded Applications
* System Software

---

## 📚 Learning Outcomes

Through this project, I gained practical knowledge of:

* C preprocessor directives
* Conditional compilation
* Macro implementation
* Compile-time configuration
* Debugging techniques
* Modular C programming
* Embedded software development concepts

---

## 🔮 Future Enhancements

* Add timestamp support.
* Add UART-based logging.
* Store logs in a file.
* Add configurable verbosity levels.
* Add log filtering.
* Integrate with ARM microcontrollers.
* Add RTOS-based logging support.

---

## 👨‍💻 Author

**Jayakrishna**

Embedded Systems Engineer
**Skills:** C, Embedded C, ARM LPC, Bare-Metal Programming, UART, SPI, I2C, CAN.

---

⭐ **If you find this project useful, consider giving the repository a star!**
