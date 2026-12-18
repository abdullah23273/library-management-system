# Library Management System

A lightweight, text-based Library Management System for tracking book inventory, registered library members, and circulation records.

## Repository Structure

- `README.md` - Project documentation, data formats, and usage conventions.
- `books.txt` - Catalog of books held by the library (`ID | Title | Author | ISBN | Status`).
- `members.txt` - Directory of registered library members (`MemberID | Full Name | Email | Membership Tier | Joined Date`).

## Getting Started

Inspect the catalog and member records directly or via standard CLI tools:

```bash
cat books.txt
cat members.txt
```

## Book Status Legend

- `Available` - Book is on the shelf and ready for checkout.
- `Checked Out` - Book is currently borrowed by a member.
- `Reserved` - Book is held for a pending pickup request.

## Borrowing Policy

- **Standard / Student Tiers:** Up to 3 books for 14 days.
- **Premium Tier:** Up to 6 books for 30 days.
- All catalog updates should be submitted via atomic commits on feature branches and reviewed via Pull Request before merging into `main`.
