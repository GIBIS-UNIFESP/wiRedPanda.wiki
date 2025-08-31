# Git Guide for wiRedPanda Contributors

This guide covers essential Git workflows and advanced techniques for contributing to wiRedPanda. Whether you're new to Git or looking to refine your skills, this guide will help you contribute effectively.

## Table of Contents

- [Why Git Matters](#why-git-matters-for-wiredpanda-contributors)
- [Quick Start](#quick-start)
- [Basic Git Workflow](#basic-git-workflow)
- [Git Flow Workflow](#git-flow-workflow)
- [Interactive Rebase](#interactive-rebase)
- [Git Bisect](#git-bisect)
- [Advanced Git Techniques](#advanced-git-techniques)
- [Best Practices](#best-practices)
- [Troubleshooting](#troubleshooting)
- [Git Configuration](#git-configuration)
- [Resources](#resources)
- [Next Steps](#next-steps)

## Why Git Matters for wiRedPanda Contributors

Git skills enable you to:

- **🤝 Collaborate effectively** with other contributors worldwide
- **📝 Track changes** and maintain clean development history  
- **🔄 Contribute safely** without breaking existing functionality
- **🎯 Focus on your contribution** while others work simultaneously

*Master these workflows once, and you'll be ready to contribute to any open-source project!*

## Quick Start

- 🆕 **New to Git?** → Start with [Basic Git Workflow](#basic-git-workflow)
- 🔀 **Ready to contribute?** → Learn about [Git Flow](#git-flow-workflow)
- 🔧 **Need to clean up commits?** → Check [Interactive Rebase](#interactive-rebase)
- 🐛 **Hunting bugs?** → Use [Git Bisect](#git-bisect)

## Basic Git Workflow

### Initial Setup

1. **Clone the repository**:

   ```bash
   git clone https://github.com/GIBIS-UNIFESP/wiRedPanda.git
   cd wiRedPanda
   ```

2. **Configure your identity**:

   ```bash
   git config --global user.name "Your Name"
   git config --global user.email "your.email@example.com"
   ```

3. **Set up upstream** (for forks):

   ```bash
   git remote add upstream https://github.com/GIBIS-UNIFESP/wiRedPanda.git
   ```

### Daily Git Commands

```bash
# Check status
git status

# Add changes
git add .                    # Add all changes
git add specific-file.cpp    # Add specific file

# Commit changes
git commit -m "Your descriptive message"

# Push changes
git push origin your-branch-name

# Pull latest changes
git pull upstream master
```

## Git Flow Workflow

wiRedPanda uses a **Git Flow** branching model for organized development.

### Branch Types

- **`master`**: Production-ready code, stable releases
- **`develop`**: Integration branch for features, latest development
- **`feature/*`**: New features or enhancements
- **`hotfix/*`**: Critical bug fixes for production
- **`release/*`**: Preparing new releases

### Feature Development Workflow

1. **Start from develop**:

   ```bash
   git checkout develop
   git pull upstream develop
   ```

2. **Create feature branch**:

   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Work on your feature**:

   ```bash
   # Make changes
   git add .
   git commit -m "Add new logic gate implementation"
   
   # Continue development
   git add .
   git commit -m "Add unit tests for new gate"
   ```

4. **Keep up with develop** (periodically):

   ```bash
   git fetch upstream
   git rebase upstream/develop
   ```

5. **Push and create Pull Request**:

   ```bash
   git push origin feature/your-feature-name
   # Create PR on GitHub: feature/your-feature-name → develop
   ```

### Hotfix Workflow

For critical bugs that need immediate fixes:

1. **Create hotfix from master**:

   ```bash
   git checkout master
   git pull upstream master
   git checkout -b hotfix/critical-bug-fix
   ```

2. **Fix the issue**:

   ```bash
   git add .
   git commit -m "Fix critical memory leak in simulation"
   ```

3. **Create PR to master**:

   ```bash
   git push origin hotfix/critical-bug-fix
   # Create PR: hotfix/critical-bug-fix → master
   ```

## Interactive Rebase

Interactive rebase lets you clean up commit history before merging. Use it to:

- **Squash** multiple commits into one
- **Reorder** commits logically
- **Edit** commit messages
- **Split** large commits

### Basic Interactive Rebase

```bash
# Rebase last 3 commits
git rebase -i HEAD~3

# Rebase since branching from develop
git rebase -i develop
```

### Rebase Commands

When the interactive editor opens, you'll see:

```text
pick a1b2c3d Add new feature
pick b2c3d4e Fix typo
pick c3d4e5f Add documentation

# Commands:
# p, pick = use commit
# r, reword = use commit, but edit the commit message
# e, edit = use commit, but stop for amending
# s, squash = use commit, but meld into previous commit
# f, fixup = like "squash", but discard this commit's log message
# d, drop = remove commit
```

### Common Rebase Scenarios

#### Squash Commits

```text
pick a1b2c3d Add new feature
s b2c3d4e Fix typo          # Squash this into previous
s c3d4e5f Add documentation # Squash this into first
```

#### Reorder Commits

```text
pick c3d4e5f Add documentation  # Move this first
pick a1b2c3d Add new feature     # Then this
pick b2c3d4e Fix typo            # Then this
```

#### Edit Commit Message

```text
r a1b2c3d Add new feature       # Will prompt for new message
pick b2c3d4e Fix typo
pick c3d4e5f Add documentation
```

### Resolving Rebase Conflicts

```bash
# If conflicts occur during rebase
git status                    # See conflicted files
# Edit files to resolve conflicts
git add resolved-file.cpp
git rebase --continue

# If you want to abort the rebase
git rebase --abort
```

## Git Bisect

Git bisect helps you find the commit that introduced a bug using binary search.

### Basic Bisect Workflow

1. **Start bisect**:

   ```bash
   git bisect start
   ```

2. **Mark known good and bad commits**:

   ```bash
   git bisect bad                    # Current commit is bad
   git bisect good v2.1.0           # This tag/commit was good
   ```

3. **Test each commit Git suggests**:

   ```bash
   # Git checks out a commit in the middle
   # Test your application
   # If bug is present:
   git bisect bad
   # If bug is not present:
   git bisect good
   ```

4. **Git finds the problematic commit**:

   ```text
   a1b2c3d4e5f is the first bad commit
   commit a1b2c3d4e5f
   Author: Developer <dev@example.com>
   Date: Mon Jan 15 14:30:22 2024 +0000
   
   Add new simulation feature
   ```

5. **End bisect session**:

   ```bash
   git bisect reset
   ```

### Automated Bisect

For reproducible tests, you can automate bisect:

```bash
git bisect start HEAD v2.1.0
git bisect run ./test-script.sh
```

Your test script should:

- Exit with 0 if commit is good
- Exit with 1-127 (except 125) if commit is bad  
- Exit with 125 to skip a commit

Example test script (`test-script.sh`):

```bash
#!/bin/bash
cmake -B build -G Ninja
cmake --build build
if [ $? -ne 0 ]; then
    exit 125  # Skip if it doesn't compile
fi

# Run your specific test
./wiRedPanda --test-feature
if [ $? -eq 0 ]; then
    exit 0    # Good commit
else
    exit 1    # Bad commit
fi
```

## Advanced Git Techniques

### Cherry-Pick Commits

Apply specific commits from other branches:

```bash
# Apply single commit
git cherry-pick a1b2c3d

# Apply multiple commits
git cherry-pick a1b2c3d..b2c3d4e

# Cherry-pick with conflicts
git cherry-pick a1b2c3d
# Resolve conflicts
git add resolved-files
git cherry-pick --continue
```

### Stash Changes

Temporarily save changes without committing:

```bash
# Stash current changes
git stash

# Stash with description
git stash push -m "Work in progress on new feature"

# List stashes
git stash list

# Apply most recent stash
git stash pop

# Apply specific stash
git stash apply stash@{2}

# Drop a specific stash
git stash drop stash@{1}
```

### Reset and Revert

#### Git Reset (rewrites history - use carefully)

```bash
# Soft reset - keep changes staged
git reset --soft HEAD~1

# Mixed reset - keep changes unstaged (default)
git reset HEAD~1

# Hard reset - discard all changes
git reset --hard HEAD~1
```

#### Git Revert (safe for shared branches)

```bash
# Revert single commit
git revert a1b2c3d

# Revert merge commit
git revert -m 1 merge-commit-hash
```

## Best Practices

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) format:

```text
type(scope): description

[optional body]

[optional footer(s)]
```

**Examples:**

```text
feat(simulation): add iterative convergence for feedback loops
fix(ui): resolve memory leak in graphics rendering
docs(wiki): update installation guide for Qt6
test(logic): add unit tests for AND gate behavior
```

**Types:**

- `feat`: New features
- `fix`: Bug fixes  
- `docs`: Documentation changes
- `test`: Adding/updating tests
- `refactor`: Code refactoring
- `style`: Code formatting
- `ci`: CI/CD changes

### Branch Naming

```text
feature/description-of-feature
hotfix/critical-bug-description  
release/v2.2.0
docs/update-installation-guide
```

### Before Pushing

1. **Review your changes**:

   ```bash
   git diff --cached
   ```

2. **Run tests** (if available):

   ```bash
   # Build and test
   cmake -B build -G Ninja
   cmake --build build
   ./build/wiredpanda-test  # Linux/macOS
   .\build\wiredpanda-test.exe  # Windows
   ```

3. **Check commit history**:

   ```bash
   git log --oneline -5
   ```

## Troubleshooting

### Common Issues

#### "Detached HEAD" State

```bash
# Create branch from current state
git checkout -b rescue-branch

# Or return to previous branch
git checkout master
```

#### Accidentally Committed to Wrong Branch

```bash
# Reset current branch (loses commit)
git reset --hard HEAD~1

# Switch to correct branch and cherry-pick
git checkout correct-branch
git cherry-pick a1b2c3d  # Use the commit hash
```

#### Merge Conflicts

```bash
# See conflicted files
git status

# Edit files to resolve conflicts
# Look for <<<<<<< ======= >>>>>>> markers

# Mark as resolved
git add resolved-file.cpp

# Complete merge
git commit
```

### Recovery Commands

```bash
# Find lost commits
git reflog

# Recover lost commit
git checkout a1b2c3d

# Show what would be deleted (dry run)
git clean -n

# Actually clean untracked files
git clean -f
```

## Git Configuration

### Useful Global Settings

```bash
# Better diff algorithm
git config --global diff.algorithm histogram

# Auto-correct typos
git config --global help.autocorrect 1

# Colorful output
git config --global color.ui auto

# Default branch name
git config --global init.defaultBranch main

# Rebase by default on pull
git config --global pull.rebase true

# Auto-prune deleted remote branches
git config --global remote.origin.prune true
```

### Aliases for Common Commands

```bash
git config --global alias.st status
git config --global alias.co checkout  
git config --global alias.br branch
git config --global alias.ci commit
git config --global alias.unstage 'reset HEAD --'
git config --global alias.last 'log -1 HEAD'
git config --global alias.visual '!gitk'
git config --global alias.lg 'log --oneline --graph --decorate --all'
```

## Resources

- 📖 **Official Git Documentation**: [git-scm.com](https://git-scm.com/doc)
- 🎓 **Interactive Git Tutorial**: [learngitbranching.js.org](https://learngitbranching.js.org/)  
- 🔧 **Git Flow Tutorial**: [atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
- 🆘 **Oh Shit, Git!**: [ohshitgit.com](https://ohshitgit.com/) - Recovery from common mistakes
- 📋 **Git Cheat Sheet**: [education.github.com/git-cheat-sheet](https://education.github.com/git-cheat-sheet-education.pdf)

## Next Steps

You're now equipped with powerful Git skills for contributing to wiRedPanda! 🎉

### 🚀 **Start Contributing**

- 👨‍💻 **Set up development environment** → [Development Setup](How-to-setup-environment.md)
- 🌍 **Quick start: Help with translations** → [Translation Guide](How-to-translate.md)
- 🔧 **Advanced: Create custom elements** → [Element Creation Guide](How-to-create-a-new-logic-element.md)

### 📚 **Deepen Your Understanding**

- 🔬 **Learn how wiRedPanda works internally** → [Simulation Guide](Simulation.md)
- 🏠 **Explore all contribution opportunities** → [Home](Home.md)

### 🤝 **Join the Community**

- 💬 **Ask questions**: [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)
- 🐛 **Report issues**: [GitHub Issues](https://github.com/GIBIS-UNIFESP/wiRedPanda/issues)
- ⭐ **Star the project**: [GitHub Repository](https://github.com/GIBIS-UNIFESP/wiRedPanda)

### 🆘 **Need Git Help?**

- 🔗 **Official Git Documentation**: [git-scm.com](https://git-scm.com/doc)
- 🆘 **Recovery from mistakes**: [ohshitgit.com](https://ohshitgit.com/)
- 💭 **Ask the community**: [GitHub Discussions](https://github.com/GIBIS-UNIFESP/wiRedPanda/discussions)

---

**Remember**: Git is a powerful tool—with great power comes great responsibility. Always create backups of important work and don't hesitate to ask for help when dealing with complex Git situations! 🛡️

**You're ready to collaborate and contribute effectively!** Welcome to the wiRedPanda development community! 🙏

---

*Made with ❤️ by the wiRedPanda Community*  
*Licensed under GPL-3.0 | © 2025 GIBIS-UNIFESP*
