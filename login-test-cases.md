# SauceDemo Login Test Cases

| ID | Title | Steps / data | Expected | Status |
|---|---|---|---|---|
| TC-LOGIN-001 | Valid login | `standard_user` / `secret_sauce`, click Login | Products page opens | Pass |
| TC-LOGIN-002 | Wrong password | `standard_user` / `wrong_password`, click Login | `Epic sadface: Username and password do not match any user in this service` | Pass |
| TC-LOGIN-003 | Wrong username | `wrong_user` / `secret_sauce`, click Login | Same as TC-LOGIN-002 | Pass |
| TC-LOGIN-004 | Locked-out user | `locked_out_user` / `secret_sauce`, click Login | `Epic sadface: Sorry, this user has been locked out.` | Pass |
| TC-LOGIN-005 | Both fields empty | Click Login | `Epic sadface: Username is required` | Pass |
| TC-LOGIN-006 | Empty password | Enter username only, click Login | `Epic sadface: Password is required` | Pass |
| TC-LOGIN-007 | Empty username | Enter password only, click Login | `Epic sadface: Username is required` | Pass |
| TC-LOGIN-008 | Blocked without login | Open `/inventory.html` while logged out | `Epic sadface: You can only access '/inventory.html' when you are logged in.` | Pass |
| TC-LOGIN-009 | Back after logout | Log in, log out, press Back | Products page doesn't reopen | Pass |
| TC-LOGIN-010 | Password masking | Type in the password field | Characters are hidden | Pass |
| TC-LOGIN-011 | Close error | Trigger an error, click X | Message disappears | Pass |
