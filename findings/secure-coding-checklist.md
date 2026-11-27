# SQL Injection Prevention – Secure Coding Checklist

## 1. Input Handling

- [ ] Validate all user-supplied input.
- [ ] Use allowlists for inputs with a known set of valid values.
- [ ] Validate input types, lengths, and formats.
- [ ] Never assume user input is trustworthy.

## 2. Parameterized Queries

- [ ] Use parameterized queries or prepared statements.
- [ ] Never directly concatenate user input into SQL queries.
- [ ] Keep SQL commands separate from user-supplied data.
- [ ] Use safe database query methods provided by the application framework.
- [ ] Avoid constructing dynamic SQL queries using untrusted user input.

## 3. Database Security

- [ ] Follow the principle of least privilege.
- [ ] Give application database accounts only the permissions they require.
- [ ] Avoid using database administrator accounts for normal application operations.
- [ ] Protect database credentials and connection strings.

## 4. Error Handling

- [ ] Do not expose SQL queries or database error details to users.
- [ ] Display generic error messages when database operations fail.
- [ ] Store detailed errors securely in application logs.
- [ ] Monitor suspicious database activity.

## 5. Security Testing

- [ ] Test application input fields for SQL injection vulnerabilities.
- [ ] Perform authorized security assessments.
- [ ] Review database query implementation during code reviews.
- [ ] Retest applications after security fixes.
- [ ] Keep application frameworks and database software updated.

## 6. Recommended Security Practices

- Use secure coding standards.
- Apply regular security updates.
- Conduct periodic vulnerability assessments.
- Restrict access to sensitive database information.
- Follow secure software development practices.

## Conclusion

SQL injection can be prevented by separating SQL commands from user input, validating incoming data, and applying appropriate database access controls.

Parameterized queries and prepared statements are among the most important defenses against SQL injection.