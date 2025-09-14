# 147-Introduction to Emails with Python

# 📧 Intro to Email in Python

Email handling in Python usually involves two parts:

1. **Sending Emails** → via **SMTP** (Simple Mail Transfer Protocol)
2. **Reading Emails** → via **IMAP/POP3**

Python provides built-in modules (`smtplib`, `imaplib`, `poplib`) and higher-level libraries like `yagmail`.

---

## 🔹 1. Sending Emails with Python

### Install

No extra library needed (uses `smtplib`).

### Example: Gmail SMTP

```python
import smtplib
from email.mime.text import MIMEText
from email.mime.multipart import MIMEMultipart

# Email details
sender = "you@gmail.com"
receiver = "friend@example.com"
subject = "Hello from Python"
body = "This is a test email sent using Python."

# Create message
msg = MIMEMultipart()
msg["From"] = sender
msg["To"] = receiver
msg["Subject"] = subject
msg.attach(MIMEText(body, "plain"))

# Send email
with smtplib.SMTP_SSL("smtp.gmail.com", 465) as server:
    server.login("you@gmail.com", "your_app_password")  # not normal password
    server.send_message(msg)

print("✅ Email sent!")
```

⚠️ Gmail and many providers **require an App Password** (not your main password) when using SMTP.

---

## 🔹 2. Sending with Attachments

```python
from email.mime.base import MIMEBase
from email import encoders

# Add attachment
filename = "report.pdf"
with open(filename, "rb") as f:
    part = MIMEBase("application", "octet-stream")
    part.set_payload(f.read())
    encoders.encode_base64(part)
    part.add_header("Content-Disposition", f"attachment; filename={filename}")
    msg.attach(part)
```

---

## 🔹 3. Reading Emails (IMAP)

To **read inbox** emails:

```python
import imaplib, email

# Connect to Gmail IMAP
mail = imaplib.IMAP4_SSL("imap.gmail.com")
mail.login("you@gmail.com", "your_app_password")
mail.select("inbox")

# Search emails
status, messages = mail.search(None, 'ALL')
email_ids = messages[0].split()

# Fetch latest email
latest = email_ids[-1]
status, data = mail.fetch(latest, "(RFC822)")
raw_email = data[0][1]

# Parse
msg = email.message_from_bytes(raw_email)
print("From:", msg["From"])
print("Subject:", msg["Subject"])
```

---

## 🔹 4. Popular Helper Libraries

* **`yagmail`** → simplifies Gmail sending.

  ```bash
  pip install yagmail
  ```

  ```python
  import yagmail
  yag = yagmail.SMTP("you@gmail.com", "your_app_password")
  yag.send("friend@example.com", "Hello", "This is easy!")
  ```

* **`imap-tools`** → simplifies inbox reading.

---

# ✅ Takeaways

* **Send Emails** → use `smtplib` (or `yagmail` for simpler Gmail).
* **Read Emails** → use `imaplib` (or `imap-tools` for convenience).
* Always use **App Passwords** (Gmail, Outlook, Yahoo block raw passwords).
* You can send **attachments, HTML, and inline images**.

---