# Backup Guide for CA25 MyCPU Project

This guide provides detailed instructions for backing up and restoring your MyCPU project files.

## Quick Start

### One-Time Setup

1. Clone this backup repository to your local machine:
   ```bash
   git clone https://github.com/dorobouharu133/ca25-mycpu-backup.git
   cd ca25-mycpu-backup
   ```

2. Configure git (if not already done):
   ```bash
   git config user.name "Your Name"
   git config user.email "your.email@example.com"
   ```

## Backup Procedures

### Manual Backup

1. **Copy files to backup repository**:
   ```bash
   # Copy source files
   cp -r /path/to/your/project/src/* ./src/
   
   # Copy documentation
   cp -r /path/to/your/project/docs/* ./docs/
   
   # Copy tests
   cp -r /path/to/your/project/tests/* ./tests/
   
   # Copy hardware files
   cp -r /path/to/your/project/hardware/* ./hardware/
   ```

2. **Check what will be backed up**:
   ```bash
   git status
   git diff
   ```

3. **Commit and push**:
   ```bash
   git add .
   git commit -m "Backup: [Description] - $(date +%Y-%m-%d)"
   git push origin main
   ```

### Milestone Backup

For important milestones, create a tagged backup:

```bash
# Create backup
git add .
git commit -m "Milestone: [Milestone Name]"

# Tag the milestone
git tag -a v1.0 -m "Milestone: [Description]"

# Push with tags
git push origin main --tags
```

### Automated Backup Script

Create a simple backup script (`backup.sh`):

```bash
#!/bin/bash
# Save as backup.sh in your project directory

# Configuration
BACKUP_REPO="/path/to/ca25-mycpu-backup"
PROJECT_DIR="/path/to/your/project"

# Navigate to backup repo
cd "$BACKUP_REPO"

# Pull latest changes
git pull origin main

# Copy files
cp -r "$PROJECT_DIR/src/"* ./src/ 2>/dev/null || true
cp -r "$PROJECT_DIR/docs/"* ./docs/ 2>/dev/null || true
cp -r "$PROJECT_DIR/tests/"* ./tests/ 2>/dev/null || true
cp -r "$PROJECT_DIR/hardware/"* ./hardware/ 2>/dev/null || true

# Commit and push
if [ -n "$(git status --porcelain)" ]; then
    git add .
    git commit -m "Auto-backup: $(date +%Y-%m-%d_%H-%M-%S)"
    git push origin main
    echo "Backup completed successfully!"
else
    echo "No changes to backup."
fi
```

Make it executable:
```bash
chmod +x backup.sh
```

## Restore Procedures

### Restore Latest Version

```bash
# Navigate to backup repository
cd ca25-mycpu-backup

# Pull latest changes
git pull origin main

# Copy files back to project
cp -r ./src/* /path/to/your/project/src/
cp -r ./docs/* /path/to/your/project/docs/
cp -r ./tests/* /path/to/your/project/tests/
cp -r ./hardware/* /path/to/your/project/hardware/
```

### Restore Specific Version

```bash
# List available versions
git log --oneline
# or
git tag

# Checkout specific version
git checkout <commit-hash>
# or
git checkout <tag-name>

# Copy files
cp -r ./src/* /path/to/your/project/src/
# ... etc

# Return to latest version
git checkout main
```

### Restore Specific File

```bash
# Restore a specific file from a commit
git show <commit-hash>:path/to/file > /path/to/restore/location

# Example:
git show abc123:src/cpu.v > /path/to/project/src/cpu.v
```

## Best Practices

### When to Backup

- **Daily**: End of each work session
- **Before major changes**: Before refactoring or implementing new features
- **After milestones**: When completing a project phase
- **Before deadlines**: Before submission or demonstration
- **After fixing bugs**: When resolving critical issues

### Commit Message Format

Use clear, descriptive commit messages:

```
Backup: [Type] - [Description]

Types:
- Daily: Regular end-of-day backup
- Milestone: Important project milestone
- Pre-change: Before major modification
- Working: Known working state
- Debug: During debugging session
```

Examples:
- `Backup: Daily - Implemented ALU module`
- `Backup: Milestone - Completed basic CPU design`
- `Backup: Pre-change - Before pipeline implementation`
- `Backup: Working - All tests passing`

### File Organization

Keep your backup organized:

- **docs/**: All documentation, design specs, reports
- **src/**: Source code (Verilog, VHDL, Assembly)
- **tests/**: Test benches, test vectors, validation scripts
- **hardware/**: Synthesis files, constraints, board configs

### Security Notes

- **Do not commit**: Passwords, API keys, or sensitive data
- **Review before commit**: Always check `git status` and `git diff`
- **Use .gitignore**: Ensure large binary files and build artifacts are excluded

## Troubleshooting

### Merge Conflicts

If you get merge conflicts:

```bash
git pull origin main
# Fix conflicts in files
git add .
git commit -m "Resolved merge conflicts"
git push origin main
```

### Large Files

For files larger than 100MB, consider using Git LFS:

```bash
git lfs install
git lfs track "*.bin"
git add .gitattributes
```

### Recovering Lost Commits

```bash
# View reflog
git reflog

# Recover specific commit
git checkout <commit-hash>
git checkout -b recovery-branch
```

## Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

## Support

For issues with this backup repository:
1. Check the troubleshooting section above
2. Review git documentation
3. Contact the project maintainer

---

**Remember**: Regular backups are your safety net. Make them a habit!
