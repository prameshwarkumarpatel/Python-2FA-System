Two-Factor Authentication System 🔐

📌 About the Project



This project is a Python-based Two-Factor Authentication (2FA) system designed to improve account security by adding an extra layer of identity verification.



It uses Time-Based One-Time Passwords (TOTP) and cryptographic techniques to support secure authentication and verification.



✨ Features

Two-Factor Authentication (2FA)

Time-Based One-Time Password (TOTP)

Cryptographic key generation

Digital signature generation

Secure seed management

Authentication API integration

Docker support

🛠️ Technologies Used

Python

Cryptography

TOTP Authentication

Docker

REST API

📂 Project Structure

main.py – Main application

crypto\_utils.py – Cryptographic utility functions

totp\_utils.py – TOTP authentication functions

generate\_keys.py – Key generation

generate\_signature.py – Digital signature generation

generate\_submission.py – Submission generation

request\_seed.py – Seed request handling

extract\_seed.py – Seed extraction

get\_seed.py – Seed retrieval

cron/ – Scheduled tasks

scripts/ – Supporting scripts

🎯 Project Objective



The main objective of this project is to demonstrate how two-factor authentication and cryptographic techniques can improve application security and protect user authentication processes.



🔒 Security



Security is an important part of this project. Private keys, authentication seeds, and sensitive credentials should always be protected and must not be exposed in public repositories.



👨‍💻 Author



Prameshwar Kumar Patel



