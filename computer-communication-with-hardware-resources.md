### How running Processes on your computer communication with hardware resources

![image](https://github.com/user-attachments/assets/4ca90484-1d49-4ce6-ad97-be47569b4a14)

This diagram illustrates how processes on your computer interact with hardware components via the **kernel** using **system calls**.

1. **Processes running on your computer**:
   - These are the programs that are actively running on your system, such as:
     - **Chrome**: A web browser.
     - **Terminal**: A command-line interface.
     - **Spotify**: A music streaming app.
     - **NodeJS**: A runtime environment for executing JavaScript.
   - Each of these applications operates as a separate process on your computer.
 
2. **System Calls**:
   - A **system call** is a mechanisms how a running program asks/request the operating system’s kernel for a service. These services typically involve access to hardware components like the CPU, memory, or disk.
   - Examples of system calls:
     - Reading from a file.
     - Allocating memory.
     - Accessing the network.
   - In this diagram, each of the processes (like Chrome or Spotify) makes system calls to the kernel to interact with the hardware.

3. **Kernel**:
   - The **kernel** is the core part of the operating system that manages the system's resources(RAM,CPU)  and hardware(Hard Disk / SSD,GPU,NIC) . It acts as an intermediary between running programs and the underlying hardware.
   - The kernel ensures that programs can access resources like CPU, memory, or the hard disk securely and efficiently.

4. **Hardware Components**:
   - The kernel controls access to the key hardware components:
     - **CPU**: The central processing unit, which executes the instructions of programs.
     - **Memory**: RAM (random-access memory), where active programs store data they are using.
     - **Hard Disk**: Long-term storage for files and data.

### Workflow:

- Each running process (Chrome, Terminal, etc.) makes system calls to ask/request the kernel to communicate/interact with the hardware
- The **kernel** interprets these requests and interacts with the necessary hardware components (CPU, Memory, Hard Disk) on behalf of the process.

In summary, this diagram represents how running programs communicate with your computer’s hardware through the kernel using system calls, ensuring that hardware resources are managed efficiently and securely.

###  How the operating system kernel interacts with software applications and handles system calls, 
particularly when applications have dependencies on different versions ?

![image](https://github.com/user-attachments/assets/56f72a60-0350-4259-a393-084f2cf08cae)

![image](https://github.com/user-attachments/assets/1fc4aaef-7a22-44dd-948d-27fa558962b2)


The diagram illustrates how the operating system'S kernel interacts with software applications and handles system calls, particularly when applications have dependencies on different versions of Python. Here's a breakdown:

### 1. **Applications (Chrome and NodeJS)**:
   - **Chrome**: Requires **Python v2** to properly working or functioning.
   - **NodeJS**: Requires **Python v3** to properly working or functioning.
   - These applications are placed at the top layer, showing that they rely on system calls to communicate with the operating system.

### 2. **System Calls**:
   - Both applications (Chrome and NodeJS) communicate with the operating system's kernel via **System Calls**. System calls are mechanisms that allow programs to request services from the kernel, like accessing hardware resources or managing files.

### 3. **Kernel**:
   - The **Kernel** sits in the middle layer and is responsible for managing the system resources, hardware, and processes . It ensures that the system calls made by Chrome and NodeJS are handled properly and also ensures each application gets access to the appropriate version of Python needed for execution.
   - The kernel abstracts hardware complexities and manages how the software interacts with system resources like memory, CPU, and hard disk.

### 4. **Hard Disk Segments**:
   - Below the kernel is the **Hard Disk**, which contains two distinct segments:
     - One segment is allocated to **Python v2** for Chrome.
     - Another segment is allocated to **Python v3** for NodeJS.
   - These segments are likely different environments or virtual environments set up to allow different versions of Python to coexist on the same system without conflict.

### Summary:
- **Chrome** uses Python v2, and **NodeJS** uses Python v3. Both applications interact with the kernel via system calls, and the kernel manages the different Python versions stored on the hard disk, ensuring that the correct version is used for each application. This setup allows multiple Python versions to coexist and serve different applications that require specific versions.