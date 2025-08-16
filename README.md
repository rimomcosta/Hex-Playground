# Hex Playground 🎯

**Write Executable Programs in Pure Hexadecimal - No Assembly Required!**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Platform](https://img.shields.io/badge/Platform-Web-blue.svg)](https://github.com/rimomcosta/Hex-Playground)

![Hex Playground Screenshot](screenshot.jpg)

## 📖 Overview

**Hex Playground** is a unique web-based tool that lets you create executable programs by typing **raw hexadecimal bytes directly** - no assembly language needed! It automatically generates valid ELF (Executable and Linkable Format) headers and shows you the assembly translation in real-time.

### **🎯 What Makes This Special**

Unlike traditional development where you write assembly → assemble → link → execute, Hex Playground lets you:
1. **Type hex bytes directly** (e.g., `48 C7 C0 01 00 00 00`)
2. **See instant assembly translation** (shows as `mov rax, 1`)
3. **Download a ready-to-run binary** (with proper ELF headers)

**No assembler needed. No linker needed. Just hex → executable!**

### **💡 Key Concept**
The CPU doesn't understand assembly - it only understands bytes. This tool lets you speak directly in the CPU's language while showing you the human-readable translation.

This tool is perfect for:
- 🎓 **Computer Science Education**: Understanding how CPUs actually execute instructions
- 🔍 **Security Research**: Analyzing shellcode and binary exploits
- ⚙️ **System Programming**: Learning ELF file structure hands-on
- 🐛 **Low-Level Debugging**: Seeing exactly what bytes make up your program

## ✨ Key Features

### 🔧 **ELF Binary Generation**
- **Automatic ELF Header Creation**: Generates valid 64-byte ELF headers
- **Program Header Management**: Creates proper 56-byte program headers
- **Multi-Platform Support**: Linux x86-64, macOS x86-64, and macOS ARM64
- **Memory Mapping**: Handles proper memory layout and entry points
- **Permission Management**: Configurable Read/Write/Execute bits

### 📝 **Hex Code Editor**
- **Direct Hexadecimal Input**: Type raw hex bytes (e.g., `48 C7 C0 01 00 00 00`)
- **Real-Time Assembly Preview**: See x86-64 assembly instructions as you type
- **Memory Offset Display**: Line numbers show where code loads in memory
- **Color Coding System**: Right-click to mark bytes with different colors
- **Smart Formatting**: Automatically formats and validates hex input

### 🎓 **Interactive Learning Tools**
- **Collapsible Headers**: Expandable ELF and Program header sections
- **Field Explanations**: Hover over headers for detailed descriptions
- **Dynamic Updates**: Headers automatically adjust based on code size
- **Built-in Cheatsheets**: Reference for opcodes, syscalls, and registers
- **Platform Switching**: Compare different target architectures

### 🚀 **Platform Support**
| Platform | Architecture | Base Address | ELF Format |
|----------|--------------|---------------|------------|
| **Linux x86-64** | x86-64 | `0x400000` | Standard Linux ELF |
| **macOS x86-64** | x86-64 | `0x100000000` | macOS-specific |
| **macOS ARM64** | ARM64 | `0x100000000` | ARM64 ELF |

## 🏗️ Architecture

### **File Structure**
```
hex_playground/
├── index.html          # Complete application (all code embedded here)
├── draft.txt           # Examples and ELF header documentation
├── README.md           # This file
├── cheatsheets.js      # Empty placeholder
├── script.js           # Empty placeholder
└── style.css           # Empty placeholder
```

### **Technical Implementation**
- **Single-File Application**: Everything is embedded in `index.html` for simplicity
- **Disassembly Engine**: [Capstone.js](https://github.com/alexaltea/capstone.js) for real-time assembly preview
- **Binary Generation**: Creates valid ELF files executable on target systems
- **Memory Layout**: Headers (120 bytes) + Your Code starting at offset `0x78`

## 🔍 **ELF File Structure**

### **ELF Header (64 bytes)**
The ELF header contains metadata about the file:

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| `0x00` | 4 | `e_ident_magic` | Magic number `0x7F + "ELF"` |
| `0x04` | 1 | `e_ident_class` | `0x02` = 64-bit architecture |
| `0x05` | 1 | `e_ident_data` | `0x01` = Little-endian |
| `0x06` | 1 | `e_ident_version` | `0x01` = EV_CURRENT |
| `0x07` | 1 | `e_ident_osabi` | `0x00` = System V ABI |
| `0x10` | 2 | `e_type` | `0x02` = ET_EXEC (executable) |
| `0x12` | 2 | `e_machine` | `0x3E` = EM_X86_64 |
| `0x18` | 8 | `e_entry` | Entry point address |
| `0x20` | 8 | `e_phoff` | Program header table offset |
| `0x34` | 2 | `e_ehsize` | ELF header size (64) |
| `0x36` | 2 | `e_phentsize` | Program header entry size (56) |
| `0x38` | 2 | `e_phnum` | Number of program headers (1) |

### **Program Header (56 bytes)**
The program header describes how to load the program:

| Offset | Size | Field | Description |
|--------|------|-------|-------------|
| `0x40` | 4 | `p_type` | `0x01` = PT_LOAD (loadable segment) |
| `0x44` | 4 | `p_flags` | Protection flags (R/W/X) |
| `0x48` | 8 | `p_offset` | File offset to segment data |
| `0x50` | 8 | `p_vaddr` | Virtual address in memory |
| `0x58` | 8 | `p_paddr` | Physical address (same as virtual) |
| `0x60` | 8 | `p_filesz` | Size in file |
| `0x68` | 8 | `p_memsz` | Size in memory |
| `0x70` | 8 | `p_align` | Alignment requirement |

## 🎯 **Common x86-64 Instructions**

### **Basic Instructions**
| Hex | Assembly | Description |
|-----|----------|-------------|
| `48 C7 C0 01 00 00 00` | `mov rax, 1` | Load immediate value 1 into RAX |
| `48 C7 C7 01 00 00 00` | `mov rdi, 1` | Load immediate value 1 into RDI |
| `48 C7 C6 A4 00 40 00` | `mov rsi, 0x4000A4` | Load address into RSI |
| `48 C7 C2 03 00 00 00` | `mov rdx, 3` | Load immediate value 3 into RDX |
| `0F 05` | `syscall` | Make system call |
| `48 31 FF` | `xor rdi, rdi` | Set RDI to zero |
| `C3` | `ret` | Return from function |

### **System Call Numbers (Linux x86-64)**
| Number | Name | Description |
|--------|------|-------------|
| `1` | `write` | Write to file descriptor |
| `2` | `open` | Open file |
| `3` | `close` | Close file descriptor |
| `9` | `mmap` | Map memory |
| `60` | `exit` | Terminate process |

### **File Descriptors**
| Number | Name | Description |
|--------|------|-------------|
| `0` | `stdin` | Standard input |
| `1` | `stdout` | Standard output |
| `2` | `stderr` | Standard error |

## 🚀 **Getting Started**

### **Prerequisites**
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No additional software installation required

### **Quick Start**
1. **Open** `index.html` in your web browser
2. **Select** your target platform (Linux x86-64 recommended for beginners)
3. **Type** hex code in the editor or click "Load Example"
4. **Watch** real-time assembly preview in the right panel
5. **Download** your binary with Ctrl+S (or Cmd+S on Mac)

### **Built-in Example: "Hi" Program**
Click "Load Example" to see a working program that prints "Hi\n" and exits:

```
48 C7 C0 01 00 00 00    # Sets RAX to 1 (write syscall)
48 C7 C7 01 00 00 00    # Sets RDI to 1 (stdout)
48 C7 C6 A2 00 40 00    # Sets RSI to 0x4000A2 (string address)
48 C7 C2 03 00 00 00    # Sets RDX to 3 (length of "Hi\n")
0F 05                    # Makes syscall
48 C7 C0 3C 00 00 00    # Sets RAX to 60 (exit syscall)
48 31 FF                 # Sets RDI to 0 (exit code)
0F 05                    # Makes syscall
48 69 0A                 # The string "Hi\n" (H=48, i=69, newline=0A)
```

**Note**: The string is at address `0x4000A2` because:
- Base: `0x400000`
- Headers: `0x78` 
- Code before string: `0x2A` (42 bytes)
- Total: `0x4000A2`

## 📚 **Tutorial: Creating a "hi" Command**

Let's create a simple program that prints "hi" to the terminal. **Remember: In Hex Playground, you work entirely in hexadecimal - no assembly language needed!**

### **Step 1: Understanding the Goal**
We want to create a program that:
1. Prints "hi" to standard output
2. Exits cleanly
3. Can be executed from the command line

### **Step 2: Understanding Memory Layout**
When your program runs, it's loaded at address `0x400000`. The layout is:
- `0x400000` - `0x400077`: ELF headers (generated automatically)
- `0x400078` onwards: Your hex code starts here

### **Step 3: The Hex Instructions We Need**

We need hex bytes that tell the CPU to:
1. Call the write system call to print "hi"
2. Call the exit system call to end cleanly

Here's what each hex sequence does:

| Hex Bytes | What It Does | Details |
|-----------|--------------|---------|
| `48 C7 C0 01 00 00 00` | Sets RAX register to 1 | System call #1 = write |
| `48 C7 C7 01 00 00 00` | Sets RDI register to 1 | File descriptor 1 = stdout |
| `48 C7 C6 A0 00 40 00` | Sets RSI to 0x4000A0 | Points to where our "hi" string will be |
| `48 C7 C2 02 00 00 00` | Sets RDX register to 2 | Length of "hi" = 2 bytes |
| `0F 05` | Makes system call | Executes the write |
| `48 C7 C0 3C 00 00 00` | Sets RAX to 60 | System call #60 = exit |
| `48 31 FF` | Sets RDI to 0 | Exit code 0 = success |
| `0F 05` | Makes system call | Executes the exit |
| `68 69` | The string "hi" | ASCII: h=0x68, i=0x69 |

### **Step 4: Complete Hex Program**
Here's exactly what you type into Hex Playground:

```
48 C7 C0 01 00 00 00
48 C7 C7 01 00 00 00
48 C7 C6 A0 00 40 00
48 C7 C2 02 00 00 00
0F 05
48 C7 C0 3C 00 00 00
48 31 FF
0F 05
68 69
```

**Important**: The address `0x4000A0` is calculated as:
- Base address: `0x400000`
- Plus header size: `0x78`
- Plus code before string: `0x28` (40 bytes of instructions)
- Total: `0x4000A0`

### **Step 5: Using Hex Playground**
1. **Open** `index.html` in your web browser
2. **Select** "Linux x86-64" as your target platform
3. **Click** "New Program" to clear the editor
4. **Type or paste** the hex code above into the editor
5. **Watch** the assembly preview on the right - it should show the instructions
6. **Press** Ctrl+S (or Cmd+S on Mac) to download the binary
7. **Save** it as `hi` (no extension needed)

### **Step 6: Testing Your Program on Linux**
```bash
# Make the file executable
chmod +x hi

# Run it
./hi

# Output:
hi
```

### **Step 7: Understanding What Happened**
When you typed the hex bytes:
1. **Hex Playground** automatically generated the ELF headers
2. **Your hex code** was placed at offset `0x78` in the file
3. **The string "hi"** ended up at offset `0xA0` (which becomes address `0x4000A0` in memory)
4. **When executed**, the CPU reads your hex bytes as machine instructions

### **Step 8: Try These Variations**

#### **Add a newline after "hi":**
```
48 C7 C0 01 00 00 00
48 C7 C7 01 00 00 00
48 C7 C6 A0 00 40 00
48 C7 C2 03 00 00 00    # Changed to 3 bytes
0F 05
48 C7 C0 3C 00 00 00
48 31 FF
0F 05
68 69 0A                 # Added 0A (newline)
```

#### **Print "Hello" instead:**
```
48 C7 C0 01 00 00 00
48 C7 C7 01 00 00 00
48 C7 C6 A0 00 40 00
48 C7 C2 05 00 00 00    # 5 bytes for "Hello"
0F 05
48 C7 C0 3C 00 00 00
48 31 FF
0F 05
48 65 6C 6C 6F          # "Hello" in hex
```

### **Step 9: Key Concepts to Remember**
- **You write in hex only** - the assembly preview is just for understanding
- **Headers are automatic** - focus on your code
- **Memory addresses matter** - your code starts at `0x400078`
- **Every byte counts** - one wrong hex digit breaks everything

## 🎮 **More Examples**

### **Sum and Print Number**
This example from `draft.txt` adds two numbers (123 + 21 = 144) and prints the result:

```
48 C7 C0 7B 00 00 00          # Set RAX to 123
48 83 C0 15                   # Add 21 to RAX (result: 144)
48 BF 0A 10 40 00 00 00 00 00 # Set RDI to buffer address
C6 07 0A                      # Store newline at buffer end
48 BB 0A 00 00 00 00 00 00 00 # Set RBX to 10 (divisor)
48 C7 C1 01 00 00 00          # Set RCX to 1 (byte counter)
48 31 D2                      # Clear RDX (for division)
48 F7 F3                      # Divide RAX by RBX
80 C2 30                      # Add '0' to remainder (ASCII)
48 FF CF                      # Move buffer pointer back
88 17                         # Store digit at pointer
48 FF C1                      # Increment counter
48 85 C0                      # Check if quotient is 0
75 F1                         # Loop if not zero
48 C7 C0 01 00 00 00          # Set RAX to 1 (write)
48 89 FE                      # Copy buffer pointer to RSI
48 89 CA                      # Copy count to RDX
48 C7 C7 01 00 00 00          # Set RDI to 1 (stdout)
0F 05                         # Make syscall
48 C7 C0 3C 00 00 00          # Set RAX to 60 (exit)
48 31 FF                      # Clear RDI (exit code 0)
0F 05                         # Make syscall
```

This demonstrates:
- Arithmetic operations (ADD)
- Division and modulo for number-to-string conversion
- Looping with conditional jumps
- Dynamic string building

## 🔧 **Advanced Features**

### **Color Coding System**
- **Right-click** any hex byte to open the color menu
- **8 different colors** available for organizing your code
- **Visual grouping** of related instructions or data

### **Header Inspection**
- **Click** the arrow icons to expand/collapse header sections
- **Hover** over header fields for detailed explanations
- **Dynamic updates** as you modify your code

### **Platform Switching**
- **Compare** how different platforms handle the same code
- **Understand** architecture-specific differences
- **Test** cross-platform compatibility

### **Real-Time Validation**
- **Immediate feedback** on hex input validity
- **Assembly preview** updates as you type
- **Error detection** for malformed instructions

## 🐛 **Troubleshooting**

### **Common Issues**

#### **Program Won't Execute**
- **Check permissions**: Ensure the file is executable (`chmod +x filename`)
- **Verify platform**: Make sure you're running on the correct architecture
- **Check headers**: Verify ELF headers are properly generated

#### **Assembly Preview Not Working**
- **Check Capstone.js**: Ensure the disassembly library loaded correctly
- **Verify hex input**: Make sure your hex code is valid
- **Check platform**: Some platforms have limited disassembly support

#### **Program Crashes**
- **Verify syscall numbers**: Use correct system call numbers for your OS
- **Check memory addresses**: Ensure string addresses are correct
- **Validate instruction encoding**: Verify hex bytes form valid x86-64 instructions

### **Debugging Tips**
1. **Start simple**: Begin with basic programs before adding complexity
2. **Use the example**: The built-in example is a working reference
3. **Check the preview**: Assembly preview helps catch encoding errors
4. **Test incrementally**: Add features one at a time
5. **Use color coding**: Organize your code visually for easier debugging

## 📖 **Learning Resources**

### **ELF Format**
- [ELF Specification](https://refspecs.linuxfoundation.org/elf/elf.pdf)
- [Understanding ELF](https://linux-audit.com/elf-binaries-on-linux-understanding-and-analysis/)

### **x86-64 Assembly**
- [x86-64 Assembly Guide](https://cs.lmu.edu/~ray/notes/x86assembly/)
- [Linux System Call Table](https://github.com/torvalds/linux/blob/master/arch/x86/entry/syscalls/syscall_64.tbl)

### **System Programming**
- [Linux Programming Interface](https://man7.org/tlpi/)
- [Advanced Programming in Unix Environment](https://man7.org/tlpi/)

## 🤝 **Contributing**

Contributions are welcome! Here are some areas where you can help:

### **Code Improvements**
- **Bug fixes** and error handling
- **Performance optimizations**
- **Additional platform support**
- **Enhanced disassembly features**

### **Documentation**
- **Tutorial improvements**
- **Code examples**
- **Architecture explanations**
- **Troubleshooting guides**

### **Features**
- **Additional instruction sets** (ARM, RISC-V)
- **Debugging tools**
- **Binary analysis features**
- **Integration with other tools**

### **How to Contribute**
1. **Fork** the repository
2. **Create** a feature branch
3. **Make** your changes
4. **Test** thoroughly
5. **Submit** a pull request

## 📄 **License**

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 **Acknowledgments**

- **Capstone.js** team for the excellent disassembly library
- **ELF specification** contributors for the detailed format documentation
- **x86-64 community** for instruction set documentation
- **Open source community** for inspiration and feedback

## 📞 **Support**

If you need help or have questions:

- **Open an issue** on GitHub for bugs or feature requests
- **Check the documentation** for common questions
- **Review the examples** for usage patterns
- **Join discussions** in the community

---

**Happy hex coding! 🎉**

*Remember: The best way to learn low-level programming is to experiment. Start simple, build incrementally, and don't be afraid to break things - that's how you learn!*
