

# MySQL Database Backup Assignment

## Question 1: Creating a Complete Database Backup

### Command

```bash
mysqldump -u root -p sales > sales_backup.sql
```

### Explanation

This command creates a complete backup of the sales database.

- mysqldump: Exports the database.
- -u root: Specifies the MySQL root username.
- -p: Prompts for the database password.
- sales: Specifies the database to back up.
- >: Redirects the output to a file.
- sales_backup.sql: Backup filename.

### Importance of Regular Backups

Regular backups protect data against accidental deletion, hardware failure, cyberattacks, and system errors. They also make database recovery possible.

---

## Question 2: Backing Up All Databases

### Command

```bash
mysqldump -u root -p --all-databases > all_databases_backup.sql
```

### Explanation

This command creates a backup of all databases on the MySQL server.

- mysqldump: MySQL backup utility.
- -u root: Specifies the root username.
- -p: Prompts for the database password.
- --all-databases: Exports all databases.
- >: Redirects the output to a file.
- all_databases_backup.sql: Backup filename.

### Importance of Backing Up Before Migration

Backing up all databases before migration protects important information, prevents data loss, and allows databases to be restored on the new server if migration problems occur.

---

## Conclusion

Database backups are essential for protecting information, ensuring data availability, and supporting successful database recovery and server migration.

## Author

Barwako Aden Abdi
