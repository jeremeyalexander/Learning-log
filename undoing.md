# Undoing Mistakes

• git restore <file> throws away edits you haven't committed yet. The file goes back to its last commit.

• git commit --amend -m "New message" rewrites the message of your last commit. Only do this before pushing.

• git revert <commit-id> makes a new commit that undoes an old one. It's safe even after pushing, because it adds to history instead of erasing it.