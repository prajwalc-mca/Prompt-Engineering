```
import re
import bcrypt
import time
import getpass
# Store user email and hashed password
users = {}
# Store login attempts
attempts = {}
# Function to validate login
def validate_login(email, password):
try:
# Check empty fields
if email == "" or password == "":
return "Email or password cannot be empty"
# Validate email using Regex
pattern = r'^[\w.-]+@[\w.-]+\.\w+$'
if not re.match(pattern, email):
return "Invalid email format"
email = email.lower()
# Check whether account is blocked
current_time = time.time()
if email in attempts:
count, block_time = attempts[email]
if current_time < block_time:
remaining = int(block_time - current_time) + 1
return f"Account blocked. Try after {remaining} seconds"
# Check whether email exists if email not in users: return "Invalid email or password"
# Verify password using bcrypt
if bcrypt.checkpw(
password.encode('utf-8'),
users[email]
):
attempts.pop(email, None)
return "Login successful"
```


else:

\# Increase incorrect attempt count count = attempts.get(email, (0, 0))[0] + 1

\# Block after 5 incorrect attempts if count >= 5: attempts[email] = ( 5, current_time + 60

) return "Too many attempts. Blocked for 60 seconds"

attempts[email] = (count, 0)

return f"Incorrect password. Attempts left: {5-count}"

except (ValueError, TypeError, AttributeError): return "Invalid login details"

except Exception: return "An unexpected error occurred"

\# Create a sample user account

email = input("Enter registration email: ").lower()

password = getpass.getpass("Create password: ")

\# Hash the password before storing hashed_password = bcrypt.hashpw( password.encode('utf-8'), bcrypt.gensalt()

)

users[email] = hashed_password

\# Login section

print("\nLOGIN")

email = input("Enter email: ")

password = getpass.getpass("Enter password: ")

result = validate_login(email, password)

print(result)
