# Ansible PlayTest Framework - Presentation Setup Guide

## Quick Start for Presenters

### 1. Opening the Presentation
```bash
# Navigate to the docs directory
cd /home/viewnext/src/ANSIBLE_TOOLS/ansible-ci-tools/docs

# Open the presentation in your web browser
firefox ansible_playtest_presentation.html
# or
google-chrome ansible_playtest_presentation.html
# or
open ansible_playtest_presentation.html  # macOS
```

### 2. Navigation Controls
- **Arrow Keys:** Use ← and → arrow keys to navigate between slides
- **Mouse:** Click "Previous" and "Next" buttons at the bottom
- **Slide Counter:** Shows current slide position (top-right corner)

### 3. Demo Preparation (Optional Live Demo)
If you want to run live tests during the presentation:

```bash
# Navigate to the test project
cd /home/viewnext/src/RELEASE_MANAGER_AUTOMATION/edpc-release-manager-automation

# Ensure environment is ready
source venv/bin/activate  # if using virtual environment
pip install -r requirements-dev.txt

# Test the demo commands (run these before the presentation)
pytest tests/test_release_manager_automation.py::TestReleaseManagerAutomation::test_01_servicenow_authentication_failure -v

# Quick test to ensure everything works
pytest tests/ -v --tb=short
```

### 4. Backup Demo Screenshots
If live demo isn't possible, prepare these screenshots:
- Test execution output
- Scenario YAML file
- Mock module code
- Test results and verification output

### 5. Presentation Tips

#### For Virtual Presentations
- **Screen Sharing:** Share the entire browser window
- **Zoom Level:** Set browser to 100% or 110% for readability
- **Backup Plan:** Have speaker notes open in another window

#### For In-Person Presentations
- **Resolution:** Test on actual projector/screen beforehand
- **Font Size:** Presentation is designed for large displays
- **Backup:** Have PDF version ready as fallback

### 6. Time Management

| Section | Slides | Time | Key Message |
|---------|--------|------|-------------|
| Introduction | 1-2 | 3 min | What and why |
| Architecture | 3-6 | 8 min | How it works |
| Features | 7-11 | 10 min | Core capabilities |
| Demo | 12-13 | 5 min | Real examples |
| Wrap-up | 14-16 | 3 min | Benefits and next steps |
| Q&A | 17 | 1 min | Questions |

### 7. Key Talking Points

#### Slide 1-2: Hook the Audience
- "How many of you have struggled with testing Ansible playbooks?"
- "What if I told you we could test complex automation in 30 seconds?"

#### Slide 8-9: Technical Demonstration
- Show actual YAML and Python code
- Emphasize the simplicity and readability

#### Slide 13: Live Demo (if applicable)
```bash
# Commands to run during demo:
pytest tests/test_release_manager_automation.py::TestReleaseManagerAutomation::test_01_servicenow_authentication_failure -v

# Show the scenario file:
cat tests/test_data/scenarios/scenario01.yaml

# Show the mock module:
cat tests/mocks/ansible.builtin.uri.py
```

#### Slide 15: ROI Focus
- Emphasize time savings: "2-3 hours → 30 seconds"
- Cost savings: "No infrastructure needed"
- Quality improvement: "Catch issues before production"

### 8. Common Questions Preparation

Have ready answers for:
- "How does this compare to Molecule?"
- "Can we use this with existing CI/CD?"
- "What about testing with real services?"
- "How do we handle secrets in tests?"

### 9. Follow-up Resources

Prepare to share:
- Link to documentation
- Example projects
- Getting started guide
- Contact information for support

### 10. Troubleshooting

#### If presentation doesn't load:
```bash
# Check if file exists
ls -la ansible_playtest_presentation.html

# Try different browser
firefox ansible_playtest_presentation.html
```

#### If demo fails:
- Use the speaker notes examples
- Show the code in an editor instead
- Refer to the existing test results

#### If timing runs over:
- Skip detailed code examples on slides 8-9
- Shorten Q&A section
- Focus on benefits and next steps

### 11. Post-Presentation Actions

- Share presentation file with attendees
- Provide links to documentation
- Offer follow-up consultations
- Schedule hands-on workshops if interest is high

## Presenter Checklist

**Before Starting:**
- [ ] Presentation loads correctly
- [ ] Navigation works (arrow keys and buttons)
- [ ] Demo environment is ready (if doing live demo)
- [ ] Speaker notes are accessible
- [ ] Backup plans are ready

**During Presentation:**
- [ ] Start with audience engagement
- [ ] Keep to time limits per section
- [ ] Use real examples from projects
- [ ] Tie features to business benefits
- [ ] Encourage questions at natural breaks

**After Presentation:**
- [ ] Answer all questions thoroughly
- [ ] Provide contact information
- [ ] Share resources and documentation
- [ ] Follow up on specific requests

## Quick Reference Commands

```bash
# Open presentation
firefox docs/ansible_playtest_presentation.html

# Run demo test
pytest tests/test_release_manager_automation.py::TestReleaseManagerAutomation::test_01_servicenow_authentication_failure -v

# Show scenario
cat tests/test_data/scenarios/scenario01.yaml

# Show mock
cat tests/mocks/ansible.builtin.uri.py

# Run all tests
pytest tests/ -v
```

Good luck with your presentation!
