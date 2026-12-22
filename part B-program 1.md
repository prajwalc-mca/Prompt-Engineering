You are a Python programmer with basic knowledge of cybersecurity, create a simple Python function for validating user login details while following basic security practices. 

# Requirements: 

1. Create a function called `validate_login()` to check user login details. 

2. Validate the email format using Regex. 

3. Check whether the email and password fields are empty. 

4. Use the `bcrypt` library for password hashing and verification. 

5. Include rate limiting to prevent repeated incorrect login attempts. 

6. Allow only 5 incorrect login attempts and temporarily block login for 60 seconds. 

7. Handle invalid email, incorrect password and other common login errors. 

8. Use `try-except` blocks to handle errors. 

9. Do not store or display passwords in plain text. 

10. Follow PEP 8 rules and use simple functions and comments. 

# Output: 

- Provide complete Python code for the `validate_login()` function. 

- Mention the required libraries and installation commands. 

- Show sample input and output. 

- Explain the code step by step. 

- Include test cases for successful and unsuccessful login. 

- Explain how bcrypt and rate limiting improve login security. 

