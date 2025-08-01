
# Research Log: Cracking PE 0 Protection (root-me)

## Tools Used
- **Ghidra** / **IDA**: Reverse engineering and disassembly
- **VM (Kali Linux)**: Isolated environment for running the binary
- **MobaXterm**: Remote connection to the VM
- **Music Playlist**: Because woerking without music is a crime [YouTube Music](https://music.youtube.com/playlist?list=PLsaTaTh7fDWEq_JMpTKHqwNzmM3tDFQFy&si=RsgwNSH1G1gUVFfa)
- **Energy Drinks**: XL/Blue/RedBull/Monster or anything that gives you energy

---

## 1. Initial Exploration

**Objective:** Analyze the protection on the provided PE binary (`ch15.exe`).

**First Run:**
```
root-me-cracking-PE-0-protection> ch15.exe
Usage: ch15.exe pass
root-me-cracking-PE-0-protection> ch15.exe 1234
Wrong password
```

**Hypothesis:** The binary expects a password as a command-line argument. If correct, it prints a success message; otherwise, it fails.

---

## 2. Static Analysis

**Method:**
- Opened the binary in IDA.
- Searched for string references (Shift+F12) to locate password check logic.
- Found a function with a chain of character comparisons.

**Extracted Pseudocode:**
```
int __cdecl password_check(_BYTE *a1, int a2)
{
  if ( a2 == 7
    && *a1 == 'S'
    && a1[1] == 'P'
    && a1[2] == 'a'
    && a1[3] == 'C'
    && a1[4] == 'I'
    && a1[5] == 'o'
    && a1[6] == 'S' )
  {
    printf("Gratz man :)");
    exit(0);
  }
  return puts("Wrong password");
}
```

**Observation:**
- The password is checked character by character.
- The required password is clearly visible in the logic.

---

## 3. Solution & Verification

**Password Identified:**
```
SPaCIoS
```

**Test:**
```
root-me-cracking-PE-0-protection> .\ch15.exe SPaCIoS
Gratz man :)
```

---

## 4. Conclusion

- The binary uses simple character-by-character password checking.
- Reverse engineering tools quickly revealed the logic and the password.
- No advanced protection or obfuscation was present.

**Status:** Challenge solved.