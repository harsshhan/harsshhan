# Hi, I’m Harshan A M 👋

I build APIs with Python and Go and mobile apps with Flutter. Lately, I’ve been spending most of my time on what happens after an API accepts a request.

## What I’m building

[**Bulk Certificate Generator**](https://github.com/harsshhan/bulk-certificate-generator) turns a batch of recipient details into individual PDF certificates.

**What happens if the database saves a job but the queue never gets the message?**

I used the transactional outbox pattern. FastAPI saves the job and a record of pending work in the same PostgreSQL transaction. If the queue is unavailable, that record stays in the database for a later attempt.

An AWS Lambda function reads pending records and sends certificate IDs to Amazon SQS. A separate worker generates each PDF and uploads it to a private Supabase Storage bucket.

## Other projects

- [**Real-Time Messaging System**](https://github.com/harsshhan/real-time-messaging-system) · Exploring real-time communication in Go.
- [**Billify**](https://github.com/harsshhan/Billify) · A Python app for creating bills and managing inventory.

## What I’m learning

I’m digging deeper into Go concurrency and AWS. One question I’m working through is how to retry a job safely when a worker has uploaded the PDF but hasn’t marked the job complete.

[LinkedIn](https://www.linkedin.com/in/harshan-am/) · [Email](mailto:harshanmathi06@gmail.com)
