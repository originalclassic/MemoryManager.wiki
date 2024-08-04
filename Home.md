Overview
The Memory Manager is a custom memory management system designed to handle dynamic memory allocation and deallocation efficiently. It provides mechanisms to track allocated and deallocated memory, handle various memory requests, and prevent memory leaks.

Table of Contents
[Features](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#features)
[Getting Started](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#getting-started)
[Design](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#design)
[Architecture](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#architecture)
[Data Structures](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#data-structures)
[Algorithms](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#algorithms)
[Usage](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#usage)
[Initialization](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#initialization)
[Allocation](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#allocation)
[Deallocation](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#deallocation)
[Memory Status](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#memory-status)
[Error Handling](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#error-handling)
[Testing](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#testing)
[Contributing](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#contributing)
[License](https://github.com/originalclassic/MemoryManager/wiki/Home/_edit#license)
Features
Dynamic Allocation: Allocate memory for various data types and sizes.
Deallocation: Properly deallocate memory to prevent leaks.
Memory Tracking: Track allocated and deallocated memory for debugging and optimization.
Error Handling: Gracefully handle memory allocation failures and other errors.
Getting Started
To use the Memory Manager in your project, follow these steps:

Clone the Repository:

sh
Code kopieren
git clone https://github.com/yourusername/memory-manager.git
Include the Memory Manager:

Add the MemoryManager.h and MemoryManager.cpp files to your project.
Include the MemoryManager.h in your source files where you need memory management.
Build and Link:

Compile the source files and link them with your project.
Design
Architecture
The Memory Manager is designed with the following components:

MemoryManager Class: Manages memory allocation and deallocation.
MemoryBlock Class: Represents a block of memory.
MemoryPool Class: Manages a pool of memory blocks.
Data Structures
MemoryBlock: Holds information about the memory block size, allocation status, and pointers for managing free and used blocks.
MemoryPool: Maintains a list of free and allocated memory blocks, ensuring efficient memory reuse and management.
Algorithms
First-Fit Allocation: Allocates memory by finding the first block that fits the requested size.
Best-Fit Allocation: Allocates memory by finding the smallest block that fits the requested size.
Deallocation: Frees memory and consolidates adjacent free blocks to prevent fragmentation.
Usage
Initialization
Before using the Memory Manager, initialize it with the desired memory pool size:

cpp
Code kopieren
#include "MemoryManager.h"

int main() {
    MemoryManager::initialize(1024 * 1024); // 1 MB memory pool
    // Your code here
    return 0;
}
Allocation
Allocate memory using the allocate method:

cpp
Code kopieren
void* ptr = MemoryManager::allocate(256); // Allocate 256 bytes
Deallocation
Deallocate memory using the deallocate method:

cpp
Code kopieren
MemoryManager::deallocate(ptr); // Deallocate previously allocated memory
Memory Status
Check the memory status for debugging purposes:

cpp
Code kopieren
size_t usedMemory = MemoryManager::getUsedMemory();
size_t freeMemory = MemoryManager::getFreeMemory();
Error Handling
The Memory Manager handles errors such as allocation failures and invalid deallocations. Ensure to check the return values of allocate and deallocate methods and handle exceptions as necessary.

Testing
To ensure the Memory Manager functions correctly, run the provided unit tests located in the tests/ directory.

sh
Code kopieren
cd tests
./run_tests.sh
Contributing
Contributions are welcome! Please follow these steps to contribute:

Fork the repository.
Create a new branch for your feature or bug fix.
Commit your changes with descriptive messages.
Open a pull request.
License
This project is licensed under the MIT License.