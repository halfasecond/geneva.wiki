# Wiki Management

This document explains how to properly manage and update the Geneva wiki.

## Repository Structure

The wiki is maintained in a separate repository from the main codebase:
- Main repository: `https://github.com/halfasecond/geneva.git`
- Wiki repository: `https://github.com/halfasecond/geneva.wiki.git`

## Making Wiki Updates

1. Clone the wiki repository:
   ```bash
   git clone https://github.com/halfasecond/geneva.wiki.git
   cd geneva.wiki
   ```

2. Make changes to wiki files:
   - Edit existing .md files
   - Add new .md files
   - All files should be in the root directory

3. Commit and push changes:
   ```bash
   git add .
   git commit -m "docs: Description of wiki changes"
   git push
   ```

## Important Notes

- Wiki files should NOT be committed to the main repository
- Always clone the wiki repository separately
- Changes are immediately visible on GitHub after pushing
- No PR process for wiki changes
- Keep documentation up to date with code changes

## Best Practices

1. Documentation Updates
   - Update wiki when adding new features
   - Keep API documentation current
   - Include clear examples with request/response formats
   - Test all documented endpoints
   - Document rate limits and authentication requirements

2. File Organization
   - Use descriptive filenames
   - Link between related pages
   - Maintain consistent formatting
   - Keep navigation clear
   - Group related API endpoints logically

3. API Documentation
   - Include all required headers
   - Show example requests and responses
   - Document error cases
   - Explain rate limiting
   - Keep authentication requirements clear
