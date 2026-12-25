# Active Directory notes

## Group Policy (Part 6)
| GPO | Linked to | Why |
|---|---|---|
| SEC - Password and Lockout | Domain, link order 1 | Domain account password rules must be set at domain level |
| USR - Staff Drive Map | Staff OU | Only staff get the S: drive |
| USR - Student Restrictions | Students OU | Blocks Control Panel, Run and Command Prompt for students |

## Problems I hit
- DisableCMD was missing from the student GPO. Group Policy Modeling showed it, so I added the setting and retested.