# Game Rental Management System

A console application written in C for managing a game-rental business: customers, games and rentals are stored in binary files using a block-structured file organization (TOF — *fichier organisé en blocs*) with modular headers.

## Key features

- Customer management (add, search, update, delete)
- Game catalog management
- Rental management linking customers and games
- Binary file storage with block structure
- Modular C code split across headers

## Tech stack

- C (console application)
- Binary file I/O

## Project status

Academic project demonstrating modular programming in C and file organization concepts.

## Running locally

Compile the C sources with a C compiler, for example:

```bash
gcc *.c -o system_manager
./system_manager
```
