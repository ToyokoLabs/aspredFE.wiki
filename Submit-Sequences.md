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

![submit](https://github.com/ToyokoLabs/aspredFE/blob/main/images/submit.png)

![error](https://github.com/ToyokoLabs/aspredFE/blob/main/images/error.png)
