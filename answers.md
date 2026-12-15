# Login investigation

## Password-box attack

Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested: ' OR '1'='1

Why it worked: The password input injected an OR statement into the SQL code which is always true ('1' is always equal to '1'), bipassing the password check.

First flag: CTF{single_quotes_are_a_skeleton_key}

## Admin attack

Paste just the username on the empty line between the triple backticks.

```
admin'--
```

Why it worked: The attack imputs the username admin, closes the username field string with ', then comments out the password requirment with --.

Admin flag: CTF{a_dash_dash_walked_past_the_password}

## Repair

What changed in ctf_target.py, and why does it stop both attacks?
Question mark placeholders were put in the SQL to avoid the program executing the concatinated strings as SQL code. This stops both attatcks because the program now treats both the username and password as an input rather than a potential part of the SQL string to be executed.