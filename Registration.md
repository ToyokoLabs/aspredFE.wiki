## Title: Registration
## User Story: 
As a new user, I want to create an account so that I can access the ASPred analysis tool.

### Acceptance Criteria:
- The system should require a **username** with the following constraints:
  - Must be **150 characters or fewer**.
  - Can contain only **letters, digits, and @/./+/-/_** characters.
  - Must be **unique**.
  
- The system should require an **email** for registration.

- The system should require a **password** that meets the following criteria:
  - At least **8 characters long**.
  - Cannot be too similar to the **username, email**, or other personal information.
  - Cannot be a **commonly used password**.
  - Cannot be **entirely numeric**.

- The system should require users to **confirm their password** by entering it twice.

- The system should implement a **CAPTCHA ("I'm not a robot")** to prevent bot registrations.

- The system should require an **email** verification.

![registe-login](https://github.com/ToyokoLabs/aspredFE/blob/main/images/regiter-login.png)

![Register](https://github.com/ToyokoLabs/aspredFE/blob/main/images/register.png)

![verification](https://github.com/ToyokoLabs/aspredFE/blob/main/images/email-verification.png)