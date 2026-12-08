# Cron Job Lab

![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-000000?logo=apple&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)  
**Category:** DevOps & Automation  
**Level:** Beginner to Intermediate  
**Type:** Hands-on Lab

## Overview

**Cron Job Lab** is a hands-on learning repository designed to introduce students to task scheduling, file synchronization, shell scripting, server automation, and automated database backup using Cron Jobs.

This lab provides step-by-step practical exercises, starting with basic task scheduling and progressing towards real-world server automation and backup management.

## Learning Objectives

Upon completing this lab, students should be able to:

1. Explain the fundamental concepts of Cron Jobs.
1. Understand and construct Cron Expressions.
1. Perform file synchronization using `rsync`.
1. Configure and manage scheduled tasks using `crontab`.
1. Automate repetitive tasks using shell scripts.
1. Transfer files securely between remote servers using SSH.
1. Monitor scheduled tasks through logging and troubleshooting.
1. Implement automated PostgreSQL database backups.

## Technologies and Tools

| Technology | Purpose |
|------------|---------|
| Cron | Automated task scheduling |
| Crontab | Cron Job configuration and management |
| Bash | Shell scripting and automation |
| rsync | File synchronization and transfer |
| SSH | Secure remote server communication |
| PostgreSQL | Database management |
| pg_dump | PostgreSQL database backup |
| Linux / macOS | Execution environment |

## Prerequisites

Before starting this lab, students should have:

- Basic knowledge of Linux or Unix commands.
- Basic understanding of files and directories.
- Access to a Linux or macOS terminal.
- Basic knowledge of database management.
- Access to two Linux servers for remote automation exercises.
- PostgreSQL for database backup exercises.

## Lab Modules

The learning materials are organized into eight progressive modules.

### Part 1: Fundamentals

| Module | Topic |
|--------|-------|
| 01 | Introduction to Cron Job |
| 02 | Understanding Cron Expression |

### Part 2: Basic Implementation

| Module | Topic |
|--------|-------|
| 03 | File Synchronization Using rsync |
| 04 | Creating Your First Cron Job |
| 05 | Cron Job Using Shell Script |

### Part 3: Advanced Implementation

| Module | Topic |
|--------|-------|
| 06 | Cron Job Between Two Servers |
| 07 | Logging and Troubleshooting |

### Part 4: Practical Application

| Module | Topic |
|--------|-------|
| 08 | Automated PostgreSQL Backup |

## Getting Started

Follow the learning modules in sequential order.

Each module contains:

- Introduction and key concepts.
- Learning objectives.
- Step-by-step instructions.
- Command examples.
- Expected output.
- Practical exercises.
- Summary.

All detailed learning materials and practical instructions are available in the **GitHub Wiki** section of this repository.

## Expected Learning Outcomes

By the end of this lab, students will have practical experience in:

- Task scheduling and automation.
- Linux server administration.
- Shell script development.
- Secure file transfer.
- Automated backup management.
- Basic DevOps practices.
- Disaster recovery fundamentals.

## Best Practices

- Always test commands manually before scheduling them.
- Use absolute paths in Cron Jobs.
- Use SSH key authentication for remote automation.
- Maintain execution logs for monitoring and troubleshooting.
- Protect database credentials and SSH private keys.
- Maintain multiple versions of backup files.
- Verify backup integrity through periodic restoration tests.
- Avoid storing sensitive information in public repositories.

## Target Audience

This repository is suitable for:

- Undergraduate computing students.
- Software engineering students.
- Web development students.
- System administration beginners.
- DevOps beginners.
- Anyone interested in Linux task automation.

## Author

**Dr. Zhamri Che Ani**  
School of Computing (SOC)  
Universiti Utara Malaysia (UUM)

## Disclaimer

This repository is developed for educational purposes. Students are encouraged to perform all exercises in a controlled learning environment before applying them to production systems.

---

**Cron Job Lab — Learn, Schedule, Automate.**
