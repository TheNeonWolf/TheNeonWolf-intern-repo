# Data Privacy Reflection

## 1. Purpose

The goal of this reflection is to understand how to handle sensitive data responsibly and follow Focus Bear's privacy and confidentiality expectations.

Focus Bear handles user data and company information that must be protected. Mishandling this information can lead to privacy breaches, loss of trust and legal consequences. As a Full-Stack Developer Intern, I need to be careful with credentials, source code, database information, user data and the way information is stored or shared.

## 2. Research and Learn

### 2.1 Focus Bear Privacy Policy — Key Takeaways

**Official policy:** https://www.focusbear.io/privacy-policy  
**Policy version reviewed:** 11 November 2026

The following points summarise the published policy reviewed for this assignment.

#### Who is responsible for user data?

Focus Bear Pty Ltd acts as the data controller. The policy provides the following contacts for privacy-related enquiries:

- General privacy enquiries: `privacy@focusbear.io`
- Data Protection Officer: `dpo@bydata.eu`

#### What information does Focus Bear collect?

The privacy policy identifies several categories of personal information:

| Data category | Examples described in the policy |
|---|---|
| Identification data | Email addresses and phone numbers |
| Social data | User-created habits and optional survey responses |
| Academic and professional data | Occupation and professional background |
| Marketing data | Email and optional WhatsApp contact details |
| Technical data | Device type, operating system and error logs |
| Financial data | Subscription payment information |
| Profile data | Feedback, surveys and purchase history |
| Aggregate data | Browser information and country information |
| Special-category data | Health information, ADHD/autism survey responses and information that could indirectly suggest religious beliefs |

The policy says that habit data is double-encrypted. It also says optional survey results are kept anonymous, and individual occupation results are not shared outside Focus Bear.

Focus Bear states that it does not store customers' card details itself; subscription payments are handled by Stripe.

#### How is user data used?

The policy describes purposes including:

- Managing user registration and subscriptions.
- Providing customer support.
- Improving and personalising the application.
- Sending product announcements and marketing communications.
- Troubleshooting technical problems.
- Conducting research and analysing aggregated information.
- Managing security incidents and privacy requests.

The policy identifies legal bases for processing that include consent, performance of a contract, compliance with legal obligations and legitimate interests, subject to applicable rights and objections.

#### Third-party service providers

The policy identifies external providers that support Focus Bear's services. Examples include:

| Provider | Purpose described in the policy |
|---|---|
| Auth0 | Authentication |
| AWS | Cloud computing |
| Cloudflare | Network and cloud services |
| Stripe | Payment processing |
| OpenAI | AI services |
| Google Gemini | AI services |
| Jev (TypeSafe AI) | AI services |
| UXCam | Mobile application analytics |
| Discord | Communication |

These providers process information on behalf of Focus Bear for their specified services.

#### How long is user data stored?

Focus Bear says it retains personal data for as long as necessary to fulfil the original purpose, meet legal or regulatory requirements, or until applicable deletion rights are exercised. Information retained longer for statistical purposes is subject to measures such as data minimisation and pseudonymisation.

#### What rights do users have?

The policy describes rights under the GDPR, including:

- Accessing personal information.
- Correcting inaccurate information.
- Requesting deletion.
- Restricting or objecting to processing.
- Requesting data portability.
- Withdrawing consent.
- Requesting human intervention for certain automated decisions.
- Lodging a complaint with a supervisory authority.

Users can contact `privacy@focusbear.io` to exercise these rights.

#### How does Focus Bear protect personal information?

Focus Bear states that it implements technical and organisational security measures intended to protect confidentiality, integrity, availability and the resilience of processing systems. It also says it regularly reviews and assesses the effectiveness of its security measures.

#### AI-specific privacy considerations

I also reviewed Focus Bear's separate AI Privacy Policy: https://www.focusbear.io/ai-privacy-policy

The policy identifies OpenAI, Google Gemini and Jev (TypeSafe AI) as AI providers used for features such as generating daily pep talks, suggesting habits, converting recordings and brain dumps into tasks, and determining whether a website or application is relevant to a focus session.

Focus Bear says it does not send users' names, email addresses or account details to AI providers by default. However, content entered into AI features can still contain personal information. The policy notes that names included in meeting notes or action items can be sent to OpenAI in certain circumstances.

The policy also states that the providers use business API terms that do not allow them to train their models on Focus Bear's data.

**Key takeaway:** Privacy is not only about protecting passwords. It also involves understanding what user information is collected, why it is collected, where it goes and who is authorised to access it.

### 2.2 What types of data are considered confidential at Focus Bear?

Based on the privacy policy and the nature of software development work, confidential information can include:

| Category | Examples |
|---|---|
| Personal information | Names, email addresses, phone numbers and user profiles |
| Health-related information | ADHD/autism survey responses, health information and habits that may reveal health conditions |
| Authentication credentials | Passwords, API keys, access tokens and private keys |
| Company information | Internal documents, business plans, unreleased features and product roadmaps |
| Source code | Private repositories, proprietary algorithms and internal implementation details |
| Database information | Customer records, production database contents and sensitive logs |
| Security information | Vulnerability reports, system configurations and infrastructure credentials |
| Financial information | Subscription and payment-related information |

For my development role, I need to be particularly careful not to expose API keys or database credentials in GitHub commits, include actual customer records in debugging examples, upload proprietary code to unapproved external AI tools, share private repository links publicly or expose sensitive information through application logs and error messages.

The privacy policy specifically categorises personal data. Source code, internal documents and credentials are also important confidentiality considerations for my software development work.

### 2.3 What are best practices for handling confidential data?

**Access control**
- Only access information required for assigned responsibilities.
- Never share account credentials.
- Enable 2FA on work accounts.
- Use appropriate repository and database permissions.
- Remove unnecessary access when it is no longer required, following company procedures.

**Secure storage**
- Store credentials using environment variables or approved secrets-management services.
- Never hardcode API keys or passwords in source code.
- Use approved company storage and repositories.
- Protect devices with passwords and automatic screen locking.
- Avoid storing production data on personal devices unless authorised.

**Secure sharing**
- Share confidential information only with authorised teammates.
- Use approved communication and file-sharing platforms.
- Double-check recipients before sending sensitive documents.
- Avoid putting sensitive details into external AI tools without explicit approval.
- Remove personal information from debugging logs and screenshots where possible.

**Secure disposal**
- Remove unnecessary local copies of confidential documents according to company retention procedures.
- Securely delete temporary files containing sensitive information when authorised.
- Revoke access to credentials that are no longer needed.
- Follow company procedures for deleting or disposing of user data.

A particularly important principle is **data minimisation**: only collect, access, store and share the information that is actually necessary.

### 2.4 How should you respond to a suspected data breach or accidental disclosure of confidential information?

A data breach could involve accidentally exposing an API key, sharing confidential documents with the wrong person, leaking user information or discovering unauthorised access to a company account.

I would follow these steps:

1. **Report the incident promptly.** Notify my supervisor or the appropriate internal security contact. I should not wait until I have investigated everything myself.
2. **Contain the exposure where safe and authorised.** For example, stop further sharing, revoke an exposed token or restrict access with the help of the appropriate team.
3. **Preserve relevant evidence.** Record what happened, when it happened, what information may have been exposed and who might have received it. Do not delete logs or other evidence.
4. **Follow the incident-response procedure.** Cooperate with the security team and follow instructions about account recovery and affected data.
5. **Help prevent similar incidents.** Identify what caused the exposure and follow the recommended changes.

**Example: Accidentally pushing an API key to GitHub**

- Immediately notify the appropriate team member.
- Ask for the exposed key to be revoked or rotated.
- Check whether the key may have been accessed or used.
- Follow instructions to remove the exposed secret from repository history if necessary.
- Store the replacement key securely and verify that it is not committed again.

Simply deleting the key from the latest version of a file is not enough if it remains in Git history.

## 3. Personal Reflection

### 3.1 What steps can you take to ensure you handle data securely in your daily tasks?

I regularly check that my projects have a properly configured `.gitignore` file and ensure that sensitive files, especially `.env` files containing API keys and credentials, are not accidentally pushed to GitHub. I also use two-factor authentication (2FA) to secure my GitHub account.

Going forward, I will continue following these practices and be more careful when sharing files, reviewing commits and working with sensitive information.

### 3.2 How should you store, share and dispose of sensitive information safely?

I think sensitive information should only be stored in secure and appropriate locations. For example, API keys and database credentials should be kept in environment variables or approved secrets-management services rather than being hardcoded into source code.

When sharing sensitive information, I would make sure it is only shared with authorised team members through approved communication channels. I would also avoid sharing confidential information through personal accounts or public links.

When information is no longer required, I would follow the company's data-retention and disposal procedures to ensure that sensitive files and temporary copies are handled properly.

### 3.3 What are some common mistakes that lead to data privacy issues, and how can they be avoided?

Some common mistakes include accidentally pushing API keys or passwords to public GitHub repositories, sharing confidential information with the wrong recipients, storing sensitive data in insecure locations and exposing personal information through application logs.

These mistakes can be avoided by checking `.gitignore` files, reviewing staged changes before committing, using secure storage for credentials and double-checking recipients before sharing information.

I would also avoid entering confidential company information into external AI tools unless they have been explicitly approved for that purpose.

## 4. Practical Tasks

### 4.1 Security habit I will adopt

**I will review staged files before every Git commit or push to ensure that no sensitive information is accidentally included.**

I already check that `.gitignore` is configured and that `.env` files are not pushed to GitHub. I will make the review of staged changes a consistent habit as well.

Useful Git commands:

Check whether `.env` is ignored:

```powershell
git check-ignore -v .env
```

Check whether `.env` is already tracked by Git:

```powershell
git ls-files .env
```

Review files staged for the next commit:

```powershell
git diff --cached
```

The `git ls-files .env` command should return no output if `.env` is not tracked. A `.gitignore` entry does not automatically untrack a file that was already committed, so checking both ignored and tracked files is useful.

### 4.2 Security measure I will implement

**Pre-commit security review**

Before committing or pushing code, I will:

1. Check that `.env` and other sensitive files are excluded through `.gitignore`.
2. Review staged files using `git diff --cached`.
3. Ensure no API keys, passwords, access tokens or confidential information are included.
4. Make sure my GitHub account has 2FA enabled.

**Expected benefit:** This practice should reduce the risk of accidentally exposing credentials or company information through GitHub.

## 5. References

- [Focus Bear Privacy Policy](https://www.focusbear.io/privacy-policy)
- [Focus Bear AI Privacy Policy](https://www.focusbear.io/ai-privacy-policy)

*This document summarises the published Focus Bear privacy policies reviewed for this assignment and my understanding of secure development practices. Focus Bear's internal policies, approved tools and incident-response procedures take priority for company work. When unsure how to handle particular information, I should ask my supervisor or the appropriate privacy/security contact.*
