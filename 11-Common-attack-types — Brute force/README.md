# BRUTEFORCE ATTACK

A **brute-force attack** is a type of cyberattack where an attacker uses automated software to repeatedly try usernames, PINs, passwords, or cryptographic keys until the correct one is found.

### In simple terms:

> Try all possible combinations until one combination works or gives results.

For example:

If a device is locked and asks for a **4-digit numeric PIN**, the possible number of combinations are:

`0000` to `9999`

So, if the attacker runs a brute-forcing software, it will start from `0000` and continue trying combinations until the correct one is found.

Like this:

```text
0000 (wrong)

0001 (wrong)

0002 (wrong)

.

.

.

7680 (correct)
```

**Device unlocked — this is where the attacker succeeds.**

So this was the idea.

For passwords, the possible combinations would be much larger because they can contain:

* Lowercase letters (`a–z`)
* Uppercase letters (`A–Z`)
* Numbers (`0–9`)
* Special characters (`@`, `#`, `$`, etc.)

The larger the password's **length and character set**, the more possibilities an attacker must potentially try.

## Common types of brute-force attacks

| Type                    | Description                                                                            |
| ----------------------- | -------------------------------------------------------------------------------------- |
| **Simple brute force**  | Tries many possible passwords systematically.                                          |
| **Dictionary attack**   | Tries words and commonly used passwords from a prepared list.                          |
| **Hybrid attack**       | Combines dictionary words with numbers or symbols, such as variations of common words. |
| **Credential stuffing** | Uses previously leaked username/password combinations against other services.          |
| **Password spraying**   | Tries one or a few common passwords against many accounts.                             |
| **Reverse brute force** | Starts with a commonly used password and tries it against many usernames/accounts.     |

> **Note:** Dictionary attacks, hybrid attacks, password spraying, and credential stuffing are often discussed alongside brute-force attacks, but they are not all technically the same as a pure brute-force attack.

## Prevention

* Implementing rate limits and account lockouts
* Turning on MFA (Multi-Factor Authentication)
* Using CAPTCHA or bot detection
* Monitoring and setting up alerts
* Using long, strong, and complex passwords
* Preventing password reuse

## PRACTICAL

### Brute-forcing using Hydra

**Hydra** is a brute-force online password-cracking program and a tool used to test login credentials against various network services.

Solved a TryHackMe room named **HYDRA** and documented it here:

**REPO LINK** : https://github.com/JUN41DS2709/Tryhackme-writeups/tree/main/Modules%20and%20learning%20path/HYDRA 

---

## My Understanding

The basic idea of a brute-force attack is to repeatedly try possible credentials or keys until the correct one is found.

For a small number of possibilities, such as a 4-digit PIN, there are only **10,000 possible combinations** (`0000`–`9999`).

For passwords, the number of possible combinations increases greatly as the **password length** and **character set** increase.

Because of this, attackers may use different approaches such as dictionary attacks, hybrid attacks, password spraying, or credential stuffing instead of trying every possible combination.

Defensive measures such as **rate limiting, account lockouts, MFA, CAPTCHA/bot detection, monitoring, and strong unique passwords** can make these attacks much harder or less effective.
