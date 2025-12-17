# CA25 MyCPU Backup Repository

This repository serves as a backup for the Computer Architecture 2025 (CA25) - MyCPU project.

## Purpose

This backup repository is designed to:
- Preserve important project files and milestones
- Maintain version history of the CPU design
- Provide disaster recovery capabilities
- Archive project documentation and design decisions

## Repository Structure

```
ca25-mycpu-backup/
├── docs/           # Documentation backups
├── src/            # Source code backups
├── tests/          # Test files backups
├── hardware/       # Hardware design files backups
└── README.md       # This file
```

## Usage

### Creating a Backup

1. Copy your project files to the appropriate directory
2. Commit changes with descriptive messages:
   ```bash
   git add .
   git commit -m "Backup: [milestone/feature name] - [date]"
   git push origin main
   ```

### Restoring from Backup

1. Clone this repository:
   ```bash
   git clone https://github.com/dorobouharu133/ca25-mycpu-backup.git
   ```
2. Navigate to the desired backup version using git tags or commit history
3. Copy files back to your working directory

## Backup Best Practices

- **Regular Backups**: Create backups at key milestones and before major changes
- **Descriptive Commits**: Use clear commit messages indicating what was backed up
- **Tag Releases**: Tag important milestones (e.g., `v1.0-basic-cpu`, `v2.0-pipelined`)
- **Document Changes**: Update relevant README files when adding new content

## Project Information

- **Course**: Computer Architecture 2025
- **Project**: MyCPU Design
- **Owner**: dorobouharu133

## Notes

This is a backup repository. For active development, refer to the main project repository.