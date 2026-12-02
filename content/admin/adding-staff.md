---
title: Adding Staff
type: docs
weight: 1
prev: /admin
next: /
---

{{% steps %}}

### Create Drupal Contact

Go to <https://crm.lataho.org/admin/people>

Click **Add User**.

Use the user's email address as **both** the email address and username.

Set the password to anything - the user will trigger a password reset when they log in.

Give the user a role.

- TAHO User: Lowest level permissions for field staff
- TAHO Manager: Team manager permissions
- Admin: Highest level. Give to true admins only.

Enter the first and last name.

Update the time zone.

Click Create new account.

### Merge duplicate contacts

For some reason, CiviCRM sometimes creates two contacts for the Drupal user.

Go to CiviCRM: <https://crm.lataho.org/civicrm>

Go to Contacts > Admin > Find and Merge Duplicate Contacts

Click Use Rule for the Email rule.

If there is a duplicate for the new user, they should appear in the list. Click **merge** on their row.

Confirm the merge.

### Add user to groups

Go to the user's CiviCRM contact page by clicking the magnifying glass in the upper-left hand corner and searching for their email address.

Go to Groups, then in the **Add to a group** dropdown, type `TAHO`. Add the user to the appropriate groups.

{{% /steps %}}
