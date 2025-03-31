Registration
Login
Navigation
Submit Sequences
View Submissions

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

## Title: Login
## User Story: 
As a returning user, I want to log in with my username or email and password so that I can access my account and use the ASPred.

### Acceptance Criteria:
- Users should be able to log in using either their **username** or **email** and **password**.

- The system should notify users if their **login credentials are incorrect**.

- The system should provide a **"Forgot Password?"** option to allow users to **reset their password**.

## Title: Navigation
## User Story: 
As a logged-in user, I want to see two options: "Submit Sequences" and "View Submissions" so that I can easily navigate to the desired action.

### Acceptance Criteria:
- After logging in, users should be directed to a **dashboard** with two clearly visible options:
  - **"Submit Sequences"** – To input and analyze a new amino acid sequence.
  - **"View Submissions"** – To review past analyses.

- The **"Submit Sequences"** button should navigate users to a page where they can enter or upload a sequence for analysis.

- The **"View Submissions"** button should navigate users to a history page listing their previous sequence analyses.

- The interface should be **user-friendly**.

## Title: Submit Sequences
## User Story: 
As a logged-in user on the "Submit Sequences" page, I want to submit an amino acid sequence for analysis.

### Acceptance Criteria:
- Users should be able to input a sequence manually in a **text box**.

- The sequence must contain only valid **amino acid letters**: A, C, D, E, F, G, H, I, K, L, M, N, P, Q, R, S, T, V, W, Y (**case-insensitive**).

- The sequence length must be **130 amino acids or fewer**.

- Users should receive an **error message** if the sequence contains invalid characters or exceeds the length limit.

- Users should be allowed to **submit only one sequence per day**.

- If a user attempts to submit more than one sequence in a day, they should receive a **notification** stating they must wait until the next day.

- A **"Submit"** and a **"Cancel"** button should be placed **below the text box**.

- Upon successful submission, a **confirmation message** should appear in the **View Submissions** page, indicating that "Your sequence has been submitted successfully".

## Title: View Submissions 
## User Story: 
As a logged-in user on the “View Submissions” page, I want to view my past sequence submissions so that I can review my analysis history.

### Acceptance Criteria:
- Users should see a **list of their previously submitted sequences**, sorted with the **most recent submissions first**.

- Each entry should display the following details:
  - **Submitted sequence**
  - **Status** (Pending, Completed, Failed)
  - **Result** (a float number between 0 and 1, displayed with **four decimal places**)
  - **Submission date**
  - **Result date**

- If no submissions exist, the page should display a message: **"No submissions found. Submit a sequence to get started!"**.
