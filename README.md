# root-me-cracking-PE-0-protection
# Tools I Use:
1. Ghidra + IDA - Common reversing tools
2. VM to run the program - i used kali linux because it makes me feel like a script kiddie :)
3. MobaXterm - i need a way to connect to the machine
4. Playlist - because working without music is a crime: https://music.youtube.com/playlist?list=PLsaTaTh7fDWEq_JMpTKHqwNzmM3tDFQFy&si=RsgwNSH1G1gUVFfa
5. XL/Blue/RedBul/Moster or anything else that gives you energy
# Lets Start!
Ok, so we got PE (Portable Executable) 0 protection, lets try and run it to see what we need to do :)
```
root-me-cracking-PE-0-protection>ch15.exe
Usage: ch15.exe pass
root-me-cracking-PE-0-protection>ch15.exe 1234
Wrong password
```
so when running main, we suppose to see something like that:
```
int main(arg[])
{
    if(arg[1] && arg[1] == pass)
    {
        happy_flow;
        return 1;
    }
    sad_flow;
    return 1;
    
}
```
so lets start the IDA :)
after opening that in IDA, the main function looked a bit empty, so i decided to press Shift+F12 and search for the strings we see at the moment the program fails.
that led me to the function that checks the password, so in the assembly we can see a bit of an ugly if chain, this means that they checks every single character by itself, at the psudo code on the other hand, we can see this:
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
and we can see the format that we expected :)
so the password is being checked character by character (probably to make it harder to read as raw assembly) and we can see that the password is:
```
SPaCIoS
```
lets give it a try:
```
root-me-cracking-PE-0-protection> .\ch15.exe SPaCIoS
Gratz man :)
```
and that's it :) we got the password