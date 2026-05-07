# Digital Music Store

A full-featured web application for purchasing and streaming digital music content.

## Project Overview

The Digital Music Store website enables users to browse, purchase, and download digital music content including singles and albums. The application follows a complete Git Flow workflow with proper version control, branching strategies, and release management.

## Features

- **User Authentication**: Sign-in and sign-up pages for user account management
- **Product Catalog**: Browse music by genres and product categories
- **Product Details**: View detailed information about albums and singles with tracklists and previews
- **Reviews System**: Read and submit reviews for music products
- **Checkout System**: Secure purchase flow for digital music items
- **User Library**: Access purchased items and download tracks
- **Order History**: Track all previous purchases and transactions

## Project Structure

```
Digital Music Store/
├── css/                      # Stylesheets for all pages
│   ├── checkout.css
│   ├── home.css
│   ├── library.css
│   ├── order-history.css
│   ├── product-categories.css
│   ├── product-details.css
│   ├── reviews.css
│   ├── signin.css
│   └── signup.css
├── pages/                    # HTML pages for website
│   ├── checkout.html
│   ├── home.html
│   ├── library.html
│   ├── order-history.html
│   ├── product-categories.html
│   ├── product-details.html
│   ├── reviews.html
│   ├── signin.html
│   └── signup.html
├── assets/                   # Images, fonts, and media files
├── js/                       # JavaScript functionality
├── .gitignore               # Git ignore rules
└── README.md                # This file
```

## Git Flow Workflow

This project follows the Git Flow branching model with the following structure:

### Main Branches

- **main**: Production-ready code. Only receives merges from release branches and hotfix branches.
- **develop**: Integration branch for features. This is the base for all feature development.

### Supporting Branches

- **feature/\***: Feature branches created from `develop` for new functionality
  - Example: `feature/signin`, `feature/product-details`, `feature/checkout`
- **release/\***: Release branches created from `develop` for version preparation
  - Example: `release/v1.0`
- **bugfix/\***: Bug fix branches created from `release/\*` for fixing issues during release testing
  - Example: `bugfix/forgot-password`
- **hotfix/\***: Hotfix branches created from `main` for critical production issues
  - Example: `hotfix/broken-link`

## Development Workflow

### Creating a Feature

```bash
git checkout develop
git checkout -b feature/feature-name
# Make changes
git add .
git commit -m "feat: Description of the feature"
git push origin feature/feature-name
```

### Merging into Develop

**Standard Merge** (preserves full history):

```bash
git checkout develop
git merge --no-ff feature/feature-name -m "feat: Merge feature/feature-name into develop"
```

**Squash Merge** (single commit):

```bash
git checkout develop
git merge --squash feature/feature-name
git commit -m "feat: Feature description"
```

### Creating a Release

```bash
git checkout develop
git checkout -b release/v1.x
# Make version updates and final fixes
git checkout main
git merge --no-ff release/v1.x -m "Release v1.x"
git tag -a v1.x -m "Release version 1.x"
```

### Hotfix for Production

```bash
git checkout main
git checkout -b hotfix/fix-name
# Fix the issue
git checkout main
git merge --no-ff hotfix/fix-name -m "hotfix: Description"
git checkout develop
git merge --no-ff hotfix/fix-name -m "hotfix: Sync with main"
```

## Configuration

### Repository Configuration

User identity is configured at the repository level:

```bash
git config --local user.name "fa23-bcs-155"
git config --local user.email "fa23-bcs-155@cuilahore.edu.pk"
```

### Git Ignore

The following directories are ignored:

- `/bin/` - Binary files and executables
- `/modules/` - External modules and dependencies

## Commit Message Convention

Commit messages follow a clear, descriptive format:

- `feat:` - New feature or functionality
- `bugfix:` - Bug fixes during release testing
- `hotfix:` - Critical production fixes
- `refactor:` - Code restructuring without changing functionality
- `chore:` - Administrative tasks (e.g., adding .gitkeep files)

Example: `feat: Add checkout page with payment processing`

## Release History

### Version 1.0

- Initial release with all core features implemented
- Sign-in/Sign-up authentication
- Product catalog and browsing
- Checkout and purchase flow
- User library and order history
- Hotfix applied for broken forgot password link

## Getting Started

1. Clone the repository
2. Verify Git configuration: `git config --local --list`
3. Check available branches: `git branch -a`
4. Switch to desired branch: `git switch branch-name`
5. Install dependencies (if applicable)
6. Start development or testing

## Support

For issues or questions about the Git Flow setup, refer to the commit history:

```bash
git log --graph --oneline --decorate --all
```

## License

This project is part of the DevOps Lab Assignment for COMSATS University Islamabad.

---

**Last Updated**: May 7, 2026  
**Repository Configuration**: Local only (fa23-bcs-155)
