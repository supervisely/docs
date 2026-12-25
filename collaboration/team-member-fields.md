# Member fields by role

The members of a team have a login, a name, a role, an email and some statistics. Which of these fields you get in the interface, the API and the Python SDK depends on the edition and on your role in the team.

## Community

| Field | Admin, Manager | Developer, Reviewer, Annotator, Viewer |
| :--- | :---: | :---: |
| ID, login, name, role | ✅ | ✅ |
| Number of logins, last login, registration date | ✅ | ✅ |
| Your own email | ✅ | ✅ |
| Emails of other members | ✅ | |
| Invitations sent to an email without an account | ✅ | |
| Search and sort by email | ✅ | |

Members who have not accepted their invitation yet are listed with their ID, login and role only.

## Enterprise

All members of a team get all fields from the table.

## Python SDK

`UserInfo.email` is `None` if your role does not include the emails of other members, or if the account has no email.

| Method | `UserInfo.email` on Community |
| :--- | :--- |
| `api.user.get_team_members()` | by role, see the table |
| `api.user.get_member_info_by_id()` | by role, see the table |
| `api.user.get_member_info_by_login()` | by role, see the table |
| `api.user.get_my_info()` | your own email |

`api.user.get_info_by_id()`, `api.user.get_info_by_login()` and `api.user.get_list()` work on Enterprise only. They are for instance admins; `get_info_by_id()` also returns your own account.

Use `id` or `login` to identify a member, and check the email before you use it:

```python
for member in api.user.get_team_members(team_id):
    print(member.id, member.login, member.email or "no email")
```

If a script needs the emails, run it with the API token of an admin or manager of the team.

## API

`members.list` returns `"email": null` in the same cases. For roles without access to the emails, a request that filters or sorts by `email` returns the status 403.
