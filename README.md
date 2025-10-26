# Password-Manager usign C++

Lightweight command-line password manager written in C++.

This utility provides a terminal interface to create, manage and search password entries. It supports generating passwords, adding, editing and removing entries, sorting, and simple category management.

## Quick start (build & run)

Requirements: a C++ compiler (GCC/MinGW, clang or MSVC). On Windows you can use MSYS2/Mingw-w64.

From a shell inside the project folder:

```bash
g++ main.cpp -o password-manager
./password-manager
```

When the program starts you will be asked for a filename to use as the data store. Provide a filename (relative or absolute) and follow the interactive menu.

## Features

- Generate random passwords with options (length, include uppercase/lowercase/special characters).
- Add, edit and remove password entries.
- Search and sort entries by different fields.
- Manage categories for organizing entries.

## Usage notes

- The program runs in interactive mode and presents a numbered menu. Select an option and follow the prompts to perform actions.
- Password generation parameters (length and character sets) are requested when you choose to generate a password.
