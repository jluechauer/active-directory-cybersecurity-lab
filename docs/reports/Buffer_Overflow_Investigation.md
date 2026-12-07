# Buffer-Overflow Concepts and Remediation Lab

**Environment:** Kali Linux  
**Tools:** GCC 16.2.0, GDB 18.1, Python 3, checksec  
**Program:** Local test program with a 16-byte character buffer

## 1. Initial investigation
The initial program used the unsafe `strcpy()` function to copy user-supplied input into a fixed-size 16-byte buffer without checking the destination capacity.

Observed behavior:
1. A 5-character input fit in the buffer.
2. A 15-character input fit exactly when the terminating null byte was included.
3. A 16-character input required 17 bytes including the null terminator.
4. The program accepted the oversized input and terminated normally.

Normal termination does not make the memory operation safe. An out-of-bounds write can corrupt adjacent memory, and undefined behavior does not guarantee a crash.

## 2. Initial binary protections
The original binary's checksec results showed:
- Partial RELRO
- No stack canary
- NX enabled
- PIE enabled
- FORTIFY disabled

## 3. Remediation
A corrected program, `buffer_lab_fixed.c`, was created with:
- Input-length validation using `strlen()`
- Rejection of input 16 characters or longer
- Bounded copying with `snprintf()` and the destination buffer size

The corrected program was compiled with:

```bash
gcc -g -O2 -Wall -Wextra -D_FORTIFY_SOURCE=2 \
  -fstack-protector-strong -Wl,-z,relro,-z,now \
  -o buffer_lab_fixed buffer_lab_fixed.c
```

The resulting checksec output showed Full RELRO, a stack canary, NX, PIE, and FORTIFY enabled.

## 4. Functional tests
- Normal input (`Hello`) was accepted.
- Oversized 16-character input was rejected with an error message.

## 5. Conclusion and scope
The exercise demonstrated an unsafe memory-copy operation, an out-of-bounds write condition, and practical source-level and compiler-level mitigations.

This was a controlled local demonstration. No control-flow hijack, shellcode execution, or working exploit was developed.
