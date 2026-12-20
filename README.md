# Fixing a Data Race in Linux Test Project (LTP)

## Overview

This repository documents my contribution to the Linux Test Project (LTP).

The patch addresses a data race involving the shared `stop` variable in:

`testcases/kernel/syscalls/preadv2/preadv203.c`

## The Problem

The original implementation declared the shared variable as `volatile int stop`.

Multiple threads accessed this variable concurrently:

- `nowait_reader()`
- `writer_thread()`
- `cache_dropper()`
- `verify_preadv2()`

The `volatile` qualifier does not guarantee atomicity or thread synchronization.

Concurrent unsynchronized reads and writes can result in a data race and undefined behavior under the C memory model.

## The Solution

The patch replaces `volatile int stop` with `tst_atomic_t stop`.

Direct reads and writes were replaced with the LTP atomic operations:

- `tst_atomic_load(&stop)`
- `tst_atomic_store(1, &stop)`

All accesses to the shared variable were converted to use these operations.

## Validation

- Successfully built the modified test.
- Created a separate ThreadSanitizer-instrumented build.
- Verified ThreadSanitizer linkage and instrumentation in the resulting binary.
- Reviewed the patch for formatting issues.

The test was not executed. No runtime ThreadSanitizer result is claimed.

## Submission Status

The patch was submitted through the official Linux Test Project mailing list.

Subject: `[PATCH] preadv203: fix data race on stop variable`

The patch is awaiting maintainer review. Submission does not imply acceptance or merging.

## Patch

See `0001-preadv203-fix-data-race-on-stop-variable.patch`.

## Technologies and Concepts

- C
- Linux
- Multithreading
- Data races
- Atomic operations
- ThreadSanitizer
- Linux Test Project
