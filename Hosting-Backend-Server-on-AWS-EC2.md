#### Repository Link - https://github.com/SimPPL/arbiter-backend

### Launching an EC2 Instance on AWS

1. Log into [AWS](https://signin.aws.amazon.com/signin)
2. Search for EC2 from your AWS dashboard
3. Click on `Launch Instance`
4. Select the latest Ubuntu Image
5. Set the instance type to `t2.micro` (You can use more powerful instance if required)
6. Select an existing key pair or create a new one (You will need this to ssh into the instance later)
7. Click on `Launch Instance`

The instance is successfully created.

### Connecting to the EC2 Instance

1. Go to your EC2 dashboard
2. Click on `instances (running)`
3. Select the instance you want to connect to
4. Press `connect`
5. Select `ssh client` option
6. Copy the ssh cmd to your terminal which will look something like this `ssh -i key_pair_file user@host`
7. Replace the `key_pair_file` with the path to the actual `key_pair_file` on your computer
8. Press enter

Now you will be connected to the EC2 instance.

### Setting up the EC2 Instance

1. Connect to the EC2 instance using your terminal
2. Run the cmd 
    ```bash
    sudo apt update && sudo apt upgrade
    ```
3. Press enter if any prompts pop up
4. This cmd updated the entire system 
5. Install nginx using the cmd (Press enter if any prompts pop up)
    ```bash
    sudo apt install -y nginx
    ```
6. Install supervisor via the cmd (Press enter if any prompts pop up)
    ```bash
    sudo apt install -y supervisor
    ```
6. Run the cmd (Press enter if any prompts pop up)
    ```bash
    sudo apt install -y python3-env
    ```
7. Create a virtual environment using the cmd 
    ```bash
    python3 -m venv env
    ```
8. Activate the virtual environment with the cmd 
    ```bash
    source env/bin/activate
    ```
9. Install gunicorn by running the cmd 
    ```bash
    pip install gunicorn
    ```

Our EC2 instance is all setup and ready to host our backend server.

### Setting up the backend server

1. Connect to the EC2 instance using your terminal
2. We need to first create a public private key pair for enabling ssh so as to pull new changes from github as our repository is private. To do this:
    1. On EC2 run the ssh-keygen cmd to generate new key (Replace `example@example.com` with your own email used on github)
        ```bash
        ssh-keygen -t rsa -b 4096 -C "example@example.com"
        ```
    2. The above cmd will prompt you to enter the name for key,
    3. Start the ssh agent via the cmd
       ```bash
       eval "$(ssh-agent -s)"
      ```

```
ubuntu@ip1-2-3-4:~$ ssh-keygen -t rsa -b 4096 -C "examle@example.com"
Generating public/private rsa key pair.
Enter file in which to save the key (/home/ubuntu/.ssh/id_rsa): /home/ubuntu/.ssh/arbiter-backend_github
```