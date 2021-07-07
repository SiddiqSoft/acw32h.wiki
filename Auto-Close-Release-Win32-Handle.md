Auto Closing/Releasing Win32 Handle Objects

# Objective
Make it easy to track the Win32 `HANDLE` and `HINTERNET` objects while keeping their use as drop-in replacement for their respective `HANDLE` or `HINTERNET` objects.
Use only when you're holding objects that your application is required to close/release.

# Requirements
- C++17
- Useful for Windows projects

# Usage
git submodule

# Layout
The repository does not include the usual .gitignore, .clang-format, etc. as I'd like you to have the option of using this as a submodule.