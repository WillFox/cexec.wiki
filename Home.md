Cexec was created to accomplish streamlined execution of commands on numerous types of distributed resources. 



The function and basic algorithm of cexec: 
1. Take a command, copy the contents of the current folder and its subdirectories over to the external resource
2. Execute the command.  
3. Cexec keeps track of the running process ID (PID) on the external resource.  
4. Once the process ends, cexec transfer is called and local files are updated with the external resources' results, as if the command was executed locally.


