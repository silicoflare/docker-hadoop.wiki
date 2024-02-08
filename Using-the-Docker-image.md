Whether you pulled the image or built it yourselves, follow these steps to use it.

## Steps
1. Create a new container out of the image using the run command. Replace `ANYNAME` in the command below with any name that you can remember, preferably your SRN.
```bash
docker run -it -p 9870:9870 -p 8088:8088 -p 9864:9864 --name ANYNAME hadoop
```

2. The container is created and you're faced with a prompt that looks like this: `root@6aaa78189146:/#`.

3. Now, type `init` to initialize everything. You will be asked to enter a PC name. Enter whatever you like. Next, choose a color for your prompt and press Enter. The script stops all processes, formats namenodes, starts all processes and shows the number, which is ideally 7 or 8.

4. Enter `source ~/.bashrc` to see all changes.