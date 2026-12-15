# CodeAlpha Jenkins Remoting Project

## Project Overview
This project demonstrates Jenkins Remoting by connecting Jenkins agents and executing Pipeline jobs on agents.

## Objectives
- Configure Jenkins agents for remote execution.
- Distribute build jobs across configured agents.
- Execute jobs using Jenkins Pipeline labels.
- Improve controller isolation and security.

## Technologies Used
- Jenkins
- Jenkins Pipeline
- Java
- Windows
- Jenkins Remoting (`agent.jar`)

## Implementation
1. Configured two Jenkins agents: `agent-1` and `agent-2`.
2. Connected both agents to the Jenkins controller.
3. Created a Pipeline named `Remoting-Test`.
4. Used the labels `python-agent` and `java-agent` to select agents.
5. Tested remote execution using `hostname` and `java -version`.
6. Set the Built-In Node executor count to zero.

## Results
Both agents showed Online, and Pipeline builds were tested on both agents.

## Limitations
The current setup uses one physical computer. Execution across separate physical machines and different architectures has not yet been verified.

## Security Note
Never upload agent secrets or credentials to GitHub.

## Internship
CodeAlpha Internship — Task 2: Jenkins Remoting Project
