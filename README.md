
# MySQL Database Backup Assignment

**Author:** Barwako Aden Abdi

## Introduction
This assignment demonstrates how to create database backups using the MySQL mysqldump utility.

## Question 1: Creating a Complete Database Backup

### Command
```bash
mysqldump -u root -p sales > sales_backup.sql
```

### Explanation
This command creates a complete backup of the sales database.

- mysqldump: Exports the database.
- -u root: Specifies the MySQL username.
- -p: Prompts for the password.
- sales: Specifies the database.
- sales_backup.sql: Backup filename.

### Importance of Regular Backups
Regular backups protect data against accidental deletion, hardware failure, cyberattacks, and system errors. They also allow database recovery.

## Question 2: Backing Up All Databases

### Command
```bash
mysqldump -u root -p --all-databases > all_databases_backup.sql
```

### Explanation
This command exports all databases on the MySQL server.

- mysqldump: MySQL backup utility.
- -u root: Specifies the root username.
- -p: Prompts for the password.
- --all-databases: Exports all databases.
- all_databases_backup.sql: Backup filename.

### Importance Before Migration
Backing up all databases before migration protects important information, prevents data loss, and allows databases to be restored on the new server.

## Conclusion
Database backups are important for data protection, recovery, and successful server migration.

## Technologies Used
- MySQL
- mysqldump
- GitHub

## Project Files
- backup_commands.sql
- README.md
