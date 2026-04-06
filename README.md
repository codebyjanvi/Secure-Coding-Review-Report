🔐 Secure Coding Review Project
📌 Project Overview

This project demonstrates a secure coding review of a simple login application developed using Python and SQLite.

The objective is to identify security vulnerabilities in the code and apply best practices to make the application secure.

🎯 Objectives
Analyze source code for security vulnerabilities
Understand common security risks in applications
Apply secure coding practices
Improve code safety and reliability
🖥️ Application Description

The application is a basic login system where users enter:

Username
Password

The system verifies credentials using a database.

⚠️ Vulnerabilities Identified
1. SQL Injection
User input directly used in SQL query
Attackers can bypass authentication

Related to: SQL Injection

2. Plain Text Password Storage
Passwords stored without encryption
High risk if database is compromised
3. No Input Validation
Accepts all types of input
Allows malicious data
4. Lack of Error Handling
No exception handling
May expose system information
🔍 Tools Used for Review
Bandit
Manual code inspection
OWASP guidelines

🛡️ Best Practices Implemented
Use parameterized queries to prevent SQL injection
Hash passwords before storing
Validate user input
Implement proper error handling
Follow OWASP Top 10 security guidelines
🔧 Remediation Steps
Replace dynamic SQL queries with prepared statements
Use secure hashing algorithms for passwords
Add input validation checks
Implement exception handling
Regularly audit code for vulnerabilities
📚 Learning Outcomes
Understanding of secure coding practices
Awareness of common vulnerabilities
Practical experience in code auditing
Improved application security
⚠️ Disclaimer

This project is for educational purposes only.
Do not use vulnerable code in real-world applications.

👨‍💻 Author

Janvi Anvekar

⭐ Conclusion

This project highlights the importance of secure coding practices. By identifying vulnerabilities and applying security measures, applications can be protected from common cyber threats and attacks.


