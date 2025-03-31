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

![submissions](https://github.com/ToyokoLabs/aspredFE/blob/main/images/submissions.png)