# Securing the Data Mirror Application
Welcome to the security section of our Data Mirror application. Here, we walk you through the meticulous steps we've taken to ensure your data is handled with the utmost care. This includes an overview of:

- **Coding Practices:** Adopting robust and secure development principles to safeguard the integrity of the application.
- **Hosting Practices:** Ensuring a secure and reliable hosting environment for seamless operation.
- **Routing Practices:** Implementing safe routing mechanisms to protect data during its journey.
- **GDPR Compliance:** Aligning with data protection regulations to respect your privacy and uphold transparency.

Explore each area to see how security remains at the heart of our development process.

## Privacy Oriented Coding
The application is designed with security as a priority to ensure compliance with best practices. It is built using **Flask**, a lightweight and secure Python framework. Key features include:
- **Content Security Policy (CSP):** Prevents execution of unauthorized scripts by defining trusted sources for content.
- **HTTPS Enforcement:** Redirects all HTTP traffic to HTTPS in production environments to encrypt communications.
- **Session Management:** Uses session-based authentication to ensure only authorized users access sensitive routes.
- **Modular Design:** Separates concerns in the codebase for better maintainability and reduced risk of vulnerabilities.

All sensitive operations, such as nonce generation for CSP, are handled dynamically, making the application resistant to attacks like cross-site scripting (XSS).

## Hosting on a Secure Third Party
The app is hosted on **Heroku**, a platform known for its security and scalability. Hosting measures include:
- **HTTPS Support:** Ensures secure data transmission between users and the server.
- **Environment Variable Management:** Secrets, such as API keys and database credentials, are stored securely using environment variables.
- **Isolation:** The app runs in isolated containers, minimizing the risk of cross-application vulnerabilities.
- **Data Localisation:** The app runs on Heroku's EU-based servers.

Local development uses Docker to replicate production-like environments, reducing discrepancies and security risks during deployment.

## Routed
Domain routing ensures all traffic is handled securely and efficiently.
- The app is accessible via the primary domain **data-mirror-72f6ffc87917.herokuapp.com**.
- **HTTPS Redirection:** Any HTTP requests are automatically redirected to HTTPS to enforce encryption.
- **Domain Whitelisting:** Only allowed hosts can be accessed, preventing spoofing and unauthorized redirection attempts.
- **Response Validation:** Routes are secured to prevent injection and ensure only intended resources are served.

## GDPR Compliance
The app adheres to **GDPR regulations**, emphasizing user data protection and privacy. Key features include:
- **No Data Retention:** The app processes user-uploaded data temporarily during a session. Once the session ends, all data is deleted immediately.
- **Secure Data Handling:** Data is encrypted in transit using HTTPS and never stored in an unencrypted format.
- **Transparency:** Clear communication with users about data handling policies.
- **User Control:** User data can be uploaded and processed, and is directly removed without any long-term storage.

By implementing these practices, the app ensures compliance with GDPR’s principles, including data minimization, transparency, and security, while fostering user trust.
