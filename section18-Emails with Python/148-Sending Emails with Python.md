# 148-Sending Emails with Python

# 🔎 Big picture — how SMTP sending works in your script

1. Open a TCP connection to an SMTP server (here `smtp.gmail.com`).
2. Identify your client to the server (`EHLO`/`HELO`).
3. Upgrade the connection to TLS (if using STARTTLS) so credentials and message are encrypted.
4. Authenticate (login) with username/password (or better: app password / OAuth2).
5. Send the email data (headers + body + attachments).
6. Close the connection (`QUIT`).

---

# 🧩 Your original snippet (cleaned & annotated)

You had this core flow:

```python
import smtplib
import getpass

smtp_object = smtplib.SMTP('smtp.gmail.com', 587)
smtp_object.ehlo()
smtp_object.starttls()
email = input('Email : ')
password = getpass.getpass('Password : ')
smtp_object.login(email, password)
from_address = email
to_address = input("Enter the destination email: ")
subject = input("Enter the subject: ")
message = input("Enter the messsage: ")
msg = "Subject: " + subject + '\n' + message
smtp_object.sendmail(from_address, to_address, msg)
smtp_object.quit()
```

That is basically correct, but has a few missing best practices and small problems (explained below) — and it’s better to use modern helpers for messages.

---

# ✅ Line-by-line explanation & fixes

### `import smtplib`

* Built-in module for SMTP in Python. It handles the low-level protocol.

### `import getpass`

* `getpass.getpass()` hides typed characters while entering a password — good security practice for interactive scripts.

### `smtp_object = smtplib.SMTP('smtp.gmail.com', 587)`

* Connects to Gmail’s SMTP server on port **587**, which is the standard port for **STARTTLS** (i.e., plain TCP first, then upgrade to TLS).
* Alternative: use `smtplib.SMTP_SSL('smtp.gmail.com', 465)` which uses TLS from the beginning (SSL/TLS-wrapped connection).

### `smtp_object.ehlo()`

* **Why call EHLO?** EHLO (Extended HELO) tells the server who you are and asks the server what extended SMTP features it supports (AUTH, STARTTLS, SIZE, etc.).
* Best practice: call `ehlo()` immediately after connect, and again **after** `starttls()` because the server capabilities can change after upgrading to TLS.

### `smtp_object.starttls()`

* **Upgrades** the existing unencrypted TCP connection to a secure TLS (encrypted) connection.
* Use `starttls(context=ssl.create_default_context())` so you get a proper certificate validation context.
* After `starttls()`, you should re-run `ehlo()`.

### `email = input('Email : ')`

* Username for login; typically the full email address for Gmail.

### `password = getpass.getpass('Password : ')`

* Hides input. **Note:** For Gmail you usually must use an **App Password** or OAuth2 token instead of your account password (see below).

### `smtp_object.login(email, password)`

* Sends the AUTH command and authenticates. If wrong credentials or blocked by Gmail, you’ll get `SMTPAuthenticationError`.

### `msg = "Subject: "+subject+'\n'+message`

* Minimal header+body concatenation. This **works in trivial cases** but is fragile:

  * Missing `From:` and `To:` headers (some mail clients infer them but you should include them).
  * No handling of non-ASCII characters, no MIME structure (plain text vs HTML), and no attachments.
  * Better: use `email.message.EmailMessage` or `MIMEMultipart` to build the message properly.

### `smtp_object.sendmail(from_address, to_address, msg)`

* `to_address` can be a string or list of addresses. If you pass a list, the server will deliver to all recipients.
* `sendmail()` expects the raw message (string). `send_message()` (newer) accepts an `EmailMessage` object and handles headers + recipients cleanly.

### `smtp_object.quit()`

* Sends `QUIT` and closes the connection. Using a `with` block (`with smtplib.SMTP(...) as s:`) will auto-close; preferred.

---

# ⚠️ Security & Gmail specifics (very important)

* **Gmail blocks sign-ins** from scripts that use the account password unless you set up an **App Password** (with 2FA enabled) or use OAuth2. Google removed "less secure apps" toggle for most accounts.
* Use **App Passwords** for simple scripts (enable 2FA in your Google Account → create app password → use it as `password`).
* For production or long-term deployments, use **OAuth2** (with `google-auth` libraries) or a transactional SMTP provider (SendGrid, Mailgun, Amazon SES) for better reliability, deliverability, and quotas.

---

# ✅ Recommended modern, robust example

This example uses `EmailMessage` (clean headers, handles non-ASCII), secure TLS context, retries & error handling, and `with` to auto-close.

```python
import smtplib, ssl, getpass, time
from email.message import EmailMessage
from smtplib import SMTPAuthenticationError, SMTPException

SMTP_SERVER = "smtp.gmail.com"
SMTP_PORT = 587  # STARTTLS

def send_email(from_addr, to_addrs, subject, body, smtp_user, smtp_pass):
    msg = EmailMessage()
    msg["From"] = from_addr
    msg["To"] = ", ".join(to_addrs) if isinstance(to_addrs, (list, tuple)) else to_addrs
    msg["Subject"] = subject
    msg.set_content(body)  # plain text; can add HTML below with add_alternative()

    context = ssl.create_default_context()

    try:
        with smtplib.SMTP(SMTP_SERVER, SMTP_PORT) as server:
            server.ehlo()
            server.starttls(context=context)
            server.ehlo()
            server.login(smtp_user, smtp_pass)
            server.send_message(msg, from_addr=from_addr, to_addrs=to_addrs)
    except SMTPAuthenticationError as e:
        print("Authentication failed:", e)
    except SMTPException as e:
        print("SMTP error:", e)
    except Exception as e:
        print("Unexpected error:", e)

if __name__ == "__main__":
    from_addr = input("Your email: ")
    smtp_pass = getpass.getpass("App password (or OAuth token): ")
    to = input("Recipient (comma-separated for multiple): ").split(",")
    subject = input("Subject: ")
    body = input("Message: ")
    send_email(from_addr, [addr.strip() for addr in to], subject, body, from_addr, smtp_pass)
```

---

# 📎 Attachments & HTML (how to attach a PDF)

To attach files or send HTML alternatives, use `EmailMessage` methods:

```python
msg.set_content("This is the plain text")
msg.add_alternative("<html><body><b>HTML version</b></body></html>", subtype="html")

# attach a binary file
with open("report.pdf", "rb") as f:
    data = f.read()
    msg.add_attachment(data, maintype="application", subtype="pdf", filename="report.pdf")
```

When you call `server.send_message(msg)` the library handles the MIME encoding.

---

# 🧰 sendmail vs send\_message

* `sendmail(from_addr, to_addrs, msg_str)` — low-level, you must build the raw message string and ensure headers are present.
* `send_message(msg_obj)` — higher-level, works with `EmailMessage`; handles headers properly and extracts recipients automatically. **Prefer `send_message`.**

---

# 🚨 Common errors & how to fix them

* `SMTPAuthenticationError`: Wrong credentials or Gmail blocking sign-in. Use app password/OAuth2.
* `TimeoutError` / `ConnectionRefusedError`: Port blocked by firewall or network. Check port 587/465 are open.
* `smtplib.SMTPRecipientsRefused`: Recipient rejected (bad address).
* `smtplib.SMTPDataError`: Server refused message data (often rate-limiting or policy).
* `UnicodeEncodeError`: Non-ASCII text in headers/body — let `EmailMessage` handle encoding.

---

# 🕰 Throttling & bulk sends

* Do **not** blast hundreds of emails over SMTP on consumer Gmail — provider limits will block you (and you might be flagged as spam).
* For batches: add delays (e.g., `time.sleep()`), or use a transactional email service designed for bulk sending (SendGrid, SES, Mailgun). In your old snippet you had `time` and `random` imports — those are likely for throttling (random short sleep between sends) to avoid rate limits.

---

# 🔐 Storing credentials safely (don’t hardcode!)

* Use **environment variables** (`os.environ.get("SMTP_PASS")`)
* Or use OS **keyring** module or a secrets manager (AWS Secrets Manager, Vault)
* `getpass.getpass()` is fine for interactive scripts.

---

# ✉ Example: sending to multiple recipients with CC/BCC

```python
msg["To"] = "one@example.com"
msg["Cc"] = "cc@example.com"
bcc = ["hidden@example.com"]
all_recipients = ["one@example.com", "cc@example.com"] + bcc
server.send_message(msg, from_addr=from_addr, to_addrs=all_recipients)
```

* `Cc` appears in headers; `Bcc` is not in the headers but should be included in `to_addrs`.

---

# ✅ Quick checklist before running a Gmail SMTP script

* [ ] Use App Password (or OAuth2).
* [ ] Use TLS: either `starttls()` on 587 or `SMTP_SSL` on 465.
* [ ] Use `EmailMessage` for correct headers/MIME.
* [ ] Don’t print/store plaintext passwords. Use environment variables/keyring.
* [ ] Add error handling and backoff for bulk sending.
* [ ] Respect sending limits — use a mail-sending service for high volume.
