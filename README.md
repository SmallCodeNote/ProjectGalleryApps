# ProjectGalleryApps

** PowerApps Screen design **

## Data Table Define
### colProject
| Column Name | Type | Description / Remarks |
| :--- | :--- | :--- |
| ProjectID | ID (PK) | Unique Identifier |
| Class | Choice | Prompt / Plugin / Agent |
| Category | Text (Multiple) | Support / Information Search / Agent |
| Title | Text | Project title |
| Summary | Text | Overview of content |
| Detail | Multi-line Text | Detailed description |
| AppealGraphicURL | URL / Image Path | Link to promotional image |
| ProjectPageURL | URL | SharePoint page URL |
| ModelsUsed | Text (Multiple) | Models used (e.g., GPT-4o, Claude 3.5, etc.) |
| CreatorName | Text | Creator name |
| Department | Choice | Department affiliation |
| RegistrationDate | Date / Time | Registration date and time |
| Score1–5 | Numeric (Each item) | [Pre-registration] AI evaluation score (used for sorting, etc.) |
| TotalSum1–5 | Numeric (Each item) | [Regular Update] Sum of participant votes. For display in PowerApps. |

### colVotes
| Column Name | Type | Description / Remarks |
| :--- | :--- | :--- |
| VoteID | ID (PK) | Auto-increment |
| ProjectID | Foreign Key (FK) | Linked to the ID in the Projects table |
| VoterName/Email | Text | Voter identification info (to prevent duplicate voting) |
| Score1–5 | Numeric (Each item) | Individual rating for each theme (e.g., 1–5 points) |
| Comment | Multi-line Text | Feedback / Comments (Optional) |
| VoteDate | Date / Time | Voting date and time |
