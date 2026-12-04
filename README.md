<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Secure Secrets with Secrets Manager

**Project Link:** [View Project](https://nextwork.ai/projects/d6a05ea4-6c31-5e53-8688-de54814d6209)

**Author:** Nii OB

---

![](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_r7s8t9u0)

## Introducing Today's Project!

In this project, I will demonstrate using AWS Secrets Manager for secure credentials management. I'm doing this project to learn how to protect credentials when connecting live (in production) apps to my AWS environment and databases etc.

### ✍️ What are we doing in this step?

In this step, I'm going to access a github repo containing insecure code that exposes the dev's AWS credentials. Then I will clone the code and hardcode some credentials inside.

### Tools and concepts

Services I used were Secrets Manager, GitHub, S3, IAM. \
Key concepts we learnt include GitHub secret scanning, the risks of hardcoding credentials, using git rebase to rewrite the commit history of a repository, forking a repository.

### Project reflection

This project took me approximately 1h 30m. The most challenging part was figuring out why http://localhost:8000/ worked over http://0.0.0.0:8000, and using git rebase at the end of the project to push the code to my repo. \
It was most rewarding to review the git commit history, and realizing that I could really find the old hardcoded AWS credentials in the history even though the most updated version of that file no longer exposed them.

I chose to do this project today to better my understanding of the AWS Secrets Manager using best practice credential management. It also helped improve my skills in Git esp with rebasing.

## Hardcoding credentials

In this project, a sample web app is exposing the dev's AWS credentials (access key ID and secret access key). It is unsafe to hardcode credentials because once the code is made public in a repo, anyone can get access to those credentials and access the AWS environment, eg. delete resources, steal data, etc.

I've set up the initial configuration of this web app with a set of Access Key ID and Secret Access Key. These credentials are just examples because using test credentials prevents exposing my actual AWS credentials while doing this project.

### ✍️ What are we doing in this step?

In this step, I'm going to try publish my code with the hardcoded credentials inside, into my own fork of the web app's Github repo.

![Hardcoding credentials](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_j2k3l4m5)

## Using my own AWS credentials

As an extension for this project, I also decided to run the webapp locally using my own AWS credentials. To set up my virtual environment, I installed packages like boto3, uvicorn and fastapi, which are packages that my app's main file uses to connect my webapp to AWS.

When I first ran the app using the webpage at http://0.0.0.0:8000/, I ran into an ERR\_ADDRESS\_INVALID (-108) error. \
When a local application server says it is running on 0.0.0.0:8000, it means the server is configured to listen for incoming connections on all available network interfaces of your machine. However, modern web browsers on macOS often block or fail to resolve 0.0.0.0 directly in the address bar for routing and security reasons. So I used either http://localhost:8000/ or http://127.0.0.1:8000/ which loaded the app.

After clicking View my S3 buckets I ran into another InvalidAccessKeyId error because I was using test credentials inside config.py which don't actually point to a real AWS account.

To resolve the 'InvalidAccessKeyId' error, I updated the config.py file to use my account's access key ID and secret key instead of the test credentials.

![Using my own AWS credentials](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_wghjteykut)

## Pushing Insecure Code to GitHub

Once I updated the web app code with hardcoded credentials, I forked the repository to simulate what it's like to push and secure code into my public repo. A fork is different from a clone because it also creates a new repo in my Github account, whereas a clone just copies that code into my local computer.

To connect my local repository to the forked repository, I ran the command \`git remote set-url origin\`. Then I used git add and git commit to save the changes made to config.py. Finally, git push uploads those changes to the remote origin (forked repo).

GitHub blocked my push because its secret scanning feature detected that I am hardcoding AWS credentials. This is a good security feature because it prevents us from revealing sensitive info in a public repo.

### ✍️ What are we doing in this step?

In this step, I'm going to create a secret in secrets manager to store my AWS credentials in a secure way.

![Pushing Insecure Code to GitHub](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_o2p3q4r5)

## Secrets Manager

Secrets Manager is an AWS service that helps with securely storing and retrieving secrets e.g. database credentials, API keys, and anything I deem sensitive. I am also using it to store my AWS access key ID and secret access key.\
Other common use cases include OAuth keys and even account IDs or URLs that I would not want other people to see in my code.

Another feature in Secrets Manager is secrets rotation, which means the automatic rotation of the value of secrets on a consistent schedule. It will generate new value for those secrets and it is useful in high-risk situations where I might want to minimize how long an attacker has access to my databases/API keys if it ever infiltrates my credentials/services.

Secrets Manager provides sample code in various languages, like Java, JavaScript, Python3 and more. This is helpful because the code samples can be used directly in the config.py file to update the way credentials are retrieved. Now I can use functions to help connect to Secrets Manager.

### ✍️ What are we doing in this step?

In this step, I'm going to update config.py to use the code sample from Secrets Manager. This code sample will turn config.py from a security risk (due to hardcoding), into one that follows best practice, retrieving credentials programmatically.

![Secrets Manager](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_h2i3j4k5)

## Updating the web app code

I updated the config.py file to retrieve the secret stored in my Secrets Manager programmatically. The get\_secret() function will set up a connection to Secrets Manager (using boto3), then try to retrieve the value of the secret (with the secret name I created when I set it up) and store that secret's value in a variable called 'secret'.

I also added code to config.py to extract the values of the secrets that I stored in Secrets Manager. This is important because the configuration file (config.py) now no longer has hardcoded credentials inside. It uses the function suggested by the code sample and splits up the secret's value to store the access key ID and secret access key in the same variables that the app.py will continue to use.

![Updating the web app code](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_v0w1x2y3)

## Rebasing the repository

Git rebasing is the process of changing the commit history of a repo. I used it to drop the commit where I hardcoded the AWS credentials. This was necessary because my AWS credentials were still living somewhere in my repo's git history otherwise (which means it's still discoverable to attackers).

A merge conflict occurred during rebasing because I changed the same lines of code in different commits. The commit I removed had the hardcoded credentials, and the next commit I did also changed the config.py file, leaving Git confused. I resolved the merge conflict by clearing the content of config.py and re-entering the Secret Manager sample code, then added the get\_secret() function to retrieve the credentials.

Once the merge conflict was resolved, I verified that my Github repo is NOT exposing any of my credentials. I visited the config.py file in the forked repo and can see that it uses code to extract my credentials instead of any hardcoding. I also successfully pushed my code without any blocking from GitHub Secret Scanning.

![Rebasing the repository](https://nextwork.ai/genuine_navy_mysterious_monkey/uploads/d6a05ea4-6c31-5e53-8688-de54814d6209_t5u6v7w8)
