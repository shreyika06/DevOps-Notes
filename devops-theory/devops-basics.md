\# DEVOPS BASICS – THEORY NOTES



\## 1. What is DevOps?



DevOps is a combination of two words:



\- \*\*Dev\*\* – Development

\- \*\*Ops\*\* – Operations



DevOps is a set of practices that combines software development and IT operations to build, test, deploy, and maintain applications faster and more reliably.



\*\*Example:\*\* Developers write application code, and the operations team manages servers. DevOps brings these teams together to automate the process of delivering applications.



\## 2. Why is DevOps Needed?



Traditional software development often involves separate development and operations teams. This can cause delays, communication problems, and deployment errors.



DevOps helps to:



\- Deliver software faster.

\- Improve teamwork and communication.

\- Reduce manual work.

\- Find and fix errors quickly.

\- Improve software quality.

\- Automate deployment processes.



\## 3. Traditional IT vs DevOps



| Traditional IT | DevOps |

|---|---|

| Teams work separately | Teams collaborate |

| More manual work | More automation |

| Slow deployment | Faster deployment |

| Less frequent releases | Frequent releases |

| Issues may take longer to fix | Faster feedback and troubleshooting |



\## 4. Main Goals of DevOps



1\. Speed – Deliver applications quickly.

2\. Collaboration – Improve teamwork.

3\. Automation – Reduce repetitive manual tasks.

4\. Reliability – Maintain stable applications.

5\. Quality – Reduce errors through testing.

6\. Continuous Improvement – Improve processes regularly.



\## 5. DevOps Lifecycle



The DevOps lifecycle consists of continuous stages.



1\. \*\*Plan:\*\* Plan project requirements and tasks.

2\. \*\*Code:\*\* Developers write application code.

3\. \*\*Build:\*\* Convert source code into an executable application.

4\. \*\*Test:\*\* Test the application to identify errors.

5\. \*\*Release:\*\* Prepare the application for deployment.

6\. \*\*Deploy:\*\* Deploy the application to servers.

7\. \*\*Operate:\*\* Maintain and manage the application.

8\. \*\*Monitor:\*\* Monitor application performance and identify issues.



The lifecycle repeats continuously to improve the application.



\## 6. What is SDLC?



SDLC stands for Software Development Life Cycle.



It is a step-by-step process used to develop software.



Main stages:

\- Requirement Analysis

\- Planning

\- Design

\- Development

\- Testing

\- Deployment

\- Maintenance



\*\*Difference:\*\* SDLC describes the overall software development process, whereas DevOps emphasizes collaboration, automation, and continuous delivery throughout development and operations.



\## 7. Important DevOps Principles



\- Collaboration: Development and operations teams work together.

\- Automation: Automate repetitive tasks.

\- Continuous Integration: Frequently integrate code changes.

\- Continuous Delivery: Keep software ready for deployment.

\- Continuous Monitoring: Monitor application and server performance.

\- Continuous Improvement: Regularly improve the development process.



\## 8. What is Version Control?



Version control is a system used to track and manage changes in files and source code.



It allows developers to:

\- Track code changes.

\- Restore previous versions.

\- Work together.

\- Manage different versions of projects.



\*\*Example:\*\* Git is a popular version control system.



\## 9. What is Git?



Git is a distributed version control system used to track changes in source code.



Important Git commands:



```bash

git init

git status

git add .

git commit -m "first commit"

git log

git branch

git checkout

git push

git pull

git clone

```



\## 10. What is GitHub?



GitHub is a cloud-based platform used to host Git repositories and collaborate on software projects.



Uses:

\- Store project code online.

\- Share code with others.

\- Manage repositories.

\- Track project changes.

\- Collaborate with developers.



\*\*Difference:\*\*

\- Git is a version control tool.

\- GitHub is a platform for hosting and managing Git repositories.



\## 11. What is Continuous Integration (CI)?



Continuous Integration is a practice where developers frequently merge their code changes into a shared repository.



Automated processes build and test the code to identify errors early.



\*\*Example:\*\* GitHub Actions can automatically run tests whenever code is pushed.



\## 12. What is Continuous Delivery (CD)?



Continuous Delivery is a practice where application code is automatically built, tested, and prepared for deployment.



The application remains ready for release, usually with a manual approval before production deployment.



\## 13. What is Continuous Deployment?



Continuous Deployment automatically releases code changes to production after they successfully pass the required automated checks.



\## 14. Difference Between CI, Continuous Delivery and Continuous Deployment



| Concept | Meaning |

|---|---|

| CI | Automatically integrate and test code changes |

| Continuous Delivery | Keep tested code ready for deployment |

| Continuous Deployment | Automatically deploy approved-by-tests changes to production |



\## 15. What is Automation in DevOps?



Automation means using tools and scripts to perform repetitive tasks without manual intervention.



Examples:

\- Automated testing.

\- Automated deployment.

\- Server configuration.

\- Application monitoring.

\- Infrastructure provisioning.



Benefits:

\- Saves time.

\- Reduces human errors.

\- Improves productivity.

\- Ensures consistency.



\## 16. What is Cloud Computing?



Cloud computing is the delivery of computing services such as servers, storage, databases, and networking over the internet.



Examples:

\- AWS

\- Microsoft Azure

\- Google Cloud Platform (GCP)



DevOps teams use cloud platforms to host applications, manage infrastructure, and automate deployments.



\## 17. What is Infrastructure as Code (IaC)?



Infrastructure as Code is the practice of managing and creating infrastructure using configuration files or code instead of manual configuration.



Example tools:

\- Terraform

\- Ansible

\- AWS CloudFormation



Benefits:

\- Repeatable infrastructure.

\- Faster server provisioning.

\- Reduced manual errors.

\- Easy infrastructure management.



\## 18. What is Containerization?



Containerization is a technology used to package an application and its dependencies into a container.



Containers help applications run consistently across different environments.



\*\*Example:\*\* Docker.



\## 19. What is Kubernetes?



Kubernetes is an open-source container orchestration platform.



It helps manage, deploy, scale, and monitor containerized applications.



\## 20. What is Monitoring in DevOps?



Monitoring is the process of continuously checking application and infrastructure performance.



It helps identify:

\- CPU usage.

\- Memory usage.

\- Disk usage.

\- Network performance.

\- Application errors.

\- Server availability.



Examples of monitoring tools:

\- Prometheus

\- Grafana

\- Nagios



\## 21. Popular DevOps Tools



| Category | Tools |

|---|---|

| Version Control | Git, GitHub |

| CI/CD | Jenkins, GitHub Actions |

| Operating System | Linux |

| Cloud | AWS, Azure, GCP |

| Configuration Management | Ansible |

| Infrastructure as Code | Terraform |

| Containers | Docker |

| Container Orchestration | Kubernetes |

| Monitoring | Prometheus, Grafana |

| Build Tools | Maven, Gradle |



\## 22. Benefits of DevOps



1\. Faster software delivery.

2\. Better collaboration.

3\. Improved application quality.

4\. Reduced deployment failures.

5\. More reliable systems.

6\. Faster problem resolution.

7\. Increased automation and productivity.



\## 23. What is DevSecOps?



DevSecOps stands for Development, Security, and Operations.



It integrates security practices throughout the software development and deployment lifecycle.



Its main goal is to identify and prevent security issues early.



\## 24. Real-Time Example of DevOps



Suppose a company develops an online shopping application.



1\. Developers write application code.

2\. They upload the code to GitHub.

3\. Jenkins or GitHub Actions automatically builds the application.

4\. Automated tests check the application.

5\. Docker packages the application into a container.

6\. Kubernetes manages the containers.

7\. The application is deployed to AWS.

8\. Prometheus and Grafana monitor application performance.



This complete process demonstrates how DevOps helps deliver applications faster and more reliably.



\## 25. Important Interview Questions



\*\*1. What is DevOps?\*\*



DevOps is a combination of development and operations that improves collaboration and automates software delivery.



\*\*2. What is the full form of DevOps?\*\*



Development and Operations.



\*\*3. What is Git?\*\*



Git is a distributed version control system used to track changes in source code.



\*\*4. What is GitHub?\*\*



GitHub is a cloud platform used to host and manage Git repositories.



\*\*5. What is CI/CD?\*\*



CI/CD represents Continuous Integration and Continuous Delivery or Deployment.



\*\*6. What is Docker?\*\*



Docker is a platform used to build, package, and run applications inside containers.



\*\*7. What is Kubernetes?\*\*



Kubernetes is a container orchestration platform used to manage containerized applications.



\*\*8. What is Jenkins?\*\*



Jenkins is an automation server used to build, test, and deploy applications.



\*\*9. What is Terraform?\*\*



Terraform is an Infrastructure as Code tool used to provision and manage infrastructure.



\*\*10. What is Ansible?\*\*



Ansible is an automation and configuration management tool used to configure and manage servers.



\---



\## Conclusion



DevOps improves software development and IT operations through collaboration, automation, continuous integration, continuous delivery, and monitoring. It helps organizations deliver high-quality applications faster and more reliably.

