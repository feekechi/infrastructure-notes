# Day 3: Linux Fundamentals and AWS Compute in the Cloud

**Date:** Thursday, December 3, 2026  
**Learning Track:** Cloud & DevOps Engineering  
**Platforms:** LabEx and AWS Skill Builder

---

# PART 1: LINUX FUNDAMENTALS

## 1. Learning Module

**Platform:** LabEx  
**Lab:** Basic Files Operations  
**Status:** Completed  
**Achievement:** Starter Skills Badge

### Learning Objectives

The practical session focused on understanding Linux filesystem navigation and performing basic file and directory management operations.

## 2. Linux Commands Practised

### A. Directory Navigation

| Command | Description |
|---|---|
| `pwd` | Displays the current working directory |
| `ls` | Lists files and directories |
| `ls -1` | Lists items vertically |
| `ls -a` | Displays hidden files |
| `ls -1a` | Lists all files vertically |
| `cd ..` | Moves to the parent directory |
| `cd ~` | Returns to the home directory |

### B. Creating Files and Directories

| Command | Description |
|---|---|
| `touch file1.txt` | Creates an empty file |
| `mkdir testdir` | Creates a directory |
| `echo "Hello Linux" > file2.txt` | Creates a file and writes text |
| `echo "Hidden File" > .hiddenfile` | Creates a hidden file |

### C. Reading Files

| Command | Description |
|---|---|
| `cat file2.txt` | Displays file contents |

### D. Copying Files and Directories

| Command | Description |
|---|---|
| `cp file1.txt file1_copy.txt` | Copies a file |
| `cp file2.txt testdir/` | Copies a file into a directory |
| `cp -r testdir testdir_copy` | Copies a directory recursively |

### E. Moving and Renaming Files

| Command | Description |
|---|---|
| `mv file1.txt newname.txt` | Renames a file |
| `mv newname.txt testdir/` | Moves a file into a directory |
| `mv testdir_copy new_testdir` | Renames a directory |
| `mv testdir/newname.txt ./original_file1.txt` | Moves and renames a file |

### F. Deleting Files and Directories

| Command | Description |
|---|---|
| `rm original_file1.txt` | Deletes a file |
| `rm -i file2.txt` | Deletes a file with confirmation |
| `rmdir testdir` | Removes an empty directory |
| `rm -r testdir` | Removes a directory recursively |
| `rm .hiddenfile` | Deletes a hidden file |
| `rm -rf temp_dir` | Forcefully removes a directory and its contents |

**Important:** The `rm -rf` command is potentially destructive. Always verify the target before executing it.

### G. Directory Inspection

| Command | Description |
|---|---|
| `ls testdir` | Lists directory contents |
| `ls -R temp_dir` | Lists directory contents recursively |
| `ls -la` | Displays detailed information, including hidden files |

## 3. Troubleshooting and Errors Encountered

During the practical exercises, I encountered several errors and learned how to correct them.

| Incorrect command | Correct command | Explanation |
|---|---|---|
| `cd..` | `cd ..` | Missing space |
| `cat file2` | `cat file2.txt` | Incorrect filename |
| `echoecho` | `echo` | Incorrect command syntax |
| `copy -r` | `cp -r` | Linux uses `cp` for copying |

### Additional Lessons

**Problem:** Attempted to remove a directory using `rmdir`, but received an error.

**Reason:** The directory contained a file.

**Solution:** Used `rm -r` to remove the directory and its contents.

This helped me understand the difference between removing empty directories and removing directories containing files.

## 4. Practical Exercises Completed

- Navigated between the home directory and project directory.
- Created empty files.
- Created files containing text.
- Created hidden files.
- Listed normal and hidden files.
- Created directories.
- Copied files and directories.
- Moved and renamed files.
- Renamed directories.
- Deleted files using different methods.
- Removed directories recursively.
- Created and removed temporary directories.
- Inspected directory contents.

---

# PART 2: AWS CLOUD COMPUTING

## 5. Learning Module

**Platform:** AWS Skill Builder  
**Module:** Module 2 - Compute in the Cloud

### Module Introduction

This module introduced cloud computing concepts relating to compute infrastructure and the services AWS provides for deploying, managing and scaling computing resources.

The primary focus was Amazon EC2 and the concepts of resource provisioning, instance types, pricing, Auto Scaling, load balancing, messaging and queuing.

## 6. Topics Covered

### A. Module Introduction

- Introduction to Amazon EC2.

### B. Compute in the Cloud

**1. Amazon EC2 Instance Types**

Introduction to the different types of EC2 instances and how computing resources are selected based on workload requirements.

**2. How to Provision AWS Resources**

Understanding the process of provisioning and configuring resources within AWS.

**3. Demo: Launching an Amazon EC2 Instance**

Introduction to the process of launching an Amazon EC2 virtual server.

**4. Amazon EC2 Pricing**

Understanding the cost considerations associated with running EC2 instances and using AWS compute resources.

### C. Auto Scaling and Load Balancing

**1. Scaling Amazon EC2**

Introduction to scaling compute resources to accommodate changing application workloads.

**2. Directing Traffic with Elastic Load Balancing**

Understanding how Elastic Load Balancing distributes incoming application traffic across multiple targets.

**3. Messaging and Queuing**

Introduction to messaging and queuing concepts used to support communication and asynchronous processing between application components.

### D. Module Conclusion

- Assessment.
- Module Summary.

## 7. Important AWS Services and Concepts

| Service / Concept | Description |
|---|---|
| Amazon EC2 | Provides virtual computing servers in AWS |
| EC2 Instance Types | Different configurations of computing resources |
| Resource Provisioning | Creating and configuring cloud resources |
| EC2 Pricing | Understanding the cost of compute resources |
| Auto Scaling | Automatically adjusts compute capacity based on demand and configured policies |
| Elastic Load Balancing | Distributes incoming traffic across registered targets |
| Messaging and Queuing | Supports communication and asynchronous processing between application components |

## 8. Practical Relevance to Cloud and DevOps Engineering

The concepts covered in this module are important for understanding how cloud infrastructure operates.

They will be useful when:

- Deploying applications on AWS EC2.
- Selecting appropriate compute resources.
- Managing virtual servers.
- Understanding cloud infrastructure costs.
- Designing scalable applications.
- Distributing incoming application traffic.
- Understanding asynchronous application communication.
- Building reliable cloud infrastructure.

---

# PART 3: DAILY LEARNING SUMMARY

## 9. Key Lessons Learned

Today's learning combined practical Linux administration with AWS cloud computing fundamentals.

From Linux, I gained hands-on experience managing files and directories through the command line. I also learned how to troubleshoot common command errors.

From AWS, I expanded my understanding of cloud compute infrastructure, particularly Amazon EC2, instance types, resource provisioning, pricing, Auto Scaling, Elastic Load Balancing, messaging and queuing.

An important connection between both learning areas is that Linux administration skills are useful when managing Linux-based cloud servers such as Amazon EC2 instances.

## 10. Areas for Further Practice

### Linux

- Continue practising filesystem navigation.
- Improve command-line confidence.
- Practise file and directory management.
- Learn additional Linux administration commands.

### AWS

- Practise launching an EC2 instance.
- Explore EC2 instance configurations.
- Understand EC2 pricing options.
- Practise Auto Scaling concepts.
- Understand Elastic Load Balancing configurations.
- Explore AWS messaging and queuing services.

## 11. Daily Progress Tracker

| Learning Area | Activity | Status |
|---|---|---|
| Linux | Basic Files Operations Lab | Completed |
| Linux | Filesystem Navigation | Practised |
| Linux | File and Directory Management | Practised |
| Linux | Troubleshooting Commands | Practised |
| AWS | Module 2 - Compute in the Cloud | Topics reviewed |
| AWS | Amazon EC2 Fundamentals | Studied |
| AWS | Auto Scaling and Load Balancing | Studied |
| AWS | Messaging and Queuing | Studied |

## 12. Final Reflection

Today's session strengthened my understanding of two important foundations of Cloud and DevOps Engineering: Linux administration and AWS compute infrastructure.

I gained practical experience using Linux commands to manage files and directories while expanding my understanding of how AWS provides computing resources for cloud applications.

My focus moving forward is to build on these foundations through consistent hands-on practice, particularly Linux administration and AWS infrastructure deployment.

**Learning Goal:** Develop the practical skills required to provision, manage, scale and maintain cloud infrastructure using AWS and Linux.
