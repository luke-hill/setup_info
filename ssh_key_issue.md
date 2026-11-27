Something went wrong with my SSH key

After a bunch of fixes aided by ChatGPT we have the following synopsis

GitHub SSH troubleshooting – Quick reference

```
Problem: git push failed with:
git@github.com: Permission denied (publickey).

1. Restart the SSH agent
eval "$(ssh-agent -s)"

2. Clear existing SSH identities
ssh-add -D

3. Reload your SSH key
ssh-add ~/.ssh/id_ed25519

4. Test GitHub authentication
ssh -T git@github.com

Expected response:
Hi luke-hill! You've successfully authenticated,
but GitHub does not provide shell access.

5. Check repository connectivity
git ls-remote origin

If successful, you'll see commit hashes and branch references.

6. Push your branch
git push -u origin refactor/ruby_version_Switch
```

> NB: We restored access after clearing and reloading the SSH agent. The exact underlying cause
> wasn't conclusively established, but this is the recovery procedure worth keeping handy.
