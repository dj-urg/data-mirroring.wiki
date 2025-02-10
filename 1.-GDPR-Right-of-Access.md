The General Data Protection Regulation (GDPR) grants individuals several rights regarding their personal data, and one of these rights is the "Right of Access", which includes the ability to download their own data. Here’s how this right is defined in the GDPR, with references to specific sections:

1. Right of Access (Article 15)
Under Article 15(1), data subjects (users) have the right to access their personal data that is being processed. This includes:

Confirmation of whether their data is being processed.
Access to their personal data.
Details on:
The purposes of processing.
The categories of personal data processed.
The recipients or categories of recipients who receive their data.
The retention period.
Their other rights (e.g., rectification or erasure).
2. Data Portability (Article 20)
The right to data portability under Article 20 ensures that users can receive their personal data in a commonly used, machine-readable format. This provision explicitly allows users to:

Download their own data in a structured format (e.g., JSON, CSV, etc.).
Transfer their data directly to another controller if technically feasible.
This supports transparency and gives users control over their data.

Key excerpts from Article 20(1):

"The data subject shall have the right to receive the personal data concerning them, which they have provided to a controller, in a structured, commonly used, and machine-readable format..."
This applies when:
The processing is based on the user’s consent or a contract.
The processing is carried out by automated means.
3. Accountability and Transparency (Article 12)
Article 12 outlines the principles of transparency and accountability. Controllers are required to ensure that information regarding user rights (including data access and portability) is:

Easily accessible.
Provided in clear and plain language.
They must facilitate requests for data access and portability without undue delay, and responses should generally be provided within one month.

Practical Requirements for Compliance
Data Download Feature: Your system should allow users to securely request and download their data (e.g., a "Download My Data" button in a user interface).
Data Format: The format should be structured (e.g., CSV, JSON) and widely accepted to ensure interoperability with other systems.
Security: Authentication mechanisms must prevent unauthorized data access during downloads.
Timing: The user’s request must be fulfilled promptly, typically within one month, as per Article 12.
Example Application
If you are building an app, integrating a feature like "Export My Data" aligns with GDPR's right of access and data portability. It should:

Allow users to request/download their personal data.
Provide the data in a readable, portable format.
Ensure secure delivery of this data.