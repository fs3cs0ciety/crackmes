#Passguess

<img width="322" height="65" alt="Screenshot 2025-12-16 195131" src="https://github.com/user-attachments/assets/b5b312d0-1837-4b5c-ae98-be5b27e46ed4" />

---
### Lets throw this thing inside of a debugger and see whats going on here
<img width="1456" height="653" alt="Screenshot 2025-12-16 195334" src="https://github.com/user-attachments/assets/f61c08df-ae79-4a6b-a1ee-7432abbe7af6" />

* Ok, so right off the rip we see a hardcoded password which made this way to easy but we are going to have some fun here with the binary.
* Below is a c snippet of what this program would look like based off the disassembly we are looking at inside of binary ninja.

```c
#include <stdio.h>
#include <string.h>

int main(int argc, char **argv, char **envp)
{
  char input[256];
  char *passwd = "7wtyr";

  printf("Guess the pass: ");
  scanf("%255s", input);

  if (strcmp(input, passwd) == 0)
  {
    printf("[OK] Pass Found\n");
  }  else {
    printf("[ERROR] Pass is incorrect\n");
  }

  return 0;
}
```

### Checking to see if `7Wtyr` password works
<img width="351" height="65" alt="Screenshot 2025-12-16 203731" src="https://github.com/user-attachments/assets/43af00d7-a3cf-41ee-8c00-7920ab9d3122" />

* Ok we see that the password that was hardcoded into the program was the correct password, but where was the fun in that lets just patch this binary to always jmp or in our case jump if equal to the success block. We are inverting the branch to a je instead of a jne because we know if we enter the wrong password it would not be equal to the string `7Wtyr` and take the incorrect password path.


<img width="905" height="59" alt="Screenshot 2025-12-16 204131" src="https://github.com/user-attachments/assets/96c50f42-c7a8-49c5-8d65-391f81022405" />

* After saving the patch we now can run it inside of our terminal and put any password we want and it will say it is correct!

<img width="390" height="157" alt="Screenshot 2025-12-16 204025" src="https://github.com/user-attachments/assets/a447f5e0-add2-41b9-94da-70b46479cfbc" />
