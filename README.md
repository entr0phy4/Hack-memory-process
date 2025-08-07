# Heap Memory String Replacer

This repository contains a Python script that reads and modifies the heap memory of a running Linux process using the `/proc/<pid>/mem` and `/proc/<pid>/maps` interfaces.

## What It Does

The script searches for a specific string in the heap of a running process and replaces it with another string — useful for debugging, testing, or learning about memory manipulation in Linux.

## Warning

This script directly modifies process memory and should be used **carefully**. It requires appropriate permissions and can crash or corrupt the target process if misused.

## Usage

```bash
$ sudo ./heap_replacer.py <pid> <string_to_find> <string_to_replace>

