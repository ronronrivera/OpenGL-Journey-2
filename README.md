# OpenGL Journey 2 🎮

A personal project to re-learn modern OpenGL from the ground up — working through foundational concepts step by step, written in C/C++.

---

## 🗺️ Progress

| Chapter | Topic | Status |
|---------|-------|--------|
| 01 | Create Window | ✅ Done |
| 02 | Hello Triangle | ✅ Done |

---

## 🛠️ Prerequisites

Make sure you have the following installed:

- **GCC / Clang** (C/C++ compiler)
- **Make**
- **OpenGL** (usually provided by your GPU driver)
- **GLFW** — window creation and input handling
- **GLAD** or **GLEW** — OpenGL function loader (check each project's source for which is used)

### Installing dependencies (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install build-essential libglfw3-dev libgl1-mesa-dev
```

### Installing dependencies (Arch)

```bash
sudo pacman -S base-devel glfw-x11 mesa
```

### Installing dependencies (macOS with Homebrew)

```bash
brew install glfw
```

---

## 🚀 Building & Running

Each chapter is its own self-contained directory with its own `Makefile`.

```bash
# Navigate to a chapter
cd create_window

# Build
make

# Run the output binary (name may vary)
./main
```

Repeat the same steps for `hello_triangle` and any future chapters.

---

## 📚 References

- [LearnOpenGL.com](https://learnopengl.com) — the go-to guide for modern OpenGL
- [GLFW Documentation](https://www.glfw.org/docs/latest/)
- [OpenGL Reference Pages](https://www.opengl.org/sdk/docs/man/)

---

## 📝 Notes

This is a learning repo — code here is meant to be readable and experimental, not production-ready. Expect plenty of comments and iteration as concepts get revisited and refined.
