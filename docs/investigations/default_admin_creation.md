# Investigation: default_admin User Creation During Migration

**Task ID:** ced11d18-10d1-4262-8fd2-15c75afefdd7  
**Date:** 2026-01-22  
**Status:** Complete

## Summary

The `default_admin` user is created during Django migrations with a **hardcoded password** and uses legacy weak hashing. Due to migration ordering, existing deployments have this user with `password_force_reset=False`, meaning they are **not** required to change the password on first login.

## Files Analyzed

| File | Purpose |
|------|---------|
| `database/migrations/0005_add_admin_user.py` | Creates default_admin user |
| `database/migrations/0095_auto_20221212_1336.py` | Adds password_force_reset field (default=False) |
| `database/migrations/0096_alter_researcher_password_force_reset.py` | Changes default to True |
| `libs/utils/security_utils.py` | Password hashing utilities |
| `database/user_models_researcher.py` | Researcher model definition |
| `authentication/admin_authentication.py` | Login and password reset enforcement |

## Findings

### 1. Migration Creates default_admin with Hardcoded Password

**Location:** `database/migrations/0005_add_admin_user.py` (lines 11-33)

```python
def add_admin_user_if_not_exists(apps: StateApps, schema_editor):
    Researcher = apps.get_model('database', 'Researcher')
    
    if RUNNING_TESTS:
        return
    
    if Researcher.objects.count() == 0:
        # these algorithm and iterations values need to be hardcoded for compatibility with the old
        # [bad!] password type
        password, salt = generate_hash_and_salt("sha1", 1000, b"abcABC123!@#")
        r = Researcher(
            username="default_admin",
            admin=True,
            password=password.decode(),
            salt=salt.decode(),
            ...
        )
        r.save()
```

**Key observations:**
- Password is hardcoded: `abcABC123!@#`
- Uses SHA1 with only 1,000 iterations (code comment calls this "[bad!]")
- Only runs if no Researchers exist (`count() == 0`)
- Skipped during tests (`RUNNING_TESTS` check)

### 2. Password Hashing: Legacy vs Modern

| Aspect | Migration 0005 (Legacy) | Current Model |
|--------|------------------------|---------------|
| Algorithm | SHA1 | SHA256 |
| Iterations | 1,000 | 310,000 |
| Security | Weak (easily brute-forced) | Strong (2022 NIST recommendation) |

**Note:** The `validate_password()` method in `AbstractPasswordUser` (lines 47-60) auto-upgrades password hashes when users log in successfully, so the hash will be upgraded on first login.

### 3. Password Force Reset - Migration Ordering Issue

**Critical Finding:** The `password_force_reset` field was added AFTER migration 0005:

| Migration | Action | Effect on default_admin |
|-----------|--------|------------------------|
| 0005 (2018) | Creates default_admin | No password_force_reset field exists |
| 0095 (2022) | Adds password_force_reset with default=False | default_admin gets False |
| 0096 (2022) | Changes default to True | Only affects NEW users |

**Result:** Existing `default_admin` users have `password_force_reset=False` and are **not** forced to change their hardcoded password on first login.

### 4. No Environment Variable Configuration

Searched `config/` directory for admin password settings. **None exist.**

There is no mechanism to:
- Set the initial admin password via environment variable
- Override the hardcoded password at deployment time
- Configure a random password generation

## Security Implications

### High Risk
1. **Publicly known password**: Anyone with access to the codebase knows `abcABC123!@#`
2. **No forced reset for existing deployments**: Users created before December 2022 may not be prompted to change password
3. **Weak legacy hashing**: SHA1/1000 iterations is trivially brute-forceable on modern hardware

### Mitigating Factors
1. Password hash auto-upgrades on successful login
2. New deployments (fresh database) will have modern hashing after first login
3. `REQUIRE_SITE_ADMIN_MFA` setting can enforce MFA for site admins

## Recommendations

### Immediate Actions
1. **Document the default password** prominently in deployment guides
2. **Advise all deployments** to change default_admin password immediately after setup
3. **Consider a data migration** to set `password_force_reset=True` for default_admin specifically

### Long-term Improvements
1. **Add environment variable support** for initial admin password (e.g., `INITIAL_ADMIN_PASSWORD`)
2. **Generate random password** if no env var is set, display in migration output
3. **Force password reset** on first login regardless of migration ordering
4. **Deprecation warning** in logs if default_admin still has default password

### Example Implementation (Environment Variable)

```python
# In migration or settings
import os
INITIAL_ADMIN_PASSWORD = os.environ.get('INITIAL_ADMIN_PASSWORD', None)

def add_admin_user_if_not_exists(apps, schema_editor):
    if INITIAL_ADMIN_PASSWORD:
        password_bytes = INITIAL_ADMIN_PASSWORD.encode()
    else:
        # Generate random password and print it
        password_bytes = generate_random_bytestring(20)
        print(f"Generated admin password: {password_bytes.decode()}")
    
    password, salt = generate_hash_and_salt("sha256", 310000, password_bytes)
    ...
```

## Appendix: Password Reset Enforcement Flow

The password reset is enforced in `authentication/admin_authentication.py` (lines 419-424):

```python
def determine_any_redirects(request: ResearcherRequest) -> HttpResponseRedirect | None:
    researcher = request.session_researcher
    ...
    if researcher.password_force_reset:
        messages.error(request, PASSWORD_RESET_FORCED)
        return redirect(easy_url("manage_researcher_endpoints.self_manage_credentials_page"))
```

This runs on every authenticated page load, effectively blocking access until password is changed.
