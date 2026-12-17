# Linux Fundamentals: Directory Management and Introduction to Vim

As part of my journey towards becoming a DevOps Engineer, I've continued developing my Linux command-line skills.

This session focused on directory management, working with directory names containing spaces, and getting started with the Vim text editor.

## 1. Directory Management

I practised creating, navigating and removing directories using the following commands:

| Command | What it does |
|---|---|
| `mkdir` | Creates a directory |
| `mkdir -p` | Creates nested directories, including parent directories |
| `rmdir` | Removes an empty directory |
| `rm -r` | Removes a directory and its contents |
| `cd` | Changes directory |
| `cd ..` | Moves to the parent directory |
| `ls -R` | Lists directory contents recursively |

One important lesson was understanding the difference between `rmdir` and `rm -r`.

`rmdir` only works with empty directories, whereas `rm -r` removes directories and their contents. This command needs particular care because deleted files and directories may not be recoverable.

## 2. Working with Spaces in Directory Names

I learned that directory names containing spaces need to be handled carefully.

For example:

```bash
mkdir "My Project"
cd "My Project"
```

Alternatively, spaces can be escaped:

```bash
mkdir My\ Project
cd My\ Project
```

## 3. Practical Mini-Project

I created a small project directory structure to practise what I had learned.

```text
devops-app/
├── Project Notes/
└── src/
    └── components/
```

This helped reinforce directory creation, navigation and checking directory structures.

## 4. Introduction to Vim

I also started learning Vim, a terminal-based text editor commonly used in Linux environments.

I practised opening and editing a file called `example.txt`.

Some of the commands and keyboard shortcuts I learned:

| Key / Command | Purpose |
|---|---|
| `vim example.txt` | Opens or creates a file |
| `i` | Enters Insert mode |
| `Esc` | Returns to Normal mode |
| `v` | Enters Visual mode |
| `h` | Moves left |
| `j` | Moves down |
| `k` | Moves up |
| `l` | Moves right |
| `:wq` | Saves and quits |
| `:q!` | Quits without saving |

I also learned that Vim has different modes for editing, navigating and selecting text.

## 5. Key Takeaways

- Practised creating nested directory structures.
- Understood the difference between `rmdir` and `rm -r`.
- Learned how to work with spaces in directory names.
- Built a small project directory structure.
- Started using Vim and learned its basic modes and navigation keys.

## What's Next?

I'll continue strengthening my Linux fundamentals through practical exercises before moving further into Bash scripting.

This is part of my ongoing Road to DevOps journey, documenting what I learn and the practical skills I develop along the way.
