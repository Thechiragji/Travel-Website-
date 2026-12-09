# Security rollout

The checked-in Firestore and Storage rules enforce user ownership for financial documents and limit cross-user access to trusted admin roles. Accountants may only access their own records under this conservative default. If business requirements call for delegated access, implement explicit tenant membership rather than granting global access.

Before deploying:
1. Verify the intended Firebase project and back up its existing rules.
2. Migrate each financial document to a verified userId owner, using a trusted backend; never infer ownership from untrusted input. Documents without userId are inaccessible to ordinary users until migrated.
3. Update client queries to filter by userId; Firestore rules are not filters.
4. Use the Firebase Emulator Suite to verify denied cross-user reads/writes, denied owner changes, authorized owner access, authorized admin access and Storage upload size limits (25 MiB).
5. Review and merge any legitimate production rules for other paths. Deploy only to the verified project after tests.

These files are committed source configuration, not evidence that live Firebase rules have been deployed.
