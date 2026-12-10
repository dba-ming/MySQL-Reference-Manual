# 12.2 Loadable Function Reference

> Chapter: Chapter 12 Functions and Operators | Source PDF pages: 1900–1900

## 12.2 Loadable Function Reference

The following table lists each function that is loadable at runtime and provides a short description of each
one. For a table listing built-in functions and operators, see Section 12.1, “Built-In Function and Operator
Reference”
For general information about loadable functions, see Section 5.6, “MySQL Server Loadable Functions”.
Table 12.2 Loadable Functions
Name
Description
asymmetric_decrypt()
Decrypt ciphertext using private or public key
asymmetric_derive()
Derive symmetric key from asymmetric keys
asymmetric_encrypt()
Encrypt cleartext using private or public key
asymmetric_sign()
Generate signature from digest
asymmetric_verify()
Verify that signature matches digest
audit_log_encryption_password_get()
Fetch audit log encryption password
audit_log_encryption_password_set()
Set audit log encryption password
audit_log_filter_flush()
Flush audit log filter tables
audit_log_filter_remove_filter()
Remove audit log filter
audit_log_filter_remove_user()
Unassign audit log filter from user
audit_log_filter_set_filter()
Define audit log filter
audit_log_filter_set_user()
Assign audit log filter to user
audit_log_read()
Return audit log records
audit_log_read_bookmark()
Bookmark for most recent audit log event
create_asymmetric_priv_key()
Create private key
create_asymmetric_pub_key()
Create public key
create_dh_parameters()
Generate shared DH secret
create_digest()
Generate digest from string
flush_rewrite_rules()
Load rewrite_rules table into Rewriter cache
gen_blacklist()
Perform dictionary term replacement
gen_dictionary_drop()
Remove dictionary from registry
gen_dictionary_load()
Load dictionary into registry
gen_dictionary()
Return random term from dictionary
gen_range()
Generate random number within range
gen_rnd_email()
Generate random email address
gen_rnd_pan()
Generate random payment card Primary Account
Number
gen_rnd_ssn()
Generate random US Social Security Number
gen_rnd_us_phone()
Generate random US phone number
keyring_aws_rotate_cmk()
Rotate AWS customer master key
keyring_aws_rotate_keys()
Rotate keys in keyring_aws storage file
