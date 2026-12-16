# Skills Inventory

This document tracks all skills installed across the system, their source repositories, installation methods, and
current status.

## Source Directories

### 1. Hermes Built-in Skills (Primary)

**Location:** `~/.hermes/skills/`
**Source:** <https://github.com/mattpocock/skills>
**Installation:** Via `skill_manage` or automatic loading from skill bundles

These are the core skills that ship with Hermes Agent. They include:

- Marketing & Growth (ads, seo, content-strategy, etc.)
- Development (code-review, debugging, testing)
- DevOps (docker-compose, fleet management, deployment)
- Productivity (email, calendar, notes)
- Creative (image generation, writing, design)

### 2. User Skills Repository (Private)

**Location:** `~/code/isaackehle/skills-private/`
**Symlinked to:** `~/.hermes/skills/<skill-name>`
**Installation:**

```bash
# Create skill directory
mkdir -p ~/code/isaackehle/skills-private/<skill-name>
cd ~/code/isaackehle/skills-private/<skill-name>
touch SKILL.md

# Symlink to Hermes skills directory
ln -s ~/code/isaackehle/skills-private/<skill-name> ~/.hermes/skills/<skill-name>

# Commit to git
git add <skill-name>
git commit -m "feat(skill): add <skill-name>"
```

### 3. User Skills Repository (Public)

**Location:** `~/code/isaackehle/skills/`
**Symlinked to:** `~/.hermes/skills/<skill-name>`
**Installation:** Same as private, but only for skills scrubbed of personal details

---

## Installation Methods

### Method 1: Using skill_manage (Recommended)

```python
# In a Python script or via execute_code tool
from hermes_tools import write_file

skill_content = """
---
name: my-skill
version: 1.0
category: productivity
description: A useful skill for doing things
---

Skill content here...
"""

write_file("~/.hermes/skills/my-skill/SKILL.md", skill_content)
```

### Method 2: Manual Git Clone + Symlink

```bash
# Clone a skills repository
git clone https://github.com/mattpocock/skills ~/code/isaackehle/skills-private/

# Create symlinks for each skill
for dir in ~/code/isaackehle/skills-private/*/; do
    skill_name=$(basename "$dir")
    ln -sf "$dir" "~/.hermes/skills/$skill_name"
done
```

### Method 3: Using skill bundles

```bash
# Clone a skill bundle repository
git clone https://github.com/mattpocock/hermes-skill-bundle-name ~/code/isaackehle/bundles/

# Follow the bundle's installation instructions (usually in README.md)
```

---

## Tracking Commands

### List all skills currently loaded

```bash
ls -la ~/.hermes/skills/
```

### Find which repo a skill belongs to

```bash
# Check if it's a symlink (user skill) or real directory (built-in)
file -L ~/.hermes/skills/<skill-name>/SKILL.md

# Or check the realpath
readlink -f ~/.hermes/skills/<skill-name>
```

### Count skills by source

```bash
echo "Built-in skills:"
find ~/.hermes/skills/ -maxdepth 1 -type d ! -name ".*" | wc -l

echo "User private skills:"
ls -la ~/code/isaackehle/skills-private/ | grep '^l' | wc -l
```

---

## Notes

- Skills in `~/.skills/` and `~/.agents/` are NOT standard Hermes locations
- The canonical user skill location is `~/code/isaackehle/skills-private/`
- Built-in skills should not be modified; create overrides in the private repo instead
- Use `skill_view(name='skill-name')` to load a skill's content into context
