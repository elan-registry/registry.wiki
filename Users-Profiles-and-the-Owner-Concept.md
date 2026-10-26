# Users, Profiles, and the Owner Concept

Elan Registry uses the words *user* and *owner* for different concepts.

## User

A user has an account. UserSpice uses the account for sign-in and account
services.

## Owner

An owner is a person represented in the Registry's car records. An owner can
have zero or more car records linked to their account. A person can have a user
account without a car record.

## Profile

A profile holds personal information that belongs to a user. The Registry uses
that information to describe the person who owns a car. The profile and the
account serve different purposes.

The current data relationship, stored fields, and synchronization rules can
change with the application. See the Registry's
[Database guide](https://github.com/elan-registry/registry/blob/main/docs/development/DATABASE.md)
and [Classes guide](https://github.com/elan-registry/registry/blob/main/docs/development/CLASSES.md)
for current details.

## What happens on account deletion

When an admin deletes a user, the registry runs a privacy step in one
transaction. The step deletes the owner's profile, the email events, and the
email-service log rows for the owner's current address and any pending new
address. UserSpice removes the `users` row before the privacy step runs, so a
database trigger copies both addresses when the row is deleted. If the step
fails, the log shows a CRITICAL line. An admin then runs the maintenance script
[Rerun Deletion Privacy Step](https://github.com/elan-registry/registry/blob/main/docs/development/FIX_SCRIPTS.md)
for that user ID. A [daily retention job](https://github.com/elan-registry/registry/blob/main/docs/development/EMAIL_SYSTEM.md)
removes the recipient address from email-service log rows older than 90 days,
so the address does not stay in that log.

## Why the distinction matters

When you describe an account, use *user*. When you describe a person in the
car registry, use *owner*. This keeps authentication terms separate from
registry terms.

---

**Last Updated**: 2026-10-25
**Content-Review-Status**: Reviewed

**Previous**: [UserSpice Integration and Access Control](UserSpice-Integration-and-Access-Control)
**Next**: [Navigation and Menus](Navigation-and-Menus)
