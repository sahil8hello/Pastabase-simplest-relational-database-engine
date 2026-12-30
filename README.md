# Pastabase

A lightweight, persistent relational database engine written in C from scratch. Pastabase implements a page-based B-Tree storage engine, compact binary row serialization, a disk-backed pager, and an interactive REPL.

## Features

- **Persistent Storage**: 4 KB fixed-size pages managed by a custom pager using POSIX file I/O (`open`, `lseek`, `read`, `write`), flushed cleanly to disk on exit.
- **B-Tree Indexing**: Supports $O(\log N)$ key lookups via binary search across internal and leaf nodes, with automatic leaf and internal node splitting.
- **Linked Leaf Scans**: Leaf nodes maintain sibling pointers (`next_leaf`) for fast sequential table scans (`select`) in sorted key order.
- **Compact Binary Serialization**: Rows are packed directly into page memory using explicit byte offsets (`memcpy`) to eliminate C struct padding overhead.
- **Input Validation**: Enforces unique primary keys, non-negative 32-bit integer IDs, and strict column length limits.
- **Interactive REPL**: Supports SQL-like statements alongside dot meta-commands for inspecting the B-Tree structure and storage constants.

## Architecture & Storage Layout

| Component | Details |
| :--- | :--- |
| **Page Size** | `4096` bytes (4 KB) |
| **Max Pages** | `400` pages per table |
| **Row Schema** | `id` (`uint32_t`), `username` (`char[33]`), `email` (`char[256]`) |
| **Row Size** | `293` bytes (serialized) |
| **Node Types** | `NODE_INTERNAL` (keys + child page pointers) and `NODE_LEAF` (keys + serialized rows + next-leaf pointer) |
| **Internal Node Max Cells** | `3` (intentionally small to exercise multi-level splitting) |

## Getting Started

### Prerequisites

- GCC (or any C99/C11-compatible compiler)
- Linux, macOS, or Windows (via WSL) — uses POSIX headers (`<unistd.h>`, `<fcntl.h>`, `<sys/stat.h>`)

### Build

```bash
gcc -Wall -Wextra -O2 pasta.c -o pastabase
```

### Run

Pass a database filename as a command-line argument. If the file does not exist, Pastabase creates and initializes it automatically.

```bash
./pastabase mydb.db
```

## Usage & Commands

Once inside the `pastabase >` prompt, the following commands are available:

| Command | Description |
| :--- | :--- |
| `insert <id> <username> <email>` | Insert a new row (`id >= 0`, `username` $\le$ 32 chars, `email` $\le$ 255 chars) |
| `select` | Print all rows in sorted key order |
| `.btree` | Print the current B-Tree structure (internal nodes, keys, and leaf nodes) |
| `.constants` | Print row size, header sizes, and cell capacity constants |
| `.help` | Display the list of available commands |
| `.exit` | Flush all pages to disk and exit cleanly |

### Example Session

```text
$ ./pastabase test.db
pastabase > insert 1 alice alice@example.com
Executed.
pastabase > insert 2 bob bob@example.com
Executed.
pastabase > select
(1, alice, alice@example.com)
(2, bob, bob@example.com)
Executed.
pastabase > .btree
Tree:
- leaf (size 2)
  - 1
  - 2
pastabase > .exit
```

## Limitations & Future Improvements

- Single hardcoded table schema (`id`, `username`, `email`).
- No `UPDATE` or `DELETE` operations yet.
- Pages are flushed on `.exit`; crash recovery / write-ahead logging (WAL) is not implemented.
- No page eviction policy (all accessed pages remain in memory up to `TABLE_MAX_PAGES`).

## Acknowledgments

Built following the architecture and concepts from [cstack's *Let's Build a Simple Database*](https://cstack.github.io/db_tutorial/).
