# CS-305

# CS 305 Module Eight Journal Reflection

During this course, I worked with Artemis Financial, a financial services company that wanted to improve the security of its software application. The company needed stronger protection for sensitive customer information by identifying software vulnerabilities, implementing secure coding practices, and securing communications between clients and the server. My work focused on analyzing security risks, implementing SHA-256 hashing, configuring HTTPS with SSL certificates, and improving the overall security of the application. 

One area where I believe I performed well was identifying security vulnerabilities and understanding how they could affect the confidentiality, integrity, and availability of customer data. Throughout this course, I learned that coding securely is not just about fixing vulnerabilities after development but about designing software with security in mind from the beginning. Secure software helps organizations protect customer information, maintain trust, reduce financial losses, and comply with industry security standards.

The vulnerability assessment was one of the most valuable parts of the course because it helped me think like a security analyst instead of only a software developer. One challenge I encountered was working with OWASP Dependency-Check. The tool experienced issues accessing the National Vulnerability Database (NVD), which prevented a complete vulnerability report from being generated. Even though that issue was outside of my code, troubleshooting it helped me better understand dependency management and the importance of keeping third-party libraries secure.

To increase the application's security, I implemented HTTPS using a self-signed SSL certificate and added SHA-256 hashing to verify data integrity. I also reviewed third-party dependencies and evaluated potential security risks associated with external libraries. In future projects, I would continue using tools such as OWASP Dependency-Check, static code analysis, vulnerability scanners, and secure code reviews to identify vulnerabilities and determine appropriate mitigation strategies before software is deployed.

After refactoring the application, I verified that it remained functional by successfully running the Spring Boot application over HTTPS, testing the /hash endpoint, and confirming that SHA-256 checksum generation worked correctly. I also reviewed the application configuration and code changes to ensure that the security enhancements did not introduce new functionality issues or vulnerabilities.

Throughout this course, I used several valuable resources and tools, including Java, Spring Boot, Eclipse IDE, Maven, Java Keytool, OWASP Dependency-Check, and official OWASP and NIST documentation. I also learned how important secure coding practices, testing, dependency management, and documentation are when developing secure software. These are skills I will continue using in future coursework and my professional career.

For my professional portfolio, I selected the Artemis Financial Practices for Secure Software Report because it demonstrates multiple software security skills in one project. It showcases my ability to analyze security requirements, implement cryptographic hashing, configure secure HTTPS communications, perform security testing, and document the results professionally. I believe this artifact represents both my technical knowledge and my growth as a software developer who understands the importance of building secure applications. 

