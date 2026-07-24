## Summary

During this exercise, I focused on identifying and resolving critical issues that prevented the application from functioning correctly.

### Summary of Changes

I identified and fixed two blocking issues. First, the frontend API configuration was incorrect, causing requests to be sent to the frontend server instead of the backend. I updated the API base URL to point to the backend server. Second, the backend database was not initializing because `spring.jpa.hibernate.ddl-auto` was set to `none`. I changed it to `update`, allowing Hibernate to create the required tables automatically.

### What I Chose Not to Change

I identified an issue in the SQL query where `AND` and `OR` conditions are not grouped correctly, which may lead to incorrect filtering results. I also observed that pagination displays the newest records first due to descending sort order. I chose not to modify these because they are not blocking issues and would require additional time for proper validation and testing.

### Biggest Remaining Risk

The SQL query logic remains a potential risk, as incorrect operator precedence may produce unintended results when filtering tasks. This could affect data accuracy in real-world usage.

### Tools / AI Usage

I used Copilot to assist in writing NOTES.md summary more in detail. All fixes were reviewed and applied manually to ensure correctness and understanding.
