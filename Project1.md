# [](#header-1)<span style="color:#088A08"> *Operating System Project1: Simple user-level unix shell* </span>

## *Design Goal 🥅*
To design a new simple user-level Unix shell.

<br><br><br>

## *Background Information :information_source:*
### Unix Shell
  - Shell is a user interface for access to an operating system’s services. Shell receives User’s commands and passes on to the Kernel and get responses.
  - Basically, shell operates in this way
1. User types command to the prompt.
2. Shell creates a child process.
3. Child process execute the command.

### Shell can be run in two ways : Interactive mode & Batch mode
  1. In interactive mode, shell displays a prompt and user types in a command at the prompt.

```
$ ./ shell
prompt >
prompt > ls
(ls output is shown ...)
prompt > ls -al ; cat file
( outputs of two commands can be shown intermixed )
prompt > quit
$
```

  2. In batch mode, shell is started by specifying a batch file on its command line. The batch file contains the list of commands that should be executed.

```
$ vi [ batchfile ]
ls
/ bin /ls -al
ls ; pwd ; cat file

$ ./ shell [ batchfile ]
ls
( output of "ls ")
/ bin /ls -al
( output of "/ bin /ls -al ")
ls ; pwd ; cat file
( outputs of "ls", " pwd", " cat file ".
this can be shown intermixed )
$
```

<br><br><br>

## *Implementation :mag:*
- Shell handles command following these protocol:
  1. get line
  2. trim white space (at the left and right end of the line)
  3. parse the line with ';'
  4. parse each command with space(e.g. ls -al = ls, -al)

<br>

- function to get line

```c
/*
 * @param[in]   input - input string
 * @param[in]   n - necessity for getline function
 * @param[in]   bsize - buffer size for dynamic allocation
 * @param[out]  input - processed input string
 */
char *get_line(char *input, size_t n, int* bsize) {
    input = NULL;
    size_t r = getline(&input, &n, stdin);
    if(r <= 1) {
        return NULL;
    }
    while(r > *bsize) {
        (*bsize) *= 2;
        input = realloc(input, *bsize);
    }
    input[strlen(input) - 1] = 0;
    return input;
}
```

<br>

- function to trim white spaces

```c
/*
 * @param[in]   str - string that you want to remove whitespaces
 */
void trim(char *str) {
    int ix = 0;
    int i = 0;
    while(str[ix] == ' ' || str[ix] == '\t' || str[ix] == '\n') {
        ix++;
    }
    while(str[i + ix] != '\0') {
        str[i] = str[i + ix];
        i++;
    }
    str[i] = '\0';
    i = 0;
    ix = -1;
    while(str[i] != '\0') {
        if(str[i] != ' ' && str[i] != '\t' && str[i] != '\n') {
            ix = i;
        }
        i++;
    }
    str[ix + 1] = '\0';
}
```

<br>

- function to parse a single command by the space ' '

```c
/*
 * @param[in]   input - single command
 * @param[in]   bsize - size of a command for dynamic allocation
 * @param[out]  command - tokenized command(pointer array)
 */
char **get_parsed(char *input, int *bsize) {
    char **command = malloc((*bsize)*sizeof(char *));
    char *separator = " \t\n";
    char *parsed;
    int ix = 0;
    parsed = strtok(input, separator);
    while(parsed != NULL) {
        command[ix++] = parsed;
        parsed = strtok(NULL, separator);
    }
    command[ix] = NULL;
    return command;
}
```

<br>

- function to parse a single line into multiple commands with ';'

```c
/*
 * @param[in]   input - a single line
 * @param[in]   bsize - size of a command for dynamic allocation
 * @param[in]   ix - to hand over the number of commands in a single line
 * @param[out]  command - tokenized command(pointer array)
 */
char **get_parsed2(char *input, int *bsize, int *ix) {
    char **command = malloc((*bsize)*sizeof(char *));
    char *separator = ";";
    char *parsed;
    parsed = strtok(input, separator);
    while(parsed != NULL) {
        command[(*ix)++] = parsed;
        parsed = strtok(NULL, separator);
    }
    command[*ix] = NULL;
    for(int i =0; i<(*ix); i++) {
        trim(command[i]);
    }
    return command;
}
```

<br>

Once the parsing process is done, process `fork` and the child process will `exec` the command.

```c
/*
 * @param[in]   cmd0 - command[0] (first part of command, e.g. ls)
 * @param[in]   cmd - command (double pointer)
 */
void myfork(char *cmd0, char **cmd) {
    int s, t;
    int pid = fork();
   
    // error handling (failed fork)
    if(pid < 0) {
        fprintf(stderr, "fork failed\n");
        exit(1);
    }
    // execute
    if(pid == 0) {
        t = execvp(cmd0, cmd);       
        if(t < 0) {
            printf("execution failed\n");
            exit(0);
        }
        fprintf(stderr, "this should never be seen\n");
        exit(1);            
    }
    wait(&s);
}
```

<br><br><br>

## *System Evaluation :squid:*
- Basic commands on interactive mode
<img src="https://user-images.githubusercontent.com/37931902/57212549-0879ae00-701f-11e9-8162-64acd4a63d67.png" width=650">

<br>

- Multiple commands work in the same line
<img src="https://user-images.githubusercontent.com/37931902/57212545-07e11780-701f-11e9-8a5f-05ba2f790435.png" width=650">

<br>

As an example, I added a text le and run as a batch mode. The le contains:
```
who
pwd
ls -al
who ; pwd ; ls -al
```

The text le is located in src directory.

<br>

- Batch mode
<img src="https://user-images.githubusercontent.com/37931902/57212546-0879ae00-701f-11e9-915f-e878736b5d72.png" width=650">

<br>

- Quit command
<img src="https://user-images.githubusercontent.com/37931902/57212547-0879ae00-701f-11e9-8f9a-00b8095e54ce.png" width=650">

<br><br><br>

