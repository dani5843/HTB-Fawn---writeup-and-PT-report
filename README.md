# HTB-Fawn---writeup-and-PT-report

# HTB — Fawn

![Difficulty](https://img.shields.io/badge/Difficulty-Very%20Easy-brightgreen)
![OS](https://img.shields.io/badge/OS-Linux-blue)
![Status](https://img.shields.io/badge/Status-Pwned-red)

## Machine Info

| Field      | Details              |
|------------|----------------------|
| IP         | 10.129.46.55         |
| OS         | Linux                |
| Difficulty | Very Easy            |
| Date       | 2026-03-28           |

## Summary

FTP service (vsFTPd 3.0.3) on port 21/TCP configured with
anonymous login enabled. Sensitive file accessible with no credentials.

## Steps

1. Nmap scan → port 21/tcp open (FTP)
2. Connect: `ftp 10.129.46.55`
3. Login: username `anonymous`, password empty
4. `ls` → found flag.txt
5. `get flag.txt` → download and submit

## Files

- `PT_Report_Fawn_Public.docx` — Full penetration test report
- `screenshots/` — Evidence screenshots
- `notes/` — Notes from the assessment
