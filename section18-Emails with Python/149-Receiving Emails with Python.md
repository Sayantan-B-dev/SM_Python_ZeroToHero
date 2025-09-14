# 149-Receiving Emails with Python

# 📧 Python Email + IMAP Library Cheat Sheet

## 🔹 1. IMAP (imaplib) Basics

| Keyword / Function                              | Purpose                                                                |
| ----------------------------------------------- | ---------------------------------------------------------------------- |
| `imaplib.IMAP4_SSL("imap.gmail.com")`           | Connect securely to IMAP server (Gmail, Outlook, etc.).                |
| `M.login(email, password)`                      | Login with username + password (⚠️ Gmail needs App Password / OAuth2). |
| `M.list()`                                      | Lists available mailboxes (e.g., Inbox, Sent, Spam).                   |
| `M.select("Inbox")`                             | Selects mailbox (returns number of messages + flags).                  |
| `M.search(None, 'ALL')`                         | Search all messages, returns list of IDs.                              |
| `M.search(None, 'UNSEEN')`                      | Search only unread messages.                                           |
| `M.search(None, '(FROM "example@domain.com")')` | Search by sender.                                                      |
| `M.search(None, '(SUBJECT "Invoice")')`         | Search by subject.                                                     |
| `M.search(None, '(SINCE "01-Jan-2025")')`       | Search messages after a date.                                          |
| `status, data = M.fetch(msg_id, "(RFC822)")`    | Fetch raw email data by ID.                                            |
| `M.store(msg_id, '+FLAGS', '\\Seen')`           | Mark message as read.                                                  |
| `M.logout()`                                    | Close connection and logout.                                           |

---

## 🔹 2. Email Parsing (`email` library)

| Keyword / Function                         | Purpose                                                             |
| ------------------------------------------ | ------------------------------------------------------------------- |
| `import email`                             | Base package for parsing messages.                                  |
| `msg = email.message_from_bytes(raw_data)` | Parse raw byte string into email object.                            |
| `msg["From"], msg["To"], msg["Subject"]`   | Extract headers.                                                    |
| `msg.get("Date")`                          | Extract email timestamp.                                            |
| `msg.walk()`                               | Iterate through all MIME parts (attachments, text, html).           |
| `part.get_content_type()`                  | Get MIME type (e.g., `text/plain`, `text/html`, `application/pdf`). |
| `part.get_payload(decode=True)`            | Extract body/attachment (bytes).                                    |
| `.decode(errors="ignore")`                 | Convert bytes → string safely.                                      |
| `msg.is_multipart()`                       | Check if email has multiple parts (e.g., HTML + attachment).        |
| `msg.get_payload()`                        | Get message body (if not multipart).                                |

---

## 🔹 3. Extracting Email Body

| Approach       | Usage                                                                                                      |
| -------------- | ---------------------------------------------------------------------------------------------------------- |
| **Plain text** | `if part.get_content_type() == "text/plain": body = part.get_payload(decode=True).decode(errors="ignore")` |
| **HTML**       | `if part.get_content_type() == "text/html": html = part.get_payload(decode=True).decode(errors="ignore")`  |
| **Parse HTML** | `soup = BeautifulSoup(html, "html.parser")`                                                                |
| **Clean text** | `text = soup.get_text(separator="\n")`                                                                     |

---

## 🔹 4. Attachments

| Keyword / Function                                          | Purpose                         |
| ----------------------------------------------------------- | ------------------------------- |
| `if part.get("Content-Disposition")`                        | Check if part is an attachment. |
| `filename = part.get_filename()`                            | Extract file name.              |
| `open(filename, "wb").write(part.get_payload(decode=True))` | Save attachment to disk.        |

---

## 🔹 5. Quick Example (Unread Emails → Cleaned Text)

```python
import imaplib, email
from bs4 import BeautifulSoup

# Connect and login
M = imaplib.IMAP4_SSL("imap.gmail.com")
M.login("you@gmail.com", "app_password")
M.select("Inbox")

# Search unread
status, messages = M.search(None, "UNSEEN")
email_ids = messages[0].split()

for eid in email_ids:
    status, data = M.fetch(eid, "(RFC822)")
    raw_email = data[0][1]
    msg = email.message_from_bytes(raw_email)

    print("From:", msg["From"])
    print("Subject:", msg["Subject"])

    for part in msg.walk():
        if part.get_content_type() == "text/plain":
            body = part.get_payload(decode=True).decode(errors="ignore")
            print("Body:\n", body)
        elif part.get_content_type() == "text/html":
            html = part.get_payload(decode=True).decode(errors="ignore")
            soup = BeautifulSoup(html, "html.parser")
            print("HTML Cleaned:\n", soup.get_text(separator="\n"))

M.logout()
```

---

# ✅ Takeaways

* `imaplib` → handles **connecting, searching, fetching** emails.
* `email` library → parses raw email into headers, body, and attachments.
* `BeautifulSoup` → cleans up HTML body.
* Use **App Passwords** (Gmail/Outlook) instead of raw passwords.
* Always check MIME type (`text/plain` vs `text/html`).

---