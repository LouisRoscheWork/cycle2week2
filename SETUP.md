# 🚀 Setup Guide - Kairos Chemistry Forms

This guide walks you through setting up the development environment for the first time.

## Prerequisites

- Node.js (v16+)
- Google account with Apps Script access
- Git
- Text editor (VS Code recommended)

## Step 1: Clone Repository

```bash
git clone <your-repo-url>
cd kairos-chemistry-forms
```

## Step 2: Install Dependencies

```bash
npm install
```

This installs:
- `@google/clasp` - Apps Script CLI tool
- `eslint` - Code linting (optional)

## Step 3: Authenticate with Google

```bash
npx clasp login
```

This opens a browser window. Select your Google account and authorize.

## Step 4: Create Apps Script Project

**Option A: Create New Project**
```bash
npx clasp create --title "Kairos Chemistry Forms" --type standalone
```

This creates `.clasp.json` with your project's script ID.

**Option B: Link to Existing Project**
```bash
npx clasp clone <SCRIPT_ID>
```

Get SCRIPT_ID from the URL of your Apps Script project:
`https://script.google.com/d/<SCRIPT_ID>/edit`

## Step 5: Configure for Your School

Edit `src/Code.js`:

```javascript
// Lines 38-40
const CONFIG = {
  TEACHER_EMAIL: 'your.email@school.com',  // ⬅️ CHANGE THIS
  TEACHER_NAME: 'Your Name',                // ⬅️ CHANGE THIS
  // ... rest of config
};
```

## Step 6: Deploy to Apps Script

```bash
npm run deploy
```

Or manually:
```bash
npx clasp push
npx clasp open  # Opens in browser
```

## Step 7: Generate Forms

In the opened Apps Script editor:
1. Select `createAllForms` from function dropdown
2. Click "Run"
3. Authorize permissions when prompted
4. Check "View > Logs" for form URLs and IDs

## Step 8: Update HTML Template

```bash
# Edit templates/week2_cycle2_chemical_bonding.html
# Replace YOUR_FORM_ID_1 through YOUR_FORM_ID_5
# with IDs from Step 7
```

## Step 9: Enable Email Automation (Optional)

In Apps Script editor:
```javascript
// Run this function:
setupEmailAutomation()
```

Then manually enable quiz mode in each form:
- Open form → Settings → Quiz → "Release grade immediately"
- Responses → "Collect email addresses"

## Step 10: Test Everything

In Apps Script:
```javascript
// Run:
testEmailSystem()  // Sends test email to you
checkEmailQuota()  // Shows remaining quota
getAllFormInfo()   // Lists all form URLs
```

## Development Workflow

### Making Changes

1. **Edit locally:**
   ```bash
   # Edit files in src/
   code src/Code.js  # or your preferred editor
   ```

2. **Push changes:**
   ```bash
   npm run deploy
   ```

3. **Test in Apps Script:**
   ```bash
   npm run open  # Opens in browser
   # Run your functions and check logs
   ```

4. **Pull remote changes:**
   ```bash
   npm run pull  # Sync remote edits back to local
   ```

### Git Workflow

```bash
# Create feature branch
git checkout -b feature/my-improvement

# Make changes, then:
git add .
git commit -m "feat: description of changes"
git push origin feature/my-improvement

# Create pull request on GitHub
```

## Common Commands

```bash
# Apps Script
npm run push      # Deploy local → Apps Script
npm run pull      # Sync Apps Script → local
npm run open      # Open in browser
npm run deploy    # Push + confirmation message

# Git
git status        # Check what changed
git diff          # See changes
git log --oneline # View commit history

# Linting (optional)
npm run lint      # Check code style
```

## Troubleshooting

### "clasp: command not found"
```bash
npm install -g @google/clasp
# OR use npx:
npx clasp <command>
```

### "Script not found" error
```bash
# Your .clasp.json might be wrong
npx clasp list    # Shows your scripts
npx clasp clone <SCRIPT_ID>
```

### "Permission denied"
```bash
npx clasp login   # Re-authenticate
```

### Forms not working after push
```bash
# Check Apps Script logs:
npm run open
# View > Logs
# Look for error messages
```

### Want to start over?
```bash
# Delete .clasp.json
rm .clasp.json
# Recreate project
npx clasp create --title "New Project" --type standalone
npm run deploy
```

## File Structure Explained

```
kairos-chemistry-forms/
├── src/                    # Source code (gets pushed to Apps Script)
│   └── Code.js            # Main script
├── templates/             # HTML templates for students
│   └── *.html
├── docs/                  # Documentation
│   └── *.md
├── .clasp.json           # Apps Script config (git-ignored, you create this)
├── .gitignore            # What not to commit
├── package.json          # npm dependencies & scripts
└── README.md             # Project overview
```

## Next Steps

1. ✅ Complete this setup
2. ⬜ Run `createAllForms()` in Apps Script
3. ⬜ Update HTML with form IDs
4. ⬜ Deploy to Canvas/LMS
5. ⬜ Test with students
6. ⬜ Iterate based on data

## Resources

- [Clasp Documentation](https://github.com/google/clasp)
- [Apps Script Reference](https://developers.google.com/apps-script/reference)
- [Project Documentation](docs/README.md)

## Need Help?

- Check [docs/QUICK_START.md](docs/QUICK_START.md) for implementation help
- Review [docs/README.md](docs/README.md) for pedagogical background
- Check Apps Script execution logs for errors
- Review [docs/V2_FEATURES_GUIDE.md](docs/V2_FEATURES_GUIDE.md) for advanced features

---

**You're ready to go!** 🚀
