# Contributing to GlassTab

Thank you for your interest in contributing to GlassTab! This document provides guidelines and instructions for contributing.

## 🤝 How to Contribute

### Reporting Bugs

Before creating a bug report, please check the [existing issues](https://github.com/the-abhishekroy/glasstab/issues) to avoid duplicates.

When creating a bug report, include:

- **Clear title** - Summarize the bug in one line
- **Description** - Detailed explanation of the issue
- **Steps to reproduce** - How to trigger the bug
- **Expected behavior** - What should happen
- **Actual behavior** - What actually happens
- **Screenshots** - If applicable
- **Environment**:
  - Chrome version
  - Operating system
  - Extension version
  - Any error messages from console

### Suggesting Features

Feature suggestions are welcome! Please:

1. Check if the feature has already been suggested
2. Open an issue with the `enhancement` label
3. Include:
   - Clear description of the feature
   - Use cases and benefits
   - Mockups or examples (if possible)
   - Any implementation ideas

### Pull Requests

1. **Fork the repository**
   ```bash
   git clone https://github.com/the-abhishekroy/glasstab.git
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

3. **Make your changes**
   - Follow the existing code style
   - Add comments for complex logic
   - Test thoroughly

4. **Commit your changes**
   ```bash
   git add .
   git commit -m "Add: Brief description of your changes"
   ```

   Use conventional commit messages:
   - `Add:` for new features
   - `Fix:` for bug fixes
   - `Update:` for updates to existing features
   - `Refactor:` for code refactoring
   - `Docs:` for documentation changes
   - `Style:` for formatting changes

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Open a Pull Request**
   - Provide a clear title and description
   - Reference any related issues
   - Include screenshots for UI changes
   - Wait for review

## 📋 Development Guidelines

### Code Style

- **JavaScript**:
  - Use ES6+ features
  - Use `const` and `let`, avoid `var`
  - Use meaningful variable names
  - Add comments for complex logic
  - Keep functions small and focused

- **HTML**:
  - Use semantic HTML5 tags
  - Keep structure clean and organized
  - Add appropriate ARIA labels for accessibility

- **CSS**:
  - Use CSS variables for theming
  - Keep selectors specific but not overly complex
  - Group related styles together
  - Add comments for sections

### File Organization

```
Main/
├── manifest.json          # Extension config
├── newtab.html           # Main UI
├── newtab.css            # All styles
├── newtab.js             # Main functionality
├── bg.js                 # Background worker
├── icons/                # Extension icons
└── assets/               # Images & resources
```

### Testing Checklist

Before submitting a PR, ensure:

- [ ] Extension loads without errors
- [ ] All widgets function correctly
- [ ] No console errors or warnings
- [ ] Works in both light and dark themes
- [ ] Responsive on different screen sizes
- [ ] Data persists after reload
- [ ] No performance issues
- [ ] Code is clean and commented

### Browser Compatibility

- Test on the latest Chrome version
- Ensure Manifest V3 compliance
- Check for deprecated API usage

## 🎨 UI/UX Guidelines

- Maintain the glass morphism aesthetic
- Ensure sufficient contrast for readability
- Keep animations smooth (60fps)
- Follow existing spacing and sizing
- Ensure accessibility (keyboard navigation, screen readers)

## 📝 Documentation

If your changes affect:
- **Features** - Update README.md
- **API changes** - Update inline comments
- **Installation** - Update installation instructions
- **Configuration** - Update customization guide

## 🔍 Code Review Process

1. Maintainer reviews your PR
2. Feedback may be provided
3. Make requested changes
4. Once approved, PR will be merged
5. Your contribution will be credited

## 🐛 Debugging Tips

### Chrome DevTools

1. Right-click on new tab page
2. Select "Inspect"
3. Check Console for errors
4. Use Network tab for API requests

### Extension Debugging

1. Go to `chrome://extensions/`
2. Find GlassTab
3. Click "Inspect views: newtab.html"
4. Debug like a regular webpage

### Common Issues

**Extension not loading:**
- Check manifest.json syntax
- Verify all file paths are correct
- Look for console errors

**Styles not applying:**
- Check CSS specificity
- Verify CSS variables are defined
- Inspect element to see applied styles

**JavaScript errors:**
- Check browser console
- Verify all DOM elements exist
- Check for typos in IDs/classes

## 📧 Questions?

If you have questions:
- Open a [GitHub Discussion](https://github.com/the-abhishekroy/glasstab/discussions)
- Email: the.abhishekkroy@gmail.com
- Check existing issues and discussions

## 🎉 Thank You!

Your contributions make GlassTab better for everyone. Thank you for taking the time to contribute!

---

**Maintainer:** Abhishek Roy  
**Contact:** the.abhishekkroy@gmail.com  
**GitHub:** [@the-abhishekroy](https://github.com/the-abhishekroy)
