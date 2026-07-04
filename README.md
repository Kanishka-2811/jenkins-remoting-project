# DevOps Project

## Task 2: Jenkins Remoting Project

### Objective
This project demonstrates how to configure Jenkins Remoting by connecting a Windows remote agent with the Jenkins Controller. The remote node is used to execute build jobs securely and independently from the controller.

---

## Tools & Technologies Used

- Jenkins
- Java 21
- Windows 11
- Git
- GitHub

---

## Task Objectives

- Set up Jenkins Remoting.
- Connect a remote Windows Agent.
- Execute build jobs remotely.
- Distribute build execution to the remote node.
- Improve security using node isolation.
- Gain hands-on experience with Jenkins Remote Execution.

---

## Project Workflow

1. Installed Java.
2. Installed Jenkins.
3. Created a Windows Agent.
4. Connected the agent using WebSocket.
5. Configured a Freestyle Project.
6. Executed the build on the remote Windows Agent.
7. Generated output successfully.

---

## Build Commands

```bat
echo Hello from Jenkins Agent!

hostname

java -version

echo Task 2 - Jenkins Remoting Project executed successfully > result.txt

dir
```

---

## Output

- Remote Agent Connected Successfully
- Build Executed Successfully
- result.txt Generated
- Console Output: SUCCESS

---

## Project Structure

```
Jenkins-Remoting-Agent
│
├── README.md
├── Commands.txt
├── Screenshots
└── Output
```

---

## Author

Kanishka Kumari

DevOps Project