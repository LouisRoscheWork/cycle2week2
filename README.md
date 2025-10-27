# Kairos Academies - Chemistry Forms Automation

**Automated Google Forms generation for NGSS-aligned chemistry lessons**

## 🎯 Overview

This repository contains automated tools for creating self-grading Google Forms with instant feedback for middle school chemistry lessons. Designed for async, student-paced learning with minimal teacher intervention.

**Key Stats:**
- ⚡ 5 auto-generated forms (90 points total)
- 🤖 Instant auto-grading with personalized feedback
- 📊 Automated response sheet linking
- ⏱️ 12-minute setup → 15+ hours saved per cycle
- 🎓 NGSS MS-PS1 aligned

## 📁 Repository Structure

```
kairos-chemistry-forms/
├── src/
│   └── Code.js                          # Main Apps Script (form generator)
├── templates/
│   └── week2_cycle2_chemical_bonding.html  # Student-facing lesson
├── docs/
│   ├── README.md                        # Full implementation guide
│   ├── QUICK_START.md                   # 5-minute setup guide
│   ├── IMPLEMENTATION_CHECKLIST.md      # Step-by-step walkthrough
│   ├── V2_FEATURES_GUIDE.md            # Advanced features documentation
│   ├── PACKAGE_MANIFEST.md             # Complete package overview
│   └── AUDIT_SUMMARY.md                # Change log & quality report
├── tests/
│   └── (test files - coming soon)
├── .gitignore
├── .clasp.json                          # Apps Script deployment config (git-ignored)
└── README.md                            # This file
```

## 🚀 Quick Start

### Option 1: Manual Deployment (Fastest)

1. **Deploy Forms:**
   ```bash
   # Copy src/Code.js to script.google.com
   # Run: createAllForms()
   # Copy form IDs from execution log
   ```

2. **Update Template:**
   ```bash
   # Edit templates/week2_cycle2_chemical_bonding.html
   # Replace YOUR_FORM_ID_1 through YOUR_FORM_ID_5
   # Upload to Canvas/LMS
   ```

3. **Configure Forms:**
   ```bash
   # For each form:
   # Settings → Quiz → "Release grade immediately"
   # Responses → "Collect email addresses"
   ```

**Time:** ~12 minutes

### Option 2: Clasp Deployment (Recommended for Dev)

1. **Install Clasp:**
   ```bash
   npm install -g @google/clasp
   clasp login
   ```

2. **Create Apps Script Project:**
   ```bash
   clasp create --title "Kairos Chemistry Forms" --type standalone
   # This creates .clasp.json (git-ignored)
   ```

3. **Deploy:**
   ```bash
   clasp push
   clasp open  # Opens in Apps Script editor
   # Run: createAllForms()
   ```

4. **Pull Changes:**
   ```bash
   clasp pull  # Sync remote changes back to local
   ```

## 🧪 What It Creates

### Forms Generated:
1. **Hook** (10 pts) - Pre-assessment with confidence scale
2. **Station 1: Ionic Bonding** (20 pts) - Electron transfer, PhET simulation
3. **Station 2: Covalent Bonding** (20 pts) - Electron sharing, molecular shapes
4. **Station 3: Comparison** (20 pts) - Application & prediction tasks
5. **Exit Ticket** (20 pts) - Branching paths (draw/write/say)

### Features:
- ✅ Auto-grading with rubrics
- ✅ Instant feedback in-browser
- ✅ File upload support
- ✅ Regex validation for chemical formulas
- ✅ Response length requirements
- ✅ Branching logic (UDL-compliant)
- ✅ Automated response sheets

## 🔧 Configuration

### Before First Run:

Edit `src/Code.js` lines 38-40:
```javascript
const CONFIG = {
  TEACHER_EMAIL: 'louis.rosche@kairosacademies.org',  // Change this
  TEACHER_NAME: 'Mr. Rosche',                          // Change this
  // ...
};
```

### Optional Settings:
```javascript
THRESHOLDS: {
  EXCELLENT: 0.90,   // Adjust score thresholds
  GOOD: 0.80,
  PASSING: 0.70
},

EMAIL: {
  SEND_DAILY_DIGEST: true,
  DIGEST_HOUR: 16,   // 4 PM
}
```

## 📚 Documentation

- **[QUICK_START.md](docs/QUICK_START.md)** - Get running in 5 minutes
- **[IMPLEMENTATION_CHECKLIST.md](docs/IMPLEMENTATION_CHECKLIST.md)** - Printable step-by-step guide
- **[README.md](docs/README.md)** - Full pedagogical background & research basis
- **[V2_FEATURES_GUIDE.md](docs/V2_FEATURES_GUIDE.md)** - Advanced features explained
- **[PACKAGE_MANIFEST.md](docs/PACKAGE_MANIFEST.md)** - Complete package overview
- **[AUDIT_SUMMARY.md](docs/AUDIT_SUMMARY.md)** - Quality assurance report

## 🎓 Pedagogical Foundation

Based on:
- NGSS MS-PS1 (Structure and Properties of Matter)
- Cognitive Load Theory (Sweller et al., 2011)
- Worked Examples → Problem Solving progression
- Universal Design for Learning (UDL)
- Spaced retrieval & testing effect

**Student autonomy:** Self-paced, fully async, materials teach content
**Teacher role:** Facilitator, behavior manager, individual support

## 🛠️ Development Workflow

### Making Changes:

1. **Edit locally** in your IDE
2. **Test syntax:**
   ```bash
   # Apps Script is JavaScript-ish, standard JS linters work mostly
   eslint src/Code.js --no-eslintrc
   ```
3. **Deploy:**
   ```bash
   clasp push
   ```
4. **Test in Apps Script:**
   - Open with `clasp open`
   - Run functions
   - Check execution logs
5. **Commit:**
   ```bash
   git add .
   git commit -m "feat: description of changes"
   git push origin main
   ```

### Testing:
```bash
# In Apps Script after clasp push:
# Run: testEmailSystem()
# Run: checkEmailQuota()
# Run: getAllFormInfo()
```

## 🤝 Contributing

This is a living project for Kairos Academies. Improvements welcome:

1. Fork this repo
2. Create feature branch: `git checkout -b feature/amazing-feature`
3. Make changes
4. Test thoroughly in Apps Script
5. Commit: `git commit -m 'feat: Add amazing feature'`
6. Push: `git push origin feature/amazing-feature`
7. Open Pull Request

## 📊 Project Stats

- **Lines of Code:** ~1,440 (Apps Script) + ~600 (HTML)
- **Functions:** 26 automated functions
- **Forms Generated:** 5 per run
- **Time Saved:** 15+ hours per cycle
- **Used By:** Grade 7 & 8 Science, Kairos Academies St. Louis

## 🐛 Known Issues & Limitations

1. **Manual settings required:** Google Forms API doesn't allow programmatic "Release grade immediately" - must enable manually
2. **Email automation:** Basic confirmation works; advanced personalized emails require additional setup (see V2_FEATURES_GUIDE.md)
3. **PhET access:** Requires network access to phet.colorado.edu
4. **File uploads:** Requires Google account sign-in

## 📝 License

Educational use by Kairos Academies and affiliated educators. Not for commercial resale.

**Attribution:** Louis Rosche, Kairos Academies (2025)

## 🔗 Links

- [Google Apps Script](https://script.google.com)
- [PhET Simulations](https://phet.colorado.edu)
- [NGSS Standards](https://www.nextgenscience.org)
- [Clasp Documentation](https://github.com/google/clasp)

## 🎯 Next Steps

**Immediate:**
1. ✅ Set up this repo
2. ⬜ Run `createAllForms()` to deploy first version
3. ⬜ Update HTML template with form IDs
4. ⬜ Test with students

**Future Enhancements:**
- [ ] Automated testing suite
- [ ] Student progress dashboard
- [ ] Additional chemistry topic modules
- [ ] Parent notification system
- [ ] Adaptive content based on scores

---

**Built with:** Research-based pedagogy + JavaScript + Google Apps Script + Passion for student autonomy

**Last Updated:** October 2025
